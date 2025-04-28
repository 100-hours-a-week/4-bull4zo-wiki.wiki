# 📤 업로드 도메인

# **1. 배경**

### 1.1. 프로젝트 목표

> MOA 서비스에서 사용자가 투표나 그룹 기능을 이용할 때 필요한 이미지를 업로드할 수 있도록 지원합니다.
안전하고 일관된 파일 업로드 프로세스를 통해 파일 관리 복잡성을 줄이고, 서비스 안정성을 높이는 것을 목표로 합니다.
> 

### 1.2. 문제 정의

> 투표 작성 시 첨부 이미지 업로드, 그룹 생성 시 그룹 프로필 업로드 등 파일 업로드가 필요한 기능이 존재합니다.
파일 업로드는 투표, 그룹 도메인의 책임이 아니라, 별도 업로드 도메인에서 관리해야 파일 처리 흐름이 일관되고 확장성 있게 운영할 수 있습니다.
또한 S3 presigned-url 기반으로 직접 업로드를 수행하고, 임시 저장(temp 폴더) 후 최종 등록 시 실제 폴더로 이동하는 구조를 통해 실패한 파일(좀비 이미지) 문제를 해결해야 합니다.
> 

---

# **2. 설계 및 기술 자료**

### 2.1. 설계 방식 및 이유

1. **보안 강화**
    
    S3 버킷에 대한 직접 접근 권한은 백엔드 서버만 보유합니다. 클라이언트는 presigned-url을 통해서만 제한된 시간 동안 S3에 업로드할 수 있습니다. 이를 통해 버킷 접근 제어를 강화하고, 보안을 높입니다.
    
2. **temp 폴더 구조 운영**
    
    S3 내부적으로 temp 폴더와 실제 저장 폴더(vote, group)가 구분되어 있습니다. 이는 투표 등록 요청이 실패한 경우, 정상적으로 사용되지 않은 ‘좀비 이미지’를 구분하고 삭제하기 위함입니다.
    
3.  **업로드 도메인 분리**
    
    파일 업로드 및 관리 로직은 투표/그룹 비즈니스 로직과 분리하여, 파일 관리의 일관성, 재사용성, 확장성을 높이기 위해 별도 Upload 도메인에서 담당합니다.
    

### 2.2. 업로드 구조

1. 파일 업로드는 S3 presigned-url 방식을 사용합니다.
2. 서버는 FE에 presigned-url과 file-url을 발급합니다.
3. FE는 발급받은 presigned-url로 직접 S3의 temp 폴더에 이미지를 업로드합니다.
4. 투표 생성 또는 그룹 생성/수정 비즈니스 로직 내에서, temp 폴더에 업로드된 파일을 실제 폴더(/vote, /group)로 이동하고, Vote 또는 Group 테이블의 imageUrl 필드를 이동된 경로로 업데이트하는 과정을 함께 처리합니다. (예: temp/uuid.jpg → vote/uuid.jpg)
5. temp 폴더에 남아 사용되지 않은 파일은 S3 Lifecycle Rule을 통해 자동 삭제됩니다.

---

# 3. 고려사항

### 3.1. **목표가 아닌 것**

1. 서버는 presigned-url 발급까지만 수행하며, 파일 업로드 성공 여부를 검증하거나 업로드 완료를 확인하는 기능은 지원하지 않습니다.
2. 사용되지 않은 파일(temp 폴더)은 S3 Lifecycle Rule을 통해 자동 삭제하며, 서버가 직접 삭제하거나 관리하지 않습니다.
3. 업로드 도메인은 파일 업로드 관리만 담당하며, 비즈니스 로직(투표, 그룹 등)은 각 도메인 서비스가 처리합니다.

---

# 4. API

[API 명세서](../MOA%20-%20bull4zo%201d5f8dcb0cd3807b84cad6ac27b146d6/Fullstack%201d5f8dcb0cd380f398dad468d511ad44/API%20%E1%84%86%E1%85%A7%E1%86%BC%E1%84%89%E1%85%A6%E1%84%89%E1%85%A5%201d7f8dcb0cd380ba9938fd84719ba2a2.md) 

<img width="933" alt="image" src="https://github.com/user-attachments/assets/96a68d10-4b81-402d-9168-f58eee9842ec" />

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

## 🔹 이미지 업로드 URL 요청

### **API 명세**

| 요청 | `POST /api/v1/uploads/presigned-url` |
| --- | --- |
| 권한 | 인증된 사용자 |
| 설명 | 클라이언트가 이미지를 업로드할 수 있도록 presigned-url과 file-url을 발급합니다. |

| 상태 코드 | message  | 설명 |
| --- | --- | --- |
| `200` Ok | SUCCESS | presigned-url 발급 성공 |
| `400` Bad Request | INVALID_FILE_NAME | 파일 이름이 유효하지 않거나 누락된 경우 |
| `401` Unauthorized | NO_TOKEN / INVALID_TOKEN / TOKEN_EXPIRED / USER_NOT_FOUND / USER_WITHDRAWN | 토큰 없음 / 잘못된 토큰 / 토큰 만료 / 토큰 userId로 유저 찾을 수 없음 / 탈퇴한 유저 |
| `500` Internal Server Error | UNEXPECTED_ERROR | 서버 내부 오류 |

### 처리 로직

1. 공통 인증 처리 수행
    - [🔸 공통 인증 처리]를 거칩니다.
    - 인증 실패 시 401 Unauthorized를 반환합니다.
2. 요청 파라미터 검증
    1. fileName이 존재하고 유효한지 검사합니다.
    2. 확장자(예: .jpg, .png) 체크 및 금지 확장자 여부를 검사합니다.
    3. 유효성 실패 시 400 Bad Request를 반환합니다.
3. Presigned-URL 생성
    1. UUID로 고유 파일명을 생성합니다. (ex: temp/uuid.extension)
    2. S3에 대해 presigned-url을 생성합니다.
4. 응답
    1. presignedUrl과 fileUrl을 함께 반환합니다.

### 주의사항

1. fileName은 반드시 클라이언트가 업로드할 원본 파일명을 넘겨야 합니다. 서버는 이를 활용해 적절한 확장자를 유지합니다.
2. presigned-url은 오직 파일 업로드 목적으로만 사용할 수 있으며, presigned-url을 통한 읽기/삭제는 허용하지 않습니다.
3. presigned-url은 만료시간(5분) 이후 사용할 수 없습니다.