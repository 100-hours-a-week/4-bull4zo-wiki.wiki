# MOA – AWS EKS 기반 배포 자동화 설계안
## **☁️ 개요**  

> MOA 프로젝트는 다수의 사용자가 AI 리포트를 포함한 여러 기능을 원활히 이용할 수 있도록 설계된 서비스이다.  
> 이런 환경에서는 서비스 규모 증가와 복잡성에 대응할 수 있는 **일관성 있고 신뢰성 높은 인프라 관리 체계**가 필수적이다.   
> 따라서 이번 단계에서는 **Kubernetes(EKS)를 활용한 클러스터 기반 배포 자동**화**를 통해,
> 안정적이고 확장 가능한 인프라를 마련하고, **자동 복구(Self-healing), 수평적 확장(Horizontal Scaling)** 과 같은 고급 운영 전략을 설계하고자 한다.  

<br> 
<br>  

## **☁️ Kubernetes (AWS EKS) 도입 배경 및 필요성**  
MOA 프로젝트는 사용자 수 증가와 함께 그룹 생성, AI 리포트 요청 등 다양한 기능 호출량이 지속적으로 증가하고 있으며, 특히 AI 서버와 백엔드 간 상호작용이 복잡해짐에 따라 기존 인프라 구조로는 확장성과 안정성 확보에 한계가 나타나고 있다. 초기에는 Kubeadm 기반 클러스터를 통해 기본적인 클라우드 전환 및 리소스 분리 체계를 마련했으나, 트래픽 급증, 마이크로서비스 간 통합 관리 필요성, 고급 배포 전략 수요 등 복합적인 요구사항이 부각되면서 더욱 정교한 오케스트레이션이 필요해졌다.  

이에 따라 AWS EKS를 도입하여 **인프라 관리 자동화**, **컨트롤 플레인 고가용성 확보**, **AWS 네이티브 서비스 통합 최적화**, 그리고 향후 **글로벌 확장성 확보**를 목표로 인프라 아키텍처를 고도화하고자 한다.


1. **Kubeadm 기반 클러스터 운영의 한계**
- Kubeadm 클러스터는 수작업 관리 비중이 높아, 지속적 운영·확장 시 관리 비용 및 리스크 증가
- Control Plane 이슈 대응, 버전 업그레이드, 장애 복구 작업에 있어 높은 관리 복잡성 발생
- 클러스터 보안 구성(IAM 통합, Secrets 관리 등)과 네이티브 서비스 연계(AWS ALB, EBS 등)에서 한계 확인

2. **MOA 서비스의 구조적 복잡성 증가**
-  AI 서버와 Web/Backend 서버 간 통신, 리포트 생성, 그룹 매칭 기능 등 다양한 마이크로서비스 간 연동 필요
- 기능별 부하 특성이 달라 노드 타입 분리 및 세밀한 오토스케일링(HPA, CA)이 필수
- 신규 기능 추가(예: 실시간 알림, 리포트 대시보드)로 인해, 서비스 디스커버리/로드밸런싱/배포 전략 고도화 필요

3. **운영 자동화 및 고가용성 확보 필요성**
- 무중단 배포(Rolling Update), 자동 복구(Self-healing), 수평 확장(Horizontal Scaling) 체계를 강화할 필요
- ALB 기반 인그레스 관리, CloudWatch 기반 통합 모니터링/로깅 구성 요구
- AWS EKS를 통해 Control Plane 고가용성(HA) 확보 및 관리 오버헤드 최소화
- CI/CD, Helm, GitOps(ArgoCD) 기반 배포 체계로 이관 계획 수립

4. **보안 및 글로벌 확장성 대응**

- AI 리포트 데이터, 유저 정보 등 민감 데이터 보호를 위해 AWS Secrets Manager, IAM Roles for Service Accounts 연계 필요
- 향후 지역 확장(Global Load Balancing, Multi-AZ 배포) 대비 아키텍처 유연성 확보


<br>  

> #### WHY AWS EKS?  
>  
> - Control Plane 운영 및 업그레이드, 장애 복구를 AWS가 관리하여 클러스터 유지 관리 부담을 대폭 경감  
> - AWS Native 서비스들과의 긴밀한 통합 지원  
>   - ALB Controller를 통한 Kubernetes Ingress 관리 자동화  
>   - IAM Roles for Service Accounts(IRSA)를 통한 세분화된 권한 제어  
>   - CloudWatch, X-Ray 연계를 통한 통합 모니터링 및 트레이싱 구성  
> - 고가용성(HA) Control Plane 제공  
>   - AWS가 관리하는 다중 AZ 기반 고가용성 아키텍처로, Control Plane 단일 장애 지점(SPOF) 제거  
> - 스토리지 및 보안 최적화  
>   - EBS, EFS 등 AWS 스토리지 서비스와 Kubernetes PV/PVC 연동 최적화  
>   - AWS Secrets Manager, KMS(Key Management Service)와의 통합을 통한 민감 정보 보호 및 키 관리 강화  
> - 향후 Multi-AZ, Global Load Balancing 등 글로벌 확장 전략과의 높은 호환성 확보


<br>
<br> 

## **☁️ 설계 목표**  

이번 단계에서는 MOA 서비스의 특성과 트래픽 구조를 고려하여, 대규모 트래픽 변동과 서비스 복잡성 증가에 효과적으로 대응할 수 있는 **안정적이고 자동화된 Kubernetes(EKS) 클러스터 환경**을 구축하는 것을 목표로 한다. AWS EKS를 활용해 관리형 Control Plane 기반 인프라를 구성함으로써, 운영 자동화, 고가용성 확보, 그리고 향후 글로벌 확장성까지 고려한 다음과 같은 세부 목표를 달성하고자 한다.

#### 안정성과 고가용성(HA) 확보

- AWS EKS 관리형 Control Plane을 통한 고가용성(다중 AZ) 보장
- 워커 노드 그룹의 Auto Scaling Group(ASG) 구성 및 Multi-AZ 분산 배포
- Pod 장애 발생 시 자동 복구(Self-healing) 및 ReplicaSet 기반 가용성 유지

#### 모듈화된 서비스 아키텍처 확립

- AI 서버, Web/Backend 서버, 실시간 알림 등 기능별 워크로드 분리 배포
- 네임스페이스 별 논리적 격리(production/staging/monitoring)로 관리 체계 강화
- Service Discovery(Ingress+Service) 및 ConfigMap/Secret 관리를 통한 유연한 환경 구성

#### 무중단 배포 및 고급 배포 전략 도입

- Rolling Update, Canary 배포 등 무중단 배포 전략 설계 및 적용
- ALB Controller 기반 Ingress 구성으로 안정적인 트래픽 관리
- Helm Chart를 활용한 버전 관리형 배포 템플릿 구축

#### CI/CD 및 운영 자동화 체계 고도화

- GitHub Actions + ArgoCD 연동을 통한 GitOps 기반 지속적 배포(Continuous Deployment) 체계 수립
- CloudWatch 및 Prometheus + Grafana 기반 모니터링, Fluent Bit 기반 로깅 자동화
- 알림/장애 감지 자동화(AlertManager 연동)로 운영 효율화

#### 글로벌 확장성과 보안 강화

- AWS Secrets Manager, IAM Roles for Service Accounts(IRSA) 적용으로 시크릿 및 권한 관리 강화
- 향후 Multi-Region Active-Active 구성을 고려한 아키텍처 설계
- Kubernetes NetworkPolicy를 활용한 서비스 간 통신 제어 및 보안 강화

<br>
<br> 

## **☁️ Kubernetes (AWS EKS) 설계**  
MOA 프로젝트의 인프라는 Kubernetes 기반으로 전환됨에 따라, 서비스 복잡성 증가와 글로벌 확장성 수요를 반영해 **AWS EKS** 환경에서 안정성, 자동화, 보안 체계를 모두 갖춘 인프라 설계가 요구된다. 각 설계 내용을 도식화 및 표 형태로 정리해 EKS 클러스터 구성의 흐름과 컴포넌트 간 관계를 한눈에 파악할 수 있도록 전체 흐름을 조망하고자 한다.  

### 클러스터 아키텍처 설계

![image](https://github.com/user-attachments/assets/b97ba696-2c14-4bd0-a5d1-aa7c92d14b13)


- **구성 요소**:  
  - EKS 관리형 Control Plane
  - Managed Node Group 2~3개 (서비스별로 분리: 웹/백엔드, AI 서버, 모니터링)
- **역할 분리**:
  - 프론트/백엔드 워크로드용 노드 그룹
  - AI 전용 고성능 노드 그룹 (Taint/Toleration 적용)
  - 모니터링/로깅 에이전트 전용 노드 그룹
- **CNI 선택**: AWS VPC CNI (ENI 기반 Pod 네트워킹)
- **스토리지 연동**:
  - EBS 기반 PersistentVolumeClaim
  - (필요 시) EFS를 통한 공유 스토리지 구성
- **컨트롤 플레인 특성**:
  - AWS 관리형 고가용성(HA) Control Plane (Multi-AZ)


### 서비스 배포 전략

| 서비스 구분      | 배포 방식        | 설명                                                              | 외부 노출 방식              | 확장 전략                   |
|:------------------|:-----------------|:------------------------------------------------------------------|:----------------------------|:----------------------------|
| Backend           | Deployment       | API 서버 및 내부 로직 처리                                         | ALB Controller + Ingress    | ReplicaSet + HPA            |
| AI 리포트         | Job / CronJob     | 정기적인 리포트 생성, ECR에서 이미지 pull                          | 내부 호출(API 트리거)       | 병렬 실행 (parallelism 설정) |
| AI 실시간 필터링  | Deployment        | 사용자 요청 실시간 처리, 필터링 기능                               | Internal LoadBalancer        | 필요 시 수평 확장            |
| 프론트엔드        | Deployment        | 정적 웹 프론트엔드 서빙                                           | ALB Controller + Ingress    | ReplicaSet + HPA            |
| 공통 설정         | RollingUpdate     | maxSurge, maxUnavailable 조정으로 무중단 배포 설계                 | -                            | -                            |

### CI/CD 및 운영 자동화  
![image](https://github.com/user-attachments/assets/5c8a0596-dccd-4617-b1b9-3f37e5b01b69)    

- **배포**:
  - GitHub Actions → ECR 빌드 및 이미지 Push
  - GitHub Actions → ArgoCD를 통한 GitOps 방식 배포 자동화
- **모니터링**:
  - Prometheus + Grafana 기반 리소스 모니터링
  - Fluent Bit + CloudWatch Logs 기반 로깅 파이프라인 구축
- **알림 및 장애 감지**:
  - Prometheus AlertManager → Slack 연동
- **버전 관리**:
  - Helm Chart를 통한 애플리케이션 템플릿화 및 버전별 관리

<br> 

### 배포 실패 감지 및 자동 롤백 트리거 체계

**배포 실패 감지 기준**

- Deployment 리소스에 `progressDeadlineSeconds`를 설정하여, 일정 시간 내 새 ReplicaSet이 Ready되지 않으면 **배포 실패**로 인식
- Prometheus Exporter를 통해 `CrashLoopBackOff`, `ImagePullBackOff`, `Readiness Probe Failed` 등 Pod 상태를 수집
- Grafana 대시보드 및 AlertManager를 통해 실시간 감시 및 알림 발송

<br>

**자동 롤백 트리거 구조**

| 단계 | 내용 | 세부 설명 |
|:---|:---|:---|
| 1 | 배포 완료 후 상태 모니터링 시작 | `kubectl rollout status` 명령으로 Deployment 상태 체크 |
| 2 | 실패 감지 | `progressDeadlineSeconds` 초과 또는 Crash 상태 감지 시 실패 처리 |
| 3 | 자동 롤백 트리거 | 별도 자동화 스크립트(`rollback.sh`) 실행 → Helm/ArgoCD를 통한 롤백 명령 수행 |
| 4 | 정상 여부 재확인 | 롤백 후 다시 상태 모니터링하여 정상 복구 확인 |

<br>

**자동화 스크립트 (rollback.sh)**

```bash
#!/bin/bash

APP_NAME="$1"     # Helm Release명 또는 ArgoCD App명
NAMESPACE="$2"    # 네임스페이스

echo "[INFO] Checking rollout status for $APP_NAME in namespace $NAMESPACE..."

kubectl rollout status deployment/$APP_NAME -n $NAMESPACE --timeout=120s

if [ $? -ne 0 ]; then
  echo "[ERROR] Deployment failed. Triggering rollback..."

  # Helm 기반 롤백
  helm rollback $APP_NAME 1 --namespace $NAMESPACE

  # ArgoCD 기반 롤백 (옵션)
  # argocd app rollback $APP_NAME 1

  echo "[INFO] Rollback executed."
else
  echo "[INFO] Deployment succeeded. No rollback needed."
fi
```

<br>

### 보안 및 접근 통제

- [x] TLS 통신 암호화 (ALB HTTPS Termination + Ingress TLS 적용)
- [x] AWS IAM Roles for Service Accounts (IRSA) 적용
  <details>
    <summary><code>irsa-trust-policy.json</code></summary>

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Principal": {
            "Federated": "arn:aws:iam::<ACCOUNT_ID>:oidc-provider/oidc.eks.<region>.amazonaws.com/id/<OIDC_ID>"
          },
          "Action": "sts:AssumeRoleWithWebIdentity",
          "Condition": {
            "StringEquals": {
              "oidc.eks.<region>.amazonaws.com/id/<OIDC_ID>:sub": "system:serviceaccount:<namespace>:<serviceaccount>"
            }
          }
        }
      ]
    }
    ```
  </details>

- [x] RBAC(Role-Based Access Control) 설정
  <details>
    <summary><code>rbac-backend.yaml</code></summary>

    ```yaml
    apiVersion: rbac.authorization.k8s.io/v1
    kind: Role
    metadata:
      namespace: backend
      name: backend-role
    rules:
    - apiGroups: [""]
      resources: ["pods", "services", "configmaps", "secrets"]
      verbs: ["get", "list", "watch"]
    ---
    apiVersion: rbac.authorization.k8s.io/v1
    kind: RoleBinding
    metadata:
      name: backend-role-binding
      namespace: backend
    subjects:
    - kind: ServiceAccount
      name: backend-sa
      namespace: backend
    roleRef:
      kind: Role
      name: backend-role
      apiGroup: rbac.authorization.k8s.io
    ```
  </details>

- [x] 네임스페이스 분리
  <details>
    <summary><code>namespace.yaml</code></summary>

    ```yaml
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
      name: monitoring
    ```
  </details>

- [x] NetworkPolicy 적용
  <details>
    <summary><code>netpol-default-deny.yaml</code></summary>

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
    <summary><code>netpol-allow-frontend-to-backend.yaml</code></summary>

    ```yaml
    apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy
    metadata:
      name: allow-frontend-to-backend
      namespace: backend
    spec:
      podSelector:
        matchLabels:
          role: api-server
      ingress:
      - from:
        - namespaceSelector:
            matchLabels:
              name: frontend
    ```
  </details>
<br>
<br> 

## **☁️ Kubernetes 리소스 명세**  
MOA 프로젝트는 AWS EKS 기반으로 전환함에 따라, 모든 주요 컴포넌트를 Kubernetes 리소스로 관리하며, 안정성과 확장성을 고려한 리소스 구성을 목표로 한다. 아래는 서비스별 주요 리소스 종류 및 설정 값들을 정리한 표이다.

| 리소스 유형 | 리소스 이름 | 설정 요약 | 주요 설정 항목 |
|:---|:---|:---|:---|
| Deployment | backend-deployment | API 서버 및 내부 로직 실행 | replicas: 3<br>strategy: RollingUpdate<br>image: ECR 연동<br>HPA 적용(Target CPU 60%) |
| Deployment | ai-filtering-deployment | 실시간 AI 필터링 서비스 | replicas: 2<br>strategy: RollingUpdate<br>image: ECR 연동<br>HPA 적용(Target CPU 60%) |
| Job / CronJob | ai-report-job | 정기 리포트 생성 | schedule: 주 1회<br>concurrencyPolicy: Forbid<br>image: ECR 연동 |
| Service | backend-service | API 서버 ClusterIP 서비스 | type: ClusterIP<br>port: 80 |
| Service | ai-filtering-service | AI 필터링 내부 API 서비스 | type: ClusterIP |
| Ingress | moa-ingress | 외부 트래픽 라우팅 | ALB Controller 적용<br>HTTPS Termination<br>경로 기반 라우팅 설정 |
| ConfigMap | moa-config | 공통 환경변수 관리 | 환경별 API Endpoint, Feature Flag 저장 |
| Secret | moa-secret | 민감 정보 관리 | DB Credentials, API Key 등 저장 (AWS Secrets Manager 연동) |
| PersistentVolumeClaim | ai-report-pvc | 리포트 결과 저장용 PVC | storageClassName: gp3<br>size: 100Gi |
| HorizontalPodAutoscaler | backend-hpa | API 서버 Auto Scaling | minReplicas: 2<br>maxReplicas: 6<br>targetCPUUtilization: 60% |

 • 모든 Deployment 리소스는 `Helm Chart` 기반으로 템플릿화하여 관리  
 • 모든 컨테이너 이미지는 `ECR`에서 Pull  
 • Ingress 리소스는 `AWS ALB Controller`를 통해 관리되며, HTTPS 인증서는 `AWS ACM`으로 관리  
 • Secret은 Kubernetes Secret 리소스와 AWS Secrets Manager를 병행 사용하여 보안성 강화  
<br>
<br> 

## ☁️ **비용 산정 (2주 기준, AWS / EKS + GPU 기반)**

| 항목                     | 리소스 설명                         | 수량         | 단가(시간)    | 2주 요금 (USD) |
|:--------------------------|--------------------------------------|--------------|---------------|----------------|
| EKS Control Plane         | AWS 관리형 Kubernetes 제어 플레인   | 1            | $0.10         | **$33.60**     |
| BE Worker Node            | t3.large (2vCPU, 8GB)                | 1            | $0.0832       | **$28.08**     |
| AI Worker Node            | g4dn.xlarge (4vCPU, 16GB + T4 GPU)   | 1            | $0.526        | **$176.06**    |
| Application Load Balancer | 기본 + LCU                          | 1            | $0.025 + LCU  | **$13.40**     |
| NAT Gateway               | AZ별 1개 (총 2개)                   | 2            | $0.065        | **$46.68**     |
| RDS MySQL                 | db.t3.medium, Multi-AZ               | 2            | $0.067        | **$44.99**     |
| S3                        | 약 100GB 스토리지 + API             | -            | -             | **$1.25**      |
| 기타 서비스               | CloudWatch, ACM 등 부가 서비스       | -            | -             | **$2.00**      |
| **총합 (2주)**            |                                      |              |               | **$346.06**    |

<br>
<br> 

## **☁️ 제한 사항 및 개선점**  

1. **AWS EKS 비용 및 자원 최적화 이슈**  
   관리형 Control Plane 비용 및 워커 노드 리소스 비용이 발생하며, 워크로드별 최적화 작업이 필요함  
   (예: AI 리포트 Job은 스팟 인스턴스 활용 가능성 검토 필요)

2. **EKS 서비스 통합 및 관리 복잡성 존재**  
   ALB Controller, EBS CSI Driver, External Secrets Operator 등 다양한 AWS 연동 컴포넌트가 추가되어 운영 복잡도 증가  
   각 컴포넌트에 대한 버전 관리 및 모니터링 체계 구축 필요

3. **Helm/ArgoCD 기반 GitOps 파이프라인 초기 설정 부담**  
   GitOps 도입 초기 단계로, Helm Chart 표준화, Rollback 전략, ArgoCD ApplicationSet 구조 확립 등 추가 정비 필요

4. **HPA/CA(Auto Scaling) 튜닝 부족**  
   초기 CPU/Memory 기반 HPA 설정은 추정치에 가깝고, 트래픽 패턴 기반 Fine-tuning 필요  
   (예: 리포트 생성 Job의 부하 패턴에 따른 스케일 아웃 타이밍 최적화)

5. **IRSA 및 네트워크 정책 적용 범위 제한**  
   주요 서비스에는 IRSA 기반 IAM 권한 부여 완료했으나, 내부 통신 서비스 간 세부 NetworkPolicy 적용은 아직 미흡  
   (기본 Allow 상태 → 최소 권한 통신 모델로 전환 필요)

<br>
<br> 

## **☁️ 향후 계획**  


1. **클러스터 비용 최적화 및 워크로드 특성별 노드그룹 최적화**  
   워크로드 특성에 맞게 온디맨드/스팟 혼합 구성 도입  
   AI 배치 작업 전용 스팟 노드 그룹 추가 고려

2. **GitOps 운영 체계 고도화 및 Helm Chart 표준화**  
   Helm Chart 일관성 확보(네임스페이스별 Values.yaml 관리)  
   ArgoCD ApplicationSet 도입으로 다수 환경(개발/운영) 자동화 배포 구조 수립

3. **모니터링 및 로깅 통합 강화**  
   Prometheus/Grafana + CloudWatch 통합 대시보드 구축  
   Loki 기반 로그 수집 최적화 및 AlertManager Slack 연동 고도화

4. **보안 체계 강화 및 세분화된 권한 관리**  
   모든 서비스 계정에 대해 IAM Roles for Service Accounts(IRSA) 적용 확대  
   OIDC 기반 RBAC 정책 세분화(개발자/운영자/AI 서버 전용 권한 구분)

5. **트래픽 기반 HPA 튜닝 및 스케일링 전략 개선**  
   CPU/Memory 외에 큐잉 지표(queue length), 사용자 요청 수 기반 스케일링 메트릭 추가 검토  
   AI 리포트 Job의 스케일링 시나리오 최적화


<br>

-----

Authored by yuna.lee · Reviewed & Discussed with jett.park