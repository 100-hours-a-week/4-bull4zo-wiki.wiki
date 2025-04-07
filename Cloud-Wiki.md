**프로젝트 이름 Cloud & CI/CD Wiki**

[**[서비스 바로가기](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/서비스_URL)**](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/서비스_URL)

[[Infra 관련 Repository](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/클라우드_레포_URL)](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/클라우드_레포_URL)

---

### 📚 목차

> - [클라우드 아키텍처 개요](#클라우드-아키텍처-개요)  
> - [사용 기술 및 서비스](#사용-기술-및-서비스)  
> - [단계별 고도화 계획](#단계별-고도화-계획)  
> - [CI/CD 파이프라인 구조](#cicd-파이프라인-구조)  
> - [트러블 슈팅](#트러블-슈팅)  
> - [참고 자료](#참고-자료)

---

### ☁️ 클라우드 아키텍처 개요

- AWS 및 GCP를 기반으로 한 멀티 클라우드 환경 설계  
- CI/CD 자동화 및 인프라 코드(IaC)를 활용한 관리  
- 기본 구조:  
  - 프론트엔드: S3 + CloudFront or Firebase Hosting  
  - 백엔드: EC2 / Cloud Run  
  - 데이터베이스: RDS / Cloud SQL  
  - 네트워크: VPC, Subnet, Load Balancer, Security Group, IAM  

---

### 🛠 사용 기술 및 서비스

| 범주 | 서비스 / 도구 | 설명 |
| --- | --- | --- |
| 클라우드 플랫폼 | AWS, GCP | 인프라 구성 및 운영 |
| IaC | Terraform, CloudFormation | 코드 기반 인프라 배포 |
| CI/CD 도구 | GitHub Actions, Cloud Build | 코드 푸시 → 자동 배포 |
| 컨테이너 | Docker, GKE, ECS | 백엔드 배포를 위한 컨테이너 환경 |
| 모니터링 | CloudWatch, Stackdriver | 리소스 사용량 및 오류 추적 |

---

### 🧱 단계별 고도화 계획

| 단계 | 목표 | 설명 |
| --- | --- | --- |
| 1단계 | MVP 배포 | 수동 배포 + 최소 리소스 |
| 2단계 | CI/CD 자동화 | GitHub Actions / Cloud Build 도입 |
| 3단계 | IaC 전환 | Terraform으로 리소스 관리 시작 |
| 4단계 | 멀티 클라우드 대응 | GCP ↔ AWS 간 연동 또는 리던던시 확보 |
| 5단계 | 모니터링 및 알림 | 리소스 상태 시각화 및 Slack 연동 |

---

### 🔁 CI/CD 파이프라인 구조

```mermaid
graph TD
    A[개발자 Git Push] --> B[CI: GitHub Actions]
    B --> C[코드 빌드 및 테스트]
    C --> D{환경}
    D -->|dev| E[Staging 배포 (Cloud Run)]
    D -->|main| F[Production 배포 (ECS)]
    E --> G[Slack 알림]
    F --> G