
# v2 CI/CD 2차 최적화

1차 최적화는 CI와 이미지 빌드를 줄이는 작업이었다. 2차는 운영 CD가 너무 오래 걸리는 문제를 다룬다. 먼저 어디서 시간이 가는지 재 보고, 그 결과로 줄일 곳을 정했다.

## 1. 문제

운영 CD가 15~27분 걸린다. 개발 CD(1~2분)와 CI(1.4~3.9분)에 비하면 압도적으로 길다.

최근 성공한 실행의 중앙값이다.

| 서비스 | CI | 개발 CD | 운영 CD |
| --- | --- | --- | --- |
| Backend | 3.9분 | 2.0분 | 15.1분 |
| AI | 1.4~1.5분 | 1.5분 | 27.3분 |
| Frontend | 1.4~1.6분 | 1.0분 | 17.2분 |
| Chat | 3.1~3.3분 | 1.4분 | 16.7분 |

운영 CD에는 production 환경 승인을 기다린 시간이 섞여 있다. 승인 대기를 뺀 실행 시간만 보면 Backend 14.4분, AI 25.1분, Frontend 11.3분, Chat 14.1분이다.

이 중 `Wait until all instances are updated` 스텝 하나가 10.6~24분이고 나머지 스텝은 모두 1분 미만이다. 그래서 운영 CD가 느린 이유는 MIG 롤링 교체를 기다리는 시간이라고 볼 수 있다.

## 2. 시간이 어디로 가는지

Backend 11/10 운영 CD의 GCP 감사 로그와 새 VM의 부팅 로그를 맞춰 보았다. 시각은 UTC다.

| 시각 | 일어난 일 | 걸린 시간 |
| --- | --- | --- |
| 07:26:13 | 롤링 교체 시작 |  |
| 07:26:43 | 새 VM 생성 |  |
| 07:26:53 | OS 부팅 | 10초 |
| 07:27:18 | 부팅 스크립트([bootstrap.sh](http://bootstrap.sh/)) 시작 | 25초 |
| 07:31:53 | 앱 시작 완료 (`docker run` 직후) | 4분 35초 |
| 07:33:12 | 헬스체크 통과, 옛 VM이 트래픽에서 빠짐 | 1분 20초 |
| 07:39:13 | 옛 VM 삭제 시작 | 약 6분 |
| 07:40:03 | 삭제 완료 | 50초 |

시간이 가는 곳은 세 군데다.

1. 새 VM 준비 약 6.5분. 이 중 부팅 스크립트가 4분 35초다. 새 VM은 기본 Ubuntu 이미지로 만들어지고 bootstrap.sh가 매번 apt update, docker 설치, google-cloud-cli 설치, Ops Agent 설치, Alloy 설치를 한 뒤 앱 이미지를 받는다. 
2. 옛 VM 대기 약 6분. 백엔드 서비스의 `connection_draining_timeout_sec`가 300초다. 새 VM이 이미 트래픽을 받고 있는데도 CD는 옛 VM이 삭제될 때까지 기다린다.
3. AI만 VM이 2대이고 최대 서지가 1이라 한 대씩 교체한다. 위 시간이 두 번 반복돼서 25분이 된다.

Frontend는 실행 시간이 짧은 편(11.3분)이지만 대기 요인은 같다. 

## 3. 변경 내용

네 가지를 정했다. 효과가 큰 순서가 아니라 작업 위험이 낮은 순서로 진행한다.

### 3-1. CD가 옛 VM 삭제를 기다리지 않게 한다

기존 CD는 `wait-until --version-target-reached`와 `wait-until --stable`을 썼다. 둘 다 옛 VM이 완전히 삭제될 때까지 기다린다. 새 VM이 정상이 되고 옛 VM이 트래픽에서 빠진 시점에 서비스는 이미 새 버전만 받는다. 그 뒤 6분은 옛 VM이 connection draining을 거쳐 지워지는 시간이라 배포 결과와 관계없다.

두 스텝을 `Wait until new instances are healthy` 하나로 바꿨다. 15초마다 MIG의 VM 목록을 보고, 새 템플릿으로 만든 VM이 목표 대수만큼 `RUNNING`, `currentAction=NONE`, 헬스체크 `HEALTHY`가 되면 끝낸다. 1200초 안에 안 되면 실패하고 기존 롤백 스텝이 이전 템플릿으로 되돌린다.

- 정상 기준은 MIG 자동복구(auto healing)에 연결된 헬스체크의 상태다. 이 헬스체크는 로드밸런서 백엔드와 같은 `mulo-v2-<서비스>-health-checks`를 쓴다.
- 옛 VM 삭제는 MIG가 알아서 한다.
- 스크립트를 실제 운영 MIG(ai)에 읽기 전용으로 돌려 보았다. 새 템플릿이 맞으면 `정상 2/2`로 바로 끝나고, 없는 템플릿 이름이면 제한 시간 뒤 VM 상태를 출력하며 실패한다.
- 바꾼 파일은 네 저장소의 `.github/workflows/cd-prod.yml`이다. 워크플로 변경은 main에 들어가야 적용된다. (workflow_run은 항상 기본 브랜치의 워크플로를 쓴다)

### 3-2. AI와 Frontend CD를 Terraform 최신 템플릿 기준으로 맞춘다

Backend와 Chat의 CD는 새 템플릿의 바탕을 "Terraform이 만든 가장 최근 템플릿"(`mulo-v2-<서비스>-<숫자>`)으로 쓴다. AI와 Frontend는 "현재 MIG가 쓰는 템플릿"을 복제하고 있었다. 이 차이는 3-3의 골든 이미지에서 문제가 된다.

MIG는 Terraform에서 `ignore_changes = [version]`이라 Terraform이 템플릿을 바꿔도 VM이 교체되지 않는다. 새 템플릿은 CD가 만든 템플릿이 MIG에 연결될 때 퍼진다. 그래서 CD가 현재 템플릿을 복제하면 Terraform에서 바꾼 부팅 디스크 이미지가 영영 반영되지 않는다.

AI와 Frontend의 cd-prod.yml을 Backend와 같은 구조로 맞췄다. 운영 템플릿 목록에 네 서비스 모두 `mulo-v2-<서비스>-<숫자>` 템플릿이 있는 것은 확인했다.

바뀌는 동작이 하나 있다. AI와 Frontend의 첫 운영 배포 때 부팅 스크립트와 Alloy 설정 같은 인프라 설정이 현재 MIG 템플릿이 아니라 Terraform 최신 템플릿 기준으로 바뀐다. 워크플로가 `Verify instance template` 스텝에서 현재 MIG 템플릿과 달라지는 메타데이터 키를 로그에 남기니 첫 배포 때 이 로그를 확인한다.

### 3-3. VM 이미지에 설치를 미리 해 둔다 (골든 이미지)

새 VM이 매번 설치하던 것(docker, docker-compose-plugin, google-cloud-cli, Ops Agent, Alloy, node-exporter 이미지)을 미리 설치한 부팅 디스크 이미지를 만든다.

bootstrap.sh는 `/var/lib/mulo-setup-done` 파일이 있으면 최초 설치 블록을 건너뛰고, `alloy`가 이미 있으면 Alloy 설치도 건너뛴다. 이 표시 파일까지 이미지에 남기면 bootstrap.sh를 고치지 않아도 설치가 빠진다. 이미지가 없을 때는 지금처럼 설치하니 롤백도 쉽다.

이미지 만드는 법(`KTB4-16th-Cloud/scripts/app-image/`)이다.

- `build-app-image.sh`: 운영 서브넷(`mulo-v2-app`, Cloud NAT 경유)에 임시 VM을 만든다. 외부 IP와 서비스 계정은 붙이지 않는다. 임시 VM이 운영 bootstrap.sh를 그대로 실행해서 최초 설치를 끝내고, Alloy와 node-exporter 이미지까지 설치한 뒤 정리한다. Alloy는 설치만 하고 서비스는 꺼 둔다. 서비스 시작과 설정은 부팅 때 메타데이터를 보고 하는데, 메타데이터가 없는 Frontend VM에서 기본 설정의 Alloy가 돌면 안 되기 때문이다. 이어서 VM을 멈추고 이미지를 만든 다음 VM을 지운다. 이미지 이름은 `mulo-v2-app-날짜-시각`이고 family는 `mulo-v2-app`이다.
- `measure-boot.sh`: 기본 Ubuntu 이미지와 만든 이미지로 임시 VM을 차례로 부팅해서 최초 설치 단계의 소요 시간(`setup_sec`)을 비교한다.
- `image-startup.sh`: 위 두 스크립트가 임시 VM에서 실행하는 시작 스크립트다.

Terraform 변경이다.

- 새 변수 `app_vm_image`(기본값 null)를 추가했다. 앱 MIG 템플릿의 `source_image`만 `coalesce(var.app_vm_image, var.vm_image)`를 쓴다. 모니터링 VM과 Redis VM은 계속 `vm_image`를 쓴다.
- 비워 두면 지금과 같으므로 변수만 추가해서 머지해도 아무 일도 일어나지 않는다. 이미지를 만든 뒤 값을 넣고 apply하면 새 템플릿이 만들어진다. 앞에서 설명한 대로 VM은 다음 CD가 그 템플릿을 기반으로 교체할 때 바뀐다.

예상 효과는 새 VM 준비에서 약 3~4분 감소다. 6.5분 중 부팅 스크립트가 4분 35초이고 이 중 설치가 대부분일 것이라는 추정에 기대고 있다. 설치 단계 측정은 `measure-boot.sh`로 확인한다. 앱 이미지 pull(`docker pull`)과 앱 기동은 이미지에 넣을 수 없어서 남는다. 헬스체크 통과까지의 1분 20초(JVM 기동과 헬스체크 간격 10초)도 그대로다.

이미지가 낡는 문제가 있다. apt 보안 패치가 이미지를 만든 시점에 멈추므로 주기적으로(예: 월 1회) 새로 만들어 `app_vm_image`를 바꿔야 한다.

### 3-4. AI 최대 서지를 1에서 2로 올린다

AI는 VM이 2대라서 서지 1이면 새 VM 하나를 만들고 옛 VM 하나를 지우는 과정이 두 번 반복된다. 서지를 2로 하면 새 VM 2대를 동시에 만들고 옛 VM 2대를 한 번에 교체한다.

- AI의 cd-prod.yml `MAX_SURGE`를 2로 바꿨다. (CD가 `rolling-action start-update --max-surge`로 값을 넘긴다)
- Terraform의 MIG 업데이트 정책도 ai만 2로 맞췄다(`max_surge_fixed = each.key == "ai" ? 2 : 1`). CD가 정책을 덮어쓰기 때문에 이것을 안 바꾸면 apply할 때마다 차이가 생긴다.
- 교체하는 동안 AI VM이 4대가 된다. 운영 프로젝트 리전 할당량을 확인했다. CPU는 100개 중 9개를 쓰고 있어서 문제없다. SSD(pd-balanced도 이 항목에 들어간다)는 500GB 중 410GB를 쓰고 있다. AI 교체 중 VM 2대(60GB)가 더해지면 470GB로 아직 여유가 있다. 다만 네 서비스 CD가 동시에 도는 날에는 모자랄 수 있다. 서지를 올리기 전에도 동시에 돌면 마찬가지다.

예상 효과는 AI 운영 CD 약 25분에서 12~13분이다. (추정)

## 4. 적용 순서와 확인

1. 네 저장소의 cd-prod.yml 변경(3-1, 3-2, AI는 3-4 포함)을 PR로 main에 머지한다. 브랜치 이름은 `ci/cd-prod-fast-wait`다. 변경이 머지된 뒤 다음 운영 CD부터 적용된다.
2. 첫 운영 CD에서 확인한다.
    - `Wait until new instances are healthy`의 로그가 `정상 N/N`으로 끝나는지
    - AI와 Frontend는 `Verify instance template`에서 현재 MIG 템플릿 대비 바뀌는 메타데이터 키가 예상한 범위인지
    - 실행 시간이 위 표의 3-1 열 근처인지
    - CD가 끝난 뒤 5~7분이 지나면 옛 VM이 삭제되는지
    
    ```
    gcloud compute instance-groups managed list-instances mulo-v2-backend-mig --zone=asia-northeast3-a --project=project-7b071b48-8637-467a-80d
    ```
    
3. 이미지를 만든다. 운영 프로젝트에 임시 VM이 몇 분 동안 생기고 이미지가 남는다.`measure-boot.sh`가 출력하는 `setup_sec` 두 값의 차이가 3-3으로 줄어드는 시간이다. 기대한 3~4분에 못 미치면 이미지 적용을 미루고 원인을 다시 본다.
    
    ```
    bash scripts/app-image/build-app-image.sh
    bash scripts/app-image/measure-boot.sh <만든 이미지 이름>
    ```
    
4. Terraform에 `app_vm_image`를 넣고 plan을 확인한 뒤 apply한다. 운영 apply는 plan 결과를 보고 직접 한다. 앱 템플릿 네 개가 교체되고(create_before_destroy) MIG의 VM은 그대로이며, ai MIG 업데이트 정책만 in-place로 바뀌는 것이 정상이다.
5. 다음 서비스 배포가 새 이미지로 만든 VM을 쓴다. 새 VM이 부팅할 때 `/var/log/mulo-bootstrap.log`에 `초기 셋업 완료`가 없고 `앱 시작 완료`까지의 시간이 줄었는지 본다.
6. 스테이징에도 같은 방식으로 적용한다. (이번 변경은 운영 환경만 다룬다)

되돌리는 방법이다.

- 워크플로: cd-prod.yml 변경을 되돌리는 PR을 머지한다. 되돌리기 전 마지막 배포로 만들어진 VM은 그대로 쓰면 된다.
- 이미지: `app_vm_image`를 null로 되돌리고 apply한다. 다음 CD부터 기본 Ubuntu 이미지와 지금 방식의 설치로 돌아간다.

## 5. 최적화 후 소요 시간 비교

승인 대기를 뺀 실행 시간이다. 앞의 1번 표와 같은 기준이다.

| 서비스 | 최적화 전 | 최적화 후 | 줄어든 시간 | 대기 스텝 (최적화 후) |
| --- | --- | --- | --- | --- |
| Backend | 14.4분 | 5.7분 (11-16) | 8.7분 (60%) | 262초 |
| Frontend | 11.3분 | 4.7분 (11-16 자동), 4.6분 (11-16 수동) | 6.6분 (59%) | 211초, 204초 |
| Chat | 14.1분 | 5.3분 (11-16), 5.4분 (11-17) | 8.7분 (62%) | 253초, 261초 |
| AI | 25.1분 | 6.4분 (11-19 단독), 20.4분 (11-16 동시 배포) | 18.7분 (75%, 단독) | 323초 (단독), 1153초 |