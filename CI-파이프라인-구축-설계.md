# MOA – GitHub Actions 기반 CI 파이프라인 설계안
## **☁️ 개요**

> MOA 프로젝트는 프론트엔드, 백엔드, AI 팀이 동시에 개발을 진행하는 협업 기반 서비스이다.  
> 여러 명이 동시에 개발하고 빠르게 기능을 통합해야 하는 환경에서, **코드 품질 관리와 충돌 방지**는 필수적이다.  
> 따라서 이번 단계에서는 **지속적 통합(Continuous Integration, CI)** 파이프라인을 설계하여,  
> 자동으로 빌드 및 테스트를 수행하고, 코드 통합 과정에서 발생할 수 있는 오류를 조기에 발견하고자 한다.  


<br>  

### CI 도입 배경 및 필요성  

1. **레포 내부 코드 통합 과정에서의 한계**
- 각 팀은 독립 레포를 사용하고 있으나, **공통된 릴리즈 일정**을 맞추기 위해 각자의 develop 브랜치에서 빈번히 병합 작업을 수행함
- 이 과정에서 PR 시점에만 수동 리뷰와 테스트를 진행하다 보니, **린트 오류나 테스트 실패가 뒤늦게 발견되어** 리뷰 병목과 일정 지연이 발생하는 사례 발생
2. **품질 관리 체계의 미흡**
- 각 레포별로 테스트 정책이나 린트 규칙이 정립되지 않아, 일부 브랜치에서는 테스트가 누락되거나 린트가 무시된 채 병합되는 사례 발생
- 팀원 간 협업 경험이 다르다 보니 **테스트 코드 작성 및 실행 습관이 부족**하여, 코드 퀄리티에 대한 신뢰성 확보가 어려운 상황
3. **릴리즈 직전 품질 검증 부족**
- main 브랜치 병합 직전에도 별도의 승인 프로세스나 정적 분석, 테스트 자동화가 적용되지 않아 **운영 반영 직전에서야 오류가 발견되는 경우가 있었고**, 이는 배포 실패로 이어질 수 있는 위험요소라고 판단

<br> 

### 현실적인 품질/속도 균형점
  #### 고려사항
  - 모든 테스트를 모든 브랜치에서 동일하게 실행할 경우 **CI 수행 시간이 길어져 개발 속도에 영향을 미침**.
  - 특히 FastAPI 기반 AI 서버는 **단위 테스트만으로도 수십 분 소요**, 코드 변경이 잦은 초기 개발 단계에서는 과도한 테스트가 **개발 속도를 저하시킴**.
#### CI 설계 원칙 수립
- **GitHub Actions 기반의 워크플로우로 자동화 수행**
- 각 레포별로 **브랜치 전략에 따른 린트/테스트 단계 분리**
- **테스트 성공/실패 결과를 즉시 알림**으로 전달하여 빠른 피드백 루프 형성
- 향후 **CD(지속적 배포) 구조 확장을 염두에 둔 설계 기반 마련**  
<br>

  > #### WHY GitHub Actions?  
  > **GitHub 연동**  
  > MOA는 현재 FE, BE, AI 모두 GitHub에서 병렬로 개발 진행 중  
  > PR 기반으로 통합되는 브랜치 전략을 따르므로 GitHub 이벤트에 바로 반응하는 CI 시스템이 필요  
  > GitHub Actions는 **GitHub에 기본 내장되어 있어 별도의 연동 작업 없이 즉시 사용** 가능  
  > PR 시점에 워크플로우가 자동으로 실행되며, 리뷰어는 브라우저 내에서 바로 빌드 결과와 테스트 로그 확인 가능  

  > #### WHY NOT Jenkins?
  > **초기 도입 불리 판단**  
  > 초기 유저 100명 내로 예상. 인프라 구축과 운영보다는 개발 속도와 피드백 루프 확보가 우선  
  > Jenkins는 커스터마이징에 강점이 있지만, **서버 설치 및 유지보수 부담이 있어 초기 도입에는 불리**하다고 판단  
  > 반면 GitHub Actions는 public repository에 한해 무료 요금 정책을 적용하고 있어 비용 최적화에 도움  
  > 따라서 우선순위에서 제하고, 향후 서비스 규모 확장 시 복잡한 배포 전략이나 멀티 파이프라인 구성용으로 고려  

<br> 
<br> 

## **☁️ 전체 CI 흐름도 및 브랜치 전략**

MOA 프로젝트는 프론트엔드, 백엔드, AI 팀이 각기 다른 기술 스택과 독립된 레포지토리를 기반으로 개발을 진행하고 있다.  
따라서 각 팀의 개발 흐름에 맞춘 개별 CI 파이프라인 설계가 필수적이다.   

본격적인 단계별 설명에 앞서 브랜치 전략과 전체 CI 흐름도를 먼저 제시하여 CI 설계의 전체 흐름을 조망하고자 한다.  

### GitHub Flow 브랜치 전략 다이어그램
![Image](https://github.com/user-attachments/assets/7d6c9d63-5878-47cd-8887-c39531b0df18)   
\* 다이어그램의 각 행은 브랜치, 열은 AWS 환경, 원 안의 숫자는 워크플로의 작업 순서를 나타낸다.  


- **dev 서버 트리거 브랜치**

    | develop       | 역할 설명                                                                 |
    |--------------|---------------------------------------------------------------------------|
    | `feature/*`  | 기능 개발용 브랜치. push/pull_request 시 GitHub Actions 트리거됨         |
    | `bugfix/*`   | 버그 수정 브랜치. 브랜치명 기준으로 린트 및 일부 테스트 조건부 수행      |
    | `hotfix/*`   | 긴급 수정 브랜치. Lint, Test, 정적 분석 모두 실행되며 결과 알림 포함      |
    | `develop`    | 통합 개발 브랜치. Webhook을 통해 디스코드로 CI 결과 실시간 공유  |
    
- **prod 서버 트리거 브랜치**

    | main       | 역할 설명                                                                 |
    |--------------|---------------------------------------------------------------------------|
    | `release/*`  | 배포 직전 검증용 브랜치. `develop` 브랜치에서 병합되어 최종 단위 테스트 수행        |
    | `main`    | 운영 반영 브랜치. Webhook을 통해 디스코드로 CI 결과 실시간 공유  |
<br>

### CI 파이프라인 전체 흐름도

![image](https://github.com/user-attachments/assets/2d24f883-d395-4977-aad5-d1805b6b9fb3)
- Start: CI 요구사항 정의 및 초기 환경 준비
- Analyze Requirements: 브랜치 전략, 테스트 정책 등 CI 요구사항 검토
- Design Solution: GitHub Actions 워크플로우 구조 및 단계별 실행 흐름 설계
- Develop Components: 개별 스텝 스크립트 구현
- Test Components: 단위 테스트 정책 분석 및 단계별 검증
- Integrate System: 각 컴포넌트를 하나의 워크플로우로 통합 및 병렬 실행 구성
- Perform Testing: 최종 CI 파이프라인 가동
- End: CI 파이프라인 실행 결과 확인 및 알림

<br>
<br>

## **☁️ 레포지토리 별 CI 파이프라인 구성**
### Frontend repo
![image](https://github.com/user-attachments/assets/9fa41119-f79b-4da4-a860-dae5bf1cda31)

\* 각 팀의 CI 워크플로우는 하나의 레포에서 실행되지만, 트리거 서버에 따라 브랜치를 분리해 표현했다.   

\* FE의 CI 워크플로우는 FE 개발자의 개발 스타일을 고려해 PR 시에만 테스트가 트리거되게 설정했다.
### Backend repo
![image](https://github.com/user-attachments/assets/141649f1-a353-4c0a-85a1-3fd05089740e)  

\* BE의 CI 워크플로우는 FE와 유사한 흐름이지만, BE는 Rest API 중심의 Smoke / E2E 테스트를 별도 구성했으며, Static Analysis는 SpotBugs를 사용한다.
### AI repo
![image](https://github.com/user-attachments/assets/c506e221-232e-49c2-ac8c-ba1d1de08612) 

\* AI의 CI 워크플로우는 타 팀과 달리 모델 로딩을 포함한 통합 테스트가 추가됐으며, 개발자가 여러 명인 점을 고려해 Lint를 필수 통과 항목으로 설정했다.   

<br>
<br>

## **☁️ GitHub Actions 구성 요소**

MOA 프로젝트에서는 각 팀(프론트엔드, 백엔드, AI)이 각자의 레포에 **GitHub Actions 기반의 CI 워크플로우**를 구성하여 자동으로 린트, 테스트, 정적 분석, 알림 등을 처리한다.

### 기본 디렉토리 구조

각 레포 루트에 .github/workflows/ci.yml 형태로 구성한다.

```jsx
[MOA-repo-root]
 └── .github/
      └── workflows/
           └── ci.yml
```

### 공통 구성 요소

```yaml
name: CI Pipeline

on:
  pull_request:
    branches: [develop, release/*, main]
  push:
    branches: [develop, release/*, main]

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Source
        uses: actions/checkout@v3

      - name: Setup Node.js / Python / Java
        # 기술 스택에 따라 필요한 setup-* 액션 사용
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install Dependencies
        run: npm ci

      - name: Run Lint
        if: startsWith(github.ref, 'refs/heads/feature/')
        run: npm run lint

      - name: Run Test
        if: github.ref == 'refs/heads/develop' || startsWith(github.ref, 'refs/heads/release/')
        run: npm run test

      - name: Notify CI Result to Discord
        if: always()
        uses: Ilshidur/action-discord@master
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          message: |
            CI 결과: ${{ job.status }}
            브랜치: ${{ github.ref_name }}
            [자세히 보기](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})
```
\* push, pull_request 기준으로 워크플로우 실행. 브랜치 필터링으로 과도한 실행 방지

### 기본 Job 구성요소

| 단계     | 설명                                                                 |
|--------------|-------------------------------------------------------------------------|
| checkout     | GitHub 리포지토리 소스 체크아웃                                           |
| setup-*      | 기술 스택에 따라 Node.js / Python / Java 설정                            |
| lint, test   | 브랜치에 따라 조건부 실행. feature/*에서는 lint만, release/*에서는 전체 테스트 |
| notify       | 결과를 Discord로 전송. 실패 여부와 링크 포함하여 즉시 확인 가능  |

<br>
<br>

## **☁️ 테스트 및 정적 분석 자동화**

각 레포에 맞는 기술 스택 기반의 **테스트 프레임워크**를 설정하고 GitHub Actions를 통해 자동화 실행되도록 구성한다.  

### 공통정책

| 구분         | 기본 방침                                                                 |
|--------------|---------------------------------------------------------------------------|
| Lint (정적 분석)     | 모든 브랜치에서 기본 실행, feature/*에서도 필수                           |
| Test (단위/통합)     | develop 이상 브랜치에서 실행, 일부 테스트는 선택적 실행                    |
| 분기 조건       | 브랜치명으로 조건 분기 (startsWith, contains)                             |
| 실패 처리       | 필수 스텝은 exit 1 처리로 빌드 중단, 알림 포함                              |
| CI 시간 관리     | 장시간 테스트는 CD 단계 또는 릴리즈 브랜치에만 수행                          |

<br>

### Frontend repo

| 항목      | 도구           | 설명                          |
|-----------|----------------|-------------------------------|
| Lint      | ESLint         | 코드 스타일 검증, 커스텀 룰 적용     |
| Test      | Vitest / Jest  | 컴포넌트 단위 테스트               |
| Coverage  | --coverage 플래그 | 커버리지 확인 (선택)               |

```yaml
npm run lint
npm run test -- --coverage
```

### Backend repo

| 항목   | 도구                    | 설명                              |
|--------|-------------------------|-----------------------------------|
| Lint   | Checkstyle / SpotBugs   | Java 코드 스타일 / 정적 분석           |
| Test   | JUnit (via Gradle)      | API 및 서비스 단위 테스트             |
| Build  | Gradle                  | CI 내 빌드 및 테스트 실행 통합 가능     |

```yaml
./gradlew check
./gradlew test
```

#### AI repo

| 항목           | 도구               | 설명                                  |
|----------------|--------------------|---------------------------------------|
| Lint           | flake8 / ruff      | Python 코드 스타일 검사                  |
| Test           | Pytest             | 모델 로직, FastAPI endpoint 테스트     |
| Data Fixture   | pytest fixture     | 테스트용 더미 데이터/모델 로딩           |

```yaml
pip install -r requirements.txt
flake8 .
pytest
```
<br>
<br>

## **☁️ 알림 및 피드백 시스템**

CI 파이프라인에서의 린트, 테스트 결과는 개발자에게 **즉각적인 피드백**이 전달되어야 의미가 있다.

MOA 프로젝트는 GitHub Actions의 상태를 기반으로 **Discord Webhook 알림 시스템**을 구성하여, 관련 팀원이 실시간으로 빌드 결과를 공유받을 수 있도록 했다.

### Discord Webhook 알림

| 항목         | 설명                                                             |
|--------------|------------------------------------------------------------------|
| 툴           | Discord Webhook (Ilshidur/action-discord)                       |
| 알림 시점     | 워크플로우 종료 시 (always())                                    |
| 포함 내용     | 빌드 상태, 실행한 브랜치, 커밋 메시지, 워크플로우 링크                |
| 실패 시 조치  | 담당자 멘션 or 리뷰어 지정, 로그 링크 제공                          |


### 알림 메시지 포맷 및 예시

```yaml
🚨 [CI 실패] develop 브랜치에서 오류가 발생했습니다.
커밋: feat: 로그인 API 구현  
상태: 실패  
자세히 보기: https://github.com/MOA-team/backend/actions/runs/1234567890
```
<br>

### 자동 PR 코멘트 구성
테스트 실패 시, 해당 코드 라인에 자동으로 Check 코멘트를 생성하는 기능을 도입하여, 개발자가 PR 내에서 실패 원인을 직관적으로 파악할 수 있도록 구성

```yaml
- name: 테스트 실패 시, 실패한 코드 라인에 Check 코멘트를 등록
  uses: mikepenz/action-junit-report@v3
  if: always()
  with:
    report_paths: '**/build/test-results/test/TEST-*.xml'
  token: ${{ github.token }}
  ```

### 리뷰어 자동 지정 & 에러 분류 전략
```yaml
- name: 리뷰어 자동 지정
  uses: actions/github-script@v7
  if: failure()
  with:
    script: |
      github.rest.pulls.requestReviewers({
        owner: context.repo.owner,
        repo: context.repo.repo,
        pull_number: context.payload.pull_request.number,
        reviewers: ['frontend-dev', 'qa-lead']
      });
```
<br>
<br>

## **☁️ 테스트 단계 최적화 전략**

CI 파이프라인에서 테스트를 과도하게 자동화하면 개발 속도가 느려지고, 테스트를 생략하면 코드 품질이 떨어진다.  

MOA 프로젝트는 이 문제를 해결하기 위해 브랜치 전략과 개발 단계별 테스트 강도 조절을 통해 효율적인 품질 관리와 빠른 개발 속도를 모두 추구한다.

### 브랜치 단계별 테스트 적용 전략

| 브랜치      | 적용 항목                  | 설명                                         |
|-------------|----------------------------|----------------------------------------------|
| feature/*   | 린트만 수행                | 빠른 피드백, 코드 스타일 통일                    |
| develop     | 린트 + 필수 테스트 일부     | 최소 단위 테스트 적용, API 동작 확인             |
| release/*   | 전체 테스트 + 정적 분석     | 실제 배포 전 코드 검증, 무거운 테스트 포함        |
| main        | 최종 검증 단계              | 배포 승인 조건, 통합 테스트 포함  |

### 조건부 실행 예시

```yaml
- name: Run Lint
  if: startsWith(github.ref, 'refs/heads/feature/')
  run: npm run lint

- name: Run Unit Test
  if: github.ref == 'refs/heads/develop'
  run: npm run test

- name: Run Full Test Suite
  if: startsWith(github.ref, 'refs/heads/release/')
  run: npm run test:all
```

### 성능 최적화를 위한 전략

| 전략             | 설명                                                               |
|------------------|--------------------------------------------------------------------|
| 테스트 병렬화      | 프론트/백엔드/AI를 병렬 job으로 실행해 전체 시간 단축                          |
| 캐시 활용         | actions/cache로 의존성 설치 시간 줄이기 (node_modules, .gradle, .venv) |
| 조건부 테스트      | FastAPI처럼 무거운 테스트는 release 이상 브랜치에서만 수행                     |
| 통합 테스트 분리    | DB 연결, 외부 API 등은 CD 단계에서 통합 테스트로 수행                          |


•	FastAPI 테스트는 모델 로딩 및 DB 설정 등으로 인해 수십 분 소요될 수 있으므로, `release/*` 브랜치 이상에서만 수행하는 것이 적절

•	React 컴포넌트 테스트는 빠르게 돌기 때문에 develop 브랜치 단계에서도 포함

•	추후 기능 추가에 따라 장시간 소요되는 테스트가 생길 시 `cron schedule` 야간 예약 빌드로 분리
<br>
<br>
<br>

## **☁️ 결론 및 향후 계획**

### 결론
MOA 프로젝트는 다양한 기술 스택을 사용하는 프론트엔드, 백엔드, AI 팀이 동시에 개발을 진행하는 구조로,  
코드 품질 유지와 통합 효율성 확보가 필수적이다.  

이에 따라 GitHub Actions 기반의 CI 파이프라인을 도입하여,  
- 브랜치 전략에 따른 린트/테스트 분기,  
- 자동 알림 및 PR 피드백 시스템,  
- 테스트 시간 최적화 등  

개발 속도와 품질을 균형 있게 유지하는 통합 전략을 수립하였다.

> 이번 설계를 통해 MOA는 코드 변경 사항에 대한 빠른 피드백 루프를 확보하고,  
> 기능 단위 테스트 및 릴리즈 전 검증 체계를 자동화함으로써 **안정적인 배포 기반을 마련**하였다.

<br>

### 향후 계획

1. **CD 파이프라인 확장**
  현재 CI 파이프라인을 지속적 배포(Continuous Deployment, CD) 파이프라인까지 확장하여  
  브랜치 병합 → 테스트 완료 → 스테이징/운영 자동 반영까지 이어지는 **완전 자동화 배포 구조**를 구축할 예정이다.
2. **CI 파이프라인 보완**
  CI 설정은 실제 개발 과정에서 발생하는 이슈와 운영 피드백을 바탕으로
  테스트 기준, 알림 방식, 실패 처리 로직 등을 지속적으로 보완해 나갈 계획이다.

<br>

-----

Authored by yuna.lee · Reviewed & Discussed with jett.park