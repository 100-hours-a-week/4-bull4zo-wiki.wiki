# 배경

## 프로젝트 목표

사용자가 자신의 정보를 효율적으로 수정하고, 소속된 그룹을 직관적으로 관리할 수 있도록 하여 서비스에 대한 주도권과 개인화 경험을 강화하고, 그룹 기반 서비스 운영의 관리 효율성을 향상시킨다.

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

- `/my` : 내 정보 관리 페이지
    - **주요기능:** 내 정보 수정, 로그아웃, 회원 탈퇴, 그룹 관리
    - **사용 컴포넌트:**
        - `UserInfo` , `GroupList` , `GroupCard` , `UserExitModal` , `GroupExitModal` , `GroupJoinModal`
        - **부품 컴포넌트:** `Modal` , `Icon` , `Card` , `Button` , `Label` , `Toast` , `Input`
    - **데이터 로딩 시점:** 페이지 진입 시 `GET /user` , `GET /groups/mine` 을 병렬로 호출
    - **라우팅:**
        - `/my`  → 그룹 카드의 케밥 메뉴 클릭 이후 “그룹 관리” 클릭 시 권한이 “소유자 or 관리자”일 경우 → `/groups/{groupId}`  로 이동
        - `/my` → 그룹 생성 아이콘 클릭 시 →  `GroupJoinModal` 에서 “새 그룹 생성” 클릭 시→ `/group/create` 로 이동
    - **세부 동작:**
        - 닉네임옆에 펜 클릭시 넥네임 변경 가능
        - “탈퇴” 버튼 클릭 시 `UserExitModal` 표시
        - 그룹 케밥 메뉴에서 “떠나기” 클릭 시 `GroupExitModal` 표시
        - 그룹 가입 버튼 클릭 시 `GroupJoinModal` 표시

### 주요 컴포넌트

- `UserInfo` : 사용자 정보 컴포넌트
    - **개요**
        - **역할:** `/my` 에서 상단에 보여질 개인정보 카드 컴포넌트
        - **디자인 시안**: 닉네임과 수정 아이콘, 로그아웃, 탈퇴 버튼이 포함된 레이아웃
    - **Props & Interface**
        
        ```tsx
        interface UserEditFormProps {
        	nickname: string
        }
        ```
        
        - `nickname` : 변경할 닉네임
    - **내부 상태 & 이벤트**
        - `React Hook Form` 과 `zod` 를 사용한 유효성 검사
            - `nickname` : 최소2 ~ 최대10자의 문자열로 띄어쓰기는 불가능하다.
        - 기본 상태에서 “펜” 아이콘을 클릭 시 넥네임 수정이 가능하고 “체크” 아이콘을 클릭하면 `POST /user/nickname` 으로 수정이 완료된다.
        - 닉네임 입력조건에서 벗어나면 `helper text` 로 실패 문구를 알려준다.
        - “탈퇴” 버튼 클릭 시 `UserExitModal` 모달 표시
        - “로그아웃” 버튼 클릭 시 “로그아웃” 호출 후  `/login` 으로 이동
    - 사용 예시
        
        ```tsx
        import React from 'react'
        
        const MyPage = () => {
          return (
            <main>
              <UserInfo />
            </main>
          )
        }
        
        export default MyPage
        ```
        
    - **에러 처리 / 엣지 케이스**
        - 닉네임 입력에서 띄어쓰기를 입력하면 강제로 제거
        - 닉네임의 길이가 12자를 초과하면 입력이 되지 않게 설정
    - **Stroybook**
        - default: 기본 카드 형태의 skeleton
        - nicknameChange: 펜이 클릭되서 닉네임 변경이 진행중인 케이스
        - long: 닉네임의 길이가 최대인 12자에 도달한 케이스
- `GroupList` : 소속된 그룹으 리스트
    - **개요**
        - **역할:** `/my` 에서 소속된 그룹의 리스트 표시
        - **디자인 시안:**
            - 그룹 카드가 포함된 리스트 레이아웃
    - **Props & Interface**
        
        ```tsx
        interface GroupList {
        	groups: GroupItem[]
        }
        ```
        
        - `groups` : GroupItem 배열
    - **내부 상태 & 이벤트**
        - y축 무한 스크롤로, 10개씩 호출 진행
    - **사용 예시**
        
        ```tsx
        <GroupList {...groups} />
        ```
        
    - **에러 처리 / 엣지 케이스**
        - 그룹 배열이 빈 배열일 경우, Empty 상태 UI 추가
    - **StoryBook**
        - default: 1개의 그룹이 존재하는 skeleton
        - long: 스크롤이 발생할 정도로 많은 그룹(5개)의 그룹이 존재하는 케이스
        - descriptionLong: 설명이 제한 조건 50자를 모두 사용하는 케이스
- `GroupCard` : 단일 그룹 카드 컴포넌트
    - **개요**
        - **역할:** 투표 상세 페이지의 기본 정보
        - **디자인 시트:** 그룹, 투표 내용, 생성자, 총 표수, 내가 투표한 영역, 각 영역별 비율, 종료 기간 포함 레이아웃
    - **Props & Interface**
        
        ```tsx
        interface GroupCardProps {
          groupId: Long
          name: string
          description: string
          imageUrl: string
          inviteCode: string
          role: enum(참여자, 관리자, 소유자)
        }
        ```
        
        - `id` : 그룹의 ID
        - `name` : 그룹의 이름
        - `imageUrl` : 그룹의 이미지 경로
        - `description` : 그룹의 설명
        - `inviteCode` : 그룹의 초대코드 (최소 6자 ~ 최대 8자)
        - `role` : 그룹 내 사용자의 권한
    - **내부 상태 & 이벤트**
        - 권한에 따른 케밥 메뉴의 차이
            - `참여자`  : 떠나기만 가능 `DELETE /group-members/{groupId}`
            - `관리자, 소유자`  : 떠나기, 그룹 관리 `DELETE /group-members/{groupId}`
        - “떠나기” 클릭 시 `GroupExitModal` 표시
    - **사용 예시**
        
        ```tsx
        import React from 'react'
        import GroupCard from '@/components/group/GroupCard'
        
        interface GroupListProps {
          groups: GroupCardProps[]
        }
        
        const GroupList: React.FC<GroupListProps> = ({ groups }) => {
          return (
            <div>
              {groups.map((group) => (
                <GroupCard
                  key={group.id}
                  groupid={group.id}
                  name={group.name}
                  imageUrl={group.imageUrl}
                  description={group.description}
                  inviteCode={group.inviteCode}
                  role={group.role}
                />
              ))}
            </div>
          )
        }
        
        export default GroupList
        
        ```
        
    - **에러 처리 / 엣지 케이스**
        - 그룹의 제목이 12자이내지만, 영역을 초과할 경우 …으로 변화해서 표시
        - 그룹의 내용이 카드 영역의 최대를 초과할 경우, 내부 y축 스크롤 적용
    - **StoryBook**
        - default: 기본 그룹 카드 skeleton
        - Long: 제목과 내용이 최대값에 도달한 케이스

### 상태 관리 전략

- **Global State (Zustand Stores)**
- **Local State**
    - 모달 상태 (modal)
    - 닉네임 변경 시 입력 데이터
- **Server Cache State (Tanstack Query)**
    - 그룹 상세 데이터 리스트 `GET /groups/mine`  - stableTime 15분, cachTime 30분 refetchOnMount: true
    - 닉네임 조회 `GET /user/nickname`  - stableTime 0, refetchOnMount: true

### API 연동

- **호출할 백엔드 API 목록: (백엔드 테크 스펙 참조)**
    - `DELET /auth/logout` : 로그아웃
    - `GET /groups/mine`  : 소속 된 그룹의 상세정보
    - `GET /user/nickname` : 사용자 닉네임 조회
    - `POST /user/nickname`  : 사용자 닉네임 수정
    - `DELETE /user`  : 사용자 탈퇴
    - `POST /group-members` : 그룹 가입
    - `DELETE /group-members/{groupId}` : 그룹 나가기
- **API 호출 처리**
    - `axios` 사용
    - API 요청/응답 상태에 따른 로딩 인디케이터(Spinner, Skeleton UI) 표시
    - API 오류 발생 시 사용자에게 하단 토스트메세지로 표시

### 라우팅

- react의 `react-router-dom` 를 통한 라우팅
- 로그인 정보가 없을 경우, 접근 불가
- `/my`
    - 회원 탈퇴 클릭 시 `UserExitModal` 모달 표시
    - 그룹 떠나기 클릭 시 `GroupExitModal` 모달 표시
    - 그룹 추가 클릭 시 `GroupJoinModal` 모달 표시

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
    - `UserInfo`
        - `nickname` : 최소2 ~ 최대10자의 문자열로 띄어쓰기는 불가능하다.

# **이외 고려사항들 (Other Considerations) (Optional)**

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

# **용어 정의 (Glossary) (Optional)**