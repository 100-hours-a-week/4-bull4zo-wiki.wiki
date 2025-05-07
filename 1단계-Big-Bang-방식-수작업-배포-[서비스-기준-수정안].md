# Big Bang 방식 수작업 배포
## 설계 수정의 이유
이전 설계의 경우 AWS 기반 단일 인스턴스에서 Web, Backend, AI Server 모두 구동하는 방식을 설계하였으나, 다음과 같은 이유와 한계점으로 인해 GCP 기반의 배포 방식으로 수정 전환하였다.
1. 비용 문제
- 현재 GPU 사용으로 인한 월 사용 요금이 최소 USD 300~500 으로 추정됨. 현재 프로젝트 예산 KRW 1,000,000 (약 USD 720) 으로는 서비스 운영이 어렵다고 판단, GCP의 무료 크레딧을 사용하는 방향으로 전환
- 또한 GCP의 경우 더 높은 사양의 VM 인스턴스를 낮은 가격에 이용 가능하여 비용 효율적인 운영이 가능
2. 정적 호스팅 / GPU 인스턴스 사용 관련
- 현재 AI 기능 구현에 있어 GPU를 사용하는 것으로 변경, 단일 인스턴스로 구성 시, GPU가 포함된 인스턴스에 서버를 구성해야 해 비용 효율적인 구성이 어려움
- 리소스의 효율적인 이용과 비용 효율적 구성을 위해 **정적 호스팅 + BE 인스턴스 + AI GPU 인스턴스** 로 나누어 구성
- 정적 호스팅의 경우, FE 요청으로 인한 워크로드를 BE 서버에서 분리하여 리소스 효율적 이용 가능


## 배포 방식 개요
- GCP 기반 Cloud Storage 정적 배포 + Compute Engine Backend + AI
- Cloud Storage 를 통한 React 파일 정적 배포 및 Compute Engine 상에 Backend 와 AI 서버를 각각 수동 배포
- AI 모델 구동을 위한 GPU 서버 도입

## 배포 방식 도입 배경
### 서비스 환경
- 초기 예상 사용자 수가 50명 내외로 적을 것으로 예상
- 현재 배포 빈도가 높지 않을 것으로 예상, 자동화 과정의 도입의 긴급성이 낮음
- 무중단 배포나 병렬 배포 역시 필요한 상황이 아니라고 판단하여, Github 을 통한 코드 통합 + SSH 을 통해 인스턴스에 접속 - 배포하는 과정으로 충족
- Frontend React 파일의 경우 Backend 서버의 Workload를 줄이고자 정적 호스팅 형식으로 전환
### 빠른 배포 진행
- 현재 **주요한 목표는 우선적으로 서비스 환경의 구축과 기능의 검증**
- 단일 인스턴스 기반 배포를 통해 낮은 복잡도의 인프라 및 네트워크 구성 설계
- GCP 내에 Dev Project 와 Prod Project 분리를 통해 개발 및 운영 환경 별도 관리

## 현 배포 방식 한계점 분석
1. 인적 오류 발생 가능성
	- 배포 시 명령어 입력 실수
	- 파일의 누락 혹은 설정 명령어 오타 등으로 인한 오류 가능성
2. 다운 타임
	- 배포중 서버가 일시적으로 중단되는 시간 발생
	- 약 10~20분간 (예상) 서비스 이용 불가
	- 이후 서비스 배포 아키텍처를 고도화 해나가며 다운 타임에 대한 보완 가능 **(자동화 CD Tool 도입 등)**
3. 확장성 및 안정성 부족
	- 서비스 규모 및 기능의 확장 시, 현재의 방식은 효율성과 보안성 측면에서 한계점이 분명
	- 현재 배포 방식의 경우 배포 과정에서 이슈 발생 시 특정 시점으로의 롤백이 불가
	- 상기 언급한 문제점에 대하여 추후 컨테이너 기반 배포 방식 및 아키텍처 고도화 필요성 논의가 필요
---

# 수정 아키텍처 구성도
![MOA-페이지-8 drawio](https://github.com/user-attachments/assets/9d143260-f839-4a50-b3a4-0d7b213991fe)

## 주요 기술요소 개요
### 네트워크
1. VPC 및 서브넷
   - VPC 내부에 단일 Public Subnet 구성

2. ALB (Application Load Balancer)
    - 1번 LB는 외부의 요청을 Storage 내부의 React 파일이 위치한 Bucket으로 전달
    - 2번 LB는 Frontend의 요청을 Backend Server로 전달

3. Route 53
     - 도메인 연결을 통해 요청을 ALB 로 라우팅
     - Sub Domain 설정을 통해 Dev 환경 접속과 실제 서비스 운영 환경 접속을 분리
---
### 컴퓨팅
1. Backend Server
    - Backend 서비스 구동
    - 내부에 로컬 DB를 설치하여 DB 연결 (MySQL)
2. AI Server
      - GPU 인스턴스를 사용 (T4 / L4 Instance 구동 예정)
 
### 서버는 모두 SSH 접속을 통해 접근
---

### 스토리지
1. Cloud Storage Bucket
      - React 정적 배포를 위한 Cloud Storage 내 Bucket 구성

## 연결 흐름 구성
#### 사용자 요청 흐름
```
도메인 접속 - Route 53 - ALB(외부~FE 버킷) - ALB(내부 ~ BE 서버) - BE 서버
```

### 개발 인력 배포 흐름
```
Github -  SSH 수동 접속 - 배포 작업 수행
```
---
# 배포 절차 설명서
## 서비스 구성 개요
- FE : React 기반 정적 페이지 (Cloud Storage 내에 Upload)
- BE : Spring Boot (JAR 실행)
- AI : Python 기반 AI 서버 (GPU로 모델 실행)
- DB : RDBMS (BE 서버 내에 설치 후 구동)
- 기타
	- HTTPS : Route 53 및 GCP SSL 인증서, ALB 사용
---

## FE 정적 파일 업로드
- 로컬에서 Build 후 빌드파일을 Bucket 에 업로드
- Bucket의 경우 Public Access 가능한 상태
- 업로드 이후 Domain 접속하여 상태 확인
---


## BE 서버 인스턴스 연결
```
#server 접속
ssh -i <keypair 위치> <username>@<server-ipaddress>
```

## 서버 기본 설정
```bash
sudo apt-get update
sudo apt-get upgrade

# java 설치 버전 확인
java -version 
```

## DB 설정
```bash
sudo apt-get install -y mysql-server
sudo systemctl start mysql
sudo systemctl enable mysql

sudo mysql
```
```mysql
# Database 유저 생성
CREATE DATABASE moa;
ALTER USER 'root'@'localhost' IDENTIFIED BY 'password';
FLUSH PRIVILEGES;
EXIT;
```

## BE 환경 설정
```bash
git clone <backend-repo>
cd 4-bull4zo-be
git checkout develop
```

## Gradle Build
```
./gradlew build -x test

cd build/libs
ls
```

## 환경변수 설정
```bash
export SPRING_PROFILES_ACTIVE=dev
export DB_URL=jdbc:mysql://localhost:3306/moa
# 민감 정보 Secret 처리
```

## 실행
```bash
nohup java -jar build/libs/moa-server-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev > server.log 2>&1 & tail -f server.log
```


---
## AI 배포 과정
## 환경 구성
- Instance : n1-Standard-4 (T4 GPU)
- Volume : 40 GB
- OS : Ubuntu 22.04
- 외부 IP : 외부 연결 정적 IP 할당

## 방화벽 규칙 설정
- Ingress 규칙
| 이름 | 프로토콜 / 포트 | 소스 IP 범위 | 설명 |
|---|---|---|---|
|allow-http|tcp:80|0.0.0.0/0|HTTP 서비스 허용|
|allow-https|tcp:443|0.0.0.0/0|HTTPS 서비스 허용|
|allow-api|tcp:8000-8080|0.0.0.0/0|API 서버 접근 허용|
|allow-icmp|ICMP|0.0.0.0/0|ping 테스트 허용|

## 기본 설정 사항
```bash
sudo apt-get update
sudo apt-get install git

# repo에서 clone
git clone <repo 주소>

# branch 변경
git checkout develop

# 확인 및 이동
ls -al
cd 4-bull4zo-ai
```

## 환경 변수 처리 (.env)
```bash
sudo vi .env

#환경변수 내역 처리
## 환경변수 내용

# 저장 후 종료
## 이후 RAG 용 docx 파일 업로드
```

## 로그 폴더 생성
```
mkdir -p logs
```

## 필요 프로그램 설치
```
sudo apt-get install net-tools
sudo apt-get install vim

# python 설치
sudo apt-get install python3 python3-pip

# nvidia driver 설치
sudo apt-get install nvidia-driver-525

# 이후 재부팅
sudo reboot
```

## 필수 패키지 설치
```
pip install -r requirements

# 추가적으로 설치한 항목들 (오류 가능성)
pip install langchain-community
pip install einops timm
pip install av opencv-python decord

sudo apt-get install -y libgl1

pip install docx2txt
```

## 서버 구동
```
uvicorn clova_server:app --host 0.0.0.0 --port 8000
```

## 이후 점검 및 최종 테스트
- 도메인으로 접속 테스트
- DB 백업 : dump 정기적 수행
- 로그 관리 : /var/log/nginx 등 확인 리소스 사용률 관련 사항은 GCP 콘솔을 통해 확인
---
## 추가 논의 사항
- 로컬 DB에서 개별 인스턴스 생성 방안 (RDS 등)
	- 장애 시의 장애 원인 명확히 파악 가능
	- DB 백업 및 관리 자동화 -> 운영 복잡도 감소
	- 서비스 내의 기능의 역할별 분리로 운영, 성능, 보안 관리를 독립적으로 설정 가능