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
![스크린샷 2025-04-21 14 16 52](https://github.com/user-attachments/assets/daf34f81-21de-4046-81d6-b5535323e11c)

> - [개발 계획]
>     - BE Server가 AI Server에게 검열 요청. AI Server는 요청 수락 응답 (202 Accepted 응답)
>     - AI Server가 작업 완료 후 BE Server에게 검열 결과 전달. BE는 정상 수신 응답 (200 OK 응답)
>     - 비동기 처리 필요 -> Queue 기반 검열 문자열 처리(Worker Process로 분리)
>     - 검열 중 문제 발생 시 (서버 다운 등) 처리를 위해 검열 데이터 및 이력 저장, Retry 동작.

## 2. 투표 생성 기능
1. 모든 유저에게 제공
2. 흥미로운 투표 주제(문자열) 생성 및 반환 (재미 요소)

### Sequence Diagram
![스크린샷 2025-04-21 14 17 02](https://github.com/user-attachments/assets/522289cf-ffee-43bd-8a64-6a473aaf2c1d)

> - [개발 방안]
>     - AI Server가 주기적으로 AI 기반 투표 내용 생성을 배치 작업하여 생성.
>     - 생성된 투표 내용을 BE Server에게 투표 등록 요청. BE Server는 정상 수신 응답 (200 OK 응답)
>     - 실시간으로 생성할 필요 없음. 주기적인 배치작업 수행 (일일 또는 주간 등)

## 3. 그룹 내 투표들과 투표의 댓글들의 종합 분석 리포트 생성
1. 그룹 소유자 및 관리자 레벨의 사용자에게 제공
2. 참여율, 투표별 댓글 요약, 전반적인 투표 내용과 여론 요약 리포트 제공

### Sequence Diagram
![스크린샷 2025-04-21 14 17 27](https://github.com/user-attachments/assets/95abae26-8d4a-47b4-ba1d-2c58e092e03d)

> - [개발 방안]
>     - AI Server가 지난 1주일간의 투표와 댓글을 그룹별로 정리하여 S3에 Data Lake에 저장 (추후 AWS Glue + ELT Pipeline으로 분리 예정)
>     - Data Lake에 있는 데이터를 기반으로 분석 및 리포트 생성 작업 Queue에 등록
>     - 분석 및 리포트 생성 작업 Queue를 기반으로 분석 및 리포트(결과 데이터 + PDF) 생성 작업 진행 (LLM)
>     - AI Server가 BE Server로 리포트 데이터 및 S3 PDF 경로 전달. BE Server가 정상 수신 응답 (200 OK 응답)
>     - BE Server가 수신 받은 리포트 데이터 처리
>     - 분석 리포트 생성 중 문제 발생 시(서버 다운 등) 처리를 위해 분석 데이터 및 이력 저장, Retry 동작.

## 참고
- AI Service Architecture ([MVP 버전 Link](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94#mvp-%EB%B2%84%EC%A0%84-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EC%84%A4%EA%B3%84-ai-backend-%EA%B4%80%EC%A0%90))

# REST API 명세서

## BE Server -> AI Server REST API Endpoints

### 1. 투표 내용 검열 요청
항목 | 설명
-- | --
Method | POST
Path | /api/v1/moderation

#### Request Body
```
{
    "voteContent": "이 문장이 부적절한가?"
}
```

#### Response Body
- Status Code : 202 OK
```
{
    "status": "Accepted",
    "message": "voteContent has been queued",
    "data": null
}
```

- Status Code : 400 Bad Request
```
{
    "status": "Bad Request",
    "message": "voteContent must not be null, empty, or whitespace only.",
    "data": null
}
```

- Status Code : 500 Internal Server Error
```
{
    "status": "Internal Server Error",
    "message": "Moderation queue is full.",
    "data": null
}
```

### 2. AI Server Health Check
항목 | 설명
-- | --
Method | GET
Path | /api/v1/status

#### Request Body
- None

#### Response Body
- Status Code : 200 OK
```
{
    "status": "OK",
    "message": "",
    "data": {
        "aiServerStatus": [
            {
                "name": "AI Server #1",
                "status": "Running",
                "details": [
                    {
                        "moderationStatus": "Running",
                        "voteCreationStatus": "Idle"
                    }
                ]
            }
        ]
    }
}
```
***자세한 REST API 명세는 다음의 Google Sheets 문서를 참조***
- [4조] MOA AI Server REST API ([Google Sheets Link](https://docs.google.com/spreadsheets/d/1qlHVUyJAjZTZ7gXMN3qSSrs1T8huELTr5Qjh4cnPQJw/edit?usp=sharing))
- MVP 버전과 v4(최종버전)의 모듈화 된 Server 별 API 명세서를 Sheet로 구분하여 작성함.

## API 요청/응답 예시
- 간이 테스트용으로, FastAPI를 이용한 Endpoint 함수 Header와 return Body만 정상동작 기준 예시로 작업함.
- FastAPI에서 기본적으로 제공하는 OpenAPI Swagger UI Document를 활용하여 테스트 진행

### 투표 내용 검열 요청 API (POST /api/v1/moderation)
<img width="951" alt="스크린샷 2025-04-16 15 07 50" src="https://github.com/user-attachments/assets/7e1b8acd-aedd-4d2e-a3d4-ad506cdf48ee" />

### AI Server 상태 조회 API (GET /api/v1/status)
<img width="961" alt="스크린샷 2025-04-21 15 11 46" src="https://github.com/user-attachments/assets/dee7e305-55e2-4c75-bb7c-34d5d857e3dd" />
