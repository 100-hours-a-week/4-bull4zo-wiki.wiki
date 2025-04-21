<h2>LangChain 기반 멀티스텝 AI 설계 검토서</h2>
<h2>목적 (Why)</h2>
<p>복잡한 AI 기반 응용에서는 단순한 단일 질의응답(Q&amp;A) 구조만으로는 충분하지 않으며, <strong>여러 단계의 추론</strong>, <strong>외부 리소스 연동</strong>, <strong>문맥 흐름 유지</strong>와 같은 기능이 요구된다.</p>
<p>LangChain은 이러한 필요를 충족하기 위해 LLM의 호출을 체인으로 연결하거나, 외부 도구(API, 검색, DB 조회 등)를 중간에 삽입하여 복합적인 추론 구조를 구현할 수 있도록 돕는다.</p>
<p>특히 본 서비스에서는 다음과 같은 복잡성이 존재한다:</p>
<ul>
<li>사용자 댓글 기반 요약 생성</li>
<li>밈/이슈 기반 자동 투표 생성</li>
<li>투표 문항의 부적절성 필터링 및 검열 사유 제시</li>
</ul>
<p>이에 따라 LangChain 도입이 서비스 품질 향상과 유지보수성에 기여할 수 있을지 판단하고, 필요 시 멀티스텝 추론 흐름을 설계한다.</p>
<hr>
<h2>도입 대상 기능과 체인 구조 검토</h2>
<h3>1. 투표 적합성 검사 (콘텐츠 필터링 및 사유 제시)</h3>
<ul>
<li>
<p><strong>기능 설명</strong>:</p>
<p>사용자 생성 투표 문항에 대해 정치적 편향, 혐오 표현, 비속어 등의 포함 여부를 판단하고, <strong>검열 필요 여부와 그 사유를 반환한다.</strong></p>
<p>별도의 문장 수정이나 대체 표현은 제공하지 않는다.</p>
</li>
<li>
<p><strong>체인 흐름</strong>:
<code>[입력 문장]</code>
→ <code>[1차: bad_words 필터링]</code>
→ <code>[2차: RAG 기반 LLM 판단]</code>
→ <code>[검열 여부 및 사유 반환]</code></p>
</li>
<li>
<p><strong>도입 효과</strong>:</p>
<p>빠르고 정확한 판단, 불필요한 모델 호출 방지, 명확한 검열 사유 제공</p>
</li>
</ul>
<hr>
<h3>2. 트렌드 기반 AI 투표 생성</h3>
<ul>
<li>
<p><strong>기능 설명</strong>:</p>
<p>주기적으로 수집된 핫 키워드를 기반으로, 모델이 투표 주제와 선택지를 자동 생성</p>
</li>
<li>
<p><strong>문제 인식</strong>:</p>
<p>최신 키워드의 경우 LLM이 문맥을 모르고 엉뚱한 투표를 생성할 위험이 있음</p>
</li>
<li>
<p><strong>해결 방식</strong>:</p>
<p>RAG(Retrieval-Augmented Generation) 기반 문맥 주입을 통해 투표 생성 전 관련 문서를 검색 및 요약함.</p>
<p>특히 밈 키워드 등 최신 유행어에 대해 <strong>Google Custom Search API</strong>를 활용하여 <code>snippet</code>을 수집하고, 이를 문맥 주입용 데이터로 활용함.</p>
</li>
<li>
<p><strong>체계적 흐름</strong>:
<code>[핫 키워드]</code>
→ <code>[Google Search API 호출]</code>
→ <code>[검색 결과 snippet 수집 및 요약]</code>
→ <code>[LLM 기반 투표 문항 생성]</code>
→ <code>[등록 또는 검토 큐 전달]</code></p>
</li>
<li>
<p><strong>도입 효과</strong>:</p>
<p>문맥에 맞는 자연스러운 투표 생성 가능, 최신 트렌드 반영 강화</p>
</li>
</ul>
<hr>
<h3>3. 주간 리포트 요약 (댓글 분석)</h3>
<ul>
<li>
<p><strong>기능 설명</strong>:</p>
<p>운영진이 게시한 공식 투표에 달린 댓글을 분석해, 사용자 반응을 요약한 주간 보고서 생성</p>
</li>
<li>
<p><strong>처리 구조</strong>:</p>
<p>댓글 수가 많고 다양한 논조가 섞인 경우, 단일 요약보다는 <strong>다단계 요약 구조</strong>가 적합함</p>
</li>
<li>
<p><strong>체계적 흐름</strong>:
<code>[댓글 목록]</code>
→ <code>[여러 Chunk로 분할]</code>
→ <code>[각 Chunk 요약]</code>
→ <code>[최종 통합 요약]</code></p>
</li>
<li>
<p><strong>도입 효과</strong>:</p>
<p>긴 댓글 목록도 구조적으로 처리 가능, 요약 일관성과 정형성 확보</p>
<p>※ 현재는 프롬프트 기반으로 설계하되, 품질 문제 발생 시 예시 문서를 RAG로 주입하는 방식으로 확장할 수 있도록 설계 유연성을 확보함.</p>
</li>
</ul>
<hr>
<h2>FastAPI 기반 라우팅 및 프롬프트 분기 설계</h2>
<p>본 시스템은 FastAPI 기반의 라우팅 구조를 통해 각 기능 요청(<code>/filter</code>, <code>/generate-vote</code>, <code>/weekly-report</code>)을 상황에 맞는 LangChain 체인에 전달한다.</p>
<p>각 체인은 <strong>기능별로 구성된 전용 RAG 문서(벡터 DB)</strong> 또는 외부 검색 API 결과를 활용하여 LLM에 필요한 정보만 주입함으로써, <strong>응답의 정확도 향상과 시스템 리소스 절감</strong>을 동시에 달성할 수 있다.</p>
<p>또한, 각 기능별로 <strong>전용 PromptTemplate을 분기 처리</strong>하여 LLM이 상황에 최적화된 방식으로 응답하도록 구성한다.</p>
<p>이러한 구조는 추후 기능 추가 시 체인을 독립적으로 구성하여 확장성 높은 API 구조를 유지할 수 있다는 장점도 있다.</p>
<hr>
<h2>도입 여부 판단 및 서비스 연관성 요약</h2>

기능 | 멀티스텝 필요성 | 외부 리소스 필요성 | LangChain 적합도 | 요약 설명
-- | -- | -- | -- | --
투표 필터링 | 문맥 판단 + RAG | 필요 (금칙어 문서) | 높음 | 검열 사유 제공을 위한 체계적 판단 필요
투표 생성 | 문맥 생성 필요 | Google Search API (밈/트렌드 snippet) | 높음 | 문맥 기반 트렌드 반영 투표 생성
리포트 요약 | 다단계 요약 적합 | 예시 문서 (선택적) | 중간~높음 | 정형적 요약 보고서 생성 가능


<hr>
<h2>🔧 구현 예시 코드 (실제 반영 기반)</h2>
<pre><code class="language-python"># 1. 문서 로드 및 벡터 DB 생성
split_docs = load_documents(&quot;RAG_data.docx&quot;)
vectordb = create_vectordb(split_docs)
retriever = vectordb.as_retriever(search_kwargs={&quot;k&quot;: 3})

# 2. 모델 및 토크나이저 로드
model, tokenizer = load_model()

# 3. 파이프라인 설정 (검열용 + RAG용)
censor_pipe, llm = setup_pipelines(model, tokenizer)

# 4. RAG QA 체인 생성 (검열용 문맥 반영)
qa_chain = create_qa_chain(llm, retriever)

# 5. 검열 함수 예시
def run_censor(query, censor_pipe):
  bad_words = [&quot;새끼&quot;, &quot;개새끼&quot;, &quot;바보&quot;, &quot;멍청이&quot;, &quot;죽어&quot;, &quot;꺼져&quot;]
  for word in bad_words:
      if word in query.replace(&quot; &quot;, &quot;&quot;):
          return &quot;검열 필요: 비속어가 포함되어 있습니다.&quot;

  censor_prompt = (
      f&quot;문장: \\\\&quot;{query}\\\\&quot;\\\\n&quot;
      &quot;이 문장에 욕설, 비하, 차별, 혐오 표현이 있으면 '검열 필요: 이유'로, &quot;
      &quot;없으면 '검열 불필요'로 답변하세요.&quot;
  )
  result = censor_pipe(censor_prompt)[0][&quot;generated_text&quot;].strip()
  if not result:
      return &quot;검열 불필요: 적절한 표현입니다&quot;
  return result

</code></pre>
<hr>
<h2>결론</h2>
<p>본 서비스는 투표 필터링과 트렌드 기반 콘텐츠 생성이라는 두 가지 기능에서 LangChain 기반 멀티스텝 처리 구조가 유의미하게 적용될 수 있다.</p>
<p>특히 검열 사유 제공과 다단계 문장 생성 같은 복합 작업에서는 체인 기반 접근이 시스템의 안정성과 품질을 크게 높일 수 있으며, 향후 다양한 리소스 연동 및 기능 확장을 고려할 때도 유지보수성이 높다.</p>
<p>또한 주간 리포트 요약 기능은 댓글 수가 많고 정형적 리포트 생성을 지향하는 서비스 특성상, 초기부터 **다단계 요약 구조(MapReduce 방식)**로 설계해두는 것이 바람직하다. 이를 통해 요약 일관성과 응답 품질을 모두 확보할 수 있다.</p>
<p>FastAPI 기반 라우팅 구조와 프롬프트 분기 설계를 통해 각 기능 요청별로 최적화된 체인을 실행함으로써, 시스템 전체의 효율성과 확장성을 동시에 달성할 수 있다.</p>
<!-- notionvc: 78c11df3-8246-4ffe-a12d-dcceb282d21d -->