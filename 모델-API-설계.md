# 설계 목적

본 설계는 **AI 기능 서비스 구현을 위한 BE(Backend) Server와의 통신 Interface 정의**를 목적으로 한다.

AI Engineer와 BE Engineer 간의 협업 효율성을 높이기 위해, 아래와 같은 목적을 가진다:

- **서비스의 기능 요구 사항 기반 Interface 정의**
- **BE/AI 병렬 개발이 가능한 구조 확보**
- **API 설계의 명확화 및 구현 지침 제공**

# API 설계
## 통신 방식별 API 설계 비교
### 1. Polling 방식 (클라이언트 주도형)

항목 | 설명
-- | --
특징 | 단방향 요청-응답 방식<br>Client가 주기적으로 상태를 확인
장점 | - 구현이 단순 <br> - 보안 설정이 용이 <br> - 실패 대응이 간편 <br> - 내부망, 프론트엔드 친화적
단점 | - 실시간 반응 어려움 <br> - 트래픽 및 서버 부하 증가 <br> - 비효율적인 네트워크 사용 <br> - 응답 지연 가능성

### ✅ 2. Event-driven 방식 (서버 주도형 - Callback, WebHook)

항목 | 설명
-- | --
특징 | 양방향 통신<br>서버가 클라이언트로 이벤트 발생 시 직접 전송
장점 | - 실시간 반응 가능 <br> - 트래픽 효율적 <br> - 자동 처리 흐름에 적합 <br> - 높은 확장성
단점 | - 구현 복잡도 상승 <br> - 인증/검증 등 보안 이슈 존재 <br> - 오류 대응 로직 필요 (재전송 등) <br> - 테스트 환경 설정 번거로움

### 3. 하이브리드 방식 (혼합형)

항목 | 설명
-- | --
특징 | Callback 방식이 기본, Polling 방식은 예외/장애 대응 백업
장점 | - 실시간성 + 안정성 동시 확보 <br> - 네트워크 자원 효율화 <br> - 장애 대응력 강화
단점 | - 구현 복잡 (2가지 방식 동시 적용) <br> - 개발 및 테스트 비용 증가

> - [정리]
>    - Event-driven 방식으로 선택
>        - 우리 서비스는 AI 기능에 실시간성이 필요하지 않음 -> 비동기 방식으로 개발
>        - 투표 내용 검열 등, 서비스 제공에 논리적인 동기성이 요구되는 경우 서버간 통신 부하를 줄이고 반응성을 확보하기 하기 위해 Event-driven 방식을 선택함.

# 우리 서비스의 AI 기능

## 1. 투표 내용 검열(필터링) 기능
1. 등록될 모든 투표에 적용
2. 내용에 부적합한 내용이 있는지 검토하고, 통과 여부와 부적합인 경우, 부적합 사유 반환

### Sequence Diagram
<img width="863" alt="스크린샷 2025-04-17 14 37 02" src="https://github.com/user-attachments/assets/40a06770-a011-4ef5-8977-461117860f4e" />

> - [개발 계획]
>     - 비동기 처리 필요 -> Queue 기반 검열 문자열 처리(Worker Process)
>     - 검열 중 문제 발생 시 (서버 다운 등) 처리를 위해 검열 데이터 및 이력 저장, Retry 동작.

## 2. 투표 생성 기능
1. 모든 유저에게 제공
2. 흥미로운 투표 주제(문자열) 생성 및 반환 (재미 요소)

### Sequence Diagram
<img width="1006" alt="스크린샷 2025-04-17 14 39 49" src="https://github.com/user-attachments/assets/4ab8fdfe-f953-4fd0-99df-10313a84b36e" />

> - [개발 방안]
>     - 서버가 요청하기 전에 정기적으로 미리 생성해놓기 (”실시간”일 필요 없음)
>     - 최초 생성 하기 전에 조회 요청이 오는 경우, 에러 응답 (404 응답)

## 3. 그룹 내 투표들과 투표의 댓글들의 종합 분석 리포트 생성
1. 그룹 소유자 및 관리자 레벨의 사용자에게 제공
2. 참여율, 투표별 댓글 요약, 전반적인 투표 내용과 여론 요약 리포트 제공

### Sequence Diagram
![스크린샷 2025-04-17 14 43 48](https://github.com/user-attachments/assets/80b066d6-4676-4ddf-95c1-8699776c1533)

> - [개발 방안]
>     - BE Server 가 투표와 댓글을 정리하여 파일로 만들어서 S3에 파일로 저장 (Report Resource 파일)
>     - BE Server가 AI Server에게 리포트 생성 요청
>     - AI Server가 S3에 접근하여 Report Resource 파일을 하나씩 로드하여 순차 처리
>     - Worker Process로 처리하기
>     - 분석 리포트 생성 중 문제 발생 시(서버 다운 등) 처리를 위해 분석 데이터 및 이력 저장, Retry 동작.

## 참고
- AI Service Architecture ([MVP 버전 Link](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94#mvp-%EB%B2%84%EC%A0%84-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EC%84%A4%EA%B3%84-ai-backend-%EA%B4%80%EC%A0%90))

# REST API 명세서
***자세한 REST API 명세는 다음의 Google Sheets 문서를 참조***
- [4조] MOA AI Server REST API ([Google Sheets Link](https://docs.google.com/spreadsheets/d/1qlHVUyJAjZTZ7gXMN3qSSrs1T8huELTr5Qjh4cnPQJw/edit?usp=sharing))
- MVP 버전과 v4(최종버전) API 명세서를 Sheet로 구분하여 작성함.
> V4에서 Report 데이터 생성을 ETL로 처리하고 AI Server에서 특정 시간에 배치처리하여 Backend Server에게 전달하는 방식으로 구현하면 Backend Server가 생성 요청을 별도로 할 필요가 없어서 `POST api/v1/analysis` API 를 삭제함

## API 요청/응답 예시
- 간이 테스트용으로, FastAPI를 이용한 Endpoint 함수 Header와 return Body만 정상동작 기준 예시로 작업함.
- FastAPI에서 기본적으로 제공하는 OpenAPI Swagger UI Document를 활용하여 테스트 진행

### 투표 내용 검열 요청 API (POST /api/v1/moderation)
<img width="951" alt="스크린샷 2025-04-16 15 07 50" src="https://github.com/user-attachments/assets/7e1b8acd-aedd-4d2e-a3d4-ad506cdf48ee" />

### 흥미로운 투표 내용 조회 API (GET /api/v1/ai-votes/newest)
<img width="954" alt="스크린샷 2025-04-16 15 08 09" src="https://github.com/user-attachments/assets/3f007b5c-764e-4ba8-867f-ed09011e65a4" />

### 특정 그룹 Report 생성 요청 API (POST /api/v1/analysis)
<img width="964" alt="스크린샷 2025-04-18 14 05 27" src="https://github.com/user-attachments/assets/8b0360ad-6a3f-4fa3-8721-d11b27bd246a" />
