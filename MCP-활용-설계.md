# 설계 목적
## 배경
현재 우리 서비스는 LangChain 기반의 멀티 기능 LLM 서버를 중심으로 다양한 AI 기반 기능을 제공한다.

- 투표 생성 및 필터링
- 댓글/투표 통계 분석 및 리포트 생성
- 외부 자원(S3, Athena, 검색 API 등) 연동

이러한 기능은 점차 **기능 단위로 독립화되고**, **LLM이 외부 도구와 상호작용하는 복합 시나리오**가 증가하고 있다.

## 문제
- LLM은 외부 DB 및 S3 접근, HTTP API 호출을 직접 할 수 없음.
- LangChain Tool로 직접 처리하는 방식은 기능이 많아질수록 결합도 증가, 재사용 어려움, 보안 분산 문제, 테스트 & 로깅 어려움 문제가 발생함
- 향후 기능 추가, 확장 및 모듈화 진행 시, LLM의 도구 호출 방식을 표준화하지 않으면 유지보수 부담이 커짐

## 목적
- 우리 서비스에 MCP(Model Context Protocol)를 도입함으로써, 다음을 달성하는 것이 설계 목적이다.

목적 | 내용
-- | --
외부 도구 기능 모듈화 | LLM이 직접 사용하지 못하는 외부 도구를 사용하는 기능을 MCP Server로 분리 → 독립적 배포/테스트/확장 가능
기능 호출의 표준화 | LLM이 외부 도구를 JSON-RPC 기반 MCP 인터페이스로 호출하도록 구조 통일
보안성과 책임 분리 | S3, DB, 외부 API 접근 권한을 LLM이 아닌 MCP 도구에 위임
도구 재사용성 향상 | 동일 MCP Server를 다양한 Agent/서비스에서 호출 가능
LangChain Agent 구성의 단순화 | 도구 내부 구현이 아닌 Tool wrapper 만으로 호출 구성 가능
장기적 확장성과 유지보수성 확보 | 도구 수 증가 및 기능 세분화에도 아키텍처가 흔들리지 않도록 기반 마련

> 핵심 목적
> - LLM 기반 복합 AI 기능을 구조적으로 확장 가능하게 만들기 위함
> - MCP를 통한 도구 호출 표준화
> - 기능별 책임 분리 -> 보안성과 유지보수성을 동시에 확보

# MCP 사용 서비스 구조

![스크린샷 2025-04-23 11 40 23](https://github.com/user-attachments/assets/23ca4715-9e59-4616-8596-d250b57e66d6)

MCP 구조는 **FastAPI 기반 LLM 서버(MCP Client)** 가 각 기능별로 구성된 **MCP Server(도구)** 를 호출하는 구조로 되어 있음.

## 서비스 별 연동한 외부 도구/서비스 목록 및 연동 목적

대상 시스템 | 도구 역할 (MCP Server) | LLM에서 필요 이유
-- | -- | --
S3 Storage | s3://read, s3://write | 사용자 투표/댓글 데이터 접근 및 저장
Athena | athena://query | 투표/댓글 통계 및 분석 결과 추출
RDS / DB Server | db://lookup, db://save | 사용자 메타데이터 조회, 투표 결과 기록
외부 검색 API (Google, Naver 등) | search://keywords, trend://topics | 주제 생성 시 최신 트렌드 기반 주제 추천

## Protocol Request/Response Message Formats
MCP는 JSON-RPC 2.0을 기반으로 하며 MCP Client(FastAPI 서버) → MCP Server(도구)로 요청/응답을 전송

### Request Message Format (JSON-RPC 표준)
#### 요청 예시
```
{
  "jsonrpc": "2.0",
  "method": "google_search",
  "params": {
    "keyWord": "오늘의 날씨",
  },
  "id": "req-1234"
}
```

> - JSON-RPC 프로토콜의 표준 요청 데이터 형식 명세
> - jsonrpc, method, id는 필수 항목이며, params는 도구에서 필요한 경우 필수로 사용해야 한다.

### Response Message Format
#### 정상 응답 예시
```
{
  "jsonrpc": "2.0",
  "result": "검색 결과 : ~~~~",
  "id": "req-1234"
}
```

#### 오류 응답 예시
```
{
  "jsonrpc": "2.0",
  "error": {
    "code": -32601,
    "message": "Method not found",
    "data": {
      "details": "Google Search 도구가 등록되어 있지 않습니다."
    }
  },
  "id": "req-1234"
}
```

- 오류코드 목록

코드 | 설명
-- | --
-32700 | Parse error (JSON 형식 오류)
-32600 | Invalid Request (요청 포맷 자체가 잘못됨)
-32601 | Method not found (없는 도구 호출)
-32602 | Invalid params (파라미터 오류)
-32603 | Internal error (서버 측 예외)

> - JSON-RPC 프로토콜의 표준 응답 데이터 형식 명세
> - jsonrpc, id, results or error는 필수 항목이다. 

# MCP 적용후 기대 이점
### 1. 기능 호출 방식의 표준화 및 일관성 확보
- LangChain에서 직접 함수로 구현한 도구는 호출 방식, 입력 포맷, 예외 처리 로직이 제각각이 될 수 있음
- MCP는 모든 도구를 JSON-RPC 2.0 포맷으로 통일 → method, params, id 구조로 표준화됨
- 결과적으로 LLM Agent가 도구를 호출하는 방식이 완전히 통일되어, Agent 설계와 유지보수가 쉬워짐

### 2. 기능 모듈화와 재사용성 증가
- MCP Server는 하나의 독립 실행 도구로 설계됨 → 하나의 도구를 여러 서비스에서 재사용 가능
- 도구 버전업, 기능 추가 시 LLM 서버를 수정할 필요 없음
- 팀 내 여러 개발자가 도구 단위로 병렬 개발 가능 (역할 분리 명확)

### 3. 독립적 테스트 및 배포 가능
- 기존 LangChain Tool은 LLM과 tightly-coupled되어 있어 테스트에 모델 부팅 필요
- MCP 도구는 완전한 외부 서버로 분리 → 도구 단독 테스트(E2E 가능) 및 CI/CD 배포 자동화 가능
- 장애가 발생해도 LLM 서버는 유지됨
- 개별 도구만 점검 및 재배포 가능

### 4. 외부 리소스 접근 시 보안성 강화
- LLM이 직접 AWS S3나 DB 접속하는 구조는 권한 과다 부여 → 액세스 로그 추적 곤란 등의 문제 발생
- MCP Server가 S3/Athena API 호출을 담당 → IAM 정책을 그 도구에만 최소한으로 부여 가능
- 로그 추적 및 사용량 모니터링도 도구 단위로 정밀하게 가능

### 5. 확장성과 자동화에 최적화된 구조
- 기능이 늘어날수록 LangChain Tool 직접 구현은 점점 어려워짐 → 복잡성 폭발
- MCP는 기능 수와 무관하게 구조 변화 없음 (도구만 더 등록)
- Agent에만 Tool을 매핑하면 자동 확장 가능 → 멀티 Agent 기반 에이전트 시스템 구축에 적합

# 장기적 확장성과 기능 구현에 미치는 영향
### 1. 아키텍처의 모듈화 → 구조적 확장 가능성 극대화
- 기능별 MCP Server 분리 → 각 기능은 독립적으로 배포/스케일링/교체 가능
- 도구 수가 늘어도 LLM 측 구조는 동일 (Tool만 등록하면 끝)
- 각 기능은 팀 내 별도 담당자 or 마이크로서비스로 관리 가능 → 병렬 개발 최적화

### 2. 기능 추가 시 관리 복잡도 기하급수적 증가 → MCP로 제어 가능

방식 | 기능 수 증가 시 복잡도
-- | --
LangChain 내부 함수 직접 구현 | 선형 → 지수적 증가 (도구 수 × Agent 수)
MCP 기반 도구 호출 | 도구 수 증가하더라도 호출 방식 동일 (Tool만 바뀜)

> 장기적으로 기능이 많아질수록 MCP의 구조적 단순함이 빛을 발함

### 3. 기능 재사용 및 API형 도구화 → 시스템 구성 유연성 확보
- 하나의 도구를 여러 Agent, 서비스에서 재사용 가능
- 추후 외부 SaaS 공개 시, MCP 기반 도구만 따로 제공해도 확장 가능
- 도구가 API화되어 코드 중복 제거, 테스트 자동화, 도구화된 도메인 로직의 자산화 가능

### 4. 보안/감사/권한관리 관점에서도 중앙 집중 제어 가능
- 기능이 많아질수록 권한 분산 문제가 발생
- MCP Server가 직접 S3, Athena, 외부 API를 호출하면
    - LLM에는 민감 권한을 부여하지 않아도 됨
    - 각 도구별 Audit log, Rate limit, 인증/인가 정책 독립 운영 가능
> 보안/감사/규모 확장 관점에서도 매우 유리한 설계

### 5. LLM Agent 자동화와 멀티-Agent 아키텍처로 진화 시 적합한 구조
- 향후 다단계 Agent, 추론 기반 Plan-and-Execute 구조 도입 시, → LLM이 다양한 도구를 순차/동시로 호출하게 됨
- 모든 도구가 MCP 기반이라면 Agent 입장에서 호출 방식이 통일되어 있음
- Tool selection → planning → execution → retry → fallback 이 쉬워짐

### 6. 기능 테스트, 릴리즈, 롤백, 장애 대응 시 유리한 구조

항목 | 기존 방식 | MCP 방식
-- | -- | --
기능별 테스트 | LLM과 함께 통합 테스트 | 도구 단독 테스트 가능
기능 장애 대응 | 전체 서비스 영향 | 개별 MCP 도구만 롤백/재배포 가능
새 기능 롤아웃 | Agent + Tool 구현 필요 | MCP 도구 등록 + 연결만 하면 됨

> - 지금은 도구가 3~4개지만, 서비스 확장 과정에서 기능들이 점차 추가되고 성능 향상을 위해 기능 단위로 수정/배포가 이루어져야 한다
> - 그 과정에서 LLM 기반 서비스와 도구들을 모듈화 하고 병렬 개발할 때 표준화를 위해 MCP 적용이 필요하다.

# MCP 적용 시 우려 사항 및 해결 방안
1. 초기 설계 및 구현 복잡도
- 우려사항
    - JSON-RPC 방식, MCP 구조에 대한 러닝 커브 존재

- 해결방안
    - fastmcp 라이브러리를 활용하여 MCP Server 구현 단순화
    - 초기에는 1~2개 핵심 도구만 MCP 방식으로 전환 → 점진적 확장
    - 팀 내 MCP 도입 문서화 진행 (정의, 포맷, 예시 포함)

2. 성능 오버헤드 (Tool 호출 지연)
- 우려사항
    - LangChain Tool 직접 실행보다 MCP 도구 호출은 통신 지연 발생 가능
    - 외부 도구 호출이 HTTP 기반일 경우 네트워크 비용 포함
- 해결방안
    - 가능 시 stdio 기반 도구 실행으로 내부 통신 최적화 (로컬 MCP Server)
    - 비동기 호출 + 결과 캐싱 전략 활용 (예: 검색 결과 캐싱, PDF 재사용)
    - 응답이 느린 MCP 도구는 Task Queue 방식으로 비동기화 처리
    - Tool 레벨에서 Timeout, Retry, Circuit Breaker 도입 고려

3. 장애 시 복원 및 모니터링 이슈
- 우려사항
    - MCP Server가 개별 프로세스로 분리되어 있기 때문에, 각각의 장애 감지 및 복구가 필요
    - 중앙 집중 로깅이 없으면 문제 추적 어려움
- 해결방안
    - 각 MCP Server에 표준 로깅/모니터링 모듈 삽입 (logging, prometheus, sentry 등)
    - MCP 호출 실패 시 LangChain Agent에서 graceful fallback 로직 구현
    - 공통 health-check 엔드포인트 구현 및 통합 모니터링 대시보드 구축