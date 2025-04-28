# 배경

## 프로젝트 목표

사용자가 소속된 그룹을 직관적으로 생성, 수정, 삭제 및 구성원 관리할 수 있도록 하여, 그룹 기반 기능의 운영 효율성을 높이고 서비스 전반의 조직 관리 체계를 강화한다.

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

- `/group/{groupID}` : 그룹 관리 페이지
    - **주요기능:** 그룹 수정, 그룹 멤버 조회, 그룹 삭제(소유자만)
    - **사용 컴포넌트:**
        - `GroupEditForm` , `GroupMemberList` , `GroupMember` , `GroupDeleteModal` , `MemberDeleteModal`
        - **부품 컴포넌트:** `Modal` , `Label` , `Input` , `DropDown`
    - **데이터 로딩 시점:** 페이지 진입 시 `GET /groups/{groupId}` , `GET /groups/{groupId}/members` 를 병렬로 호출
    - **라우팅:**
        - `/group/{groupID}` → “그룹 리포트 확인” 클릭 시  → `/group/{groupID}/report` 로 이동
        - `/group/{groupID}` → “그룹 내 투표 목록 확인” 클릭 시  → `/group/{groupID}/votes`  로 이동
    - **세부 동작:**
        - y축 무한 스크롤로 소속된 모든 멤버 검색 가능
        - 검색 바를 통한 멤버 검색 가능
            - 검색어를 입력할 때 마다 멤버 조회 진행
        - 멤버의 권한을 클릭해 해당 참여자의 권한 변경 가능
            - `PATCH /groups/{groupId}/members/{userId}`
- `/group/create` : 그룹 생성
    - **주요기능:** 그룹 생성
    - **사용 컴포넌트:**
        - `GroupCreateForm` , `InvteCodeCheckModal`
        - 부품 컴포넌트: `Modal` , `Label` , `Button` , `Input`
    - **라우팅:**
        - `/group/create` → “생성” 클릭 시 → `InvteCodeCheckModal`  → “확인” 클릭 시→ `/my`  로 이동
            - `POST /groups` 로 생성
    - **세부 동작:**
        - 입력 폼 검사 통과 후 그룹 생성
- `/group/{groupID}/report` : 그룹의 리포트 요약 페이지
    - **주요기능:** 1주간 그룹의 투표 요약 정보 제공
    - **사용 컴포넌트:**
        - `GroupChart` , `VoteResearchCard` , `VoteDetailModal`
        - **부품 컴포넌트:** `Modal` , `Label` , `Button`
    - **데이터 로딩 시점:** 페이지 진입 시 `GET /groups/{groupID}/analysis` 호출
    - **세부 동작:**
        - PDF 다운 로고 클릭시 상세 PDF파일로 다운 진행
- `/group/{groupID}/votelist` : 그룹의 모든 투표 리스트
    - **주요기능:** 1주간 그룹의 모든 투표 리스트 제공
    - **사용 컴포넌트:**
        - `VoteResearchList` , `VoteResearchCard`
        - **부품 컴포넌트:** `Modal` , `Label` , `Button` , `Card`
    - **데이터 로딩 시점:** 페이지 진입 시 `GET /groups/{groupID}/votes` 호출
    - **라우팅:**
        - `/group/{groupID}/votelist`  → 카드 클릭 시 → `/research/{id}` 로 이동
    - **세부 동작:**
        - Y축 무한 스크롤로 구현

### 주요 컴포넌트

- `GroupEditForm` : 그룹 수정 폼 컴포넌트
    - **개요**
        - **역할:** `group/{groupID}` 에서 그룹에 대한 수정
        - **디자인 시안**: 그룹 로고 변경, 그룹 이름 변경, 그룹 소개 변경, 초대코드 변경이 포함된 레이아웃
    - **Props & Interface**
        
        ```tsx
        interface GroupEditFormProps {
        	imageUrl: string;
          groupName: string;
          description: string;
          ChangeInviteCode: boolean;
        }
        ```
        
        - `imageUrl` : 그룹 이미지 경로
        - `groupName` : 그룹 이름
        - `description` : 그룹 소개
        - `ChangeInviteCode` : 초대 코드 변경 여부 (기본이 false)
    - **내부 상태 & 이벤트**
        - `React Hook Form` 과 `zod` 를 사용한 유효성 검사
            - `groupName` : 최소 2자 ~ 최대 12자의 문자열 형식으로 띄어쓰기 불가능
            - `description` : 최소 2자 ~ 최대 50자의 문자열 형식
            - `imageUrl` : 문자열 형식
            - `ChangeInviteCode` : boolean형식으로 기본값은 false
        - “수정” 버튼을 누르면 유효성 검사 후 수정 진행
            - `PATCH /groups/{groupId}`
        - 본인의 권한이 “소유자” 인 경우에만 “그룹삭제” 버튼이 나타난다.
            - `DELETE /groups/{groupId}`
    - 사용 예시
        
        ```tsx
        import React from 'react'
        
        const GroupPage = () => {
          return (
            <main>
              <GroupEditForm />
            </main>
          )
        }
        
        export default GroupPage
        ```
        
    - **에러 처리 / 엣지 케이스**
        - 그룹 이름 입력에서 띄어쓰기를 입력하면 강제로 제거
        - 그룹 이름의 길이가 12자를 초과하면 입력이 되지 않게 설정
        - 그룹 소개의 길이가 50자 이상을 초과하면 입력이 되지 않게 설정
        - `helper text` 를 통한 유효성 안내
        - 멤버목록 조회에서 띄어쓰기 강제 제거
    - **Stroybook**
        - default: 기본 입력 데이터가 없는 skeleton
        - fail: 유효성 검사 통과에 실패해 helper text가 나타난 케이스
        - pass: 유효성 검사 통과에 성공한 케이스
- `GroupMemberList` : 소속된 그룹의 멤버 리스트
    - **개요**
        - **역할:** `group/{groupID}` 에서 확인 가능한 멤버들의 리스트
        - **디자인 시안:** MemberCard가 y축 방향으로 그려진 레이아웃
    - **Props & Interface**
        
        ```tsx
        interface GroupMemberList {
        	groupId: Long
        	members: GroupMember[]
        }
        ```
        
        - `groupMembers` : GroupMember 배열
    - **내부 상태 & 이벤트**
        - y축 무한 스크롤로, 10개씩 호출 진행
    - **사용 예시**
        
        ```tsx
        <GroupMemberList {...groups} />
        ```
        
    - **에러 처리 / 엣지 케이스**
        - 그룹 배열이 빈 배열일 경우, Empty 상태 UI 추가
    - **StoryBook**
        - default: 1개의 멤버가 존재하는 skeleton
        - long: 스크롤이 발생할 정도로 많은 멤버(20개)의 멤버가 존재하는 케이스
- `GroupMember` : 단일 멤버 컴포넌트
    - **개요**
        - **역할:** `GroupMemeberList` ****에 사용될 카드 컴포넌트
        - **디자인 시트:** 멤버 닉네임, 권한이 포함된 레이아웃
    - **Props & Interface**
        
        ```tsx
        interface GroupMemberProps {
          userId: Long
          nickname: string
          role: enum(참여자 | 관리자 | 소유자)
        }
        ```
        
        - `userId` : 그룹 멤버의 ID
        - `nickname` : 그룹 멤버의 이름
        - `role` : 멤버의 권한
    - **내부 상태 & 이벤트**
        - 권한에 따른 권한 드롭다운 메뉴 차이
            - `소유자` 는 추방, 관리자권한 부여, 소유자권한 부여 가능
            - `관리자` 는 추방, 관리자 권한 부여 가능
            - 추방은 본인 권한 미만의 권한에만 동작합니다.
                - 소유자 > 관리자 > 참여자
    - **사용 예시**
        
        ```tsx
        import React from 'react'
        import GroupCard from '@/components/group/GroupCard'
        
        interface GroupMemberList {
        	groupMembers: GroupMember[]
        }
        
        const GroupMember: React.FC<GroupMemberList> = ({ groupMembers }) => {
          return (
            <div>
              {groupMembers.map((member) => (
                <GroupMember
                  key={member.id}
                  userId={member.userId}
                  nickname={member.nickname}
                  role={member.role}
                />
              ))}
            </div>
          )
        }
        
        export default GroupMember
        
        ```
        
    - **에러 처리 / 엣지 케이스**
        - 권한 변경에서 오류가 발생할 경우 토스트메세지로 안내
    - **StoryBook**
        - default: 기본 멤버 카드 skeleton
        - owner: 기본 권한이 소유자인 케이스
        - manager: 권한이 관리자인 케이스
        - member: 권한이 참여자인 케이스
- `GroupCreateForm` : 그룹 생성 폼 컴포넌트
    - **개요**
        - **역할:** `group/create` 에서 그룹에 대한 생성 폼
        - **디자인 시안**: 그룹 이미지, 그룹 이름, 그룹 소개가 포함된 레이아웃
    - **Props & Interface**
        
        ```tsx
        interface GroupCreateFormProps {
        	imageUrl: string;
          groupName: string;
          description: string;
        }
        ```
        
        - `imageUrl` : 그룹 이미지 경로
        - `groupName` : 그룹 이름
        - `description` : 그룹 소개
    - **내부 상태 & 이벤트**
        - `React Hook Form` 과 `zod` 를 사용한 유효성 검사
            - `groupName` : 최소 2자 ~ 최대 12자의 문자열로 띄어쓰기 불가능
            - `description` : 최소 2자 ~ 최대 50자의 문자열
            - `imageUrl` : 문자열 형식
            - API 처리 후 `reset()` 호출
        - “생성” 버튼을 누르면 유효성 검사 후 수정 진행
            - `POST /groups`
    - 사용 예시
        
        ```tsx
        import React from 'react'
        
        const GroupCreatePage = () => {
          return (
            <main>
              <GroupCreateForm />
            </main>
          )
        }
        
        export default GroupCreatePage
        ```
        
    - **에러 처리 / 엣지 케이스**
        - 그룹 이름 입력에서 띄어쓰기를 입력하면 강제로 제거
        - 그룹 이름의 길이가 12자를 초과하면 입력이 되지 않게 설정
        - 그룹 소개의 길이가 50자 이상을 초과하면 입력이 되지 않게 설정
        - `helper text` 를 통한 유효성 안내
        - 멤버목록 조회에서 띄어쓰기 강제 제거
    - **Stroybook**
        - default: 기본 입력 데이터가 없는 skeleton
        - fail: 유효성 검사 통과에 실패해 helper text가 나타난 케이스
        - pass: 유효성 검사 통과에 성공한 케이스

### 상태 관리 전략

- **Global State (Zustand Stores)**
- **Local State**
    - 모달 상태 (modal)
    - 입력 데이터 (form-data)
- **Server Cache State (Tanstack Query)**
    - 그룹 데이터 `GET /groups/{groupId}` - stableTime 15분, cachTime 30분, refetchOnMount: false
    - 그룹 멤버 리스트 `GET /groups/{groupId}/members`  - stableTime 3분, cachTime 5분, refetchOnMount: true
    - 그룹 리포트 조회 `GET /groups/{groupID}/analysis`  - stableTime 다음주 월요일 8시 50분까지, cachTime 다음주 월요일 9시까지, refetchOnMount: false

### API 연동

- **호출할 백엔드 API 목록: (백엔드 테크 스펙 참조)**
    - `GET /groups/{groupId}`  : 그룹 데이터 조회
    - `POST /groups` : 그룹 생성
    - `PATCH /groups/{groupId}` : 그룹 수정
    - `DELETE /groups/{groupId}` : 그룹 삭제
    - `GET /groups/{groupId}/members` : 사용자 닉네임 조회
    - `GET /groups/{groupID}/analysis` : 그룹 리포트 조회
    - `GET /groups/{groupID}/votes` : 그룹 내 투표 모두 조회
    - `PATCH /groups/{groupId}/members/{userId}` : 그룹 멤버 역할 변경
    - `DELETE /groups/{groupId}/members/{userId}` : 그룹 내 멤버 추방
- **API 호출 처리**
    - `axios` 사용
    - API 요청/응답 상태에 따른 로딩 인디케이터(Spinner, Skeleton UI) 표시
    - API 오류 발생 시 사용자에게 하단 토스트메세지로 표시

### 라우팅

- react의 `react-router-dom` 를 통한 라우팅
- 로그인 정보가 없을 경우, 접근 불가
- `/group/{groupID}`
    - `소유자` 의 경우 “그룹 삭제” 클릭 시 → `GroupDeleteModal` 표시
    - “멤버 추방” 클릭 시 → `MemberDeleteModal` 표시
- `/group/create`
    - 생성 완료 후 `InvteCodeCheckModal` 초대코드 안내 모달 표시
- `/group/{groupID}/report`
    - 웹의 경우 TOP3 투표 hover시 `VoteDetailModal` 로 추가 정보 표시
    - 앱의 경우 보이지 않는다.

### 폼 처리 및 유효성 검증

- React Hook Form을 사용해 폼 상태 관리 및 유효성 검증 로직 구현
    - `GroupEditForm` , `GroupCreateForm` 에서 폼을 정의할 때 `useForm()`  훅을 최상단에서 정의하고, `zodResolver` 를 통해 Zod 스키마와 연결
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
    - `GroupEditForm`
        - `groupName` : 최소 2자 ~ 최대 12자의 문자열 형식으로 띄어쓰기 불가능
        - `description` : 최소 2자 ~ 최대 50자의 문자열 형식
        - `imageUrl` : 문자열 형식
        - `ChangeInviteCode` : boolean형식으로 기본값은 false
    - `GroupCreateForm`
        - `groupName` : 최소 2자 ~ 최대 12자의 문자열 형식으로 띄어쓰기 불가능
        - `description` : 최소 2자 ~ 최대 50자의 문자열 형식
        - `imageUrl` : 문자열 형식

# **이외 고려사항들 (Other Considerations) (Optional)**

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

# **용어 정의 (Glossary) (Optional)**