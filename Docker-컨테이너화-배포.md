# Docker 컨테이너 환경의 도입 필요성
## 현재 배포 환경의 한계점
### 운영 환경의 불일치 문제
- 로컬 개발 환경과 실제 배포 환경 (AWS EC2 서버 환경) 간의 Java, Python, Node.js 등 런타임과 의존성 차이 문제
- 로컬에서는 문제 없이 동작하나 서버 환경에서 오류가 발생하는 현상의 발생 가능성 존재
### 배포 절차의 복잡성 문제
- 현재 배포 과정
	- 수동으로 scp, ssh 접속 과정 후 디렉토리별 배포 및 프로세스 재시작 필요
	- 배포 시 마다 수작업으로 인한 인적 오류 발생 문제
	- 배포 릴리즈 시간의 증가
### 서비스 구성 요소 간의 의존성 증가 문제
- 모든 서비스가 단일 인스턴스 내에 복잡하게 얽혀있어 유지보수 상의 어려움 존재
- 서비스 일부분 변경 발생 시 연결된 부분의 연동성 고려 필요 및 추가 작업 발생
- 실시간 투표 기능을 제공하는 서비스 특성상 빠른 유지 보수 필요성 존재
### 확장성과 이식성의 부족 문제
- 컨테이너화되지 않은 상태로 구성요소 단위 이동, 복제가 매우 어려움
- 추후 Staging 등 환경의 구성 및 테스트 자동화 구축 시 어려움 존재
### 운영 리소스 효율성 저하 문제
- 서비스별 리소스(CPU / 메모리) 사용량의 별도 제어가 어려워 불필요 비용 발생 가능성 존재
- 서비스 출시 이후 실제 이용 트래픽의 효율적인 처리를 위해 리소스 관리 필요
---
## Docker 컨테이너 환경 도입 기대효과
### 환경 통일 및 일관성 확보
- Docker 이미지 상에 실행 환경을 그대로 캡슐화
- 로컬 / 운영 간의 동일 환경 보장
- 운영 중 발생하는 환경 이슈 제거 및 QA 신뢰도 증가 기대

### 배포 자동화
- 기존의 수동 배포 방식 → CI/CD 연계 Docker 기반 배포로 전환
| 방식 | 릴리즈 시간 (예상) | 비고 |
|------|---------------|-----|
| 수동 배포 방식 | 30~50 (분) | 테스트 코드 기준 |
| Docker 컨테이너 방식 | 10 (분) |-|

- 배포 속도 70~80% 단축 예상
- Github Actions 를 통해 PR 머지 시 자동 이미지 빌드 및 배포 가능
- 생성 이미지의 경우 AWS ECR (Elastic Container Registry)에 적재하여 버전 관리 및 백업 관리

### 구성 요소 분리 및 유지보수성의 향상
- FE / BE / AI 서버를 컨테이너 단위로 분리 → 개별 서비스 수정 시, 다른 서비스와의 영향을 최소화 하여 독립적인 수정 가능

### 이식성 확보 및 멀티 환경 지원 용이
- Docker 이미지의 경우, 어떤 호스트 상에서도 동일한 실행 가능
- 개발자 개별 PC 및 EC2, GCP, 테스트 환경 등의 환경에 쉽게 이식 가능

### 자원 효율화 
- 컨테이너 별로 리소스를 제한 (CPU / 메모리 제한 설정) 및 모니터링
- EC2 내부 리소스를 효율적으로 분배 가능

### MSA, 마이크로서비스 아키텍처 전환 기반 마련
- 현재 단일 인스턴스 환경이지만, Docker 컨테이너 환경을 통해 추후 Kubernetes 환경으로 전환 가능한 MSA 기반 제공
- 수평 확장 및 고가용성 환경 구성에 용이

### 테스트 및 롤백 용이
- 이미지 기반 버전 관리 및 롤백 가능
- 테스트 실패 시 이전 버전 컨테이너로 즉시 복구 가능
---
# 컨테이너 환경 아키텍처 구성도
![Container drawio (3)](https://github.com/user-attachments/assets/0d3e5cf8-4690-44b8-a893-10b31a29a943)
---
# Docker 기반 컨테이너 서비스 구성 명세
### 베이스 이미지 및 버전 정리

| 서비스       | 사용 베이스 이미지         | 버전         |
|--------------|-----------------------------|--------------|
| 프론트엔드   | `node` → `nginx`            | node:18-alpine → nginx:alpine |
| 백엔드       | `openjdk`                   | openjdk:17   |
| AI 서버      | `python`                    | python:3.10  |
| Prometheus   | `prom/prometheus`           | latest       |

## 컨테이너 인스턴스 수 및 역할

| 컨테이너 이름 | 수량 | 역할 설명 |
|---------------|------|-----------|
| frontend      | 1    | React 앱 정적 호스팅 |
| backend       | 1    | Spring Boot 백엔드 API |
| ai            | 1    | FastAPI 기반 AI 처리 서버 |
| prometheus    | 1    | 메트릭 수집 및 모니터링 |
| mysql (로컬)  | 0    | EC2 내 설치 (컨테이너 아님) |

## Dockerfile 구성 예시

### frontend/Dockerfile (React)

```Dockerfile
FROM node:18-alpine as builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

---

### backend/Dockerfile (Spring Boot)

```Dockerfile
FROM openjdk:17
WORKDIR /app
COPY target/backend.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

---

### ai/Dockerfile (FastAPI)

```Dockerfile
FROM python:3.10
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

### prometheus/Dockerfile (옵션)

```Dockerfile
FROM prom/prometheus
COPY prometheus.yml /etc/prometheus/prometheus.yml
EXPOSE 9090
```

---

## EC2 컨테이너 실행 예시

```bash
docker run -d --name frontend -p 3000:80 moa-frontend

docker run -d --name backend -p 8080:8080 \
  -e SPRING_DATASOURCE_URL=jdbc:mysql://host.docker.internal:3306/app \
  -e SPRING_DATASOURCE_USERNAME=root \
  -e SPRING_DATASOURCE_PASSWORD=password \
  moa-backend

docker run -d --name ai -p 8000:8000 moa-ai

docker run -d --name prometheus -p 9090:9090 moa-prometheus
```

EC2에서 MySQL은 컨테이너 외부에서 동작하며, `host.docker.internal`을 사용하여 연결

---

## ALB 라우팅 설정

| 경로 (Path) | Target Group 포트 | 대상 컨테이너 |
|-------------|-------------------|----------------|
| `/`         | 3000              | frontend |
| `/api/*`    | 8080              | backend |
| `/ai/*`     | 8000              | ai |

> ALB는 HTTPS (443) 수신 → 대상 그룹 라우팅 방식으로 구성

---

## GitHub Actions 배포 자동화

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_KEY }}
          aws-region: ap-northeast-2

      - name: Login to Amazon ECR
        uses: aws-actions/amazon-ecr-login@v1

      - name: Build and Push Frontend
        run: |
          docker build -t ${{ secrets.ECR_URI }}/frontend ./frontend
          docker push ${{ secrets.ECR_URI }}/frontend

      - name: Build and Push Backend
        run: |
          docker build -t ${{ secrets.ECR_URI }}/backend ./backend
          docker push ${{ secrets.ECR_URI }}/backend

      - name: Build and Push AI
        run: |
          docker build -t ${{ secrets.ECR_URI }}/ai ./ai
          docker push ${{ secrets.ECR_URI }}/ai
```

---
## 리소스 계획

| 리소스 항목 | 계획 |
|-------------|------|
| EC2 타입     | t3.medium 이상 |
| vCPU         | 2 Core |
| Memory       | 4 GB 이상 |
| 디스크       | 20~30 GB gp2 |
| 포트 개방    | 80, 443, 3000, 8080, 8000, 9090 (보안 그룹으로 제한) |
| 트래픽       | 최대 100명 이하 일일 접속 기준 |


## 환경변수 및 포트 정리

### 환경변수 목록

| 변수명 | 용도 |
|--------|------|
| SPRING_DATASOURCE_URL | 백엔드 DB 연결 URL |
| SPRING_DATASOURCE_USERNAME | DB 사용자명 |
| SPRING_DATASOURCE_PASSWORD | DB 비밀번호 |

### 포트 목록

| 컨테이너 | 내부 포트 | 호스트 포트 | 설명 |
|----------|------------|-------------|------|
| frontend | 80         | 3000        | React 앱 서비스 |
| backend  | 8080       | 8080        | Spring Boot API |
| ai       | 8000       | 8000        | FastAPI 서버 |
| prometheus | 9090     | 9090        | Prometheus 대시보드 |

---
# 컨테이너 이미지 관리 방안
## 이미지 태깅 전략
< 논의중 >

## 레지스트리 사용 방안
### AWS ECR (Elastic Container Registry)
### 보안
- Github Actions 상에서 IAM 역할 기반 접근 가능
- Public 환경인 Docker Hub 에 비해 완전한 Private 환경
- VPC Endpoint 연결을 통해 인터넷 연결 없이 접근 가능
### 확장성
- 이후 EKS 클러스터 환경으로 전환 시, 자동 Fetch 가능
### 안정성
- S3 기반 저장소로 높은 가용성과 내구성 보장
- 동일 Region 상에서 사용시, 이미지 Pull 속도 향상

### Github Actions 사용 예시
```yaml
- name: Login to ECR
  uses: aws-actions/amazon-ecr-login@v1

- name: Build & Push Docker Image
  run: |
    docker build -t ${{ secrets.ECR_URI }}/backend:latest .
    docker push ${{ secrets.ECR_URI }}/backend:latest
```

# Docker 컨테이너 환경의 도입 필요성
## 현재 배포 환경의 한계점
### 운영 환경의 불일치 문제
- 로컬 개발 환경과 실제 배포 환경 (AWS EC2 서버 환경) 간의 Java, Python, Node.js 등 런타임과 의존성 차이 문제
- 로컬에서는 문제 없이 동작하나 서버 환경에서 오류가 발생하는 현상의 발생 가능성 존재
### 배포 절차의 복잡성 문제
- 현재 배포 과정
	- 수동으로 scp, ssh 접속 과정 후 디렉토리별 배포 및 프로세스 재시작 필요
	- 배포 시 마다 수작업으로 인한 인적 오류 발생 문제
	- 배포 릴리즈 시간의 증가
### 서비스 구성 요소 간의 의존성 증가 문제
- 모든 서비스가 단일 인스턴스 내에 복잡하게 얽혀있어 유지보수 상의 어려움 존재
- 서비스 일부분 변경 발생 시 연결된 부분의 연동성 고려 필요 및 추가 작업 발생
- 실시간 투표 기능을 제공하는 서비스 특성상 빠른 유지 보수 필요성 존재
### 확장성과 이식성의 부족 문제
- 컨테이너화되지 않은 상태로 구성요소 단위 이동, 복제가 매우 어려움
- 추후 Staging 등 환경의 구성 및 테스트 자동화 구축 시 어려움 존재
### 운영 리소스 효율성 저하 문제
- 서비스별 리소스(CPU / 메모리) 사용량의 별도 제어가 어려워 불필요 비용 발생 가능성 존재
- 서비스 출시 이후 실제 이용 트래픽의 효율적인 처리를 위해 리소스 관리 필요
---
## Docker 컨테이너 환경 도입 기대효과
### 환경 통일 및 일관성 확보
- Docker 이미지 상에 실행 환경을 그대로 캡슐화
- 로컬 / 운영 간의 동일 환경 보장
- 운영 중 발생하는 환경 이슈 제거 및 QA 신뢰도 증가 기대

### 배포 자동화
- 기존의 수동 배포 방식 → CI/CD 연계 Docker 기반 배포로 전환  

| 방식 | 릴리즈 시간 (예상) | 비고 |
|------|---------------|-----|
| 수동 배포 방식 | 30~50 (분) | 테스트 코드 기준 |
| Docker 컨테이너 방식 | 10 (분) |-|

- 배포 속도 70~80% 단축 예상
- Github Actions 를 통해 PR 머지 시 자동 이미지 빌드 및 배포 가능
- 생성 이미지의 경우 AWS ECR (Elastic Container Registry)에 적재하여 버전 관리 및 백업 관리

### 구성 요소 분리 및 유지보수성의 향상
- FE / BE / AI 서버를 컨테이너 단위로 분리 → 개별 서비스 수정 시, 다른 서비스와의 영향을 최소화 하여 독립적인 수정 가능

### 이식성 확보 및 멀티 환경 지원 용이
- Docker 이미지의 경우, 어떤 호스트 상에서도 동일한 실행 가능
- 개발자 개별 PC 및 EC2, GCP, 테스트 환경 등의 환경에 쉽게 이식 가능

### 자원 효율화 
- 컨테이너 별로 리소스를 제한 (CPU / 메모리 제한 설정) 및 모니터링
- EC2 내부 리소스를 효율적으로 분배 가능

### MSA, 마이크로서비스 아키텍처 전환 기반 마련
- 현재 단일 인스턴스 환경이지만, Docker 컨테이너 환경을 통해 추후 Kubernetes 환경으로 전환 가능한 MSA 기반 제공
- 수평 확장 및 고가용성 환경 구성에 용이

### 테스트 및 롤백 용이
- 이미지 기반 버전 관리 및 롤백 가능
- 테스트 실패 시 이전 버전 컨테이너로 즉시 복구 가능
---
# 컨테이너 환경 아키텍처 구성도
![Container drawio (2)](https://github.com/user-attachments/assets/ae1526cb-af2e-4492-9026-43c1af09cb6a)

# Docker 기반 컨테이너 서비스 구성 명세
### 베이스 이미지 및 버전 정리

| 서비스       | 사용 베이스 이미지         | 버전         |
|--------------|-----------------------------|--------------|
| 프론트엔드   | `node` → `nginx`            | node:18-alpine → nginx:alpine |
| 백엔드       | `openjdk`                   | openjdk:17   |
| AI 서버      | `python`                    | python:3.10  |
| Nginx        | `nginx`                     | latest       |
| Prometheus   | `prom/prometheus`           | latest       |

## 컨테이너 인스턴스 수 및 역할

| 컨테이너 이름 | 수량 | 역할 설명 |
|---------------|------|-----------|
| frontend      | 1    | React 앱 정적 호스팅 |
| backend       | 1    | Spring Boot 백엔드 API |
| ai            | 1    | FastAPI 기반 AI 처리 서버 |
| nginx         | 1    | 리버스 프록시 역할, 모든 외부 요청 수신 |
| prometheus    | 1    | 메트릭 수집 및 모니터링 |
| mysql (로컬)  | 0    | EC2 내 설치 (컨테이너 아님) |

## Docker Compose 및 Dockerfile 예시

### - docker-compose.yml

```yaml
version: '3.8'

services:
  frontend:
    build:
      context: ./frontend
    ports:
      - "3000:80"

  backend:
    build:
      context: ./backend
    environment:
      - SPRING_DATASOURCE_URL=jdbc:mysql://host.docker.internal:3306/app
      - SPRING_DATASOURCE_USERNAME=root
      - SPRING_DATASOURCE_PASSWORD=password
    ports:
      - "8080:8080"

  ai:
    build:
      context: ./ai
    ports:
      - "8000:8000"

  nginx:
    build:
      context: ./nginx
    ports:
      - "80:80"

  prometheus:
    image: prom/prometheus
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"
```

---

### - frontend/Dockerfile

```Dockerfile
FROM node:18-alpine as builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/build /usr/share/nginx/html
EXPOSE 80
```

### - backend/Dockerfile

```Dockerfile
FROM openjdk:17
WORKDIR /app
COPY target/backend.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### - ai/Dockerfile

```Dockerfile
FROM python:3.10
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### - nginx/Dockerfile

```Dockerfile
FROM nginx:latest
COPY default.conf /etc/nginx/conf.d/default.conf
```


## 리소스 계획

| 리소스 항목 | 계획 |
|-------------|------|
| EC2 타입     | t3.medium 이상 |
| vCPU         | 2 Core |
| Memory       | 4 GB 이상 |
| 디스크       | 20~30 GB gp2 |
| 포트 개방    | 80, 443, 8080, 8000, 9090 (보안 그룹으로 제한) |
| 트래픽       | 최대 100명 이하 일일 접속 기준 |


## 환경변수 및 포트 정리

### 환경변수 목록

| 변수명 | 용도 |
|--------|------|
| SPRING_DATASOURCE_URL | 백엔드 DB 연결 URL |
| SPRING_DATASOURCE_USERNAME | DB 사용자명 |
| SPRING_DATASOURCE_PASSWORD | DB 비밀번호 |

### 포트 목록

| 컨테이너 | 내부 포트 | 호스트 포트 | 설명 |
|----------|------------|-------------|------|
| frontend | 80         | 3000        | React 앱 서비스 |
| backend  | 8080       | 8080        | Spring Boot API |
| ai       | 8000       | 8000        | FastAPI 서버 |
| nginx    | 80         | 80          | 외부 요청 수신 |
| prometheus | 9090     | 9090        | Prometheus 대시보드 |

---
# 컨테이너 이미지 관리 방안
## 이미지 태깅 전략
< 논의중 >

## 레지스트리 사용 방안
### AWS ECR (Elastic Container Registry)
### 보안
- Github Actions 상에서 IAM 역할 기반 접근 가능
- Public 환경인 Docker Hub 에 비해 완전한 Private 환경
- VPC Endpoint 연결을 통해 인터넷 연결 없이 접근 가능
### 확장성
- 이후 EKS 클러스터 환경으로 전환 시, 자동 Fetch 가능
### 안정성
- S3 기반 저장소로 높은 가용성과 내구성 보장
- 동일 Region 상에서 사용시, 이미지 Pull 속도 향상

### Github Actions 사용 예시
```yaml
- name: Login to ECR
  uses: aws-actions/amazon-ecr-login@v1

- name: Build & Push Docker Image
  run: |
    docker build -t ${{ secrets.ECR_URI }}/backend:latest .
    docker push ${{ secrets.ECR_URI }}/backend:latest
```
