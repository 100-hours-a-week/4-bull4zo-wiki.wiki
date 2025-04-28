# 🔖 투표 도메인

# **1. 배경**

### 1.1. 프로젝트 목표

> 사용자가 그룹 내에 다양한 투표를 생성하고 참여할 수 있도록 지원합니다.
MOA 서비스의 핵심 기능으로, 사용자 간 상호작용과 커뮤니티 활성화를 유도하는 것을 목표로 합니다.
> 

### 1.2. 문제 정의

> MOA 서비스는 그룹 단위 커뮤니티를 기반으로 운영되기 때문에, 투표 생성, 참여, 결과 집계 기능이 필수적입니다.
그룹 소속 사용자만 볼 수 있는 비공개 투표, 전체 공개로 설정된 투표를 구분하여 조회 및 관리할 수 있어야 하며,
항목별 투표수 집계, 기한 관리, 익명성 보장, 부적절한 투표 검열 기능 등 다양한 요구사항을 만족해야 합니다.
그룹 소유자나 관리자가 생성한 투표는 일반 사용자가 생성한 투표보다 우선 정렬되어 노출됩니다.
비회원 사용자도 서비스를 체험할 수 있도록, 전체 공개 투표를 조회할 수 있어야 합니다.
> 

---

# **2. 설계 및 기술 자료**

### 2.1. 데이터베이스 스키마 (ERD)

[4-bull4zo-erd](https://www.erdcloud.com/d/EHJzNzhpdWEMqAcsT)

### 2.2. 주요 테이블

- `Vote` : 투표 기본 정보 (투표 ID, 내용, 그룹, 상태 등)
- `VoteOption` : 투표 항목 정보 (항목 ID, 투표 ID, 텍스트, 번호 등)
- `VoteResponse` : 투표 응답 기록 (응답 ID, 투표 ID, 사용자 ID, 선택한 항목 번호, 응답 시각 등)
- `VoteResult` : 투표 결과 집계 (투표 ID, 항목별 투표 수, 최종 집계 시각 등)
- `VoteModerationLog` : 투표 검열 기록 (로그 ID, 투표 ID, 결과, 사유, 조치 시각 등)

### 2.3. DDL

```sql
-- Vote (투표)
CREATE TABLE vote (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '투표 ID',
    user_id BIGINT NOT NULL COMMENT '투표 등록자 ID',
    group_id BIGINT NOT NULL COMMENT '투표 소속 그룹 ID',
    content VARCHAR(500) NOT NULL COMMENT '투표 내용',
    image_url VARCHAR(500) NULL COMMENT '이미지 URL (S3 객체 URL)',
    closed_at DATETIME NOT NULL COMMENT '마감 시각(투표 기한)',
    vote_status VARCHAR(20) NOT NULL DEFAULT 'PENDING' COMMENT '투표 상태 (ENUM: PENDING, REJECTED, OPEN, CLOSED)',
    review_reason VARCHAR(20) NOT NULL DEFAULT 'NONE' COMMENT '검열 사유 (ENUM: NONE, SPAM, ABUSE 등)',
    admin_vote TINYINT(1) NOT NULL DEFAULT 0 COMMENT '0: 일반 멤버 투표, 1: 그룹 소유자/관리자가 생성한 투표',
    vote_type VARCHAR(20) NOT NULL COMMENT '투표 성격 (ENUM: USER, AI, EVENT)',
    last_anonymous_number INT NOT NULL DEFAULT 0 COMMENT '마지막 익명 번호',
    created_at DATETIME NOT NULL COMMENT '등록 시각',
    updated_at DATETIME NOT NULL COMMENT '수정 시각',
    deleted_at DATETIME NULL COMMENT '삭제 시각',
    PRIMARY KEY (id)
);

-- VoteOption (투표 항목)
CREATE TABLE vote_option (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '항목 ID',
    vote_id BIGINT NOT NULL COMMENT '투표 ID',
    option_number INT NOT NULL COMMENT '항목 순서 번호',
    content VARCHAR(50) NULL COMMENT '항목 텍스트',
    PRIMARY KEY (id),
    UNIQUE KEY uq_vote_option (vote_id, option_number),
    FOREIGN KEY (vote_id) REFERENCES vote(id)
);

-- VoteResponse (투표 응답)
CREATE TABLE vote_response (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '응답 ID',
    user_id BIGINT NOT NULL COMMENT '응답한 사용자 ID',
    vote_id BIGINT NOT NULL COMMENT '응답한 투표 ID',
    option_number INT NOT NULL COMMENT '선택한 항목 번호',
    voted_at DATETIME NOT NULL COMMENT '응답 시각',
    PRIMARY KEY (id),
    UNIQUE KEY uq_vote_user (vote_id, user_id),
    FOREIGN KEY (vote_id) REFERENCES vote(id),
    FOREIGN KEY (user_id) REFERENCES user(id)
);

-- VoteResult (투표 결과 집계)
CREATE TABLE vote_result (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '결과 ID',
    vote_id BIGINT NOT NULL COMMENT '투표 ID',
    option_number INT NOT NULL COMMENT '항목 번호',
    count INT NOT NULL COMMENT '응답 수',
    ratio DECIMAL(5,4) NOT NULL COMMENT '응답 비율 (0.0000 ~ 1.0000)',
    updated_at DATETIME NOT NULL COMMENT '집계 업데이트 시각',
    PRIMARY KEY (id),
    UNIQUE KEY uq_vote_option_result (vote_id, option_number),
    FOREIGN KEY (vote_id) REFERENCES vote(id)
);

-- VoteModerationLog (투표 검열 기록)
CREATE TABLE vote_moderation_log (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '검열 기록 ID',
    vote_id BIGINT NOT NULL COMMENT '투표 ID',
    review_result VARCHAR(20) NOT NULL COMMENT '검열 결과 (ENUM: REJECTED, APPROVED)',
    review_reason VARCHAR(20) NOT NULL COMMENT '검열 사유 (ENUM: NONE, SPAM, ABUSE 등)',
    ai_version VARCHAR(50) NULL COMMENT 'AI 검열 모델 버전 (자동 검열인 경우)',
    created_at DATETIME NOT NULL COMMENT '검열 완료 시각',
    PRIMARY KEY (id),
    FOREIGN KEY (vote_id) REFERENCES vote(id)
);
```

### 2.4. 클래스 다이어그램

```mermaid
classDiagram
    class Vote {
        +Long id
        +Long userId
        +Long groupId
        +String content
        +String imageUrl
        +LocalDateTime closedAt
        +VoteStatus voteStatus
        +ReviewReason reviewReason
        +Boolean adminVote
        +VoteType voteType
        +Integer lastAnonymousNumber
        +LocalDateTime createdAt
        +LocalDateTime updatedAt
        +LocalDateTime deletedAt
    }

    class VoteOption {
        +Long id
        +Long voteId
        +Integer optionNumber
        +String content
    }

    class VoteResponse {
        +Long id
        +Long userId
        +Long voteId
        +Integer optionNumber
        +LocalDateTime votedAt
    }

    class VoteResult {
        +Long id
        +Long voteId
        +Integer optionNumber
        +Integer count
        +Decimal ratio
        +LocalDateTime updatedAt
    }

    class VoteModerationLog {
        +Long id
        +Long voteId
        +ReviewResult reviewResult
        +ReviewReason reviewReason
        +String aiVersion
        +LocalDateTime createdAt
    }

    class VoteStatus {
        <<enum>>
        PENDING
        REJECTED
        OPEN
        CLOSED
    }

    class ReviewReason {
        <<enum>>
        NONE
        SPAM
        ABUSE
    }

    class ReviewResult {
        <<enum>>
        REJECTED
        APPROVED
    }

    class VoteType {
        <<enum>>
        USER
        AI
        EVENT
    }

    Vote "1" -- "2" VoteOption : has
    Vote "1" -- "*" VoteResponse : has
    Vote "1" -- "*" VoteResult : has
    Vote "1" -- "*" VoteModerationLog : has
    User "1" -- "*" Vote : creates
    User "1" -- "*" VoteResponse : responds
```

---

# 3. 고려사항

### 3.1. **목표가 아닌 것**

1. 투표 항목은 2개로 고정합니다. (항목 추가, 삭제, 수정 기능은 제공하지 않습니다.)
    1. VoteOption 테이블은 향후 다항목 투표 확장을 위한 구조로 설계되어 있습니다.
    현재 문서에서는 2개 항목 고정을 전제로 기능을 설계하며, VoteOption의 추가적 기능은 고려하지 않습니다.
2. 투표에 댓글 기능은 본 문서 범위에 포함하지 않습니다. (댓글 기능은 별도 Comment 도메인에서 관리합니다.)
3. 투표 결과를 비공개로 설정하는 기능은 고려하지 않습니다. 모든 투표는 `OPEN` 상태로 전환된 이후, 결과가 실시간으로 공개됩니다.
4. 투표 종료(closed_at 경과) 후, 별도의 백그라운드 작업(배치 또는 스케줄러 등)을 통해 VoteResult 테이블에 최종 집계 결과를 저장합니다.
본 문서에서는 VoteResult 업데이트 방식에 대한 상세 로직은 다루지 않습니다.
5. AI 기반 투표 검열 기능은 **v2**에서 도입 예정입니다.
    1. 사용자가 투표 등록 시, Vote 테이블에 `PENDING` 상태로 저장합니다.
    2. 등록자는 ‘내가 만든 투표 목록’에서만 투표를 확인할 수 있으며, 다른 사용자에게는 노출되지 않습니다.
    3. 서버는 AI 서버로 투표 검열 요청을 보내고, callback 방식으로 검열 결과를 수신하여 Vote 테이블과 VoteModerationLog 테이블을 업데이트합니다.
    4. 서버-클라이언트 간 실시간 알림(SSE, WebSocket 등)은 사용하지 않습니다.
6. 본 문서는 **v1 기준**으로 작성하며, AI 기반 검열 과정을 포함하지 않습니다.
모든 투표는 생성 즉시 `OPEN` 상태로 저장되며, 전체 사용자에게 공개됩니다.

### 3.2. 이미지 처리

이미지 처리와 관련된 내용은 [[📤 업로드 도메인 문서](%E1%84%8B%E1%85%A5%E1%86%B8%E1%84%85%E1%85%A9%E1%84%83%E1%85%B3%20%E1%84%83%E1%85%A9%E1%84%86%E1%85%A6%E1%84%8B%E1%85%B5%E1%86%AB%201e2f8dcb0cd38054a2eeeba3e484ac05.md)]를 참고합니다. 

---

# 4. API

[API 명세서](../MOA%20-%20bull4zo%201d5f8dcb0cd3807b84cad6ac27b146d6/Fullstack%201d5f8dcb0cd380f398dad468d511ad44/API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%201d7f8dcb0cd380ba9938fd84719ba2a2.md) 

<img width="933" alt="image" src="https://github.com/user-attachments/assets/ab4978c3-5458-4ad1-80c1-64cb0834e01f" />

## 🔸 공통 인증 처리

> 인증이 필요한 API 요청은 다음 과정을 선행합니다.
> 

### 처리 로직

1. Access Token 추출 및 검증
    1. Authorization 헤더에서 access_token을 추출합니다.
        1. 토큰이 없는 경우, 401 Unauthorized(message: NO_TOKEN)를 반환합니다. 
    2. access_token의 서명(Signature) 및 만료(exp) 클레임을 검증합니다.
        1. 서명 검증 실패, 포맷 오류 발생 시 401 Unauthorized(message: INVALID_TOKEN)를 반환합니다.
        2. 토큰 만료 시 401 Unauthorized(message: TOKEN_EXPIRED)를 반환합니다.
2. 사용자(User) 조회 및 상태 확인
    1. access_token의 payload에서 userId(sub 클레임 또는 별도 지정 클레임)를 추출합니다.
    2. userId를 기준으로 사용자(User)를 조회합니다.
        1. 사용자가 존재하지 않는 경우, 401 Unauthorized(message: USER_NOT_FOUND)를 반환합니다.
    3. 탈퇴 사용자인지 확인하기 위해, 조회한 사용자의 user_status를 검증합니다. 
        1. user_status가 ‘WITHDRAWN’인 경우, 401 Unauthorized(message: USER_WITHDRAWN)를 반환합니다. (회원 자격이 소멸된 경우이므로, 인가(authorization) 실패(403 Forbidden)가 아닌 인증 실패로 처리합니다.)
3. 검증 성공 시
    1. 요청 핸들러에게 인증된 사용자(User) 객체를 전달합니다.
    2. 이후 비즈니스 로직은 인증된 사용자 컨텍스트를 기반으로 처리합니다.

### 인증 에러 구분

| 상태 코드 | message  | 설명 |
| --- | --- | --- |
| `401` Unauthorized | NO_TOKEN /<br/> INVALID_TOKEN /<br/> TOKEN_EXPIRED /<br/> USER_NOT_FOUND /<br/> USER_WITHDRAWN | 토큰 없음 /<br/> 잘못된 토큰 /<br/> 토큰 만료 /<br/> 토큰 userId로 유저 찾을 수 없음 /<br/> 탈퇴한 유저  |

### **인증 실패 vs 인가 실패**

- 본 문서에서 다루는 모든 오류(401)는 인증(authentication) 실패입니다.
- 인증은 완료됐으나 권한이 부족한 경우는 별도로 403 Forbidden으로 처리합니다.

## 🔹 투표 등록

### **API 명세**

| 요청 | `POST /api/v1/votes` |
| --- | --- |
| 권한 | 인증된 사용자 |
| 설명 | 사용자가 새로운 투표를 등록합니다. |

| 상태 코드 | message  | 설명 |
| --- | --- | --- |
| `201` Created | SUCCESS | 투표 등록 성공 |
| `400` Bad Request | INVALID_CONTENT / INVALID_URL / INVALID_TIME | 투표 본문 유효성 검사 실패 / 첨부 이미지 URL 포맷 오류 / 종료 시각이 과거인 경우 |
| `401` Unauthorized | NO_TOKEN / INVALID_TOKEN / TOKEN_EXPIRED / USER_NOT_FOUND / USER_WITHDRAWN | 토큰 없음 / 잘못된 토큰 / 토큰 만료 / 토큰 userId로 유저 찾을 수 없음 / 탈퇴한 유저 |
| `403` Forbidden | NOT_GROUP_MEMBER | 그룹에 소속되지 않은 유저의 요청 |
| `404` Not Found | GROUP_NOT_FOUND | 그룹 ID에 해당하는 그룹이 없음 |
| `500` Internal Server Error | UNEXPECTED_ERROR | 서버 내부 오류 |

### 처리 로직

1. 공통 인증 처리 수행
    1. [🔸 공통 인증 처리]를 거칩니다.
    2. 인증 실패 시 401 Unauthorized를 반환합니다.
2. 요청 데이터 유효성 검증
    1. content는 2자 이상 255자 이하여야 합니다.
    2. imageUrl이 전달된 경우, 업로드 도메인 규칙을 참고하여 file-url 포맷을 검증합니다.
    3. closedAt은 현재 시간보다 미래여야 합니다.
    4. 유효성 실패 시 400 Bad Request를 반환합니다.
3. 그룹 존재 및 가입 여부 검증
    1. groupId에 해당하는 그룹이 존재하는지 확인합니다. (없으면 404 GROUP_NOT_FOUND)
    2. 사용자가 그룹에 소속되어 있는지 확인합니다. (소속되어 있지 않으면 403 NOT_GROUP_MEMBER)
4. 투표 생성
    1. Vote 테이블에 투표를 생성합니다.
        1. 초기 상태는 OPEN입니다. (v1 기준, AI 검열 미적용)
        2. last_anonymous_number는 0으로 초기화합니다.
    2. 투표 생성은 트랜잭션으로 처리하며, 중간 실패 시 롤백합니다.
5. 이미지 처리
    1. imageUrl이 temp 경로인 경우, 업로드 도메인 정책에 따라 temp 폴더에서 정식 경로(/vote)로 파일을 이동합니다.
    2. 이동 후, Vote 테이블의 imageUrl 컬럼을 이동된 경로로 업데이트합니다.
    3. 자세한 파일 이동 정책은 [[업로드 도메인 문서](%E1%84%8B%E1%85%A5%E1%86%B8%E1%84%85%E1%85%A9%E1%84%83%E1%85%B3%20%E1%84%83%E1%85%A9%E1%84%86%E1%85%A6%E1%84%8B%E1%85%B5%E1%86%AB%201e2f8dcb0cd38054a2eeeba3e484ac05.md)]를 참고합니다.
6. 응답
    1. 생성된 voteId를 포함하여 201 Created로 응답합니다.

### 주의사항

1. 투표 등록, 이미지 이동, URL 업데이트는 **하나의 트랜잭션**으로 처리합니다. 중간 실패 시 전체 롤백합니다.
2. 모든 투표는 **OPEN 상태**로 저장합니다. (v1 기준, AI 검열 없음)
3. 요청된 imageUrl은 반드시 **temp 경로**여야 하며, 이동 후 정식 경로로 업데이트합니다.

## 🔹 투표 수정 `v2`

## 🔹 투표 삭제 `v2`

## 🔹 투표 내용 조회

### **API 명세**

| 요청 | `GET /api/v1/votes/{voteId}` |
| --- | --- |
| 권한 | 인증된 사용자 |
| 설명 | 특정 투표의 내용을 조회합니다. |

| 상태 코드 | message  | 설명 |
| --- | --- | --- |
| `200` Ok | SUCCESS | 조회 성공 |
| `401` Unauthorized | NO_TOKEN / INVALID_TOKEN / TOKEN_EXPIRED / USER_NOT_FOUND / USER_WITHDRAWN | 토큰 없음 / 잘못된 토큰 / 토큰 만료 / 토큰 userId로 유저 찾을 수 없음 / 탈퇴한 유저 |
| `403` Forbidden | FORBIDDEN | 투표를 조회할 권한이 없음 (참여한 투표가 아니면서 top 투표가 아님, top 투표인 경우 그룹의 멤버가 아님) |
| `404` Not Found | VOTE_NOT_FOUND | 해당 ID의 투표가 없음 |
| `500` Internal Server Error | UNEXPECTED_ERROR | 서버 내부 오류 |

### 처리 로직

1. 공통 인증 처리
    1. [🔸 공통 인증 처리]를 거칩니다.
    2. 인증 실패 시 401 Unauthorized를 반환합니다.
2. 투표 조회
    1. voteId에 해당하는 투표가 존재하는지 조회합니다.
    2. 존재하지 않으면 404 Not Found(VOTE_NOT_FOUND)를 반환합니다.
3. 접근 권한 검증
    1. 투표가 속한 그룹의 멤버가 아닌 경우 403 Forbidden을 반환합니다.
    2. 전체 공개 투표(groupId = 1)인 경우 예외로 허용합니다. 
4. 응답 데이터 구성
    1. 조회된 투표 정보(voteId, groupId, 작성자 닉네임, 내용, 이미지 URL, 시작/종료 시각)를 포함하여 200 OK를 반환합니다.

### **주의사항**

1. 투표가 삭제되었거나(closed_at 경과 X, soft delete 대상이 아님) 비공개 그룹에 소속되지 않은 경우, 403 Forbidden을 반환합니다.
2. voteId는 Path Variable로 받으며, 유효성 검증 실패 시 (숫자가 아닌 경우 등) 400 Bad Request를 반환할 수 있습니다.
3. 민감정보는 반환하지 않습니다. (예: 작성자 email, 유저 ID 등은 포함하지 않음)
4. 응답 결과는 Cache-Control: no-store 헤더를 설정하여 캐싱을 방지할 수 있습니다.

## 🔹 투표 결과 조회

### **API 명세**

| 요청 | `GET /api/v1/votes/{voteId}/result` |
| --- | --- |
| 권한 | 인증된 사용자 |
| 설명 | 특정 투표의 항목별 결과와 사용자의 응답 정보를 조회합니다. |

| 상태 코드 | message  | 설명 |
| --- | --- | --- |
| `200` Ok | SUCCESS | 조회 성공 |
| `401` Unauthorized | NO_TOKEN / INVALID_TOKEN / TOKEN_EXPIRED / USER_NOT_FOUND / USER_WITHDRAWN | 토큰 없음 / 잘못된 토큰 / 토큰 만료 / 토큰 userId로 유저 찾을 수 없음 / 탈퇴한 유저 |
| `403` Forbidden | FORBIDDEN | 투표를 조회할 권한이 없음 (참여한 투표가 아니면서 top 투표가 아님, top 투표인 경우 그룹의 멤버가 아님) |
| `404` Not Found | VOTE_NOT_FOUND | 해당 ID의 투표가 없음 |
| `500` Internal Server Error | UNEXPECTED_ERROR | 서버 내부 오류 |

### 처리 로직

1. 공통 인증 처리
    1. [🔸 공통 인증 처리]를 거칩니다.
    2. 인증 실패 시 401 Unauthorized를 반환합니다.
2. 투표 조회
    1. voteId에 해당하는 투표가 존재하는지 조회합니다.
    2. 존재하지 않으면 404 Not Found(VOTE_NOT_FOUND)를 반환합니다.
3. 접근 권한 검증
    1. 기본적으로 투표가 속한 그룹에 속한 사용자만 투표를 조회할 수 있습니다.
    2. 단, 아래 경우에는 예외적으로 조회를 허용합니다.
        1. 전체 공개 투표인 경우 (groupId = 1)
        2. 종료된 투표 중 top3에 선정된 투표인 경우 
    3. 예외에 해당하지 않고 그룹 멤버도 아닌 경우 403 Forbidden을 반환합니다.
4. 투표 종료 여부 판단
    1. 투표 종료 시각(closedAt)과 현재 시각을 비교합니다.
    2. 종료된 투표이면 VoteResult 테이블에서 결과를 조회합니다.
    3. 종료되지 않았거나 VoteResult가 없는 경우, VoteResponse 테이블을 기준으로 실시간 집계합니다.
5. 사용자 응답 조회 및 결과 구성
    1. VoteResponse 테이블에서 사용자(userId)가 선택한 optionNumber를 조회합니다. (없으면 null)
    2. 전체 응답 수(totalCount)를 계산하고, 각 항목별 투표 수(count)와 비율(ratio, 0~100%)를 계산합니다.
6. 응답
    1. voteId, userResponse, totalCount, results를 포함하여 200 OK로 응답합니다.

### 주의사항

1. 전체 공개 투표(groupId=1) 또는 top3 투표로 선정된 경우는 그룹 가입 여부와 관계없이 결과 조회를 허용합니다.
2. 진행 중인 투표는 VoteResponse 테이블을 기준으로 실시간 집계합니다. 
    1. 이 경우 **eventual consistency**를 허용합니다. (동시 응답 저장 중 약간의 지연이 발생할 수 있음)
3. 종료된 투표는 VoteResult 테이블을 기준으로 집계합니다. (단, 결과가 없으면 실시간 집계로 대체) 
4. 향후 진행 중인 투표 실시간 집계를 **Redis 캐시 기반**으로 개선할 수 있습니다. 
5. **웹소켓**(SSE, WebSocket) 기반 실시간 결과 반영은 추가 개선사항으로 고려합니다.

## 🔹 투표 참여

### **API 명세**

| 요청 | `POST /api/v1/votes/{voteId}/submit` |
| --- | --- |
| 권한 | 인증된 사용자 |
| 설명 | 사용자가 특정 투표에 참여합니다. |

| 상태 코드 | message  | 설명 |
| --- | --- | --- |
| `200` Ok | SUCCESS | 투표 참여 성공 |
| `400` Bad Request | INVALID_OPTION | 유효하지 않은 항목 번호 (0, 1, 2 외 입력) |
| `401` Unauthorized | NO_TOKEN / INVALID_TOKEN / TOKEN_EXPIRED / USER_NOT_FOUND / USER_WITHDRAWN | 토큰 없음 / 잘못된 토큰 / 토큰 만료 / 토큰 userId로 유저 찾을 수 없음 / 탈퇴한 유저 |
| `403` Forbidden | NOT_GROUP_MEMBER / VOTE_NOT_OPENED | 그룹 소속이 아님 /투표가 아직 공개되지 않음 |
| `404` Not Found | VOTE_NOT_FOUND | 해당 ID의 투표가 없음 |
| `409` Conflict | ALREADY_VOTED | 이미 참여한 투표 |
| `500` Internal Server Error | UNEXPECTED_ERROR | 서버 내부 오류 |

### 처리 로직

1. 공통 인증 처리
    1. [🔸 공통 인증 처리]를 거칩니다.
    2. 인증 실패 시 401 Unauthorized를 반환합니다.
2. 투표 조회
    1. voteId에 해당하는 투표가 존재하는지 조회합니다.
    2. 존재하지 않으면 404 Not Found(VOTE_NOT_FOUND)를 반환합니다.
3. 투표 상태 및 그룹 권한 검증
    1. 투표 상태가 OPEN이 아닌 경우 403 Forbidden(VOTE_NOT_OPENED)을 반환합니다. (PENDING, REJECTED 상태에서는 참여 불가)
    2. 비공개 그룹 투표의 경우, 그룹에 소속되지 않은 사용자는 403 Forbidden(NOT_GROUP_MEMBER)을 반환합니다.
4. 유저 중복 투표 여부 확인
    1. VoteResponse 테이블에서 (voteId, userId)로 중복 투표 여부를 조회합니다.
    2. 이미 응답이 존재하면 409 Conflict(ALREADY_VOTED)를 반환합니다.
5. 요청 데이터(userResponse) 검증
    1. userResponse 값이 0, 1, 2 외의 값이면 400 Bad Request(INVALID_OPTION)를 반환합니다.
6. 투표 응답 저장
    1. VoteResponse 테이블에 사용자 응답을 저장합니다.
7. 응답
    1. 성공적으로 저장되면 200 OK를 반환합니다.

### 주의사항

1. 투표 상태가 OPEN이 아니면 참여할 수 없습니다.
    1. PENDING(검열 중), REJECTED(검열 거부) 상태 투표는 참여 불가.
2. 사용자 응답은 하나만 허용합니다. 중복 투표는 허용하지 않습니다.
3. userResponse 값은 반드시 0(기권), 1(Yes), 2(No) 중 하나여야 합니다.
4. VoteResponse 생성은 중복 투표를 막기 위해 (vote_id, user_id) 유니크 제약 조건을 설정하고, insert 시도 후 유니크 위반 예외를 통해 중복 여부를 판별합니다. 이 과정은 하나의 트랜잭션으로 처리되며, 중복 검증과 저장이 원자적으로 보장됩니다.

## 🔹 진행 중인 카드 조회

### **API 명세**

| 요청 | `GET /api/v1/votes` |
| --- | --- |
| 권한 | 로그인한 사용자 또는 비회원(토큰 선택) |
| 설명 | 사용자가 참여할 수 있는 진행 중(OPEN 상태) 투표 목록을 조회합니다. |
- 요청 파라미터

| 파라미터 | 설명  | 필수 |
| --- | --- | --- |
| groupId | 조회할 그룹 ID  | 선택 (기본: 전체 그룹) |
| cursor | 커서 값 (’closedAt_createdAt’ 조합) | 선택 |
| size | 한 페이지에 가져올 개수 | 선택 (기본: 10) |

| 상태 코드 | message  | 설명 |
| --- | --- | --- |
| `200` Ok | SUCCESS | 요청이 정상적으로 처리됨 (더 이상 조회할 페이지가 없을 때도 200 응답) |
| `400` Bad Request | INVALID_CURSOR_FORMAT | 커서 형식이 잘못됨 |
| `401` Unauthorized | NO_TOKEN / INVALID_TOKEN / TOKEN_EXPIRED / USER_NOT_FOUND / USER_WITHDRAWN | 토큰 없음 / 잘못된 토큰 / 토큰 만료 / 토큰 userId로 유저 찾을 수 없음 / 탈퇴한 유저 |
| `403` Forbidden | FORBIDDEN | 해당 그룹의 투표에 참여할 권한 없음  |
| `404` Not Found | GROUP_NOT_FOUND /
INVALID_CURSOR | 전달된 그룹 ID에 해당하는 그룹이 존재하지 않음 /
커서 기준 투표가 존재하지 않음 (이미 종료된 투표 (closed_at < now)) |
| `500` Internal Server Error | UNEXPECTED_ERROR | 서버 내부 오류 |

### 처리 로직

1. 토큰 처리
    1. 토큰이 있는 경우 [🔸 공통 인증 처리]를 거칩니다. 
        1. 인증 실패 시 401 Unauthorized를 반환합니다.
    2. 토큰이 없는 경우 비회원으로 간주하고 계속 진행합니다.
        1. 쿼리 스트링에서 groupId = 1, size = 3인지 확인합니다. 아닐 경우, 400 Bad Request를 반환합니다. 
2. 진행 중인 투표 조회
    1. 투표 상태가 OPEN이며, 현재 시각이 closedAt 이후가 아닌 투표를 조회합니다.
    2. groupId가 1인 경우(전체 공개 투표)는 비회원도 조회할 수 있습니다.
    3. 로그인한 사용자는 자신이 속한 그룹의 투표도 함께 조회할 수 있습니다.
    4. 아래 우선순위에 따라 정렬하며, 하나의 쿼리로 통합 조회합니다. 
        1. adminVote=1 (그룹 소유자/관리자 투표)
        2. adminVote=0 (일반 사용자 투표)
        3. 등록 시각(createdAt) 내림차순
    
    ```sql
    SELECT ...
    FROM vote
    WHERE group_id = :groupId
      AND vote_status = 'OPEN'
      AND closed_at > now()
    ORDER BY admin_vote DESC, created_at DESC
    LIMIT :size OFFSET :offset
    ```
    
3. 응답 데이터 구성
    1. 조회한 투표 리스트를 필요한 필드(voteId, groupId, 작성자 닉네임, content, imageUrl, createdAt, closedAt)로 구성합니다.
4. 응답
    1. 조회 결과를 포함하여 200 OK로 응답합니다.
    2. 결과가 없으면 빈 배열([])로 반환합니다.

### 주의사항

1. 토큰이 없는 경우, groupId=1(공개 그룹) && size=3 요청만 허용합니다. 이 외 요청은 400 Bad Request(INVALID_REQUEST)로 차단합니다.
2. 로그인 사용자는 전체 공개 + 자신이 소속된 그룹 투표를 모두 조회할 수 있습니다.
3. 진행 중인 투표는 반드시 OPEN 상태 && 종료되지 않은 투표(closedAt > now)만 조회합니다.
4. 그룹 소유자나 관리자가 생성한 투표는 일반 사용자가 생성한 투표보다 우선 정렬되어 노출됩니다.
5. voteStatus, closedAt, adminVote에 대해 복합 인덱스를 설정하여 조회 성능을 최적화합니다. 
    
    ```sql
    CREATE INDEX idx_vote_status_closed_at_admin_vote ON vote (vote_status, closed_at, admin_vote)
    ```
    
6. 비회원 요청 제한 로직은 반드시 인증 검증 이후(공통 인증 실패 후)에만 수행해야 합니다. 이를 통해 토큰이 있는 경우 비회원 체크 로직이 동작하지 않도록 합니다. 

## 🔹 내가 만든 투표 목록 조회

### **API 명세**

| 요청 | `GET /api/v1/votes/mine` |
| --- | --- |
| 권한 | 인증된 사용자 |
| 설명 | 로그인한 사용자가 작성한 투표 목록을 최신순으로 조회합니다. |
- 요청 파라미터

| 파라미터 | 설명  | 필수 |
| --- | --- | --- |
| groupId | 조회할 그룹 ID  | 선택 (기본: 전체 그룹) |
| cursor | 커서 값 (’createdAt_voteId’ 조합) | 선택 |
| size | 한 페이지에 가져올 개수  | 선택 (기본: 10) |

| 상태 코드 | message  | 설명 |
| --- | --- | --- |
| `200` Ok | SUCCESS | 요청이 정상적으로 처리됨 (더 이상 조회할 페이지가 없을 때도 200 응답) |
| `400` Bad Request | INVALID_CURSOR_FORMAT | 커서 형식이 잘못됨 |
| `401` Unauthorized | NO_TOKEN / INVALID_TOKEN / TOKEN_EXPIRED / USER_NOT_FOUND / USER_WITHDRAWN | 토큰 없음 / 잘못된 토큰 / 토큰 만료 / 토큰 userId로 유저 찾을 수 없음 / 탈퇴한 유저 |
| `403` Forbidden | FORBIDDEN | 커서에 포함된 voteId가 존재하지만, 해당 유저가 작성한 투표가 아님 (권한 없음) |
| `404` Not Found | GROUP_NOT_FOUND /
VOTE_NOT_FOUND | 전달된 그룹 ID에 해당하는 그룹이 존재하지 않음 /
커서에 포함된 voteId에 해당하는 투표가 존재하지 않음 |
| `500` Internal Server Error | UNEXPECTED_ERROR | 서버 내부 오류 |

### 처리 로직

1. 공통 인증 처리
    1. [🔸 공통 인증 처리]를 거칩니다.
    2. 인증 실패 시 401 Unauthorized를 반환합니다.
2. 요청 파라미터 검증
    1. size가 없는 경우 기본값(10)을 사용합니다.
    2. cursor가 전달된 경우, 형식(createdAt_voteId) 검증을 수행합니다.
        1. 올바른 형식이 아니면 400 Bad Request(INVALID_CURSOR_FORMAT)를 반환합니다.
3. 그룹 존재 여부 검증
    1. groupId가 전달된 경우, 해당 그룹이 존재하는지 검증합니다.
        1. 존재하지 않으면 404 Not Found(GROUP_NOT_FOUND)를 반환합니다.
4. 내가 만든 투표 목록 조회
    1. userId로 작성한 투표를 조회합니다.
    2. groupId가 있는 경우, 해당 그룹에 속한 투표만 필터링합니다.
    3. 커서가 있는 경우, (createdAt, voteId) 기준으로 최신순 페이징합니다.
    4. 정렬 기준: createdAt DESC, voteId DESC
5. 결과 데이터 구성
    1. voteId, groupId, content, voteStatus, reviewReason, createdAt, closedAt을 포함합니다.
    2. voteStatus가 OPEN 또는 CLOSED인 경우만 결과(results)를 포함합니다. (PENDING, REJECTED면 null)
6. 응답
    1. 조회 결과와 nextCursor, hasNext, size를 포함하여 200 OK로 응답합니다.
    2. 결과가 없으면 votes 리스트는 빈 배열로 반환합니다.

### 주의사항

- 커서 페이징은 (createdAt DESC, voteId DESC) 복합 정렬로 구현하고, 커서 비교는 createdAt과 voteId를 함께 사용해야 합니다.
- 진행 중 투표는 실시간 집계, 종료된 투표는 VoteResult를 사용해 결과를 조회합니다.
- 조회 성능을 위해 covering index를 설계하고, 필요한 칼럼만 조회합니다.
    
    ```sql
    CREATE INDEX idx_vote_user_created_vote ON vote (user_id, created_at DESC, id DESC);
    ```
    

## 🔹 내가 참여한 투표 목록 조회

### **API 명세**

| 요청 | `GET /api/v1/votes/submit` |
| --- | --- |
| 권한 | 인증된 사용자 |
| 설명 | 사용자가 참여한(응답한) 투표 목록을 조회합니다. |
- 요청 파라미터

| 파라미터 | 설명  | 필수 |
| --- | --- | --- |
| groupId | 조회할 그룹 ID  | 선택 (기본: 전체 그룹) |
| cursor | 커서 값 (’closedAt_voteId’ 조합) | 선택 |
| size | 한 페이지에 가져올 개수  | 선택 (기본: 10) |

| 상태 코드 | message  | 설명 |
| --- | --- | --- |
| `200` Ok | SUCCESS | 요청이 정상적으로 처리됨 (더 이상 조회할 페이지가 없을 때도 200 응답) |
| `400` Bad Request | INVALID_CURSOR_FORMAT | 커서 형식이 잘못됨 |
| `401` Unauthorized | NO_TOKEN / INVALID_TOKEN / TOKEN_EXPIRED / USER_NOT_FOUND / USER_WITHDRAWN | 토큰 없음 / 잘못된 토큰 / 토큰 만료 / 토큰 userId로 유저 찾을 수 없음 / 탈퇴한 유저 |
| `403` Forbidden | FORBIDDEN | 해당 voteId는 사용자가 참여한 이력이 없음 (권한 없음) |
| `404` Not Found | GROUP_NOT_FOUND /
VOTE_NOT_FOUND | 전달된 그룹 ID에 해당하는 그룹이 존재하지 않음 /
커서에 포함된 voteId에 해당하는 투표가 존재하지 않음 |
| `500` Internal Server Error | UNEXPECTED_ERROR | 서버 내부 오류 |

### 처리 로직

1. 공통 인증 처리
    1. [🔸 공통 인증 처리]를 거칩니다.
    2. 인증 실패 시 401 Unauthorized를 반환합니다.
2. 요청 파라미터 검증
    1. size가 없으면 기본 10을 사용합니다.
    2. cursor가 존재하면 ‘closedAt_voteId’ 포맷이 맞는지 검증합니다.
    (ISO 8601 datetime + ‘_’ + Long 형태) 실패 시 400 Bad Request를 반환합니다.
3. 참여한 투표 목록 조회
    1. VoteResponse 테이블에서 userId 기준으로 참여한 voteId 목록을 조회합니다.
    2. groupId가 있으면 참여한 투표 중 groupId가 일치하는 투표로 추가 필터링합니다.
    3. closedAt DESC, voteId DESC 정렬 기준으로 커서 페이징을 적용합니다.
    
    ```sql
    SELECT v.id, v.group_id, v.content, v.created_at, v.closed_at
    FROM vote_response vr
    JOIN vote v ON vr.vote_id = v.id
    WHERE vr.user_id = :userId
      AND (:groupId IS NULL OR v.group_id = :groupId)
      AND (:cursorClosedAt IS NULL OR (v.closed_at < :cursorClosedAt OR (v.closed_at = :cursorClosedAt AND v.id < :cursorVoteId)))
    ORDER BY v.closed_at DESC, v.id DESC
    LIMIT :size;
    ```
    
4. 투표 상세 및 결과 조회
    1. 참여한 voteId 리스트를 기준으로 Vote 테이블에서 투표 상세정보를 조회합니다.
    2. 각각의 투표에 대해 다음을 처리합니다
        1. 종료된 투표(closedAt ≤ now) → VoteResult 테이블에서 결과(count, ratio) 조회
            
            ```sql
            SELECT option_number, count, ratio
            FROM vote_result
            WHERE vote_id = :voteId;
            ```
            
        2. 진행 중인 투표(closedAt > now) → VoteResponse 테이블을 기준으로 실시간 집계 수행
            
            ```sql
            SELECT option_number, COUNT(*) AS count
            FROM vote_response
            WHERE vote_id = :voteId
            GROUP BY option_number;
            ```
            
5. 응답 데이터 구성
    1. voteId, groupId, content, createdAt, closedAt, results 리스트를 구성합니다.
    2. 마지막 항목 기준으로 nextCursor(closedAt_voteId)를 생성합니다.
    3. size만큼 꽉 찬 경우 hasNext = true, 그렇지 않으면 hasNext = false 설정합니다.
6. 응답
    1. 위 데이터를 포함하여 200 OK로 응답합니다.

### 주의사항

1. 참여 여부 검증 없이 VoteResponse 테이블 기반으로 안전하게 조회합니다.
2. 진행 중인 투표는 VoteResponse 기준 실시간 집계, 종료된 투표는 VoteResult 기준 집계합니다.
3. 페이징 커서 정렬은 closedAt DESC, voteId DESC입니다.
4. 참여 이력과 투표 데이터 조인을 고려해 쿼리 최적화가 필요합니다.
5. (userId, closedAt DESC, voteId DESC) 복합 인덱스를 생성합니다.
    
    ```sql
    CREATE INDEX idx_vote_response_user_closed_vote ON vote_response (user_id, closed_at DESC, vote_id DESC);
    ```
    
6. v2 고도화 단계에서 DB 집계 대신 **Redis**를 이용합니다.
    1. 투표 응답 저장 시 Redis 업데이트
        1. 사용자가 투표 응답을 제출할 때, DB(VoteResponse 테이블)에 insert하고, 이후 Redis에도 응답 수를 업데이트(INCR)합니다.
        2. Redis 업데이트 실패 시 DB 기록은 롤백하지 않고, 서버에 오류 로그를 남기고 모니터링만 수행합니다. (at-least-once 보장)
    2. 진행 중인 투표 조회 시
        1. 종료되지 않은 투표는 Redis에 집계된 count를 우선 조회하고, Redis에 데이터가 없는 경우 DB를 fallback으로 사용합니다.
    3. 투표 종료 시
        1. 종료된 투표는 별도 스케줄러(batch 작업)를 통해 Redis에서 최종 count를 읽어와 VoteResult 테이블에 저장합니다.
        2. 저장 완료 후, Redis 데이터를 삭제하여 메모리를 절약합니다.

## 🔹 top3 투표 목록 조회 `v2`