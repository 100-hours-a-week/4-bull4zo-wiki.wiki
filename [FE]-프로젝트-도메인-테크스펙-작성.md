# 프로젝트 도메인 테크스펙 작성

## [Notion](https://www.notion.so/3-1dcf8dcb0cd380129b85fd3ee2f78b9d?pvs=4)

## 배경

### **🥇 프로젝트 목표**

사용자가 소속된 그룹 내에서 스와이프 기반 투표를 통해 직관적으로 의견을 수렴하고, 이를 바탕으로 그룹 내 이슈를 도출해 개선 방향을 제시하며, 참여율을 높이는 UX 설계를 통해 자발적인 참여를 유도함으로써 전체 업무 퍼포먼스를 향상시키는 것을 목표로 한다.


## 설계 및 기술 자료
### 아키텍처 개요
### 

- **프레임워크/라이브러리:** React(v19) - SPA 최적화 및 추후 SSR 확장성 고려
- **상태관리(State):** Zustand - Boilerplate가 적고 react v19에 맞추처서 SSR에 대한 확장성의 이점
- **UI 컴포넌트:** Shadcn/ui - tailwindcss와의 높은 궁합 + 커스터마이징이 폭넓은 컴포넌트 개발
- **스타일링:** Tailwindcss - 빠른 MVP 개발 + 가벼운 번들 사이즈 + 빠른 렌더링
- **폼(Form) 관리:** React-Hook-From(Zod) - 폼 상태 관리 + 유효성 검증
- **데이터 페칭:** Tanstack Query - 데이터 캐싱 + 세밀한 비동기 흐름 제어 가능

### 1. [공통사항 도메인 테크스펙](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%5BFE%5D-%EA%B3%B5%ED%86%B5%EC%82%AC%ED%95%AD-%EB%8F%84%EB%A9%94%EC%9D%B8-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99)

### 2. [투표 도메인 테크스펙](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%5BFE%5D-%ED%88%AC%ED%91%9C-%EB%8F%84%EB%A9%94%EC%9D%B8-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99)

### 3. [투표결과 도메인 테크스펙](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%5BFE%5D-%ED%88%AC%ED%91%9C%EA%B2%B0%EA%B3%BC-%EB%8F%84%EB%A9%94%EC%9D%B8-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99)

### 4. [내정보 도메인 테크스펙](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%5BFE%5D-%EB%82%B4%EC%A0%95%EB%B3%B4-%EB%8F%84%EB%A9%94%EC%9D%B8-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99)

### 5. [그룹 도메인 테크스펙](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%5BFE%5D-%EA%B7%B8%EB%A3%B9-%EB%8F%84%EB%A9%94%EC%9D%B8-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99)

### 6. [알림 도메인 테크스펙](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%5BFE%5D-%EC%95%8C%EB%A6%BC-%EB%8F%84%EB%A9%94%EC%9D%B8-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99)



```
🔗 이 문서는 2025년 4월 24일 기준으로 마지막 수정되었습니다.
```