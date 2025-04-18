# CD (Continous Delivery) 도입 과정 문서
- CD 파이프 라인의 도입 과정에 있어, 서비스에 도입 채택한 방식은 Continuous Delivery 방식으로, 조건부 자동 배포 방식을 채택
- 이후 아키텍처의 고도화 및 CI/CD 파이프라인을 재구성 하며 완전한 Continuous Deployment 방식으로의 전환 논의 예정

## 1. CD 도입의 필요성

## 도입 배경

- **빠른 배포 주기 확보 및 릴리즈 자동화**  
    - 초기 서비스 오픈 이후, 사용자 피드백을 반영한 기능 개선과 오류 수정이 반복적으로 발생함에 따라, 배포 작업의 빈도가 높아질 것으로 예상
    - 수작업 배포 방식은 배포 준비, 서버 접근, 파일 복사, 서비스 재시작 등 시간이 오래 걸리는 작업들이 포함되어 생산성과 효율성을 저하
    - 이에 따라, 반복적이고 표준화 가능한 배포 작업은 자동화함으로써 전체 개발 주기의 속도 상승 가능

- **수동 실수 방지 및 안정적인 운영 확보**  
    - 배포 중 발생하는 오탈자, 파일 누락, 권한 설정 오류 등은 실제 서비스 장애로 이어질 수 있으며, 특히 실시간 투표 기능이 핵심인 본 서비스에 있어 가용성 확보는 최우선 과제
    - CI/CD 파이프라인 도입을 통해 일관된 배포 환경을 유지하고, 검증된 코드만 운영 환경에 배포됨으로써 운영 안정성을 확보

- **실패 시 자동 롤백 전략 구축 가능**  
    - 수동 배포에서는 배포 실패 시 빠른 복구가 어려우며, 롤백을 위해 이전 버전의 코드나 설정을 별도로 보관해야 하는 등 관리 부담 가중
    - 자동화된 CD 파이프라인에서는 Health Check 기반 배포 실패 감지와 동시에 자동 롤백이 가능한 구조를 도입할 수 있어 장애 대응 속도 향상 및 안정적 운영이 가능

- **단일 서버 환경에서도 무중단 배포 실현 가능**  
    - 현재는 단일 EC2 인스턴스를 기반으로 서비스를 운영하고 있으나, 배포 중 서비스 중단 없이 운영을 지속하는 것은 서비스 신뢰도 측면에서 매우 중요
    - 특히, 실시간 데이터 처리(예: 투표 결과 집계)와 같은 기능이 포함된 서비스는 가용성 저하가 사용자 경험에 직접적인 영향을 미치므로, 무중단 배포는 선택이 아닌 필수 전략으로 작용

## GitHub Actions 도입 이유

- **GitHub 내에서 CI/CD 통합 관리**  
    - GitHub Actions는 GitHub와 완전히 통합되어 있어 별도의 외부 서비스 없이도 워크플로우 구성이 가능하며, PR 기반 트리거, 커밋 이벤트, 브랜치 병합 등을 자동으로 감지하여 파이프라인을 작동시킬 수 있음
    - 기존 GitHub 저장소 관리 체계에 대한 변경 없이 자연스럽게 CD 도입이 가능하다는 점에서 팀의 작업 흐름을 방해하지 않음

- **GitHub Secrets를 활용한 보안 유지**  
    - DB 접속 정보, 서버 SSH Key, 배포 토큰 등 민감 정보를 GitHub Secrets에 안전하게 저장하여 워크플로우 내에서만 참조 가능
    - 로컬 환경이나 코드에 민감 정보가 노출되는 위험을 원천 차단하며, 권한을 가진 사용자만 설정값을 수정할 수 있도록 통제 가능

- **별도 비용 없이 사용 가능**  
    - GitHub Public 리포지토리 기준으로는 Actions 실행 비용이 무료이며, Private 환경에서도 일정량은 무료로 제공되므로 초기 단계 서비스에서의 운영 비용을 절감할 수 있음
    - 이는 스타트업이나 소규모 팀에서 빠르게 CD를 도입할 수 있는 강력한 장점으로 작용

- **Slack, Discord 등 알림 연동 확장성 우수**  
    - 배포 성공/실패 알림, 빌드 진행 상황 등을 Slack, Discord, 이메일 등 다양한 채널과 연동할 수 있어 실시간 커뮤니케이션 기반의 협업 체계를 구축 및 빠른 대응 가능
    - 오류 발생 시 신속한 알림 전파를 통해 빠르게 대응할 수 있으며, 팀 전체의 가시성을 확보할 수 있음

---

## 2. 배포 전략

## 배포 범위 및 방식

| 환경        | 방식                      |
|-------------|---------------------------|
| Dev         | CI 완료 후 자동 배포      |
| Production  | 수동 승인 후 배포 (필요 시) |

- 개발 환경(Dev)은 지속적인 기능 개발 및 테스트를 위한 공간으로, CI가 성공하면 자동으로 최신 버전이 배포되어 빠른 피드백 루프를 가능하게 함.
- 운영 환경(Production)은 서비스 안정성이 최우선인 환경으로, 자동 배포 대신 수동 승인을 통해 변경 사항을 검토하고, 운영 중단을 방지함.

## 선택 전략: **Rolling Update** (GitHub Actions + Nginx + systemd)

- 배포 대상 서버는 단일 EC2 인스턴스로, 운영 중인 프로세스 중단 없이 새로운 버전을 배포할 수 있도록 **Rolling Update** 방식을 선택함.

### 구성 흐름

1. **이전 버전 프로세스(예: `8080`)는 유지한 채**, 새로운 애플리케이션 프로세스를 포트 `8081`에서 실행
2. GitHub Actions는 배포 후 systemd를 통해 `8081`에서 새로운 인스턴스를 백그라운드 실행
3. Health Check를 통해 `8081`에서 서비스가 정상적으로 기동되었는지 확인
4. Health Check에 성공하면, `nginx.conf` 설정을 수정하여 프록시 포트를 `8080 → 8081`로 전환
5. Nginx Reload 또는 Graceful Restart를 통해 실시간 요청 처리 유지
6. 배포 완료 후 이전 버전(`8080`)의 프로세스 종료

### 실패 대응 전략

- Health Check에 실패하거나 실행 중 문제가 발생할 경우, `8081` 프로세스를 종료하고, Nginx 설정 변경을 수행하지 않음
- 이로써 서비스 중단 없이 이전 안정된 상태(`8080`)를 유지하며, 배포 실패로 인한 Downtime을 방지

### 장점

- 단일 서버에서도 **무중단 배포** 실현 가능
- 장애 발생 시 **빠른 롤백 가능**
- nginx 프록시 설정 전환만으로 트래픽 제어가 용이함
- 시스템 리소스를 최소한으로 활용하며 두 버전 공존 가능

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
| 배포 도구 | GitHub Actions + Nginx + systemd | 경량, 실무 적용 용이, 무중단 전환 가능 |

## 7. 추가 논의 사항

### 1) 완전한 Continuous Deployment로의 전환

- 현재는 Production 환경에 대해 수동 승인 기반의 **조건부 배포(Conditional Delivery)** 방식을 채택하고 있으나, 서비스의 안정성과 테스트 체계가 충분히 확보되는 경우, 완전한 **Continuous Deployment** 방식으로의 전환이 논의될 예정
- 주요 고려사항:
    - **운영 데이터 보호**: DB 마이그레이션 자동화, 스키마 변경 시 롤백 전략 수립 필요
    - **모니터링/알림 고도화**: 배포 이후 실시간 로그/메트릭 수집 및 Slack 알림 등 피드백 채널 강화

### 2) 배포 안정성 강화를 위한 테스트 및 품질 관리 체계

- 자동화된 테스트 외에 아래의 추가 사항 운영 고려
    - **PR 템플릿 기반 코드 리뷰 체크리스트 운영**
    - **테스트 실패 시 배포 중단 로직 강화**
- 예외 상황(예: 서버 리소스 부족, 의존 서비스 장애 등)에 대한 **장애 대응 시나리오 문서화**도 함께 고려

### 3) 점진적 마이크로서비스 아키텍처 전환 가능성

- 현재는 단일 인스턴스 및 단일 프로세스로 구성되어 있으나, 향후 사용자 수 증가 또는 트래픽 분산이 필요한 시점에 다음과 같은 확장 전략이 고려
    - **서비스 기능별 분리 (예: 인증, 투표, 결과 리포트 등)**
    - **Docker 기반 컨테이너화 및 Kubernetes 클러스터 이관**

### 4) 비상 복구 전략 (Disaster Recovery) 구축

- 배포 자동화가 서비스 안정성에 기여하는 만큼, 예기치 못한 장애 상황에 대비한 복구 전략 수립 논의
    - **백업 및 복원 전략 수립 (DB Dump 자동화, 주기적 Snapshot 등)**
    - **서비스 무중단 백업 구조 설계**
    - **배포 실패 시 즉시 복구 가능한 이전 릴리즈 버전 아카이빙**

---
