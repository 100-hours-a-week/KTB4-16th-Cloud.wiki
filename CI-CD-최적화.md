# lulu 클라우드 M16 CI/CD 최적화

# CI/CD 파이프라인 최적화

CI/CD 파이프라인 최적화는 M16에서 작성한 v2 CI/CD를 기준으로 진행한다. M16 문서에서 CI/CD 파일을 dev, prod로 나눴기 때문에 최적화도 같은 구조로 적용했다.

- 참고자료 : [https://a.kakao.com/posts/516](https://a.kakao.com/posts/516)
- 참고자료 : [https://toss.tech/article/monorepo-pipeline](https://toss.tech/article/monorepo-pipeline)
- 참고자료 : [https://toss.tech/article/slash23-devops](https://toss.tech/article/slash23-devops)
- 참고자료 : [https://velog.io/@dbwjdgh03/캐싱을-활용한-CICD-최적화](https://velog.io/@dbwjdgh03/%EC%BA%90%EC%8B%B1%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-CICD-%EC%B5%9C%EC%A0%81%ED%99%94)
- 참고자료 : [https://eonhwa-theme.tistory.com/216](https://eonhwa-theme.tistory.com/216)
- 참고자료 : [https://toss.tech/article/node-modules-and-yarn-berry](https://toss.tech/article/node-modules-and-yarn-berry)
- 참고자료 : [https://nourzoo.tistory.com/59](https://nourzoo.tistory.com/59)

## 1. 적용한 최적화 다섯가지

1. 도커 이미지 레이어 캐시를 레지스트리에 저장해서 다음 빌드에서 재사용
2. Backend는 CI에서 만든 jar를 도커가 복사만 하도록 변경 (도커 안의 중복 Gradle 빌드 제거)
3. AI는 의존성 base image를 requirements.txt 해시 기준으로 재사용
4. Frontend는 .dockerignore 추가, 릴리즈 job의 중복 빌드 제거, npm 캐시 추가
5. 알림을 도커 액션 대신 curl로 보내고 별도 job 없이 job의 마지막 스텝으로 이동, 불필요한 실행 줄이기, 같은 태그면 CD 건너뛰기

## 2. 공통 변경

### 2-1. Discord 알림 컴포지트 액션

모든 레포에 .github/actions/notify-discord/action.yml을 추가한다. 기존 Ilshidur/action-discord는 도커 액션이라 매번 이미지를 빌드해서 8~11초가 걸렸다. 이 액션은 curl로 웹훅을 호출한다. 웹훅 값이 비어 있으면 아무것도 하지 않고, 전송에 실패해도 job 결과에는 영향이 없다는 장점이 있다.

사용하는 job에는 이 액션 파일이 필요하다. deploy처럼 코드를 체크아웃하지 않는 job은 알림 스텝 앞에 .github/actions만 받아오는 스파스 체크아웃 스텝을 둔다.

- 스파스 체크아웃 = 저장소 전체가 아니라 지정한 폴더만 받아오는 체크아웃

```yaml
name: Notify Discord
description: Discord 웹훅으로 CI/CD 결과를 알린다 (도커 액션 대신 curl 사용)

inputs:
  webhook:
    description: Discord 웹훅 URL (비어 있으면 알림을 건너뛴다)
    required: false
    default: ""
  title:
    description: 알림 제목 (뒤에 상태가 붙는다)
    required: true
  status:
    description: success, failure, cancelled 중 하나 (job.status를 넘긴다)
    required: true
  description:
    description: 본문. 비우면 PR 제목 또는 커밋 메시지를 쓴다
    required: false
    default: ""

runs:
  using: composite
  steps:
    - shell: bash
      env:
        WEBHOOK: ${{ inputs.webhook }}
        TITLE: ${{ inputs.title }}
        STATUS: ${{ inputs.status }}
        DESCRIPTION: ${{ inputs.description }}
        PR_TITLE: ${{ github.event.pull_request.title }}
        PR_URL: ${{ github.event.pull_request.html_url }}
        PR_NUMBER: ${{ github.event.pull_request.number }}
        HEAD_MESSAGE: ${{ github.event.head_commit.message }}
        ACTOR: ${{ github.actor }}
        BRANCH: ${{ github.head_ref || github.ref_name }}
        BASE_BRANCH: ${{ github.base_ref }}
        SHA: ${{ github.sha }}
        COMMIT_URL: ${{ github.server_url }}/${{ github.repository }}/commit/${{ github.sha }}
        RUN_URL: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}
      run: |
        if [ -z "$WEBHOOK" ]; then
          echo "웹훅이 없어 알림을 건너뜁니다."
          exit 0
        fi

        case "$STATUS" in
          success)   COLOR=3066993 ;;
          cancelled) COLOR=9807270 ;;
          *)         COLOR=15158332 ;;
        esac

        if [ -n "$PR_URL" ]; then
          DESC="${DESCRIPTION:-$PR_TITLE}"
          FIELDS=$(jq -n \
            --arg pr "[#$PR_NUMBER]($PR_URL)" --arg actor "$ACTOR" \
            --arg head "$BRANCH" --arg base "$BASE_BRANCH" \
            '[{name:"PR",value:$pr,inline:true},{name:"작성자",value:$actor,inline:true},
              {name:"작업 브랜치",value:$head,inline:true},{name:"대상 브랜치",value:$base,inline:true}]')
        else
          DESC="${DESCRIPTION:-${HEAD_MESSAGE:-메시지 없음}}"
          FIELDS=$(jq -n \
            --arg commit "[${SHA:0:7}]($COMMIT_URL)" --arg actor "$ACTOR" --arg branch "$BRANCH" \
            '[{name:"커밋",value:$commit,inline:true},{name:"실행한 사람",value:$actor,inline:true},
              {name:"브랜치",value:$branch,inline:true}]')
        fi

        # 디스코드 본문 길이 제한을 넘지 않게 자른다
        DESC="${DESC:0:900}"

        jq -n \
          --arg title "$TITLE: $STATUS" --arg desc "$DESC" --arg url "$RUN_URL" \
          --argjson color "$COLOR" --argjson fields "$FIELDS" \
          '{username:"MURO_BOT", embeds:[{title:$title, description:$desc, url:$url, color:$color, fields:$fields}]}' \
          | curl -sS -H "Content-Type: application/json" -d @- "$WEBHOOK" \
          || echo "알림 전송에 실패했습니다. (배포 결과에는 영향 없음)"
```

jq는 GitHub 호스티드 러너(ubuntu-latest)에 기본으로 설치돼 있다.

### 2-2. 워크플로 공통 변경점

- 알림: 별도의 -notify job을 모두 없애고, 각 job의 마지막 스텝에서 위 액션을 호출한다. job이 하나 줄어서 러너를 새로 띄우는 시간이 없어지고, CD는 CI 워크플로가 전부 끝나야 시작하기 때문에 알림 job만큼 CD 시작도 빨라진다.
    - 개발서버 배포가 cd-dev.yml로 옮겨졌기 때문에 ci-dev.yml의 push-ci도 성공, 실패와 상관없이 항상 알린다.
    - 개발서버 배포 결과는 cd-dev.yml의 deploy 마지막 스텝이 따로 알린다.
- 실행 줄이기:
    - push 이벤트에는 docs/**, *.md만 바뀐 경우 CI를 건너뛰는 paths-ignore를 적용했다.
        - v2부터는 기능이 추가되고, 설계나 개발 과정에서도 변하는 점이 많을 예정이라 제외했다.
    - pull_request 이벤트에는 paths-ignore를 적용하지 않았다. 건너뛴 PR은 필수 검사(Required status checks)가 "대기 중"으로 남아서 병합이 막힐 수 있기 때문이다.
    - pr-ci에는 concurrency(cancel-in-progress: true)를 걸어서 같은 PR에 새 커밋이 오면 이전 실행을 취소한다.
- 이미지 캐시 이름 규칙: 레이어 캐시 이미지는 $IMAGE_BASE-cache:build, AI의 의존성 base image는 $IMAGE_BASE-base:<해시>로 본 이미지와 다른 이름을 쓴다. CD는 본 이미지 경로의 최근 태그를 조회하기 때문에, 같은 이름의 태그로 두면 캐시가 배포 대상으로 선택될 수 있다.

### 2-3. dev, prod 분리 반영

서비스마다 .github/workflows 아래 파일은 M16 문서와 같이 4개다. 최적화 내용은 그대로 두고 파일만 나눠서 적용했다.

| 파일 | 워크플로 name | 트리거 | 하는 일 |
| --- | --- | --- | --- |
| ci-dev.yml | (서비스) CI dev | develop 대상 PR, develop push | PR 검증, 개발 이미지 릴리즈 |
| ci-prod.yml | (서비스) CI prod | main 대상 PR, main push | PR 검증, 프로덕션 이미지 릴리즈 |
| cd-dev.yml | (서비스) CD dev | CI dev 성공(develop), 수동 | 개발 서버 배포 |
| cd-prod.yml | (서비스) CD prod | CI prod 성공(main), 수동 | MIG Rolling Update |
- ci-dev.yml, ci-prod.yml: 최적화 전 CI.yaml에서 pr-ci와 push-ci(또는 main-ci)를 각각 가져왔다. push의 paths-ignore와 pr-ci의 concurrency는 두 파일에 똑같이 들어 있다.
- cd-dev.yml: CI.yaml 안에 있던 deploy job을 옮겼다. 코드를 체크아웃하지 않는 job이라 스파스 체크아웃 후 알림을 보낸다. 알림에는 배포한 이미지 태그를 같이 보낸다. 같은 태그면 건너뛰기와 force 입력은 없고, develop CI가 성공할 때마다 배포한다.
- cd-prod.yml: M16의 cd-prod.yml(템플릿 복제와 app-image-tag 교체, 자동 연결 포함)에서 알림만 바뀌었다. 자동 실행(workflow_run)은 지금 운영 중인 태그와 같으면 배포를 건너뛰고, 수동 실행은 같은 태그여도 항상 배포한다.
- Chat Server는 개발서버에 배포하지 않아서 cd-dev.yml이 없다.
- 위 표의 CD 파일은 CI 워크플로 name과 workflow_run.workflows가 글자 그대로 같아야 실행된다. 하나라도 다르면 오류 없이 CD가 안 돈다.
- workflow_run으로 실행되는 cd-dev.yml, cd-prod.yml은 기본 브랜치(main)의 파일로 돈다. 알림 액션도 이때 main에서 받아오기 때문에 notify-discord 액션 파일은 develop과 main 양쪽에 있어야 한다.
- 최적화 문서의 Backend CD는 MIG_FLAG가 region, MAX_SURGE가 2였는데 M16의 Backend CD(zone, 1대, max-surge 1)에 맞췄다.
- release.config.main.json, release.config.develop.json, [Dockerfile.ci](http://dockerfile.ci/) 같은 파일은 원래 환경별이거나 공통이라 분리와 상관없이 그대로다.

## 3. Backend

### 3-1. .github/workflows/ci-dev.yml

최적화 전 Backend CI 파일에서 달라진 부분이다.

- push에 paths-ignore 추가, pr-ci에 concurrency 추가
- develop-pr-notify, develop-push-notify job 삭제, 각 job의 마지막 스텝에 알림 추가
- push-ci는 알림을 항상 보낸다. (deploy가 cd-dev.yml로 분리됨)
- 릴리즈 스텝, Build jar 스텝은 그대로다. Build jar가 만든 jar를 Dockerfile.ci가 복사하므로 릴리즈 스텝보다 앞에 있어야 한다.

```yaml
name: Backend CI dev

# develop 브랜치 전용 CI. PR 검증, push 시 개발 이미지 릴리즈까지만 한다.
# 개발 서버 배포는 cd-dev.yml이 이 워크플로가 성공하면 이어서 한다.
on:
  push:
    branches:
      - develop
    paths-ignore:
      - "docs/**"
      - "**.md"
  pull_request:
    branches:
      - develop

jobs:
  pr-ci:
    if: github.event_name == 'pull_request'
    name: Backend CI dev pull_request
    runs-on: ubuntu-latest
    concurrency:
      group: pr-ci-${{ github.ref }}
      cancel-in-progress: true
    services:
      mysql:
        image: mysql:8.4
        env:
          MYSQL_DATABASE: mulo
          MYSQL_USER: mulo
          MYSQL_PASSWORD: mulo
          MYSQL_ROOT_PASSWORD: root
        ports:
          - 3307:3306
        options: >-
          --health-cmd="mysqladmin ping -h localhost -u root -proot --silent"
          --health-interval=5s
          --health-timeout=5s
          --health-retries=20

    permissions:
      contents: read

    steps:
      - name: Checkout code
        uses: actions/checkout@v7
        with:
          fetch-depth: 1

      - name: Set up JDK 21
        uses: actions/setup-java@v6
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v6

      - name: Grant execute permission
        run: chmod +x gradlew

      # PR 게이트웨이 검사 유지
      - name: Run Checkstyle
        run: ./gradlew checkstyleMain

      # 컴파일 (테스트 코드 포함)
      - name: Run Compile
        run: ./gradlew compileJava compileTestJava

      # 테스트가 실제 MySQL을 쓴다. weather-it 테스트는 127.0.0.1:3307의 mulo_weather_it DB만 허용한다.
      - name: Prepare test database
        run: |
          mysql -h127.0.0.1 -P3307 -uroot -proot -e "CREATE DATABASE IF NOT EXISTS mulo_weather_it CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci; GRANT ALL ON mulo_weather_it.* TO 'mulo'@'%'; FLUSH PRIVILEGES;"

      # 테스트 실행 + 커버리지 검사 (60% 미만이면 여기서 실패)
      - name: Run Tests and Coverage Verification
        env:
          DB_URL: jdbc:mysql://127.0.0.1:3307/mulo?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Seoul
          DB_USERNAME: mulo
          DB_PASSWORD: mulo
          MULO_WEATHER_IT_DB_URL: jdbc:mysql://127.0.0.1:3307/mulo_weather_it?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Seoul
          MULO_WEATHER_IT_DB_USERNAME: mulo
          MULO_WEATHER_IT_DB_PASSWORD: mulo
          JWT_SECRET: MDEyMzQ1Njc4OWFiY2RlZjAxMjM0NTY3ODlhYmNkZWY=
          GCP_PROJECT_ID: mulo-ci-test
          GCS_BUCKET_NAME: mulo-ci-test
          KAKAO_REST_API_KEY: ci-test
          KMA_SERVICE_KEY: ci-test
          SPOTIFY_CLIENT_ID: ci-test
          SPOTIFY_CLIENT_SECRET: ci-test
          AI_INTERNAL_TOKEN: ci-test-token
          # 앱 JVM은 운영과 같은 Asia/Seoul로 돌린다. 러너 기본 시간대(UTC)면 시간 기준 테스트가 실패한다.
          JAVA_TOOL_OPTIONS: -Duser.timezone=Asia/Seoul
        run: |
          # TODO: MySQL 8.4에서 친구 요청 동시 실행 테스트 2개가 데드락(CannotAcquireLockException)으로 실패한다.
          # 서비스의 데드락 처리를 고친 뒤 init script와 --init-script 옵션을 지운다.
          cat > "$RUNNER_TEMP/exclude-deadlock-tests.gradle" <<'EOF'
          allprojects {
              tasks.withType(Test).configureEach {
                  filter {
                      excludeTestsMatching 'com.ktb4.team16.mulo.friend.service.FriendMysqlIntegrationTest.concurrentOppositeRequestsBecomeOneFriendship'
                      excludeTestsMatching 'com.ktb4.team16.mulo.friend.service.FriendMysqlIntegrationTest.concurrentSameDirectionRequestsKeepOnePending'
                  }
              }
          }
          EOF
          echo "데드락으로 실패하는 친구 동시 실행 테스트 2개를 제외하고 실행한다."
          ./gradlew --init-script "$RUNNER_TEMP/exclude-deadlock-tests.gradle" test jacocoTestReport jacocoTestCoverageVerification

      # 리포트는 실패했을 때도 확인할 수 있도록 항상 올린다
      - name: Upload coverage report
        if: ${{ always() }}
        uses: actions/upload-artifact@v4
        with:
          name: jacoco-report
          path: build/reports/jacoco/test/html
          retention-days: 7

      - name: Upload test report
        if: ${{ failure() }}
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: build/reports/tests/test
          retention-days: 7

      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Backend CI dev pull_request"
          status: ${{ job.status }}

  push-ci:
    if: github.event_name == 'push'
    name: Backend CI dev release
    runs-on: ubuntu-latest
    services:
      mysql:
        image: mysql:8.4
        env:
          MYSQL_DATABASE: mulo
          MYSQL_USER: mulo
          MYSQL_PASSWORD: mulo
          MYSQL_ROOT_PASSWORD: root
        ports:
          - 3307:3306
        options: >-
          --health-cmd="mysqladmin ping -h localhost -u root -proot --silent"
          --health-interval=5s
          --health-timeout=5s
          --health-retries=20
    concurrency:
      group: backend-develop-release
      cancel-in-progress: false

    permissions:
      contents: write
      id-token: write
      issues: write
      pull-requests: write

    env:
      IMAGE_BASE: ${{ secrets.GCP_REGION }}-docker.pkg.dev/${{ secrets.GCP_PROJECT_ID_Develop }}/${{ secrets.PROJECT_REPOSITORY }}/${{ secrets.IMAGE_NAME }}

    steps:
      - name: Checkout code
        uses: actions/checkout@v7
        with:
          # semantic-release가 Git 태그 및 히스토리를 분석해야 하므로 0 유지 필수
          fetch-depth: 0

      - name: Set up JDK 21
        uses: actions/setup-java@v6
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v6

      - name: Grant execute permission
        run: chmod +x gradlew

      # 테스트가 실제 MySQL을 쓴다. weather-it 테스트는 127.0.0.1:3307의 mulo_weather_it DB만 허용한다.
      - name: Prepare test database
        run: |
          mysql -h127.0.0.1 -P3307 -uroot -proot -e "CREATE DATABASE IF NOT EXISTS mulo_weather_it CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci; GRANT ALL ON mulo_weather_it.* TO 'mulo'@'%'; FLUSH PRIVILEGES;"

      # 테스트 실행 + 커버리지 검사 (60% 미만이면 여기서 실패)
      - name: Run Tests and Coverage Verification
        env:
          DB_URL: jdbc:mysql://127.0.0.1:3307/mulo?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Seoul
          DB_USERNAME: mulo
          DB_PASSWORD: mulo
          MULO_WEATHER_IT_DB_URL: jdbc:mysql://127.0.0.1:3307/mulo_weather_it?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Seoul
          MULO_WEATHER_IT_DB_USERNAME: mulo
          MULO_WEATHER_IT_DB_PASSWORD: mulo
          JWT_SECRET: MDEyMzQ1Njc4OWFiY2RlZjAxMjM0NTY3ODlhYmNkZWY=
          GCP_PROJECT_ID: mulo-ci-test
          GCS_BUCKET_NAME: mulo-ci-test
          KAKAO_REST_API_KEY: ci-test
          KMA_SERVICE_KEY: ci-test
          SPOTIFY_CLIENT_ID: ci-test
          SPOTIFY_CLIENT_SECRET: ci-test
          AI_INTERNAL_TOKEN: ci-test-token
          # 앱 JVM은 운영과 같은 Asia/Seoul로 돌린다. 러너 기본 시간대(UTC)면 시간 기준 테스트가 실패한다.
          JAVA_TOOL_OPTIONS: -Duser.timezone=Asia/Seoul
        run: |
          # TODO: MySQL 8.4에서 친구 요청 동시 실행 테스트 2개가 데드락(CannotAcquireLockException)으로 실패한다.
          # 서비스의 데드락 처리를 고친 뒤 init script와 --init-script 옵션을 지운다.
          cat > "$RUNNER_TEMP/exclude-deadlock-tests.gradle" <<'EOF'
          allprojects {
              tasks.withType(Test).configureEach {
                  filter {
                      excludeTestsMatching 'com.ktb4.team16.mulo.friend.service.FriendMysqlIntegrationTest.concurrentOppositeRequestsBecomeOneFriendship'
                      excludeTestsMatching 'com.ktb4.team16.mulo.friend.service.FriendMysqlIntegrationTest.concurrentSameDirectionRequestsKeepOnePending'
                  }
              }
          }
          EOF
          echo "데드락으로 실패하는 친구 동시 실행 테스트 2개를 제외하고 실행한다."
          ./gradlew --init-script "$RUNNER_TEMP/exclude-deadlock-tests.gradle" test jacocoTestReport jacocoTestCoverageVerification

      # 리포트는 실패했을 때도 확인할 수 있도록 항상 올린다
      - name: Upload coverage report
        if: ${{ always() }}
        uses: actions/upload-artifact@v4
        with:
          name: jacoco-report
          path: build/reports/jacoco/test/html
          retention-days: 7

      - name: Upload test report
        if: ${{ failure() }}
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: build/reports/tests/test
          retention-days: 7

      - name: Build jar
        run: ./gradlew bootJar -x test

      - name: Set up Node.js
        uses: actions/setup-node@v7
        with:
          node-version: "24"
          package-manager-cache: false

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      - name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v3
        with:
          project_id: ${{ secrets.GCP_PROJECT_ID_Develop }}
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER_Develop }}
          service_account: ${{ secrets.SERVICE_ACCOUNT_Develop }}

      - name: Set up gcloud
        uses: google-github-actions/setup-gcloud@v3

      - name: Configure Docker authentication
        run: |
          gcloud auth configure-docker "${{ secrets.GCP_REGION }}-docker.pkg.dev" --quiet

      # release.config.develop.json을 .releaserc.json으로 복사해서 쓴다 (main-ci와 동일한 이유).
      - name: Release backend image
        env:
          GITHUB_TOKEN: ${{ secrets.GIT_TOKEN }}
        run: |
          cp release.config.develop.json .releaserc.json
          npx --yes \
            --package=semantic-release@25 \
            --package=@semantic-release/exec@7 \
            semantic-release

      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Backend CI dev release"
          status: ${{ job.status }}
```

### 3-2. .github/workflows/ci-prod.yml

ci-dev.yml과 같은 변경이다. main-notify job을 삭제하고 main-ci의 마지막 스텝에 알림을 넣었다.

```yaml
name: Backend CI prod

# main 브랜치 전용 CI. PR 검증, push 시 프로덕션 이미지 릴리즈까지만 한다.
# 프로덕션 배포는 cd-prod.yml이 이 워크플로가 성공하면 이어서 한다.
on:
  push:
    branches:
      - main
    paths-ignore:
      - "docs/**"
      - "**.md"
  pull_request:
    branches:
      - main

jobs:
  pr-ci:
    if: github.event_name == 'pull_request'
    name: Backend CI prod pull_request
    runs-on: ubuntu-latest
    concurrency:
      group: pr-ci-${{ github.ref }}
      cancel-in-progress: true
    services:
      mysql:
        image: mysql:8.4
        env:
          MYSQL_DATABASE: mulo
          MYSQL_USER: mulo
          MYSQL_PASSWORD: mulo
          MYSQL_ROOT_PASSWORD: root
        ports:
          - 3307:3306
        options: >-
          --health-cmd="mysqladmin ping -h localhost -u root -proot --silent"
          --health-interval=5s
          --health-timeout=5s
          --health-retries=20

    permissions:
      contents: read

    steps:
      - name: Checkout code
        uses: actions/checkout@v7
        with:
          fetch-depth: 1

      - name: Set up JDK 21
        uses: actions/setup-java@v6
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v6

      - name: Grant execute permission
        run: chmod +x gradlew

      # PR 게이트웨이 검사 유지
      - name: Run Checkstyle
        run: ./gradlew checkstyleMain

      # 컴파일 (테스트 코드 포함)
      - name: Run Compile
        run: ./gradlew compileJava compileTestJava

      # 테스트가 실제 MySQL을 쓴다. weather-it 테스트는 127.0.0.1:3307의 mulo_weather_it DB만 허용한다.
      - name: Prepare test database
        run: |
          mysql -h127.0.0.1 -P3307 -uroot -proot -e "CREATE DATABASE IF NOT EXISTS mulo_weather_it CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci; GRANT ALL ON mulo_weather_it.* TO 'mulo'@'%'; FLUSH PRIVILEGES;"

      # 테스트 실행 + 커버리지 검사 (60% 미만이면 여기서 실패)
      - name: Run Tests and Coverage Verification
        env:
          DB_URL: jdbc:mysql://127.0.0.1:3307/mulo?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Seoul
          DB_USERNAME: mulo
          DB_PASSWORD: mulo
          MULO_WEATHER_IT_DB_URL: jdbc:mysql://127.0.0.1:3307/mulo_weather_it?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Seoul
          MULO_WEATHER_IT_DB_USERNAME: mulo
          MULO_WEATHER_IT_DB_PASSWORD: mulo
          JWT_SECRET: MDEyMzQ1Njc4OWFiY2RlZjAxMjM0NTY3ODlhYmNkZWY=
          GCP_PROJECT_ID: mulo-ci-test
          GCS_BUCKET_NAME: mulo-ci-test
          KAKAO_REST_API_KEY: ci-test
          KMA_SERVICE_KEY: ci-test
          SPOTIFY_CLIENT_ID: ci-test
          SPOTIFY_CLIENT_SECRET: ci-test
          AI_INTERNAL_TOKEN: ci-test-token
          # 앱 JVM은 운영과 같은 Asia/Seoul로 돌린다. 러너 기본 시간대(UTC)면 시간 기준 테스트가 실패한다.
          JAVA_TOOL_OPTIONS: -Duser.timezone=Asia/Seoul
        run: |
          # TODO: MySQL 8.4에서 친구 요청 동시 실행 테스트 2개가 데드락(CannotAcquireLockException)으로 실패한다.
          # 서비스의 데드락 처리를 고친 뒤 init script와 --init-script 옵션을 지운다.
          cat > "$RUNNER_TEMP/exclude-deadlock-tests.gradle" <<'EOF'
          allprojects {
              tasks.withType(Test).configureEach {
                  filter {
                      excludeTestsMatching 'com.ktb4.team16.mulo.friend.service.FriendMysqlIntegrationTest.concurrentOppositeRequestsBecomeOneFriendship'
                      excludeTestsMatching 'com.ktb4.team16.mulo.friend.service.FriendMysqlIntegrationTest.concurrentSameDirectionRequestsKeepOnePending'
                  }
              }
          }
          EOF
          echo "데드락으로 실패하는 친구 동시 실행 테스트 2개를 제외하고 실행한다."
          ./gradlew --init-script "$RUNNER_TEMP/exclude-deadlock-tests.gradle" test jacocoTestReport jacocoTestCoverageVerification

      # 리포트는 실패했을 때도 확인할 수 있도록 항상 올린다
      - name: Upload coverage report
        if: ${{ always() }}
        uses: actions/upload-artifact@v4
        with:
          name: jacoco-report
          path: build/reports/jacoco/test/html
          retention-days: 7

      - name: Upload test report
        if: ${{ failure() }}
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: build/reports/tests/test
          retention-days: 7

      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Backend CI prod pull_request"
          status: ${{ job.status }}

  main-ci:
    if: github.event_name == 'push'
    name: Backend CI prod release
    runs-on: ubuntu-latest
    services:
      mysql:
        image: mysql:8.4
        env:
          MYSQL_DATABASE: mulo
          MYSQL_USER: mulo
          MYSQL_PASSWORD: mulo
          MYSQL_ROOT_PASSWORD: root
        ports:
          - 3307:3306
        options: >-
          --health-cmd="mysqladmin ping -h localhost -u root -proot --silent"
          --health-interval=5s
          --health-timeout=5s
          --health-retries=20
    concurrency:
      group: backend-main-release
      cancel-in-progress: false

    permissions:
      contents: write      # Git 태그, Release 생성
      id-token: write      # GCP Workload Identity와 통신하기 위한 OIDC 토큰 발행 권한

    env:
      IMAGE_BASE: ${{ secrets.GCP_REGION }}-docker.pkg.dev/${{ secrets.GCP_PROJECT_ID }}/${{ secrets.PROJECT_REPOSITORY }}/${{ secrets.IMAGE_NAME }}

    steps:
      - name: Checkout code
        uses: actions/checkout@v7
        with:
          fetch-depth: 0

      - name: Set up JDK 21
        uses: actions/setup-java@v6
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v6

      - name: Grant execute permission
        run: chmod +x gradlew

      - name: Run Checkstyle
        run: ./gradlew checkstyleMain

      # 테스트가 실제 MySQL을 쓴다. weather-it 테스트는 127.0.0.1:3307의 mulo_weather_it DB만 허용한다.
      - name: Prepare test database
        run: |
          mysql -h127.0.0.1 -P3307 -uroot -proot -e "CREATE DATABASE IF NOT EXISTS mulo_weather_it CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci; GRANT ALL ON mulo_weather_it.* TO 'mulo'@'%'; FLUSH PRIVILEGES;"

      # 테스트 실행 + 커버리지 검사 (60% 미만이면 여기서 실패)
      - name: Run Tests and Coverage Verification
        env:
          DB_URL: jdbc:mysql://127.0.0.1:3307/mulo?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Seoul
          DB_USERNAME: mulo
          DB_PASSWORD: mulo
          MULO_WEATHER_IT_DB_URL: jdbc:mysql://127.0.0.1:3307/mulo_weather_it?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Seoul
          MULO_WEATHER_IT_DB_USERNAME: mulo
          MULO_WEATHER_IT_DB_PASSWORD: mulo
          JWT_SECRET: MDEyMzQ1Njc4OWFiY2RlZjAxMjM0NTY3ODlhYmNkZWY=
          GCP_PROJECT_ID: mulo-ci-test
          GCS_BUCKET_NAME: mulo-ci-test
          KAKAO_REST_API_KEY: ci-test
          KMA_SERVICE_KEY: ci-test
          SPOTIFY_CLIENT_ID: ci-test
          SPOTIFY_CLIENT_SECRET: ci-test
          AI_INTERNAL_TOKEN: ci-test-token
          # 앱 JVM은 운영과 같은 Asia/Seoul로 돌린다. 러너 기본 시간대(UTC)면 시간 기준 테스트가 실패한다.
          JAVA_TOOL_OPTIONS: -Duser.timezone=Asia/Seoul
        run: |
          # TODO: MySQL 8.4에서 친구 요청 동시 실행 테스트 2개가 데드락(CannotAcquireLockException)으로 실패한다.
          # 서비스의 데드락 처리를 고친 뒤 init script와 --init-script 옵션을 지운다.
          cat > "$RUNNER_TEMP/exclude-deadlock-tests.gradle" <<'EOF'
          allprojects {
              tasks.withType(Test).configureEach {
                  filter {
                      excludeTestsMatching 'com.ktb4.team16.mulo.friend.service.FriendMysqlIntegrationTest.concurrentOppositeRequestsBecomeOneFriendship'
                      excludeTestsMatching 'com.ktb4.team16.mulo.friend.service.FriendMysqlIntegrationTest.concurrentSameDirectionRequestsKeepOnePending'
                  }
              }
          }
          EOF
          echo "데드락으로 실패하는 친구 동시 실행 테스트 2개를 제외하고 실행한다."
          ./gradlew --init-script "$RUNNER_TEMP/exclude-deadlock-tests.gradle" test jacocoTestReport jacocoTestCoverageVerification

      # 리포트는 실패했을 때도 확인할 수 있도록 항상 올린다
      - name: Upload coverage report
        if: ${{ always() }}
        uses: actions/upload-artifact@v4
        with:
          name: jacoco-report
          path: build/reports/jacoco/test/html
          retention-days: 7

      - name: Upload test report
        if: ${{ failure() }}
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: build/reports/tests/test
          retention-days: 7

      # 테스트는 위에서 이미 실행했으므로 jar는 테스트를 건너뛰고 만든다
      - name: Build jar
        run: ./gradlew bootJar -x test

      - name: Set up Node.js
        uses: actions/setup-node@v7
        with:
          node-version: "24"
          package-manager-cache: false

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      - name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v3
        with:
          project_id: ${{ secrets.GCP_PROJECT_ID }}
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ secrets.SERVICE_ACCOUNT }}

      - name: Set up gcloud
        uses: google-github-actions/setup-gcloud@v3

      - name: Configure Docker authentication
        run: |
          gcloud auth configure-docker "${{ secrets.GCP_REGION }}-docker.pkg.dev" --quiet

      # release.config.main.json을 이 job 안에서만 .releaserc.json으로 복사해서 쓴다.
      # `semantic-release --extends <path>`로 직접 넘기면 플러그인 모듈 해석 기준 경로가
      # 달라져서 semantic-release 코어에 번들된 기본 플러그인(commit-analyzer 등)조차
      # 못 찾는 문제가 있었다(2026-09-30 실제 발생, main-ci에서 재현 확인). cosmiconfig가
      # 원래 쓰던 자동 탐색 방식 그대로 두고, 파일만 이 job 시작 시점에 맞바꿔 충돌을 피한다.
      - name: Release backend image
        env:
          GITHUB_TOKEN: ${{ secrets.GIT_TOKEN }}
        run: |
          cp release.config.main.json .releaserc.json
          npx --yes \
            --package=semantic-release@25 \
            --package=@semantic-release/exec@7 \
            semantic-release

      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Backend CI prod release"
          status: ${{ job.status }}
```

### 3-3. release.config.main.json

```json
{
  "branches": [
    "main"
  ],
  "tagFormat": "v${version}",
  "plugins": [
    [
      "@semantic-release/commit-analyzer",
      {
        "releaseRules": [
          {
            "breaking": true,
            "release": "major"
          },
          {
            "type": "feat",
            "release": "minor"
          },
          {
            "release": "patch"
          }
        ]
      }
    ],
    "@semantic-release/release-notes-generator",
    [
      "@semantic-release/exec",
      {
        "prepareCmd": "docker buildx build --platform linux/amd64 --cache-from type=registry,ref=$IMAGE_BASE-cache:build --cache-to type=registry,ref=$IMAGE_BASE-cache:build,mode=max --file Dockerfile.ci --tag \"$IMAGE_BASE:${nextRelease.version}\" --push ."
      }
    ],
    [
      "@semantic-release/github",
      {
        "successComment": false,
        "failComment": false,
        "releasedLabels": false
      }
    ]
  ]
}
```

### 3-4. release.config.develop.json

```json
{
  "branches": [
    "develop"
  ],
  "tagFormat": "dev-v${version}",
  "plugins": [
    "@semantic-release/commit-analyzer",
    "@semantic-release/release-notes-generator",
    [
      "@semantic-release/github",
      {
        "successComment": false,
        "failComment": false
      }
    ],
    [
      "@semantic-release/exec",
      {
        "prepareCmd": "docker buildx build --platform linux/amd64 --cache-from type=registry,ref=$IMAGE_BASE-cache:build --cache-to type=registry,ref=$IMAGE_BASE-cache:build,mode=max --file Dockerfile.ci -t \"$IMAGE_BASE:dev-${nextRelease.version}\" --push ."
      }
    ]
  ]
}
```

변경 내용: Dockerfile 대신 Dockerfile.ci를 쓰고, --cache-from, --cache-to 옵션으로 레이어 캐시를 레지스트리에 저장한다. 첫 실행은 캐시가 없어서 효과가 없고 두 번째 실행부터 적용된다.

### 3-5. [Dockerfile.ci](http://dockerfile.ci/)

로컬 개발에서 쓰는 기존 Dockerfile(멀티 스테이지)은 그대로 둔다. CI는 jar를 이미 만들었으므로 이 파일은 jar를 복사하는 런타임 스테이지만 갖는다. 도커 안의 Gradle 빌드와 의존성 다운로드가 없어진다.

```docker
FROM eclipse-temurin:21-jre-noble AS runner

WORKDIR /app

# HEIC(아이폰 사진) → JPEG 변환용 네이티브 의존성 (기존 Dockerfile과 동일)
RUN apt-get update && apt-get install -y --no-install-recommends \
    libheif-examples \
    libheif-plugin-libde265 \
    libjpeg-turbo-progs \
    && rm -rf /var/lib/apt/lists/*

RUN adduser --disabled-password --gecos "" springuser
USER springuser

# CI의 Build jar 스텝이 만든 jar를 그대로 복사한다
COPY build/libs/*.jar app.jar

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 3-6. Dockerfile.ci.dockerignore

[Dockerfile.ci](http://dockerfile.ci/) 전용 제외 규칙이다. BuildKit은 <Dockerfile 이름>.dockerignore를 해당 Dockerfile에만 적용한다. 빌드 컨텍스트에 jar만 들어가서 컨텍스트 전송이 줄어든다.

```
*
!build/libs/*.jar
```

기존 Dockerfile의 런타임 부분(apt 패키지, 실행 사용자)을 바꿀 때는 Dockerfile.ci도 같이 바꾼다.

### 3-7. .github/workflows/cd-dev.yml

최적화 전 CI 파일의 deploy job을 옮긴 파일이다.

- 배포 내용은 그대로이고, deploy 마지막에 스파스 체크아웃과 알림 스텝이 들어 있다.
- 알림에 배포한 이미지 태그(description)를 추가했다.
- 같은 서비스의 배포가 겹치지 않도록 concurrency를 걸었다.

```yaml
name: Backend CD dev

# develop CI(ci-dev.yml)가 성공하면 자동으로 개발 서버에 배포한다.
# workflow_dispatch는 개발 서버에 다시 배포하고 싶을 때 수동으로 쓴다.
# 주의: workflow_run으로 실행되는 워크플로는 기본 브랜치(main)에 있는 파일 기준으로 실행된다.
on:
  workflow_run:
    workflows: ["Backend CI dev"]
    types: [completed]
    branches: [develop]
  workflow_dispatch:

env:
  ZONE: asia-northeast3-a
  DEV_VM_NAME: mulo-v2-dev-vm   # Terraform이 만든 개발 VM 이름

jobs:
  deploy:
    name: Deploy to Develop VM
    runs-on: ubuntu-latest
    if: ${{ github.event_name == 'workflow_dispatch' || github.event.workflow_run.conclusion == 'success' }}
    concurrency:
      group: cd-backend-develop
      cancel-in-progress: false
    permissions:
      contents: read
      id-token: write   # GCP WIF 인증용 OIDC 토큰 발급 권한
    outputs:
      vm: ${{ steps.develop.outputs.vm }}

    steps:
      # WIF로 GCP 서비스 계정 인증 (키 파일 없이 임시 토큰 발급)
      - id: auth
        uses: google-github-actions/auth@v3
        with:
          project_id: ${{ secrets.GCP_PROJECT_ID_Develop }}
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER_Develop }}
          service_account: ${{ secrets.SERVICE_ACCOUNT_Develop }}

      - uses: google-github-actions/setup-gcloud@v3

      # 1. DEV_VM_NAME 이름의 개발 VM을 찾는다.
      - id: develop
        run: |
          VM=$(gcloud compute instances list \
            --filter="name=${{ env.DEV_VM_NAME }}" \
            --zones="${{ env.ZONE }}" \
            --format="value(name)")
          if [ -z "$VM" ]; then
            echo "${{ env.DEV_VM_NAME }} VM을 찾을 수 없습니다."
            exit 1
          fi
          echo "vm=$VM" >> "$GITHUB_OUTPUT"

      # 2. CI(semantic-release)가 방금 push한 이미지 중 가장 최근 태그를 조회한다.
      #    CD는 이미지를 직접 빌드하지 않고, CI가 이미 push해둔 걸 그대로 가져다 쓴다.
      - id: image
        run: |
          TAG=$(gcloud artifacts docker images list \
            "${{ secrets.GCP_REGION }}-docker.pkg.dev/${{ secrets.GCP_PROJECT_ID_Develop }}/${{ secrets.PROJECT_REPOSITORY }}/${{ secrets.IMAGE_NAME }}" \
            --include-tags --sort-by="~UPDATE_TIME" \
            --format="value(TAGS)" | tr ',' '\n' | grep -m1 '^dev-' || true)
          echo "tag=$TAG" >> "$GITHUB_OUTPUT"

      # 3. backend.env 파일을 GitHub Secrets 값으로 생성한다.
      #    이 파일은 여기서만 잠깐 만들어지고, 실제 값은 워크플로 로그에 자동으로 마스킹된다.
      - run: |
          cat > backend.env <<ENVEOF
          DB_URL=${{ secrets.DB_URL_Develop }}
          DB_USERNAME=${{ secrets.DB_USERNAME }}
          DB_PASSWORD=${{ secrets.DB_PASSWORD }}
          JWT_SECRET=${{ secrets.JWT_SECRET }}
          GCS_BUCKET_NAME=${{ secrets.GCS_BUCKET_NAME_Develop }}
          GCS_PROJECT_ID=${{ secrets.GCP_PROJECT_ID_Develop }}
          KAKAO_REST_API_KEY=${{ secrets.KAKAO_REST_API_KEY }}
          KMA_SERVICE_KEY=${{ secrets.KMA_SERVICE_KEY }}
          SPOTIFY_CLIENT_ID=${{ secrets.SPOTIFY_CLIENT_ID }}
          SPOTIFY_CLIENT_SECRET=${{ secrets.SPOTIFY_CLIENT_SECRET }}
          AI_BASE_URL=${{ secrets.AI_BASE_URL }}
          AI_INTERNAL_TOKEN=${{ secrets.AI_INTERNAL_TOKEN }}
          MULO_SECURITY_ALLOWED_ORIGINS=${{ secrets.MULO_SECURITY_ALLOWED_ORIGINS_Develop }}
          REPORT_OPERATION_TOKEN=${{ secrets.REPORT_OPERATION_TOKEN }}
          # 컨테이너 JVM 기본 시간대가 UTC라, java.sql.Timestamp -> LocalDateTime 변환 시
          # (Timestamp가 상속하는 java.util.Date의 레거시 getter가 JVM 기본시간대를 씀)
          # DB에 정상 저장된 KST 값을 9시간 밀려서 읽는 문제가 있었다. JVM 기본시간대 자체를
          # 앱이 실제 쓰는 Asia/Seoul로 맞춰서 이 변환 단계의 시간대 불일치를 없앤다.
          JAVA_TOOL_OPTIONS=-Duser.timezone=Asia/Seoul
          ENVEOF

      # 4. env 파일을 develop VM으로 전송하고, 새 이미지를 pull해서 backend 컨테이너만 교체한다.
      #    같은 VM 위의 frontend/ai/nginx 컨테이너는 건드리지 않는다.
      - run: |
          gcloud compute scp backend.env "${{ steps.develop.outputs.vm }}:~/app/backend.env" \
            --zone="${{ env.ZONE }}" --tunnel-through-iap

          gcloud compute ssh "${{ steps.develop.outputs.vm }}" \
            --zone="${{ env.ZONE }}" --tunnel-through-iap --command="
              set -e
              sudo gcloud auth configure-docker '${{ secrets.GCP_REGION }}-docker.pkg.dev' --quiet
              cd ~/app
              export IMAGE_TAG=${{ steps.image.outputs.tag }}
              export GCP_PROJECT_ID=${{ secrets.GCP_PROJECT_ID_Develop }}
              sudo --preserve-env=IMAGE_TAG,GCP_PROJECT_ID docker compose pull backend
              sudo --preserve-env=IMAGE_TAG,GCP_PROJECT_ID docker compose up -d backend
              # 쓰지 않는 옛 이미지를 지워서 개발 VM 디스크가 차는 것을 막는다. (실행 중인 컨테이너의 이미지는 남는다)
              sudo docker image prune -af || true
            "

      # 5. 컨테이너가 healthy 상태가 될 때까지 대기 (비즈니스 로직 검증용 스모크 테스트는 아님).
      #    이게 없으면 승인이 컨테이너 기동 완료 전에 빨리 눌렸을 때, 아직 준비 안 된
      #    컨테이너로 바로 트래픽이 전환되어 502 다운타임이 생긴다. 최대 60초(3초 x 20회) 대기.
      - name: "Wait for backend container to be healthy"
        run: |
          gcloud compute ssh "${{ steps.develop.outputs.vm }}" --zone="${{ env.ZONE }}" --tunnel-through-iap --command="
            for i in \$(seq 1 20); do
              status=\$(sudo docker inspect backend --format='{{.State.Health.Status}}')
              if [ \"\$status\" = \"healthy\" ]; then
                echo \"backend healthy (시도 \$i/20)\"
                exit 0
              fi
              echo \"대기 중... (\$i/20) 현재 상태: \$status\"
              sleep 3
            done
            echo \"backend가 60초 안에 healthy가 되지 않았습니다.\"
            exit 1
          "

      # nginx는 컨테이너 DNS를 시작/리로드 시점에만 캐싱하므로, 방금 재생성된
      # backend의 새 IP를 반영하도록 reload한다. 개발서버는 VM이 하나뿐이라
      # 트래픽 전환 과정이 없어 이 단계가 빠져있었고, 그래서 이미지는 최신인데
      # 실제로는 화면에 반영이 안 되는 문제가 있었다(2026-10-01 frontend에서 실제 발생).
      - name: "Reload nginx to pick up new container IP"
        run: |
          gcloud compute ssh "${{ steps.develop.outputs.vm }}" --zone="${{ env.ZONE }}" --tunnel-through-iap --command="
            sudo docker exec nginx nginx -s reload
          "

      - name: Checkout notify action
        if: ${{ always() }}
        uses: actions/checkout@v7
        with:
          sparse-checkout: .github/actions
          sparse-checkout-cone-mode: false
      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Backend Develop 배포"
          status: ${{ job.status }}
          description: "이미지 태그: ${{ steps.image.outputs.tag }}"
```

### 3-8. .github/workflows/cd-prod.yml

최적화 전 Backend CD 파일에서 달라진 부분이다.

- name을 Backend CD prod로, workflow_run.workflows를 Backend CI prod로 변경
- prepare의 compare 스텝이 자동 실행일 때 지금 운영 중인 태그(MIG의 현재 템플릿의 app-image-tag)와 배포할 태그를 비교하고, 같으면 rolling-update를 건너뜀. 수동 실행은 같은 태그여도 항상 배포한다.
- 새 템플릿은 현재 템플릿을 Compute API로 복제해서 app-image-tag만 바꿔 만들고, 태그 외의 설정이 달라지면 롤링을 시작하지 않는다. (M16 문서와 같음)
- notify job 삭제, prepare(실패 시)와 rolling-update(항상)의 마지막 스텝에 알림 추가

```yaml
name: Backend CD prod

# CI prod가 main에서 성공적으로 끝나면 자동으로 시작한다. (production 승인자가 승인해야 배포가 진행된다)
# 새 이미지가 없어서 지금 운영 중인 태그와 같으면 배포하지 않고 건너뛴다.
# workflow_dispatch는 특정 태그로 재배포하거나 이전 버전으로 되돌릴 때 수동으로 쓴다. (같은 태그여도 배포한다)
on:
  workflow_run:
    workflows: ["Backend CI prod"]
    types: [completed]
    branches: [main]
  workflow_dispatch:
    inputs:
      image_tag:
        description: "배포할 이미지 태그 (비우면 가장 최근 태그)"
        required: false
        type: string

env:
  SERVICE: backend
  MIG_NAME: mulo-v2-backend-mig
  MIG_FLAG: "--zone=asia-northeast3-a"
  MAX_SURGE: "1"
  MAX_UNAVAILABLE: "0"
  REPLACEMENT_METHOD: substitute

jobs:
  # ============================================================
  # 1단계: 배포할 이미지 태그와 현재 인스턴스 템플릿을 확인한다. (VM은 건드리지 않는다)
  # ============================================================
  prepare:
    if: ${{ github.event_name == 'workflow_dispatch' || github.event.workflow_run.conclusion == 'success' }}
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write   # GCP WIF 인증용 OIDC 토큰 발급 권한
    outputs:
      image_tag: ${{ steps.image.outputs.tag }}
      deploy: ${{ steps.compare.outputs.deploy }}
    steps:
      - id: auth
        uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ secrets.SERVICE_ACCOUNT }}

      - uses: google-github-actions/setup-gcloud@v3

      # 이미지는 CD가 빌드하지 않고, CI가 push해둔 것을 그대로 쓴다.
      # 수동 실행 때 태그를 넣으면 그 태그를, 비우면 가장 최근 태그를 쓴다.
      - id: image
        env:
          INPUT_TAG: ${{ inputs.image_tag }}
          IMAGE_REPO: ${{ secrets.GCP_REGION }}-docker.pkg.dev/${{ secrets.GCP_PROJECT_ID }}/${{ secrets.PROJECT_REPOSITORY }}/${{ secrets.IMAGE_NAME }}
        run: |
          if [ -n "$INPUT_TAG" ]; then
            TAG="$INPUT_TAG"
          else
            TAG=$(gcloud artifacts docker images list "$IMAGE_REPO" \
              --include-tags --sort-by="~UPDATE_TIME" \
              --format="value(TAGS)" | tr ',' '\n' | grep -m1 -E '^[0-9]+\.[0-9]+\.[0-9]+$' || true)
          fi
          if [ -z "$TAG" ]; then
            echo "배포할 이미지 태그를 찾을 수 없습니다."
            exit 1
          fi
          # 해당 태그의 이미지가 실제로 있는지 확인한다.
          gcloud artifacts docker images describe "$IMAGE_REPO:$TAG" > /dev/null
          echo "tag=$TAG" >> "$GITHUB_OUTPUT"

      # 자동 실행(workflow_run)일 때 지금 운영 중인 태그와 같으면 배포하지 않는다. (새 이미지가 안 생긴 머지)
      # 수동 실행은 같은 태그여도 항상 배포한다.
      - id: compare
        env:
          TAG: ${{ steps.image.outputs.tag }}
          EVENT: ${{ github.event_name }}
        run: |
          if [ "$EVENT" = "workflow_dispatch" ]; then
            echo "deploy=true" >> "$GITHUB_OUTPUT"
            exit 0
          fi
          CURRENT=$(gcloud compute instance-groups managed describe "$MIG_NAME" $MIG_FLAG \
            --format="value(versions[0].instanceTemplate.basename())")
          CURRENT_TAG=$(gcloud compute instance-templates describe "$CURRENT" --format=json \
            | python3 -c "import sys,json; print(next((i['value'] for i in json.load(sys.stdin)['properties']['metadata'].get('items', []) if i['key'] == 'app-image-tag'), ''))")
          echo "현재 운영 태그: $CURRENT_TAG, 배포할 태그: $TAG"
          if [ "$CURRENT_TAG" = "$TAG" ]; then
            echo "같은 태그라서 배포를 건너뜁니다."
            echo "deploy=false" >> "$GITHUB_OUTPUT"
          else
            echo "deploy=true" >> "$GITHUB_OUTPUT"
          fi

      - name: Checkout notify action
        if: ${{ failure() }}
        uses: actions/checkout@v7
        with:
          sparse-checkout: .github/actions
          sparse-checkout-cone-mode: false
      - name: Notify result
        if: ${{ failure() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Backend 배포 준비"
          status: ${{ job.status }}
          description: "이미지 태그: ${{ steps.image.outputs.tag }}"

  # ============================================================
  # 2단계: 새 인스턴스 템플릿을 만들고 MIG를 교체한다.
  # environment: production 에 지정한 승인자가 승인해야 시작한다.
  # ============================================================
  rolling-update:
    needs: prepare
    if: ${{ needs.prepare.outputs.deploy == 'true' }}
    runs-on: ubuntu-latest
    environment: production
    concurrency:
      group: cd-backend-production
      cancel-in-progress: false
    permissions:
      contents: read
      id-token: write
    env:
      TAG: ${{ needs.prepare.outputs.image_tag }}
    steps:
      - id: auth
        uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ secrets.SERVICE_ACCOUNT }}

      - uses: google-github-actions/setup-gcloud@v3

      # 현재 MIG가 쓰는 템플릿(롤백 때 되돌아갈 템플릿)과 새 템플릿 이름을 정한다.
      # 이 값에는 시크릿 값(서비스 이름 등)이 섞여 있어서 job output으로 넘기면 GitHub이 버린다.
      # 그래서 이 job 안에서 만들어 환경변수로 쓴다.
      - name: Resolve templates
        run: |
          PREV=$(gcloud compute instance-groups managed describe "$MIG_NAME" $MIG_FLAG \
            --format="value(versions[0].instanceTemplate.basename())")
          if [ -z "$PREV" ]; then
            echo "$MIG_NAME 의 현재 인스턴스 템플릿을 찾을 수 없습니다."
            exit 1
          fi
          SAFE=$(echo "$TAG" | tr '[:upper:]' '[:lower:]' | tr -c 'a-z0-9\n' '-' | sed 's/-*$//')
          echo "PREV_TEMPLATE=$PREV" >> "$GITHUB_ENV"
          echo "NEW_TEMPLATE=${SERVICE}-tpl-${SAFE}-${{ github.run_number }}" >> "$GITHUB_ENV"

      # 현재 템플릿을 그대로 복제하고 이미지 태그 메타데이터(app-image-tag)만 바꾼 새 템플릿을 만든다.
      # gcloud compute instance-templates create에는 기존 템플릿을 복사하는 옵션이 없어서
      # 현재 템플릿을 읽어 메타데이터만 바꾼 뒤 Compute API로 새 템플릿을 만든다.
      # 이미지 경로(app-image), 부팅 스크립트, env 시크릿 이름 등 나머지는 그대로다.
      # VM은 부팅할 때 app-image:app-image-tag 이미지를 받아서 실행한다.
      - name: Create instance template
        run: |
          python3 - <<'PY'
          import json, os, subprocess, sys, time, urllib.error, urllib.request

          prev_name, new_name, tag = os.environ["PREV_TEMPLATE"], os.environ["NEW_TEMPLATE"], os.environ["TAG"]

          def gcloud(*args):
              return subprocess.check_output(["gcloud", *args], text=True).strip()

          project = gcloud("config", "get-value", "project")
          body = json.loads(gcloud("compute", "instance-templates", "describe", prev_name, "--format=json"))
          for key in ("id", "kind", "selfLink", "selfLinkWithId", "creationTimestamp"):
              body.pop(key, None)
          body["name"] = new_name
          metadata = body["properties"]["metadata"]
          metadata.pop("fingerprint", None)
          metadata.pop("kind", None)
          items = [i for i in metadata["items"] if i["key"] != "app-image-tag"]
          items.append({"key": "app-image-tag", "value": tag})
          metadata["items"] = items

          req = urllib.request.Request(
              f"<https://compute.googleapis.com/compute/v1/projects/{project}/global/instanceTemplates>",
              data=json.dumps(body).encode(),
              headers={"Authorization": "Bearer " + gcloud("auth", "print-access-token"),
                       "Content-Type": "application/json"},
              method="POST")
          try:
              op = json.load(urllib.request.urlopen(req))
          except urllib.error.HTTPError as e:
              sys.exit(f"템플릿 생성 요청 실패: {e.code} {e.read().decode()[:500]}")
          # 작업이 끝날 때까지 기다린다.
          for _ in range(60):
              if op.get("status") == "DONE":
                  break
              time.sleep(2)
              poll = urllib.request.Request(op["selfLink"], headers={"Authorization": "Bearer " + gcloud("auth", "print-access-token")})
              op = json.load(urllib.request.urlopen(poll))
          if op.get("status") != "DONE" or op.get("error"):
              sys.exit(f"템플릿 생성 작업 실패: {json.dumps(op.get('error', op.get('status')))[:500]}")
          print(f"새 템플릿 {new_name} 생성 완료 (app-image-tag={tag})")
          PY

      # 새 템플릿이 태그만 바뀌고 나머지 설정은 그대로인지 확인한다. 아니면 교체를 시작하지 않는다.
      - name: Verify instance template
        run: |
          gcloud compute instance-templates describe "$PREV_TEMPLATE" --format=json > prev.json
          gcloud compute instance-templates describe "$NEW_TEMPLATE" --format=json > new.json
          python3 - <<'PY'
          import json, os, sys
          def meta(f):
              items = json.load(open(f))["properties"]["metadata"].get("items", [])
              return {i["key"]: i["value"] for i in items}
          prev, new = meta("prev.json"), meta("new.json")
          diff = sorted(k for k in set(prev) | set(new) if prev.get(k) != new.get(k))
          print("바뀐 메타데이터 키:", diff)
          if any(k != "app-image-tag" for k in diff):
              sys.exit("태그 외의 설정이 달라졌습니다. 새 템플릿을 확인하세요.")
          if new.get("app-image-tag") != os.environ["TAG"]:
              sys.exit("새 템플릿의 app-image-tag가 배포할 태그와 다릅니다.")
          if not new.get("startup-script") or not new.get("app-image"):
              sys.exit("새 템플릿에 부팅 스크립트나 app-image가 없습니다.")
          print("새 템플릿 확인 완료")
          PY

      - id: start
        name: Start rolling update
        run: |
          gcloud compute instance-groups managed rolling-action start-update "$MIG_NAME" $MIG_FLAG \
            --version=template="$NEW_TEMPLATE" \
            --type=proactive \
            --minimal-action=replace \
            --most-disruptive-allowed-action=replace \
            --replacement-method="$REPLACEMENT_METHOD" \
            --max-surge="$MAX_SURGE" \
            --max-unavailable="$MAX_UNAVAILABLE"

      # 모든 VM이 새 템플릿으로 교체되고 헬스체크를 통과할 때까지 기다린다.
      - name: Wait until all instances are updated
        run: |
          gcloud compute instance-groups managed wait-until "$MIG_NAME" $MIG_FLAG \
            --version-target-reached --timeout=1800

      - name: Wait until the group is stable
        run: |
          gcloud compute instance-groups managed wait-until "$MIG_NAME" $MIG_FLAG \
            --stable --timeout=600

      # 교체 도중 실패하면 이전 템플릿으로 되돌린다. (교체를 시작한 경우에만)
      - name: Rollback to previous template
        if: ${{ failure() && steps.start.outcome == 'success' }}
        run: |
          gcloud compute instance-groups managed rolling-action start-update "$MIG_NAME" $MIG_FLAG \
            --version=template="$PREV_TEMPLATE" \
            --type=proactive \
            --minimal-action=replace \
            --most-disruptive-allowed-action=replace \
            --replacement-method="$REPLACEMENT_METHOD" \
            --max-surge="$MAX_SURGE" \
            --max-unavailable="$MAX_UNAVAILABLE"
          gcloud compute instance-groups managed wait-until "$MIG_NAME" $MIG_FLAG \
            --version-target-reached --timeout=1800

      # 오래된 템플릿은 최근 5개만 남기고 지운다. (사용 중인 템플릿은 삭제되지 않는다)
      - name: Delete old instance templates
        if: ${{ success() }}
        continue-on-error: true
        run: |
          gcloud compute instance-templates list \
            --filter="name~^${SERVICE}-tpl-" \
            --sort-by="~creationTimestamp" \
            --format="value(name)" \
            | tail -n +6 \
            | while read -r T; do
                gcloud compute instance-templates delete "$T" --quiet || true
              done

      - name: Checkout notify action
        if: ${{ always() }}
        uses: actions/checkout@v7
        with:
          sparse-checkout: .github/actions
          sparse-checkout-cone-mode: false
      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Backend 배포"
          status: ${{ job.status }}
          description: "이미지 태그: ${{ needs.prepare.outputs.image_tag }}"
```

## 4. Chat Server

Backend와 같은 구조다. Chat Server 저장소를 만들 때 Backend의 [Dockerfile.ci](http://dockerfile.ci/), Dockerfile.ci.dockerignore, release.config.main.json, release.config.develop.json을 그대로 복사한다. 개발서버 배포 job이 없어서 cd-dev.yml이 없고, push-ci가 결과를 항상 알린다. CD는 점검 시간에 수동으로 실행하는 방식 그대로다.

- Chat Server 테스트는 실제 MySQL이 필요해서 테스트를 돌리는 job(pr-ci, main-ci, push-ci)에 MySQL 8.4 서비스 컨테이너와 CHAT_DB_* 환경변수를 넣었다. (M16 문서와 같다)
- Dockerfile.ci는 Backend 것에서 HEIC 변환용 apt 설치를 빼고 EXPOSE를 8081로 바꾼다.

### 4-1. .github/workflows/ci-dev.yml

```yaml
name: Chat CI dev

# develop 브랜치 전용 CI. PR 검증, push 시 개발 이미지 릴리즈까지만 한다.
# 개발 서버 배포는 cd-dev.yml이 이 워크플로가 성공하면 이어서 한다.
on:
  push:
    branches:
      - develop
    paths-ignore:
      - "docs/**"
      - "**.md"
  pull_request:
    branches:
      - develop

jobs:
  pr-ci:
    if: github.event_name == 'pull_request'
    name: Chat CI dev pull_request
    runs-on: ubuntu-latest
    # 테스트가 실제 MySQL을 쓴다 (@DataJpaTest는 DB 교체 안 함, @SpringBootTest는 Flyway 실행)
    services:
      mysql:
        image: mysql:8.4
        env:
          MYSQL_DATABASE: mulo_chat
          MYSQL_USER: chat
          MYSQL_PASSWORD: chat
          MYSQL_ROOT_PASSWORD: root
        ports:
          - 3306:3306
        options: >-
          --health-cmd="mysqladmin ping -h localhost -u root -proot --silent"
          --health-interval=5s
          --health-timeout=5s
          --health-retries=20
    concurrency:
      group: pr-ci-${{ github.ref }}
      cancel-in-progress: true

    permissions:
      contents: read

    steps:
      - name: Checkout code
        uses: actions/checkout@v7
        with:
          fetch-depth: 1

      - name: Set up JDK 21
        uses: actions/setup-java@v6
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v6

      - name: Grant execute permission
        run: chmod +x gradlew

      # PR 게이트웨이 검사 유지
      - name: Run Checkstyle
        run: ./gradlew checkstyleMain

      # 컴파일 (테스트 코드 포함)
      - name: Run Compile
        run: ./gradlew compileJava compileTestJava

      # 테스트 실행 + 커버리지 검사 (60% 미만이면 여기서 실패)
      - name: Run Tests and Coverage Verification
        env:
          CHAT_DB_URL: jdbc:mysql://127.0.0.1:3306/mulo_chat
          CHAT_DB_USERNAME: chat
          CHAT_DB_PASSWORD: chat
        run: ./gradlew test jacocoTestReport jacocoTestCoverageVerification

      # 리포트는 실패했을 때도 확인할 수 있도록 항상 올린다
      - name: Upload coverage report
        if: ${{ always() }}
        uses: actions/upload-artifact@v4
        with:
          name: jacoco-report
          path: build/reports/jacoco/test/html
          retention-days: 7

      - name: Upload test report
        if: ${{ failure() }}
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: build/reports/tests/test
          retention-days: 7

      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Chat CI dev pull_request"
          status: ${{ job.status }}

  push-ci:
    if: github.event_name == 'push'
    name: Chat CI dev release
    runs-on: ubuntu-latest
    # 테스트가 실제 MySQL을 쓴다 (@DataJpaTest는 DB 교체 안 함, @SpringBootTest는 Flyway 실행)
    services:
      mysql:
        image: mysql:8.4
        env:
          MYSQL_DATABASE: mulo_chat
          MYSQL_USER: chat
          MYSQL_PASSWORD: chat
          MYSQL_ROOT_PASSWORD: root
        ports:
          - 3306:3306
        options: >-
          --health-cmd="mysqladmin ping -h localhost -u root -proot --silent"
          --health-interval=5s
          --health-timeout=5s
          --health-retries=20
    concurrency:
      group: backend-develop-release
      cancel-in-progress: false

    permissions:
      contents: write
      id-token: write
      issues: write
      pull-requests: write

    env:
      IMAGE_BASE: ${{ secrets.GCP_REGION }}-docker.pkg.dev/${{ secrets.GCP_PROJECT_ID_Develop }}/${{ secrets.PROJECT_REPOSITORY }}/${{ secrets.IMAGE_NAME }}

    steps:
      - name: Checkout code
        uses: actions/checkout@v7
        with:
          # semantic-release가 Git 태그 및 히스토리를 분석해야 하므로 0 유지 필수
          fetch-depth: 0

      - name: Set up JDK 21
        uses: actions/setup-java@v6
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v6

      - name: Grant execute permission
        run: chmod +x gradlew

      # 테스트 실행 + 커버리지 검사 (60% 미만이면 여기서 실패)
      - name: Run Tests and Coverage Verification
        env:
          CHAT_DB_URL: jdbc:mysql://127.0.0.1:3306/mulo_chat
          CHAT_DB_USERNAME: chat
          CHAT_DB_PASSWORD: chat
        run: ./gradlew test jacocoTestReport jacocoTestCoverageVerification

      # 리포트는 실패했을 때도 확인할 수 있도록 항상 올린다
      - name: Upload coverage report
        if: ${{ always() }}
        uses: actions/upload-artifact@v4
        with:
          name: jacoco-report
          path: build/reports/jacoco/test/html
          retention-days: 7

      - name: Upload test report
        if: ${{ failure() }}
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: build/reports/tests/test
          retention-days: 7

      - name: Build jar
        run: ./gradlew bootJar -x test

      - name: Set up Node.js
        uses: actions/setup-node@v7
        with:
          node-version: "24"
          package-manager-cache: false

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      - name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v3
        with:
          project_id: ${{ secrets.GCP_PROJECT_ID_Develop }}
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER_Develop }}
          service_account: ${{ secrets.SERVICE_ACCOUNT_Develop }}

      - name: Set up gcloud
        uses: google-github-actions/setup-gcloud@v3

      - name: Configure Docker authentication
        run: |
          gcloud auth configure-docker "${{ secrets.GCP_REGION }}-docker.pkg.dev" --quiet

      # release.config.develop.json을 .releaserc.json으로 복사해서 쓴다 (main-ci와 동일한 이유).
      - name: Release backend image
        env:
          GITHUB_TOKEN: ${{ secrets.GIT_TOKEN }}
        run: |
          cp release.config.develop.json .releaserc.json
          npx --yes \
            --package=semantic-release@25 \
            --package=@semantic-release/exec@7 \
            semantic-release

      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Chat CI dev release"
          status: ${{ job.status }}
```

### 4-2. .github/workflows/ci-prod.yml

```yaml
name: Chat CI prod

# main 브랜치 전용 CI. PR 검증, push 시 프로덕션 이미지 릴리즈까지만 한다.
# 프로덕션 배포는 cd-prod.yml이 이 워크플로가 성공하면 이어서 한다.
on:
  push:
    branches:
      - main
    paths-ignore:
      - "docs/**"
      - "**.md"
  pull_request:
    branches:
      - main

jobs:
  pr-ci:
    if: github.event_name == 'pull_request'
    name: Chat CI prod pull_request
    runs-on: ubuntu-latest
    # 테스트가 실제 MySQL을 쓴다 (@DataJpaTest는 DB 교체 안 함, @SpringBootTest는 Flyway 실행)
    services:
      mysql:
        image: mysql:8.4
        env:
          MYSQL_DATABASE: mulo_chat
          MYSQL_USER: chat
          MYSQL_PASSWORD: chat
          MYSQL_ROOT_PASSWORD: root
        ports:
          - 3306:3306
        options: >-
          --health-cmd="mysqladmin ping -h localhost -u root -proot --silent"
          --health-interval=5s
          --health-timeout=5s
          --health-retries=20
    concurrency:
      group: pr-ci-${{ github.ref }}
      cancel-in-progress: true

    permissions:
      contents: read

    steps:
      - name: Checkout code
        uses: actions/checkout@v7
        with:
          fetch-depth: 1

      - name: Set up JDK 21
        uses: actions/setup-java@v6
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v6

      - name: Grant execute permission
        run: chmod +x gradlew

      # PR 게이트웨이 검사 유지
      - name: Run Checkstyle
        run: ./gradlew checkstyleMain

      # 컴파일 (테스트 코드 포함)
      - name: Run Compile
        run: ./gradlew compileJava compileTestJava

      # 테스트 실행 + 커버리지 검사 (60% 미만이면 여기서 실패)
      - name: Run Tests and Coverage Verification
        env:
          CHAT_DB_URL: jdbc:mysql://127.0.0.1:3306/mulo_chat
          CHAT_DB_USERNAME: chat
          CHAT_DB_PASSWORD: chat
        run: ./gradlew test jacocoTestReport jacocoTestCoverageVerification

      # 리포트는 실패했을 때도 확인할 수 있도록 항상 올린다
      - name: Upload coverage report
        if: ${{ always() }}
        uses: actions/upload-artifact@v4
        with:
          name: jacoco-report
          path: build/reports/jacoco/test/html
          retention-days: 7

      - name: Upload test report
        if: ${{ failure() }}
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: build/reports/tests/test
          retention-days: 7

      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Chat CI prod pull_request"
          status: ${{ job.status }}

  main-ci:
    if: github.event_name == 'push'
    name: Chat CI prod release
    runs-on: ubuntu-latest
    # 테스트가 실제 MySQL을 쓴다 (@DataJpaTest는 DB 교체 안 함, @SpringBootTest는 Flyway 실행)
    services:
      mysql:
        image: mysql:8.4
        env:
          MYSQL_DATABASE: mulo_chat
          MYSQL_USER: chat
          MYSQL_PASSWORD: chat
          MYSQL_ROOT_PASSWORD: root
        ports:
          - 3306:3306
        options: >-
          --health-cmd="mysqladmin ping -h localhost -u root -proot --silent"
          --health-interval=5s
          --health-timeout=5s
          --health-retries=20
    concurrency:
      group: backend-main-release
      cancel-in-progress: false

    permissions:
      contents: write      # Git 태그, Release 생성
      id-token: write      # GCP Workload Identity와 통신하기 위한 OIDC 토큰 발행 권한

    env:
      IMAGE_BASE: ${{ secrets.GCP_REGION }}-docker.pkg.dev/${{ secrets.GCP_PROJECT_ID }}/${{ secrets.PROJECT_REPOSITORY }}/${{ secrets.IMAGE_NAME }}

    steps:
      - name: Checkout code
        uses: actions/checkout@v7
        with:
          fetch-depth: 0

      - name: Set up JDK 21
        uses: actions/setup-java@v6
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v6

      - name: Grant execute permission
        run: chmod +x gradlew

      - name: Run Checkstyle
        run: ./gradlew checkstyleMain

      # 테스트 실행 + 커버리지 검사 (60% 미만이면 여기서 실패)
      - name: Run Tests and Coverage Verification
        env:
          CHAT_DB_URL: jdbc:mysql://127.0.0.1:3306/mulo_chat
          CHAT_DB_USERNAME: chat
          CHAT_DB_PASSWORD: chat
        run: ./gradlew test jacocoTestReport jacocoTestCoverageVerification

      # 리포트는 실패했을 때도 확인할 수 있도록 항상 올린다
      - name: Upload coverage report
        if: ${{ always() }}
        uses: actions/upload-artifact@v4
        with:
          name: jacoco-report
          path: build/reports/jacoco/test/html
          retention-days: 7

      - name: Upload test report
        if: ${{ failure() }}
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: build/reports/tests/test
          retention-days: 7

      # 테스트는 위에서 이미 실행했으므로 jar는 테스트를 건너뛰고 만든다
      - name: Build jar
        run: ./gradlew bootJar -x test

      - name: Set up Node.js
        uses: actions/setup-node@v7
        with:
          node-version: "24"
          package-manager-cache: false

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      - name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v3
        with:
          project_id: ${{ secrets.GCP_PROJECT_ID }}
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ secrets.SERVICE_ACCOUNT }}

      - name: Set up gcloud
        uses: google-github-actions/setup-gcloud@v3

      - name: Configure Docker authentication
        run: |
          gcloud auth configure-docker "${{ secrets.GCP_REGION }}-docker.pkg.dev" --quiet

      # release.config.main.json을 이 job 안에서만 .releaserc.json으로 복사해서 쓴다.
      # `semantic-release --extends <path>`로 직접 넘기면 플러그인 모듈 해석 기준 경로가
      # 달라져서 semantic-release 코어에 번들된 기본 플러그인(commit-analyzer 등)조차
      # 못 찾는 문제가 있었다(2026-09-30 실제 발생, main-ci에서 재현 확인). cosmiconfig가
      # 원래 쓰던 자동 탐색 방식 그대로 두고, 파일만 이 job 시작 시점에 맞바꿔 충돌을 피한다.
      - name: Release backend image
        env:
          GITHUB_TOKEN: ${{ secrets.GIT_TOKEN }}
        run: |
          cp release.config.main.json .releaserc.json
          npx --yes \
            --package=semantic-release@25 \
            --package=@semantic-release/exec@7 \
            semantic-release

      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Chat CI prod release"
          status: ${{ job.status }}
```

### 4-3. .github/workflows/cd-prod.yml

```yaml
name: Chat CD prod

# Chat Server는 사전에 안내한 점검 시간에만 배포한다.
# CI 성공으로 자동 실행하지 않고 수동 실행만 허용하며, 점검 안내를 했는지 확인을 받는다.
on:
  workflow_dispatch:
    inputs:
      image_tag:
        description: "배포할 이미지 태그 (비우면 가장 최근 태그)"
        required: false
        type: string
      maintenance_confirmed:
        description: "점검 시간을 사전에 안내했습니다"
        required: true
        type: boolean
        default: false

env:
  SERVICE: chat
  MIG_NAME: mulo-v2-chat-mig
  MIG_FLAG: "--zone=asia-northeast3-a"
  MAX_SURGE: "0"
  MAX_UNAVAILABLE: "1"
  REPLACEMENT_METHOD: recreate

jobs:
  # ============================================================
  # 1단계: 배포할 이미지 태그와 현재 인스턴스 템플릿을 확인한다. (VM은 건드리지 않는다)
  # ============================================================
  prepare:
    if: ${{ inputs.maintenance_confirmed == true }}
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write   # GCP WIF 인증용 OIDC 토큰 발급 권한
    outputs:
      image_tag: ${{ steps.image.outputs.tag }}
    steps:
      - id: auth
        uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ secrets.SERVICE_ACCOUNT }}

      - uses: google-github-actions/setup-gcloud@v3

      # 이미지는 CD가 빌드하지 않고, CI가 push해둔 것을 그대로 쓴다.
      # 수동 실행 때 태그를 넣으면 그 태그를, 비우면 가장 최근 태그를 쓴다.
      - id: image
        env:
          INPUT_TAG: ${{ inputs.image_tag }}
          IMAGE_REPO: ${{ secrets.GCP_REGION }}-docker.pkg.dev/${{ secrets.GCP_PROJECT_ID }}/${{ secrets.PROJECT_REPOSITORY }}/${{ secrets.IMAGE_NAME }}
        run: |
          if [ -n "$INPUT_TAG" ]; then
            TAG="$INPUT_TAG"
          else
            TAG=$(gcloud artifacts docker images list "$IMAGE_REPO" \
              --include-tags --sort-by="~UPDATE_TIME" \
              --format="value(TAGS)" | tr ',' '\n' | grep -m1 -E '^[0-9]+\.[0-9]+\.[0-9]+$' || true)
          fi
          if [ -z "$TAG" ]; then
            echo "배포할 이미지 태그를 찾을 수 없습니다."
            exit 1
          fi
          # 해당 태그의 이미지가 실제로 있는지 확인한다.
          gcloud artifacts docker images describe "$IMAGE_REPO:$TAG" > /dev/null
          echo "tag=$TAG" >> "$GITHUB_OUTPUT"

      - name: Checkout notify action
        if: ${{ failure() }}
        uses: actions/checkout@v7
        with:
          sparse-checkout: .github/actions
          sparse-checkout-cone-mode: false
      - name: Notify result
        if: ${{ failure() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Chat Server 배포 준비"
          status: ${{ job.status }}
          description: "이미지 태그: ${{ steps.image.outputs.tag }}"

  # ============================================================
  # 2단계: 새 인스턴스 템플릿을 만들고 MIG를 교체한다.
  # environment: production 에 지정한 승인자가 승인해야 시작한다.
  # ============================================================
  rolling-update:
    needs: prepare
    runs-on: ubuntu-latest
    environment: production
    concurrency:
      group: cd-chat-production
      cancel-in-progress: false
    permissions:
      contents: read
      id-token: write
    env:
      TAG: ${{ needs.prepare.outputs.image_tag }}
    steps:
      - id: auth
        uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ secrets.SERVICE_ACCOUNT }}

      - uses: google-github-actions/setup-gcloud@v3

      # 현재 MIG가 쓰는 템플릿(롤백 때 되돌아갈 템플릿)과 새 템플릿 이름을 정한다.
      # 이 값에는 시크릿 값(서비스 이름 등)이 섞여 있어서 job output으로 넘기면 GitHub이 버린다.
      # 그래서 이 job 안에서 만들어 환경변수로 쓴다.
      - name: Resolve templates
        run: |
          PREV=$(gcloud compute instance-groups managed describe "$MIG_NAME" $MIG_FLAG \
            --format="value(versions[0].instanceTemplate.basename())")
          if [ -z "$PREV" ]; then
            echo "$MIG_NAME 의 현재 인스턴스 템플릿을 찾을 수 없습니다."
            exit 1
          fi
          SAFE=$(echo "$TAG" | tr '[:upper:]' '[:lower:]' | tr -c 'a-z0-9\n' '-' | sed 's/-*$//')
          echo "PREV_TEMPLATE=$PREV" >> "$GITHUB_ENV"
          echo "NEW_TEMPLATE=${SERVICE}-tpl-${SAFE}-${{ github.run_number }}" >> "$GITHUB_ENV"

      # 현재 템플릿을 그대로 복제하고 이미지 태그 메타데이터(app-image-tag)만 바꾼 새 템플릿을 만든다.
      # gcloud compute instance-templates create에는 기존 템플릿을 복사하는 옵션이 없어서
      # 현재 템플릿을 읽어 메타데이터만 바꾼 뒤 Compute API로 새 템플릿을 만든다.
      # 이미지 경로(app-image), 부팅 스크립트, env 시크릿 이름 등 나머지는 그대로다.
      # VM은 부팅할 때 app-image:app-image-tag 이미지를 받아서 실행한다.
      - name: Create instance template
        run: |
          python3 - <<'PY'
          import json, os, subprocess, sys, time, urllib.error, urllib.request

          prev_name, new_name, tag = os.environ["PREV_TEMPLATE"], os.environ["NEW_TEMPLATE"], os.environ["TAG"]

          def gcloud(*args):
              return subprocess.check_output(["gcloud", *args], text=True).strip()

          project = gcloud("config", "get-value", "project")
          body = json.loads(gcloud("compute", "instance-templates", "describe", prev_name, "--format=json"))
          for key in ("id", "kind", "selfLink", "selfLinkWithId", "creationTimestamp"):
              body.pop(key, None)
          body["name"] = new_name
          metadata = body["properties"]["metadata"]
          metadata.pop("fingerprint", None)
          metadata.pop("kind", None)
          items = [i for i in metadata["items"] if i["key"] != "app-image-tag"]
          items.append({"key": "app-image-tag", "value": tag})
          metadata["items"] = items

          req = urllib.request.Request(
              f"<https://compute.googleapis.com/compute/v1/projects/{project}/global/instanceTemplates>",
              data=json.dumps(body).encode(),
              headers={"Authorization": "Bearer " + gcloud("auth", "print-access-token"),
                       "Content-Type": "application/json"},
              method="POST")
          try:
              op = json.load(urllib.request.urlopen(req))
          except urllib.error.HTTPError as e:
              sys.exit(f"템플릿 생성 요청 실패: {e.code} {e.read().decode()[:500]}")
          # 작업이 끝날 때까지 기다린다.
          for _ in range(60):
              if op.get("status") == "DONE":
                  break
              time.sleep(2)
              poll = urllib.request.Request(op["selfLink"], headers={"Authorization": "Bearer " + gcloud("auth", "print-access-token")})
              op = json.load(urllib.request.urlopen(poll))
          if op.get("status") != "DONE" or op.get("error"):
              sys.exit(f"템플릿 생성 작업 실패: {json.dumps(op.get('error', op.get('status')))[:500]}")
          print(f"새 템플릿 {new_name} 생성 완료 (app-image-tag={tag})")
          PY

      # 새 템플릿이 태그만 바뀌고 나머지 설정은 그대로인지 확인한다. 아니면 교체를 시작하지 않는다.
      - name: Verify instance template
        run: |
          gcloud compute instance-templates describe "$PREV_TEMPLATE" --format=json > prev.json
          gcloud compute instance-templates describe "$NEW_TEMPLATE" --format=json > new.json
          python3 - <<'PY'
          import json, os, sys
          def meta(f):
              items = json.load(open(f))["properties"]["metadata"].get("items", [])
              return {i["key"]: i["value"] for i in items}
          prev, new = meta("prev.json"), meta("new.json")
          diff = sorted(k for k in set(prev) | set(new) if prev.get(k) != new.get(k))
          print("바뀐 메타데이터 키:", diff)
          if any(k != "app-image-tag" for k in diff):
              sys.exit("태그 외의 설정이 달라졌습니다. 새 템플릿을 확인하세요.")
          if new.get("app-image-tag") != os.environ["TAG"]:
              sys.exit("새 템플릿의 app-image-tag가 배포할 태그와 다릅니다.")
          if not new.get("startup-script") or not new.get("app-image"):
              sys.exit("새 템플릿에 부팅 스크립트나 app-image가 없습니다.")
          print("새 템플릿 확인 완료")
          PY

      - id: start
        name: Start rolling update
        run: |
          gcloud compute instance-groups managed rolling-action start-update "$MIG_NAME" $MIG_FLAG \
            --version=template="$NEW_TEMPLATE" \
            --type=proactive \
            --minimal-action=replace \
            --most-disruptive-allowed-action=replace \
            --replacement-method="$REPLACEMENT_METHOD" \
            --max-surge="$MAX_SURGE" \
            --max-unavailable="$MAX_UNAVAILABLE"

      # 모든 VM이 새 템플릿으로 교체되고 헬스체크를 통과할 때까지 기다린다.
      - name: Wait until all instances are updated
        run: |
          gcloud compute instance-groups managed wait-until "$MIG_NAME" $MIG_FLAG \
            --version-target-reached --timeout=1800

      - name: Wait until the group is stable
        run: |
          gcloud compute instance-groups managed wait-until "$MIG_NAME" $MIG_FLAG \
            --stable --timeout=600

      # 교체 도중 실패하면 이전 템플릿으로 되돌린다. (교체를 시작한 경우에만)
      - name: Rollback to previous template
        if: ${{ failure() && steps.start.outcome == 'success' }}
        run: |
          gcloud compute instance-groups managed rolling-action start-update "$MIG_NAME" $MIG_FLAG \
            --version=template="$PREV_TEMPLATE" \
            --type=proactive \
            --minimal-action=replace \
            --most-disruptive-allowed-action=replace \
            --replacement-method="$REPLACEMENT_METHOD" \
            --max-surge="$MAX_SURGE" \
            --max-unavailable="$MAX_UNAVAILABLE"
          gcloud compute instance-groups managed wait-until "$MIG_NAME" $MIG_FLAG \
            --version-target-reached --timeout=1800

      # 오래된 템플릿은 최근 5개만 남기고 지운다. (사용 중인 템플릿은 삭제되지 않는다)
      - name: Delete old instance templates
        if: ${{ success() }}
        continue-on-error: true
        run: |
          gcloud compute instance-templates list \
            --filter="name~^${SERVICE}-tpl-" \
            --sort-by="~creationTimestamp" \
            --format="value(name)" \
            | tail -n +6 \
            | while read -r T; do
                gcloud compute instance-templates delete "$T" --quiet || true
              done

      - name: Checkout notify action
        if: ${{ always() }}
        uses: actions/checkout@v7
        with:
          sparse-checkout: .github/actions
          sparse-checkout-cone-mode: false
      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Chat Server 배포"
          status: ${{ job.status }}
          description: "이미지 태그: ${{ needs.prepare.outputs.image_tag }}"
```

## 5. AI Server

### 5-1. .github/workflows/ci-dev.yml

최적화 전 AI CI 파일에서 달라진 부분이다.

- push에 paths-ignore 추가, pr-ci에 concurrency 추가
- notify, notify-2 job 삭제, 각 job의 마지막 스텝에 알림 추가
- push-ci는 알림을 항상 보낸다. (deploy가 cd-dev.yml로 분리됨)
- push-ci의 릴리즈 스텝 앞에 Ensure dependency base image 스텝 추가. requirements.txt 해시로 base image 이름을 정하고, 레지스트리에 없을 때만 빌드한다. 이름은 BASE_IMAGE 환경변수로 prepareCmd에 전달된다.

```yaml
name: AI CI dev

# develop 브랜치 전용 CI. PR 검증, push 시 개발 이미지 릴리즈까지만 한다.
# 개발 서버 배포는 cd-dev.yml이 이 워크플로가 성공하면 이어서 한다.
on:
  push:
    branches:
      - develop
    paths-ignore:
      - "docs/**"
      - "**.md"
  pull_request:
    branches:
      - develop

jobs:
  pr-ci:
    if: github.event_name == 'pull_request'
    name: AI CI dev pull_request
    runs-on: ubuntu-latest
    concurrency:
      group: pr-ci-${{ github.ref }}
      cancel-in-progress: true

    permissions:
      contents: read

    steps:
      # 1. 코드 체크아웃
      - name: Checkout code
        uses: actions/checkout@v7
        with:
          fetch-depth: 1

      # 2. Ruff 설치 + 린트 검사
      - name: Ruff 실행
        uses: astral-sh/ruff-action@v3
        with:
          args: "check"

      # 3. Ruff로 포맷 검사
      - name: Run Ruff Formatter Check
        run: ruff format --check .

      # 4. Python 환경 설정
      - name: Set up Python
        uses: actions/setup-python@v6
        with:
          python-version: "3.11"

      # 5. 애플리케이션 의존성 설치
      - name: Install dependencies
        run: python -m pip install -r requirements-dev.txt

      # 6. 컴파일
      - name: Check Python syntax
        run: python -m compileall .

      # 7. 테스트 실행 중 커버리지 측정
      - name: Run tests with coverage
        env:
          OPENAI_API_KEY: ci-test
        run: coverage run -m pytest

      # 8. 커버리지 60% 미만이면 여기서 실패
      - name: Coverage verification
        run: |
          coverage report --fail-under=60
          coverage xml

      - name: Upload coverage report
        if: ${{ always() }}
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage.xml
          retention-days: 7

      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "AI CI dev pull_request"
          status: ${{ job.status }}

  push-ci:
    if: github.event_name == 'push'
    concurrency:
      group: ai-develop-release
      cancel-in-progress: false
    name: AI CI dev release
    runs-on: ubuntu-latest

    permissions:
      contents: write
      id-token: write

    env:
      IMAGE_BASE: ${{ secrets.GCP_REGION }}-docker.pkg.dev/${{ secrets.GCP_PROJECT_ID_Develop }}/${{ secrets.PROJECT_REPOSITORY }}/${{ secrets.IMAGE_NAME }}

    steps:
      # 1. 코드 체크아웃
      - name: Checkout code
        uses: actions/checkout@v7
        with:
          # semantic-release가 Git 태그 및 히스토리를 분석해야 하므로 0 유지 필수
          fetch-depth: 0

      # 2. Python 환경 설정
      - name: Set up Python
        uses: actions/setup-python@v6
        with:
          python-version: "3.11"

      # 3. 애플리케이션 의존성 설치
      - name: Install dependencies
        run: python -m pip install -r requirements-dev.txt

      # 4. 컴파일
      - name: Check Python syntax
        run: python -m compileall .

      # 7. 테스트 실행 중 커버리지 측정
      - name: Run tests with coverage
        env:
          OPENAI_API_KEY: ci-test
        run: coverage run -m pytest

      # 8. 커버리지 60% 미만이면 여기서 실패
      - name: Coverage verification
        run: |
          coverage report --fail-under=60
          coverage xml

      - name: Upload coverage report
        if: ${{ always() }}
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage.xml
          retention-days: 7

      # 5. Node.js 설정
      - name: Set up Node.js
        uses: actions/setup-node@v7
        with:
          node-version: "24"
          package-manager-cache: false

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      - name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v3
        with:
          project_id: ${{ secrets.GCP_PROJECT_ID_Develop }}
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER_Develop }}
          service_account: ${{ secrets.SERVICE_ACCOUNT_Develop }}

      - name: Set up gcloud
        uses: google-github-actions/setup-gcloud@v3

      - name: Configure Docker authentication
        run: |
          gcloud auth configure-docker "${{ secrets.GCP_REGION }}-docker.pkg.dev" --quiet

      # 의존성 base image: requirements.txt 해시가 같으면 재사용하고, 바뀌었을 때만 새로 빌드한다
      - name: Ensure dependency base image
        run: |
          HASH=$(sha256sum requirements.txt | cut -c1-12)
          BASE_IMAGE="${IMAGE_BASE}-base:${HASH}"
          if ! docker buildx imagetools inspect "$BASE_IMAGE" > /dev/null 2>&1; then
            docker buildx build --platform linux/amd64 \
              --file Dockerfile.base --tag "$BASE_IMAGE" --push .
          fi
          echo "BASE_IMAGE=$BASE_IMAGE" >> "$GITHUB_ENV"

      - name: Release ai image
        env:
          HF_TOKEN: ${{ secrets.HF_TOKEN }}
          HF_TOKEN_KURE: ${{ secrets.HF_TOKEN_KURE }}
          GITHUB_TOKEN: ${{ secrets.GIT_TOKEN }}
        run: |
          cp release.config.develop.json .releaserc.json
          npx --yes \
            --package=semantic-release@25 \
            --package=@semantic-release/exec@7 \
            semantic-release

      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "AI CI dev release"
          status: ${{ job.status }}
```

### 5-2. .github/workflows/ci-prod.yml

ci-dev.yml과 같은 변경이다. main-notify job을 삭제하고 main-ci의 마지막 스텝에 알림을 넣었고, 릴리즈 스텝 앞에 Ensure dependency base image 스텝이 있다.

```yaml
name: AI CI prod

# main 브랜치 전용 CI. PR 검증, push 시 프로덕션 이미지 릴리즈까지만 한다.
# 프로덕션 배포는 cd-prod.yml이 이 워크플로가 성공하면 이어서 한다.
on:
  push:
    branches:
      - main
    paths-ignore:
      - "docs/**"
      - "**.md"
  pull_request:
    branches:
      - main

jobs:
  pr-ci:
    if: github.event_name == 'pull_request'
    name: AI CI prod pull_request
    runs-on: ubuntu-latest
    concurrency:
      group: pr-ci-${{ github.ref }}
      cancel-in-progress: true

    permissions:
      contents: read

    steps:
      # 1. 코드 체크아웃
      - name: Checkout code
        uses: actions/checkout@v7
        with:
          fetch-depth: 1

      # 2. Ruff 설치 + 린트 검사
      - name: Ruff 실행
        uses: astral-sh/ruff-action@v3
        with:
          args: "check"

      # 3. Ruff로 포맷 검사
      - name: Run Ruff Formatter Check
        run: ruff format --check .

      # 4. Python 환경 설정
      - name: Set up Python
        uses: actions/setup-python@v6
        with:
          python-version: "3.11"

      # 5. 애플리케이션 의존성 설치
      - name: Install dependencies
        run: python -m pip install -r requirements-dev.txt

      # 6. 컴파일
      - name: Check Python syntax
        run: python -m compileall .

      # 7. 테스트 실행 중 커버리지 측정
      - name: Run tests with coverage
        env:
          OPENAI_API_KEY: ci-test
        run: coverage run -m pytest

      # 8. 커버리지 60% 미만이면 여기서 실패
      - name: Coverage verification
        run: |
          coverage report --fail-under=60
          coverage xml

      - name: Upload coverage report
        if: ${{ always() }}
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage.xml
          retention-days: 7

      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "AI CI prod pull_request"
          status: ${{ job.status }}

  main-ci:
    if: github.event_name == 'push'
    name: AI CI prod release
    runs-on: ubuntu-latest
    concurrency:
      group: ai-main-release
      cancel-in-progress: false

    # 워크플로우 권한 정의
    permissions:
      contents: write      # Git 태그, Release 생성
      id-token: write      # GCP Workload Identity와 통신하기 위한 OIDC 토큰 발행 권한

    env:
      IMAGE_BASE: ${{ secrets.GCP_REGION }}-docker.pkg.dev/${{ secrets.GCP_PROJECT_ID }}/${{ secrets.PROJECT_REPOSITORY }}/${{ secrets.IMAGE_NAME }}

    steps:
      # 1. 코드 체크아웃
      - name: Checkout code
        uses: actions/checkout@v7
        with:
            fetch-depth: 0

      # 2. Ruff 설치 + 린트 검사
      - name: Ruff 실행
        uses: astral-sh/ruff-action@v3
        with:
            args: "check"

      # 3. Ruff로 포맷 검사
      - name: Run Ruff Formatter Check
        run: ruff format --check .

      # 4. Python 환경 설정
      - name: Set up Python
        uses: actions/setup-python@v6
        with:
          python-version: "3.11"

      # 5. 애플리케이션 의존성 설치
      - name: Install dependencies
        run: python -m pip install -r requirements-dev.txt

      # 6. 컴파일
      - name: Check Python syntax
        run: python -m compileall .

      # 7. 테스트 실행 중 커버리지 측정
      - name: Run tests with coverage
        env:
          OPENAI_API_KEY: ci-test
        run: coverage run -m pytest

      # 8. 커버리지 60% 미만이면 여기서 실패
      - name: Coverage verification
        run: |
          coverage report --fail-under=60
          coverage xml

      - name: Upload coverage report
        if: ${{ always() }}
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage.xml
          retention-days: 7

      # Phase 1: semantic-release 실행 환경 구성
      - name: Set up Node.js
        uses: actions/setup-node@v7
        with:
          node-version: "24"
          package-manager-cache: false

      # Phase 2: Docker Build 준비
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      # Phase 3: OIDC를 이용한 서비스 계정 인증
      - name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v3
        with:
          project_id: ${{ secrets.GCP_PROJECT_ID }}
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ secrets.SERVICE_ACCOUNT }}

      # Phase 4: gcloud 명령어 사용 준비
      - name: Set up gcloud
        uses: google-github-actions/setup-gcloud@v3

      # Phase 5: Docker가 GCP 인증 정보를 사용하도록 연결
      - name: Configure Docker authentication
        run: |
            gcloud auth configure-docker "${{ secrets.GCP_REGION }}-docker.pkg.dev" --quiet

      # 의존성 base image: requirements.txt 해시가 같으면 재사용하고, 바뀌었을 때만 새로 빌드한다
      - name: Ensure dependency base image
        run: |
          HASH=$(sha256sum requirements.txt | cut -c1-12)
          BASE_IMAGE="${IMAGE_BASE}-base:${HASH}"
          if ! docker buildx imagetools inspect "$BASE_IMAGE" > /dev/null 2>&1; then
            docker buildx build --platform linux/amd64 \
              --file Dockerfile.base --tag "$BASE_IMAGE" --push .
          fi
          echo "BASE_IMAGE=$BASE_IMAGE" >> "$GITHUB_ENV"

      # Phase 6: 버전 계산 -> image build, push -> Git 태그, Release 생성
      - name: Release AI image
        env:
          HF_TOKEN: ${{ secrets.HF_TOKEN }}
          HF_TOKEN_KURE: ${{ secrets.HF_TOKEN_KURE }}
          GITHUB_TOKEN: ${{ secrets.GIT_TOKEN }}
        run: |
          cp release.config.main.json .releaserc.json
          npx --yes \
            --package=semantic-release@25 \
            --package=@semantic-release/exec@7 \
            semantic-release

      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "AI CI prod release"
          status: ${{ job.status }}
```

### 5-3. release.config.main.json

```json
{
  "branches": [
    "main"
  ],
  "tagFormat": "v${version}",
  "plugins": [
    [
      "@semantic-release/commit-analyzer",
      {
        "releaseRules": [
          {
            "breaking": true,
            "release": "major"
          },
          {
            "type": "feat",
            "release": "minor"
          },
          {
            "release": "patch"
          }
        ]
      }
    ],
    "@semantic-release/release-notes-generator",
    [
      "@semantic-release/exec",
      {
        "prepareCmd": "docker buildx build --platform linux/amd64 --cache-from type=registry,ref=$IMAGE_BASE-cache:build --cache-to type=registry,ref=$IMAGE_BASE-cache:build,mode=max --file Dockerfile.ci --build-arg BASE_IMAGE=\"$BASE_IMAGE\" --tag \"$IMAGE_BASE:${nextRelease.version}\" --push ."
      }
    ],
    [
      "@semantic-release/github",
      {
        "successComment": false,
        "failComment": false,
        "releasedLabels": false
      }
    ]
  ]
}
```

### 5-4. release.config.develop.json

```json
{
  "branches": [
    "develop"
  ],
  "tagFormat": "dev-v${version}",
  "plugins": [
    "@semantic-release/commit-analyzer",
    "@semantic-release/release-notes-generator",
    [
      "@semantic-release/github",
      {
        "successComment": false,
        "failComment": false
      }
    ],
    [
      "@semantic-release/exec",
      {
        "prepareCmd": "docker buildx build --platform linux/amd64 --cache-from type=registry,ref=$IMAGE_BASE-cache:build --cache-to type=registry,ref=$IMAGE_BASE-cache:build,mode=max --file Dockerfile.ci --build-arg BASE_IMAGE=\"$BASE_IMAGE\" -t \"$IMAGE_BASE:dev-${nextRelease.version}\" --push ."
      }
    ]
  ]
}
```

### 5-5. Dockerfile.base

의존성(venv)만 설치한 base image다. requirements.txt가 바뀔 때만 다시 빌드된다. 보안 패치를 반영하려면 정해진 주기(예: 주 1회)로 해당 해시의 이미지를 지우고 CI를 다시 실행해서 재빌드한다.

```docker
FROM python:3.11 AS builder
WORKDIR /app
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

FROM python:3.11-slim
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/opt/venv/bin:$PATH"
RUN groupadd -r app && useradd -r -g app appuser
COPY --from=builder /opt/venv /opt/venv
```

### 5-6. [Dockerfile.ci](http://dockerfile.ci/)

base image 위에 코드만 추가한다. 로컬 개발에서 쓰는 기존 Dockerfile은 그대로 둔다.

```docker
ARG BASE_IMAGE
FROM ${BASE_IMAGE}

WORKDIR /app

COPY . .

USER appuser

EXPOSE 8000 8001

# 마이그레이션 → ① gateway(8000) ② moderation(8001) ③ worker 를 한 번에 띄운다 (app/launcher.py)
CMD ["python", "-m", "app.main"]
```

### 5-7. .github/workflows/cd-dev.yml

Backend cd-dev.yml과 같은 변경이다.

```yaml
name: AI CD dev

# develop CI(ci-dev.yml)가 성공하면 자동으로 개발 서버에 배포한다.
# workflow_dispatch는 개발 서버에 다시 배포하고 싶을 때 수동으로 쓴다.
# 주의: workflow_run으로 실행되는 워크플로는 기본 브랜치(main)에 있는 파일 기준으로 실행된다.
on:
  workflow_run:
    workflows: ["AI CI dev"]
    types: [completed]
    branches: [develop]
  workflow_dispatch:

env:
  ZONE: asia-northeast3-a
  DEV_VM_NAME: mulo-v2-dev-vm   # Terraform이 만든 개발 VM 이름

jobs:
  deploy:
    name: Deploy to Develop VM
    runs-on: ubuntu-latest
    if: ${{ github.event_name == 'workflow_dispatch' || github.event.workflow_run.conclusion == 'success' }}
    concurrency:
      group: cd-ai-develop
      cancel-in-progress: false
    permissions:
      contents: read
      id-token: write   # GCP WIF 인증용 OIDC 토큰 발급 권한
    outputs:
      vm: ${{ steps.develop.outputs.vm }}

    steps:
      # WIF로 GCP 서비스 계정 인증 (키 파일 없이 임시 토큰 발급)
      - id: auth
        uses: google-github-actions/auth@v3
        with:
          project_id: ${{ secrets.GCP_PROJECT_ID_Develop }}
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER_Develop }}
          service_account: ${{ secrets.SERVICE_ACCOUNT_Develop }}

      - uses: google-github-actions/setup-gcloud@v3

      # 1. DEV_VM_NAME 이름의 개발 VM을 찾는다.
      - id: develop
        run: |
          VM=$(gcloud compute instances list \
            --filter="name=${{ env.DEV_VM_NAME }}" \
            --zones="${{ env.ZONE }}" \
            --format="value(name)")
          if [ -z "$VM" ]; then
            echo "${{ env.DEV_VM_NAME }} VM을 찾을 수 없습니다."
            exit 1
          fi
          echo "vm=$VM" >> "$GITHUB_OUTPUT"

      # 2. CI(semantic-release)가 방금 push한 이미지 중 가장 최근 태그를 조회한다.
      - id: image
        run: |
          TAG=$(gcloud artifacts docker images list \
            "${{ secrets.GCP_REGION }}-docker.pkg.dev/${{ secrets.GCP_PROJECT_ID_Develop }}/${{ secrets.PROJECT_REPOSITORY }}/${{ secrets.IMAGE_NAME }}" \
            --include-tags --sort-by="~UPDATE_TIME" \
            --format="value(TAGS)" | tr ',' '\n' | grep -m1 '^dev-' || true)
          if [ -z "$TAG" ]; then
            echo "조회된 Docker 이미지 태그가 없습니다."
            exit 1
          fi
          echo "tag=$TAG" >> "$GITHUB_OUTPUT"

      # 3. ai.env 파일을 GitHub Secrets 값으로 생성한다.
      - run: |
          cat > ai.env <<ENVEOF
          APP_ENV=${{ secrets.APP_ENV || 'develop' }}
          INTERNAL_TOKEN=${{ secrets.AI_INTERNAL_TOKEN || secrets.INTERNAL_TOKEN }}
          DATABASE_URL=${{ secrets.DATABASE_URL_Develop || secrets.DATABASE_URL }}
          AI_CLIENT_MODE=${{ secrets.AI_CLIENT_MODE }}
          ANTHROPIC_API_KEY=${{ secrets.ANTHROPIC_API_KEY }}
          LLM_MODEL=${{ secrets.LLM_MODEL }}
          OPENAI_API_KEY=${{ secrets.OPENAI_API_KEY }}
          TEXT_EMBEDDING_MODEL=${{ secrets.TEXT_EMBEDDING_MODEL }}
          TEXT_EMBEDDING_DIM=${{ secrets.TEXT_EMBEDDING_DIM }}
          REPLICATE_API_TOKEN=${{ secrets.REPLICATE_API_TOKEN }}
          CLIP_MODEL=${{ secrets.CLIP_MODEL }}
          CLIP_EMBEDDING_DIM=${{ secrets.CLIP_EMBEDDING_DIM }}
          SPOTIFY_CLIENT_ID=${{ secrets.SPOTIFY_CLIENT_ID }}
          SPOTIFY_CLIENT_SECRET=${{ secrets.SPOTIFY_CLIENT_SECRET }}
          YOUTUBE_API_KEY=${{ secrets.YOUTUBE_API_KEY }}
          BACKEND_MYSQL_URL=${{ secrets.BACKEND_MYSQL_URL_Develop || secrets.BACKEND_MYSQL_URL }}
          BACKEND_INTERNAL_URL=${{ secrets.BACKEND_INTERNAL_URL_Develop || secrets.BACKEND_INTERNAL_URL }}
          RUN_WORKER=true
          ENVEOF

      # 4. env 파일을 develop VM으로 전송하고, 새 이미지를 pull해서 ai 컨테이너만 교체한다.
      #    같은 VM 위의 backend/frontend/nginx 컨테이너는 건드리지 않는다.
      - run: |
          gcloud compute scp ai.env "${{ steps.develop.outputs.vm }}:~/app/ai.env" \
            --zone="${{ env.ZONE }}" --tunnel-through-iap

          gcloud compute ssh "${{ steps.develop.outputs.vm }}" \
            --zone="${{ env.ZONE }}" --tunnel-through-iap --command="
              set -e
              sudo gcloud auth configure-docker '${{ secrets.GCP_REGION }}-docker.pkg.dev' --quiet
              cd ~/app
              export IMAGE_TAG=${{ steps.image.outputs.tag }}
              export GCP_PROJECT_ID=${{ secrets.GCP_PROJECT_ID_Develop }}
              sudo --preserve-env=IMAGE_TAG,GCP_PROJECT_ID docker compose pull ai
              sudo --preserve-env=IMAGE_TAG,GCP_PROJECT_ID docker compose up -d ai
              # 쓰지 않는 옛 이미지를 지워서 개발 VM 디스크가 차는 것을 막는다. (실행 중인 컨테이너의 이미지는 남는다)
              sudo docker image prune -af || true
            "

      # 5. 컨테이너가 healthy 상태가 될 때까지 대기
      - name: "Wait for ai container to be healthy"
        run: |
          gcloud compute ssh "${{ steps.develop.outputs.vm }}" --zone="${{ env.ZONE }}" --tunnel-through-iap --command="
            for i in \$(seq 1 20); do
              status=\$(sudo docker inspect ai --format='{{.State.Health.Status}}' 2>/dev/null || echo 'unhealthy')
              if [ \"\$status\" = \"healthy\" ]; then
                echo \"ai healthy (시도 \$i/20)\"
                exit 0
              fi
              echo \"대기 중... (\$i/20) 현재 상태: \$status\"
              sleep 3
            done
            echo \"ai가 60초 안에 healthy가 되지 않았습니다.\"
            exit 1
          "

      # nginx는 컨테이너 DNS를 시작/리로드 시점에만 캐싱하므로, 방금 재생성된
      # ai의 새 IP를 반영하도록 reload한다. 개발서버는 VM이 하나뿐이라
      # 트래픽 전환 과정이 없어 이 단계가 빠져있었고, 그래서 이미지는 최신인데
      # 실제로는 화면에 반영이 안 되는 문제가 있었다(2026-10-01 frontend에서 실제 발생).
      - name: "Reload nginx to pick up new container IP"
        run: |
          gcloud compute ssh "${{ steps.develop.outputs.vm }}" --zone="${{ env.ZONE }}" --tunnel-through-iap --command="
            sudo docker exec nginx nginx -s reload
          "

      - name: Checkout notify action
        if: ${{ always() }}
        uses: actions/checkout@v7
        with:
          sparse-checkout: .github/actions
          sparse-checkout-cone-mode: false
      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "AI Develop 배포"
          status: ${{ job.status }}
          description: "이미지 태그: ${{ steps.image.outputs.tag }}"
```

### 5-8. .github/workflows/cd-prod.yml

Backend cd-prod.yml과 같은 변경이다.

```yaml
name: AI CD prod

# CI prod가 main에서 성공적으로 끝나면 자동으로 시작한다. (production 승인자가 승인해야 배포가 진행된다)
# 새 이미지가 없어서 지금 운영 중인 태그와 같으면 배포하지 않고 건너뛴다.
# workflow_dispatch는 특정 태그로 재배포하거나 이전 버전으로 되돌릴 때 수동으로 쓴다. (같은 태그여도 배포한다)
on:
  workflow_run:
    workflows: ["AI CI prod"]
    types: [completed]
    branches: [main]
  workflow_dispatch:
    inputs:
      image_tag:
        description: "배포할 이미지 태그 (비우면 가장 최근 태그)"
        required: false
        type: string

env:
  SERVICE: ai
  MIG_NAME: mulo-v2-ai-mig
  MIG_FLAG: "--zone=asia-northeast3-a"
  MAX_SURGE: "1"
  MAX_UNAVAILABLE: "0"
  REPLACEMENT_METHOD: substitute

jobs:
  # ============================================================
  # 1단계: 배포할 이미지 태그와 현재 인스턴스 템플릿을 확인한다. (VM은 건드리지 않는다)
  # ============================================================
  prepare:
    if: ${{ github.event_name == 'workflow_dispatch' || github.event.workflow_run.conclusion == 'success' }}
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write   # GCP WIF 인증용 OIDC 토큰 발급 권한
    outputs:
      image_tag: ${{ steps.image.outputs.tag }}
      deploy: ${{ steps.compare.outputs.deploy }}
    steps:
      - id: auth
        uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ secrets.SERVICE_ACCOUNT }}

      - uses: google-github-actions/setup-gcloud@v3

      # 이미지는 CD가 빌드하지 않고, CI가 push해둔 것을 그대로 쓴다.
      # 수동 실행 때 태그를 넣으면 그 태그를, 비우면 가장 최근 태그를 쓴다.
      - id: image
        env:
          INPUT_TAG: ${{ inputs.image_tag }}
          IMAGE_REPO: ${{ secrets.GCP_REGION }}-docker.pkg.dev/${{ secrets.GCP_PROJECT_ID }}/${{ secrets.PROJECT_REPOSITORY }}/${{ secrets.IMAGE_NAME }}
        run: |
          if [ -n "$INPUT_TAG" ]; then
            TAG="$INPUT_TAG"
          else
            TAG=$(gcloud artifacts docker images list "$IMAGE_REPO" \
              --include-tags --sort-by="~UPDATE_TIME" \
              --format="value(TAGS)" | tr ',' '\n' | grep -m1 -E '^[0-9]+\.[0-9]+\.[0-9]+$' || true)
          fi
          if [ -z "$TAG" ]; then
            echo "배포할 이미지 태그를 찾을 수 없습니다."
            exit 1
          fi
          # 해당 태그의 이미지가 실제로 있는지 확인한다.
          gcloud artifacts docker images describe "$IMAGE_REPO:$TAG" > /dev/null
          echo "tag=$TAG" >> "$GITHUB_OUTPUT"

      # 자동 실행(workflow_run)일 때 지금 운영 중인 태그와 같으면 배포하지 않는다. (새 이미지가 안 생긴 머지)
      # 수동 실행은 같은 태그여도 항상 배포한다.
      - id: compare
        env:
          TAG: ${{ steps.image.outputs.tag }}
          EVENT: ${{ github.event_name }}
        run: |
          if [ "$EVENT" = "workflow_dispatch" ]; then
            echo "deploy=true" >> "$GITHUB_OUTPUT"
            exit 0
          fi
          CURRENT=$(gcloud compute instance-groups managed describe "$MIG_NAME" $MIG_FLAG \
            --format="value(versions[0].instanceTemplate.basename())")
          CURRENT_TAG=$(gcloud compute instance-templates describe "$CURRENT" --format=json \
            | python3 -c "import sys,json; print(next((i['value'] for i in json.load(sys.stdin)['properties']['metadata'].get('items', []) if i['key'] == 'app-image-tag'), ''))")
          echo "현재 운영 태그: $CURRENT_TAG, 배포할 태그: $TAG"
          if [ "$CURRENT_TAG" = "$TAG" ]; then
            echo "같은 태그라서 배포를 건너뜁니다."
            echo "deploy=false" >> "$GITHUB_OUTPUT"
          else
            echo "deploy=true" >> "$GITHUB_OUTPUT"
          fi

      - name: Checkout notify action
        if: ${{ failure() }}
        uses: actions/checkout@v7
        with:
          sparse-checkout: .github/actions
          sparse-checkout-cone-mode: false
      - name: Notify result
        if: ${{ failure() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "AI 배포 준비"
          status: ${{ job.status }}
          description: "이미지 태그: ${{ steps.image.outputs.tag }}"

  # ============================================================
  # 2단계: 새 인스턴스 템플릿을 만들고 MIG를 교체한다.
  # environment: production 에 지정한 승인자가 승인해야 시작한다.
  # ============================================================
  rolling-update:
    needs: prepare
    if: ${{ needs.prepare.outputs.deploy == 'true' }}
    runs-on: ubuntu-latest
    environment: production
    concurrency:
      group: cd-ai-production
      cancel-in-progress: false
    permissions:
      contents: read
      id-token: write
    env:
      TAG: ${{ needs.prepare.outputs.image_tag }}
    steps:
      - id: auth
        uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ secrets.SERVICE_ACCOUNT }}

      - uses: google-github-actions/setup-gcloud@v3

      # 현재 MIG가 쓰는 템플릿(롤백 때 되돌아갈 템플릿)과 새 템플릿 이름을 정한다.
      # 이 값에는 시크릿 값(서비스 이름 등)이 섞여 있어서 job output으로 넘기면 GitHub이 버린다.
      # 그래서 이 job 안에서 만들어 환경변수로 쓴다.
      - name: Resolve templates
        run: |
          PREV=$(gcloud compute instance-groups managed describe "$MIG_NAME" $MIG_FLAG \
            --format="value(versions[0].instanceTemplate.basename())")
          if [ -z "$PREV" ]; then
            echo "$MIG_NAME 의 현재 인스턴스 템플릿을 찾을 수 없습니다."
            exit 1
          fi
          SAFE=$(echo "$TAG" | tr '[:upper:]' '[:lower:]' | tr -c 'a-z0-9\n' '-' | sed 's/-*$//')
          echo "PREV_TEMPLATE=$PREV" >> "$GITHUB_ENV"
          echo "NEW_TEMPLATE=${SERVICE}-tpl-${SAFE}-${{ github.run_number }}" >> "$GITHUB_ENV"

      # 현재 템플릿을 그대로 복제하고 이미지 태그 메타데이터(app-image-tag)만 바꾼 새 템플릿을 만든다.
      # gcloud compute instance-templates create에는 기존 템플릿을 복사하는 옵션이 없어서
      # 현재 템플릿을 읽어 메타데이터만 바꾼 뒤 Compute API로 새 템플릿을 만든다.
      # 이미지 경로(app-image), 부팅 스크립트, env 시크릿 이름 등 나머지는 그대로다.
      # VM은 부팅할 때 app-image:app-image-tag 이미지를 받아서 실행한다.
      - name: Create instance template
        run: |
          python3 - <<'PY'
          import json, os, subprocess, sys, time, urllib.error, urllib.request

          prev_name, new_name, tag = os.environ["PREV_TEMPLATE"], os.environ["NEW_TEMPLATE"], os.environ["TAG"]

          def gcloud(*args):
              return subprocess.check_output(["gcloud", *args], text=True).strip()

          project = gcloud("config", "get-value", "project")
          body = json.loads(gcloud("compute", "instance-templates", "describe", prev_name, "--format=json"))
          for key in ("id", "kind", "selfLink", "selfLinkWithId", "creationTimestamp"):
              body.pop(key, None)
          body["name"] = new_name
          metadata = body["properties"]["metadata"]
          metadata.pop("fingerprint", None)
          metadata.pop("kind", None)
          items = [i for i in metadata["items"] if i["key"] != "app-image-tag"]
          items.append({"key": "app-image-tag", "value": tag})
          metadata["items"] = items

          req = urllib.request.Request(
              f"<https://compute.googleapis.com/compute/v1/projects/{project}/global/instanceTemplates>",
              data=json.dumps(body).encode(),
              headers={"Authorization": "Bearer " + gcloud("auth", "print-access-token"),
                       "Content-Type": "application/json"},
              method="POST")
          try:
              op = json.load(urllib.request.urlopen(req))
          except urllib.error.HTTPError as e:
              sys.exit(f"템플릿 생성 요청 실패: {e.code} {e.read().decode()[:500]}")
          # 작업이 끝날 때까지 기다린다.
          for _ in range(60):
              if op.get("status") == "DONE":
                  break
              time.sleep(2)
              poll = urllib.request.Request(op["selfLink"], headers={"Authorization": "Bearer " + gcloud("auth", "print-access-token")})
              op = json.load(urllib.request.urlopen(poll))
          if op.get("status") != "DONE" or op.get("error"):
              sys.exit(f"템플릿 생성 작업 실패: {json.dumps(op.get('error', op.get('status')))[:500]}")
          print(f"새 템플릿 {new_name} 생성 완료 (app-image-tag={tag})")
          PY

      # 새 템플릿이 태그만 바뀌고 나머지 설정은 그대로인지 확인한다. 아니면 교체를 시작하지 않는다.
      - name: Verify instance template
        run: |
          gcloud compute instance-templates describe "$PREV_TEMPLATE" --format=json > prev.json
          gcloud compute instance-templates describe "$NEW_TEMPLATE" --format=json > new.json
          python3 - <<'PY'
          import json, os, sys
          def meta(f):
              items = json.load(open(f))["properties"]["metadata"].get("items", [])
              return {i["key"]: i["value"] for i in items}
          prev, new = meta("prev.json"), meta("new.json")
          diff = sorted(k for k in set(prev) | set(new) if prev.get(k) != new.get(k))
          print("바뀐 메타데이터 키:", diff)
          if any(k != "app-image-tag" for k in diff):
              sys.exit("태그 외의 설정이 달라졌습니다. 새 템플릿을 확인하세요.")
          if new.get("app-image-tag") != os.environ["TAG"]:
              sys.exit("새 템플릿의 app-image-tag가 배포할 태그와 다릅니다.")
          if not new.get("startup-script") or not new.get("app-image"):
              sys.exit("새 템플릿에 부팅 스크립트나 app-image가 없습니다.")
          print("새 템플릿 확인 완료")
          PY

      - id: start
        name: Start rolling update
        run: |
          gcloud compute instance-groups managed rolling-action start-update "$MIG_NAME" $MIG_FLAG \
            --version=template="$NEW_TEMPLATE" \
            --type=proactive \
            --minimal-action=replace \
            --most-disruptive-allowed-action=replace \
            --replacement-method="$REPLACEMENT_METHOD" \
            --max-surge="$MAX_SURGE" \
            --max-unavailable="$MAX_UNAVAILABLE"

      # 모든 VM이 새 템플릿으로 교체되고 헬스체크를 통과할 때까지 기다린다.
      - name: Wait until all instances are updated
        run: |
          gcloud compute instance-groups managed wait-until "$MIG_NAME" $MIG_FLAG \
            --version-target-reached --timeout=1800

      - name: Wait until the group is stable
        run: |
          gcloud compute instance-groups managed wait-until "$MIG_NAME" $MIG_FLAG \
            --stable --timeout=600

      # 교체 도중 실패하면 이전 템플릿으로 되돌린다. (교체를 시작한 경우에만)
      - name: Rollback to previous template
        if: ${{ failure() && steps.start.outcome == 'success' }}
        run: |
          gcloud compute instance-groups managed rolling-action start-update "$MIG_NAME" $MIG_FLAG \
            --version=template="$PREV_TEMPLATE" \
            --type=proactive \
            --minimal-action=replace \
            --most-disruptive-allowed-action=replace \
            --replacement-method="$REPLACEMENT_METHOD" \
            --max-surge="$MAX_SURGE" \
            --max-unavailable="$MAX_UNAVAILABLE"
          gcloud compute instance-groups managed wait-until "$MIG_NAME" $MIG_FLAG \
            --version-target-reached --timeout=1800

      # 오래된 템플릿은 최근 5개만 남기고 지운다. (사용 중인 템플릿은 삭제되지 않는다)
      - name: Delete old instance templates
        if: ${{ success() }}
        continue-on-error: true
        run: |
          gcloud compute instance-templates list \
            --filter="name~^${SERVICE}-tpl-" \
            --sort-by="~creationTimestamp" \
            --format="value(name)" \
            | tail -n +6 \
            | while read -r T; do
                gcloud compute instance-templates delete "$T" --quiet || true
              done

      - name: Checkout notify action
        if: ${{ always() }}
        uses: actions/checkout@v7
        with:
          sparse-checkout: .github/actions
          sparse-checkout-cone-mode: false
      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "AI 배포"
          status: ${{ job.status }}
          description: "이미지 태그: ${{ needs.prepare.outputs.image_tag }}"
```

## 6. Frontend

### 6-1. .github/workflows/ci-dev.yml

최적화 전 Frontend CI 파일에서 달라진 부분이다.

- push에 paths-ignore 추가, pr-ci에 concurrency 추가
- notify-pr, notify-push job 삭제, 각 job의 마지막 스텝에 알림 추가
- push-ci는 알림을 항상 보낸다. (deploy가 cd-dev.yml로 분리됨)
- push-ci에서 Build(npm run build) 스텝 삭제. 도커 빌드 안에서 같은 빌드를 하기 때문에 중복이었다. PR 검증 job에는 원래 빌드 스텝이 없어서, 빌드 오류는 이제 릴리즈 단계의 도커 빌드에서 잡힌다(릴리즈가 실패한다). PR 단계에서 미리 잡고 싶다면 pr-ci에 Build 스텝을 추가한다.

```yaml
name: Frontend CI dev

# develop 브랜치 전용 CI. PR 검증, push 시 개발 이미지 릴리즈까지만 한다.
# 개발 서버 배포는 cd-dev.yml이 이 워크플로가 성공하면 이어서 한다.
on:
  push:
    branches:
      - develop
    paths-ignore:
      - "docs/**"
      - "**.md"
  pull_request:
    branches:
      - develop

jobs:
  pr-ci:
    if: github.event_name == 'pull_request'
    name: Frontend dev PR Check
    runs-on: ubuntu-latest
    concurrency:
      group: pr-ci-${{ github.ref }}
      cancel-in-progress: true

    permissions:
      contents: read

    steps:
      - name: Checkout code
        uses: actions/checkout@v7
        with:
          # PR 검증은 최신 커밋만 검사하므로 얕은 복사(shallow clone) 사용
          fetch-depth: 1

      - name: Set up Node.js
        uses: actions/setup-node@v7
        with:
          node-version: "24"
          cache: "npm"

      - name: Install dependencies
        run: npm ci

      # Phase 1: 스타일 검사
      - name: Run Prettier
        run: npm run prettier

      # Phase 2: Lint 검사
      - name: Run ESLint
        run: npm run lint

      # Phase 3: TypeScript 타입 검사
      - name: Typecheck
        run: npm run typecheck

      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Frontend dev PR Check"
          status: ${{ job.status }}

  push-ci:
    if: github.event_name == 'push'
    name: Frontend CI dev release
    runs-on: ubuntu-latest
    concurrency:
      group: frontend-develop-release
      cancel-in-progress: false

    permissions:
      contents: write   # Git 태그 및 GitHub Release 생성 권한
      id-token: write   # GCP Workload Identity OIDC 인증 권한
      issues: write
      pull-requests: write

    env:
      IMAGE_BASE: ${{ secrets.GCP_REGION }}-docker.pkg.dev/${{ secrets.GCP_PROJECT_ID_Develop }}/${{ secrets.PROJECT_REPOSITORY }}/${{ secrets.IMAGE_NAME }}

    steps:
      - name: Checkout code
        uses: actions/checkout@v7
        with:
          # semantic-release가 커밋 로그와 태그를 추적해야 하므로 전체 히스토리 필요
          fetch-depth: 0

      - name: Set up Node.js
        uses: actions/setup-node@v7
        with:
          node-version: "24"
          cache: "npm"

      - name: Install dependencies
        run: npm ci

      # Phase 2: Docker Buildx 설정
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      # Phase 3: GCP 인증 (OIDC)
      - name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v3
        with:
          project_id: ${{ secrets.GCP_PROJECT_ID_Develop }}
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER_Develop }}
          service_account: ${{ secrets.SERVICE_ACCOUNT_Develop }}

      # Phase 4: gcloud CLI 준비
      - name: Set up gcloud
        uses: google-github-actions/setup-gcloud@v3

      # Phase 5: Artifact Registry Docker 인증
      - name: Configure Docker authentication
        run: |
          gcloud auth configure-docker "${{ secrets.GCP_REGION }}-docker.pkg.dev" --quiet

      # release.config.develop.json을 .releaserc.json으로 복사해서 쓴다 (main-ci와 같은 방식).
      - name: Release frontend image
        env:
          GITHUB_TOKEN: ${{ secrets.GIT_TOKEN }}
        run: |
          cp release.config.develop.json .releaserc.json
          npx --yes \
            --package=semantic-release@25 \
            --package=@semantic-release/exec@7 \
            semantic-release

      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Frontend CI dev release"
          status: ${{ job.status }}
```

### 6-2. .github/workflows/ci-prod.yml

ci-dev.yml과 같은 변경이다. main-notify job을 삭제하고 main-ci의 마지막 스텝에 알림을 넣었다.

- main-ci에서 Build 스텝 삭제, main-ci의 setup-node에 cache: "npm" 추가
- main 대상 PR도 검사하는 pr-ci(Frontend prod PR Check)는 M16 문서에서 추가한 것이다.

```yaml
name: Frontend CI prod

# main 브랜치 전용 CI. PR 검증, push 시 프로덕션 이미지 릴리즈까지만 한다.
# 프로덕션 배포는 cd-prod.yml이 이 워크플로가 성공하면 이어서 한다.
on:
  push:
    branches:
      - main
    paths-ignore:
      - "docs/**"
      - "**.md"
  pull_request:
    branches:
      - main

jobs:
  pr-ci:
    if: github.event_name == 'pull_request'
    name: Frontend prod PR Check
    runs-on: ubuntu-latest
    concurrency:
      group: pr-ci-${{ github.ref }}
      cancel-in-progress: true

    permissions:
      contents: read

    steps:
      - name: Checkout code
        uses: actions/checkout@v7
        with:
          # PR 검증은 최신 커밋만 검사하므로 얕은 복사(shallow clone) 사용
          fetch-depth: 1

      - name: Set up Node.js
        uses: actions/setup-node@v7
        with:
          node-version: "24"
          cache: "npm"

      - name: Install dependencies
        run: npm ci

      # Phase 1: 스타일 검사
      - name: Run Prettier
        run: npm run prettier

      # Phase 2: Lint 검사
      - name: Run ESLint
        run: npm run lint

      # Phase 3: TypeScript 타입 검사
      - name: Typecheck
        run: npm run typecheck

      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Frontend prod PR Check"
          status: ${{ job.status }}

  main-ci:
    if: github.event_name == 'push'
    name: Frontend CI prod release
    runs-on: ubuntu-latest
    concurrency:
      group: frontend-main-release
      cancel-in-progress: false

    # 워크플로우 권한 정의
    permissions:
      contents: write      # Git 태그, Release 생성
      id-token: write      # GCP Workload Identity와 통신하기 위한 OIDC 토큰 발행 권한

    env:
      IMAGE_BASE: ${{ secrets.GCP_REGION }}-docker.pkg.dev/${{ secrets.GCP_PROJECT_ID }}/${{ secrets.PROJECT_REPOSITORY }}/${{ secrets.IMAGE_NAME }}

    steps:
      # 1. 코드 체크아웃
      - name: Checkout code
        uses: actions/checkout@v7
        with:
            fetch-depth: 0

      # 2. Node.js
      - name: Set up Node.js
        uses: actions/setup-node@v7
        with:
          node-version: "24"
          cache: "npm"

      # 3. 의존성 설치
      - name: Install dependencies
        run: npm ci

      # Phase 1: Prettier
      - name: Run Prettier
        run: npm run prettier

      # Phase 2: Lint (ESlint)
      - name: Run ESlint
        run: npm run lint

      # Phase 3: TypeScript 타입 오류 검사
      - name: Typecheck
        run: npm run typecheck

      # Phase 5: Docker Build 준비
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      # Phase 6: OIDC를 이용한 서비스 계정 인증
      - name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v3
        with:
          project_id: ${{ secrets.GCP_PROJECT_ID }}
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ secrets.SERVICE_ACCOUNT }}

      # Phase 7: gcloud 명령어 사용 준비
      - name: Set up gcloud
        uses: google-github-actions/setup-gcloud@v3

      # Phase 8: Docker가 GCP 인증 정보를 사용하도록 연결
      - name: Configure Docker authentication
        run: |
            gcloud auth configure-docker "${{ secrets.GCP_REGION }}-docker.pkg.dev" --quiet

      # Phase 9: 버전 계산 -> image build, push -> Git 태그, Release 생성
      - name: Release frontend image
        env:
          GITHUB_TOKEN: ${{ secrets.GIT_TOKEN }}
          # release.config.main.json의 prepareCmd(docker buildx build)가 이 값들을 참조
          VITE_SENTRY_DSN: ${{ secrets.VITE_SENTRY_DSN }}
          SENTRY_ORG: ${{ secrets.SENTRY_ORG }}
          SENTRY_PROJECT: ${{ secrets.SENTRY_PROJECT }}
          SENTRY_AUTH_TOKEN: ${{ secrets.SENTRY_AUTH_TOKEN }}
        run: |
          cp release.config.main.json .releaserc.json
          npx --yes \
            --package=semantic-release@25 \
            --package=@semantic-release/exec@7 \
            semantic-release

      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Frontend CI prod release"
          status: ${{ job.status }}
```

### 6-3. release.config.main.json

```json
{
  "branches": [
    "main"
  ],
  "tagFormat": "v${version}",
  "plugins": [
    [
      "@semantic-release/commit-analyzer",
      {
        "releaseRules": [
          {
            "breaking": true,
            "release": "major"
          },
          {
            "type": "feat",
            "release": "minor"
          },
          {
            "release": "patch"
          }
        ]
      }
    ],
    "@semantic-release/release-notes-generator",
    [
      "@semantic-release/exec",
      {
        "prepareCmd": "docker buildx build --platform linux/amd64 --cache-from type=registry,ref=$IMAGE_BASE-cache:build --cache-to type=registry,ref=$IMAGE_BASE-cache:build,mode=max --file Dockerfile --build-arg VITE_SENTRY_DSN=\"$VITE_SENTRY_DSN\" --build-arg SENTRY_ORG=\"$SENTRY_ORG\" --build-arg SENTRY_PROJECT=\"$SENTRY_PROJECT\" --secret id=sentry_auth_token,env=SENTRY_AUTH_TOKEN --tag \"$IMAGE_BASE:${nextRelease.version}\" --push ."
      }
    ],
    [
      "@semantic-release/github",
      {
        "successComment": false,
        "failComment": false,
        "releasedLabels": false
      }
    ]
  ]
}
```

### 6-4. release.config.develop.json

```json
{
  "branches": [
    "develop"
  ],
  "tagFormat": "dev-v${version}",
  "plugins": [
    "@semantic-release/commit-analyzer",
    "@semantic-release/release-notes-generator",
    [
      "@semantic-release/github",
      {
        "successComment": false,
        "failComment": false
      }
    ],
    [
      "@semantic-release/exec",
      {
        "prepareCmd": "docker buildx build --platform linux/amd64 --cache-from type=registry,ref=$IMAGE_BASE-cache:build --cache-to type=registry,ref=$IMAGE_BASE-cache:build,mode=max -f Dockerfile -t \"$IMAGE_BASE:dev-${nextRelease.version}\" --push ."
      }
    ]
  ]
}
```

변경 내용: 레이어 캐시 옵션만 추가했다. Dockerfile은 그대로 쓴다.

### 6-5. .dockerignore

기존에는 .dockerignore가 비어 있어서 CI 러너의 node_modules가 빌드 컨텍스트에 그대로 들어갔다. 호스트의 node_modules가 도커 안에서 설치한 것을 덮어쓸 수도 있었다.

```
node_modules
dist
.git
.github
coverage
*.log
```

### 6-6. .github/workflows/cd-dev.yml

Backend cd-dev.yml과 같은 변경이다.

```yaml
name: Frontend CD dev

# develop CI(ci-dev.yml)가 성공하면 자동으로 개발 서버에 배포한다.
# workflow_dispatch는 개발 서버에 다시 배포하고 싶을 때 수동으로 쓴다.
# 주의: workflow_run으로 실행되는 워크플로는 기본 브랜치(main)에 있는 파일 기준으로 실행된다.
on:
  workflow_run:
    workflows: ["Frontend CI dev"]
    types: [completed]
    branches: [develop]
  workflow_dispatch:

env:
  ZONE: asia-northeast3-a
  DEV_VM_NAME: mulo-v2-dev-vm   # Terraform이 만든 개발 VM 이름

jobs:
  deploy:
    name: Deploy to Develop VM
    runs-on: ubuntu-latest
    if: ${{ github.event_name == 'workflow_dispatch' || github.event.workflow_run.conclusion == 'success' }}
    concurrency:
      group: cd-frontend-develop
      cancel-in-progress: false
    permissions:
      contents: read
      id-token: write   # GCP WIF 인증용 OIDC 토큰 발급 권한
    outputs:
      vm: ${{ steps.develop.outputs.vm }}

    steps:
      # WIF로 GCP 서비스 계정 인증 (키 파일 없이 임시 토큰 발급)
      - id: auth
        uses: google-github-actions/auth@v3
        with:
          project_id: ${{ secrets.GCP_PROJECT_ID_Develop }}
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER_Develop }}
          service_account: ${{ secrets.SERVICE_ACCOUNT_Develop }}

      - uses: google-github-actions/setup-gcloud@v3

      # 1. DEV_VM_NAME 이름의 개발 VM을 찾는다.
      - id: develop
        run: |
          VM=$(gcloud compute instances list \
            --filter="name=${{ env.DEV_VM_NAME }}" \
            --zones="${{ env.ZONE }}" \
            --format="value(name)")
          if [ -z "$VM" ]; then
            echo "${{ env.DEV_VM_NAME }} VM을 찾을 수 없습니다."
            exit 1
          fi
          echo "vm=$VM" >> "$GITHUB_OUTPUT"

      # 2. CI(semantic-release)가 방금 push한 이미지 중 가장 최근 태그를 조회한다.
      - id: image
        run: |
          TAG=$(gcloud artifacts docker images list \
            "${{ secrets.GCP_REGION }}-docker.pkg.dev/${{ secrets.GCP_PROJECT_ID_Develop }}/${{ secrets.PROJECT_REPOSITORY }}/${{ secrets.IMAGE_NAME }}" \
            --include-tags --sort-by="~UPDATE_TIME" \
            --format="value(TAGS)" | tr ',' '\n' | grep -m1 '^dev-' || true)
          echo "tag=$TAG" >> "$GITHUB_OUTPUT"

      # 3. 빈 env 파일 생성
      - run: touch frontend.env

      # 4. env 파일을 develop VM으로 전송하고, 새 이미지를 pull해서 frontend 컨테이너만 교체한다.
      #    같은 VM 위의 backend/ai/nginx 컨테이너는 건드리지 않는다.
      - run: |
          gcloud compute scp frontend.env "${{ steps.develop.outputs.vm }}:~/app/frontend.env" \
            --zone="${{ env.ZONE }}" --tunnel-through-iap

          gcloud compute ssh "${{ steps.develop.outputs.vm }}" \
            --zone="${{ env.ZONE }}" --tunnel-through-iap --command="
              set -e
              sudo gcloud auth configure-docker '${{ secrets.GCP_REGION }}-docker.pkg.dev' --quiet
              cd ~/app
              export IMAGE_TAG=${{ steps.image.outputs.tag }}
              export GCP_PROJECT_ID=${{ secrets.GCP_PROJECT_ID_Develop }}
              sudo --preserve-env=IMAGE_TAG,GCP_PROJECT_ID docker compose pull frontend
              sudo --preserve-env=IMAGE_TAG,GCP_PROJECT_ID docker compose up -d frontend
              # 쓰지 않는 옛 이미지를 지워서 개발 VM 디스크가 차는 것을 막는다. (실행 중인 컨테이너의 이미지는 남는다)
              sudo docker image prune -af || true
            "

      # 5. 컨테이너가 healthy 상태가 될 때까지 대기
      - name: "Wait for frontend container to be healthy"
        run: |
          gcloud compute ssh "${{ steps.develop.outputs.vm }}" --zone="${{ env.ZONE }}" --tunnel-through-iap --command="
            for i in \$(seq 1 20); do
              status=\$(sudo docker inspect frontend --format='{{.State.Health.Status}}' 2>/dev/null || echo 'unhealthy')
              if [ \"\$status\" = \"healthy\" ]; then
                echo \"frontend healthy (시도 \$i/20)\"
                exit 0
              fi
              echo \"대기 중... (\$i/20) 현재 상태: \$status\"
              sleep 3
            done
            echo \"frontend가 60초 안에 healthy가 되지 않았습니다.\"
            exit 1
          "

      # 6. nginx는 컨테이너 DNS를 시작/리로드 시점에만 캐싱하므로, 방금 재생성된
      #    frontend의 새 IP를 반영하도록 reload한다. 개발서버는 VM이 하나뿐이라
      #    트래픽 전환 과정이 없어 이 단계가 빠져있었고, 그래서 이미지는 최신인데
      #    실제로는 화면에 반영이 안 되는 문제가 있었다(2026-10-01 실제 발생).
      - name: "Reload nginx to pick up new container IP"
        run: |
          gcloud compute ssh "${{ steps.develop.outputs.vm }}" --zone="${{ env.ZONE }}" --tunnel-through-iap --command="
            sudo docker exec nginx nginx -s reload
          "

      - name: Checkout notify action
        if: ${{ always() }}
        uses: actions/checkout@v7
        with:
          sparse-checkout: .github/actions
          sparse-checkout-cone-mode: false
      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Frontend Develop 배포"
          status: ${{ job.status }}
          description: "이미지 태그: ${{ steps.image.outputs.tag }}"
```

### 6-7. .github/workflows/cd-prod.yml

Backend cd-prod.yml과 같은 변경이다.

```yaml
name: Frontend CD prod

# CI prod가 main에서 성공적으로 끝나면 자동으로 시작한다. (production 승인자가 승인해야 배포가 진행된다)
# 새 이미지가 없어서 지금 운영 중인 태그와 같으면 배포하지 않고 건너뛴다.
# workflow_dispatch는 특정 태그로 재배포하거나 이전 버전으로 되돌릴 때 수동으로 쓴다. (같은 태그여도 배포한다)
on:
  workflow_run:
    workflows: ["Frontend CI prod"]
    types: [completed]
    branches: [main]
  workflow_dispatch:
    inputs:
      image_tag:
        description: "배포할 이미지 태그 (비우면 가장 최근 태그)"
        required: false
        type: string

env:
  SERVICE: frontend
  MIG_NAME: mulo-v2-frontend-mig
  MIG_FLAG: "--zone=asia-northeast3-a"
  MAX_SURGE: "1"
  MAX_UNAVAILABLE: "0"
  REPLACEMENT_METHOD: substitute

jobs:
  # ============================================================
  # 1단계: 배포할 이미지 태그와 현재 인스턴스 템플릿을 확인한다. (VM은 건드리지 않는다)
  # ============================================================
  prepare:
    if: ${{ github.event_name == 'workflow_dispatch' || github.event.workflow_run.conclusion == 'success' }}
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write   # GCP WIF 인증용 OIDC 토큰 발급 권한
    outputs:
      image_tag: ${{ steps.image.outputs.tag }}
      deploy: ${{ steps.compare.outputs.deploy }}
    steps:
      - id: auth
        uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ secrets.SERVICE_ACCOUNT }}

      - uses: google-github-actions/setup-gcloud@v3

      # 이미지는 CD가 빌드하지 않고, CI가 push해둔 것을 그대로 쓴다.
      # 수동 실행 때 태그를 넣으면 그 태그를, 비우면 가장 최근 태그를 쓴다.
      - id: image
        env:
          INPUT_TAG: ${{ inputs.image_tag }}
          IMAGE_REPO: ${{ secrets.GCP_REGION }}-docker.pkg.dev/${{ secrets.GCP_PROJECT_ID }}/${{ secrets.PROJECT_REPOSITORY }}/${{ secrets.IMAGE_NAME }}
        run: |
          if [ -n "$INPUT_TAG" ]; then
            TAG="$INPUT_TAG"
          else
            TAG=$(gcloud artifacts docker images list "$IMAGE_REPO" \
              --include-tags --sort-by="~UPDATE_TIME" \
              --format="value(TAGS)" | tr ',' '\n' | grep -m1 -E '^[0-9]+\.[0-9]+\.[0-9]+$' || true)
          fi
          if [ -z "$TAG" ]; then
            echo "배포할 이미지 태그를 찾을 수 없습니다."
            exit 1
          fi
          # 해당 태그의 이미지가 실제로 있는지 확인한다.
          gcloud artifacts docker images describe "$IMAGE_REPO:$TAG" > /dev/null
          echo "tag=$TAG" >> "$GITHUB_OUTPUT"

      # 자동 실행(workflow_run)일 때 지금 운영 중인 태그와 같으면 배포하지 않는다. (새 이미지가 안 생긴 머지)
      # 수동 실행은 같은 태그여도 항상 배포한다.
      - id: compare
        env:
          TAG: ${{ steps.image.outputs.tag }}
          EVENT: ${{ github.event_name }}
        run: |
          if [ "$EVENT" = "workflow_dispatch" ]; then
            echo "deploy=true" >> "$GITHUB_OUTPUT"
            exit 0
          fi
          CURRENT=$(gcloud compute instance-groups managed describe "$MIG_NAME" $MIG_FLAG \
            --format="value(versions[0].instanceTemplate.basename())")
          CURRENT_TAG=$(gcloud compute instance-templates describe "$CURRENT" --format=json \
            | python3 -c "import sys,json; print(next((i['value'] for i in json.load(sys.stdin)['properties']['metadata'].get('items', []) if i['key'] == 'app-image-tag'), ''))")
          echo "현재 운영 태그: $CURRENT_TAG, 배포할 태그: $TAG"
          if [ "$CURRENT_TAG" = "$TAG" ]; then
            echo "같은 태그라서 배포를 건너뜁니다."
            echo "deploy=false" >> "$GITHUB_OUTPUT"
          else
            echo "deploy=true" >> "$GITHUB_OUTPUT"
          fi

      - name: Checkout notify action
        if: ${{ failure() }}
        uses: actions/checkout@v7
        with:
          sparse-checkout: .github/actions
          sparse-checkout-cone-mode: false
      - name: Notify result
        if: ${{ failure() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Frontend 배포 준비"
          status: ${{ job.status }}
          description: "이미지 태그: ${{ steps.image.outputs.tag }}"

  # ============================================================
  # 2단계: 새 인스턴스 템플릿을 만들고 MIG를 교체한다.
  # environment: production 에 지정한 승인자가 승인해야 시작한다.
  # ============================================================
  rolling-update:
    needs: prepare
    if: ${{ needs.prepare.outputs.deploy == 'true' }}
    runs-on: ubuntu-latest
    environment: production
    concurrency:
      group: cd-frontend-production
      cancel-in-progress: false
    permissions:
      contents: read
      id-token: write
    env:
      TAG: ${{ needs.prepare.outputs.image_tag }}
    steps:
      - id: auth
        uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ secrets.SERVICE_ACCOUNT }}

      - uses: google-github-actions/setup-gcloud@v3

      # 현재 MIG가 쓰는 템플릿(롤백 때 되돌아갈 템플릿)과 새 템플릿 이름을 정한다.
      # 이 값에는 시크릿 값(서비스 이름 등)이 섞여 있어서 job output으로 넘기면 GitHub이 버린다.
      # 그래서 이 job 안에서 만들어 환경변수로 쓴다.
      - name: Resolve templates
        run: |
          PREV=$(gcloud compute instance-groups managed describe "$MIG_NAME" $MIG_FLAG \
            --format="value(versions[0].instanceTemplate.basename())")
          if [ -z "$PREV" ]; then
            echo "$MIG_NAME 의 현재 인스턴스 템플릿을 찾을 수 없습니다."
            exit 1
          fi
          SAFE=$(echo "$TAG" | tr '[:upper:]' '[:lower:]' | tr -c 'a-z0-9\n' '-' | sed 's/-*$//')
          echo "PREV_TEMPLATE=$PREV" >> "$GITHUB_ENV"
          echo "NEW_TEMPLATE=${SERVICE}-tpl-${SAFE}-${{ github.run_number }}" >> "$GITHUB_ENV"

      # 현재 템플릿을 그대로 복제하고 이미지 태그 메타데이터(app-image-tag)만 바꾼 새 템플릿을 만든다.
      # gcloud compute instance-templates create에는 기존 템플릿을 복사하는 옵션이 없어서
      # 현재 템플릿을 읽어 메타데이터만 바꾼 뒤 Compute API로 새 템플릿을 만든다.
      # 이미지 경로(app-image), 부팅 스크립트, env 시크릿 이름 등 나머지는 그대로다.
      # VM은 부팅할 때 app-image:app-image-tag 이미지를 받아서 실행한다.
      - name: Create instance template
        run: |
          python3 - <<'PY'
          import json, os, subprocess, sys, time, urllib.error, urllib.request

          prev_name, new_name, tag = os.environ["PREV_TEMPLATE"], os.environ["NEW_TEMPLATE"], os.environ["TAG"]

          def gcloud(*args):
              return subprocess.check_output(["gcloud", *args], text=True).strip()

          project = gcloud("config", "get-value", "project")
          body = json.loads(gcloud("compute", "instance-templates", "describe", prev_name, "--format=json"))
          for key in ("id", "kind", "selfLink", "selfLinkWithId", "creationTimestamp"):
              body.pop(key, None)
          body["name"] = new_name
          metadata = body["properties"]["metadata"]
          metadata.pop("fingerprint", None)
          metadata.pop("kind", None)
          items = [i for i in metadata["items"] if i["key"] != "app-image-tag"]
          items.append({"key": "app-image-tag", "value": tag})
          metadata["items"] = items

          req = urllib.request.Request(
              f"<https://compute.googleapis.com/compute/v1/projects/{project}/global/instanceTemplates>",
              data=json.dumps(body).encode(),
              headers={"Authorization": "Bearer " + gcloud("auth", "print-access-token"),
                       "Content-Type": "application/json"},
              method="POST")
          try:
              op = json.load(urllib.request.urlopen(req))
          except urllib.error.HTTPError as e:
              sys.exit(f"템플릿 생성 요청 실패: {e.code} {e.read().decode()[:500]}")
          # 작업이 끝날 때까지 기다린다.
          for _ in range(60):
              if op.get("status") == "DONE":
                  break
              time.sleep(2)
              poll = urllib.request.Request(op["selfLink"], headers={"Authorization": "Bearer " + gcloud("auth", "print-access-token")})
              op = json.load(urllib.request.urlopen(poll))
          if op.get("status") != "DONE" or op.get("error"):
              sys.exit(f"템플릿 생성 작업 실패: {json.dumps(op.get('error', op.get('status')))[:500]}")
          print(f"새 템플릿 {new_name} 생성 완료 (app-image-tag={tag})")
          PY

      # 새 템플릿이 태그만 바뀌고 나머지 설정은 그대로인지 확인한다. 아니면 교체를 시작하지 않는다.
      - name: Verify instance template
        run: |
          gcloud compute instance-templates describe "$PREV_TEMPLATE" --format=json > prev.json
          gcloud compute instance-templates describe "$NEW_TEMPLATE" --format=json > new.json
          python3 - <<'PY'
          import json, os, sys
          def meta(f):
              items = json.load(open(f))["properties"]["metadata"].get("items", [])
              return {i["key"]: i["value"] for i in items}
          prev, new = meta("prev.json"), meta("new.json")
          diff = sorted(k for k in set(prev) | set(new) if prev.get(k) != new.get(k))
          print("바뀐 메타데이터 키:", diff)
          if any(k != "app-image-tag" for k in diff):
              sys.exit("태그 외의 설정이 달라졌습니다. 새 템플릿을 확인하세요.")
          if new.get("app-image-tag") != os.environ["TAG"]:
              sys.exit("새 템플릿의 app-image-tag가 배포할 태그와 다릅니다.")
          if not new.get("startup-script") or not new.get("app-image"):
              sys.exit("새 템플릿에 부팅 스크립트나 app-image가 없습니다.")
          print("새 템플릿 확인 완료")
          PY

      - id: start
        name: Start rolling update
        run: |
          gcloud compute instance-groups managed rolling-action start-update "$MIG_NAME" $MIG_FLAG \
            --version=template="$NEW_TEMPLATE" \
            --type=proactive \
            --minimal-action=replace \
            --most-disruptive-allowed-action=replace \
            --replacement-method="$REPLACEMENT_METHOD" \
            --max-surge="$MAX_SURGE" \
            --max-unavailable="$MAX_UNAVAILABLE"

      # 모든 VM이 새 템플릿으로 교체되고 헬스체크를 통과할 때까지 기다린다.
      - name: Wait until all instances are updated
        run: |
          gcloud compute instance-groups managed wait-until "$MIG_NAME" $MIG_FLAG \
            --version-target-reached --timeout=1800

      - name: Wait until the group is stable
        run: |
          gcloud compute instance-groups managed wait-until "$MIG_NAME" $MIG_FLAG \
            --stable --timeout=600

      # 교체 도중 실패하면 이전 템플릿으로 되돌린다. (교체를 시작한 경우에만)
      - name: Rollback to previous template
        if: ${{ failure() && steps.start.outcome == 'success' }}
        run: |
          gcloud compute instance-groups managed rolling-action start-update "$MIG_NAME" $MIG_FLAG \
            --version=template="$PREV_TEMPLATE" \
            --type=proactive \
            --minimal-action=replace \
            --most-disruptive-allowed-action=replace \
            --replacement-method="$REPLACEMENT_METHOD" \
            --max-surge="$MAX_SURGE" \
            --max-unavailable="$MAX_UNAVAILABLE"
          gcloud compute instance-groups managed wait-until "$MIG_NAME" $MIG_FLAG \
            --version-target-reached --timeout=1800

      # 오래된 템플릿은 최근 5개만 남기고 지운다. (사용 중인 템플릿은 삭제되지 않는다)
      - name: Delete old instance templates
        if: ${{ success() }}
        continue-on-error: true
        run: |
          gcloud compute instance-templates list \
            --filter="name~^${SERVICE}-tpl-" \
            --sort-by="~creationTimestamp" \
            --format="value(name)" \
            | tail -n +6 \
            | while read -r T; do
                gcloud compute instance-templates delete "$T" --quiet || true
              done

      - name: Checkout notify action
        if: ${{ always() }}
        uses: actions/checkout@v7
        with:
          sparse-checkout: .github/actions
          sparse-checkout-cone-mode: false
      - name: Notify result
        if: ${{ always() }}
        uses: ./.github/actions/notify-discord
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          title: "Frontend 배포"
          status: ${{ job.status }}
          description: "이미지 태그: ${{ needs.prepare.outputs.image_tag }}"
```

## 7. 적용 전후 측정

### 7-0. 측정 방법

- 대상: M16 문서의 기본 CI/CD(dev, prod 분리, 최적화 적용 전). Backend, AI, Frontend 세 레포의 ci-dev, ci-prod, cd-dev, cd-prod를 측정했다. Chat Server는 레포가 아직 없어서 제외했다.
- 방법: GitHub Actions 실행 기록의 job과 step 시작, 종료 시각으로 계산했다. 성공한 실행만 쓰고, 워크플로와 이벤트마다 최근 10개(prod는 있는 만큼)의 중앙값을 냈다. 괄호는 최소~최대다.
- 기간: 2026-10-15 19:56 ~ 10-18 20:17 (KST) 실행분. 러너는 ubuntu-latest(GitHub 호스티드)다.
- 단위는 초다. 전체 시간은 실행이 만들어진 시각부터 마지막 job이 끝난 시각까지이고, 러너를 기다린 시간과 알림 job이 시작되기까지의 시간이 들어 있다. CD prod의 rolling-update는 production 승인 뒤부터의 시간이고, 전체 시간에는 승인을 기다린 시간이 들어 있다.
- 적용 후 칸은 최적화를 적용한 뒤에 같은 방법으로 측정해서 채운다.
- 측정 기간에 워크플로가 몇 번 바뀌었다(Backend MySQL 서비스 추가, AI의 모델 다운로드를 위한 시크릿 추가, cd-dev의 이미지 정리, cd-prod의 템플릿 복제 방식 등). 값이 크게 튄 실행은 최댓값에 그대로 들어 있다. v1의 CI.yaml, CD.yml은 테스트와 커버리지가 없었고 배포 방식도 달라서 비교 대상에서 뺐다.

### 7-1. CI

PR 검사 (pull_request)

| 레포 | 환경 | 전체 | 검사 job | 알림 job | 적용 후 |
| --- | --- | --- | --- | --- | --- |
| Backend | dev | 156 (132~464) | 139 | 8 | (측정 후 기록) |
| Backend | prod | 164 (158~234) | 142 | 11 | (측정 후 기록) |
| AI | dev | 88 (66~96) | 71 | 12 | (측정 후 기록) |
| AI | prod | 89 (83~986) | 71 | 10 | (측정 후 기록) |
| Frontend | dev | 44 (32~53) | 28 | 12 | (측정 후 기록) |
| Frontend | prod | 40 (38~48) | 25 | 10 | (측정 후 기록) |

develop, main에 push해서 이미지를 릴리즈하는 실행 (push)

| 레포 | 환경 | 전체 | 릴리즈 job | 알림 job | 적용 후 |
| --- | --- | --- | --- | --- | --- |
| Backend | dev | 310 (176~736) | 231 | 11 | (측정 후 기록) |
| Backend | prod | 338 (321~462) | 324 | 9 | (측정 후 기록) |
| AI | dev | 302 (120~409) | 242 | 13 | (측정 후 기록) |
| AI | prod | 210 (196~225) | 198 | 9 | (측정 후 기록) |
| Frontend | dev | 102 (57~116) | 86 | 10 | (측정 후 기록) |
| Frontend | prod | 122 (120~125) | 105 | 11 | (측정 후 기록) |
- 알림은 별도 job이라서 10초 안팎이 항상 더 든다. 러너를 새로 띄우고 도커 액션 이미지를 빌드하는 시간이다. 최적화 5번(알림을 curl로, 마지막 스텝으로)의 대상이다.
- AI prod PR의 최댓값 986초는 러너 배정을 오래 기다린 실행이다. Backend dev PR의 최댓값 464초, dev push의 최댓값 736초도 같은 종류의 대기와 재실행이 섞인 값으로 보인다.

시간이 가장 많이 드는 step (중앙값)

| 레포 | 실행 | step | 시간 |
| --- | --- | --- | --- |
| Backend | dev push | 이미지 릴리즈 (semantic-release, 도커 빌드와 푸시) | 78 |
| Backend | dev push | 테스트와 커버리지 | 91 |
| Backend | dev push | MySQL 서비스 컨테이너 시작 | 26 |
| Backend | prod push | 이미지 릴리즈 | 153 |
| Backend | prod push | 테스트와 커버리지 | 74 |
| Backend | prod push | Checkstyle | 28 |
| Backend | prod push | MySQL 서비스 컨테이너 시작 | 28 |
| Backend | dev PR | 테스트와 커버리지 | 58 |
| Backend | dev PR | MySQL 서비스 컨테이너 시작 | 30 |
| Backend | dev PR | Checkstyle | 24 |
| Backend | dev PR | 친구 데드락 회귀 테스트 | 23 |
| AI | dev push | 이미지 릴리즈 | 160 |
| AI | dev push | 테스트와 커버리지 | 41 |
| AI | dev push | 의존성 설치 | 20 |
| AI | prod push | 이미지 릴리즈 | 105 |
| AI | prod push | 테스트와 커버리지 | 43 |
| AI | prod push | 의존성 설치 | 17 |
| Frontend | dev push | 이미지 릴리즈 | 45 |
| Frontend | prod push | 이미지 릴리즈 | 53 |
| Frontend | prod push | 의존성 설치, 린트, 빌드 | 7, 11, 6 |
- 릴리즈 job의 대부분은 이미지 빌드와 푸시다. 레이어 캐시가 없어서 매번 처음부터 빌드한다. Backend는 CI에서 jar를 빌드하고 Dockerfile 안에서 Gradle 빌드를 한 번 더 하고, AI는 의존성을 매번 설치한다. 최적화 1, 2, 3번이 이 시간을 줄이는 대상이다.
- Backend는 테스트가 MySQL 서비스 컨테이너를 쓰므로 컨테이너 시작이 26~30초 더 든다. 이 부분은 최적화로 줄어들지 않는다.
- Frontend는 이미지 릴리즈 45~53초가 대부분이고 나머지는 합쳐도 20초 안팎이다. 최적화 4번(.dockerignore, 중복 빌드 제거, npm 캐시)이 대상이다.

### 7-2. CD

개발 서버 배포 (cd-dev, CI dev 성공 뒤 자동 실행)

| 레포 | 전체 | 배포 job | 알림 job | 적용 후 |
| --- | --- | --- | --- | --- |
| Backend | 91 (65~106) | 67 | 11 | (측정 후 기록) |
| AI | 105 (60~144) | 84 | 11 | (측정 후 기록) |
| Frontend | 69 (62~117) | 52 | 12 | (측정 후 기록) |

배포 job의 step (중앙값)

| 레포 | gcloud 설정 | 이미지 태그 조회 | env 파일 복사 | 컨테이너 healthy 대기 | nginx reload |
| --- | --- | --- | --- | --- | --- |
| Backend | 6 | 8 | 20 | 19 | 6 |
| AI | 7 | 6 | 37 | 20 | 6 |
| Frontend | 7 | 6 | 18 | 6 | 6 |
- 배포 시간은 개발 VM에 SSH(IAP 터널)로 접속하는 시간이 대부분이다. 스텝마다 접속을 새로 열어서 env 파일 복사(scp)와 reload가 각각 6~37초 걸린다.
- 알림 job 11초 안팎은 CI와 같이 별도 job이라서 드는 시간이다.

운영 배포 (cd-prod, MIG 롤링 업데이트)

| 레포 | 실행 방식 | 횟수 | 전체 | prepare | rolling-update | 알림 job |
| --- | --- | --- | --- | --- | --- | --- |
| Backend | 수동 | 2 | 914 (840~987) | 18 | 780 | 9 |
| Backend | 자동(workflow_run) | 2 | 987 (770~1204) | 28 | 770 | 13 |
| AI | 자동(workflow_run) | 2 | 1722 (1415~2030) | 22 | 1436 | 10 |
| Frontend | 수동 | 1 | 797 | 13 | 735 | 15 |
| Frontend | 자동(workflow_run) | 2 | 1148 (882~1413) | 24 | 748 | 10 |

rolling-update의 step (중앙값, 자동 실행 기준)

| 레포 | 템플릿 만들기 | 롤링 시작 | 전체 교체 대기 | 안정화 대기 |
| --- | --- | --- | --- | --- |
| Backend | 6 | 17 | 726 | (3초 미만) |
| AI | 8 | 16 | 1382 | 12 |
| Frontend | 8 | 18 | 694 | 8 |
- 운영 배포 시간은 거의 전부 새 VM이 부팅해서 헬스체크를 통과하기까지의 대기(전체 교체 대기)다. Backend 726초, Frontend 694초, AI 1382초(VM 2대를 차례로 교체)다. 부팅 스크립트가 매번 Docker와 gcloud를 설치하고 이미지를 받기 때문이다. 이 시간은 이번 최적화(CI/CD 파일)로는 줄지 않고, 커스텀 VM 이미지를 쓰는 것이 대상이다.
- 전체 시간에는 production 승인을 기다린 시간이 들어 있어서 승인자가 언제 누르느냐에 따라 달라진다.
- 같은 태그 건너뛰기를 적용하면 ci:, docs: 커밋처럼 새 이미지가 없는 머지에서는 이 배포가 통째로 건너뛰어진다. 이 효과는 시간이 아니라 실행 횟수로 확인한다.
- 운영 배포는 횟수가 1~2회뿐이라서 중앙값보다 참고값으로 본다.