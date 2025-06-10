# 개요

본 문서는 MOA 서비스의 안정적이고 확장 가능한 인프라 구축과 자동화를 위해 작성된 `Terraform` 코드의 구조와 주요 리소스를 설명합니다.
---
![image](https://github.com/user-attachments/assets/2e405539-3497-4e73-b5ee-9cea857934ae)

> ## Terraform
`Terraform`은 `Hashicorp`에서 개발한 **IaC, Infrastructure as Code** 도구로 클라우드 인프라 리소스를 선언형 구성 파일로 정의하고 자동으로 배포, 변경, 관리할 수 있도록 합니다.

### `Terraform` 사용에 따른 이점
- 자동화 : 명령어(`terraform apply`)를 통해 복잡한 인프라 리소스를 자동 생성, 변경, 삭제 가능
- 