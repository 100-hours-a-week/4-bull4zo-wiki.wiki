# 단일 인스턴스 기반 배포 방식 도입 배경
---
## 배포 방식
- 단일 인스턴스 기반 배포 방식
- 1대의 EC2 인스턴스 (GCP의 경우 Compute Engine) 에 웹 서버, AI 서버, DB를 모두 통합하여 배포 및 관리하는 방식

## 배포 방식 도입 배경
### 서비스 환경
- 초기 예상 사용자 수가 50명 내외로 적을 것으로 예상
- 현재 배포 빈도가 높지 않을 것으로 예상, 자동화 과정의 도입의 긴급성이 낮음
- 무중단 배포나 병렬 배포 역시 필요한 상황이 아니라고 판단하여 SSH 을 통해 인스턴스에 접속 - 배포하는 과정으로 충족
- 초기 비용 절감을 위해 단일 인스턴스 배포 (추가적인 인프라 비용 절감)
### 빠른 배포 진행
- 현재 **주요한 목표는 우선적으로 서비스 환경의 구축과 기능의 검증**
- 단일 인스턴스 기반 배포를 통해 낮은 복잡도의 인프라 및 네트워크 구성 설계

## 현 배포 방식 한계점 분석
1. 인적 오류 발생 가능성
	- 배포 시 명령어 입력 실수
	- 파일의 누락 혹은 설정 명령어 오타 등으로 인한 오류 가능성
2. 다운 타임
	- 배포중 서버가 일시적으로 중단되는 시간 발생
	- 약 5~10분간 (예상) 서비스 이용 불가
	- 이후 서비스 배포 아키텍처를 고도화 해나가며 다운 타임에 대한 보완 가능 **(자동화 CD Tool 도입 등)**
3. 확장성 및 유연성 부족
	- 서비스 규모 및 기능의 확장 시, 현재 단일 인스턴스 방식으로는 한계 도달
	- 현재 배포 방식의 경우 배포 과정에서 이슈 발생 시 특정 시점으로의 롤백이 불가
	- 상기 언급한 문제점에 대하여 추후 컨테이너 기반 배포 방식 및 아키텍처 고도화 필요성 논의 필요
---

# 초기 아키텍처 구성도
![초기아키텍처(피드백본) drawio (1)](https://github.com/user-attachments/assets/2d154ccf-893d-415f-87d2-d2efa6a2c2ee)

## 주요 기술적 요소
### 네트워크
1. VPC 및 서브넷
- 단일 VPC 내부에 1개의 퍼블릭 서브넷 생성

2. IGW 및 NATGW
- VPC 내부 리소스의 외부 인터넷 접속을 위한 IGW 설정

3. Route 53
- 도메인 연결을 통해 요청을 EC2 로 라우팅

4. Nginx
- 도메인 기반 요청을 내부 서비스로 라우팅
### 컴퓨팅
1. Main Server
- 서버가 구동되는 인스턴스
- 내부에 웹 서버, AI 서버 및 DB 통합

### 보안 및 모니터링
1. IAM
- 루트 계정 사용 방지 및 개발 인력 접속 권한 부여를 위해 IAM User 생성 및 Group 에 추가하여 관리

2. 모니터링
- EC2 모니터링의 경우 Enhanced Monitoring 활성화를 통해 실시간 확인 가능하도록 구성 (1분 단위로 업데이트)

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
    username: backend_user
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
        user="backend_user",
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
- 로컬 DB에서 개별 인스턴스 생성 방안 (RDS 등)
	- 장애 시의 장애 원인 명확히 파악 가능
	- DB 백업 및 관리 자동화 -> 운영 복잡도 감소
	- 서비스 내의 기능의 역할별 분리로 운영, 성능, 보안 관리를 독립적으로 설정 가능
- 정적 페이지 호스팅을 S3를 통해 진행
	- EC2 내의 웹 서버 리소스 절약 (정적 호스팅의 비용 효율성)
	- 프론트 배포 시, EC2 재시작 필요성 없음
- 현재 퍼블릭 서브넷에 서버가 외부에 노출되어 있는 구조
	- 보안 상으로 좋지 않은 구조로 이후 3 tier Architecture 구성하여 고가용성 및 보안 수준 충족하도록 고도화 필요
- Github을 통한 CI 및 Github Actions와 같은 CD 툴 도입
	- 현재 수작업을 통해 배포하는 방식의 한계점 존재 (인적 오류 등)
	- 자동화된 CI/CD 파이프라인 설계 및 도입을 통해 배포 Workload 감소 및 오류 가능성 감소 가능