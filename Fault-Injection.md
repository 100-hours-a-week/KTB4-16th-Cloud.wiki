# Fault Injection

AWS FIS로 AZ 하나를 10분 동안 끊는 훈련을 반복하며, 장애 때 드러난 문제를 찾고 설정을 고쳤다.

- 각 애플리케이션 Pod는 AZ마다 2개씩 배치

## 1. AZ-C 장애

### 1-1. 1번째 AZ-C 장애 (Network, EBS, ASG)

- 2c private·data 서브넷 네트워크 차단
- 2c PVC EBS(Redis·Vault·Prometheus-0·Loki-0) I/O 중지
- 2c ASG 증설 차단
- chat·ai RDS failover

RDS failover는 약 30초 만에 정상적으로 넘어가는 것을 확인했다.

#### 문제: 로그인 불가

로그 확인

```
io.lettuce.core.RedisCommandTimeoutException:
Command timed out after 1 second(s)

2026-11-23T16:57:37.589+09:00 ERROR 1 --- [mulo]
[io-8080-exec-36] c.k.t.m.g.e.GlobalExceptionHandler : 처리되지 않은 예외

	at org.apache.catalina.valves.ErrorReportValve.invoke(ErrorReportValve.java:86)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:120)
	at org.springframework.security.web.access.ExceptionTranslationFilter.doFilter(ExceptionTranslationFilter.java:126)
	at io.lettuce.core.internal.ExceptionFactory.createTimeoutException(ExceptionFactory.java:63)
```

- 가장 먼저 보인 것은 RedisCommandTimeoutException
- 로그인 요청에서 왜 Redis timeout이 날까?
- 로그인 과정에 Redis가 개입한다는 뜻이므로 코드를 확인

```java
if (authorization != null && authorization.startsWith(BEARER_PREFIX)) {
    JwtTokenProvider.AccessTokenDetails tokenDetails;
    try {
        tokenDetails = jwtTokenProvider.extractAccessTokenDetails(
                authorization.substring(BEARER_PREFIX.length()));
    } catch (JwtException exception) {
        securityErrorWriter.write(response, ErrorCode.UNAUTHORIZED);
        return;
    }

    boolean revoked;
    try {
        revoked = tokenDetails.sessionId() == null
                ? sessionRevocationStore.areLegacyUserTokensRevoked(tokenDetails.userId())
                : sessionRevocationStore.isSessionRevoked(tokenDetails.sessionId());
    } catch (RuntimeException exception) {
        securityErrorWriter.write(response, ErrorCode.INTERNAL_SERVER_ERROR);
        return;
    }

@Override
public boolean isSessionRevoked(String sessionId) {
    return commands().exists(sessionKey(sessionId)) > 0;
}
```

로그인된 사용자의 요청 → SecurityConfig:108의 필터 → JwtAuthenticationFilter:62에서 Redis에 `EXISTS mulo:security:revoked-session:<세션ID>` 조회 → Redis가 응답하지 않으면 1초 timeout → :64에서 500을 응답하도록 되어 있었다.

즉, Redis가 멈추면 로그인된 사용자의 모든 요청이 실패한다.

- 당시 Redis 구성
  - StatefulSet 1개(Pod 1개) + gp3 PVC 5Gi, AOF(appendfsync everysec)
  - 이 Pod가 2c system 노드에 있었고, FIS가 2c EBS I/O를 멈추자 Redis가 응답하지 못함
  - 대신 받아 줄 replica가 없어 Redis가 단일 장애점(SPOF)이었음
  - Redis 하나가 멈추면 로그인된 모든 요청이 1초 timeout 뒤 500으로 실패
- 필요한 구조: master가 죽으면 replica가 자동으로 master로 승격되고, 앱은 설정 변경 없이 새 master에 붙어야 함

이를 해결하기 위해 Redis Sentinel 구성을 선택했다. Sentinel과 함께 앱과 Redis 사이에 둘 프록시에는 두 가지 조건이 필요하다.

**조건 1: master가 누구인지 알아내기**

- Redis에 `INFO replication`이라고 물으면 `role:master` 또는 `role:slave`라고 답한다.
- 프록시가 이 답을 직접 확인해서 `role:master`인 쪽으로만 보내야 한다.

**조건 2: Pub/Sub 연결을 끊지 않고 통과시키기**

- 채팅과 알림은 Redis에 "이 채널 메시지 오면 알려 줘"라며 연결을 계속 열어 둔다(SUBSCRIBE).
- 프록시가 이 긴 연결을 그대로 이어 줘야 한다.

#### 조치: Redis Sentinel + HAProxy

| 구성요소 | 개수·위치 | 역할 |
| --- | --- | --- |
| Redis | 2개 (master 1 + replica 1), system 노드 2a·2c, zone anti-affinity, PVC | 데이터 저장. AZ마다 1개라 한쪽이 죽어도 다른 쪽이 남음 |
| Sentinel | 3개, 컨트롤 플레인 노드 2a·2b·2c | master 감시·투표·승격. quorum 2, 5초 무응답이면 장애로 판단 |
| HAProxy | 2개 (AZ 분산, PDB) | 앱 연결을 지금 master인 Redis로만 TCP 그대로 전달 |

- 왜 Sentinel을 컨트롤 플레인에 뒀나
  - 과반수 투표에는 AZ 3곳이 필요한데, system 노드는 2a·2c 두 곳뿐
  - Sentinel 2개가 같은 AZ에 있으면 그 AZ가 죽을 때 투표(quorum 2)를 못 해 failover가 안 됨
  - 그래서 AZ마다 하나씩 있는 컨트롤 플레인 노드에 1개씩 배치
- 조건 1 해결: master가 누구인지 알아내기
  - HAProxy가 1초마다 각 Redis에 `PING` → `INFO replication`을 보내 `role:master`가 오는 쪽만 정상으로 봄 (`check inter 1s fall 2 rise 2`)
  - master가 바뀌면 `on-marked-down shutdown-sessions`로 옛 master에 붙어 있던 연결을 끊음 → 앱(Lettuce)이 다시 연결하면 새 master로 감
- 조건 2 해결: Pub/Sub 연결 유지
  - `mode tcp`라 Redis 프로토콜을 해석하지 않고 그대로 넘김 → SUBSCRIBE 연결도 그대로 통과
  - `timeout client/server 24h`: 구독 연결은 계속 열려 있어야 하므로 idle timeout을 길게. 끊겨도 Lettuce가 재연결·재구독
- 앱 설정은 그대로
  - Service `redis`(:6379)가 Redis 대신 HAProxy를 가리키게만 바꿈 → backend·chat 코드·설정 변경 없음
- 시작 스크립트 (`find-master.sh`)
  - Pod가 재시작되면 "지금 master가 누구인지"부터 찾음: Sentinel에 `get-master-addr-by-name` → 없으면 Redis들에게 role을 물음 → 그래도 없으면 redis-0
  - 찾은 master가 자기가 아니면 `replicaof <master>`로 replica로 뜸 → 복귀한 옛 master가 스스로 master로 뜨는 일을 막음
  - Pod IP는 재시작 때 바뀌므로 `replica-announce-ip`·`announce-hostnames`로 고정 DNS 이름을 씀

#### 추가 수정: HAProxy sticky

- 로컬 재현에서 발견한 문제
  - 장애 AZ의 옛 master가 돌아오면, Sentinel이 replica로 내리기까지 약 10초 동안 스스로 `role:master`라고 답함
  - 그 10초 동안 HAProxy 눈에는 master가 2개 → 요청을 두 Redis에 나눠 보냄 → 쓰기가 갈라짐(split-brain)
- 해결
  - `balance first` + `stick-table type ip size 1` + `stick on dst`
  - 한 번 붙은 master에 계속 고정 → 옛 master가 잠깐 master라고 답해도 새 master로만 보냄

HAProxy 적용 후 2번째 AZ-C 장애 훈련을 진행했다.

### 1-2. 2번째 AZ-C 장애 (Network, EBS, ASG)

2026-11-24 2c AZ 장애 훈련(FIS)에서 확인한 문제

1. **장애 후 Pod가 한 AZ에 몰린 채 남음**: 장애 중 2c 노드가 분산 계산에서 빠져 backend·frontend·Envoy가 모두 2a로 옮겨졌고, 2c가 복구된 뒤에도 그대로 남았다(당시 backend 4, frontend 4, Envoy 4개가 2a 워커 1대에 있음). `topologySpreadConstraints`는 배치할 때만 적용되기 때문이다. 이 상태에서 2a가 죽으면 서비스 전체가 멈춘다.
2. **죽은 Pod로 요청이 계속 감**: Gateway에 BackendTrafficPolicy가 없어, 노드가 NotReady로 바뀌어 엔드포인트에서 빠지기까지(1~2분) Envoy가 응답 없는 2c Pod로 계속 요청을 보냈다.
3. **ALB 상태 검사**: ALB가 2c 노드를 대상에서 빼는 데 걸리는 시간도 줄여야 했다. 상태 검사 10초 × 2회(약 20초), 대상 해제 대기 30초로 맞췄다.

#### 조치

**1) 죽은 Pod로 요청이 가는 문제 → BackendTrafficPolicy**

Gateway 전체(모든 HTTPRoute)에 장애 대응 정책을 걸어, 노드가 NotReady로 바뀌기 전에도 Envoy가 스스로 죽은 Pod를 피하게 했다.

| 설정 | 값 | 이유 |
| --- | --- | --- |
| connectTimeout | 1s (기본 10s) | 같은 VPC 안 Pod 연결은 수 ms. 응답 없는 Pod에 10초씩 매달리지 않음 |
| retry | 2회, connect-failure·reset-before-request·refused-stream만, backoff 50ms~500ms | 요청이 백엔드에 전달되기 전 실패만 재시도 → POST 같은 쓰기가 두 번 처리되지 않음 |
| passive health check | 연결 실패 연속 2번 또는 502·503·504 연속 5번이면 그 Pod 30초 제외 (다시 실패하면 점점 길게) | 죽은 Pod를 엔드포인트 제거(1~2분) 전에 빼냄 |
| maxEjectionPercent | 50 | 2개 AZ 중 하나가 죽어도 나머지로 보낼 수 있고, 전부 빠지는 일은 막음 |

- 주의: HTTPRoute에 따로 붙은 BackendTrafficPolicy(예: grafana)가 있으면 그 Route에는 이 설정 대신 그쪽이 적용됨

**2) 장애 뒤 Pod가 한 AZ에 몰린 채 남는 문제 → descheduler**

- `topologySpreadConstraints`는 스케줄링 시점에만 지켜지고, 이미 떠 있는 Pod를 다시 옮기지 않음
- descheduler(0.36.0)를 system 노드에 Deployment로 두고 2분마다 실행
  - `RemovePodsViolatingTopologySpreadConstraint`: AZ 분산 규칙(DoNotSchedule)을 어긴 Pod를 내보냄 → 스케줄러가 다시 AZ별로 나눔
  - 대상 namespace: frontend, backend, chat, ai-api, envoy-gateway-system
  - 안전장치: namespace당 한 번에 최대 2개만 축출, PDB 준수, `nodeFit: true`(다른 노드에 자리가 있을 때만), PVC 쓰는 Pod는 제외
- 축출·재배치 때 요청이 끊기지 않도록 backend·frontend·ai에 `preStop sleep 10초` 추가
  - Pod가 SIGTERM을 받는 순간과 Envoy·kube-proxy가 그 Pod를 대상에서 빼는 순간 사이에 몇 초 차이가 있기 때문
  - backend `terminationGracePeriodSeconds` 30 → 45: preStop 10초 + Spring graceful shutdown(최대 30초)이 들어가도록

### 1-3. 3번째 AZ-C 장애 (Network, EBS, ASG)

#### 문제: 장애 직후 약 50초 멈춤

**원인 추정**

멈춘 구간이 끝난 시각이 2c 노드가 NotReady로 바뀐 10:42:08과 같다. Envoy Service가 `externalTrafficPolicy: Cluster`라서, ALB가 살아 있는 2a 노드로 보낸 요청도 kube-proxy가 2c의 Envoy Pod로 넘길 수 있다.

**해결 방향:** `externalTrafficPolicy: Local`로 바꿔 각 노드가 자기 노드의 Envoy로만 보내게 한다. 그러면 ALB 상태 검사(약 20초)만으로 2c를 뺄 수 있다. Envoy가 없는 노드는 ALB에서 unhealthy가 되므로 general 노드마다 Envoy가 있는지 함께 확인한다.

- Cluster vs Local
  - Cluster: 노드로 들어온 요청을 kube-proxy가 클러스터 전체 Envoy 중 아무 데로나 보냄 → ALB가 2a 노드로 보내도 2c의 죽은 Envoy로 넘어갈 수 있음. ALB 상태 검사는 노드의 NodePort만 보므로 2a 노드는 계속 healthy
  - Local: 그 노드의 Envoy로만 보냄 → 2c 노드는 NodePort 연결이 실패해 ALB 상태 검사(10초 × 2)에서 빠지고, 2a 노드로 간 요청은 2a Envoy가 처리
  - 부수 효과로 클라이언트 IP가 보존되고, 노드 간 추가 hop이 없어짐

#### 조치

- Envoy NodePort Service `externalTrafficPolicy: Cluster` → `Local`
- Envoy에 hostname 기준 분산(`maxSkew: 1`, `topologyKey: kubernetes.io/hostname`, `DoNotSchedule`) 추가
  - Local이면 ALB가 노드마다 같은 양을 보내므로, 노드마다 Envoy 수가 같아야 Envoy끼리 부하가 고름
  - 기존 AZ 분산(zone)과 함께 적용 → AZ마다, 노드마다 Envoy가 고르게 배치

### AZ-C 장애 훈련으로 바뀐 설정

| 영역 | 설정 | 이유 |
| --- | --- | --- |
| Redis | Sentinel 3개(AZ마다) + HAProxy 2개, sticky | master AZ가 죽어도 자동 전환, 로그인 유지 |
| ALB | 상태 검사 10초 × 2회, 대상 해제 대기 30초 | 죽은 AZ의 노드를 약 20초 안에 제외 |
| Envoy Service | externalTrafficPolicy: Local, 노드마다 Envoy 같은 수 | 살아 있는 노드가 죽은 AZ의 Envoy로 요청을 넘기지 않음 |
| Envoy → 앱 | 연결 대기 1초, 전달 전 실패만 재시도 2회, 실패 Pod 30초 제외 | 노드가 NotReady로 바뀌기 전에도 죽은 Pod를 피함 |
| 앱 Pod | AZ 분산 maxSkew 1, preStop 10초 | AZ마다 같은 수, 종료 중 요청 끊김 방지 |
| descheduler | 2분마다 AZ 분산 위반 Pod 재배치 | 장애가 끝난 뒤 한 AZ에 몰린 Pod를 다시 나눔 |

## 2. AZ-B 장애

### 2-1. 1번째 AZ-B 장애 (RDS Failover, Network, EBS, ASG)

FIS 시작 시간 11:54:36

| 구간 (FIS 시작 기준) | 요청 | 실패 | p95 | 상태 |
| --- | --- | --- | --- | --- |
| 0 ~ 90초 | 6,972 | 1,762 | 5,003ms | 전면 장애 |
| 90 ~ 245초 | 28,558 | 743 | 1,629ms | 느림·간헐 실패 |
| 245 ~ 614초 (장애 계속) | 139,319 | 31 | 116ms | 정상 |
| 장애 종료 후 | 96,325 | 49 | 70ms | 정상 |

- RDS Failover 완료 시간
  - 11:54:56 ~ 11:55:53
  - ai 11:55:28, api 11:55:36, chat 11:55:53 순으로 완료
  - failover에 30~55초, 평균 약 42초가 걸리는 것을 확인
- DB 정상 처리 구간
  - backend(api)는 11:57:34.340부터 정상 처리 시작
  - 출처: Loki

```
2026-11-24T11:57:34.340+09:00 INFO 1 --- [mulo] [io-8080-exec-50]
c.k.t.mulo.upload.service.UploadService : Upload lookup diagnostic: uploadId=39218, userId=5568,
cutoff=2026-11-24T10:57:34.339965122, clockZone=Asia/Seoul, jvmTimezone=Asia/Seoul

2026-11-24T11:57:34.362+09:00 INFO 1 --- [mulo] [io-8080-exec-50]
c.k.t.mulo.upload.service.UploadService : Upload lookup result: uploadId=39218, userId=5568, result=FOUND
```

- 예상 장애 구간과 실제 비교
  - 11:54:56 ~ 11:55:53: 장애가 예상되는 구간 (failover 진행 시간)
  - 11:55:53 이후: readiness 10초를 감안하면 11:56:03부터 정상 처리가 되어야 함
  - 실제
    - 11:56:00 무렵부터 일부만 처리됨
    - 11:58:40에야 정상 (380 RPS, p95 500ms 이하)
    - 기대보다 약 2분 37초 늦어짐
- 그렇다면 11:56:03 ~ 11:57:34
  - 이 구간에 왜 정상 처리가 안 됐는지 파악이 필요함

- 정리
  - RDS failover는 11:54:56 ~ 11:55:53 동안 이루어졌다.
  - 그런데 failover가 끝난 뒤에도 DB 연결 풀이 여전히 막혀 있었다. `Connection is not available, request timed out after 5000ms`가 11:55:30 ~ 11:56:00에 2,193건 발생했다.
  - DNS 조회도 아직 실패하고 있었다. `Failed to resolve 'redis.redis.svc.cluster.local'`가 11:55:26 ~ 11:56:01에 발생했다. (출처: Loki)
  - JDBC URL에 connectTimeout·socketTimeout이 없어서, 옛 primary로 열린 연결이 응답 없이 매달려 풀이 늦게 회복됐다.
  - 기동 중이던 Pod는 DB 주소를 찾지 못해 종료됐다.

```
Caused by: java.net.UnknownHostException:
mulo-v3-prod-api...: Temporary failure in name resolution
(11:55:45 / 11:55:55 / 11:56:00, 출처: Loki)
```

**TimeTable**

```
11:54:06  KEDA가 backend 5 → 8개로 늘림
          └ 새 Pod 3개가 기동 중(약 40초 소요)일 때 장애 발생
11:54:36  FIS 시작 → 2b 차단, DB 응답 없음 → 요청 전부 timeout
          └ 풀의 기존 연결(옛 primary)이 응답 없이 매달림 (socketTimeout 없음)
11:54:56  RDS failover 시작
11:55:20  CoreDNS(2b) 응답 없음 → DNS 조회 실패 → 기동 중 Pod 종료(exit 1)
          └ 새 primary로 새 연결도 못 만듦 → 연결 풀 막힘 (Connection is not available 2,193건)
          └ kube-proxy가 CoreDNS 3개 중 하나를 무작위로 고르는데, 그중 2개가 2b에 있었음
          └ 질의 약 2/3가 응답을 못 받고 실패
11:55:53  RDS failover 완료 (3개 모두 2c)
11:56:01  DNS 실패 로그 끝
          └ 2b kubelet이 API Server에 상태를 보고하지 못함
          └ controller-manager가 2b 노드를 NotReady로 변경
11:56:05  남은 Pod로 처리 재개 → 연결 풀 부족, 처리 속도 저하 및 실패 증가
11:58:40  정상화
12:00:59  2b의 CoreDNS 2개가 축출돼 2c에 다시 생성 (2a 1개, 2c 2개로 치우침)
12:04:50  FIS 종료, 2b 복귀
```

#### 조치: CoreDNS도 descheduler로 AZ별 재분산

- 2b 장애 뒤 CoreDNS가 2a 1개, 2c 2개, 2b 0개로 치우친 채 남음 → 다음 장애 때 한 AZ에 2개가 있으면 DNS 질의 실패가 더 많아짐
- CoreDNS 전용 profile 추가: 분산 규칙이 ScheduleAnyway여도 위반하면 다시 나눔
- system-cluster-critical 보호는 이 profile에서만 해제, 복제가 3개 미만이면 건드리지 않음

### 2-2. 2번째 AZ-B 장애 (RDS Failover, Network, EBS, ASG)

- 해결된 문제
  - DNS 조회 실패 15건 → 2건
- 결과
  - 장애 복구 시간 4분 → **16분**
  - FIS 중 실패율 1.5% → **18.5%**
  - FIS 종료 후 실패율 0.05% → **34.0%**
- RDS Failover 완료 시간
  - 15:48:29 ~ 15:49:24
  - ai 15:48:59, api 15:49:02, chat 15:49:24 완료
  - Failover 시간 30 ~ 50초 (1차와 비슷)
  - 출처: RDS → Events
- 예상 장애 구간과 실제 비교
  - 15:48:29 ~ 15:49:24: 장애가 예상되는 구간 (failover 진행 시간)
  - 15:49:24 이후: DB failover가 끝났으니 바로 정상 처리가 가능해야 함
- 실제
  - 15:49 ~ 16:04 동안 계속 실패 (30초마다 약 580건이 5초 timeout)
  - FIS가 끝난 15:58:28 이후에도 실패가 계속됨
  - 16:04:17에야 정상화
  - 기대보다 약 14분 50초 늦어짐
- 그렇다면 이번엔 15:49:24 ~ 16:04:17
  - DB는 살아 있는데 왜 처리를 못 했는지 파악이 필요함

주요 로그 (약 5,000줄, waiting 값만 조금씩 다름)

```
HikariPool-1 - Connection is not available, request timed out after 5000ms
(total=3, active=3, idle=0, waiting=24)
```

- 위와 같은 로그가 15분 동안 나타났다.
- 1차 때는 같은 로그가 나와도 길어야 한두 번이었는데, 15분 동안 이어졌다는 것은 애플리케이션이 커넥션을 잡은 채 놓아주지 않았다는 뜻
  - 애플리케이션과 DB의 연결은 TCP 위에서 이루어진다.
- 즉, timeout 없이 커넥션을 내내 붙잡고 있었고, 15분 동안 다른 에러도 나오지 않았다.
- 그리고 15분 50초 뒤 연결이 끊기면서 정상 처리가 시작됐다.

```
16:04:17 JDBC exception executing SQL [Communications link failure]
Caused by: java.net.SocketException: Connection timed out
```

- executing SQL
  - "SQL을 실행하는 중에 실패했다"는 뜻으로, 새로 연결하다 난 에러가 아니라 이미 맺어 둔 연결로 쿼리를 보내고 기다리던 중 끊긴 것
- Connection timed out
  - 앱이 아니라 OS가 "이 연결은 죽었다"고 포기할 때 나는 에러다. 앱이 정한 timeout이었다면 `Read timed out`이라고 찍힌다. 하지만 `Read timed out`은 로그 분석 결과 0건
- 이를 바탕으로 추정한다면
  - OS 단에서 TCP 연결을 끊었다고 추정할 수 있다.
  - 그래서 OS 파라미터를 확인했다.

```
sysctl net.ipv4.tcp_retries2
결과 : net.ipv4.tcp_retries2 = 15
```

- `net.ipv4.tcp_retries2`
  - 확립된 TCP 연결에서 응답(ACK)이 없을 때, 연결을 강제 종료(abort)하기 전까지의 최대 재전송 횟수
  - 재전송 간격이 0.2초 → 0.4초 → 0.8초 … 처럼 두 배씩 늘어나고, 최대 120초까지 늘어남
  - 15회면 이론상 약 15분 25초 뒤 포기 (리눅스 기본값)
- 실측 15분 50초가 이론값(약 15분 25초)과 거의 같으므로 원인으로 판단하고, 해결 방법 2가지를 고려
  - OS 단에서 `net.ipv4.tcp_retries2` 수정
    - 노드 전체 설정을 바꾸는 방법
    - 문제는 DB 커넥션을 붙잡고 있는 시간뿐인데
    - DB와 관련 없는 노드의 모든 TCP 연결에 영향을 줘서, 영향 범위를 분석하고 디버깅하기 더 어려워진다.
  - 애플리케이션의 DB 커넥션 설정에 timeout 추가
    - 애플리케이션과 DB 사이의 문제이므로 이 방법으로 결정

#### 그렇다면 Connection Timeout과 Socket Timeout은 각각 얼마로 설정해야 할까?

**Connection Timeout**

- 커넥션을 맺는 데 걸리는 시간의 상한
- 짧을수록 무조건 좋은 것 아닌가? 짧을수록 빨리 데이터 전송을 시작할 수 있지 않나?
  - timeout은 연결 속도를 정하는 값이 아니라 "이 시간 안에 안 되면 포기"하는 한계값이다.
  - 너무 짧으면 DB가 정상이어도 연결 도중에 포기하는 문제가 생긴다.
- 그렇다면 적정 시간은 어떻게 정할까?
  1. 정상 연결이 실패하지 않을 만큼 길게
     - 평소 연결 시간: 같은 VPC 안이라 수 ms
     - 패킷 유실 대비: 리눅스는 응답이 없으면 1초 → 3초 시점에 연결 요청을 재전송한다. 이걸 한두 번 기다려 줘야 패킷 하나 유실로 실패하지 않는다. (`tcp_syn_retries`)
     - failover 직후: 모든 서버가 새 primary로 한꺼번에 재연결해서 응답이 수백 ms ~ 1초대로 느려질 수 있다. → 최소 2초 이상
  2. 죽은 주소에 오래 매달리지 않을 만큼 짧게
     - 설정하지 않으면 OS 기본값(`tcp_syn_retries=6`)으로 약 127초까지 기다린다.
     - failover가 끝나 새 주소로 바뀌면 바로 다시 시도할 수 있도록, failover 시간(30~55초)보다 충분히 짧아야 한다. → 30초 이하
- 따라서 2초 이상 30초 이하에서 정한다.
- 결정: 5초 (`connectTimeout=5000`)
  - 재전송 2번(1초, 3초)까지 기다릴 수 있다.
  - failover 중 옛 주소로 가더라도 5초마다 포기하고 다시 시도하므로, 주소가 바뀐 뒤 늦어도 5초 안에 새 primary로 붙는다.
- 이 값은 3번째 AZ-B 장애 훈련에서 검증한다.

**Socket Timeout**

- 이미 맺어진 커넥션에서 쿼리를 보낸 뒤 응답을 기다리는 시간의 상한
- 정확히는 쿼리 전체 시간이 아니라, DB에서 아무 데이터도 오지 않는 시간이다.
  - 응답이 조금씩이라도 오고 있으면 30초가 넘어도 끊지 않는다.
- 지금은 OS가 포기할 때까지(`tcp_retries2=15`, 약 15분) 기다린다.
  - 2차 장애에서 실측 15분 50초 → 장애가 16분이었던 직접 원인
- 이것도 짧을수록 좋은 것 아닌가?
  - 아니다. Connection Timeout과 마찬가지로 "이 시간 안에 응답이 없으면 포기"하는 한계값이다.
  - 짧게 하면 정상적으로 오래 걸리는 쿼리도 중간에 끊긴다.
    - 무거운 조회, 집계 쿼리(월간 리포트, 인기 장소 캐시 등)
    - 다른 트랜잭션의 잠금(lock)을 기다리는 쿼리
  - 끊어도 DB 서버에서는 그 쿼리가 계속 실행된다. 앱이 연결만 버리는 것이라 쿼리 취소가 아니다. → 짧게 잡으면 DB에는 쿼리가 계속 돌고 앱은 실패하는, 더 안 좋은 상황이 된다.
- 그렇다면 적정 시간은 어떻게 정할까?
  1. 가장 오래 걸리는 정상 쿼리보다 길게
     - 부하 테스트 API p99는 약 1초
  2. 사용자 요청이 끊기기 전에 앱이 먼저 포기하도록
     - Envoy 요청 timeout이 55초다. 이보다 길면, 사용자는 이미 실패 응답을 받았는데 앱은 계속 기다린다.
- 결정: 30초 (`socketTimeout=30000`)
  - 정상 쿼리(약 1초)보다 충분히 길고, Envoy timeout(55초)보다 짧다.
  - 2b 장애 때 15분 50초 동안 매달렸던 연결이 30초 안에 풀린다.
- 검증 방법
  - 3차 2b 장애 훈련에서 매달린 연결이 30초 안에 끊기는지 확인한다.

참고

- [[WEB Server] TCP 권고 Parameter](https://waspro.tistory.com/406)
- [HTTP FAILED: java.net.SocketTimeoutException: timeout 문제 해결법](https://like-while.tistory.com/69)

### 2-3. 3번째 AZ-B 장애 (RDS Failover, Network, EBS, ASG)

FIS 시작 시간 10:27:23

- 2차 장애 대응과 달라진 점
  - JDBC URL에 `connectTimeout=5000&socketTimeout=30000` 추가
  - 응답 없는 DB 연결을 OS가 아니라 애플리케이션이 30초 안에 끊게 함
- 해결된 문제
  - 장애 복구 시간 16분 → 약 2분
  - FIS 중 실패율 18.5% → 0.82%
  - FIS 종료 후 실패율 34.0% → 0.04%
  - 커넥션 풀 막힘 15분 50초 → 약 2분
- RDS Failover 완료 시간
  - 10:27:42 ~ 10:29:26
  - chat 10:28:21, api 10:28:34, ai 10:29:26 완료
  - Failover 시간 39 ~ 40초 (1, 2차와 비슷)
  - 출처: RDS → Events
- 예상 장애 구간과 실제 비교
  - 10:27:36 ~ 10:28:34: 장애가 예상되는 구간 (2b 차단 ~ chat·api failover 완료)
  - 10:28:34 이후: socketTimeout이 매달린 연결을 끊어 주니 곧바로 정상 처리가 가능해야 함

## Fault Injection 결과

- DB Failover 완료 이후
  - 요청 18만 4,095건 중 48건 실패, 실패율 0.026%
  - 48건 모두 failover 완료 후 1분 안에 발생, 그 뒤로는 0건
- 응답 속도
  - p50 50ms, p95 170ms
  - 약 1분 동안 p99가 1.4 ~ 2.9초로 튀는 요청이 일부 존재
  - 전체 Failover 완료 1분 뒤부터 p95 72~80ms, p99 약 190ms로 안정
- SLO 99.9% 기준 Error Budget
  - Failover 이후 구간 실패율 0.026%로 기준 0.1% 안에 들어옴
  - FIS 10분 전체로 보면 실패율 0.82%라, 이 구간만 놓고 보면 기준을 넘음
    - 이를 해결하려면 Multi-AZ DB 클러스터나 RDS Proxy를 도입해야 함
    - 둘 다 비용이 늘어나므로 현재 서비스 상황에서는 도입하지 않음
  - 한 달 Error Budget 43분 12초 중 이번 장애(약 2분)가 약 4.6%를 사용
    - 같은 AZ 장애가 한 달에 20번 넘게 나야 예산을 다 씀
    - AZ 장애가 나도 Error Budget을 지키는 구성 완료
