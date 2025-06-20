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
---

## 설정 및 설치 과정
### CRI-O (컨테이너 런타임)
```bash
sudo apt-get update

sudo apt-get install -y curl gnupg lsb-release

# 환경 변수 설정
export OS=xUbuntu_22.04
export CRIO_VERSION=v1.30

# GPG 키 저장
curl -fsSL https://download.opensuse.org/repositories/isv:/kubernetes:/addons:/cri-o:/stable:/${CRIO_VERSION}/deb/Release.key \
  | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/isv_kubernetes_addons_cri-o_stable_${CRIO_VERSION}.gpg > /dev/null

# 저장소 등록
echo 'deb http://download.opensuse.org/repositories/isv:/kubernetes:/addons:/cri-o:/stable:/'"${CRIO_VERSION}"'/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/isv:kubernetes:addons:cri-o:stable:${CRIO_VERSION}.list
  
sudo apt-get update
sudo apt-get install -y cri-o

sudo systemctl enable --now crio

# 확인 과정
systemctl status crio # 실행 여부
crio --version # 버전 정보
ls -al /var/run/crio/crio.sock # 소켓 파일 존재 여부
```

### kubernetes 설치 및 CRI-O 연동
```bash
# swap 비활성화
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# Kubernetes 패키지 저장소 추가
sudo mkdir -p /etc/apt/keyrings

# GPG 키 등록
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key \
  | gpg --dearmor | sudo tee /etc/apt/keyrings/kubernetes-apt-keyring.gpg > /dev/null

# APT 저장소 등록
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
  https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /" \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list
  

# 설치 과정
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl  # 자동 업데이트 방지


# ip 포워딩 설정
sudo sysctl -w net.ipv4.ip_forward=1

# 시스템 부팅 시 고정
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p


# kubeadm 초기화 진행
sudo kubeadm init \
  --cri-socket=unix:///var/run/crio/crio.sock \
  --pod-network-cidr=10.244.0.0/16
```

### Calico (CNI)
```bash
# 매니페스트 다운로드
curl -O https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml

CIDR 수정
nano calico.yaml

# 원래 값 (수정 전)
- name: CALICO_IPV4POOL_CIDR
  value: "192.168.0.0/16"

# 수정 후
- name: CALICO_IPV4POOL_CIDR
  value: "10.244.0.0/16"
  
저장 후 종료


# Calico 적용
kubectl apply -f calico.yaml

# 설치 내용 확인
kubectl get pods -n kube-system

kubectl get nodes
```

### Nginx Ingress Controller (Nodeport + GCP LB)
```bash
# nginx ingress controller 설치 (Nodeport 타입)
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.1/deploy/static/provider/baremetal/deploy.yaml


# 설치 확인 과정
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx


# GCP 콘솔 상 LB 생성 설정
1. GCP Console → 네트워킹 → 로드 밸런서 → HTTPS LB 생성 또는 수정

2. 백엔드 서비스 추가
  • 백엔드 유형: Instance Group
  • 포트: Ingress NodePort (80 → 31780, 443 → 32443)
  • 헬스 체크: TCP 31780 or HTTP 80
	
3. 프론트엔드 설정
  • 도메인: api.moagenda.com (예시)
  • HTTPS 인증서 적용
  • 트래픽 경로: / or /* to 백엔드 서비스
	
4. 방화벽
  • Kubernetes 클러스터 노드의 NodePort 포트(31780, 32443) 열기


# ingress-backend.yaml 생성

apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: backend-ingress
  namespace: default
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: kubetest.moagenda.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: moa-backend
            port:
              number: 8080
              
 # 적용
 kubectl apply -f ingress-backend.yaml
```

### 구성 흐름도
![MOA-kubeadm 구성 흐름도 drawio](https://github.com/user-attachments/assets/ae7bf247-3579-4c3f-b692-c22967b2ea6f)

```
GCP HTTPS LB (kubetest.moagenda.com:443)
↓
포트포워딩 (443 → 32443)
↓
Kubernetes NodePort (ingress-nginx-controller)
↓
Ingress Rule (kubetest.moagenda.com→ / → moa-backend:8080)
↓
실제 백엔드 서비스
```

---
### ArgoCD를 통한 배포 테스트를 위한 설정
```bash
kubectl create namespace argocd

kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml


# 설치 후 확인
kubectl get pods -n argocd
kubectl get svc -n argocd
```

- GCP LB 상에서 ArgoCD 용 프론트엔드를 추가적으로 구성 필요
- 해당 프론트엔드 IP로 argocd.moagenda.com A 레코드 생성 필요

### argocd-ingress.yaml
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: argocd-ingress
  namespace: argocd
  annotations:
    nginx.ingress.kubernetes.io/backend-protocol: "HTTP"
    nginx.ingress.kubernetes.io/ssl-redirect: "false"
spec:
  ingressClassName: nginx
  rules:
    - host: argocd.moagenda.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: argocd-server
                port:
                  number: 80
```

- GCP LoadBalancer로 들어온 HTTPS 요청을 HTTP로 백엔드 서비스로 전달, 30266 포트로 넘어온 요청을 ingress가 80 - 8080로 전달하여 최종적으로 argocd 도달
- GUI 접속은 argocd.moagenda.com 을 통해 외부 접속 가능

### healthz-ingress.yaml
```yaml
# healthz-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: healthz-ingress
  namespace: ingress-nginx
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: argocd.moagenda.com
    http:
      paths:
      - path: /healthz
        pathType: Prefix
        backend:
          service:
            name: healthz
            port:
              number: 80
```
- 이를 통해 헬스체크를 응답 처리 가능

### 접속 화면
![스크린샷 2025-06-20 오후 3 38 00](https://github.com/user-attachments/assets/cb6ac13b-81e8-45f6-806b-6abd546c0f6b)
