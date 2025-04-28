# 배경

## 프로젝트 목표

사용자가 로그인 기반의 그룹 서비스인 MOA를 원활하게 이용할 수 있도록 공통 UI 및 인증 흐름을 표준화하고, 전역 상태 관리와 캐싱 전략을 최적화하여 사용자 경험(UX)을 개선하고 프론트엔드 성능 및 개발 효율성을 향상시킨다.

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

### 주요 부품 컴포넌트

**개요:** 공통 UI 패턴을 재사용하고, 특성에 맞게 확장이 가능하도록 설계된 기본 단위 컴포넌트

- `Button` : 공통 버튼 컴포넌트
    - **역할:** 모든 파생될 버튼 컴포넌트의 최상위 부모 컴포넌트
    - **디자인:** shadcn을 통한 디자인 패턴 이용
    - **기능:** 사이즈, 상태, 이벤트를 옵션으로 제어할 수 있으며 다양한 버튼으로 확장이 가능
- `Icon` : 아이콘 렌더링 컴포넌트
    - **역할:** 이미지, 아이콘 처리를 위한 컴포넌트
    - **기능:** SVG, 이미지 렌더링 및 사이즈 커스터마이징 지원
- `Toast` : 사용자 알림용 컴포넌트
    - **역할:** 토스트 메시지로 사용자 알림
    - **디자인**: shadcn의 toast 컴포넌트 디자인 패턴 사용
    - **기능**: 성공, 실패 등의 상황에 따라 확장이 가능한 기본 단위 컴포넌트
- `Modal` : 사용자 모달 컴포넌트
    - **역할:** 사용자 입력을 받기 위한 모달 표시
    - **디자인:** 배경이 어두워지고, 가운데 표시된 모달
    - **기능:** 값 입력, 버튼 클릭 등의 이벤트를 처리하며, 내용에 따라 확장 가능
- `Card` : 카드 컴포넌트
    - **역할:** 카드형태의 데이터 제공을 위한 컴포넌트
    - **디자인:** 사각형 구조로 일정 영역을 차지하며, 콘텐츠를 구분하여 제공
    - **기능:** 콘텐츠, 디자인, 인터랙션에 따라 유연하게 확장 가능
- `Label` : 라벨 컴포넌트
    - **역할:** 입력 필드, 버튼 등과 함께 설명 텍스트를 표시하는 컴포넌트
    - **디자인:** 기본 폰트 스타일과 정렬, 폼 요소와의 간격을 고려한 디자인
    - **기능:** 연결된 컴포넌트와 함께 동작하며, 데이터에 따라 확장이 가능한 기본 컴포넌트
- `Item` : 항목 표시 컴포넌트
    - **역할:** 리스트, 메뉴, 드롭다운 등의 항목을 렌더링하기 위한 기본 컴포넌트
    - **디자인:** Hover, Active, Selected 등의 상태를 명확히 표현할 수 있는 스타일 적용
    - **기능:** 항목별 이벤트 핸들링 및 데이터 연결이 가능하도록 확장 가능
- `Input` : 입력 필드 컴포넌트
    - **역할:** 텍스트, 숫자, 이메일 등 다양한 타입의 사용자 입력을 받기 위한 컴포넌트
    - **디자인:** 기본 테두리, 포커스 스타일, 플레이스홀더 스타일을 갖춘 폼 입력 요소
    - **기능:** 유효성 검사, 입력 타입, 포맷 등에 따라 옵션 확장이 가능하며, 폼 라이브러리와의 연결 필수
- `Dropdown` : 드롭다운 메뉴 컴포넌트
    - **역할:** 목록 중 하나를 선택하거나, 선택지 제공을 위한 기본 메뉴 컴포넌트
    - **디자인:** 버튼 클릭 시 하단에 펼쳐지는 형태로 스타일링 제공
    - **기능:** 단일 선택, 다중 선택, 검색 기능 등 추가 기능에 따라 확장이 가능한 기본 단위 컴포넌트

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

# **이외 고려사항들 (Other Considerations) (Optional)**

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

# **용어 정의 (Glossary) (Optional)**