# 개요

본 문서는 MOA 서비스의 안정적이고 확장 가능한 인프라 구축과 자동화를 위해 작성된 `Terraform` 코드의 구조와 주요 리소스를 설명합니다.

![image](https://github.com/user-attachments/assets/2e405539-3497-4e73-b5ee-9cea857934ae)

> ## Terraform
`Terraform`은 `Hashicorp`에서 개발한 **IaC, Infrastructure as Code** 도구로 클라우드 인프라 리소스를 선언형 구성 파일로 정의하고 자동으로 배포, 변경, 관리할 수 있도록 합니다.

### `Terraform` 사용에 따른 이점
- 자동화 : 명령어(`terraform apply`)를 통해 복잡한 인프라 리소스를 자동 생성, 변경, 삭제 가능
- 계획 기능 : `terraform plan`을 통해 생성 및 변경 내용을 사전 검토 가능
- 일관성 & 재현성 : 모든 인프라를 코드로 정의하여 누구나 같은 환경을 반복 생성 가능
- 멀티 클라우드 지원 : `GCP` 뿐 아니라 `AWS`, `Azure` 등 다양한 클라우드 환경 지원
- 버전 관리 및 협업 : `Git` 과 같은 형상관리 도구를 함께 활용하여 코드 기반 인프라 변경 이력을 명확히 추적 가능

## `Terraform` 인프라 구성 목표
- **IaC(Infrastructure as Code)** 기반 자동화된 인프라 배포
- `GCP` 리전 `asia-northeast3(서울)` 기반 서비스 안정성 확보
- 도메인 기반 로드 밸런싱과 정적/동적 자원의 분리 운영
- 보안과 확장성을 고려한 네트워크 설계
- 환경 분리(`dev`, `prod`) 지원을 위한 변수 기반 설계
