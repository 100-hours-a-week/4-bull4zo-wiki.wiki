# MOA – GitHub Actions 기반 CI/CD 구축기

## **☁️ 개요**

> MOA 프로젝트는 프론트엔드(React), 백엔드(Spring Boot), AI(FastAPI) 팀이 동시에 개발 및 배포를 진행하는 협업 구조의 서비스이다.  
> 본 문서는 설계 문서를 기반으로 실제로 구축 및 운영 중인 CI/CD 구성 현황을 정리한 **구축기(운영 보고서)** 문서이다.

<br/>

 <details>
    <summary><strong>🚀 빅뱅배포 CI/CD 파이프라인 구축 및 운영</strong></summary>


## **☁️ 빅뱅 배포 MVP 개발 기간 CI/CD 흐름 요약**

| 구분        | 운영 방식                                | 비고                        |
|-------------|-------------------------------------------|-----------------------------|
| CI          | GitHub Actions 기반, 브랜치별 테스트/린트 분기 실행 | feature/dev/release/main 구분 |
| CD (Dev)    | GitHub Actions + systemd 수동 재기동     | Docker 일부 도입됨           |
| CD (Prod)   | 현재는 도입 전, 로컬 수동 배포           | Rolling Update 설계 있음     |
| 알림        | 미구현                     | -      |
| 릴리즈 방식 | 수동 승인 후 운영 반영                   | main 브랜치 기준             |

> **실제 운영 환경은 CI 중심이며, CD는 현재 Dev 환경까지만 적용됨.**

<br/>

## **☁️ 운영 브랜치 전략**

### 브랜치 구분

| 브랜치 이름      | 용도                         | 운영 방식            |
|------------------|------------------------------|----------------------|
| `feature/*`      | 기능 개발                    | CI 테스트 없음         |
| `develop`        | 통합 개발 브랜치              | CI 테스트 없음   |
| `release/*`      | 운영 반영 전 최종 점검        | CI 테스트 없음     |
| `main`           | 운영 브랜치                   | 현재는 수동 배포     |

<br/>

## **☁️ Dev 환경 배포 구조**

### FE 배포 흐름

```plaintext
1. develop 브랜치 push
2. GitHub Actions → 빌드 환경 준비 후 pnpm build
3. 빌드 산출물 (dist 폴더) GCS 버킷에 업로드
4. CDN 캐시 무효화
```
<details>
<summary>cicd-bigbang-dev.yml</summary>

```yaml
name: React BigBang CI/CD - Dev V1

on:
  push:
    branches:
      - dev

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    environment: dev

    steps:
    - name: Checkout source code
      uses: actions/checkout@v3

    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '20'

    - name: Install pnpm
      run: npm install -g pnpm

    - name: Install dependencies
      run: pnpm install

    - name: Build with Vite (with env)
      run: pnpm build
      env:
        VITE_API_URL: ${{ secrets.VITE_API_URL }}
        VITE_BASE_URL: ${{ secrets.VITE_BASE_URL }}
        VITE_KAKAO_AUTH_CLIENT_ID: ${{ secrets.VITE_KAKAO_AUTH_CLIENT_ID }}
        VITE_KAKAO_AUTH_URL: ${{ secrets.VITE_KAKAO_AUTH_URL }}
        VITE_PUBLIC_MSW: ${{ secrets.VITE_PUBLIC_MSW }}

    - name: Decode GCP service account key
      run: echo "${{ secrets.GCP_CICD_SSH_KEY }}" | base64 --decode > $HOME/gcp-key.json

    - name: Authenticate to GCP
      uses: google-github-actions/auth@v1
      with:
        credentials_json: ${{ secrets.GCP_CICD_SSH_KEY }}

    - name: Setup gcloud CLI
      uses: google-github-actions/setup-gcloud@v1
      with:
        project_id: ${{ secrets.GCP_PROJECT_ID }}

    - name: Deploy to GCS
      run: |
        gsutil -m rsync -r -d dist gs://${{ secrets.GCS_BUCKET_NAME }}
        gsutil web set -m index.html -e index.html gs://${{ secrets.GCS_BUCKET_NAME }}
    - name: Invalidate Cloud CDN cache
      run: |
        gcloud compute url-maps invalidate-cdn-cache ${{ secrets.GCP_URL_MAP_NAME }} \
          --path "/*" \
          --project=${{ secrets.GCP_PROJECT_ID }}
```
</details>

<br/>

### BE 배포 흐름

```plaintext
1. develop 브랜치 push
2. GitHub Actions → EC2 SSH 접속
3. 기존 프로세스 종료 (systemd)
4. 새 jar 빌드 후 재기동
```
<details>
<summary>cicd-bigbang-dev.yml</summary>

```yaml
name: SpringBoot BigBang CI/CD - Dev V1

on:
  push:
    branches:
      - develop

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    environment: dev

    steps:
      - name: 🐵 Checkout Repository
        uses: actions/checkout@v3

      - name: 🐵 Set up JDK 21
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '21'

      - name: 🐵 Grant execute permission to Gradle
        run: chmod +x gradlew

      - name: 🐵 Build with Gradle (Without Tests)
        run: |
          echo "🐵 Building JAR without tests..."
          ./gradlew clean build -x test || { echo '🚨 Build failed!'; exit 1; }
          echo "✅ Build completed successfully!"
      - name: 🐵 Save SSH Key
        run: |
          echo "🐵 Saving SSH key..."
          echo "${{ secrets.GCP_CICD_SSH_KEY }}" > key.pem
          chmod 600 key.pem
          echo "✅ SSH key saved!"
      - name: 🐵 Deploy to GCP VM
        run: |
          echo "🐵 Sending JAR to GCP..."
          scp -i key.pem -o StrictHostKeyChecking=no \
            build/libs/moa-server-0.0.1-SNAPSHOT.jar \
            cicd@${{ secrets.GCP_BE_DEV_HOST }}:/home/cicd/moa-server-0.0.1-SNAPSHOT.jar || {
              echo "🚨 Failed to upload JAR!"; exit 1;
            }
          echo "✅ JAR uploaded successfully!"
          echo "🐵 Writing .env on remote server..."
          ssh -i key.pem -o StrictHostKeyChecking=no cicd@${{ secrets.GCP_BE_DEV_HOST }} << 'EOF'
            cat <<EENV | sudo tee /home/cicd/moa-backend.env > /dev/null
          SPRING_PROFILES_ACTIVE=${{ secrets.SPRING_PROFILE }}
          SPRING_DATASOURCE_URL=${{ secrets.DB_URL }}
          SPRING_DATASOURCE_USERNAME=${{ secrets.DB_USERNAME }}
          SPRING_DATASOURCE_PASSWORD=${{ secrets.DB_PASSWORD }}
          JWT_SECRET=${{ secrets.JWT_SECRET }}
          FRONTEND_URL=${{ secrets.FRONTEND_URL }}
          AI_SERVER_URL=${{ secrets.AI_SERVER_URL }}
          KAKAO_CLIENT_ID=${{ secrets.KAKAO_CLIENT_ID }}
          EENV
            sudo chmod 600 /home/cicd/moa-backend.env
            sudo chown cicd:cicd /home/cicd/moa-backend.env
            echo "✅ .env file written and secured!"
          EOF
      - name: 🐵 Restart systemd Service
        run: |
          echo "🐵 Restarting Spring Boot systemd service..."
          ssh -i key.pem -o StrictHostKeyChecking=no cicd@${{ secrets.GCP_BE_DEV_HOST }} << 'EOF'
            echo "🐵 Running daemon-reload and restarting moa-backend..."
            sudo systemctl daemon-reload || { echo "🚨 daemon-reload failed!"; exit 1; }
            sudo systemctl restart moa-backend || { echo "🚨 Failed to restart service!"; exit 1; }
            sleep 7
            echo "✅ Service restarted successfully!"
            echo "🐵 Checking process..."
            if ! sudo pgrep -f 'java -jar' > /dev/null; then
              echo "🚨 Spring Boot process not running!"
              exit 1
            fi
            echo "✅ Spring Boot process is running!"
            echo "🐵 Tail last 20 lines of server.log:"
            sudo tail -n 20 /home/cicd/server.log || echo "🚨 Failed to read server.log"
          EOF
```
</details>

<br/>

### AI 배포 흐름

```plaintext
1. develop 브랜치 push
2. 클라우드 개발자 → EC2 SSH 접속
3. 환경 변수 및 로그 준비
4. 패키지 설치
5. 서버 실행 및 로그 확인
```
<details>
<summary>setup_ai_server.sh</summary>

```sh
#!/bin/bash

echo "시스템 패키지 업데이트"
sudo apt-get update

echo "레포 클론 및 브랜치 이동"
git clone <repo 주소>
cd 4-bull4zo-ai || exit
git checkout develop

echo ".env 파일 열기 (수동 입력 필요)"
sudo vi .env
echo ".env 파일 작성 후 저장하세요!"

echo "logs 폴더 생성"
mkdir -p logs

echo "필수 프로그램 설치 (Python, pip, uvicorn)"
sudo apt-get install -y python3 python3-pip uvicorn

echo "NVIDIA Driver 설치"
sudo apt-get install -y nvidia-driver-525

echo "시스템 재부팅 필요! 이후 다시 스크립트 이어서 실행하세요."
read -p "재부팅 하시겠습니까? (y/n): " confirm
if [[ "$confirm" == "y" ]]; then
  sudo reboot
else
  echo "🚨 설치 중단됨"
  exit 1
fi
```
</details>

<details>
<summary>setup_after_reboot.sh</summary>

```sh
#!/bin/bash

cd 4-bull4zo-ai || exit

echo "requirements.txt 기반 설치"
pip install -r requirements.txt

echo "추가 패키지 설치"
pip install langchain-community langchain-openai einops timm
pip install av opencv-python decord
pip install docx2txt chromadb python-dotenv transformers

echo "서버 백그라운드 실행"
nohup python3 app.py > app.log 2>&1 &

echo "로그 확인 중..."
sleep 3
tail -f app.log
```
</details>

</br>
<br/>

## **☁️ 운영 환경(Prod) 상태**

| 항목 | 내용 |
|------|------|
| Rolling Update 설계 | 설계는 완료됨 (8080 → 8081 헬스체크 방식) |
| 실제 도입 상태 | 아직 도입 전, main 브랜치 → 수동 배포 |
| 향후 계획 | Health check → Nginx 전환 자동화 예정 |

[ 다이어그램 추가 예정 ]
> 현재는 단일 EC2 + 수동 배포

</br>

## **☁️ 운영 상의 이슈 및 개선 필요 항목**

| 항목 | 현재 상황 | 개선 방향 |
|------|------------|------------|
| **Prod 배포 자동화** | main 브랜치 수동 배포 진행 중 | Docker 기반 Rolling Update 적용 및 브랜치 태그 기준 배포 전환 예정 |
| **AI 서버 배포 관리** | EC2 수동 실행 중, 재부팅 시 수동 재시작 필요 | Docker 기반 운영 전환 및 systemd 등록 검토 |
| **테스트 자동화** | 백엔드 단위 테스트만 수동 수행 | coverage 도구 연동 및 PR 기준 테스트 자동화 도입 검토 중 |
| **Docker 도입 범위** | BE & AI 컨테이너화, FE는 GCS 정적 배포 유지 | 전체 서비스 통합 Docker 구성으로 이관 계획 |

<br/>

## **☁️ 향후 개선 계획**

1. prod 브랜치 자동화 배포 적용
2. Rolling Update & Health Check 전환
3. Slack or Discord 연동
4. Docker CI/CD 전체 통합 (AI 포함)

<br/>

## ☁️ 결론

> 지금까지의 CI/CD 구축은 **개발 속도와 안정성 확보**를 중심으로 **1차적인 자동화 체계 구축에 성공**했다.  
> 향후 서비스 확장에 맞춰 Rolling Update, 무중단 배포, 고도화된 테스트 전략으로 **CI/CD 체계를 성숙시키는 것이 목표**이다.

</details>