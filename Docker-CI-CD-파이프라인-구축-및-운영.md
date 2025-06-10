## ☁️ Docker 기반 CI/CD 전환기 – 실서비스 자동화 여정

> MOA 프로젝트의 초기 CI/CD는 개발 속도 확보를 위한 빅뱅 배포 기반 수동 배포 구조로 시작했다.  
> 이후 Docker 기반으로 전환되며, **이미지 빌드 – 레지스트리 푸시 – 서버 배포 – 서비스 재시작**까지 일련의 프로세스를 자동화함으로써 **운영 안정성과 배포 일관성**을 확보했다.

<br/>

## ☁️ 전환 배경 및 필요성

| 항목 | 빅뱅 배포 당시 | Docker CI/CD 도입 이유 |
|------|----------------|--------------------------|
| 배포 방식 | 수동 배포 (GCS 업로드, SCP, systemd 수동 재시작) | 이미지 빌드 & 자동화된 컨테이너 재시작 |
| 환경 설정 | 수동 `.env` 생성 및 배포 | `.env` 포함한 컨테이너 단위 구성 |
| 재현성 | 개발 환경과 운영 환경 차이 존재 | 동일한 이미지 사용으로 재현성 보장 |
| 운영 효율 | 서버 재부팅 시 AI 서버 다운, 재배포 불편 | systemd & Docker로 자동 복구 가능 |
| 버전 관리 | 배포 버전 별 차이가 없어 롤백 불편 | 이미지 태그로 버전 관리, 롤백 용이 |

<br/>

## ☁️ 전체 배포 플로우 개요

```plaintext
1. main / develop / release 브랜치 푸시
2. GitHub Actions:
   - Docker 이미지 빌드
   - DockerHub 푸시
   - EC2 접속 → 기존 컨테이너 종료 및 최신 이미지 pull
   - 새 컨테이너 실행
3. 배포 결과 로그 출력
```

<br/>

## ☁️ 브랜치 전략 및 CI 구성 변화

| 브랜치 유형 | CI 동작 | 배포 방식 | 비고 |
|-------------|---------|------------|------|
| `feature/*` | 린트/테스트만 | 없음 | PR 시 사전 확인용 |
| `develop` | 빌드 + dev 배포 | dev 서버 자동 배포 | 테스트 환경 |
| `release/*` | 빌드만 | 없음 | QA 및 리허설 용도 |
| `main` | 빌드 + prod 배포 | prod 서버 자동 배포 | 태깅 기준 prod 적용 |

<br/>

## ☁️ Docker 기반 배포 구조

### 공통 구성

- `Dockerfile` → 애플리케이션별 작성 (BE, AI)
- `.env` → GitHub Secrets과 doppler에서 관리

### Backend CI/CD 흐름

| 단계 | 설명 |
|------|------|
| Build | Gradle 빌드 + Dockerfile 기반 이미지 빌드 |
| Push | DockerHub에 Push |
| Deploy | EC2 SSH 접속 후 기존 컨테이너 종료 → 최신 이미지 pull → 새 컨테이너 실행 |
| Infra | LB + systemd 사용 (헬스체크, 재시작 보장) |

### AI 서버 배포 흐름

| 항목 | 기존 방식 | Docker 전환 후 |
|------|-----------|----------------|
| 환경 구성 | 수동 `.env`, 수동 패키지 설치 | Dockerfile + requirements.txt |
| 실행 방식 | `nohup` 수동 실행 | systemd 서비스로 자동 실행 |
| 로그 확인 | `tail -f app.log` 수동 확인 | `docker logs`, `journalctl` 가능 |

<br/>

## ☁️ 기술적 개선 포인트

| 항목 | 빅뱅 배포 | Docker CI/CD 전환 후 |
|------|-----------|------------------------|
| 배포 속도 | 수동 (최대 30분 소요) | CI 푸시 후 1~2분 내 자동화 |
| 환경 일관성 | 서버마다 차이 존재 | 이미지 기반으로 완전 동일 |
| AI 모델 크기 | 13GB | Docker 이미지 4GB |
| 자동 태깅 | 없음, 개발자 수동 등록 | 코드 내 명시된 버전으로 자동 태깅 |

<br/>

## ☁️ SpringBoot Docker CI/CD 상세
### Dockerfile 구성

<details>
<summary>Dockerfile</summary>

```
FROM gradle:8.5-jdk21 AS builder
WORKDIR /app

COPY build.gradle settings.gradle gradlew ./
COPY gradle/ gradle/
RUN chmod +x gradlew

RUN ./gradlew dependencies --no-daemon || true

COPY . .
RUN ./gradlew clean build -x test

FROM eclipse-temurin:21-jdk
WORKDIR /app

COPY --from=builder /app/build/libs/moa-server-*.jar app.jar

CMD ["java", "-jar", "app.jar"]

```

</details>

<details>
<summary>Dockerfile.dev</summary>

```
FROM gradle:8.5-jdk21 AS builder
WORKDIR /app

COPY build.gradle settings.gradle gradlew ./
COPY gradle/ gradle/
RUN chmod +x gradlew

RUN ./gradlew dependencies --no-daemon || true

COPY . .
RUN ./gradlew clean build -x test

FROM eclipse-temurin:21-jdk
WORKDIR /app

COPY --from=docker.elastic.co/observability/apm-agent-java:latest \
/usr/agent/elastic-apm-agent.jar \
/elastic-apm-agent.jar

COPY --from=builder /app/build/libs/moa-server-*.jar app.jar

CMD ["java", "-javaagent:/elastic-apm-agent.jar", "-jar", "app.jar"]

```

</details>

| 항목 | Dockerfile | Dockerfile.dev |
|------|------------|----------------|
| **목적** | 운영 배포용 (prod) | 개발/관측용 (dev) |
| **기본 베이스 이미지** | `gradle:8.5-jdk21` + `eclipse-temurin:21-jdk` | 동일 |
| **APM 에이전트 포함 여부** | 없음, 경량 APM 툴인 signoz 활용 | elastic-apm-agent.jar 적용, 부하테스트 등에 활용 |
| **추가 COPY** | 없음 | `COPY --from=docker.elastic.co/observability/apm-agent-java:latest` |
| **실행 커맨드** | `java -jar app.jar` | `java -javaagent:/elastic-apm-agent.jar -jar app.jar` |
| **사용 시점** | `main` 브랜치 운영 배포 | `develop` 브랜치, APM 연동 테스트 등 |

- `Dockerfile`: 운영에 최적화된 경량 이미지
- `Dockerfile.dev`: Elastic APM 연동 포함, 개발 및 모니터링 환경용

### CI/CD 구성
<details>
<summary>cicd-docker.yml</summary>

```yml
name: SpringBoot Docker CI/CD - Unified

on:
  push:
    branches:
      - main
      - develop
      - cicd/**
      - release/**

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    environment: ${{ github.ref_name == 'main' && 'prod' || 'dev' }}


    steps:
      - name: 🐵 Checkout Repository
        uses: actions/checkout@v3
        with:
          persist-credentials: false

      - name: 🐵 Set up JDK 21
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '21'

      - name: 🐵 Grant execute permission to Gradle
        run: chmod +x gradlew

      - name: 🐵 Extract version from build.gradle
        id: version
        if: github.ref_name == 'main' 
        run: |
          VERSION=$(grep '^version' build.gradle | awk -F"'" '{print $2}')
          echo "version=$VERSION"
          echo "version=$VERSION" >> $GITHUB_OUTPUT

      - name: 🐵 Create Git Tag (if not exists)
        if: github.ref_name == 'main' 
        env:
          GH_PAT: ${{ secrets.GH_PAT }}
        run: |
          echo "현재 토큰: ${GH_PAT:0:4}****"
          git remote set-url origin https://x-access-token:${GH_PAT}@github.com/${{ github.repository }}
          git config --get remote.origin.url

          git fetch --tags
          TAG=${{ steps.version.outputs.version }}
          if git rev-parse "refs/tags/$TAG" >/dev/null 2>&1; then
            echo "✅ Tag $TAG already exists"
          else
            git config user.name "github-actions[bot]"
            git config user.email "github-actions[bot]@users.noreply.github.com"
            git tag $TAG
            git remote set-url origin https://x-access-token:${GH_PAT}@github.com/${GITHUB_REPOSITORY}
            git push origin $TAG
            echo "✅ Created Git tag: $TAG"
          fi

      - name: 🐵 Build JAR (no tests)
        run: |
          echo "🐵 Building JAR without tests..."
          ./gradlew clean build -x test || { echo '🚨 Build failed!'; exit 1; }
          echo "✅ Build completed successfully!"


      - name: 🐵 Docker Login to DockerHub
        run: echo "${{ secrets.DOCKERHUB_TOKEN }}" | docker login -u ${{ secrets.DOCKERHUB_USERNAME }} --password-stdin

      - name: 🐵 Set Docker Tag
        id: tagger
        run: |
          REF_NAME=${{ github.ref_name }}
          COMMIT_SHA=${{ github.sha }}

          # 기본값: dev 이미지
          IMAGE_NAME=4moa/moa-be-dev
          TAG=${COMMIT_SHA::7}

          # main 레포인 경우
          if [[ "$REF_NAME" == "main" ]] ; then
            IMAGE_NAME=4moa/moa-be
            TAG=${{ steps.version.outputs.version }}
          fi

          echo "Image Name: $IMAGE_NAME"
          echo "Tag: $TAG"

          echo "image_name=$IMAGE_NAME" >> $GITHUB_OUTPUT
          echo "tag=$TAG" >> $GITHUB_OUTPUT

      - name: 🐵 Build & Push Docker Image
        run: |
          REF_NAME=${{ github.ref_name }}

          DOCKERFILE_PATH=Dockerfile
          if [[ "$REF_NAME" != "main" ]]; then
            DOCKERFILE_PATH=Dockerfile.dev
          fi

          echo "🐵 Using Dockerfile: $DOCKERFILE_PATH"

          docker buildx build \
            --platform linux/amd64 \
            -f $DOCKERFILE_PATH \
            -t ${{ steps.tagger.outputs.image_name }}:${{ steps.tagger.outputs.tag }} \
            --push .

          echo "✅ Docker image pushed: ${{ steps.tagger.outputs.image_name }}:${{ steps.tagger.outputs.tag }}"

      - name: 🐵 Save SSH Key
        run: |
          echo "${{ secrets.GCP_CICD_SSH_KEY }}" > key.pem
          chmod 600 key.pem

      - name: 🐵 Deploy to Remote Server
        env:
          IMAGE_NAME: ${{ steps.tagger.outputs.image_name }}
          IMAGE_TAG: ${{ steps.tagger.outputs.tag }}
          REF_NAME: ${{ github.ref_name }}

        run: |
          ssh -i key.pem -o StrictHostKeyChecking=no cicd@${{ secrets.GCP_BE_HOST }} <<EOF
            set -e
            
            IMAGE_NAME=${IMAGE_NAME}
            IMAGE_TAG=${IMAGE_TAG}

            echo "${{ secrets.DOCKERHUB_TOKEN }}" | docker login -u "${{ secrets.DOCKERHUB_USERNAME }}" --password-stdin

            echo "🐵 Pulling image \$IMAGE_NAME:\$IMAGE_TAG"
            docker pull \$IMAGE_NAME:\$IMAGE_TAG

            echo "🐵 Stopping existing container..."
            docker stop moa-backend || true
            docker rm moa-backend || true

            echo "🐵 Writing .env on remote server..."
            if [[ "$REF_NAME" == "main" ]]; then
              cat <<EENV | sudo tee 경로.env > /dev/null
          SPRING_PROFILES_ACTIVE=${{ secrets.SPRING_PROFILE }}
          SPRING_DATASOURCE_URL=${{ secrets.DB_URL }}
          ...
          OTEL_RESOURCE_ATTRIBUTES=${{ secrets.OTEL_RESOURCE_ATTRIBUTES }}
          EENV
            else
              cat <<EENV | sudo tee 경로.env > /dev/null
          SPRING_PROFILES_ACTIVE=${{ secrets.SPRING_PROFILE }}
          SPRING_DATASOURCE_URL=${{ secrets.DB_URL }}
          ...
          ELASTIC_APM_ENVIRONMENT=${{ secrets.ELASTIC_APM_ENVIRONMENT }}
          EENV
            fi

            sudo chmod 600 경로.env
            sudo chown cicd:cicd 경로.env

            echo "🐵 Running new container..."
            docker run -d --name moa-backend \
              --env-file 경로.env \
              -p 8080:8080 \
              --restart unless-stopped \
              \$IMAGE_NAME:\$IMAGE_TAG


            echo "🐵 Pruning unused Docker images (safe cleanup)"
            docker image prune -af --filter "until=48h" || true

            echo "🐵 Listing running containers..."  
            echo "✅ Container started!"
            docker ps

          EOF

```

</details>

#### 1. 브랜치 기반 환경 분기 처리
```yaml
environment: ${{ github.ref_name == 'main' && 'prod' || 'dev' }}
```
- `main` 브랜치일 경우 `prod`, 나머지는 자동으로 `dev` 환경으로 설정
- 단일 워크플로 파일에서 운영/개발 분기 없이 유연하게 처리
#### 2. 버전 추출 및 Git 태그 자동화
```yaml
- name: 🐵 Extract version from build.gradle
  id: version
  if: github.ref_name == 'main' 
  run: |
    VERSION=$(grep '^version' build.gradle | awk -F"'" '{print $2}')
    echo "version=$VERSION"
    echo "version=$VERSION" >> $GITHUB_OUTPUT

- name: 🐵 Create Git Tag (if not exists)
  if: github.ref_name == 'main' 
  env:
    GH_PAT: ${{ secrets.GH_PAT }}
  run: |
    echo "현재 토큰: ${GH_PAT:0:4}****"
    git remote set-url origin https://x-access-token:${GH_PAT}@github.com/${{ github.repository }}
    git config --get remote.origin.url

    git fetch --tags
    TAG=${{ steps.version.outputs.version }}
    if git rev-parse "refs/tags/$TAG" >/dev/null 2>&1; then
      echo "✅ Tag $TAG already exists"
    else
      git config user.name "github-actions[bot]"
      git config user.email "github-actions[bot]@users.noreply.github.com"
      git tag $TAG
      git push origin $TAG
      echo "✅ Created Git tag: $TAG"
    fi
```
- `build.gradle`에서 `version` 값을 파싱해 자동으로 Git 태그 생성
- 태그 중복 방지 로직 포함 → 이미 존재하는 태그는 건너뜀
- 릴리즈 버전 관리를 사람 개입 없이 자동화해 CI/CD와 배포 추적 연결
- GitHub Token 사용 시 보안을 위해 Personal Access Token (GH_PAT) 사용

#### 3. 롤백을 위한 유일성 보장 Docker tag 생성
```yaml
- name: 🐵 Set Docker Tag
  id: tagger
  run: |
    REF_NAME=${{ github.ref_name }}
    COMMIT_SHA=${{ github.sha }}

    IMAGE_NAME=4moa/moa-be-dev
    TAG=${COMMIT_SHA::7}

    if [[ "$REF_NAME" == "main" ]] ; then
      IMAGE_NAME=4moa/moa-be
      TAG=${{ steps.version.outputs.version }}
    fi

    echo "Image Name: $IMAGE_NAME"
    echo "Tag: $TAG"

    echo "image_name=$IMAGE_NAME" >> $GITHUB_OUTPUT
    echo "tag=$TAG" >> $GITHUB_OUTPUT
```
- 브랜치에 따라 운영/개발용 이미지 이름 및 태그 지정
- Prod 배포는 버전 기반, Dev 배포는 커밋 SHA 기반

#### 4. Dockerfile 자동 선택 (운영/개발 분리)
```yaml
- name: 🐵 Build & Push Docker Image
  run: |
    REF_NAME=${{ github.ref_name }}

    DOCKERFILE_PATH=Dockerfile
    if [[ "$REF_NAME" != "main" ]]; then
      DOCKERFILE_PATH=Dockerfile.dev
    fi

    echo "🐵 Using Dockerfile: $DOCKERFILE_PATH"

    docker buildx build \
      --platform linux/amd64 \
      -f $DOCKERFILE_PATH \
      -t ${{ steps.tagger.outputs.image_name }}:${{ steps.tagger.outputs.tag }} \
      --push .

    echo "✅ Docker image pushed: ${{ steps.tagger.outputs.image_name }}:${{ steps.tagger.outputs.tag }}"
```
- 운영(main) 브랜치는 `Dockerfile` 사용 → APM 등 포함 안 됨
- 개발/테스트 브랜치는 `Dockerfile.dev` 사용 → Elastic APM 포함
- 목적에 맞는 이미지를 자동으로 분리 빌드

#### 5. SSH 서버 접속 후 컨테이너 관리 및 실행
```yaml
- name: 🐵 Deploy to Remote Server
env:
  IMAGE_NAME: ${{ steps.tagger.outputs.image_name }}
  IMAGE_TAG: ${{ steps.tagger.outputs.tag }}
  REF_NAME: ${{ github.ref_name }}

  run: |
  ssh -i key.pem -o StrictHostKeyChecking=no cicd@${{ secrets.GCP_BE_HOST }} <<EOF
  set -e

  IMAGE_NAME=${IMAGE_NAME}
  IMAGE_TAG=${IMAGE_TAG}

  echo "${{ secrets.DOCKERHUB_TOKEN }}" | docker login -u "${{ secrets.DOCKERHUB_USERNAME }}" --password-stdin

  echo "🐵 Pulling image \$IMAGE_NAME:\$IMAGE_TAG"
  docker pull \$IMAGE_NAME:\$IMAGE_TAG

  echo "🐵 Stopping existing container..."
  docker stop moa-backend || true
  docker rm moa-backend || true

  echo "🐵 Writing .env on remote server..."
  if [[ "$REF_NAME" == "main" ]]; then
  ... 시크릿 주입
  ... 운영/개발 환경에 따라 .env 내용 상이

  echo "🐵 Running new container..."
  docker run -d --name moa-backend \
      --env-file /home/cicd/moa-backend.env \
      -p 8080:8080 \
      --restart unless-stopped \
      \$IMAGE_NAME:\$IMAGE_TAG


  echo "🐵 Pruning unused Docker images (safe cleanup)"
  docker image prune -af --filter "until=48h" || true

  echo "🐵 Listing running containers..."   
  echo "✅ Container started!"
  docker ps
```
- 기존 컨테이너 종료 및 제거
- .env 파일 브랜치에 따라 분기 생성
- 새 이미지 pull 및 컨테이너 실행
- 이미지 정리 (48시간 이상된 것 삭제)
- 컨테이너 상태 확인

<br/>

## ☁️ FastAPI Docker CI/CD 상세

### Dockerfile 구성
```docker
FROM nvidia/cuda:12.2.0-runtime-ubuntu22.04

RUN apt-get update && apt-get install -y \
    python3 python3-pip git ffmpeg libsm6 libxext6 wget curl && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .

RUN pip3 install --no-cache-dir -r requirements.txt

COPY . .

RUN mkdir -p /app/logs

ENV PYTHONUNBUFFERED=1

EXPOSE 8000

CMD ["python3", "app.py"]
```

### CI/CD 구성
#### 1. 브랜치 기준 트리거 설정

```yaml
on:
  push:
    branches:
      - main
```
- main 브랜치에 push 되었을 때만 트리거
- 별도의 develop 또는 release 브랜치는 없음
- 단일 운영 파이프라인으로 관리


#### 2. 버전 추출 및 Git 태그 자동화
```yaml
- name: Extract Version
  id: version
  run: |
    VERSION=$(grep '__version__ *= *"v' src/version.py | sed -E 's/.*"([^"]+)".*/\1/')
    echo "Extracted version: $VERSION"
    echo "version=$VERSION" >> $GITHUB_OUTPUT

- name: Setup Git config
  run: |
    git config user.name "github-actions[bot]"
    git config user.email "github-actions[bot]@users.noreply.github.com"

- name: Set remote URL with PAT
  env:
    GH_PAT: ${{ secrets.GH_PAT }}
  run: |
    git remote set-url origin https://x-access-token:${GH_PAT}@github.com/${{ github.repository }}
    git fetch --tags

- name: Create Git Tag (if not exists)
  if: github.ref_name == 'main'
  env:
    GH_PAT: ${{ secrets.GH_PAT }}
  run: |
    TAG=${{ steps.version.outputs.version }}
    if git rev-parse "refs/tags/$TAG" >/dev/null 2>&1; then
      echo "✅ Tag $TAG already exists"
    else
      git tag $TAG
      git push origin $TAG
      echo "✅ Created Git tag: $TAG"
    fi
```
- `src/version.py`에 정의된 버전 문자열을 추출해 GitHub Actions에서 사용
- 해당 버전이 Git 태그에 존재하지 않으면 자동 생성 및 푸시
- GitHub Actions 내부에서 Git 인증을 위해 `GH_PAT` 사용


#### 3. Docker 이미지 빌드 및 푸시
```yaml
- name: Extract Tag & Set Image Name
  id: tagger
  run: |
    REF=${GITHUB_REF##*/}
    COMMIT_SHA=${GITHUB_SHA}
    IMAGE_NAME="4moa/moa-ai"
    TAG=""

    if [[ "$GITHUB_REF" == "refs/heads/main" ]]; then
      TAG="${{ steps.version.outputs.version }}"
    else
      echo "❌ Not a deployable ref: $GITHUB_REF"
      exit 1
    fi

    echo "tag=${TAG}" >> "$GITHUB_OUTPUT"
    echo "image_name=${IMAGE_NAME}" >> "$GITHUB_OUTPUT"

- name: DockerHub Login
  run: echo "${{ secrets.DOCKERHUB_TOKEN }}" | docker login -u ${{ secrets.DOCKERHUB_USERNAME }} --password-stdin

- name: Verify tag
  run: |
    if [ -z "${{ steps.tagger.outputs.tag }}" ]; then
      echo "❌ TAG is empty. Stopping."
      exit 1
    fi

- name: Build & Push Docker Image
  run: |
    docker build -t ${{ steps.tagger.outputs.image_name }}:${{ steps.tagger.outputs.tag }} .
    docker push ${{ steps.tagger.outputs.image_name }}:${{ steps.tagger.outputs.tag }}
```
- GitHub ref에서 태그를 추출하고, Docker 이미지에 적용
- 버전 기반으로 DockerHub에 푸시
- main 외 브랜치에서는 배포되지 않도록 제한


#### 4. GCP 서버 배포
```yaml
- name: Save SSH Key
  run: |
    echo "${{ secrets.GCP_CICD_SSH_KEY }}" > key.pem
    chmod 600 key.pem

- name: Deploy to GCP AI Server
  env:
    IMAGE_NAME: ${{ steps.tagger.outputs.image_name }}
    IMAGE_TAG: ${{ steps.tagger.outputs.tag }}
  run: |
    ssh -i key.pem -o StrictHostKeyChecking=no cicd@${{ secrets.GCP_AI_HOST }} <<EOF
      set -e

      echo "${{ secrets.DOCKERHUB_TOKEN }}" | docker login -u "${{ secrets.DOCKERHUB_USERNAME }}" --password-stdin

      docker stop moa-ai || true
      docker rm -f moa-ai || true
      docker image prune -af --filter "until=48h" || true

      docker pull \$IMAGE_NAME:\$IMAGE_TAG

      echo "Generating .env file"
      ... 시크릿 주입


      docker run -d --name moa-ai \
        --restart unless-stopped \
        --gpus all \
        -p 8000:8000 \
        --env-file /home/cicd/.env \
        \$IMAGE_NAME:\$IMAGE_TAG

      docker ps
      docker cp ./RAG_data.docx moa-ai:/app
    EOF
```
- DockerHub에서 최신 이미지를 pull
- .env 파일은 secrets 기반으로 자동 생성
- GPU 서버에서 Docker 컨테이너를 백그라운드 실행 (`--gpus all`)
- 운영 서버에서 컨테이너 자동 재시작되도록 구성됨

<br/>

## ☁️ 결론

> Docker 기반 CI/CD 도입을 통해  
> **배포 자동화 → 운영 신뢰도 개선 → 개발 속도 향상**의 선순환 구조를 만들었다.  
> 앞으로도 팀의 성장 속도에 맞춰 CI/CD를 계속 발전시켜 나가며,  
> 무중단 배포와 가시성 확보를 위한 고도화 작업을 이어갈 계획이다.