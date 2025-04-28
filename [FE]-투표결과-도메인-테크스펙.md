# 배경

## 프로젝트 목표

사용자가 본인이 참여하거나 생성한 투표의 결과를 쉽게 확인하고, 다른 사람들의 선택과 의견을 시각적으로 비교할 수 있는 경험을 제공하여, 투표 후 피드백 루프를 완성하고 서비스의 재참여율과 몰입도를 높인다.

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

- `/research` : 투표 결과 페이지
    - **주요기능:** 그룹별 인기 TOP3 투표 조회, 참여한 투표, 생성한 투표
    - **사용 컴포넌트:**
        - `VoteResearchList` , `VoteResearchCard` , `VoteReCreateModal` , `TimeLabel`
        - **부품 컴포넌트:** `Modal` , `Label` , `Card`
    - **데이터 로딩 시점:** 페이지 진입 시 `GET /votes/top` , `GET /votes/participated` , `GET /votes/mine` 병렬 호출
    - **라우팅:**
        - `/research` → 카드 아이템 클릭 → `/research/{id}` 로 이동
    - **세부 동작:**
        - TOP3 호출 데이터가 없다면 “조용한 하루였어요!” 한 개의 카드로 대체해서 표시
        - 만든 투표에서 생성 “실패” 한 투표의 경우 클릭 시 `VoteReCreateModal` 모달 표시
            - “확인” 클릭 시 `/vote/make` 로 기존 데이터와 함께 이동
            - “삭제” 클릭 시 실패 데이터 삭제
- `/research/{id}` : 투표 상세 조회 페이지
    - **주요기능:** 투표 결과 상세 조회, 댓글 기능
    - **사용 컴포넌트:**
        - `VoteResultInfo` , `VoteHideModal` , `VoteDeclarationModal` , `CommentList` , `CommentItem` , `CommentInputForm` , `ReportModal` , `DropDownModal`
        - 부품 컴포넌트: `Modal` , `Item` , `Toast` , `Icon` , `Button`, `Label`
    - **데이터 로딩 시점:**
        - 투표 종료 이후 → `GET /votes/{votedId}/result` , `GET /votes/{voteId}/comments` 로 상세 결과와 댓글 데이터 호출
        - 투표 종료 이전 → `GET /votes/{voteId}` 호출
    - **라우팅:**
        - “뒤로가기” 아이콘 클릭시 뒤로 이동

### 주요 컴포넌트

- `VoteResearchList` : 투표 결과 리스트
    - **개요**
        - **역할:** `/research` 에서 위아래 보여질 결과 리스트
        - **디자인 시안**: 투표 Item의 리스트
    - **Props & Interface**
        
        ```tsx
        interface VoteListProps {
        	voates: VoteResearchProps[]
        }
        ```
        
        - `votes` : 투표 결과 배열
    - **내부 상태 & 이벤트**
        - TOP3의 경우 매일 09:00를 기준으로 새로 호출되어 변경된다.
        - TOP3의 경우 랭킹과 랭킹 집계 기간, `votes` 와 함께 전달된다.
    - 사용 예시
        
        ```tsx
        <VoteResearchList votes={VoteResearchProps} />
        ```
        
    - **에러 처리 / 엣지 케이스**
        - 불러올 투표 TOP 결과가 없을 경우 투표가 없다는 내용의 단일 카드로 대체
        - 내가 만든 투표가 생성에 실패한 경우, 클릭시 `VoteReCreateModal` 모달 표시
    - **Stroybook**
        - default: 참여한 투표가 보이는 skeleton
        - Top3: Top3에서의 투표 리스트 케이스
        - long: 참여한 투표가 많아서 y축 스크롤이 발생한 케이스
- `VoteResearchCard` : 투표 결과 카드 컴포넌트
    - **개요**
        - **역할:** `/research` List안에 보여질 카드 Item 컴포넌트
        - **디자인 시안:**
            - 참여한 투표: 1층에 제목, 2층에 종료 시간, 3층에 진행 상태 or 투표 결과 막대 그래프
            - 생성한 투표: 1층에 제목 + 생성 성공 여부, 2층에 종료 시간, 3층에 완료된 경우 결과
    - **Props & Interface**
        
        ```tsx
        interface VoteResearchProps {
          voteId: Long
        	groupId: Long
          content: string
        	closedAt: string
          research?: [
        		{
        			optionNumber: Long
        			count: Long
        			ratio: Long
        		}
        		...
        	]
        }
        ```
        
        - `voteid` : 투표 결과의 ID
        - `groupId` : 투표가 존재하는 그룹 ID
        - `content` : 투표의 내용
        - `closedAt` : 투표 종료 시간
        - `results`  : 투표 결과 (Option)
            - `optionNumber` : 항목 번호 (1: Yes, 2: No)
            - `count` : 투표 수
            - `ratio` : 항목 비율 (0~100%)
    
    - **내부 상태 & 이벤트**
        - 카드 클릭 시 결과 상세 페이지 `research/{id}` 로 이동
        - `검토중` 상태의 카드는 클릭 시 부적절한 내용 필터링 AI 동작 안내 표시
        - `생성실패`  상태의 카드는 클릭 시 “재생성 or 삭제” 모달 표시
            - “재성생” 클릭 시 `/vote/create`  이동 해서 재생성 가능
            - “삭제” 클릭 시 데이터 삭제
    - **사용 예시**
        
        ```tsx
        const props = {
        	"voteId": 123,
          "groupId": 2,
          "content": "오늘 저녁 뭐 먹을래요?",
          "createdAt": "2025-04-22T14:30:00",
          "closedAt": "2025-04-23T14:30:00",
          "results": [
        	    {
        				"optionNumber": 1,
        				"count": 3,
        			  "ratio": 30
        		  },
        			{
        				"optionNumber": 2,
        			  "count": 7,
        			  "ratio": 70
        		  }
          ]
        }
        
        <VoteResearchCard {...props} />
        ```
        
    - **에러 처리 / 엣지 케이스**
        - 투표 결과 페이지가 없거나 접근이 되지 않을 경우, 빈 페이지 출력 + 돌아가기 버튼 표시
    - **StoryBook**
        - default: 기본적인 케이스
        - Long Content: content가 255인 케이스
        - Time: 날짜 포멧에 따른 케이스
        - Fail: 상태가 생성 실패한 카드
        - Progress: 상태가 진행중인 가트
- `VoteResultInfo` : 투표 상세 페이지 정보
    - **개요**
        - **역할:** 투표 상세 페이지의 기본 정보
        - **디자인 시트:** 그룹, 투표 내용, 생성자, 총 표수, 내가 투표한 영역, 각 영역별 비율, 종료 기간 포함 레이아웃
    - **Props & Interface**
        
        ```tsx
        interface VoteResearchProps {
          voteId: Long
          groupId: Long
          groupName: string
          authorNickname: string
          content: string
          imageUrl: string
          createdAt: string
          closedAt: string
        	results?: [
        			{
        				optionNumber: Long
        				count: Long
        				ratio: Long
        			}
        			...
        	]
        }
        ```
        
        - `voteId` : 투표 결과의 ID
        - `groupId` : 투표가 포함된 그룹 데이터
        - `groupName` : 투표가 포함된 그룹의 이름
        - `authorNickname` : 생성자의 이름
        - `content` : 투표의 내용
        - `imageUrl` : 이미지 경로
        - `createdAt` : 생성 시간
        - `closedAt` : 종료 시간
        - `results`  : 투표 결과 (Option)
            - `optionNumber` : 항목 번호 (1: Yes, 2: No)
            - `count` : 투표 수
            - `ratio` : 항목 비율 (0~100%)
    - **내부 상태 & 이벤트**
        - 모든 참여자는 `CommentInputForm` 을 통해서 “댓글 생성”이 가능하다
        - 참여자는 케밥메뉴를 클릭해 “신고”를 눌러 “댓글 신고”가 가능하다
        - 본인이 작성한 댓글은 삭제가 가능하다
        - 관리자와 소유자는 케밥메뉴를 통해 “숨기기”를 눌러 “댓글 숨기기”가 가능하다.
        - 댓글이 삭제, 신고, 숨기기가 동작하면 하단 토스트메세지로 안내를 진행한다.
    - **사용 예시**
        
        ```tsx
        import React from 'react'
        import VoteCreateForm from '@/components/VoteCreateForm'
        
        const VoteResultDetailPage = () => {
          return (
            <main>
              <VoteResultInfo />
              <CommentList />
              <CommentInputForm />
            </main>
          )
        }
        
        export default VoteResultDetailPage
        
        ```
        
    - **에러 처리 / 엣지 케이스**
        - 삭제, 신고, 숨기기 동작 실패 시 토스트 메세지 표시
        - 댓글 데이터가 없으면 댓글 리스트는 빈 공백으로 표시하고, 아래 입력 부분만 표시
    - **StoryBook**
        - default: 댓글 데이터가 없는 skeleton
        - Long: 댓글이 다수 존재해서 스크롤이 발생하는 케이스
- `CommentList` : 투표 결과 내 댓글 리스트
    - **개요**
        - **역할:** 투표 상세 페이지 하단 댓글 리스트
        - **디자인 시트:** 댓글 카드의 무한스크롤
    - **Props & Interface**
        
        ```tsx
        interface CommentList {
          comments: CommentItem[]
        }
        ```
        
        - `comments` : CommtItem 배열
    - **내부 상태 & 이벤트**
        - 빈 배열일 경우 빈화면으로 표시된다.
    - **사용 예시**
        
        ```tsx
        import React from 'react'
        import VoteCreateForm from '@/components/VoteCreateForm'
        
        const VoteResultDetailPage = () => 
        	const comments = [
        		{
        			"id": 1,
        			"content" : "더워요~",
        			"createdAt" : "2025-04-21T23:59:59Z",
        			"anonymous" : 1
        			"author": {
        				"authorID" : 1,
        				"authorName" : "logan",
        			}
        		},
        		{
        			"id": 2,
        			"content" : "더워요~",
        			"createdAt" : "2025-04-21T23:59:59Z",
        			"anonymous" : 2
        			"author": {
        				"authorID" : 2,
        				"authorName" : "jenny",
        			}
        		}
        	]
        
          return (
            <main>
              <VoteResultInfo />
              <CommentList {...comments} />
              <CommentInputForm />
            </main>
          )
        }
        
        export default VoteResultDetailPage
        ```
        
    - **에러 처리 / 엣지 케이스**
        - 빈 배열일 경우 빈화면으로 표시된다.
    - **StoryBook**
        - default: 댓글 데이터가 없는 skeleton
        - Long: 댓글이 다수 존재해서 스크롤이 발생하는 케이스
- `CommentItem` : 투표 결과 댓글 컴포넌트
    - **개요**
        - **역할:** 투표 상세 페이지 하단 댓글 요소 컴포넌트
        - **디자인 시트:** 생성자 이름, 내용, 생성날짜, 케밥 메뉴가 포함된 레아이아웃
    - **Props & Interface**
        
        ```tsx
        interface CommentItem {
          id: Long
          content: string
          createdAt: string
        	anonymous: Long | null
        	author: {
        		authorID: Long
        		authorName: string
        	}
        }
        ```
        
        - `id` : 댓글의 ID
        - `content` : 댓글 내용
        - `createdAt` : 댓글 생성 날짜
        - `anonymous`  : 익명 번호
        - `author` : 댓글 생성자 정보
            - `authorID` : 댓글 생성자 ID
            - `authorName` : 댓글 생성자 이름
    - **내부 상태 & 이벤트**
        - 케밥 메뉴 클릭시 권한에 따라 선택가능 메뉴가 보인다.
            - 참여자: 신고 `POST /comments/{commentId}/report`
            - 관리자: 숨김 `POST /comments/{commentId}/hide`
            - 본인이 작성한 댓글: 삭제 `DELETE /comments/{commentId}`
        - 신고 클릭시 `ReportModal` 로 구체적인 신고 사유 선택 가능
    - **사용 예시**
        
        ```tsx
        import CommentItem from '@/components/comment/CommentItem';
        
        const comments = [
        		{
        			"id": 1,
        			"content" : "더워요~",
        			"createdAt" : "2025-04-21T23:59:59Z",
        			"anonymous" : 1
        			"author": {
        				"authorID" : 1,
        				"authorName" : "logan",
        			}
        		},
        		{
        			"id": 2,
        			"content" : "더워요~",
        			"createdAt" : "2025-04-21T23:59:59Z",
        			"anonymous" : 2
        			"author": {
        				"authorID" : 2,
        				"authorName" : "jenny",
        			}
        		}
        	]
        
        function CommentList({ comments }) {
          return (
            <div>
              {comments.map((comment) => (
                <CommentItem
                  key={comment.id}
                  id={comment.id}
                  content={comment.content}
                  createdAt={comment.createdAt}
                  isAnonymous={comment.isAnonymous}
                  authorName={comment.authorName}
                />
              ))}
            </div>
          );
        }
        ```
        
    - **StoryBook**
        - default: 일반적인 댓글 카드 skeleton
        - Long: 내용이 255자 조건에 딱 맞는 케이스
        - name: 익명이 아닌, 실제 이름을 사용하는 케이스
- `CommentInputForm` : 댓글 등록 폼
    - **개요**
        - **역할:** 댓글 등록을 위한 Input & form
        - **디자인 시트:** 익명 여부 선택, 댓글 내용 작성, 전송 버튼이 포함된 레이아웃
    - **Props & Interface**
        
        ```tsx
        interface CommentCreateFormProps {
          content: string
          isAnonymous: boolean
        }
        ```
        
        - `content` : 댓글 내용
        - `isAnonymous` : 익명 체크 여부
    - **내부 상태 & 이벤트**
        - `React Hook Form` 사용
        - “전송” 버튼 클릭 or “Enter” 키 입력 시 데이터 유효성 검사 진행
            - `conten` : 최소 2자 ~ 최대 255자 이내의 문자열
            - `isAnonymous` : 기본은 false
            - 통과 후 데이터 `reset` 진행
        - 통과 후 댓글 생성 `GET /votes/{voteId}/comments`
        - 기본적으로 생성은 익명으로 진행
    - **사용 예시**
        
        ```tsx
        import React from 'react'
        import VoteCreateForm from '@/components/VoteCreateForm'
        
        const VoteResultDetailPage = () => {
          return (
            <main>
              <VoteResultInfo />
              <CommentList {...comments} />
              <CommentInputForm />
            </main>
          )
        }
        
        export default VoteResultDetailPage
        ```
        
    - **에러 처리 / 엣지 케이스**
        - 댓글 생성에 실패한 경우, 하단 토스트 메세지로 안내
        - 필수 값 누락(content은 `React Hook Form` 의 `register` 과 `zod` 로 검증 진행
    - **StoryBook**
        - default: 아무 입력이 없는 skeleton
        - long: 입력된 content의 내용이 200자 이상인 케이스

### 상태 관리 전략

- **Global State (Zustand Stores)**
    - `useVoteResearchStore`  - TOP3 투표 데이터, 참여한 투표데이터, 내가 생성한 투표 데이터
        
        ```tsx
        interface useVoteResearchStore {
        	topVotes: VoteResearchProps[]
        	participatedVotes: VoteResearchProps[]
        	myVotes: VoteResearchProps[]
        	setTopVotes: (data: VoteResearchProps[]) => void
          setParticipatedVotes: (data: VoteResearchProps[]) => void
          setMyVotes: (data: VoteResearchProps[]) => void
        }
        ```
        
        - 처음 화면에 접근하면 API호출 및 캐싱 이후 저장해서 관리한다.
    - `useCommentStore` - 댓글 목록
        
        ```tsx
        interface useCommentStore {
        	comments: CommentItem[]
        	setComments: (data: CommentItem[]) => void
          clearComments: () => void
        }
        ```
        
        - 그룹이 바뀔때 마다 자동 호출
- **Local State**
    - 모달 상태 (modal)
    - 댓글 입력 데이터(form-data)
- **Server Cache State (Tanstack Query)**
    - 그룹 내 TOP3 목록 조회  `GET /votes/top` - staleTime 다음날 8시 50분까지, catchTime 다음날 9시까지, refetchOnMount: true
    - 그룹 내 참여한 투표 목록 조회 `GET /votes/participated` - staleTime 3분, catchTime 15분, refetchOnMount: true
    - 그룹 내 생성한 투표 목록 조회 `GET /votes/mine` - staleTime 3분, catchTime 15분, refetchOnMount: true
    - 투표 결과 상세 조회 `GET /votes/${voteId}/result` - staleTime 2분, refetchOnMount: true, enable: !!voteId
    - 투표 결과 내 댓글 조회 `GET /votes/${voteId}/comments` - staleTime 1분, refetchOnMount: true, enable: !!voteId

### API 연동

- **호출할 백엔드 API 목록: (백엔드 테크 스펙 참조)**
    - `GET /votes/top` : 그룹 내 TOP3 투표 조회
    - `GET /votes/participated` : 그룹 내 참여한 투표 조회
    - `GET /votes/mine` : 그룹 내 내가 생성한 투표 조회
    - `GET /votes/{voteId}` : 특정 투표의 종료 이전 세부 내용 조회
    - `DELETE /votes/{voteId}` : 투표 삭제
    - `GET /votes/{votedId}/result` : 그룹의 특정 투표의 세부 정보 조회
    - `GET /votes/{voteId}/comments` : 그룹의 특정 투표의 댓글 정보 조회
    - `GET /votes/{voteId}/comments` : 댓글 조회
    - `POST /votes/{voteId}/comments` : 댓글 생성
    - `POST /comments/{commentId}/report` : 댓글 신고
    - `POST /comments/{commentId}/hide` : 댓글 숨기기
    - `DELETE /comments/{commentId}` : 댓글 삭제
- **API 호출 처리**
    - `axios` 사용
    - API 요청/응답 상태에 따른 로딩 인디케이터(Spinner, Skeleton UI) 표시
    - API 오류 발생 시 사용자에게 하단 토스트메세지로 표시

### 라우팅

- react의 `react-router-dom` 를 통한 라우팅
- 로그인 정보가 없을 경우, 접근 불가
- `/research`
    - 투표 등록에 실패한 카드 클릭시 `VoteReCreateModal` 모달 표시
- `/research/{voteID}`
    - 참가자가 댓글 “신고” 클릭 시 `ReportModal` 모달 표시
    - 관리자가 댓글 “숨기기” 클릭 시 `VoteHideModal` 모달 표시
    - 생성자가 댓글 “삭제” 클릭 시 `VoteDeclarationModal` 모달 표시

### 폼 처리 및 유효성 검증

- React Hook Form을 사용해 폼 상태 관리 및 유효성 검증 로직 구현
    - `CommentInputForm` 에서 폼을 정의할 때 `useForm()`  훅을 최상단에서 정의하고, `zodResolver` 를 통해 Zod 스키마와 연결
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
    - `CommentInputForm`
        - `conten` : 최소 2자 ~ 최대 255자 이내의 문자열
        - `isAnonymous` : 기본은 false

# **이외 고려사항들 (Other Considerations) (Optional)**

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

# **용어 정의 (Glossary) (Optional)**