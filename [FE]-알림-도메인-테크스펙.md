# 배경

## 프로젝트 목표

사용자가 서비스 전반의 활동 내역(댓글, 투표 등)을 실시간으로 확인하고 직관적인 방식으로 소통 흐름을 인지할 수 있도록 하여, 서비스 이용의 연속성과 참여 유도 효과를 강화한다.

# **목표가 아닌 것 (Non-goals) (Optional)**

# 설계 및 기술 자료

## 아키텍처 개요

- **프레임워크/라이브러리:** React(v19) - SPA 최적화 및 추후 SSR 확장성 고려
- **상태관리(State):** Zustand - Boilerplate가 적고 react v19에 맞추처서 SSR에 대한 확장성의 이점
- **UI 컴포넌트:** Shadcn/ui - tailwindcss와의 높은 궁합 + 커스터마이징이 폭넓은 컴포넌트 개발
- **스타일링:** Tailwindcss - 빠른 MVP 개발 + 가벼운 번들 사이즈 + 빠른 렌더링
- **폼(Form) 관리:** React-Hook-From(Zod) - 폼 상태 관리 + 유효성 검증
- **데이터 페칭:** Tanstack Query - 데이터 캐싱 + 세밀한 비동기 흐름 제어 가능

## 주요 페이지 / 컴포넌트 구조

### **페이지(Pages):**

- `/notification` : 알림 페이지
    - **주요기능:** 알림 확인
    - **사용 컴포넌트:**
        - `NotificationList` , `NotificationItem` , `TimeLabel`
        - **부품 컴포넌트:** `Item` , `Label`
    - **데이터 로딩 시점:** 페이지 진입 시 `GET /notifications`  호출
    - **라우팅:**
        - `/notification` → 알림 아이템 클릭 시 → `PATCH  /notifications/{notificationId}/read` 호출  → 알림의 url로 이동
    - **세부 동작:**
        - y축 무한 스크롤로 알림 확인 가능
        - 알림은 최근 30일까지의 데이터만 보여진다.
        - 알림 클릭 시 관련 url로 이동
        - 확인 한 알림은 배경 강조 제거

### 주요 컴포넌트

- `NotificationList` : 알림의 리스트 컴포넌트
    - **개요**
        - **역할:** `/notification` 의 알림 리스트
        - **디자인 시안:** `NotificationItem` 가 y축 방향으로 정렬된 레이아웃
    - **Props & Interface**
        
        ```tsx
        interface NotificationList {
        	notifications: NotificationItem[]
        }
        ```
        
        - `notifications`  : NotificationItem 배열
    - **내부 상태 & 이벤트**
        - y축 무한 스크롤로, 20개씩 호출 진행
    - **사용 예시**
        
        ```tsx
        <NotificationList {...notifications} />
        ```
        
    - **에러 처리 / 엣지 케이스**
        - 그룹 배열이 빈 배열일 경우, Empty 상태 UI 추가
    - **StoryBook**
        - default: 1개의 댓글이 존재하는 skeleton
        - long: 스크롤이 발생할 정도로 많은 댓글(40개)의 댓글이 존재하는 케이스
- `NotificationItem` : 단일 댓글 컴포넌트
    - **개요**
        - **역할:** `NotificationList` ****에 사용될 댓글 컴포넌트
        - **디자인 시트:** 댓글 내용, 생성 시간, 읽음 여부가 포함된 레이아웃
    - **Props & Interface**
        
        ```tsx
        interface NotificationItem {
          id: Long
          type: enum(댓글, 투표, 알림)
          content: string
          read: Long
          redirectUrl: string
          createdAt: string
        }
        ```
        
        - `id`  : 알림 ID
        - `type` : 알림 유형
        - `content` : 알림 내용
        - `read` : 읽음 여부 (0: 읽지 않음, 1: 읽음)
        - `redirectUrl` : 알림 자원 경로
        - `createdAt` : 생성 시간
    - **내부 상태 & 이벤트**
        - 알림 클릭시 `read` 가 1로 변하고, `redirectUrl` 로 화면이 이동한다.
    - **사용 예시**
        
        ```tsx
        import React from 'react'
        
        interface NotificationList {
        	notifications: NotificationItem[]
        }
        
        const NotificationList: React.FC<NotificationList> = ({ notifications }) => {
          return (
            <div>
              {notifications.map((notification) => (
                <NotificationItem
                  key={notification.id}
                  id={notification.id}
                  type={notification.type}
                  content={notification.content}
                  read={notification.read}
                  redirectUrl={notification.redirectUrl}
                  createdAt={notification.createdAt}
                />
              ))}
            </div>
          )
        }
        
        export default NotificationList
        
        ```
        
    - **에러 처리 / 엣지 케이스**
        - 알림의 `redirectUrl` 이 존재하지 않을 경우, 경고 페이지 표시 이후, 이전으로 이동
    - **StoryBook**
        - default: 기본 투표 생성 skeleton
        - comment: 투표내 댓글 알림 케이스
        - createError: 투표 생성 실패 알림 케이스
        - top: 인기 투표 알림 케이스

### 상태 관리 전략

- **Global State (Zustand Stores)**
- **Local State**
- **Server Cache State (Tanstack Query)**
    - 알림 조회 리스트 `GET /notifications` - stableTime 0, cachTime: 15분 refetchWindowFocuse: true

### API 연동

- **호출할 백엔드 API 목록: (백엔드 테크 스펙 참조)**
    - `GET /notifications` - 알림 조회
    - `PATCH  /notifications/{notificationId}/read` : 알림 읽음 처리
- **API 호출 처리**
    - `axios` 사용
    - API 요청/응답 상태에 따른 로딩 인디케이터(Spinner, Skeleton UI) 표시
    - API 오류 발생 시 사용자에게 하단 토스트메세지로 표시

### 라우팅

- react의 `react-router-dom` 를 통한 라우팅
- 로그인 정보가 없을 경우, 접근 불가
- 알림 클릭 시 관련 자원의 url로 이동

# **이외 고려사항들 (Other Considerations) (Optional)**

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

# **용어 정의 (Glossary) (Optional)**