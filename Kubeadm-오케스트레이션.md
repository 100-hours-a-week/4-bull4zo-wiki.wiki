# MOA – Kubeadm 오케스트레이션 설계안
## **☁️ 개요**

> MOA 프로젝트는 다수의 사용자가 AI 리포트를 포함한 여러 기능을 원활히 이용할 수 있도록 설계된 서비스이다.  
> 이런 환경에서는 **클러스터 구성과 관리를 일관성 있고 신뢰성 있게 수행하는 것**이 필수적이다.  
> 따라서 이번 단계에서는 **Kubeadm을 활용한 클러스터 아키텍처 구축**을 통해,  
> 안정적이고 확장 가능한 인프라를 마련하고, 서비스 무중단 배포 및 장애 복구와 같은 운영 전략을 설계하려고 한다.

<br> 
<br>  

## **☁️ Kubeadm 도입 배경 및 필요성**  
MOA 프로젝트는 사용자 증가와 함께 그룹 생성, AI 리포트 요청 등 처리해야 할 트래픽이 급증하고 있으며,  
특히 AI 서버의 역할이 커짐에 따라 리소스 분리 및 서비스 확장이 필수적인 상황이다.  
따라서 서비스에 Kubernetes를 도입해 현재 상황에 유연하게 대응하고자 한다.  

1. **기존 Docker 운영의 한계**  
- 현재 단일 호스트 환경에서 모든 서비스가 동작하고 있음
- 리소스 충돌로 인한 장애 전파 위험이 감지됨  
2. **서비스 역할 및 리소스 분리 필요**
- 유저와 그룹이 늘어남에 따라 AI 서버에 부하가 집중되면서, AI 전용 노드 분리 및 리소스 제어 필요
- AI의 각 기능와 프론트/백엔드 모듈을 명확히 분리하고, 독립적으로 배포•관리하고자 함
3. **무중단 배포 및 롤백 구조 부재**
- 현재 이미지 업데이트 시 서비스 중단 n초 발생 
- 따라서 현재 CI/CD, 오토스케일링, 모니터링 등 인프라 자동화 전략을 Kubernetes 중심으로 재구성하고자 함
<br> 

  > #### WHY Kubeadm?  
  > **이식성 및 커스터마이징 강점**  
  > MOA는 향후 GKE/EKS 등 클라우드 기반 Kubernetes 환경으로의 전환을 고려하고 있음  
  > **Kubernetes의 표준 구조**를 유지하면서도 클러스터 구성 요소를 조직 환경에 맞게 유연하게 설계하고 제어할 수 있음    
  > 이를 통해 실제 서비스에 필요한 확장성, 모듈 분리, 무중단 배포 등 핵심 운영 요소를 실험하고,  
  > 클라우드 이전 시 **높은 이식성과 일관성**을 확보할 수 있음  
  > 또한 **컨트롤 플레인 직접 제어**를 통해 CI/CD, 모니터링 등 자동화 파이프라인까지 주도적으로 설계할 수 있는 유연성을 갖추고 있음    

  <br>
  <br> 

## **☁️ 설계 목표**  

MOA 서비스의 특성과 트래픽 구조를 고려하여, 안정성과 유연성을 겸비한 Kubernetes 클러스터 환경을 구축하는 것을 Kubeadmin 설계의 목표로 한다.  

kubeadm을 활용해 컨트롤 플레인부터 워커 노드까지 직접 구성함으로써,  
향후 클라우드 기반 환경(GKE/EKS)으로의 확장 가능성을 열어두고, 다음과 같은 세부 목표를 달성하고자 한다.  

#### 1. 안정적인 클러스터 기반 확보  
• Master/Worker 노드 구조를 통한 서비스 분리 및 장애 격리  
• Pod 간 통신, 네트워크 플러그인, 인증/인가 체계 등 핵심 기능 직접 구성  
#### 2. AI 서버 분산 및 모듈화된 서비스 구조 도입
• Master/Worker 노드 구조를 통한 서비스 분리 및 장애 격리  
• Pod 간 통신, 네트워크 플러그인, 인증/인가 체계 등 핵심 기능 직접 구성
#### 3. 무중단 배포 및 자동 복구 체계 구축
• Rolling Update, Readiness Probe를 활용한 무중단 배포 시나리오 설계  
• CrashLoopBackOff 등 장애 감지 시 자동 재배포 및 복구 흐름 구성
#### 4. CI/CD, 모니터링 운영 등 자동화 환경 정비
• GitHub Actions 및 ArgoCD 연동을 통한 GitOps 파이프라인 실험  
• Prometheus + Grafana 기반 리소스 모니터링 환경 구축  
#### 5. 확장성과 이식성 확보
• 향후 GKE/EKS 등 관리형 Kubernetes 환경으로 이관 가능한 구성 유지  
• Helm 기반 템플릿화, 네임스페이스 분리 등 구성 이식성을 고려한 설계

<br> 
<br> 

## **☁️ Kubeadm 클러스터 설계**  

MOA 프로젝트의 인프라는 Kubernetes 기반으로 전환됨에 따라, 서비스의 역할 분리, 자동화 운영, 보안 체계 확보 등을 고려한 체계적인 클러스터 설계가 요구된다.  
따라서 각 설계 내용을 도식화 및 표 형태로 정리해 Kubeadm 클러스터 구성의 흐름과 컴포넌트 간 관계를 한 눈에 파악할 수 있도록 전체 흐름을 조망하고자 한다.   

### 클러스터 아키텍처 설계

![image](https://github.com/user-attachments/assets/8976e4c2-8679-4f30-ade6-9ca4aefc1dd9)  


 • 구성 요소: Master Node 1대, Worker Node 2대  
 • 역할 분리: 프론트/백엔드용 워커 노드, AI 전용 노드 (taint + toleration 적용)  
 • CNI 선택: Calico 사용 – 네트워크 정책 설정 가능성 고려  
 • Pod CIDR 설정: --pod-network-cidr=192.168.0.0/16  
 • 컨트롤 플레인 구성: etcd, kube-apiserver, controller-manager, scheduler  
 • Pod 간 통신: **Kubernetes Service (ClusterIP)** 기반으로 구성되어 있음.

- 각 워크로드(BE, AI filtering, AI report)는 별도의 Kubernetes Service로 노출되어 있음
- 내부 통신 시, Pod는 대상 서비스의 이름(DNS 이름)으로 접근
  - (예시) `http://ai-filtering-service:8080`
- Kubernetes CoreDNS가 서비스 이름을 ClusterIP로 변환하여 내부 통신을 지원
- 서비스 디스커버리 및 라우팅은 kube-proxy를 통해 iptables 또는 IPVS 방식으로 처리  

<br>  


### 서비스 배포 전략

| 서비스 구분     | 배포 방식       | 설명                                                                 | 외부 노출 방식            | 확장 전략               |
|----------------|----------------|----------------------------------------------------------------------|--------------------------|------------------------|
| Backend         | Deployment      | API 처리 및 내부 로직 실행                                           | Ingress + LoadBalancer  | ReplicaSet + HPA |
| AI 리포트 | Job / CronJob   | 주1회 실행되는 리포트 생성 로직                 | 내부 호출<br>(API로 트리거) | 수동 스케일,<br>병렬 처리 |
| AI 검열 | Deployment | 실시간 필터링을 위한 경량 AI 서비스 | Internal API<br>(BE 연동) | 필요 시 수평 확장|
| 공통 설정       | RollingUpdate   | maxSurge, maxUnavailable 조정으로 무중단 배포 설정                  | -                        | -                      |


### CI/CD 및 운영 자동화

![Image](https://github.com/user-attachments/assets/a05c0890-8521-4168-bca7-f70a1735fb06)

### 보안 및 접근 통제

- [x] TLS 암호화 (API Server)

- [x] kubeconfig 기반 인증  

- [x] RBAC을 이용한 역할 기반 권한 분리
  <details>
    <summary><code>rbac-dev.yaml</code></summary>
    * (예시) dev 권한을 가진 사용자를 backend 네임스페이스에 할당  

    ```yaml

    apiVersion: rbac.authorization.k8s.io/v1
    kind: Role
    metadata:
        namespace: backend
        name: dev-role
    rules:
    - apiGroups: [""]
      resources: ["pods", "services"]
      verbs: ["get", "list", "watch"]
    ---
    apiVersion: rbac.authorization.k8s.io/v1
    kind: RoleBinding
    metadata:
        name: dev-bind
        namespace: backend
    subjects:
    - kind: User
      name: moa
      apiGroup: rbac.authorization.k8s.io
    roleRef:
      kind: Role
      name: dev-role
      apiGroup: rbac.authorization.k8s.io

    ```
    </details>



- [x] Namespace 격리
    <details>
    <summary><code>namespace.yaml</code></summary>
    * 리소스를 논리적으로 분리하여 팀별 격리 및 접근 제어 가능    

    ```yaml

    apiVersion: v1
    kind: Namespace
    metadata:
        name: frontend
    ---
    apiVersion: v1
    kind: Namespace
    metadata:
        name: backend
    ---
    apiVersion: v1
    kind: Namespace
    metadata:
        name: ai-report
    ---
    apiVersion: v1
    kind: Namespace
    metadata:
        name: ai-filtering

    ```
    </details>

- [x] NetworkPolicy 적용

    <details>
    <summary><code>netpol-default-deny.yaml</code></summary>
    * 기본적으로 모든 통신을 막고, 필요한 통신만 명시적으로 허용  

    ```yaml  

    apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy
    metadata:
        name: default-deny-all
        namespace: backend
    spec:
        podSelector: {}
        policyTypes:
        - Ingress
        - Egress 

    ```  
    </details>

    <details>
    <summary><code>netpol-allow-ai-to-backend.yaml</code></summary>  

    ```yaml

    apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy
    metadata:
        name: allow-ai-to-backend
        namespace: backend
    spec:
        podSelector:
            matchLabels:
            role: api-server
    ingress:
    - from:
        - namespaceSelector:
            matchLabels:
                name: ai
    ```  

    </details>

<br>
<br>

## **☁️ 기술 명세**

### Kubeadm 초기화 명령 및 주요 설정 파일
MOA 클러스터는 kubeadm을 사용하여 직접 초기화되었으며, 다음과 같은 명령어 및 설정 파일을 기반으로 구성되었다.  

```bash
kubeadm init \
  --apiserver-advertise-address=192.168.1.10 \
  --control-plane-endpoint=moa-control-plane \
  --upload-certs \
  --pod-network-cidr=192.168.0.0/16 \
  --service-cidr=10.96.0.0/12 \
  --kubernetes-version=1.29.0

```
\* Pod CIDR는 Calico 네트워크 플러그인과 호환되도록 설정  
\* Control-plane endpoint는 추후 HA 구성을 위한 DNS 또는 LB 구성 전제  

<code>kubeadm init --config kubeadm-config.yaml</code> 
```yaml 
# kubeadm-config.yaml
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
kubernetesVersion: v1.29.0
controlPlaneEndpoint: "moa-control-plane:6443"
networking:
  podSubnet: "192.168.0.0/16"
  serviceSubnet: "10.96.0.0/12"
certificatesDir: /etc/kubernetes/pki
---
apiVersion: kubeproxy.config.k8s.io/v1alpha1
kind: KubeProxyConfiguration
mode: "iptables" 

```

### 기술 사양
#### 네트워크 구조
| 항목              | 설정값 / 설명                                                                 |
|-------------------|-------------------------------------------------------------------------------|
| CNI 플러그인       | Calico                                                                       |
| Pod CIDR          | 192.168.0.0/16                                                                |
| Service CIDR      | 10.96.0.0/12                                                                  |
| DNS 구성          | CoreDNS 기본 사용                                                             |
| NetworkPolicy     | `default-deny-all` 정책을 기본값으로 설정 후, 필요한 통신만 명시적으로 허용   |
| Ingress Controller| BE와 AI 검열 서비스에 대한 라우팅 구성                         |

#### 서비스 정의
| 컴포넌트     | Namespace     | 유형           | 설명                                        | 외부 노출 방식           |
|--------------|----------------|----------------|---------------------------------------------|---------------------------|
| FE   | frontend        | Static Site    | 정적 파일 S3에 배포 후 CloudFront 연동 | CloudFront (S3 연동)      |
| BE       | backend         | Deployment     | API 서버, DB 연동, AI 호출 처리             | Ingress + LoadBalancer    |
| AI 리포트     | ai-report       | Job/CronJob    | 주기적으로 실행되는 리포트 생성 로직        | 내부 API로 트리거         |
| AI 검열       | ai-filtering    | Deployment     | 실시간 필터링 기능, 백엔드에서 API 호출     | Internal API (BE 연동)     |


#### Ingress 구조 (백엔드 + AI 필터링 대상)  
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: moa-backend-ingress
  namespace: backend
spec:
  rules:
  - host: api.moa-domain.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: backend-svc
            port:
              number: 8080
      - path: /moderate
        pathType: Prefix
        backend:
          service:
            name: ai-filtering-svc
            port:
              number: 5000
```
#### 볼륨 구성 및 스토리지 정책
| 용도           | 사용 컴포넌트   | 스토리지 방식        | 설명                                                       |
|----------------|------------------|-----------------------|------------------------------------------------------------|
| 리포트 저장     | AI 리포트         | 외부 S3 연동          | 결과 파일은 로컬 저장 없이 S3 버킷에 직접 업로드됨         |
| 로그 저장       | 백엔드 / AI       | emptyDir + EFK / Loki | Pod 내부 로그 수집 후 중앙 로그 시스템으로 전송            |
| 향후 DB 연동    | 백엔드            | PVC + Local Path      | RDB 연동 시 StatefulSet 기반 구성 예정                     |

<br>
<br>

## **☁️ 운영 및 관리 시나리오**
MOA 클러스터는 안정적인 서비스 운영을 위해 장애 발생 시의 복구 전략,
배포 중 서비스 무중단 보장, 안전한 롤링 업데이트 및 롤백 프로세스를 기반으로 설계되었다.
다음은 실제 운영 중 발생할 수 있는 주요 상황에 대한 대응 시나리오이다.
### 장애 상황 복구 및 고가용성 사례  
#### 장애 대응 플로우 차트
![Image](https://github.com/user-attachments/assets/cb9c2646-0fba-4e6f-a6e8-4ed612d37a9d)

**노드 장애 시 Pod 자동 재스케줄링**
```bash
kubectl get pods -o wide
```
\* get pods 결과, 파드가 Not Ready일 시 문제가 발생한 Pod가 어디에 스케줄됐는지 확인
```
kubectl get pods -o wide -n <네임스페이스>
```
\* 노드 유지보수 시, 해당 노드 드레이닝 후 복구 → 재등록
```
kubectl drain <노드명> --ignore-daemonsets --delete-emptydir-data
kubectl uncordon <노드명>
```
<br>

**Pod CrashLoopBackOff 발생 시 조치**  

```bash
kubectl get pods -n <namespace>
kubectl describe pod <pod명>
```
\* 상태 확인 후 Pod CrashLoopBackOff 상태일 때
```bash
kubectl logs <pod명> -n <namespace>
```
\* 이벤트에서 crash 원인 확인, 로그 확인 후 원인에 따라 재배포

<br>

### 서비스 무중단 배포 시나리오  
#### RollingUpdate 전략 적용
```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```
새 Pod가 Ready 상태가 된 후 기존 Pod를 종료함 → 무중단 배포 가능
#### Readiness Probe 구성
```yaml
readinessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 10
```
Readiness Probe가 설정되어 있어야 트래픽을 받기 전 준비 상태 확인 가능
서비스는 Ready 상태의 Pod에만 트래픽을 전달  

#### 배포 상태 확인
```bash
kubectl rollout status deployment <deployment명> -n <namespace>
```
####  배포 실패 시 ArgoCD 동기화 중단 확인
ArgoCD UI에서 앱 상태가 Degraded로 표시되면, Rollback 또는 Manual Sync로 조치 필요  

<br>

### 롤링 업데이트 및 롤백 프로세스  
#### ArgoCD UI 롤백  
1. ArgoCD 대시보드 접속  
2. 앱 상세 페이지 진입  
3. 메뉴: History and Rollback  
4. 이전 revision 선택 후 Rollback 버튼 클릭  


#### Helm CLI 롤백
```bash
helm history <release-name>
helm rollback <release-name> <revision>
```
Helm 리비전 ID 확인 후 원하는 시점으로 롤백 가능
#### Deployment 수동 롤백 (kubectl)
```bash
kubectl rollout undo deployment <deployment명> -n <namespace>
```
GitOps 외 수동 배포 시, 최신 안정 상태로 되돌림  
but, kubectl rollout undo는 디플로이 하나만 롤백되기 때문에, **서비스가 여러 개이면 ArgoCD나 Helm이 더 적합**  
\* ArgoCD에서 App diff 기능으로 변경된 values.yaml 확인 가능
#### 실패 원인 진단 명령
```bash
kubectl describe pod <pod명> -n <namespace>
kubectl logs <pod명> -n <namespace>
```
상태가 CrashLoopBackOff, ImagePullBackOff, Readiness probe failed 등인 경우 사용
<br>
<br> 

### CrashImage 발생 시 자동 롤백 전략 (Kubeadm 클러스터)

CrashLoopBackOff, ImagePullBackOff 등 디플로이 실패 상황에서는 수동 롤백이 아니라,  
**자동으로 복구 또는 롤백**이 진행될 수 있도록 시스템을 구성함.

Kubeadm 기반 Kubernetes 클러스터에서는 ArgoCD의 **syncPolicy 자동화 기능**을 활용하여  
GitOps 체계 내에서 배포 실패를 감지하고 복구한다.

---

**Kubernetes Deployment 실패 감지 설정** 

Deployment 스펙에 `progressDeadlineSeconds`를 설정하여,  
일정 시간 내에 Deployment가 Ready 상태가 되지 않으면 **자동으로 배포 실패**로 인식한다.

```yaml
spec:
  progressDeadlineSeconds: 300  # (단위: 초) 5분 안에 Ready 안 되면 실패 처리
```

---

**ArgoCD Application 자동 복구 설정**  

ArgoCD Application 객체에 `syncPolicy`를 추가하여,  
배포 실패 및 상태 불일치 발생 시 **자동으로 복구(Self-Heal)** 하도록 설정한다.

```yaml
spec:
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

- `prune: true`: Git에서 삭제된 리소스는 클러스터에서도 자동 삭제
- `selfHeal: true`: 클러스터 상태가 Git과 다를 경우 자동 복구 시도

---

**배포 실패 알림 설정**  

Slack, Discord 등의 Webhook 연동을 통해,  
ArgoCD Application Sync 실패나 Rollback 발생 시 알림을 받을 수 있다.

- ArgoCD Notification Controller 설치
- `on-sync-failed` 트리거로 Slack Webhook 호출 설정

<br> 
<br> 

## ☁️ 비용 산정 (2주 기준, AWS / Kubeadm 기반)

Kubeadm으로 구성한 Kubernetes 클러스터 환경을 기준으로, AI 워크로드에는 GPU 인스턴스를 포함하며  
**2주간 사용 시** 예상 비용은 다음과 같음.

### 2주간 예상 비용 (서울 리전, 2025년 4월 기준)

| 항목 | 인스턴스 타입 / 리소스 | 수량 | 단가(월) | 2주 요금 |
|:---|:---|:---:|---:|---:|
| Master Node | t3.medium (2vCPU, 4GB) | 1 | $35 | **$17.50** |
| Worker Node (BE) | t3.large (2vCPU, 8GB) | 1 | $70 | **$35.00** |
| Worker Node (AI) | g4dn.xlarge (1x NVIDIA T4) | 1 | $300 | **$150.00** |
| ALB (Application Load Balancer) | 기본 + 소량 트래픽 | 1 | $20 | **$10.00** |
| RDS (DB) | db.t3.medium (Multi-AZ) | 1 | $120 | **$60.00** |
| S3 (리포트 파일 저장) | 약 100GB 기준 | 1 | $2.5 | **$1.25** |
| EBS (스토리지) | 약 100GB x 3대 | 3 | $10 | **$15.00** |

<br> 
<br> 


## **☁️ 제한 사항 및 개선점**
1. **kubeadm 기반 수동 운영의 복잡도 존재**  
   초기 구성은 유연하지만, 클러스터 확장 및 버전 업그레이드 시 수작업이 필요함
   고가용성(HA) 구성 시 etcd 및 컨트롤 플레인 이중화에 대한 부담 존재
2. **서비스별 리소스 최적화 기준 부족**
   현재는 추정 기반 리소스(CPU/Memory) 설정으로 HPA 튜닝이 충분하지 않음
   Prometheus + Grafana 데이터 기반으로 수치적 기준 설정 필요
3. **스토리지 및 네트워크 관리 수작업**
   S3 외 볼륨 사용 시 PVC → PV → StorageClass까지 직접 관리 필요
   Ingress + LoadBalancer 구성도 별도 IP 관리와 외부 DNS 연동이 수동적임
4. **클러스터 보안 체계의 확장성 한계**
   TLS 인증, RBAC, NetworkPolicy는 적용되어 있으나, IAM, OIDC 기반의 세분화된 접근 제어 체계 도입이 어려움  
<br>

## **☁️ 향후 계획**
1. **AWS EKS 기반 관리형 Kubernetes 전환 추진**
   수동 구성/운영 부담 완화 및 고가용성 확보를 위해 EKS 전환 예정  
   클러스터 제어 플레인, 자동 업그레이드, IAM 연동 등 관리 효율 개선 목표  
2. **클러스터 운영 자동화 고도화**
   ArgoCD, Helm 기반 GitOps 배포를 유지하되, Terraform으로 인프라 구성도 코드화 예정
3. **서비스별 워크로드 분산 및 노드그룹 분리 도입**
   AI/BE/FE 워크로드 성격에 따라 EKS Managed Node Group 분리 배치
   GPU 워크로드의 경우 별도 EC2 노드그룹 구성 또는 EKS + Fargate 조합 고려
4. **IAM 및 OIDC 기반 보안 정책 강화**
   서비스 계정별 IAM Role Binding 적용 (IRSA)
   OIDC 인증 기반 RBAC 확장으로 개발자/운영자/AI별 세분화된 권한 제어 계획
3. **클러스터 운영 모니터링/로깅 통합 관리**
   Grafana Cloud 연동 검토  
   기존 Prometheus + Loki 로그 수집 체계와 병행 운영 → 점진적 전환
   <br>
   <br>
-----

Authored by yuna.lee · Reviewed & Discussed with jett.park

