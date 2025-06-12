# 개요
이 문서는 MOA 서비스에 Kubernetes를 kubeadm으로 도입한 전반적인 과정과 진행 결과, 그리고 그 의의를 체계적으로 정리하고 있습니다.

---
![image](https://github.com/user-attachments/assets/d575de7b-ce14-4593-aa84-22625fda03a9)
# Kubernetes란?
`Docker`가 컨테이너 환경을 구성해주는 역할(**Container Engine**)을 담당했다면, `Kubernetes`는 그 컨테이너 환경을 자동적으로 관리하는 역할(**Container Orchestration**)을 담당한다.

`Kubernetes`는 "deployment", "scaling", "connect"를 통해 관리 역할을 수행한다.
## Kubernetes의 기본 구조
![image](https://github.com/user-attachments/assets/4dbd6cb6-863f-4a1b-b565-d524e83435db)

## 주요 구성 요소
> Master Node
- API Server : 기본적으로 `REST-ful` API 방식을 통해 명령을 주고 받는 역할을 한다.
- Scheduler : 어떤 Node에서 Pod를 구동할 지 결정하는 주체
- Control Manager : 리소스의 상태를 감지하고 관리하는 주체
- etcd : 모든 클러스터 내의 데이터를 담는 저장소 역할

  > Worker Node
- kubelet : 클러스터의 각 노드에서 실행되는 에이전트, Master의 API-Server와 통신하며 Pod 내의 컨테이너 동작을 관리한다.
- Pod : Kubernetes내에서 생성 배포 가능한 가장 작은 컴퓨팅 단위 (하나 이상의 컨테이너 그룹)
- Container Engine(Docker) : 컨테이너의 실행을 담당
- kube-proxy : 노드의 네트워크 규칙을 관리, 해당 규칙을 통해 네트워크 통신이 가능하다.

---
# MOA 서비스 Kubernetes 아키텍처 구조도
![MOA-k8s-kubeadm drawio (5)](https://github.com/user-attachments/assets/09b1e9e0-aac0-4bf1-a8d8-fb82eb03ca39)

---
## 아키텍처 주요 구성 요소
### Cloud Storage
- 스토리지 버킷을 통한 정적 웹 호스팅 형태로 배포
- 외부와 로드 밸런서 및 `Cloud CDN` 을 통해 연결

### Nginx Ingress Controller
- LB를 통해 전달된 FE 요청을 BE Worker Node로 라우팅 하는 역할

### Master Node
- n2-standard-2 사양의 인스턴스로 구성

### Worker Node
- e2-medium 사양의 인스턴스로 구성
- 2대의 Compute Engine 인스턴스로 Worker Node 그룹을 구성
- 내부적으로 Pod Scaling이 가능하도록 동적 구성
- Backend Spring Server 와 Redis Server 구동

### Non-Kubernetes 요소
- AI Server(Fast API) : GPU가 위치한 인스턴스에 종속되어야 하는 문제로 분리
- DB 서버 : 데이터 영속성과 안정성을 위해 분리

---
## 주요 흐름도
![MOA-페이지-13 drawio](https://github.com/user-attachments/assets/c26cc316-69fc-4883-80b2-ed0f5ad54958)


