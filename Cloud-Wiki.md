# ☁️ Cloud Wiki – 클라우드 인프라 설계 문서

> MOA는 "모두의 아젠다"라는 이름처럼,  
> 누구나 의견을 나누고 참여할 수 있는 스와이프 기반 투표 플랫폼입니다.  
> 이 Wiki는 MOA의 클라우드 기반 서비스 운영을 위한 설계 흐름과 배포 전략, 운영 자동화 및 확장성 확보 방안을 정리하는 공간입니다.  

<br></br>

## 목적 
MOA는 초기에는 단일 서버로 시작하지만,  
점진적으로 사용자 증가에 대비해 안정적이고 확장 가능한 클라우드 인프라로 진화할 계획입니다.  
이를 위해 수작업 배포부터 CI/CD, IaC, 컨테이너 오케스트레이션, 모니터링까지  
6단계로 나눈 설계 프로세스를 통해 점진적 전환을 진행합니다.  

<br></br>

## [1단계: Big Bang 방식 수작업 배포](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC)
초기 서버 수작업 배포 방식 설계 및 리스크 도출

<br></br>

## [2단계: CI 파이프라인 구축 설계](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/CI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84)
자동 빌드 및 테스트를 위한 통합 프로세스 설계

<br></br>

## [3단계: CD 파이프라인 구축 설계](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/CD(%EC%A7%80%EC%86%8D%EC%A0%81-%EB%B0%B0%ED%8F%AC)-%ED%8C%8C%EC%9D%B4%ED%94%84-%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95)
운영 환경 자동 배포 및 롤백 전략 수립

<br></br>

## [4단계: Docker 컨테이너화 배포](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/Docker-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%ED%99%94-%EB%B0%B0%ED%8F%AC)
Docker 도입을 통한 서비스 구성요소 컨테이너화

<br></br>

## [5단계: Kubeadm 오케스트레이션](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/Kubeadm-%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98)
단일 호스트를 넘어, 다수의 컨테이너를 클러스터 환경에서 관리하는 단계

<br></br> 

## [6단계: AWS EKS 기반 배포 자동화](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/AWS-EKS-%EA%B8%B0%EB%B0%98-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94-%EC%84%A4%EA%B3%84%EC%95%88)
AWS EKS 기반 클러스터에서 다수의 컨테이너 워크로드를 안정적이고 자동화된 방식으로 관리하는 단계

---
<br></br>
<br></br>

# ☁️ Cloud Wiki – 클라우드 인프라 운영 문서

> MOA는 "모두의 아젠다"라는 이름처럼,  
> 누구나 의견을 나누고 참여할 수 있는 스와이프 기반 투표 플랫폼입니다.  
> 이 Wiki는 MOA의 클라우드 기반 서비스 운영 과정과 매뉴얼을 정리해 놓은 공간입니다.  

<br></br>

## [1단계 서비스 기준 수정 설계 내용](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/1%EB%8B%A8%EA%B3%84-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%5B%EC%84%9C%EB%B9%84%EC%8A%A4-%EA%B8%B0%EC%A4%80-%EC%88%98%EC%A0%95%EC%95%88%5D)

<br></br>

## [1차 부하테스트 시행](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%5BCloud%5D-MOA-%EC%84%9C%EB%B9%84%EC%8A%A4-%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%A7%84%ED%96%89)
부하테스트를 통한 서비스 가용성 확인 및 서비스 비용 효율화 고려

<br></br>

## [모니터링 시스템 구축](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EB%8F%84%EC%9E%85-%EA%B3%BC%EC%A0%95-%EB%B3%B4%EA%B3%A0%EC%84%9C)
서비스 메트릭 모니터링 및 운영 관리 시스템 구축
## 추가) [APM 구성](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%5BCloud%5D-MOA-%EB%B0%B1%EC%97%94%EB%93%9C-APM-%EA%B5%AC%EC%84%B1-%EB%B3%B4%EA%B3%A0%EC%84%9C)
애플리케이션 모니터링 및 Transaction 단위 상세 추적

<br></br>

## [GitHub Actions 기반 CI/CD 구축기](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/GitHub-Actions-%EA%B8%B0%EB%B0%98-CI-CD-%EA%B5%AC%EC%B6%95%EA%B8%B0)
빅뱅배포부터 Docker 배포까지의 CI/CD 발전 과정 기록

<br></br>

## [2차 부하테스트 시행](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/2%EC%B0%A8-%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%A7%84%ED%96%89)
3-tier V1 기준 부하테스트 진행

<br></br>

## [인프라 구축을 위한 Terraform](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/MOA-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B5%AC%EC%B6%95%EC%9D%84-%EC%9C%84%ED%95%9C-Terraform-%EA%B5%AC%EC%84%B1)
MOA 서비스 인프라 구축을 위한 Terraform 구성

<br></br>

## [kubeadm을 통한 k8s 환경 구축](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/Kubeadm%EC%9D%84-%ED%86%B5%ED%95%9C-MOA-%EC%84%9C%EB%B9%84%EC%8A%A4-Kubernetes-%EC%A0%84%ED%99%98-%5B%EC%9E%91%EC%84%B1%EC%A4%91%5D)

<br></br>

## [MOA 재해복구 대응 고가용성 DB 구성 보고서](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/MOA-%EC%9E%AC%ED%95%B4%EB%B3%B5%EA%B5%AC-%EB%8C%80%EC%9D%91-%EA%B3%A0%EA%B0%80%EC%9A%A9%EC%84%B1-DB-%EA%B5%AC%EC%84%B1-%EB%B3%B4%EA%B3%A0%EC%84%9C)

<br></br>
