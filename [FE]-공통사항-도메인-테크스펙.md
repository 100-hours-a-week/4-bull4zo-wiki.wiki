# 1. 공통사항 도메인 테크스펙

# 배경

## 프로젝트 목표

사용자가 로그인 기반의 그룹 서비스인 MOA를 원활하게 이용할 수 있도록 공통 UI 및 인증 흐름을 표준화하고, 전역 상태 관리와 캐싱 전략을 최적화하여 사용자 경험(UX)을 개선하고 프론트엔드 성능 및 개발 효율성을 향상시킨다.

---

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

- `공통 사항` : 로그인 페이지 제외, 모든 페이지 적용 사항
    - **사용 컴포넌트:** `Header` , `Navigation` , `LoginPrompModal` , `GroupSelector` , `SocialButton`
        - **부품 컴포넌트:** `Icon` , `Button` , `Toast` , `LoginButton` , `Modal`
    - **데이터 로딩 시점:** 모든 페이지에서 로그인을 요구 하기 때문에, `GET /auth/login/kakao` 진행, 만약 실패하면 `GET /auth/token/refresh` 을 진행
    - **세부 동작:**
        - 로그인 정보 없이, 네비게이션 바 클릭 시 `LoginPrompModal` 표시
- `/login` : 로그인 페이지
    - **주요 기능:** 로그인 기능
    - **사용 컴포넌트:** `LoginButton`
        - **부품 컴포넌트:** `Toast` , `Button`
    - **라우팅:**
        - `/login` → (사용자가 ‘카카오 로그인’ 클릭 시) → 로그인 or 회원가입 → `/vote`
        - `/login` → (사용자가 ‘로그인 없이 둘러보기’ 클릭 시) → `/vote`

### 주요 컴포넌트

- `Header` : 헤더 컴포넌트
    - **개요**
        - **역할:** 로그인을 제외한 모든 화면에 보여지게 될 헤더 컴포넌트
        - **디자인 시안:** 로고, 로그인 버튼 or 알림 버튼이 포함된 레이아웃
    - **내부 상태 & 이벤트**
        - 만약 로그인 정보가 존재한다면 `GET /notification` 을 통해 알림 조회
        - 알림에 읽지 않은 알림이 포함되어 있다면 오른쪽 알림 아이콘을 `읽지 않음` 아이콘으로 변경
        - 로그인 정보가 없다면, “로그인” 버튼 표시
    - **StoryBook**
        - **Default:** 로그인이 되지 않은 로고와 로그인버튼이 존재하는 케이스
        - **After:** 로그인이 완료되어 로그인 버튼 대신 알림버튼이 보이는 케이스
- `Navigation` : 네비게이션 컴포넌트
    - **개요:**
        - **역할:** 로그인을 제외한 모든 화면에 보여지게 될 네비게이션 컴포넌트
        - **디자인 시안:** Home, Make, Research, Me 버튼이 포함된 레이아웃
    - **StoryBook**
        - **Default**: 일반적인 케이스
- `LoginPrompModal` : 로그인 필요 안내 모달
    - **개요:**
        - **역할:** 로그인 정보 없이 `Home` 제외 다른 네비게이션 클릭 시 나타나는 모달
        - **디자인 시안:** 카드 형태에 로그인 안내 텍스트와 로그인 버튼 레이아웃
    - **StoryBook**
        - **Default**: 일반적인 케이스
- `GroupSelector` : 그룹 선택 컴포넌트
    - **개요:**
        - 역할: 내 정보를 바탕으로 소속된 그룹들을 리스트로 보여주고 선택이 가능한 컴포넌트
        - 디자인 시안: 소속된 그룹이 드롭다운 버튼으로 보여지고, 최대 5개까지 한번에 보여짐
    - **내부 상태 & 이벤트**
        - 그롭다운 변경에 따라 현재 선택된 그룹 값 변경
    - **사용 예시**
        
        ```tsx
        <GroupSelector />
        ```
        
    - **에러 처리 / 엣지 케이스**
        - 로그인된 유저 정보가 없을 경우, 나타나지 않으며 그룹 검색을 진행하지 않는다.
    - **StoryBook**
        - default: 드롭다운 박스 케이스
        - click: 드롭다운이 펼쳐진 케이스

### 상태 관리 전략

- **Global State (Zustand Stores)**
    - `useUserStore` - 로그인 여부, accessToken
        
        ```tsx
        interface useUserStore {
        	isLogin: boolean
        	accessToken: string
        	setIsLogin: (isLogin: boolean) => void
        	setAccessToken: (token: string) => void
        	logout: () => void
        }
        ```
        
        - 소셜 로그인 진행 이후 API가 호출된 이후 즉시 저장된다.
    - `useGroupStore` - 현재 선택된 그룹 ID, 소속된 전체 그룹 목록
        
        ```tsx
        interface useGroupStore {
          id: Long
        	groups: {
        		id: Long
        		name: string
        	}[]
        	setId: (id: Long) => void
        	setGroups: (groups: {id: Long, name: string}[]}) => void
        	reset: () => void // id를 1(전체)로 초기화
        }
        ```
        
        - 로그인이 진행되면, 이후 즉시 호출되어 캐싱되고, 저장된다.
        - 선택한 그룹의 기본값은 1로 `전체`  에 해당한다.
            - 이 그룹은 모든 사용자가 기본적으로 포함된 그룹이다.
    - `useNavigationStore` - 현재 선택한 탭
        
        ```tsx
        interface useNavigaionStore {
        	tab: enum(home, make, research, my)
        	setTab: (tab: enum) => void
        	reset: () => void // 기본인 Home으로 변경
        } 
        ```
        
        - 초기값은 `home` 이고, 탭에서 클릭에 따라 변경된다.
- **Server Cache State (Tanstack Query)**
    - 그룹 목록 조회 `GET /groups/mine/names` - staleTime 15분, cacheTime 30분
    - 로그인 `GET /login` - staleTime 0분, refetchOnMount: true, 15분마다 자동 재호출
    - 알림 정보 `GET /notification` - staleTime 1분, refetchWindowFocus: true, 1분마다 재호출

### API 연동

- **호출할 백엔드 API 목록: (백엔드 테크 스펙 참조)**
    - `GET /auth/login/kakao` : 로그인
    - `GET /auth/token/refresh` : 리프레쉬 토큰으로 accessToken 재발급
    - `GET /groups/mine/names` : 가입 된 그룹 이름 조회
    - `GET /notification` : 알림 목록 조회
- **API 호출 처리**
    - `axios` 사용
    - API 요청/응답 상태에 따른 로딩 인디케이터(Spinner, Skeleton UI) 표시
    - API 오류 발생 시 사용자에게 하단 토스트메세지로 표시

### 라우팅

- react의 `react-router-dom` 를 통한 라우팅
- 인가 정보 없이 `/home` 과 `/login` 을 제외한 페이지 접근 시 `LoginPrompModal` 표시