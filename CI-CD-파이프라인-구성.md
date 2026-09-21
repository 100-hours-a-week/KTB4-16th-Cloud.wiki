
# 1. CI

## Frontend

```yaml
name: Frontend CI main

on:
  push:
    branches:
      - main
      
# 버전 작업 동시에 실행되지 않게 
concurrency:
  group: frontend-main-release
  cancel-in-progress: false

jobs:
  ci:
    name: Frontend CI
    runs-on: ubuntu-latest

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

      # 3. 의존성 설치    
      - name: Install dependencies
        run: npm ci      

      # Phase 1: Prettier
      - name: Run Prettier 
        run: npm run Prettier

      # Phase 2: Lint (ESlint)
      - name: Run ESlint
        run: npm run lint

      # Phase 3: TypeScript 타입 오류 검사
      - name: Typecheck
        run: npm run typecheck

      # Phase 4: Build
      - name: Build
        run: npm run build

      # Phase 5: Docker Build 준비
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      # Phase 6: OIDC를 이용한 서비스 계정 인증
      - name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v3
        with:
          project_id: ${{ secrets.GCP_PROJECT_ID }}
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER_PROVIDER }}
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
        run: |
          npx --yes \
            --package=semantic-release@25 \
            --package=@semantic-release/exec@7 \
            semantic-release
            
            
            
         # semantic-release@25: semantic-release 25 버전을 실행 환경에 준비
         # @semantic-release/exec@7: 릴리즈 설정에서 사용하는 exec 플러그인도 함께 준비
         # semantic-release: 실제로 실행할 명령
         # --yes: 패키지 다운로드 여부를 묻지 않고 자동으로 진행

```

## BE

```yaml
name : main CI with backend

on:
  push:
    branches:
      - main

# 버전 작업 동시에 실행되지 않게 
concurrency:
  group: backend-main-release
  cancel-in-progress: false

jobs:
  ci:
    name: Backend CI
    runs-on: ubuntu-latest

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
        
      # 2. JDK 환경 설정 (캐싱 포함)
      - name: Set up JDK 21
        uses: actions/setup-java@v6
        with:
          java-version: '21'
          distribution: 'temurin'
          
      # 3. Gradle 
      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v6
          
      # 4. Gradle 실행 권한 부여
      - name: Grant execute permission
        run: chmod +x gradlew
        

      # Phase 1: Lint (Checkstyle)
      - name: Run Checkstyle
        run: ./gradlew checkstyleMain
        

      # Phase 2: Compile 및 JAR 생성
      - name: Run Compile 
        run: ./gradlew bootJar

      # Phase 3: semantic-release 실행 환경 구성
      - name: Set up Node.js
        uses: actions/setup-node@v7
        with:
          node-version: "24"
          package-manager-cache: false

      # Phase 4: Docker Build 준비
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4

      # Phase 5: OIDC를 이용한 서비스 계정 인증
      - name: Authenticate to Google Cloud
        uses: google-github-actions/auth@v3
        with:
          project_id: ${{ secrets.GCP_PROJECT_ID }}
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER_PROVIDER }}
          service_account: ${{ secrets.SERVICE_ACCOUNT }}

      # Phase 6: gcloud 명령어 사용 준비
      - name: Set up gcloud
        uses: google-github-actions/setup-gcloud@v3
        

      # Phase 7: Docker가 GCP 인증 정보를 사용하도록 연결
      - name: Configure Docker authentication
        run: |
            gcloud auth configure-docker "${{ secrets.GCP_REGION }}-docker.pkg.dev" --quiet

      # Phase 8: 버전 계산 -> image build, push -> Git 태그, Release 생성
      - name: Release backend image
        env:
          GITHUB_TOKEN: ${{ secrets.GIT_TOKEN }}
        run: |
          npx --yes \
            --package=semantic-release@25 \
            --package=@semantic-release/exec@7 \
            semantic-release
            
         # semantic-release@25: semantic-release 25 버전을 실행 환경에 준비
         # @semantic-release/exec@7: 릴리즈 설정에서 사용하는 exec 플러그인도 함께 준비
         # semantic-release: 실제로 실행할 명령
         # --yes: 패키지 다운로드 여부를 묻지 않고 자동으로 진행
```

## AI

```yaml
name: AI CI main

on:
  push:
    branches:
      - main

# 버전 작업 동시에 실행되지 않게 
concurrency:
  group: ai-main-release
  cancel-in-progress: false

jobs:
  ci:
    name: AI CI
    runs-on: ubuntu-latest
    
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
        run: python -m pip install -r requirements.txt

      # 6. 컴파일
      - name: Check Python syntax
        run: python -m compileall .
      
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
          workload_identity_provider: ${{ secrets.WORKLOAD_IDENTITY_PROVIDER_PROVIDER }}
          service_account: ${{ secrets.SERVICE_ACCOUNT }}

      # Phase 4: gcloud 명령어 사용 준비
      - name: Set up gcloud
        uses: google-github-actions/setup-gcloud@v3
        

      # Phase 5: Docker가 GCP 인증 정보를 사용하도록 연결
      - name: Configure Docker authentication
        run: |
            gcloud auth configure-docker "${{ secrets.GCP_REGION }}-docker.pkg.dev" --quiet

      # Phase 6: 버전 계산 -> image build, push -> Git 태그, Release 생성
      - name: Release AI image
        env:
          GITHUB_TOKEN: ${{ secrets.GIT_TOKEN }}
        run: |
          npx --yes \
            --package=semantic-release@25 \ 
            --package=@semantic-release/exec@7 \
            semantic-release
            
         # semantic-release@25: semantic-release 25 버전을 실행 환경에 준비
         # @semantic-release/exec@7: 릴리즈 설정에서 사용하는 exec 플러그인도 함께 준비
         # semantic-release: 실제로 실행할 명령
         # --yes: 패키지 다운로드 여부를 묻지 않고 자동으로 진행
```

[https://github.com/vivekratnavel/omniboard/blob/master/.releaserc.json](https://github.com/vivekratnavel/omniboard/blob/master/.releaserc.json)

https://docs.astral.sh/ruff/linter/#ruff-check

https://inpa.tistory.com/entry/GitHub-%F0%9F%8F%9B%EF%B8%8F-%EA%B9%83%ED%97%99-%ED%86%A0%ED%81%B0-%EB%B0%9B%EA%B8%B0

https://twentytwentyone.tistory.com/534

https://prettier.io/docs/cli#--check

https://weaklion1.tistory.com/37

https://dilution0216.tistory.com/185

https://semantic-release.org/recipes/ci-configurations/github-actions

# 2. CD

### Frontend CD

```yaml
name: Frontend CD

on:
  push:
    branches: [main]

env:
  GCP_PROJECT_ID: project-7b071b48-8637-467a-80d
  GCP_REGION: asia-northeast3
  ZONE: asia-northeast3-a
  AR_REPO: frontend
  IMAGE_NAME: frontend

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    outputs:
      image_tag: ${{ steps.vars.outputs.image_tag }}
    steps:
      - uses: actions/checkout@v4

      - id: vars
        run: echo "image_tag=${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"

      - id: auth
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: "projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/github-pool/providers/github-provider"
          service_account: "github-actions-ci@project-7b071b48-8637-467a-80d.iam.gserviceaccount.com"

      - uses: google-github-actions/setup-gcloud@v2

      - run: gcloud auth configure-docker ${{ env.GCP_REGION }}-docker.pkg.dev

      - run: |
          IMAGE="${{ env.GCP_REGION }}-docker.pkg.dev/${{ env.GCP_PROJECT_ID }}/${{ env.AR_REPO }}/${{ env.IMAGE_NAME }}:${{ steps.vars.outputs.image_tag }}"
          docker build -t "$IMAGE" .
          docker push "$IMAGE"

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - id: auth
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: "projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/github-pool/providers/github-provider"
          service_account: "github-actions-ci@project-7b071b48-8637-467a-80d.iam.gserviceaccount.com"

      - uses: google-github-actions/setup-gcloud@v2

      # 1. 현재 Standby VM 판별
      - id: standby
        run: |
          VM=$(gcloud compute instances list \
            --filter="labels.role=standby" \
            --zones="${{ env.ZONE }}" \
            --format="value(name)")
          echo "vm=$VM" >> "$GITHUB_OUTPUT"

      # 2. Standby VM의 frontend 컨테이너만 새 이미지로 교체
      - run: |
          gcloud compute ssh "${{ steps.standby.outputs.vm }}" --zone="${{ env.ZONE }}" --tunnel-through-iap --command="
            cd ~/app &&
            export IMAGE_TAG=${{ needs.build-and-push.outputs.image_tag }} &&
            docker compose pull frontend &&
            docker compose up -d frontend
          "

      # 3. 배포 검증
      - run: |
          gcloud compute ssh "${{ steps.standby.outputs.vm }}" --zone="${{ env.ZONE }}" --tunnel-through-iap --command="
            curl -fsS http://localhost:3000
          "
          # TODO: 핵심 화면 Smoke Test 추가 (5절 배포 검증 설계 참고)

      # 4. Blue-Green 전환: 고정 IP를 검증된 Standby VM으로 옮긴다
      - run: |
          ACTIVE_VM=$(gcloud compute instances list \
            --filter="labels.role=active" \
            --zones="${{ env.ZONE }}" \
            --format="value(name)")

          gcloud compute instances delete-access-config "$ACTIVE_VM" \
            --zone="${{ env.ZONE }}" --access-config-name="External NAT"

          gcloud compute instances add-access-config "${{ steps.standby.outputs.vm }}" \
            --zone="${{ env.ZONE }}" --access-config-name="External NAT" \
            --address="${{ secrets.MURO_PROD_IP }}"

          # 5. 라벨 교체 (전환된 VM이 새 active, 이전 active는 새 standby)
          gcloud compute instances add-labels "${{ steps.standby.outputs.vm }}" --zone="${{ env.ZONE }}" --labels=role=active
          gcloud compute instances add-labels "$ACTIVE_VM" --zone="${{ env.ZONE }}" --labels=role=standby
```

### Backend CD

```yaml
name: Backend CD

on:
  push:
    branches: [main]

env:
  GCP_PROJECT_ID: project-7b071b48-8637-467a-80d
  GCP_REGION: asia-northeast3
  ZONE: asia-northeast3-a
  AR_REPO: backend
  IMAGE_NAME: backend

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    outputs:
      image_tag: ${{ steps.vars.outputs.image_tag }}
    steps:
      - uses: actions/checkout@v4

      - id: vars
        run: echo "image_tag=${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"

      - id: auth
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: "projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/github-pool/providers/github-provider"
          service_account: "github-actions-ci@project-7b071b48-8637-467a-80d.iam.gserviceaccount.com"

      - uses: google-github-actions/setup-gcloud@v2

      - run: gcloud auth configure-docker ${{ env.GCP_REGION }}-docker.pkg.dev

      - run: |
          IMAGE="${{ env.GCP_REGION }}-docker.pkg.dev/${{ env.GCP_PROJECT_ID }}/${{ env.AR_REPO }}/${{ env.IMAGE_NAME }}:${{ steps.vars.outputs.image_tag }}"
          docker build -t "$IMAGE" .
          docker push "$IMAGE"

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - id: auth
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: "projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/github-pool/providers/github-provider"
          service_account: "github-actions-ci@project-7b071b48-8637-467a-80d.iam.gserviceaccount.com"

      - uses: google-github-actions/setup-gcloud@v2

      # 1. 현재 Standby VM 판별
      - id: standby
        run: |
          VM=$(gcloud compute instances list \
            --filter="labels.role=standby" \
            --zones="${{ env.ZONE }}" \
            --format="value(name)")
          echo "vm=$VM" >> "$GITHUB_OUTPUT"

      # 2. backend.env 생성 (GitHub Secrets 값으로)
      - run: |
          cat > backend.env <<EOF
          SPRING_DATASOURCE_URL=jdbc:mysql://${{ secrets.DB_PRIVATE_IP }}:3306/muro
          SPRING_DATASOURCE_USERNAME=muro
          SPRING_DATASOURCE_PASSWORD=${{ secrets.DB_PASSWORD }}
          GCS_BUCKET_NAME=muro-uploads
          WEATHER_API_KEY=${{ secrets.WEATHER_API_KEY }}
          MUSIC_API_KEY=${{ secrets.MUSIC_API_KEY }}
          AI_BASE_URL=http://ai:8000
          AI_SERVICE_TOKEN=${{ secrets.AI_SERVICE_TOKEN }}
          JWT_SECRET=${{ secrets.JWT_SECRET }}
          EOF

      # 3. Standby VM에 env 전송 + backend 컨테이너만 새 이미지로 교체
      - run: |
          gcloud compute scp backend.env "${{ steps.standby.outputs.vm }}:~/app/backend.env" \
            --zone="${{ env.ZONE }}" --tunnel-through-iap

          gcloud compute ssh "${{ steps.standby.outputs.vm }}" --zone="${{ env.ZONE }}" --tunnel-through-iap --command="
            cd ~/app &&
            export IMAGE_TAG=${{ needs.build-and-push.outputs.image_tag }} &&
            docker compose pull backend &&
            docker compose up -d backend
          "

      # 4. 배포 검증 (Health Check + Smoke Test)
      - run: |
          gcloud compute ssh "${{ steps.standby.outputs.vm }}" --zone="${{ env.ZONE }}" --tunnel-through-iap --command="
            curl -fsS http://localhost:8080/actuator/health
          "
          # TODO: 자물쇠 생성/조회 등 핵심 기능 Smoke Test 추가

      # 5. Blue-Green 전환
      - run: |
          ACTIVE_VM=$(gcloud compute instances list \
            --filter="labels.role=active" \
            --zones="${{ env.ZONE }}" \
            --format="value(name)")

          gcloud compute instances delete-access-config "$ACTIVE_VM" \
            --zone="${{ env.ZONE }}" --access-config-name="External NAT"

          gcloud compute instances add-access-config "${{ steps.standby.outputs.vm }}" \
            --zone="${{ env.ZONE }}" --access-config-name="External NAT" \
            --address="${{ secrets.MURO_PROD_IP }}"

          gcloud compute instances add-labels "${{ steps.standby.outputs.vm }}" --zone="${{ env.ZONE }}" --labels=role=active
          gcloud compute instances add-labels "$ACTIVE_VM" --zone="${{ env.ZONE }}" --labels=role=standby

```

### AI CD

```yaml
name: AI CD

on:
  push:
    branches: [main]

env:
  GCP_PROJECT_ID: project-7b071b48-8637-467a-80d
  GCP_REGION: asia-northeast3
  ZONE: asia-northeast3-a
  AR_REPO: ai
  IMAGE_NAME: ai

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    outputs:
      image_tag: ${{ steps.vars.outputs.image_tag }}
    steps:
      - uses: actions/checkout@v4

      - id: vars
        run: echo "image_tag=${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"

      - id: auth
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: "projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/github-pool/providers/github-provider"
          service_account: "github-actions-ci@project-7b071b48-8637-467a-80d.iam.gserviceaccount.com"

      - uses: google-github-actions/setup-gcloud@v2

      - run: gcloud auth configure-docker ${{ env.GCP_REGION }}-docker.pkg.dev

      - run: |
          IMAGE="${{ env.GCP_REGION }}-docker.pkg.dev/${{ env.GCP_PROJECT_ID }}/${{ env.AR_REPO }}/${{ env.IMAGE_NAME }}:${{ steps.vars.outputs.image_tag }}"
          docker build -t "$IMAGE" .
          docker push "$IMAGE"

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - id: auth
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: "projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/github-pool/providers/github-provider"
          service_account: "github-actions-ci@project-7b071b48-8637-467a-80d.iam.gserviceaccount.com"

      - uses: google-github-actions/setup-gcloud@v2

      # 1. 현재 Standby VM 판별
      - id: standby
        run: |
          VM=$(gcloud compute instances list \
            --filter="labels.role=standby" \
            --zones="${{ env.ZONE }}" \
            --format="value(name)")
          echo "vm=$VM" >> "$GITHUB_OUTPUT"

      # 2. ai.env 생성
      - run: |
          cat > ai.env <<EOF
          LLM_API_KEY=${{ secrets.LLM_API_KEY }}
          AI_SERVICE_TOKEN=${{ secrets.AI_SERVICE_TOKEN }}
          EOF

      # 3. Standby VM에 env 전송 + ai 컨테이너만 새 이미지로 교체
      - run: |
          gcloud compute scp ai.env "${{ steps.standby.outputs.vm }}:~/app/ai.env" \
            --zone="${{ env.ZONE }}" --tunnel-through-iap

          gcloud compute ssh "${{ steps.standby.outputs.vm }}" --zone="${{ env.ZONE }}" --tunnel-through-iap --command="
            cd ~/app &&
            export IMAGE_TAG=${{ needs.build-and-push.outputs.image_tag }} &&
            docker compose pull ai &&
            docker compose up -d ai
          "

      # 4. 배포 검증
      - run: |
          gcloud compute ssh "${{ steps.standby.outputs.vm }}" --zone="${{ env.ZONE }}" --tunnel-through-iap --command="
            curl -fsS http://localhost:8000/health
          "
          # TODO: 챗봇 등 핵심 AI 기능 Smoke Test 추가

      # 5. Blue-Green 전환
      - run: |
          ACTIVE_VM=$(gcloud compute instances list \
            --filter="labels.role=active" \
            --zones="${{ env.ZONE }}" \
            --format="value(name)")

          gcloud compute instances delete-access-config "$ACTIVE_VM" \
            --zone="${{ env.ZONE }}" --access-config-name="External NAT"

          gcloud compute instances add-access-config "${{ steps.standby.outputs.vm }}" \
            --zone="${{ env.ZONE }}" --access-config-name="External NAT" \
            --address="${{ secrets.MURO_PROD_IP }}"

          gcloud compute instances add-labels "${{ steps.standby.outputs.vm }}" --zone="${{ env.ZONE }}" --labels=role=active
          gcloud compute instances add-labels "$ACTIVE_VM" --zone="${{ env.ZONE }}" --labels=role=standby

```

- 참고자료 : https://blog.cliveai.com/setting-up-ci-cd-from-github-actions-to-a-virtual-machine-on-google-cloud-platform-gcp-5859a9a7a77d
- 참고자료 : https://dev.to/ivanchiou/cicd-pipeline-using-github-actions-to-deploy-to-google-cloud-platform-gcp-3105
- 참고자료 : https://medium.com/@pichakul03/ci-cd-pipelines-with-github-actions-and-gcp-4dc12c650a71
- 참고자료 : https://shiba-holic.tistory.com/82
- 참고자료 : https://medium.com/cloudtype/github-actions-private-registry%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-ci-cd-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0-a20e82af27fb

# 3. GCP SA 및 IAM 권한 생성 (CI/CD)

### 핵심 개념

1. GCP 서비스 계정(SA)에 Artifact Registry에 이미지 push할 권한을 준다.
2. GCP한테 "내 GitHub 레포에서 오는 요청이면 저 서비스 계정을 잠깐 빌려줘도 된다"고 등록해둔다 (이게 WIF Pool + Provider + 바인딩).
3. GitHub Actions는 실행될 때마다 "나 진짜 이 레포에서 실행 중이야"라는 일회용 신분증(OIDC 토큰)을 만들고, GCP는 그걸 확인해서 2번 등록된 요청이면 임시 토큰을 내어준다. 그 토큰으로 push한다.
- 키 파일을 저장 안 해도 되는 이유는 "영구 비밀번호" 대신 "매번 새로 발급되는 1회용 출입증"을 쓰기 때문

```bash

PROJECT_ID="project-7b071b48-8637-467a-80d"
SA_NAME="github-actions-ci"
GITHUB_ORG="100-hours-a-week"
```

**1) 서비스 계정 생성 + Artifact Registry 권한** 

```bash
gcloud iam service-accounts create"github-actions-ci" \
  --project="project-7b071b48-8637-467a-80d" \
  --display-name="GitHub Actions CI"

gcloud projects add-iam-policy-binding"project-7b071b48-8637-467a-80d" \
  --member="serviceAccount:"github-actions-ci"@"project-7b071b48-8637-467a-80d".iam.gserviceaccount.com" \
  --role="roles/artifactregistry.writer"
```

**2) Workload Identity Pool 생성**

```bash
gcloudiamworkload-identity-poolscreate"github-pool"\
--project="project-7b071b48-8637-467a-80d"\
--location="global"\
--display-name="GitHub Actions Pool"
```

**3) Provider 생성** 

```bash
gcloud iam workload-identity-pools providers create-oidc "github-provider" \

--project="project-7b071b48-8637-467a-80d" \

--location="global" \

--workload-identity-pool="github-pool" \

--display-name="GitHub Provider" \

--attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository" \

--attribute-condition="assertion.repository_owner=='100-hours-a-week'" \

--issuer-uri="https://token.actions.githubusercontent.com"
```

**4) 서비스 계정 바인딩 — 레포 3개**

```bash

for REPOin"KTB4-16th-FE""KTB4-16th-BE""KTB4-16th-AI";do
gcloudiamservice-accountsadd-iam-policy-binding\
""github-actions-ci"@"project-7b071b48-8637-467a-80d".iam.gserviceaccount.com"\
--project="project-7b071b48-8637-467a-80d"\
--role="roles/iam.workloadIdentityUser"\
--member="principalSet://iam.googleapis.com/projects/953840519216/locations/global/workloadIdentityPools/github-pool/attribute.repository/100-hours-a-week/KTB4-16th-FE"
--member="principalSet://iam.googleapis.com/projects/953840519216/locations/global/workloadIdentityPools/github-pool/attribute.repository/100-hours-a-week/KTB4-16th-BE"
--member="principalSet://iam.googleapis.com/projects/953840519216/locations/global/workloadIdentityPools/github-pool/attribute.repository/100-hours-a-week/KTB4-16th-AI"
done
```

**5) Provider 전체 경로 확인 (워크플로우에 넣을 값)**

```bash
gcloud iam workload-identity-pools providers describe "github-provider" \
  --project="project-7b071b48-8637-467a-80d" \
  --location="global" \
  --workload-identity-pool="github-pool" \
  --format="value(name)"
```

1. CD 를 위한 권한 부여 
- Compute Engine(VM)에 SSH로 로그인할 때, **가장 높은 관리자(root/sudo) 권한**
- IAP 터널 우회 접속 권한 부여

```bash
gcloud projects add-iam-policy-binding "project-7b071b48-8637-467a-80d" \
  --member="serviceAccount:github-actions-ci@project-7b071b48-8637-467a-80d.iam.gserviceaccount.com" \
  --role="roles/compute.osAdminLogin"

gcloud projects add-iam-policy-binding "project-7b071b48-8637-467a-80d" \
  --member="serviceAccount:github-actions-ci@project-7b071b48-8637-467a-80d.iam.gserviceaccount.com" \
  --role="roles/iap.tunnelResourceAccessor"
```

최종 값들

```bash
GCP_PROJECT_ID = project-7b071b48-8637-467a-80d
WORKLOAD_IDENTITY_PROVIDER = projects/953840519216/locations/global/workloadIdentityPools/github-pool/providers/github-provider
SERVICE_ACCOUNT = github-actions-ci@project-7b071b48-8637-467a-80d.iam.gserviceaccount.com
ARTIFACT_REGISTRY_HOST = asia-northeast3-docker.pkg.dev   
```

- 참고자료 : https://velog.io/@hwann/Github-actions%EC%97%90%EC%84%9C-GCP-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0
- 참고자료 : https://brownbears.tistory.com/601
- 참고자료 : https://armyost.tistory.com/458