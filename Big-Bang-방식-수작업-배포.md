# 단일 인스턴스 기반 배포 방식 도입 배경
---
## 배포 방식
- 단일 인스턴스 기반 배포 방식
- 1대의 EC2 인스턴스 (GCP의 경우 Compute Engine) 에 웹 서버, AI 서버, DB를 모두 통합하여 배포 및 관리하는 방식

## 배포 방식 도입 배경
### 서비스 환경
- 초기 예상 사용자 수가 50명 내외로 적을 것으로 예상
- 현재 배포 빈도가 높지 않을 것으로 예상, 자동화 과정의 도입의 긴급성이 낮다.
- 무중단 배포나 병렬 배포 역시 필요한 상황이 아니라고 판단하여, Github 을 통한 코드 통합 + SSH 을 통해 인스턴스에 접속 - 배포하는 과정으로 충족
- 초기 비용 절감을 위해 단일 인스턴스 배포 (추가적인 인프라 비용 절감)
### 빠른 배포 진행
- 현재 **주요한 목표는 우선적으로 서비스 환경의 구축과 기능의 검증**이다.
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
![제목 없는 다이어그램 drawio (7)](https://github.com/user-attachments/assets/9a7725f9-2bc7-4fb3-8374-123a2d22b990)

## 주요 기술적 요소
### 네트워크
1. VPC 및 서브넷
- 단일 VPC 내부에 2개의 퍼블릭 서브넷 (Multi AZ) 및 1개의 프라이빗 서브넷 구성
> **퍼블릭 서브넷** Multi AZ 구성의 이유
> AWS 내에서 리소스 구성 중, ALB(Application Load Balancer) 생성을 위해서는 최소 2개의 서브넷 선택 필요(Multi AZ)
> 
> 서비스 접속을 위해 ALB 사용이 필요하여 위의 조건에 맞추어 서브넷 구성

2. IGW 및 NATGW
- VPC 내부 리소스의 외부 인터넷 접속을 위한 IGW 설정
- 프라이빗 서브넷의 리소스의 인터넷 접속을 위한 NATGW 설정

3. ALB (Application Load Balancer)
- 외부의 요청을 프라이빗 서브넷 내부의 서버로 전달하는 역할
- 이후 아키텍처 확장 시, 트래픽 분산 기능의 역할으로 확장

4. Route 53
- 도메인 연결을 통해 요청을 ALB 로 라우팅

### 컴퓨팅
1. Bastion Host
- 개발(작업) 인력의 서버 접속을 위한 관문 역할
- SSH를 통해 서버 인스턴스에 접근할 시 거쳐야 함

2. Main Server
- 서버가 구동되는 인스턴스
- 내부에 웹 서버, AI 서버 및 DB 통합
- Bastion Host 를 통해 SSH 연결하여 접속하는 방식

### 보안 및 모니터링
1. IAM
- 루트 계정 사용 방지 및 개발 인력 접속 권한 부여를 위해 IAM User 생성 및 Group 에 추가하여 관리

2. CloudWatch
- 모니터링의 경우 CloudWatch Agent 이용하여 로그 기록 관리 (이후 S3에 버킷 생성 후 로그 적재 예상)
- EC2 모니터링의 경우 Enhanced Monitoring 활성화를 통해 실시간 확인 가능하도록 구성

## 연결 흐름 구성
#### 사용자 요청 흐름
`도메인 접속 - ALB(로드밸런서) - EC2 서버`

### 개발 인력 배포 흐름
`Github - Bastion Host - SSH 수동 접속 - 배포 작업 수행`

---
# 배포 절차 설명서
> 본 배포 절차 설명서 초안은 서비스 개발 이전에 작성되어 예상 시나리오를 통해 구성되었습니다.

## 개요
### 서비스 구성 개요
- FE : React 기반 정적 페이지 (Nginx를 통해 제공)
- BE : Spring Boot (JAR 실행)
- AI : Python 기반 AI 서버
- DB : RDBMS (하나의 DB 안에서 테이블 분리하여 사용)
- 기타
	- HTTPS : AWS ACM 인증서 및 ALB 사용
---
## 서버 인스턴스 연결
```
#Bastion Host 우선 접속
ssh -i <keypair 위치> <username>@<bastion-ipaddress>

#Bastion Host 접속 후 서버 인스턴스 SSH 연결
ssh -i <bastion 내부 keypair 위치> <username>@<server-ipaddress>
```

---
## 초기 데이터베이스 설정
- DB 구성 (단일 인스턴스)
- 초기에는 EC2 서버 내에 로컬로 구성 (추후 확장 시, RDS로의 마이그레이션)
- MySQL 사용
- moa_db(가칭)

### 데이터베이스 프로세스
- DB 서버 생성 및 포트 오픈 (5432번 포트)
- 데이터베이스 생성 및 테이블 생성
- 서비스 환경 변수 상에 DB 연결 정보 등록
- 배포 이후 연결 정상 여부 확인

### mySQL 설치 및 설정
```
sudo mysql -u root -p
```

```
CREATE DATABASE moa_db DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'backend_user'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON my_service_db.* TO 'backend_user'@'localhost';
```

---
## FE 배포 과정
### React 빌드
```
cd frontend/
npm install
npm run build  # → build/ 디렉토리 생성
```

### EC2 파일 업로드 (정적 파일)
```
scp -r build/* ubuntu@<server-ipaddress>:/var/www/html/
```

### Nginx 설정
```
sudo nano /etc/nginx/sites-available/default
```

```
server {
    listen 80;
    server_name <설정할_도메인명>;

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

```
sudo nginx -t
sudo systemctl restart nginx
```

---
## BE 배포 과정
### 빌드 과정
```
cd backend/
./gradlew clean build
```

### application.yaml 설정
```
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/my_service_db
    username: backend_user
    password: password
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
    database-platform: org.hibernate.dialect.MySQL8Dialect
```

### EC2로 JAR 업로드 및 실행
```
scp build/libs/app.jar ubuntu@<server-ipaddress>:/home/ubuntu/
# SSH 연결의 경우 상기 서술한 내용 참고

# systemd 설정
sudo nano /etc/systemd/system/backend.service
---
[Unit]
Description=Spring Boot Backend
After=network.target
---
[Service]
User=ubuntu
ExecStart=/usr/bin/java -jar /home/ubuntu/app.jar
Restart=always
---
[Install]
WantedBy=multi-user.target
---
sudo systemctl daemon-reexec
sudo systemctl start backend.service
sudo systemctl enable backend.service
```

---
## AI 배포 과정
### 예시 코드 내용
```
# ai-server/app.py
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

#requirements.txt
fastapi
uvicorn
mysql-connector-python
```
```
#실행 스크립트 및 systemd
scp -r ai-server/ ubuntu@<server-ipaddress>:/home/ubuntu/
#SSH 연결의 경우, 상기 서술한 내용 참고

cd /home/ubuntu/ai-server/
pip3 install -r requirements.txt

sudo nano /etc/systemd/system/aiservice.service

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

sudo systemctl daemon-reexec
sudo systemctl start aiservice.service
sudo systemctl enable aiservice.service
```

### 이후 점검 및 최종 테스트
- 도메인으로 접속 테스트
- DB 백업 : dump 정기적 수행
- 로그 관리 : /var/log/nginx 등 확인 및 EC2 운용 관련 로그는 CloudWatch 통해 확인
---
## 추가 논의 사항
- 로컬 DB에서 개별 인스턴스 생성 방안 (RDS 등)
	- 장애 시의 장애 원인 명확히 파악 가능
	- DB 백업 및 관리 자동화 -> 운영 복잡도 감소
	- 서비스 내의 기능의 역할별 분리로 운영, 성능, 보안 관리를 독립적으로 설정 가능
- 정적 페이지 호스팅을 S3를 통해 진행
	- EC2 내의 웹 서버 리소스 절약 (정적 호스팅의 비용 효율성)
	- 프론트 배포 시, EC2 재시작 필요성 없음
