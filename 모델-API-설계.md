<h1><strong>모델 추론 최적화 전략 초안</strong></h1>
<p><strong>(GCP CPU 기반, 고성능 모델 우선)</strong></p>
<hr>
<h2><strong>1. 환경 및 제한 조건</strong></h2>
<ul>
<li><strong>환경</strong>: GCP e2-standard-8 인스턴스 (8 vCPU / 32GB RAM)</li>
<li><strong>예산</strong>: GCP 무료 크레딧 $300 내 소진 - 매달 계정 교체</li>
<li><strong>제한사항</strong>:
<ul>
<li>GPU 미사용 (비용 절감 목적)</li>
<li><strong>추론 시간(latency)은 중요하지 않음</strong>, 대기 가능</li>
</ul>
</li>
<li><strong>우선순위</strong>:
<ol>
<li><strong>추론 능력 (Reasoning)</strong> – 논리 구조 파악 및 핵심 포인트 추론</li>
<li><strong>텍스트 생성 품질</strong> – 문맥을 반영해 적절하고 자연스러운 표현 생성</li>
<li><strong>한국어 이해도</strong> – 입력과 출력 모두 한국어 기반</li>
<li><strong>RAG 및 파인튜닝 호환성</strong> – 최신 키워드 필터링, 외부 지식 연동 가능성</li>
<li><strong>모델 크기 최대화</strong> – RAM 32GB 내 실행 가능한 가장 큰 모델을 우선 고려</li>
</ol>
</li>
</ul>
<blockquote>
<p>전략 방향:</p>
</blockquote>
<blockquote>
<p>환경에서의 실행 가능성과 성능 향상 여부를 기준으로, 더 큰 모델(예: 13B 등)을 INT4 등으로 최적화하여 실제 서비스 적용에 적합한지를 검증하는 방식으로 진행</p>
</blockquote>
<hr>
<h2><strong>2. 모델 후보 리스트 및 평가 기준</strong></h2>

모델명 | 파라미터 수 | 언어 특화 | RAG/Fine-tuning 용이성
-- | -- | -- | --
KULLM3 (Solar-10.7B 기반) | 13B | 한국어/영어 양방언 | 높음: Depth Up-Scaling을 통한 Fine-tuning 최적화 및 Instruction Fine-tuning 용이
OpenChat 3.5 (Mistral-7B 기반) | 13B | 다국어 (한국어 포함) | 높음: C-RLFT 기반 Fine-tuning 전략 사용, 다양한 작업에 효율적
LLaMA 2 13B Chat (Meta) | 13B | 다국어 (주로 영어) | 높음: Supervised Fine-tuning 및 RLHF 지원, RAG 작업에도 적합
GECKO 7B (KIFAI) | 7B | 한국어/영어 이중언어 | 높음: Llama 기반 설계, Fine-tuning 및 통합 용이, 경량 모델로 효율적
KoAlpaca-Polyglot 12.8B (Beomi 팀) | 6B | 한국어 전용 | 중간: LoRA 기반 경량화 및 Fine-tuning 가능, 다국어 작업에는 한계 가능
KORani 13B | 9B | 한국어 특화 (Vicuna 기반 파인튜닝) | 높음


<blockquote>
<p>위 비교 결과와 같이,</p>
</blockquote>
<blockquote>
<p>최적화를 통해 실행 가능한 대형 모델이 실제 환경에서 성능을 향상시킬 경우,</p>
</blockquote>
<blockquote>
<p>해당 모델을 서비스용으로 채택하며,</p>
</blockquote>
<blockquote>
<p>양자화 방식과 실행 구조(예: llama.cpp + gguf)까지 통합 적용</p>
</blockquote>
<!-- notionvc: a8defcf2-2edc-454c-8de5-c8972ee4c3d1 -->