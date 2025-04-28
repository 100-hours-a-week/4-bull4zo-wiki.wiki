# 🛠️ MOA Backend Wiki
> MOA는 "모두의 아젠다"라는 이름처럼,<br/>
> 누구나 의견을 나누고 참여할 수 있는 스와이프 기반 투표 플랫폼입니다.<br/>
> 이 Wiki는 MOA의 백엔드 시스템 설계, 데이터 흐름, API 명세, 배포 전략 등을 정리한 공간입니다.<br/>

### [🔗 서비스 바로가기](여기에_서비스_URL_삽입)
### [🔗 Backend Repository](https://github.com/100-hours-a-week/4-bull4zo-be)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [설계 문서](#%EF%B8%8F-설계-문서)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정
| 기간 | 스프린트 | 주요 작업 | 비고 |
|------|-------|------|------|
| 3/31 ~ 4/11 | `스프린트1` | 기획 |  |
| 4/14 ~ 4/25 | `스프린트2` | 설계 |  |
| 4/28 ~ 5/9 | `스프린트3` | v1 개발 |  |
| 5/12 ~ 5/16 | `스프린트4` | v1 운영 | 5/12 v1 출시 |
| 5/19 ~ 5/30 | `스프린트5` | v2 개발 |  |
| 6/2 ~ 6/13 | `스프린트6` | v2 개발 |  |
| 6/16 ~ 6/20 | `스프린트7` | v2 운영 | 6/16 v2 출시 |
| 6/23 ~ 7/4 | `스프린트8` | v3 개발 | |
| 7/7 ~ 7/25 | `스프린트9` | v3 운영 및 v4 개발 | 7/7 v3 출시 |
| 7/28 ~ 8/1 |  | 최종 발표 및 회고 | 7/28 v4 출시, 7/30 ~ 7/31 발표 |

<br />

## 🛠️ 설계 문서
### 1단계: ERD 설계

### [🔗 ERDCLOUD 바로가기](https://www.erdcloud.com/d/EHJzNzhpdWEMqAcsT) <br/>
### [🔗 테이블 정의서 WIKI](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%ED%85%8C%EC%9D%B4%EB%B8%94-%EC%A0%95%EC%9D%98%EC%84%9C) <br/>
### [🔗 테이블 정의서 Notion (최신 버전 확인 및 댓글 작성 가능)](https://persistent-satellite-591.notion.site/1d7f8dcb0cd380f3942bfefb717a822a?pvs=4) <br/>
![4-bull4zo-erd (2)](https://github.com/user-attachments/assets/f9f62152-6378-42e7-93c1-0df5444dd1e4)
<br />

### 2단계: API 설계

### [🔗 API 명세서 Sheet](https://docs.google.com/spreadsheets/d/15ROKbhoIKM1H84EnZq8NuTwc0yfyw1aiWZCYzmywrUs/edit?gid=1878554884#gid=1878554884)
### [🔗 API 명세서 Notion (최신 버전 확인 및 댓글 작성 가능)](https://persistent-satellite-591.notion.site/API-1d7f8dcb0cd380ba9938fd84719ba2a2?pvs=4)

<br />

### 3단계: 기술 검토 및 선정

> 프로젝트 요구사항과 기술적 판단을 기반으로 필요한 기술을 선정하고 이유를 정리한 문서입니다.

### [🔗 기술 검토 문서 WIKI](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/BE-%EA%B8%B0%EC%88%A0-%EA%B2%80%ED%86%A0-%EB%B0%8F-%EC%84%A0%EC%A0%95)
### [🔗 기술 검토 문서 Notion](https://www.notion.so/3-BE-1e0f8dcb0cd3809e9a73f80d5b587b19?pvs=4)
<br />

### 4단계: 프로젝트 도메인 테크스펙 작성

> 프로젝트의 도메인 단위를 파악 후, 도메인 별 테크스펙을 작성한 문서입니다. <br/>
> 사전에 정의한 ERD, API 설계를 기반으로 각 도메인에서 어떤 로직들이 수행되는지 작성합니다.

### 🔗 도메인 테크스펙 문서 WIKI
- [👤 유저 도메인](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%5BBE%5D-%EC%9C%A0%EC%A0%80-%EB%8F%84%EB%A9%94%EC%9D%B8-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99)
- [📤 업로드 도메인](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%5BBE%5D-%EC%97%85%EB%A1%9C%EB%93%9C-%EB%8F%84%EB%A9%94%EC%9D%B8-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99)
- [🔖 투표 도메인](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%5BBE%5D-%ED%88%AC%ED%91%9C-%EB%8F%84%EB%A9%94%EC%9D%B8-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99)
- [👫 그룹 도메인](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%5BBE%5D-%EA%B7%B8%EB%A3%B9-%EB%8F%84%EB%A9%94%EC%9D%B8-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99)
- [💬 댓글 도메인](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%5BBE%5D-%EB%8C%93%EA%B8%80-%EB%8F%84%EB%A9%94%EC%9D%B8-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99)
- [🔔 알림 도메인](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%5BBE%5D-%EC%95%8C%EB%A6%BC-%EB%8F%84%EB%A9%94%EC%9D%B8-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99)

### [🔗 도메인 테크스펙 문서 Notion](https://www.notion.so/4-BE-1e1f8dcb0cd380e4a92bcfd57b6f189b?pvs=4)
<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드
> 예시 <br>
1. EditorConfig 설정

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 
end_of_line | lf | 
indent_style | space | 
insert_final_newline | true | 
trim_trailing_whitespace | true | 
max_line_length | 120 | 

### 2. CheckStyle 설정
> 예시 <br>

항목 | 규칙
-- | --
클래스명 | 
변수명 및 메서드명 | 
상수명 | 
패키지명 | 
탭 사용 | 
줄 바꿈 | 
최대 라인 길이 | 
제어문 블록 {} | 
연산자 배치 | 
import 순서 | 
주석 스타일 | 

### 3. 커밋 메시지 컨벤션
> 예시 
<br>

** 커밋 메시지는 type: message 형식을 따르며, 아래의 규칙을 따릅니다. **  

**제목 규칙**

- 제목은 다음 대소문자 스타일 중 하나를 따라야 합니다:
    - sentence-case
    - start-case
    - pascal-case
    - upper-case
    - lower-case
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.

타입 | 설명
-- | --
build | 
chore | 
content | 
docs | 
feat | 
fix | 
refactor | 
style | 
test | 
deploy | 

#### 커밋 메시지 형식
<pre><code>type: 제목 (#이슈번호)

본문 (선택 사항)

</code></pre>

예시
<pre><code>feat: 기능 요약 (#이슈번호)

기능에 대한 간단한 설명 추가

</code></pre>

### 4. 추가 규칙
> 예시 <br>
<ul>
<li>PR 제목은 커밋 메시지와 동일한 형식을 유지합니다.</li>
<li>한 번의 PR은 하나의 목적을 가져야 합니다.</li>
<li>코드 리뷰를 거친 후 병합을 수행합니다.</li>
</ul>
<p>이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다!</p>
<!-- notionvc: template-id-placeholder -->

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## ERD

<br />

## API
1. [API 인증 흐름](API 인증 흐름 링크)
2. [API 응답 규격](응답 규격 링크)
3. [에러 메세지 목록](에러 목록 링크)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />

## 코드 품질 관리 도구
> 예시 <br>

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig |  |  |
| Checkstyle |  |  |
| JaCoCo |  |  |
| Java Test Fixtures |  |  |
| SonarQube |  |  |