**프로젝트 이름 AI Wiki**

[서비스 바로가기](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/서비스_URL)

[AI 관련 Repository](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/AI_레포_URL)

---

### 📚 목차

> - [설계 문서](#설계-문서)
> - [AI 기능 개요](#ai-기능-개요)  
> - [사용 기술](#사용-기술)  
> - [AI 작동 흐름](#ai-작동-흐름)  
> - [예시 입력/출력](#예시-입력출력)  
> - [트러블 슈팅](#트러블-슈팅)  
> - [참고 자료](#참고-자료)

---

### 설계 문서

1. [모델 API 설계](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%EB%AA%A8%EB%8D%B8-API-%EC%84%A4%EA%B3%84)
2. [모델 추론 성능 최적화](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%EB%AA%A8%EB%8D%B8-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)
3. [서비스 아키텍처 모듈화](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94)
4. [LangChain 기반 멀티스텝 구현 검토](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/LangChain-%EA%B8%B0%EB%B0%98-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%EC%84%A4%EA%B3%84-%EA%B2%80%ED%86%A0%EC%84%9C)
5. [RAG 적용 설계](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/RAG-%EC%A0%81%EC%9A%A9-%EC%84%A4%EA%B3%84)
6. [MCP 활용 설계](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/MCP-%ED%99%9C%EC%9A%A9-%EC%84%A4%EA%B3%84)
7. [서비스 인프라 확장성과 모니터링 설계](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%95%EC%9E%A5%EC%84%B1%EA%B3%BC-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EA%B3%84)
8. [최종 통합 설계 및 회고](https://github.com/100-hours-a-week/4-bull4zo-wiki/wiki/%EC%B5%9C%EC%A2%85-%ED%86%B5%ED%95%A9-%EC%84%A4%EA%B3%84-%EB%B0%8F-%ED%9A%8C%EA%B3%A0)

### 🧠 AI 기능 개요

- AI는 사용자 질문에 포함된 **부적절하거나 공격적인 콘텐츠를 필터링** 합니다.
- AI는 **흥미로운 투표 주제** 를 생성하여 제공합니다.
- AI는 그룹 내 투표 및 댓글 데이터를 분석하여 **그룹 소유자 및 관리자에게 리포트와 인사이트를 제공** 합니다.

---

### 🛠 사용 기술 (업데이트 필요)

| 분류 | 도구 / 기술 | 설명 |
| --- | --- | --- |
| AI 모델 | LLM (선정 중) | 문자열 검열, 생성, 분석을 위한 모델 |
| 도구 | PyTorch, FastAPI, LangChain, RAG, MCP | 개발 및 모델 성능 향상/최적화 도구 |
| 배포 환경 | GCP, AWS Lambda, Docker | AI 기능 서버리스 또는 컨테이너로 운영 |

---

### 🔄 AI 작동 흐름 (업데이트 필요)

```mermaid
graph TD
    A[질문 입력] --> B[부적절한 요소 필터링]
    B --> C[언어 순화]
    C --> D[클라이언트 전송]
    D --> E[사용자 투표]
    E --> F[투표 데이터 수집]
    F --> G[분석 및 리포트 생성]
    G --> H[운영자 대시보드 제공]