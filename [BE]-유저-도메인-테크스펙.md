# 👤 유저 도메인

# **1. 배경**

### 1.1. 프로젝트 목표

> 사용자의 식별과 인증을 관리하여, MOA 서비스 접근과 그룹·투표·댓글 활동을 지원합니다.
이를 위해 유연하고 확장 가능한 회원 시스템을 구축합니다.
> 

### 1.2. 문제 정의

> MOA 서비스는 자체 로그인 없이 소셜 로그인(Kakao)만을 지원하므로,
사용자 식별, 인증 유효성 관리, 닉네임 중복 처리, 익명 활동 관리 등 추가적인 사용자 관리 기능이 필요합니다.
또한, 유연한 회원 시스템을 통해 다양한 사용자 확장과 안정적인 서비스 이용을 보장해야 합니다.
> 

---

# **2. 설계 및 기술 자료**

### 2.1. 데이터베이스 스키마 (ERD)

[4-bull4zo-erd](https://www.erdcloud.com/d/EHJzNzhpdWEMqAcsT)

### 2.2. 주요 테이블

- `User` : 유저 기본 정보 (유저 ID, 닉네임, 이메일, 역할, 상태, 마지막 로그인 시각, 생성 시각, 수정 시각, 탈퇴 시각)
- `OAuth` : OAuth 로그인 정보 (소셜 사용자 ID, 유저 ID, 로그인 제공자)
- `Token` : 리프레시 토큰 정보 (리프레시 토큰, 유저 ID, 만료 시각, 발급 시간)

### 2.3. DDL

```sql
-- User 테이블
CREATE TABLE user (
    id BIGINT NOT NULL AUTO_INCREMENT COMMENT '유저 ID',
    nickname VARCHAR(50) NOT NULL COMMENT '사용자 닉네임',
    email VARCHAR(255) NOT NULL COMMENT '이메일',
    role VARCHAR(20) NOT NULL DEFAULT 'USER' COMMENT '역할 (ENUM: ADMIN, USER)',
    user_status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE' COMMENT '상태 (ENUM: ACTIVE, WITHDRAWN, DORMANT)',
    last_active_at DATETIME COMMENT '마지막 로그인 시각',
    created_at DATETIME NOT NULL COMMENT '생성 시각',
    updated_at DATETIME NOT NULL COMMENT '수정 시각',
    withdraw_at DATETIME COMMENT '탈퇴 시각',
    PRIMARY KEY (id),
    UNIQUE KEY uq_user_nickname (nickname),
    UNIQUE KEY uq_user_email (email),
    CONSTRAINT chk_user_role CHECK (role IN ('ADMIN', 'USER')),
    CONSTRAINT chk_user_status CHECK (user_status IN ('ACTIVE', 'WITHDRAWN', 'DORMANT'))
);

-- OAuth 테이블
CREATE TABLE oauth (
    id VARCHAR(100) NOT NULL COMMENT '소셜 사용자 ID',
    user_id BIGINT NOT NULL COMMENT '유저 ID',
    provider_code VARCHAR(20) NOT NULL COMMENT '로그인 제공자 (ENUM: kakao)',
    PRIMARY KEY (id),
    UNIQUE KEY uq_oauth_user_provider (user_id, provider_code),
    CONSTRAINT chk_provider_code CHECK (provider_code IN ('kakao')),
		FOREIGN KEY (user_id) REFERENCES user(id)
);

-- Token 테이블
CREATE TABLE token (
    refresh_token VARCHAR(36) NOT NULL COMMENT '리프레시 토큰',
    user_id BIGINT NOT NULL COMMENT '유저 ID',
    expires_at DATETIME NOT NULL COMMENT '만료 시각',
    issued_at DATETIME NOT NULL COMMENT '발급 시각',
    PRIMARY KEY (refresh_token),
    FOREIGN KEY (user_id) REFERENCES user(id)
);
```

### 2.4. 클래스 다이어그램

```mermaid
classDiagram
    class User {
        +Long id
        +String nickname
        +String email
        +Role role
        +UserStatus userStatus
        +LocalDateTime lastActiveAt
        +LocalDateTime createdAt
        +LocalDateTime updatedAt
        +LocalDateTime withdrawAt
    }

    class Token {
        +String refreshToken
        +LocalDateTime expiresAt
        +LocalDateTime issuedAt
    }

    class OAuth {
        +String id
        +ProviderCode providerCode
    }

    class Role {
        <<enum>>
        ADMIN
        USER
    }

    class UserStatus {
        <<enum>>
        ACTIVE
        WITHDRAWN
        DORMANT
    }

    class ProviderCode {
        <<enum>>
        KAKAO
    }

    User "1" -- "1" Token : has
    User "1" -- "1" OAuth : has
```

---

# 3. 고려사항

### 3.1. **목표가 아닌 것**

1. User 테이블의 `role`은 서비스 사용자와 시스템 관리자를 구분하기 위한 용도로 사용됩니다. 본 문서에서는 시스템 관리자 기능에 대한 설계를 포함하지 않습니다.
2. 회원 탈퇴는 소프트 삭제(soft delete) 방식으로 처리하며, 완전 삭제(batch purge)를 위한 정기 배치 작업은 본 문서 범위에 포함하지 않습니다.
3. 로그인 방식은 소셜 로그인 중 카카오 로그인만을 대상으로 하며, 다른 소셜 로그인 제공자에 대한 설계는 고려하지 않습니다.

---

# 4. API

[API 명세서](../MOA%20-%20bull4zo%201d5f8dcb0cd3807b84cad6ac27b146d6/Fullstack%201d5f8dcb0cd380f398dad468d511ad44/API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%201d7f8dcb0cd380ba9938fd84719ba2a2.md) 

<img width="936" alt="image" src="https://github.com/user-attachments/assets/9883f7cf-b9ea-4e94-8be9-c2b02d96c0eb" />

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

## 🔹 소셜 로그인

### API 명세

| 요청 | `POST /api/v1/auth/login/auth` |
| --- | --- |
| 권한 | 모든 사용자 |
| 설명 | 사용자가 별도의 OAuth URL을 통해 소셜 로그인을 진행한 후, 인가 코드를 통해 서비스 로그인을 진행합니다. |
- 요청 바디

```json
{
	"provider": "kakao"
	"code": "kauth-returned-code"
}
```

- 응답 상태 코드

| 상태 코드 | message  | 설명 |
| --- | --- | --- |
| `200` OK | SUCCESS  | 로그인 성공 |
| `400` Bad Request | INVALID_PROVIDER | 소셜 로그인 제공자 오류 |
| `401` Unauthorized | AUTH_FAILED | 소셜 인증 자체 실패 |
| `500` Internal Server Error | UNEXPECTED_ERROR | 서버 내부 오류 |
- 응답 예시

```http
HTTP/1.1 200 OK 
Content-Type: application/json 

{
  "message": "SUCCESS",
  "data": {
    "accessToken": "jwt-access-token",
    "userId": 123,
    "nickname": "춘식이"
  }
}
```

### 처리 로직

> [카카오에서 제공하는 로그인 과정](https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api)을 따라 처리합니다.
>     
1. 사용자 카카오 로그인 `사전 단계`
    1. 로그인 페이지에서 ‘카카오 로그인’ 버튼 클릭 시 카카오 로그인 화면([https://kauth.kakao.com/oauth/authorize](https://kauth.kakao.com/oauth/authorize))으로 이동합니다.
    2. 사용자는 해당 페이지 내에서 카카오 계정의 이메일과 비밀번호를 입력하여 로그인합니다. 
    3. 로그인 성공 시 카카오 API 플랫폼 서버는 302 응답과 함께 인가 코드를 Redirect URI(페이지 URI)의 Query String에 담아 응답합니다. 사용자는 Redirect URI로 자동 리다이렉트됩니다. 
    4. 사용자는 리다이렉트된 페이지에서 인가 코드를 추출하여, 서비스 서버로 `POST /api/v1/auth/login/auth` 요청을 보냅니다.
2. 카카오 로그인 토큰 발급 `서비스 서버 로직`
    1. 요청 유효성 검사
        1. 요청 Body의 `provider`가 kakao와 일치하는지 확인합니다. 일치하지 않는 경우, 400 응답을 반환합니다.
    2. 인가 코드(`code`)로 토큰 발급 요청
        1. `GET [https://kauth.kakao.com/oauth/token](https://kauth.kakao.com/oauth/token)` 로 요청
        2. 요청 바디
            
            
            | 이름 | 타입 | 설명 | 필수 |
            | --- | --- | --- | --- |
            | grant_type | String | ‘authorization_code’ 고정 값입니다. | O |
            | client_id | String | 앱 REST API 키로, 서버에서 카카오로부터 발행 받아, 서버 내부에 설정하는 값입니다. 모든 요청에서 동일한 값입니다. | O |
            | redirect_uri | String | FE 로그인 요청에 사용한 redirect uri를 담습니다. 서버 내부에 미리 설정해둔 값입니다.  | O |
            | code | String | 사용자 요청에서 전달받은 인가 코드를 담습니다. | O |
            | client_secret | String | 토큰 발급 시, 보안을 강화하기 위해 추가 확인하는 코드 → 포함하지 않습니다. | X |
    3. 응답
        1. 요청 성공 시, 200 코드와 함께 `access_token`을 응답 받습니다.
        2. 카카오로부터 발급받은 인가 코드가 유효하지 않거나 만료된 경우, 카카오는 invalid_grant 오류를 반환합니다. 이 경우 401 Unauthorized(message: AUTH_FAILED)로 처리합니다.
3. 회원 확인 및 등록
    1. `GET  [https://kapi.kakao.com/v2/user/me](https://kapi.kakao.com/v2/user/me)` 요청
        1. 소셜 사용자 ID를 얻기 위해, 직전 요청에서 받은 `access_token`을 헤더에 담아 카카오로 요청합니다.
    2. 응답
        1. 응답으로 `id`(카카오 회원번호)를 받습니다. 
        2. 사용자 정보 조회 시 access_token이 유효하지 않거나 만료된 경우, 카카오는 401 Unauthorized를 반환합니다. 이 경우 401 Unauthorized - AUTH_FAILED로 통합 처리합니다.
    3. 응답 받은 id를 기준으로 OAuth 테이블을 조회합니다. 
    4. 회원 가입 처리 (id 컬럼에서 조회되지 않는 경우)
        1. User 테이블과 OAuth 테이블에 새 데이터를 생성합니다.
        2. 랜덤 닉네임을 생성하여, User 테이블에 함께 저장합니다. 
            1. 랜덤 닉네임 생성 규칙: 형용사+명사(7~10자) 
            2. 랜덤 닉네임 예시: 반짝이는펭귄, 하와이에서온햄버거
            3. 랜덤 닉네임 생성 로직은 직접 구현합니다. 
    5. 로그인 진행 (id 컬럼에서 조회되는 경우)
        1. 기존 사용자로 간주하고 로그인 처리를 진행합니다. 
4. 서비스 로그인 
    1. MOA 자체 access_token과 refresh_token를 발급합니다.
    2. 생성한 refresh_token을 Token 테이블에 저장합니다. 
    3. FE로 access_token과 refresh_token, 닉네임, ID를 함께 응답합니다. 
        1. access_token은 바디에 담습니다. (HTTPS 통신 필수)
        2. refresh_token은 응답 헤더의 쿠키에 담습니다.
            
            ```
            Set-Cookie: refresh_token=abc.def.ghi; HttpOnly; Secure; SameSite=Strict; Path=/; Max-Age=604800
            ```
            

### 주의사항 및 에러 처리

1. 인가 코드(code) 유효성
    - 카카오로부터 발급받은 인가 코드가 유효하지 않거나 만료된 경우, 카카오는 invalid_grant 오류를 반환합니다.
    - 이 경우 401 Unauthorized(message: AUTH_FAILED)로 처리합니다.
2. access_token 유효성
    - 사용자 정보 조회 시 access_token이 유효하지 않거나 만료된 경우, 카카오는 401 Unauthorized를 반환합니다.
    - 이 경우도 401 Unauthorized(message: AUTH_FAILED)로 통합 처리합니다.
3. DB 처리 오류
    - 신규 회원 가입 시 User, OAuth 테이블에 데이터를 저장하는 과정에서 예외 발생 시 500 Internal Server Error로 처리합니다.
4. 외부 통신 실패
    - 카카오 API 서버와의 통신 중 네트워크 오류, 타임아웃 등이 발생한 경우 500 Internal Server Error로 처리합니다.
5. redirect_uri 불일치
    - 토큰 요청 시 redirect_uri가 등록된 값과 다를 경우 invalid_redirect_uri 오류가 발생할 수 있으며, 이 경우 401 Unauthorized(message: AUTH_FAILED)로 처리합니다.

## 🔹 로그아웃

### API 명세

| 요청 | `DELETE /api/v1/auth/logout` |
| --- | --- |
| 권한 | 인증된 사용자 |
| 설명 | 사용자 인증 세션을 종료하고, 서버에 저장된 refresh_token을 삭제하여 재인증을 요구합니다.  |

### 처리 로직

1. 공통 인증 처리 수행
    1. 요청은 [🔸 공통 인증 처리]를 거쳐야 합니다.
    2. 인증 실패 시 401 Unauthorized를 반환합니다.
2. Refresh Token 조회 및 삭제
    1. userId를 기준으로 Token 테이블에서 refresh_token을 조회합니다.
    2. refresh_token이 존재하는 경우 삭제합니다.
    3. refresh_token이 존재하지 않는 경우에도 ALREADY_LOGGED_OUT 메시지와 함께 200 OK를 반환합니다.
3. 응답
    1. 모든 처리가 정상적으로 완료된 경우, 200 OK를 반환합니다.

### 주의사항

1. refresh_token이 없어도 (ALREADY_LOGGED_OUT) 로그아웃 요청은 성공으로 간주합니다. (에러 아님)
2. access_token 문제일 경우만 401 Unauthorized를 리턴합니다.
3. 서버 내부 에러나 DB 오류 발생 시에만 500 Internal Server Error를 리턴합니다.

## 🔹 토큰 재발급

### API 명세

| 요청 | `POST /api/v1/auth/token/refresh` |
| --- | --- |
| 권한 | 인증된 사용자 |
| 설명 | 저장된 refresh_token을 통해 새로운 access_token을 발급합니다. |

| 상태 코드 | message  | 설명 |
| --- | --- | --- |
| `200` Ok | SUCCESS | 토큰 재발급 성공 |
| `401` Unauthorized | NO_TOKEN / INVALID_TOKEN / TOKEN_EXPIRED / USER_NOT_FOUND / USER_WITHDRAWN | 토큰 없음 / 잘못된 토큰 / 토큰 만료 / 토큰 userId로 유저 찾을 수 없음 / 탈퇴한 유저 |
| `403` Forbidden | FORBIDDEN | 유효하지 않은 리프레시 토큰  |
| `500` Internal Server Error | UNEXPECTED_ERROR | 서버 내부 오류 |

### 처리 로직

1. Refresh Token 추출
    1. 요청 쿠키에서 refresh_token을 추출합니다.
    2. 쿠키에 refresh_token이 없는 경우, 401 Unauthorized를 반환합니다.
2. Refresh Token 검증
    1. refresh_token의 서명과 형식을 검증합니다.
        1. 토큰 자체 형식이 깨졌거나, 서명이 유효하지 않거나, 토큰이 아닌 경우 (토큰이 조작되었거나, 비정상적으로 생성된 토큰이거나, 위조된 토큰) 잘못된 토큰으로 판단하며 401 Unauthorized를 반환합니다. 
    2. Token 테이블에서 refresh_token을 조회합니다.
    3. refresh_token이 존재하지 않거나 만료된 경우, 유효하지 않은 리프레시 토큰으로 판단하며 403 Forbidden을 반환합니다.
3. User 조회
    1. refresh_token에 매핑된 userId를 추출합니다.
    2. userId로 사용자(User)를 조회합니다.
    3. 사용자가 존재하지 않는 경우, 401 Unauthorized를 반환합니다.
4. Access Token 발급
    1. userId를 기반으로 새로운 access_token을 발급합니다.
    2. access_token의 유효 시간(expiresIn)은 서버 설정값에 따라 설정합니다.
5. 응답
    1. 새로 발급한 access_token과 expiresIn(초 단위)을 JSON 바디에 담아 200 OK를 반환합니다.

### **주의사항**

1. refresh_token이 유효하지 않은 경우(403 Forbidden) 클라이언트는 즉시 로그아웃 절차를 진행해야 합니다.
2. access_token은 발급하지만, refresh_token은 갱신하지 않습니다.
    1. refresh token rotation은 v2 개발에서 구현합니다. 
3. 모든 통신은 HTTPS를 통해 안전하게 이루어져야 합니다.
4. Rate Limit 설정: 요청한 IP + userId 기준으로 refresh 요청을 1분에 5회 제한을 적용합니다. 초과 시 429 Too Many Request로 응답할 수 있도록 향후 확장합니다. 
5. 트랜잭션 처리
    1. refresh_token 검증 및 user 조회는 하나의 read-only 트랜잭션으로 묶어 처리합니다.
    2. 트랜잭션 실패 시 모든 검증 과정을 롤백하고 500 Internal Server Error를 반환합니다.

## 🔹 회원정보 조회

### **API 명세**

| 요청 | `GET /api/v1/user` |
| --- | --- |
| 권한 | 인증된 사용자 |
| 설명 | access_token을 통해 로그인한 사용자의 회원정보를 조회합니다. |

| 상태 코드 | message  | 설명 |
| --- | --- | --- |
| `200` Ok | SUCCESS | 회원정보 조회 성공 |
| `401` Unauthorized | NO_TOKEN / INVALID_TOKEN / TOKEN_EXPIRED / USER_NOT_FOUND / USER_WITHDRAWN | 토큰 없음 / 잘못된 토큰 / 토큰 만료 / 토큰 userId로 유저 찾을 수 없음 / 탈퇴한 유저 |
| `500` Internal Server Error | UNEXPECTED_ERROR | 서버 내부 오류 |

### 처리 로직

1. 공통 인증 처리 수행
    1. 요청은 [🔸 공통 인증 처리]를 거쳐야 합니다.
    2. 인증 실패 시 401 Unauthorized를 반환합니다.
2. 회원정보 조회
    1. 인증된 사용자(User)의 nickname을 조회합니다.
3. 응답
    1. 조회한 사용자의 nickname을 포함하여 200 OK를 반환합니다.

### 주의사항

1. 회원정보 응답은 민감정보를 포함할 수 있으므로, HTTP 응답 헤더에 다음을 추가하여 브라우저 로컬 캐시 및 중간 캐시 서버(CDN, 프록시) 모두에서 캐싱을 방지합니다.
    
    ```
    Cache-Control: no-store, no-cache, must-revalidate
    Pragma: no-cache
    Expires: 0
    ```
    
2. 향후 회원정보 응답 확장(예: id, email 추가)을 고려하여 기존 클라이언트 호환성을 깨뜨리지 않도록 JSON 구조를 유연하게 설계합니다.

## 🔹 회원정보 수정

### **API 명세**

| 요청 | `GET /api/v1/user` |
| --- | --- |
| 권한 | 인증된 사용자 |
| 설명 | access_token을 검증하여 로그인한 사용자의 회원정보를 수정합니다. |

| 상태 코드 | message  | 설명 |
| --- | --- | --- |
| `200` Ok | SUCCESS | 회원정보 수정 성공 |
| `400` Bad Request | INVALID_NICKNAME | 닉네임 유효성 검사 실패 (길이, 공백 등) |
| `401` Unauthorized | NO_TOKEN / INVALID_TOKEN / TOKEN_EXPIRED / USER_NOT_FOUND / USER_WITHDRAWN | 토큰 없음 / 잘못된 토큰 / 토큰 만료 / 토큰 userId로 유저 찾을 수 없음 / 탈퇴한 유저 |
| `409` Conflict | DUPLICATED_NICKNAME | 동일 닉네임이 이미 존재함 |
| `500` Internal Server Error | UNEXPECTED_ERROR | 서버 내부 오류 |

### 처리 로직

1. 공통 인증 처리 수행
    1. 요청은 [🔸 공통 인증 처리]를 거쳐야 합니다.
    2. 인증 실패 시 401 Unauthorized를 반환합니다.
2. 닉네임 유효성 검증
    1. 닉네임 길이는 2자 이상 10자 이하입니다. 띄어쓰기를 포함할 수 없습니다. 숫자는 0~9를 포함할 수 있으며, 특수문자는 포함할 수 없습니다. 영어/한글로 시작해야 하며 숫자로 시작할 수 없습니다. 
    2. 유효성 검증 실패 시 400 Bad Request를 반환합니다.
3. 닉네임 중복 검사
    1. nickname이 다른 사용자에 의해 이미 사용 중인 경우, 409 Conflict를 반환합니다.
4. 닉네임 변경
    1. 현재 사용자(User)의 nickname을 요청 바디의 nickname으로 업데이트합니다.
5. 응답
    1. 변경된 nickname을 포함하여 200 OK를 반환합니다.

### **주의사항**

1. 입력값 유효성 검사 선행
    - 닉네임은 서버 측에서 반드시 길이 및 포맷을 검증합니다.
    - FE 단 검증에만 의존하지 않고, 서버가 최종 검증을 책임집니다.
2. 중복 검사와 업데이트는 동일 트랜잭션 내에서 처리
    - 닉네임 중복 검사(SELECT)와 닉네임 변경(UPDATE)은 하나의 트랜잭션 안에서 처리합니다.
    - 중복 검사 이후 별도의 트랜잭션에서 업데이트를 수행할 경우, 동시성 이슈(타 사용자가 먼저 닉네임을 점유하는 문제)가 발생할 수 있습니다.
    - MySQL 기본 트랜잭션 수준은 Repeatable Read 이지만, 이 작업에서는 트랜잭션 레벨을 READ COMMITTED로 설정합니다. 이를 통해 닉네임 중복 검사 시 최신 DB 상태 기반으로 중복 여부를 정확히 판단합니다.
        
        ```java
        @Transactional(isolation = Isolation.READ_COMMITTED) // 명시적으로 설정
        ```
        
3. 닉네임 컬럼에 유니크 인덱스 설정
    - User.nickname 컬럼에는 UNIQUE 제약조건을 설정하여, 애플리케이션 레벨 검증이 실패하더라도 DB 레벨에서 중복 삽입을 차단합니다.
    - 중복 삽입 시 발생하는 DB ConstraintViolationException은 409 Conflict - DUPLICATED_NICKNAME으로 변환하여 응답합니다.
4. 트랜잭션 실패 시 롤백
    - 중복으로 인한 예외나 기타 DB 예외 발생 시 전체 트랜잭션을 롤백하고, 클라이언트에 정확한 에러 메시지를 반환합니다.
    - 트랜잭션 내에서 partial update가 발생하지 않도록 주의합니다.

## 🔹 회원 탈퇴

### **API 명세**

| 요청 | `DELETE /api/v1/user` |
| --- | --- |
| 권한 | 인증된 사용자 |
| 설명 | access_token을 검증하여 로그인한 사용자의 계정을 탈퇴(Soft Delete) 처리합니다. |

| 상태 코드 | message  | 설명 |
| --- | --- | --- |
| `200` Ok | SUCCESS | 회원 탈퇴 성공 |
| `401` Unauthorized | NO_TOKEN / INVALID_TOKEN / TOKEN_EXPIRED / USER_NOT_FOUND / USER_WITHDRAWN | 토큰 없음 / 잘못된 토큰 / 토큰 만료 / 토큰 userId로 유저 찾을 수 없음 / 탈퇴한 유저 |
| `500` Internal Server Error | UNEXPECTED_ERROR | 서버 내부 오류 |

### 처리 로직

1. 공통 인증 처리 수행
    1. 요청은 [🔸 공통 인증 처리]를 거쳐야 합니다.
    2. 인증 실패 시 401 Unauthorized를 반환합니다.
2. 회원 탈퇴 처리
    1. User 테이블의 해당 사용자 레코드에 대해 Soft Delete를 수행합니다.
        1. user_status를 ‘WITHDRAWN’ 상태로 변경합니다.
        2. withdraw_at 컬럼에 현재 시간을 기록합니다.
3. 카카오 연결 해제
    1. 카카오와 사용자의 연결을 끊기 위해 [카카오 unlink API](https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api#unlink)를 호출합니다.
    2. 카카오에서는 사용자 access_token을 이용하는 방법과 Admin Key를 이용하는 방법 두 가지를 제공합니다. MOA 서비스는 사용자 access_token을 서버에 저장하지 않기 때문에, Admin Key 인증 방식을 사용합니다.
        1. `POST [https://kapi.kakao.com/v1/user/unlink](https://kapi.kakao.com/v1/user/unlink)` 요청
        2. Authorization 헤더에 앱 Admin Key를 사용
        3. 요청 바디에는 target_id_type=user_id, target_id={카카오 사용자 ID}를 포함
    3. unlink 요청 실패 시에는 재시도 큐에 저장하거나 별도 모니터링을 통해 후속 조치를 계획합니다. (추후 Redis 큐 및 워커 기반 재시도 설계 예정)
4. 관련 데이터 정리
    1. Token 테이블에 저장된 refresh_token을 삭제하여 추가 인증을 차단합니다.
    2. OAuth 테이블에서 소셜 로그인 연결 정보를 삭제합니다. 
5. 응답
    1. 모든 처리가 정상적으로 완료된 경우, 200 OK를 반환합니다.

### 주의사항

1. Hard Delete는 탈퇴 시점으로부터 90일이 지난 이후 별도 배치 작업으로 진행합니다. 
2. 회원 탈퇴 처리(User 상태 변경, Token 삭제, OAuth 삭제)는 하나의 트랜잭션 안에서 원자적으로 수행합니다. (중간 실패 시 전체 롤백)
3. 탈퇴한 사용자는 이후 모든 인증 API 접근 시 401 Unauthorized(message: USER_WITHDRAWN)로 처리합니다.
4. 카카오 연결 끊기 관련 주의사항
    1. Admin Key는 절대 클라이언트(FE, 모바일 앱)로 노출되면 안 됩니다. (서버 내부에서만 사용)
    2. unlink 요청 실패 시 로깅을 반드시 남깁니다. (재시도 또는 수동 복구를 위해)
    3. KakaoAK 방식은 인증 서버로부터 신뢰받는 요청으로 간주되므로, Admin Key는 안전하게 환경변수로 관리합니다.

## 🔹 가입한 그룹 목록 조회

### **API 명세**

| 요청 | `GET /api/v1/user/groups` |
| --- | --- |
| 권한 | 인증된 사용자 |
| 설명 | access_token을 통해 로그인한 사용자가 가입한 그룹 목록을 조회합니다. |
- 요청 파라미터

| 파라미터 | 설명  | 필수 |
| --- | --- | --- |
| cursor | 마지막 그룹 기준 커서 (’groupName_groupId’ 조합) | 선택 |
| size | 한 페이지에 가져올 개수 | 선택 (기본: 10) |

| 상태 코드 | message  | 설명 |
| --- | --- | --- |
| `200` Ok | SUCCESS | 조회 성공  |
| `400` Bad Request | INVALID_CURSOR_FORMAT | 커서 형식이 잘못됨 |
| `401` Unauthorized | NO_TOKEN / INVALID_TOKEN / TOKEN_EXPIRED / USER_NOT_FOUND / USER_WITHDRAWN | 토큰 없음 / 잘못된 토큰 / 토큰 만료 / 토큰 userId로 유저 찾을 수 없음 / 탈퇴한 유저 |
| `500` Internal Server Error | UNEXPECTED_ERROR | 서버 내부 오류 |

### 처리 로직

1. 공통 인증 처리 수행
    1. 요청은 [🔸 공통 인증 처리]를 거쳐야 합니다.
    2. 인증 실패 시 401 Unauthorized를 반환합니다.
2. 요청 파라미터 검증
    1. size가 지정되지 않은 경우 기본값 10을 사용합니다.
    2. cursor가 전달된 경우, 커서 형식(groupName_groupId)이 올바른지 검증합니다.
        1. 형식 오류 시 400 Bad Request(INVALID_CURSOR_FORMAT)를 반환합니다.
3. 그룹 목록 조회
    1. 로그인한 사용자가 가입한 그룹을 조회합니다.
        1. 그룹 이름은 한글 우선 가나다순(ko_KR) 정렬 후, 영어 그룹을 abc순으로 정렬합니다. (그룹명은 유일합니다.)
    2. 커서가 있는 경우, 커서 이후의 그룹부터 조회합니다.
    3. size만큼의 그룹을 조회합니다.
4. 페이징 정보 구성
    1. 조회한 그룹 리스트를 응답에 포함합니다.
    2. 마지막 항목 기준 nextCursor를 생성합니다.
    3. size만큼 조회되지 않은 경우 hasNext는 false로 설정합니다.
5. 응답
    1. 조회 결과와 페이징 정보를 포함하여 200 OK를 반환합니다.
    2. 조회 결과가 없는 경우에도 200 OK를 반환하며, groups 리스트는 빈 배열([])로 응답합니다.

### 주의사항

1. 모든 사용자는 논리적으로 groupId=1에 포함되어 있습니다. (groupId=1은 공개 그룹으로, 전체 공개로 등록된 투표는 모든 사용자가 조회할 수 있기 위함입니다. 단, 물리적으로 저장되지는 않습니다.) 그룹 목록 조회API에서는 사용자가 직접 가입한 그룹만 조회하는 것이 목적이므로, 공개 그룹은 응답에 포함하지 않습니다.
2. 커서 값(cursor)은 그룹 이름(name)과 groupId를 “_“로 조합하여 생성합니다. (예: 카테부_3)
    1. 그룹 이름은 영어, 한글, 숫자, 공백을 포함할 수 있으며, 특수문자는 허용하지 않습니다.
3. 커서 기반 페이지네이션 특성상, 그룹 이름이나 그룹 ID가 변경되면 정렬 및 커서 조회에 문제가 발생할 수 있습니다.
    1. 그룹 이름 변경은 주의해서 처리해야 하며, 필요 시 별도 고유 정렬 키(예: groupCreatedAt, groupId 조합 등)를 생성하는 것을 고려할 수 있습니다.

## 🔹 가입한 그룹 이름 조회

### **API 명세**

| 요청 | `GET /api/v1/user/groups/names` |
| --- | --- |
| 권한 | 인증된 사용자 |
| 설명 | access_token을 통해 로그인한 사용자가 가입한 그룹 목록을 조회합니다. |
- 요청 파라미터

| 파라미터 | 설명  | 필수 |
| --- | --- | --- |
| cursor | 마지막 그룹 기준 커서 (’groupName_groupId’ 조합) | 선택 |
| size | 한 페이지에 가져올 개수 | 선택 (기본: 10) |

| 상태 코드 | message  | 설명 |
| --- | --- | --- |
| `200` Ok | SUCCESS | 조회 성공  |
| `400` Bad Request | INVALID_CURSOR_FORMAT | 커서 형식이 잘못됨 |
| `401` Unauthorized | NO_TOKEN / INVALID_TOKEN / TOKEN_EXPIRED / USER_NOT_FOUND / USER_WITHDRAWN | 토큰 없음 / 잘못된 토큰 / 토큰 만료 / 토큰 userId로 유저 찾을 수 없음 / 탈퇴한 유저 |
| `500` Internal Server Error | UNEXPECTED_ERROR | 서버 내부 오류 |

### 처리 로직

1. 공통 인증 처리 수행
    1. 요청은 [🔸 공통 인증 처리]를 거칩니다.
    2. 인증 실패 시 401 Unauthorized를 반환합니다.
2. 요청 파라미터 검증
    1. size가 지정되지 않은 경우 기본값 10을 사용합니다.
    2. cursor가 전달된 경우, 커서 형식(groupName_groupId)이 올바른지 검증합니다.
        1. 형식 오류 시 400 Bad Request(INVALID_CURSOR_FORMAT)를 반환합니다.
3. 그룹 이름 목록 조회
    1. 로그인한 사용자가 가입한 그룹 목록을 조회합니다.
        1. 그룹 이름은 한글 우선 가나다순(ko_KR) 정렬 후, 영어 그룹을 abc순으로 정렬합니다. (그룹명은 유일합니다.)
        2. 그룹 ID가 1인 공개 그룹(“공개”)은 항상 첫 번째 페이지의 첫 번째 요소로 포함됩니다. 이후 페이지부터는 공개 그룹을 포함하지 않습니다.
    2. 커서가 있을 경우, 커서 이후의 그룹부터 조회합니다.
    3. size만큼의 그룹을 조회합니다.
4. 페이징 정보 구성
    1. 조회한 그룹 리스트를 응답에 포함합니다.
    2. 마지막 항목을 기준으로 nextCursor를 생성합니다.
    3. size만큼 조회되지 않은 경우 hasNext는 false로 설정합니다.
5. 응답
    1. 조회 결과와 페이징 정보를 포함하여 200 OK를 반환합니다.
    2. 조회 결과가 없는 경우에도 200 OK를 반환하며, groups 리스트는 빈 배열([])로 응답합니다.

### 주의사항

1. 이 API는 그룹 선택 토글 UI에 사용되며, 경량화와 빠른 응답을 위해 그룹 ID와 그룹 이름(name)만 반환합니다.
2. 모든 사용자는 논리적으로 groupId 1(공개 그룹)에 포함되어 있습니다.
    1. “공개” 그룹은 실제 가입 여부와 관계없이 항상 응답에 포함됩니다.
    2. 공개 그룹은 첫 번째 페이지의 첫 번째 요소로만 응답되며, 이후 페이지에서는 포함되지 않습니다.
    3. 커서 값(nextCursor)은 공개 그룹이 아닌 일반 그룹 기준으로 생성합니다.
3. 커서 값(cursor)은 그룹 이름(name)과 groupId를 “_“로 조합하여 생성합니다. (예: 카테부_3)
    1. 그룹 이름은 영어, 한글, 숫자, 공백을 포함할 수 있으며, 특수문자는 허용하지 않습니다.
4. 커서 기반 페이지네이션 특성상, 그룹 이름이나 groupId가 변경되면 커서 위치 계산에 영향을 줄 수 있습니다.
    1. 그룹 이름 변경은 주의해서 관리해야 하며, 필요한 경우 고유 정렬 키를 추가 고려할 수 있습니다.

### 그룹 목록 조회 vs. 그룹 이름 조회

| **항목** | /user/groups | /user/groups/names |
| --- | --- | --- |
| 기능 | 가입한 그룹 전체 조회 | 가입한 그룹 이름만 조회 |
| 공개 그룹 응답 여부 | 제외 (groupId=1 미포함) | 항상 첫 페이지 첫 번째로 포함 |
| 정렬 기준 | 한글 우선 가나다순 → 영어 abc순 (그룹명 유일) | 한글 우선 가나다순 → 영어 abc순 (그룹명 유일) |
| 커서 포맷 | groupName_groupId | groupName_groupId |
| nextCursor 생성 기준 | 가입 그룹 | 가입 그룹 |
| size 기본값 | 10 | 10 |
| 조회 결과 없음 처리 | 200 OK + 빈 배열 | 200 OK + 빈 배열 |