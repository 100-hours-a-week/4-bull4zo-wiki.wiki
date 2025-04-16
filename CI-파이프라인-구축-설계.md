초안 공유를 위한 업로드입니다.

## 개요

MOA 프로젝트는 프론트엔드, 백엔드, AI 팀이 동시에 개발을 진행하는 협업 기반 서비스이다.

여러 명이 동시에 개발하고 빠르게 기능을 통합해야 하는 환경에서, **코드 품질 관리와 충돌 방지**는 필수적이다.

따라서 이번 단계에서는 **지속적 통합(Continuous Integration, CI)** 파이프라인을 설계하여,

자동으로 빌드 및 테스트를 수행하고, 코드 통합 과정에서 발생할 수 있는 오류를 조기에 발견하고자 한다.

이번 설계는 단순히 워크플로우를 실행하는 수준을 넘어서,

- 브랜치 전략에 따른 린트/테스트 정책 분리
- 테스트 단계의 성능과 효율성 고려
- 실패 시 알림 및 트래킹 설계

까지 포함하여 **실제 서비스 운영을 염두에 둔 CI 구조 설계를** 목표로 한다.

## **기존 개발 방식의 문제점과 CI 파이프라인 도입 필요성**

CI(지속적 통합, Continuous Integration)의 핵심 목표는 **개발자가 작성한 코드를 빠르게 통합하고**,

그 과정에서 발생할 수 있는 **문제(의존성 오류, 린트 실패, 테스트 실패 등)를 조기에 탐지**하는 것이다.

MOA는 프론트엔드, 백엔드, AI 파트가 **각각 별도 레포지토리에서 개발**을 진행하고 있어,

각 레포 내부의 품질 관리를 자동화하는 CI 시스템의 필요성이 더욱 커지고 있다.

1. **레포 내부 코드 통합 과정에서의 한계**
- 각 팀은 독립 레포를 사용하고 있으나, **공통된 릴리즈 일정**을 맞추기 위해 각자의 develop 브랜치에서 빈번히 병합 작업을 수행함
- 이 과정에서 PR 시점에만 수동 리뷰와 테스트를 진행하다 보니, **린트 오류나 테스트 실패가 뒤늦게 발견되어** 리뷰 병목과 일정 지연이 발생하는 사례 발생
1. **품질 관리 체계의 미흡**
- 각 레포별로 테스트 정책이나 린트 규칙이 일관되지 않아, 일부 브랜치에서는 테스트가 누락되거나 린트가 무시된 채 병합되는 사례 발생
- 팀원 간 협업 경험이 다르다 보니 **테스트 코드 작성 및 실행 습관이 부족**하여, 코드 퀄리티에 대한 신뢰성 확보가 어려운 상황
1. **릴리즈 직전 품질 검증 부족**
- release/* 또는 main 브랜치 병합 직전에도 별도의 승인 프로세스나 정적 분석, 테스트 자동화가 적용되지 않아 **운영 반영 직전에서야 오류가 발견되는 경우가 있었고**, 이는 배포 실패로 이어질 수 있는 위험요소라고 판단
1. **개발 속도와 품질 관리 사이의 균형 부족**
- 모든 테스트를 모든 브랜치에서 동일하게 실행할 경우 **CI 수행 시간이 길어져 개발 속도에 영향을 미침**.
- 특히 FastAPI 기반 AI 서버는 **단위 테스트만으로도 수십 분 소요**, 코드 변경이 잦은 초기 개발 단계에서는 과도한 테스트가 **개발 속도를 저하시킴**.

### 따라서  **CI 파이프라인 설계에서는 다음과 같은 현실적인 균형점을 추구한다:**

- 각 레포별로 **브랜치 전략에 따른 린트/테스트 단계 분리**
- **GitHub Actions 기반의 워크플로우로 자동화 수행**
- **테스트 성공/실패 결과를 즉시 알림**으로 전달하여 빠른 피드백 루프 형성
- 향후 **CD(지속적 배포) 구조 확장을 염두에 둔 설계 기반 마련**

## **CI 파이프라인 아키텍처 및 흐름도**

MOA 프로젝트는 팀 간 기술 스택이 다르고, 레포도 분리되어 있어 각 레포에 독립적인 CI 파이프라인을 설계하고 관리해야 한다.

### 전체 구조 및 흐름

[다이어그램]

### 핵심 요소 정리

[다이어그램에 대한 설명]

- 예시
    
    **구성 요소**	**설명**
    
    **Trigger**	각 레포별로 push, pull_request 이벤트 기준으로 GitHub Actions 실행
    
    **분기 처리**	브랜치 이름을 기준으로 린트/테스트 범위 결정
    
    **CI 스텝**	Lint, Test, Static Analysis, 결과 알림
    
    **알림 연동**	Discord Webhook 등으로 각 팀 슬랙/디스코드 채널에 결과 전송
    
    **CI 상태 판단**	GitHub UI 및 알림 링크에서 확인 가능. 성공 시 다음 단계(Pass), 실패 시 수정 요청
    

### FE 레포 기준 아키텍처

[다이어그램]

### BE 레포 기준 아키텍처

[다이어그램]

### AI 레포 기준 아키텍처

[다이어그램]

### 레포별 CI 구성 유지 전략

- 각 팀은 공통된 폴더 구조(.github/workflows/ci.yml)와 네이밍을 따르되, 내부 설정은 각 기술스택에 맞게 커스터마이징
- 통일된 릴리즈 전략이 필요할 경우, release/* 브랜치 기준을 모든 팀이 맞춰 관리

## **GitHub Actions 구성 요소**

MOA 프로젝트에서는 각 팀(프론트엔드, 백엔드, AI)이 각자의 레포에 **GitHub Actions 기반의 CI 워크플로우**를 구성하여 자동으로 린트, 테스트, 정적 분석, 알림 등을 처리한다.

### 기본 구조

각 레포 루트에 .github/workflows/ci.yml 형태로 구성한다.

```jsx
📦 [repo-root]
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
      - name: Checkout source
        uses: actions/checkout@v3

      - name: Set up Node.js / Python / Java
        uses: actions/setup-node@v3 # 예: 프론트 기준
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm ci

      - name: Run Lint
        if: startsWith(github.ref, 'refs/heads/feature/')
        run: npm run lint

      - name: Run Test
        if: github.ref == 'refs/heads/develop' || startsWith(github.ref, 'refs/heads/release/')
        run: npm run test

      - name: Notify result to Discord
        if: always()
        uses: Ilshidur/action-discord@master
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          message: |
            ✅ CI 결과: ${{ job.status }}  
            🔗 [워크플로우 확인하기](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})
```

### 구성 설명

**단계**	**설명**

on	push, pull_request 기준으로 워크플로우 실행. 브랜치 필터링으로 과도한 실행 방지

checkout	GitHub 리포지토리 소스 체크아웃

setup-*	기술 스택에 따라 Node.js / Python / Java 설정

lint, test	브랜치에 따라 조건부 실행. feature/*에서는 lint만, release/*에서는 전체 테스트

notify	결과를 Discord 또는 Slack으로 전송. 실패 여부와 링크 포함하여 즉시 확인 가능

++ 셀프 호스팅 러너 사용 여부

## 테스트/분석 도구

각 레포에 맞는 기술 스택 기반의 **분석 도구와 테스트 프레임워크**를 설정하고 GitHub Actions를 통해 자동화 실행되도록 구성한다.

### 공통정책

**구분**	**기본 방침**

**Lint (정적 분석)**	모든 브랜치에서 기본 실행, feature/*에서도 필수

**Test (단위/통합)**	develop 이상 브랜치에서 실행, 일부 테스트는 선택적 실행

**분기 조건**	브랜치명으로 조건 분기 (startsWith, contains)

**실패 처리**	필수 스텝은 exit 1 처리로 빌드 중단, 알림 포함

**CI 시간 관리**	장시간 테스트는 CD 단계 또는 릴리즈 브랜치에만 수행

### 레포별 테스트 도구

프론트엔드

**항목**	**도구**	**설명**

**Lint**	ESLint	코드 스타일 검증, 커스텀 룰 적용

**Test**	Vitest / Jest	컴포넌트 단위 테스트

**Coverage**	--coverage 플래그	커버리지 확인 (선택)

```yaml
npm run lint
npm run test -- --coverage
```

백엔드

**항목**	**도구**	**설명**

**Lint**	Checkstyle / SpotBugs	Java 코드 스타일, 정적 분석

**Test**	JUnit (via Gradle)	API 및 서비스 단위 테스트

**Build**	Gradle	CI 내 빌드 및 테스트 실행 통합 가능

```yaml
./gradlew check
./gradlew test
```

AI

**항목**	**도구**	**설명**

**Lint**	flake8 / ruff	Python 코드 스타일 검사

**Test**	Pytest	모델 로직, FastAPI endpoint 테스트

**Data Fixture**	pytest fixture	테스트용 더미 데이터/모델 로딩

```yaml
pip install -r requirements.txt
flake8 .
pytest
```

### 알림 연동 및 결과 피드백

- 모든 테스트 결과는 **GitHub Actions job status** 기반으로 Slack/Discord Webhook 전송
- 실패 시:
    - PR에 자동 코멘트 남기기 (github-script)
    - 워크플로우 링크 포함한 에러 로그 요약 전송

## 알림 및 모니터링 구성

CI 파이프라인에서의 린트, 테스트 결과는 개발자에게 **즉각적인 피드백**이 전달되어야 의미가 있다.

MOA 프로젝트는 GitHub Actions의 상태를 기반으로 **Discord Webhook 알림 시스템**을 구성하여, 모든 팀원이 실시간으로 빌드 결과를 공유받을 수 있도록 했다.

### 기본 전략

**항목**	**설명**

**툴**	Discord Webhook (Ilshidur/action-discord)

**알림 시점**	워크플로우 종료 시 (always())

**포함 내용**	빌드 상태, 실행한 브랜치, 커밋 메시지, 워크플로우 링크

**실패 시 조치**	담당자 멘션 or 리뷰어 지정, 로그 링크 제공

### 알림 메시지 예시

```yaml
🚨 [CI 실패] develop 브랜치에서 오류가 발생했습니다.
커밋: 🔗 feat: 로그인 API 구현  
상태: ❌ 실패  
자세히 보기: https://github.com/MOA-team/backend/actions/runs/1234567890
```

### 구현 예시

```yaml
- name: Notify result to Discord
  if: always()
  uses: Ilshidur/action-discord@master
  with:
    webhook: ${{ secrets.DISCORD_WEBHOOK }}
    message: |
      🚦 CI 결과: ${{ job.status }}
      🔨 브랜치: ${{ github.ref_name }}
      🔗 [워크플로우 확인하기](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})
```

### 배포용 README 배지 추가

**항목**	**설명**

도구	[shields.io](http://shields.io/)

목적	레포 홈에서 CI 상태 확인 가능

예시	![CI](https://github.com/your-org/repo-name/actions/workflows/ci.yml/badge.svg)

**향후 확장 고려사항**

- **에러 발생 시 자동 PR 코멘트** (actions/github-script)
- **깃헙 리뷰어 자동 지정**, **에러 유형별 분류** → 중대/경고 등급 구분

## **테스트 단계 밸런싱 전략**

CI 파이프라인에서 가장 흔한 딜레마는 다음과 같다:

**테스트를 과도하게 자동화하면 개발 속도가 느려지고**,

**테스트를 생략하면 코드 품질이 떨어진다.**

MOA 프로젝트는 이 문제를 해결하기 위해

**브랜치 전략과 개발 단계별 테스트 강도 조절**을 통해

효율적인 품질 관리와 빠른 개발 속도를 모두 추구한다.

### 브랜치 단계별 테스트 적용 전략

**브랜치**	**적용 항목**	**설명**

feature/*	✅ 린트만 수행	빠른 피드백, 코드 스타일 통일

develop	✅ 린트 + ⚠️ 필수 테스트 일부	최소 단위 테스트 적용, API 동작 확인

release/*	✅ 전체 테스트 + 정적 분석	실제 배포 전 코드 검증, 무거운 테스트 포함

main	✅ 최종 검증 단계	배포 승인 조건, 수동 검토 또는 통합 테스트 포함 가능

### 구성 예시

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

**전략**	**설명**

**테스트 병렬화**	프론트/백엔드/AI를 병렬 job으로 실행해 전체 시간 단축

**캐시 활용**	actions/cache로 의존성 설치 시간 줄이기 (node_modules, .gradle, .venv)

**조건부 테스트**	FastAPI처럼 무거운 테스트는 release 이상 브랜치에서만 수행

**통합 테스트 분리**	DB 연결, 외부 API 등은 CD 단계에서 통합 테스트로 수행

++ 고려사항

•	**FastAPI 테스트**는 모델 로딩 및 DB 설정 등으로 수십 분 소요될 수 있음 → release/*로 제한

•	**React 컴포넌트 테스트**는 빠르게 돌기 때문에 develop에도 포함

•	**긴 테스트는 야간 예약 빌드로 대체**하는 것도 실무에서는 자주 씀 (ex. cron schedule)

## 마무리

추후 작성 예정  

Authored by yuna.lee · Reviewed with jett.park