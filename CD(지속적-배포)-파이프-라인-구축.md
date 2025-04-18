# CD (Continous Delivery) 도입 과정 문서
- CD 파이프 라인의 도입 과정에 있어, 서비스에 도입 채택한 방식은 Continuous Delivery 방식으로, 조건부 자동 배포 방식을 채택
- 이후 아키텍처의 고도화 및 CI/CD 파이프라인을 재구성 하며 완전한 Continuous Deployment 방식으로의 전환 논의 예정

## 1. CD 도입의 필요성

### 도입 배경
- **빠른 배포 주기** 확보 및 릴리즈 자동화
    - 초기 배포 이후 기능 수정 및 추가 시의 비주기적인 배포 일정 감안
- 수동 실수 방지 및 안정적인 운영 확보
- 실패 시 자동 롤백 전략 구축 가능 
    - 수동 배포로 인한 Downtime 발생 방지
- 단일 서버 환경에서도 **무중단 배포 실현 가능** 
    - 초기 배포 이후 서비스 시, 서비스 특성상 실시간 투표의 안정성을 위해 무중단 배포의 필요성 재고

### GitHub Actions 도입 이유
- GitHub 내에서 CI/CD 통합 관리
- GitHub Secrets를 활용한 보안 유지 (DB P/W, 토큰, SSH key 등 민감 정보)
- 별도 비용 없이 사용 가능 (Public 기준)
- Slack, Discord 등 알림 연동 확장성 우수 (빠른 대응과 협업 체계 구축)

---

## 2. 배포 전략

### 배포 범위 및 방식
| 환경 | 방식 |
|------|------|
| Dev | CI 완료 후 자동 배포 |
| Production | 수동 승인 후 배포 (필요 시) |

### 선택 전략: **Rolling Update** (Github Actions + Nginx +systemd)
- 기존 버전은 포트 `8080`, 새 버전은 `8081`에서 실행
- Health Check로 정상 작동 확인 후 Nginx 설정 전환
- 실패 시 `8081` 종료 → 이전 상태 유지

---

## 3. 배포 흐름 요약

### 배포 흐름

```plaintext
1. main 브랜치 push → GitHub Actions 트리거
2. CI: 빌드 및 테스트 수행
3. 빌드 결과물 EC2로 전송 (SCP)
4. EC2에서 새 버전 백그라운드 실행 (포트 8081)
5. Health Check: curl /health
6. 성공 시 Nginx 설정 수정 (8081로 변경) + reload
7. 이전 버전 종료 (포트 8080 kill)
8. 실패 시 새 프로세스 종료 (롤백)
```

### CD 파이프라인 흐름도
![CD-pipeline drawio](https://github.com/user-attachments/assets/e91ae7bc-4082-4a1e-9555-61e46286a2bc)

---

## 4. 헬스 체크 & 롤백 전략

### 헬스 체크
- `curl http://localhost:8081/health`
- 최대 10회, 30초 간 상태 확인
- 실패 시 새 프로세스 종료 → 이전 상태 유지

### 롤백 처리
```bash
# 수동 롤백 스크립트 예시 (8081 종료)
kill $(lsof -t -i:8081) || true
```

---

## 5. 전체 구성 파일

### 1) `.github/workflows/deploy.yml`
```
name: Rolling Update CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Build JAR
        run: ./gradlew clean build

      - name: Upload to EC2 (new JAR with timestamp)
        uses: appleboy/scp-action@v0.1.4
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ubuntu
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          source: "build/libs/app.jar"
          target: "/home/ubuntu/deploy/app-NEW.jar"

      - name: Rolling Update on EC2
        uses: appleboy/ssh-action@v0.1.5
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ubuntu
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            set -e

            echo "1. 새 버전 백그라운드 실행 (포트 8081)"
            nohup java -jar /home/ubuntu/deploy/app-NEW.jar --server.port=8081 > /home/ubuntu/deploy/new.log 2>&1 &

            echo "2. Health Check 대기"
            for i in {1..10}; do
              sleep 3
              if curl -s http://localhost:8081/health | grep -q '"status":"UP"'; then
                echo "새 버전 상태 양호"
                break
              fi
              if [ $i -eq 10 ]; then
                echo "Health check 실패, 롤백 수행"
                kill $(lsof -t -i:8081) || true
                exit 1
              fi
            done

            echo "3. Nginx 설정 전환"
            sudo sed -i 's/localhost:8080/localhost:8081/' /etc/nginx/sites-enabled/backend.conf
            sudo nginx -s reload

            echo "4. 이전 프로세스 종료"
            kill $(lsof -t -i:8080) || true

            echo "5. 새 버전을 기본 JAR로 설정"
            mv /home/ubuntu/deploy/app-NEW.jar /home/ubuntu/deploy/app.jar
```

### 2) `backend.conf` (Nginx 설정 파일)
```
server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### 3) `rollback.sh` (수동 롤백 스크립트)

```
#!/bin/bash

echo "[INFO] Rolling back to previous version..."

# nginx 포트 설정 복원 (8081 → 8080)
sudo sed -i 's/localhost:8081/localhost:8080/' /etc/nginx/sites-enabled/backend.conf
sudo nginx -s reload

# 새 프로세스 종료
kill $(lsof -t -i:8081) || true

echo "[INFO] Rollback complete."
```

 ### 4) `backend.service` (systemd 서비스 파일)

```
[Unit]
Description=Spring Boot Backend
After=network.target

[Service]
User=ubuntu
ExecStart=/usr/bin/java -jar /home/ubuntu/deploy/app.jar --server.port=8080
Restart=always
StandardOutput=journal
StandardError=journal
Environment=SPRING_PROFILES_ACTIVE=prod

[Install]
WantedBy=multi-user.target
```

## 6. 요약

| 항목 | 설계 | 이유 |
|------|------|------|
| 배포 전략 | Rolling Update | 단일 인스턴스에 적합, 빠른 복원 |
| 헬스 체크 | `/health` API | 배포 성공 여부 자동 검증 |
| 롤백 | 백업 → 복구 | 자동화된 장애 대응 가능 |
| 배포 도구 | GitHub Actions + Nginx + systemd | - 경량, 실무 적용 용이, 무중단 전환 가능 |