# 🔔 알림 도메인

# **1. 배경**

### 1.1. 프로젝트 목표

> MOA 서비스에서 투표, 그룹 활동 등 다양한 이벤트에 대해 사용자에게 알림(Notification)을 제공하여,
서비스 이용 활성화와 사용자 리텐션을 높이는 것을 목표로 합니다.
> 

### 1.2. 문제 정의

> 투표 종료, 그룹 삭제, 시스템 업데이트 등 주요 이벤트 발생 시, 사용자에게 알림을 제공해야 합니다.
알림은 다양한 도메인(투표, 그룹, 댓글 등)에서 발생할 수 있으며, 읽음/안 읽음 상태를 관리해야 하고,
클릭 시 이동할 수 있는 URL도 포함되어야 합니다.
알림 데이터는 독립적인 라이프사이클을 가지므로, 별도 Notification 도메인으로 분리 관리해야 합니다.
> 

---

# **2. 설계 및 기술 자료**

### 2.1. 데이터베이스 스키마 (ERD)

[4-bull4zo-erd](https://www.erdcloud.com/d/EHJzNzhpdWEMqAcsT)

### 2.2. 주요 테이블

- `Notification` : 사용자에게 전송된 알림 정보 저장 (알림 ID, 유저 ID, 알림 유형, 알림 내용, 이동 경로 등)

### 2.3. DDL

```sql
-- Notification (알림)
CREATE TABLE notification (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '알림 ID',
    user_id BIGINT NOT NULL COMMENT '알림 수신 사용자 ID',
    type VARCHAR(50) NOT NULL COMMENT '알림 유형 (ENUM: MY_VOTE_CLOSED, GROUP_DELETED 등)',
    content VARCHAR(255) NOT NULL COMMENT '알림 본문',
    read TINYINT(1) NOT NULL DEFAULT 0 COMMENT '읽음 여부 (0: 안 읽음, 1: 읽음)',
    redirect_url VARCHAR(255) NULL COMMENT '클릭 시 이동할 URL',
    created_at DATETIME NOT NULL COMMENT '알림 생성 시각',
    PRIMARY KEY (id),
    FOREIGN KEY (user_id) REFERENCES user(id)
);
```

### 2.4. 클래스 다이어그램

```mermaid
classDiagram
    class Notification {
        +Long id
        +Long userId
        +NotificationType type
        +String content
        +Boolean read
        +String redirectUrl
        +LocalDateTime createdAt
    }

    class NotificationType {
        <<enum>>
        MY_VOTE_CLOSED
        GROUP_DELETED
        COMMENT_REPORTED
        SYSTEM_MESSAGE
    }

    User "1" -- "*" Notification : receives
```

- NotificationType은 ENUM으로 관리하며, 추후 필요에 따라 자유롭게 추가 확장 가능합니다.

---

# 3. 고려사항

### 3.1. **목표가 아닌 것**

1. 알림 삭제 기능은 본 문서 범위에서 고려하지 않습니다. 
    1. 알림은 생성 시 데이터베이스에 저장되며, 삭제는 자동화된 배치 작업을 통해 관리합니다.
    2. 알림 생성 후 30일이 지나면 hard delete 방식으로 영구 삭제합니다. (deleted_at 필드 없음) 이는 유저별 알림 데이터가 지속적으로 증가하는 것을 방지하고, 데이터베이스 저장 공간 및 성능을 관리하기 위함입니다.
2. 서버-클라이언트 간 SSE, WebSocket 기반 실시간 알림 기능은 본 문서 범위에 포함하지 않으며, 별도 문서에서 다룹니다.

### 3.2. 추가 주의사항

1. 알림은 각 도메인 이벤트(예: 투표 종료, 그룹 삭제) 발생 시 독립된 트랜잭션으로 생성합니다.
2. 알림 클릭 시 이동할 redirectUrl은 내부 서비스 경로만 허용하며, 외부 URL 연결은 하지 않습니다.

---

# 4. API

[API 명세서](../MOA%20-%20bull4zo%201d5f8dcb0cd3807b84cad6ac27b146d6/Fullstack%201d5f8dcb0cd380f398dad468d511ad44/API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%201d7f8dcb0cd380ba9938fd84719ba2a2.md) 

<img width="932" alt="image" src="https://github.com/user-attachments/assets/b09bef68-ac5f-4883-8f19-6f7041329168" />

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

## 🔹 알림 목록 조회

### **API 명세**

| 요청 | `GET /api/v1/notifications` |
| --- | --- |
| 권한 | 인증된 사용자 |
| 설명 |  |

### 처리 로직

### 주의사항