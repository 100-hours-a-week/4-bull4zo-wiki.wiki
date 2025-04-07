**프로젝트 이름 AI Wiki**

[**[서비스 바로가기](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/서비스_URL)**](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/서비스_URL)

[[AI 관련 Repository](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/AI_레포_URL)](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/AI_레포_URL)

---

### 📚 목차

> - [AI 기능 개요](#ai-기능-개요)  
> - [사용 기술](#사용-기술)  
> - [AI 작동 흐름](#ai-작동-흐름)  
> - [예시 입력/출력](#예시-입력출력)  
> - [트러블 슈팅](#트러블-슈팅)  
> - [참고 자료](#참고-자료)

---

### 🧠 AI 기능 개요

- AI는 사용자 질문에 포함된 **부적절하거나 공격적인 콘텐츠를 필터링**합니다.  
- **언어 순화**를 통해 질문을 보다 건전하고 명확하게 변환합니다.  
- 사용자의 투표 기록 및 질문 데이터를 분석하여 **리포트와 인사이트를 제공합니다**.

---

### 🛠 사용 기술

| 분류 | 도구 / 기술 | 설명 |
| --- | --- | --- |
| 언어 모델 | OpenAI GPT-4 | 질문 순화 및 응답 생성 |
| 콘텐츠 필터링 | Moderation API | 부적절한 표현 감지 및 차단 |
| 분석 도구 | Pandas / LangChain | 투표 결과 분석 및 리포트 생성 |
| 배포 환경 | AWS Lambda, Docker | AI 기능 서버리스 또는 컨테이너로 운영 |

---

### 🔄 AI 작동 흐름

```mermaid
graph TD
    A[질문 입력] --> B[부적절한 요소 필터링]
    B --> C[언어 순화]
    C --> D[클라이언트 전송]
    D --> E[사용자 투표]
    E --> F[투표 데이터 수집]
    F --> G[분석 및 리포트 생성]
    G --> H[운영자 대시보드 제공]