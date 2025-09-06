## RAG란?

- **RAG(Retrieval-Augmented Generation)** 는 검색 증강 생성이라는 뜻으로, AI가 답변을 생성할 때 외부 데이터베이스에서 관련 정보를 먼저 검색한 후, 그 정보를 바탕으로 더 정확하고 최신의 답변을 만드는 기술

- 정의: 모델이 답을 만들기 전에, 외부 지식(문서/DB/위키 등)에서 관련 컨텍스트를 검색(retrieve) 해서 프롬프트에 덧붙이고(augment) 나서 생성(generate) 하도록 하는 방법입니다. 
- 요컨대 *“모델에게 최신·사내 지식을 껴주고 대답하게 한다”* 는 개념이에요. 

- 쉬운 비유 🎯
  - 일반 AI: 머릿속 지식만으로 답변 (기억에만 의존)
  - RAG AI: 도서관에서 책을 찾아보고 + 머릿속 지식을 조합해서 답변

## 🧠 기존 AI vs 🔍 RAG AI 비교

| | 🧠 기존 AI | 🔍 RAG AI |
|---|---|---|
| **작동 방식** | 사용자 질문 → AI 답변 | 사용자 질문 → 검색 → 정보 추출 → AI 답변 |
| **장점** | ✅ 빠른 응답<br>✅ 간단한 구조 | ✅ 최신 정보 활용<br>✅ 전문 지식 확장<br>✅ 정확한 출처 제공 |
| **단점** | ❌ 제한된 지식<br>❌ 최신 정보 부족<br>❌ 전문 도메인 부족 | ❌ 복잡한 구조<br>❌ 약간 느린 응답 |

### 왜 쓰나? 
- 모델 자체 지식은 시점/도메인 한계가 있습니다. RAG는 사실성 향상, 환각 감소, 최신 정보 반영을 위해 효과적입니다. 
- 재학습 없이 지식 베이스만 갱신하면 되니 비용/속도도 유리해요. 
[OpenAI Platform](https://platform.openai.com/docs/guides/optimizing-llm-accuracy/retrieval-augmented-generation-rag?utm_source=chatgpt.com)
[위키백과](https://en.wikipedia.org/wiki/Retrieval-augmented_generation?utm_source=chatgpt.com)

### 어떻게 하냐? 
- 텍스트를 임베딩(벡터) 으로 바꿔 벡터 스토어(혹은 파일 검색) 에 넣고, 질문도 임베딩해 유사도 검색으로 상위 문서를 찾아 프롬프트에 첨부 → 모델이 근거를 바탕으로 답변. 

### 언제 RAG, 언제 파인튜닝?
- 정확성/최신성/사내문서 인용이 중요하면 → RAG
- 스타일/형식/행동 일관성이 핵심이면 → 파인튜닝(또는 구조화 출력) 을 고려. 

### 실제 사용 예시
# 💼 실제 활용 사례

#### 1. 고객 서비스 챗봇
> **질문:** "환불 정책이 어떻게 되나요?"  
> **검색:** `company_policies.pdf` → 환불 관련 섹션 찾기  
> **답변:** "14일 이내 미사용 제품에 한해 100% 환불 가능합니다..."

#### 2. 기술 문서 도우미
> **질문:** "React Hook 사용법을 알려주세요"  
> **검색:** `react_documentation.md` → Hook 관련 내용 찾기  
> **답변:** "React Hook은 함수형 컴포넌트에서 state를 사용할 수 있게..."

#### 3. 법률 상담 AI
> **질문:** "임대차보호법 관련 질문이 있어요"  
> **검색:** `legal_documents/` → 관련 법령 찾기  
> **답변:** "임대차보호법 제00조에 따르면..."

### 예시 코드
```python
# pip install openai numpy
import os, numpy as np
from openai import OpenAI

os.environ["OPENAI_API_KEY"] = "YOUR_API_KEY"
client = OpenAI()

# 1) 예시 문서(사내 FAQ 등 가정)
docs = [
    {"id": "doc1", "text": "우리 회사 휴가 정책: 연차는 연 15일, 반차 가능. 신청은 인사 포털에서."},
    {"id": "doc2", "text": "출근 기록은 모바일 앱으로 가능. 지각 처리 기준은 10분 초과."},
    {"id": "doc3", "text": "원격 근무는 주 2회까지 허용. 보안 VPN 필수 사용."},
]

# 2) 임베딩 생성 (권장: text-embedding-3-small/large)
emb_model = "text-embedding-3-small"  # 가볍고 저렴, 멀티링구얼 우수
doc_vectors = []
for d in docs:
    emb = client.embeddings.create(model=emb_model, input=d["text"]).data[0].embedding
    doc_vectors.append(np.array(emb, dtype=np.float32))

# 3) 질문 임베딩 → 유사도 상위 k개 문서 검색
def top_k(query, k=2):
    q_emb = np.array(client.embeddings.create(model=emb_model, input=query).data[0].embedding, dtype=np.float32)
    def cos_sim(a, b): return float(np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b)))
    sims = [cos_sim(q_emb, v) for v in doc_vectors]
    idxs = np.argsort(sims)[::-1][:k]
    return [docs[i] for i in idxs], [sims[i] for i in idxs]

# 4) 검색 컨텍스트를 포함해 모델 호출 (Chat Completions)
def rag_answer(user_question):
    top_docs, scores = top_k(user_question, k=2)
    context = "\n\n".join([f"- ({scores[i]:.3f}) {top_docs[i]['text']}" for i in range(len(top_docs))])

    system_prompt = (
        "당신은 회사 지식 베이스로 답하는 어시스턴트입니다. "
        "반드시 아래 컨텍스트에 근거해 간결히 답하세요. 모르면 모른다고 하세요."
    )
    user_content = f"질문: {user_question}\n\n[검색 컨텍스트]\n{context}"

    resp = client.chat.completions.create(
        model="gpt-4o-mini",  # 가볍고 빠른 최신 계열을 예시로 사용
        messages=[
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": user_content}
        ],
        temperature=0.2
    )
    return resp.choices[0].message.content

print(rag_answer("원격 근무 규정이 어떻게 되나요?"))

```
