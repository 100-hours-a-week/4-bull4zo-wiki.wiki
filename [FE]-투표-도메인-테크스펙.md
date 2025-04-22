## 주요 페이지 / 컴포넌트 구조

### **페이지(Pages):**

- `/vote` : 투표 페이지
    - **주요기능:** 스와이핑 투표, 그룹 선택
    - **사용 컴포넌트:**
        - `VoteCard` , `DateLabel` , `GroupSelector` , `LoadingCard` , `NoVoteAvailableModal` , `VoteEndModal` , `LoginReqiredModal` , `Tutorial` 등
    - **데이터 로딩 시점:** 페이지 진입 시  `GET /group` → `GET /votes?page=10` , `GET /notification` 을 병렬 호출
    - **라우팅:**
        - `/vote`  → (로그인 모달 “확인” 클릭 시) → `/login`
        - `/vote`  → (네비게이션 바 클릭 시) → `/vote, /make, /research, /my` 로 이동
    - **세부 동작:**
        - 로그인 정보 없는 상태라면, 3회 스와이핑 이후 `LoginReqiredModal` 표시
- `/vote/make` : 투표 등록 페이지
    - **주요기능:** 투표 등록
    - **사용 컴포넌트:**
        - `GroupSelector` , `VoteCreateForm` , `VoteInput` , `VoteImageButton` , `HelperText` , `SumbitButton` , `Canlendar` , `VoteCard` 등
    - **데이터 로딩 시점:** 페이지 진입 시 `GET /group` 을 호출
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
        - 만약 페이지를 벗어나면 이전까지 batch된 데이터까지만 투표요청을 호출한다.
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
          id: Long
          content: string
          author: string
          endAt: string
        }
        ```
        
        - `id` : 투표의 ID
        - `content` : 투표의 내용
        - `author` : 투표의 작성자
        - `endAt` : 투표의 종료시간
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
        const props = {
        	"id": 1,
        	"content": "에어컨 끄나요?",
        	"author": "kevin",
        	"endAt": "2025-04-21T23:59:59Z"
        }
        
        <VoteCard {...props} />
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
          image?: File
          endAt: string
        }
        ```
        
        - `groupId` : 투표를 생성하는 그룹의 ID
        - `content` : 투표의 내용
        - `image` : 투표에 등록할 이미지 파일 (선택 사항)
        - `endAt` : 투표 종료 날짜
    - **내부 상태 & 이벤트**
        - `React Hook Form` 사용
        - “등록” 버튼 클릭시 모든 데이터의 유효성 검사 진행
        - “등록” 버튼 클릭 시 투표 확인 모달이 나타나고, 한 번더 “등록” 클릭 시 최종적으로 생성 진행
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
    - **StoryBook**
        - default: 데이터가 없는 skeleton
        - pass: 데이터가 모두 존재하는(이미지 포함) 케이스

### 상태 관리 전략

- **Global State (Zustand Stores)**
    - `useVoteBatchStore` - 선택한 그룹 ID, 투표 정보 (투표 ID, 선택한 값)
    - `useTutorialStore` - 튜토리얼 진행 여부, 튜토리얼 스킵 체크 여부
        - useTutorialStore이 null 이면 첫 방문자로 가정하고 튜툐리얼 노출
- **Local State**
    - 현재 투표 인덱스 (currentIndex)
    - 스와이프 방향 판단 상태 (swipeDirection)
    - 모달 상태 (modal)
- **Server Cache State (Tanstack Query)**
    - 그룹 내 진행 중인 투표 조회  `GET /votes?page=10` - staleTime 1분, refetchOnMount: true

### API 연동

- **호출할 백엔드 API 목록: (백엔드 테크 스펙 참조)**
    - `GET /group` : 그룹 목록 조회
    - `GET /votes?page=10` : 그룹별 진행 중인 투표 조회
    - `POST /votes/participate` : 투표별 참여 반영
    - `POST /votes` : 투표 생성
- **API 호출 처리**
    - `axios` 사용
    - API 요청/응답 상태에 따른 로딩 인디케이터(Spinner, Skeleton UI) 표시
    - 그룹별 진행 중인 투표가 없다면 `NoVoteAvailableModal` 모달 표시
    - API 오류 발생 시 사용자에게 하단 토스트메세지로 표시

### 라우팅

- Vite의 `vite-plugin-next-react-router` 를 통한 동적 라우팅
- `/vote` 접근 시
    - 로그인 X → 3회 스와이핑 → `LoginRequiredModal`
    - 로그인 O → 선택한 그룹에 맞게 스와이핑
- `스와이핑` 동작
    - 5개 참여 시 배치처리로 한번에 `POST /votes/participate` 호출
    - 5개 이전에 페이지 이동 시 참여한 개수 만큼 `POST /votes/participate` 호출
    - 참여할 투표가 없을 경우 `NoVoteAvailableModal` 모달 표시