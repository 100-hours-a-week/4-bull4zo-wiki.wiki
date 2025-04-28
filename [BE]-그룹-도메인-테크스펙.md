# 👫 그룹 도메인

# **1. 배경**

### 1.1. 프로젝트 목표

> MOA 서비스의 핵심인 그룹 기반 커뮤니티를 운영하기 위해, 그룹 생성, 참여, 관리, 분석 기능을 제공합니다.
이를 통해 사용자가 소속감을 느끼고, 다양한 투표 활동을 활발히 이어갈 수 있도록 지원합니다.
> 

### 1.2. 문제 정의

> MOA 서비스는 그룹 단위 커뮤니티를 중심으로 운영됩니다.
따라서 그룹 관리, 멤버 역할 관리, 그룹 초대 및 가입 기능이 체계적으로 설계되어야 합니다.
또한 주기적으로 그룹 활동 데이터를 분석하여 사용자에게 제공하는 리포트 기능도 필요합니다.
전체 공개 그룹(공개 투표 그룹)과 비공개 그룹을 구분하여 접근 권한을 관리해야 합니다.
> 

---

# **2. 설계 및 기술 자료**

### 2.1. 데이터베이스 스키마 (ERD)

[4-bull4zo-erd](https://www.erdcloud.com/d/EHJzNzhpdWEMqAcsT)

### 2.2. 주요 테이블

**RDB(MySQL)**

- `Group` : 그룹 기본 정보 (그룹 ID, 그룹 소유자 ID, 그룹 이름, 그룹 설명 등)
- `GroupMember` : 그룹 멤버 정보 및 역할 관리 (그룹 멤버 ID, 유저 ID, 그룹 ID, 역할 등)

**NoSQL(MongoDB)**

- `GroupAnalysis` : AI가 생성한 그룹 주간 활동 분석 리포트 (groupId 기반, 읽기 전용)

### 2.3. DDL (RDB)

```sql
-- Group (그룹 정보)
CREATE TABLE group (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '그룹 ID',
    user_id BIGINT NOT NULL COMMENT '그룹 소유자 ID',
    name VARCHAR(50) NOT NULL COMMENT '그룹 이름',
    description VARCHAR(100) NOT NULL COMMENT '그룹 설명',
    image_url VARCHAR(500) NULL COMMENT '그룹 이미지 URL (S3 객체 URL)',
    invite_code VARCHAR(20) NOT NULL COMMENT '초대 코드 (UNIQUE)',
    created_at DATETIME NOT NULL COMMENT '생성 시각',
    updated_at DATETIME NOT NULL COMMENT '수정 시각',
    deleted_at DATETIME NULL COMMENT '삭제 시각',
    PRIMARY KEY (id),
    UNIQUE KEY uq_group_invite_code (invite_code)
);

-- GroupMember (그룹 멤버)
CREATE TABLE group_member (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '그룹 멤버 ID',
    user_id BIGINT NOT NULL COMMENT '유저 ID',
    group_id BIGINT NOT NULL COMMENT '그룹 ID',
    role VARCHAR(20) NOT NULL DEFAULT 'MEMBER' COMMENT '역할 (ENUM: OWNER, MANAGER, MEMBER)',
    joined_at DATETIME NOT NULL COMMENT '가입 시각',
    deleted_at DATETIME NULL COMMENT '탈퇴 시각',
    PRIMARY KEY (id),
    UNIQUE KEY uq_user_group (user_id, group_id),
    FOREIGN KEY (user_id) REFERENCES user(id),
    FOREIGN KEY (group_id) REFERENCES group(id)
);
```

### **2.4. MongoDB Collection (GroupAnalysis)**

```json
{
  "_id": 123,
  "groupId": 42,
  "weekStartDate": "2025-04-22",
  "summaryText": "이번 주에는 적극적인 투표 참여가 관찰되었습니다.",
  "pdfUrl": "https://s3.amazonaws.com/analysis-reports/group123-week17.pdf",
  "createdAt": "2025-04-22T15:00:00",
  "publishedAt": "2025-04-23T10:00:00"
}
```

- 인덱스 설정
    
    ```jsx
    db.groupAnalysis.createIndex({ groupId: 1, weekStartDate: -1 })
    ```
    

### 2.5. 클래스 다이어그램

```mermaid
classDiagram
    class Group {
        +Long id
        +Long userId
        +String name
        +String description
        +String imageUrl
        +String inviteCode
        +LocalDateTime createdAt
        +LocalDateTime updatedAt
        +LocalDateTime deletedAt
    }

    class GroupMember {
        +Long id
        +Long userId
        +Long groupId
        +GroupRole role
        +LocalDateTime joinedAt
        +LocalDateTime deletedAt
    }

    class GroupAnalysis {
        +ObjectId id
        +Long groupId
        +Date weekStartDate
        +String summaryText
        +String pdfUrl
        +LocalDateTime createdAt
        +LocalDateTime publishedAt
    }

    class GroupRole {
        <<enum>>
        OWNER
        MANAGER
        MEMBER
    }

    %% 관계 표현
    User "1" -- "*" Group : owns
    Group "1" -- "*" GroupMember : has
    User "1" -- "*" GroupMember : joins
    Group "1" -- "*" GroupAnalysis : analyzedBy

```

---

# 3. 고려사항

### 3.1. **목표가 아닌 것**

1. MongoDB 저장되는 그룹 분석 리포트는 읽기 전용(read-only)이며, 수정이나 삭제 API는 제공하지 않습니다.

### 3.2. 추가 주의사항

1. 그룹 ID 1은 전체 공개 그룹(공개 투표 그룹)으로 모든 사용자가 논리적으로 속해 있습니다.
2. 그룹 초대 코드는 inviteCode를 유니크하게 관리해 중복 오류를 방지합니다.
3. GroupMember 테이블은 (userId, groupId) 복합 유니크 키로 중복 가입을 방지합니다.
4. 분석 리포트는 MongoDB에 저장하며, PDF 파일은 별도로 S3에 저장하고 링크(pdfUrl)를 MongoDB에 기록합니다.
5. 리포트 publishedAt이 null이면 사용자에게 비공개 상태로 간주합니다.
6. role의 권한 차이는 다음과 같습니다.
    
    
    | 역할 | 권한 |
    | --- | --- |
    | OWNER | 그룹 삭제, 설정 변경, 댓글 숨김, 역할 변경(MANAGER→OWNER, MEMBER→MANAGER, MANAGER→MEMBER), 멤버 추방(MANAGER, MEMBER) |
    | MANAGER | 설정 변경, 댓글 숨김, 역할 변경(MEMBER→MANAGER), 멤버 추방(MEMBER) |
    | MEMBER | - |
    | ALL | 투표 생성/참여 가능 |

### 3.3. 이미지 처리

이미지 처리와 관련된 내용은 [[📤 업로드 도메인 문서](%E1%84%8B%E1%85%A5%E1%86%B8%E1%84%85%E1%85%A9%E1%84%83%E1%85%B3%20%E1%84%83%E1%85%A9%E1%84%86%E1%85%A6%E1%84%8B%E1%85%B5%E1%86%AB%201e2f8dcb0cd38054a2eeeba3e484ac05.md)]를 참고합니다. 

---

# 4. API

[API 명세서](../MOA%20-%20bull4zo%201d5f8dcb0cd3807b84cad6ac27b146d6/Fullstack%201d5f8dcb0cd380f398dad468d511ad44/API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%201d7f8dcb0cd380ba9938fd84719ba2a2.md) 

<img width="935" alt="image" src="https://github.com/user-attachments/assets/b40bce12-5c20-43c3-b88b-a3f997ff3a9a" />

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

## 🔹 그룹 가입

### **API 명세**

| 요청 | `POST /api/v1/groups/join` |
| --- | --- |
| 권한 | 인증된 사용자 |
| 설명 | 초대 코드를 이용해 그룹에 가입합니다. |

| 상태 코드 | message  | 설명 |
| --- | --- | --- |
| `201` Created | SUCCESS | 그룹 가입 성공 |
| `400` Bad Request | INVALID_CODE_FORMAT | 유효하지 않은 초대 코드 (빈 문자열, 길이 6~8자 충족x) |
| `401` Unauthorized | NO_TOKEN / INVALID_TOKEN / TOKEN_EXPIRED / USER_NOT_FOUND / USER_WITHDRAWN | 토큰 없음 / 잘못된 토큰 / 토큰 만료 / 토큰 userId로 유저 찾을 수 없음 / 탈퇴한 유저 |
| `404` Not Found | INVITE_CODE_NOT_FOUND | 해당 초대 코드에 해당하는 그룹이 존재하지 않음  |
| `409` Conflict | ALREADY_JOINED | 이미 가입된 그룹 |
| `500` Internal Server Error | UNEXPECTED_ERROR | 서버 내부 오류 |

### 처리 로직

1. 공통 인증 처리 수행
    1. [🔸 공통 인증 처리]를 거칩니다.
    2. 인증 실패 시 401 Unauthorized를 반환합니다.
2. 요청 데이터 검증
    1. inviteCode가 영어 대문자와 숫자 조합이며, 6~8자 길이인지 검증합니다. 
    2. 포맷 오류 시 400 Bad Request(INVALID_CODE_FORMAT)를 반환합니다.
3. 그룹 조회
    1. inviteCode로 그룹을 조회합니다.
    2. 그룹이 존재하지 않거나 삭제(deletedAt != null)된 경우 404 Not Found(INVITE_CODE_NOT_FOUND)를 반환합니다.
4. 중복 가입 여부 확인
    1. GroupMember 테이블에 (userId, groupId) 조합이 이미 존재하는지 확인합니다.
    2. 이미 가입된 경우 409 Conflict(ALREADY_JOINED)를 반환합니다.
5. 그룹 가입 처리
    1. GroupMember 테이블에 새로운 멤버(MEMBER 역할)로 저장합니다.
    2. joinedAt 필드에 현재 시각을 기록합니다.
6. 응답
    1. groupId, groupName, role을 포함해 201 Created로 응답합니다.

### 주의사항

1. 트랜잭션을 필수로 사용해 그룹 존재 검증 → 중복 가입 체크 → 가입 저장을 원자적(Atomic) 으로 보장합니다.
2. inviteCode 조회 시 deletedAt IS NULL 조건을 명시적으로 추가해야 합니다.
3. GroupMember 테이블에는 (userId, groupId) 복합 유니크 인덱스를 반드시 생성하여 DB 차원에서도 중복 가입을 방지합니다.
4. 초대 코드는 대소문자를 구분하며 저장/검증합니다.

## 🔹 새그룹 생성

### **API 명세**

| 요청 | `POST /api/v1/groups` |
| --- | --- |
| 권한 | 인증된 사용자 |
| 설명 | 새로운 그룹을 생성하고, 초대 코드를 발급합니다. |

| 상태 코드 | message  | 설명 |
| --- | --- | --- |
| `201` Created | SUCCESS | 그룹 생성 성공 |
| `400` Bad Request | INVALID_INPUT | 이름 누락/길이 초과 등 유효성 실패 |
| `401` Unauthorized | NO_TOKEN / INVALID_TOKEN / TOKEN_EXPIRED / USER_NOT_FOUND / USER_WITHDRAWN | 토큰 없음 / 잘못된 토큰 / 토큰 만료 / 토큰 userId로 유저 찾을 수 없음 / 탈퇴한 유저 |
| `500` Internal Server Error | UNEXPECTED_ERROR | 서버 내부 오류 |

### 처리 로직

1. 공통 인증 처리 수행
    1. [🔸 공통 인증 처리]를 거칩니다.
    2. 인증 실패 시 401 Unauthorized를 반환합니다.
2. 요청 데이터 검증
    1. name: 2자 이상 12자 이하, 영어/한글/숫자/공백 포함 가능(숫자/공백으로 시작 불가), 특수문자 포함 불가
    2. description: 2자 이상 50자 이하
    3. imageUrl이 전달된 경우, 업로드 도메인 규칙(file-url) 포맷을 검증합니다.
    4. 포맷 검증 실패 시 400 Bad Request(INVALID_INPUT)를 반환합니다.
3. 초대 코드 생성
    1. 6~8자 대문자+숫자 조합dml inviteCode를 생성합니다. RandomStringUtils 라이브러리를 사용합니다. 
    2. inviteCode 중복을 체크하여, 중복이면 재생성합니다.
4. 그룹 및 소유자 저장 (트랜잭션)
    1. 트랜잭션을 시작합니다.
    2. Group 테이블에 그룹 정보를 저장합니다. (초기 userId=생성자, role=OWNER)
    3. GroupMember 테이블에 생성자를 role=OWNER로 저장합니다.
    4. 요청된 imageUrl이 temp 경로일 경우
        1. temp 폴더 → group 폴더로 파일 이동 (예: temp/uuid.jpg → group/uuid.jpg)
        2. 이동 완료 후 Group 테이블의 imageUrl 필드 값을 이동된 경로로 업데이트합니다.
    5. 트랜잭션을 커밋합니다.
5. 응답
    1. groupId, name, description, imageUrl, inviteCode, createdAt을 포함하여 201 Created로 응답합니다.

### 주의사항

1. 그룹 등록, 그룹 멤버 등록, 이미지 이동, URL 업데이트는 하나의 트랜잭션으로 처리합니다. 
    1. 파일 이동 실패 → RuntimeException을 던져 트랜잭션이 롤백되도록 합니다. 
    2. `@Transactional` 사용
    3. 주의: 파일 이동은 외부 시스템 작업이기 때문에 롤백할 수 없습니다. (DB 저장 실패 + 이미지 이동 성공 시 롤백 불가) → DB 저장 성공 후에 파일 이동하도록 합니다. 
2. imageUrl이 전달된 경우, 반드시 temp 경로이어야 하며, 이동 실패 시 그룹 생성 자체를 롤백합니다.
3. 그룹 생성 시 deletedAt이 null이어야 하며, 논리 삭제된 그룹 inviteCode는 재사용하지 않습니다.