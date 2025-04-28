# 💬 댓글 도메인

# **1. 배경**

### 1.1. 프로젝트 목표

> MOA 서비스에서 사용자가 투표에 대해 의견을 자유롭게 나눌 수 있도록 댓글 기능을 제공합니다.
익명 기반 댓글과 신고/숨김 기능을 통해 건전한 커뮤니티 문화를 조성하고, 사용자 간 소통을 활성화하는 것을 목표로 합니다.
> 

### 1.2. 문제 정의

> MOA 서비스는 투표 참여뿐 아니라, 투표에 대한 다양한 의견 공유가 중요한 커뮤니티 특징을 가집니다.
따라서 사용자는 투표에 댓글을 작성할 수 있어야 하며, 동시에 부적절한 댓글은 신고하거나 숨길 수 있어야 합니다.
또한 각 투표 내에서는 사용자가 항상 동일한 “익명 번호”를 유지해야 하며, 댓글의 가시성은 신고 누적 여부 또는 관리자 조치에 따라 동적으로 변경되어야 합니다.
> 

---

# **2. 설계 및 기술 자료**

### 2.1. 데이터베이스 스키마 (ERD)

[4-bull4zo-erd](https://www.erdcloud.com/d/EHJzNzhpdWEMqAcsT)

### 2.2. 주요 테이블

- `Comment` : 투표에 등록된 댓글 정보 저장 (댓글 ID, 작성자 유저 ID, 투표 ID, 내용, 익명 번호, 누적 신고 수 등)
- `CommentReport` : 댓글 신고 기록 (댓글 ID, 신고한 유저 ID, 신고 사유 등)
- `CommentHideLog` : 댓글 숨김 기록 (댓글 ID, 숨김 처리한 유저 ID 등)

### 2.3. DDL

```sql
CREATE TABLE comment (
    id BIGINT NOT NULL AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    vote_id BIGINT NOT NULL,
    content VARCHAR(500) NOT NULL,
    anonymous_number INT NOT NULL DEFAULT 0,
    report_count INT NOT NULL DEFAULT 0,
    hidden_by_report TINYINT(1) NOT NULL DEFAULT 0,
    hidden_by_admin TINYINT(1) NOT NULL DEFAULT 0,
    created_at DATETIME NOT NULL,
    deleted_at DATETIME,
    PRIMARY KEY (id),
    FOREIGN KEY (user_id) REFERENCES user(id),
    FOREIGN KEY (vote_id) REFERENCES vote(id)
);

CREATE TABLE comment_report (
    id BIGINT NOT NULL AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    comment_id BIGINT NOT NULL,
    reason VARCHAR(20) NOT NULL,
    reported_at DATETIME NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_comment_report (user_id, comment_id),
    FOREIGN KEY (user_id) REFERENCES user(id),
    FOREIGN KEY (comment_id) REFERENCES comment(id)
);

CREATE TABLE comment_hide_log (
    id BIGINT NOT NULL AUTO_INCREMENT,
    comment_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    hidden_at DATETIME NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_comment_hide (comment_id),
    FOREIGN KEY (comment_id) REFERENCES comment(id),
    FOREIGN KEY (user_id) REFERENCES user(id)
);
```

### 2.4. 클래스 다이어그램

```mermaid
classDiagram
    class Comment {
        +Long id
        +Long userId
        +Long voteId
        +String content
        +Integer anonymousNumber
        +Integer reportCount
        +Boolean hiddenByReport
        +Boolean hiddenByAdmin
        +LocalDateTime createdAt
        +LocalDateTime deletedAt
    }

    class CommentReport {
        +Long id
        +Long userId
        +Long commentId
        +String reason
        +LocalDateTime reportedAt
    }

    class CommentHideLog {
        +Long id
        +Long commentId
        +Long userId
        +LocalDateTime hiddenAt
    }

    User "1" -- "*" Comment : writes
    Vote "1" -- "*" Comment : has
    Comment "1" -- "*" CommentReport : reportedBy
    Comment "1" -- "0..1" CommentHideLog : hiddenByAdmin
```

---

# 3. 고려사항

### 3.1. **목표가 아닌 것**

1. 댓글은 투표당 1 depth만 지원합니다. 대댓글(Reply to comment)은 지원하지 않습니다.
2. 댓글 수정은 지원하지 않습니다. 작성 후에는 삭제(soft delete)만 가능합니다.
3. 댓글 내용 수정 이력(audit log)은 관리하지 않습니다.

### 3.2. 추가 주의사항

1. 각 투표마다 사용자별 익명 번호는 고정입니다. (예: 투표 A에서 익명1로 댓글 작성하면 계속 익명1)
2. 동일 사용자가 하나의 댓글에 대해 여러 번 신고하는 것은 불가능합니다. (userId + commentId UNIQUE 제약)
3. 신고 누적이 5건 이상이면 자동으로 숨김 처리(hiddenType = ‘REPORTED’) 됩니다.
4. 관리자는 별도 API를 통해 댓글을 수동 숨김 처리할 수 있습니다.(hiddenType = ‘ADMIN_HIDDEN’)
5. 숨김 처리된 댓글은 기본적으로 프론트엔드에 다음 메시지로 표시합니다.
    - 신고 누적 숨김: "이 댓글은 신고 5회 이상 누적으로 숨김 처리되었습니다."
    - 관리자 숨김: "이 댓글은 관리자에 의해 숨김 처리되었습니다."
6. soft delete 시 deletedAt만 갱신하고, 실제 데이터 삭제는 추후 별도 배치 작업으로 수행합니다.

---

# 4. API

[API 명세서](../MOA%20-%20bull4zo%201d5f8dcb0cd3807b84cad6ac27b146d6/Fullstack%201d5f8dcb0cd380f398dad468d511ad44/API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%201d7f8dcb0cd380ba9938fd84719ba2a2.md) 

<img width="936" alt="image" src="https://github.com/user-attachments/assets/e8f52d52-97c6-4e7d-89f6-29d1e580b1f9" />
.png)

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

## 🔹 댓글 목록 조회

### **API 명세**

| 요청 | `GET /api/v1/votes/{voteId}/comments` |
| --- | --- |
| 권한 | 인증된 사용자 |
| 설명 |  |

### 처리 로직

### 주의사항