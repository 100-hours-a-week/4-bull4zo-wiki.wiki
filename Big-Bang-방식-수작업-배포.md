# 단일 인스턴스 기반 배포 방식 도입 배경
---
## 배포 방식

- **단일 인스턴스 기반 배포 방식**
- 1대의 EC2 인스턴스 (또는 GCP의 Compute Engine 인스턴스)에 웹 서버, AI 서버, RDBMS를 모두 통합하여 배포 및 관리하는 방식

## 배포 방식 도입 배경

### 서비스 환경

- **예상 사용자 수가 50명 내외로 소규모로 시작**되며, 초기 단계에서는 트래픽이 제한적일 것으로 판단
- 서비스 배포 빈도 또한 높지 않아, **지속적 통합(CI) 및 자동 배포(CD)** 도입의 긴급성은 낮은 상태
- 무중단 배포, 병렬 처리, 복수 노드 분산 등 고도화된 배포 전략보다는 **단순한 수작업 배포 절차**로도 충분히 운영 가능
- 인스턴스에 직접 SSH 접속 후 소스코드 배포, 프로세스 재시작 등의 방식으로 초기 운영 부담을 최소화함

### 빠른 배포 진행

- 현재 가장 중요한 목표는 **서비스 환경의 빠른 구축**과 핵심 기능의 정상 작동 여부 검증
- 인프라 구조와 네트워크 구성을 단순화하여 배포 환경에 대한 진입 장벽을 낮추고, **개발-운영 간 협업 속도 향상**
- 도입 비용 절감이 필요한 상황에서, 단일 인스턴스 방식은 초기 클라우드 인프라 비용 최소화에 효과적

## 현 배포 방식 한계점 분석

### 1) 인적 오류 발생 가능성

- 수동 배포 시 **명령어 입력 실수**, 경로 지정 오류, 설정 파일 누락 등의 문제가 발생할 수 있음
- 특히 여러 개의 서비스를 포트별로 수동으로 실행할 경우, 서비스 간 의존성과 포트 충돌 가능성 존재
- 재현 가능한 자동화된 절차가 없을 경우, 팀원 간 지식 공유도 어려워짐

### 2) 다운 타임 발생

- 배포 중 서비스 프로세스를 중지하고, 신규 버전을 수동 배포하는 동안 약 **5~10분 간의 서비스 중단**이 발생할 수 있음
- 현재는 초기 단계로 다운타임의 수용이 가능하지만, 향후 CD 도입 및 무중단 배포 전략의 전환이 필요함

### 3) 확장성 및 유연성 부족

- 현재 구조는 **단일 서버에 모든 구성 요소가 결합되어 있어**, 부하 분산이나 서비스 기능별 확장이 어려움
- 예기치 않은 오류 또는 시스템 과부하 발생 시, 전체 서비스가 중단될 가능성이 있음
- 버전 관리 및 롤백 기능이 미흡하여, 배포 실패 시 **이전 안정 버전으로의 즉각적인 복구가 어려움**
- 장기적으로는 다음과 같은 고도화 방안 논의 필요:
    - **컨테이너 기반 배포(Docker) 및 오케스트레이션(Kubernetes)** 환경으로의 이관
    - **CI/CD 자동화 도구(GitHub Actions, ArgoCD 등)** 도입
    - **서비스 별 분리(마이크로서비스 아키텍처)** 및 가용성 확보 전략 수립
---
# 초기 아키텍처 구성도
![초기아키텍처(피드백본) drawio (1)](https://github.com/user-attachments/assets/1ae3d105-1ba9-4ac0-bf07-79efa7e6a634)

## 주요 기술적 요소
### 네트워크 구성

### 1) VPC 및 서브넷

- 단일 VPC 내부에 **1개의 퍼블릭 서브넷**을 구성하여, 모든 리소스를 단일 네트워크 경계 내에서 관리
- 퍼블릭 서브넷에 배치된 인스턴스는 외부와 직접 통신이 가능하며, 초기 단계에서는 간단한 구성으로 운영 복잡도를 줄임

### 2) IGW (Internet Gateway)

- EC2 인스턴스가 외부 인터넷과 통신할 수 있도록 **VPC에 IGW를 연결**
- 기본적인 아웃바운드 및 인바운드 통신이 가능하도록 라우팅 테이블을 구성

### 3) Route 53

- 서비스 도메인을 AWS Route 53을 통해 등록 및 관리
- A레코드 또는 CNAME 레코드를 설정하여, **도메인 요청을 EC2 인스턴스로 라우팅**
- 외부 사용자 요청을 도메인 단위로 수신할 수 있어 사용자 경험이 향상됨

### 4) Nginx

- EC2 내부에 Nginx 설치 및 구성
- **도메인 기반 요청에 따라 내부 애플리케이션(웹 서버, AI 서버 등)으로 라우팅**
- 포트별 서비스 분리를 통해 하나의 인스턴스에서 여러 역할 수행 가능

### 컴퓨팅 구성

### 1) Main Server

- **서비스 전반을 운영하는 단일 EC2 인스턴스**
- 다음 구성 요소를 통합 배포하여 운영 효율성을 확보:
    - **웹 서버 (React 기반 Frontend)**
    - **AI 서버 (Python 기반 AI API)**
    - **DB (MySQL 기반 RDBMS)**
- 단일 서버 환경을 활용해 초기 서비스 구조를 단순화하고, 관리 포인트 최소화

### 보안 및 모니터링

### 1) IAM (Identity and Access Management)

- **루트 계정 사용을 지양**하고, 권한 분리 원칙에 따라 IAM User를 생성
- IAM Group을 설정하여 사용자 권한을 일괄 관리하고, 최소 권한 원칙(Least Privilege)을 적용
- SSH Key 기반 접근 통제를 통해 서버 접근 제어

### 2) 모니터링

- EC2 인스턴스의 리소스 사용량을 실시간으로 추적하기 위해 **Enhanced Monitoring** 기능 활성화
- CPU, 네트워크 트래픽, 디스크 I/O 등의 지표를 **1분 단위로 업데이트**
- CloudWatch Logs 연동을 통해 로그 기반 알림 및 진단이 가능하도록 확장 예정

## 연결 흐름 구성
#### 사용자 요청 흐름
`도메인 접속 - Nginx - EC2 서버`

### 개발 인력 배포 흐름
`SSH 접속 - EC2 서버 - 배포`

---
# 배포 절차 설명서
> 본 배포 절차 설명서 초안은 서비스 개발 이전에 작성되어 예상 시나리오를 통해 구성되었습니다.
---
## 1. 서비스 구성 개요

| 구성 요소 | 기술 스택 |
|-----------|------------|
| 프론트엔드 (FE) | React (정적 파일 빌드, Nginx로 서빙) |
| 백엔드 (BE) | Spring Boot (JAR 실행, `/api`) |
| AI 서버 | Python FastAPI (Uvicorn 실행, `/ai`) |
| 데이터베이스 (DB) | MySQL (moa_db) – EC2 내부 로컬 DB |

---

## 2. EC2 서버 접속

```bash
ssh -i <keypair.pem> ubuntu@<Elastic-IP>
```

---

## 3. 도메인 및 HTTPS 설정

### 3-1. Route 53 (DNS 설정)

1. 도메인 등록 (ex. `moa.com`)
2. 호스팅 영역 생성
3. A 레코드 등록 (IPv4 → Elastic IP 연결)

### 3-2. Nginx 설정

```bash
sudo nano /etc/nginx/sites-available/default
```

```nginx
server {
    listen 80;
    server_name moa.com www.moa.com;

    location / {
        root /var/www/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://localhost:8080/;
        proxy_set_header Host $host;
    }

    location /ai/ {
        proxy_pass http://localhost:5000/;
        proxy_set_header Host $host;
    }
}
```

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### 3-3. SSL 인증서 발급 (Let's Encrypt)

```bash
sudo apt update
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d example.com -d www.example.com
```

---

## 4. 데이터베이스 설정 (MySQL)

### 설치 및 초기 설정

```bash
sudo apt install mysql-server
sudo mysql_secure_installation
```

### DB 생성

```sql
CREATE DATABASE moa_db DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'dev_user'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON moa_db.* TO 'dev_user'@'localhost';
```

---

## 5. 프론트엔드 배포 (React)

### 로컬에서 빌드

```bash
cd frontend/
npm install
npm run build
```

### EC2로 업로드

```bash
scp -r build/* ubuntu@<EC2-IP주소>:/var/www/html/
```

---

## 6. 백엔드 배포 (Spring Boot)

### 빌드

```bash
cd backend/
./gradlew clean build
```

### application.yaml 예시

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/moa_db
    username: dev_user
    password: password
  jpa:
    hibernate:
      ddl-auto: update
    database-platform: org.hibernate.dialect.MySQL8Dialect
```

### EC2 업로드 및 systemd 등록

```bash
scp build/libs/app.jar ubuntu@<EC2-IP주소>:/home/ubuntu/
```

```bash
sudo nano /etc/systemd/system/backend.service
```

```ini
[Unit]
Description=Spring Boot Backend
After=network.target

[Service]
User=ubuntu
ExecStart=/usr/bin/java -jar /home/ubuntu/app.jar
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reexec
sudo systemctl enable backend
sudo systemctl start backend
```

---

## 7. AI 서버 배포 (FastAPI)

### 예시 코드 (`app.py`)

```python
from fastapi import FastAPI
import mysql.connector

app = FastAPI()

@app.get("/ai/ping")
def ping():
    return {"status": "ok"}

@app.get("/ai/log")
def log_model_usage():
    conn = mysql.connector.connect(
        host="localhost",
        user="dev_user",
        password="password",
        database="moa_db"
    )
    cursor = conn.cursor()
    cursor.execute("INSERT INTO ai_logs (message) VALUES ('used')")
    conn.commit()
    cursor.close()
    conn.close()
    return {"result": "logged"}
```

### requirements.txt

```
fastapi
uvicorn
mysql-connector-python
```

### 배포 및 서비스 등록

```bash
scp -r ai-server/ ubuntu@<EC2-IP주소>:/home/ubuntu/
cd /home/ubuntu/ai-server
pip3 install -r requirements.txt
```

```bash
sudo nano /etc/systemd/system/aiservice.service
```

```ini
[Unit]
Description=AI Service
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/ai-server
ExecStart=/usr/bin/python3 -m uvicorn app:app --host 0.0.0.0 --port 5000
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reexec
sudo systemctl enable aiservice
sudo systemctl start aiservice
```

---

## 8. 최종 점검 체크리스트

| 항목 | 내용 |
|------|------|
| 도메인 접속 | `https://moa.com` 접속 확인 |
| SSL | 인증서 정상 적용 및 HTTPS 리다이렉션 확인 |
| API 응답 | `/api`, `/ai` 경로 테스트 |
| DB 연동 | 백엔드 및 AI 서버 DB 접근 테스트 |
| 로그 확인 | `journalctl -u backend`, `aiservice`, `/var/log/nginx` |
| 백업 | `mysqldump` 통한 정기 백업 고려 |
| 모니터링 | CloudWatch 및 시스템 내부 로그 (`/var/log/nginx`) 확인 |

---
## 추가 논의 사항
---

### 1) 로컬 DB에서 관리형 DB(RDS 등)로의 이전

- 현재는 EC2 내에 직접 MySQL 등의 로컬 DB를 구성하여 운영하고 있으나, 다음과 같은 이유로 AWS RDS 또는 Cloud SQL 등 **관리형 DB 서비스**로의 이전 논의

    - **장애 원인 명확화**  
        → EC2 장애와 DB 장애를 분리함으로써, 문제 발생 시 정확한 원인 분석과 빠른 대응이 가능

    - **백업 및 고가용성 구성 용이**  
        → 자동 백업, Multi-AZ 배포, Point-in-time 복구 등 RDS가 제공하는 기능을 통해 데이터 보호 체계를 강화

    - **운영 복잡도 감소**  
        → DB 버전 관리, 보안 패치, 스토리지 확장 등을 AWS가 자동 관리하므로 인프라 운영 부담 완화

    - **서비스 역할 분리**  
        → 웹/AI 서버와 DB 서버를 분리함으로써 성능 튜닝, 보안 설정, 장애 대응 등의 관리 포인트를 독립적으로 분리 가능

### 2) 정적 페이지 호스팅을 Amazon S3로 이전

- 현재 프론트엔드 정적 파일은 EC2 내 웹 서버를 통해 서빙되고 있으나, 다음과 같은 이유로 **S3 정적 호스팅** 방식 도입 논의

    - **서버 리소스 절약**  
        → EC2의 CPU/메모리를 백엔드 서비스에 집중할 수 있어, 전체 성능 최적화 가능

    - **배포 효율성 향상**  
        → S3에 업로드만으로 배포 완료되므로, EC2에서의 서비스 재시작 불필요 → 무중단 배포 실현 가능

    - **비용 효율성**  
        → 트래픽 기반 과금으로, EC2 대비 낮은 비용으로 정적 콘텐츠 제공 가능

    - **CloudFront와 연동 가능**  
        → 글로벌 콘텐츠 전송 최적화 및 HTTPS 인증서 관리도 자동화 가능

### 3) 보안 및 네트워크 구조 개선 (3-Tier Architecture로 전환)

- 현재는 모든 서비스가 퍼블릭 서브넷 내 EC2에서 동작하고 있어 **외부 노출이 직접적으로 발생**하는 구조
- 보안 측면에서 취약점이 존재하며, 다음과 같은 구조 개선 필요

    - **3-Tier Architecture 구성**  
        → Public Subnet (Web) - Private Subnet (App) - Private Subnet (DB) 계층화 구조를 통해 보안 및 가용성 향상

    - **보안 그룹 및 NACL 설계 강화**  
        → 외부 트래픽은 프론트엔드만 허용하고, 내부 통신만 허용되는 구조 설계

    - **Bastion Host 구성 검토**  
        → 운영 서버 접근은 Bastion Host를 통해 제한적으로 접근하도록 구성하여 접근 통제 강화

### 4) CI/CD 파이프라인 도입

- 현재는 수동으로 SSH 접속 후 배포를 수행하는 방식으로, 다음과 같은 문제점이 존재함:

    - **인적 오류 발생 위험**  
        → 배포 명령어 실수, 설정 누락, 권한 문제 등으로 인한 장애 가능성 상존

    - **배포 표준화 미흡**  
        → 담당자에 따라 배포 절차가 상이해 재현성, 유지보수성 저하

- 이에 따라 GitHub 기반의 **CI(테스트 및 빌드) + CD(배포 자동화)** 체계 도입이 논의되고 있으며, 구체적 방향은 다음과 같음:

    - **GitHub Actions 도입**  
        → GitHub 저장소와 직접 연동되는 워크플로우 자동화, PR 기반 트리거 설정 가능

    - **배포 자동화로 Workload 감소**  
        → 빌드 → 테스트 → 서버 전송 → 서비스 재시작까지 자동화되어 반복 작업에서 해방