# 배경

## 프로젝트 목표

사용자가 스와이프 인터랙션 기반의 직관적인 투표 참여를 통해 즐겁고 쉽게 의견을 표현할 수 있도록 하며, 그룹 기반 투표 시스템의 UX 경험을 향상시키고 프론트엔드의 성능 및 개발 생산성을 극대화한다.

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

- `/vote` : 투표 페이지
    - **주요기능:** 스와이핑 투표, 그룹 선택
    - **사용 컴포넌트:**
        - `VoteCard` , `DateLabel` , `GroupSelector` , `LoadingCard` , `NoVoteAvailableModal` , `VoteEndModal` , `LoginReqiredModal` , `Tutorial` , `TimeLabel`
        - **부품 컴포넌트:** `Card` , `Label` , `Modal` , `Toast`
    - **데이터 로딩 시점:** 페이지 진입 시  `GET /groups/mine/names` → `GET /votes` , `GET /notification` 을 병렬 호출
    - **라우팅:**
        - `/vote`  → (로그인 모달 “확인” 클릭 시) → `/login`
        - `/vote`  → (네비게이션 바 클릭 시) → `/vote, /make, /research, /my` 로 이동
    - **세부 동작:**
        - 로그인 정보 없는 상태라면, 3회 스와이핑 이후 `LoginReqiredModal` 표시
- `/vote/create` : 투표 등록 페이지
    - **주요기능:** 투표 등록
    - **사용 컴포넌트:**
        - `GroupSelector` , `VoteCreateForm` , `VoteInput` , `VoteImageButton` , `HelperText` , `SumbitButton` , `Canlendar` , `VoteCard`
        - **부품 컴포넌트:** `Card` , `Button` , `Input` , `Label`
    - **데이터 로딩 시점:** 페이지 진입 시 `GET /groups/mine/names` 을 호출
    - **라우팅:**
        - `/votes/create` → (”등록”버튼 클릭 시) → `VoteCard` 미리보기 모달로 표시 → (”등록” 버튼 클릭 시) → `vote/research` 로 이동

### 주요 컴포넌트

- `voteSection` : 투표 동작 컴포넌트
    - **개요**
        - **역할:** `/vote` 에서 중앙에 배치될 투표 동작 영역
        - **디자인 시안**: 투표 카드, 스와이프 인터렉션 레이아웃
    - **Props & Interface**
        
        ```tsx
        interface VoteListProps {
        	votes: VoteProps[]
        }
        ```
        
        - `votes` : 투표 목록 배열
    - **내부 상태 & 이벤트**
        - 현재 선택중인 그룹의 데이터가 변경되면 다시 데이터 호출이 진행된다.
        - 5개의 투표를 참여할때 까지 batch로 관리하고 5개마다 투표요청을 호출한다.
        - 만약 페이지를 벗어나면 5개 미만이라도 투표요청 호출
    - 사용 예시
        
        ```tsx
        <VoteSection votes={votes} />
        ```
        
    - **에러 처리 / 엣지 케이스**
        - 불러올 투표가 없을 경우 `NoVoteAvailableModal` 모달 표시
        - 그룹별 투표 데이터 로딩 중에는 `LoadingCard` 모달 표시
    - **Stroybook**
        - default: 기본적인 투표가 보이는 화면
        - right: 오른쪽 스와이핑 케이스
        - left: 왼쪽 스와이핑 케이스
        - top: 위쪽 스와이핑 케이스
- `voteCard` : 투표 카드 컴포넌트
    - **개요**
        - **역할:** `/vote` 에서 실제로 스와이핑이 동작할 카드 컴포넌트
        - **디자인 시안:** 로고, 로그인 버튼 or 알림 버튼이 포함된 레이아웃
    - **Props & Interface**
        
        ```tsx
        interface VoteProps {
          voateId: Long
          groupId: Long
          authorNickname: string
          content: string
        	createdAt: string
        	closedAt: string
        	adminVote: Long
        	voteType: enum(USER, AI, EVENT)
        }
        ```
        
        - `voteId`  : 투표의 ID
        - `groupd` : 투표가 생성된 그룹의 ID
        - `authorNickname` : 투표 생성자의 닉네임
        - `content` : 투표의 내용
        - `createdAt` : 투표의 생성 시간
        - `closedAt` : 투표 종료 시간
        - `adminVote` : 관리자 투표의 여부 (0: 일반, 1: 관리자)
        - `voteType` : 투표의 성격 (USER, AI, EVENT)
    - **내부 상태 & 이벤트**
        - 스와이핑 방향에 따른 투표 데이터를 내부 배열로 저장
            
            ```tsx
            [
            	{
            		voteId: Long,
            		select: (찬성 | 반대 | 거절)
            	}
            ]
            ```
            
        - 종료시간의 시간 데이터를 정해진 포멧에 맞게 변경
    - **사용 예시**
        
        ```tsx
        import VoteCard from '@/components/vote/VoteCard';
        
        const votes = [
        		{
        	      "voteId": 123,
        	      "groupId": 1,
        	      "authorNickname": "MOA AI"
        	      "content": "오늘 야식?",
        	      "imageUrl": "https://s3....",
        	      "createdAt": "2025-04-20T12:00:00",
        	      "closedAt": "2025-04-21T12:00:00",
        	      "adminVote": 0,
        	      "voteType": "AI"
        	    },
        	    ...
        	  ],
        }
        
        function VoteSection({ votes }) {
          return (
            <div>
              {votes.map((vote) => (
                <VoteCard
                  key={vote.id}
                  id={vote.id}
                  content={vote.content}
                  author={vote.author}
                  endAt={vote.endAt}
                />
              ))}
            </div>
          );
        }
        
        ```
        
    - **에러 처리 / 엣지 케이스**
        - 다음 투표가 없는 경우, `VoteEndModal` 모달 표시
    - **StoryBook**
        - default: 기본적인 케이스
        - Long Content: content가 255인 케이스
        - Time: 날짜 포멧에 따른 케이스
- `VoteCreateForm` : 투표 등록 폼
    - **개요**
        - **역할:** 투표 등록을 위한 폼
        - **디자인 시트:** 투표 등록 데이터 리스트 (투표 내용, 종료 시간, 이미지) 레이아웃
    - **Props & Interface**
        
        ```tsx
        interface VoteCreateFormProps {
          groupId: string
          content: string 
          imageUrl?: string
          closedAt: string
        }
        ```
        
        - `groupId` : 투표를 생성하는 그룹의 ID
        - `content` : 투표의 내용
        - `imageUrl` : 투표에 등록할 이미지의 URL
        - `closedAt` : 투표 종료 날짜
    - **내부 상태 & 이벤트**
        - `React Hook Form` 사용
        - “등록” 버튼 클릭시 모든 데이터의 유효성 검사 진행
            - `content` 가 최소 2자 ~ 최대 255자 이하의 문자열이어야 한다.
            - `imageUrl` 이 문자열 형식이어야 한다.
            - `closedAt` 이 현재 시간 기준으로 최소 1시간 이후의 시간이어야 한다.
            - 통과 후 `reset()` 진행
        - “등록” 버튼 클릭 시 투표 확인 모달이 나타나고, 한 번더 “등록” 클릭 시 최종적으로 생성 진행
            - `GET /image/presigned-url` 로 이미지 url을 받아서 `POST /votes` 요청 진행
    - **사용 예시**
        
        ```tsx
        import React from 'react'
        import VoteCreateForm from '@/components/VoteCreateForm'
        
        const VoteMakePage = () => {
          return (
            <main>
              <h1>투표 만들기</h1>
              <VoteCreateForm />
            </main>
          )
        }
        
        export default VoteMakePage
        
        ```
        
    - **에러 처리 / 엣지 케이스**
        - 생성을 요청하고, 실패 시 토스트메세지 안내 및 알림으로 안내
        - 입력 유효성 검사 실패시 헬퍼 텍스트 표시
        - 투표가 생성 실패해서, `/research` 에서 재 생성으로 접근하면 이전 실패 데이터를 덮어씌워 수정 진행
    - **StoryBook**
        - default: 데이터가 없는 skeleton
        - pass: 데이터가 모두 존재하는(이미지 포함) 케이스

### 상태 관리 전략

- **Global State (Zustand Stores)**
    - `useVoteBatchStore` - 선택한 그룹 ID, 투표 정보 (투표 ID, 선택한 값)
        
        ```tsx
        interface useVoteBatchStore {
        	groupID: string
        	selectVotes: {
        		voteID: Long
        		voteChoice: enum(찬성, 반대, 기권)
        	}[]
        	setGroupId: (id: string) => void
          addVote: (vote: { voteId: string, voteChoice: string }) => void
          submitVotes: () => Promise<void>
          resetVotes: () => void
        }
        ```
        
        - 현재 선택된 그룹으로 화면 접근 시 초기 생성됩니다.
        - 그룹이 변경되면 이전 데이터는 자동으로 요청이 발생하고, 그룹 ID가 바뀐 상태로 초기화됩니다.
    - `useTutorialStore` - 튜토리얼 진행 여부, 튜토리얼 스킵 체크 여부
        
        ```tsx
        interface useTutorialStore {
          tutorial: boolean
          tutorialSkip: boolean
          setTutorial: (value: boolean) => void
          setTutorialSkip: (value: boolean) => void
        }
        ```
        
        - useTutorial이 null 이면 첫 방문자로 가정하고 튜툐리얼 노출
        - tutorialSkip이 true면 7일 동안 튜토리얼 노출 스킵
- **Local State**
    - 현재 투표 인덱스 (currentIndex)
    - 스와이프 방향 판단 상태 (swipeDirection)
    - 모달 상태 (modal)
- **Server Cache State (Tanstack Query)**
    - 그룹 내 진행 중인 투표 조회  `GET /votes` - staleTime 0, refetchOnMount: true

### API 연동

- **호출할 백엔드 API 목록: (백엔드 테크 스펙 참조)**
    - `GET /groups/mine/names` : 그룹 목록 조회
    - `GET /votes` : 그룹별 진행 중인 투표 조회
    - `POST /votes/participate` : 투표별 참여 반영
    - `POST /votes` : 투표 생성
    - `GET /image/presigned-url` : 이미지 업로드 후 URL 요청
    - `PUT /votes/{voteID}` : 투표 수정
- **API 호출 처리**
    - `axios` 사용
    - API 요청/응답 상태에 따른 로딩 인디케이터(Spinner, Skeleton UI) 표시
    - 그룹별 진행 중인 투표가 없다면 `NoVoteAvailableModal` 모달 표시
    - API 오류 발생 시 사용자에게 하단 토스트메세지로 표시

### 라우팅

- react의 `react-router-dom` 를 통한 라우팅
- `/vote` 접근 시
    - 로그인 X → 3회 스와이핑 → `LoginRequiredModal`
    - 로그인 O → 선택한 그룹에 맞게 스와이핑
- `스와이핑` 동작
    - 5개 참여 시 배치처리로 한번에 `POST /votes/participate` 호출
    - 5개 이전에 페이지 이동 시 참여한 개수 만큼 `POST /votes/participate` 호출
    - 참여할 투표가 없을 경우 `NoVoteAvailableModal` 모달 표시

### 폼 처리 및 유효성 검증

- React Hook Form을 사용해 폼 상태 관리 및 유효성 검증 로직 구현
    - `VoteCreateForm` 에서 폼을 정의할 때 `useForm()`  훅을 최상단에서 정의하고, `zodResolver` 를 통해 Zod 스키마와 연결
- 유효성 검증 로직
    - 클라이언트
        - React Hook Form의 `register` 에 `Zod` 의 스키마 검증 라이브러리를 연동해 `resolver` 형태로 적용한다.
    - 서버
        - 데이터가 유효하지 않을 경우 API 에러 400으로 반환
        - 프론트엔드는 에러를 받아서 토스트메세지로 표시
- 실시간 유효성 검증 및 제출 시 최종 검증
    - 사용 시점: `onChange` , `onSubmit` 시점에 동작
    - 오류 발생: 각 필드 하단에 표시
- 필드별 유효성 제약 조건
    - `VoteCreateForm`
        - `content` : 최소 2자 ~ 최대 255자 이하의 문자열이어야 한다.
        - `imageUrl` : 문자열 형식이어야 한다.
        - `closedAt` : 현재 시간 기준으로 최소 1시간 이후의 시간이어야 한다.

# **이외 고려사항들 (Other Considerations) (Optional)**

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

# **용어 정의 (Glossary) (Optional)**