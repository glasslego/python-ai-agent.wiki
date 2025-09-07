## 핵심 개념
### 함수 호출(Function Calling)과 도구 호출(Tool Call)
- 외부 API 호출을 통해 LLM의 기능을 확장
- 날씨, 주가 같은 실시간 데이터 처리 가능
- 도구 호출은 행체인과 같은 프레임워크에서 텍스트로 요청 처리

### RAG (Retrieval-Augmented Generation)
- 검색 증강 생성 기술
- 외부 문서를 참조하여 정확한 답변 생성
- 2024년 GPT-4o 모델은 향상된 RAG 기능 제공

### 랭체인(LangChain)
- 대규모 언어 모델 활용을 위한 프레임워크
- PDF, 웹사이트 등 다양한 데이터 소스 처리
- 애플리케이션 개발 간소화

## 주요 LLM 서비스 종류
- ChatGPT - OpenAI의 대표 모델
  - https://openai.com/chatgpt
- Claude - Anthropic의 모델 (Haiku, Sonnet, Opus)
  - https://claude.ai
- Gemini - Google의 멀티모달 AI
  - https://gemini.google.com
- Perplexity - 검색 엔진 통합 AI
  - https://www.perplexity.ai
- DeepSeek - 중국 오픈소스 모델
  - https://www.deepseek.com

### LLM 프로그래밍 경험의 중요성

- 단순 사용을 넘어 프로그래밍으로 활용
- 예: 기존 업무를 자동화하는 기능 개발
- 목표: 목적에 맞게 단순히 업무를 자동화하

### ChatGPT의 주요 진화
- 2023년 다양한 생성형 AI 출시 (음악, 이미지, 동영상 생성)
- Function Calling → Tool Call로 진화
- GPT-4는 멀티모달 지원 (텍스트, 이미지, 음성)

---
LLM에서 **Function Calling에서 Tool Call로의 진화** 는 AI 시스템이 외부 도구와 상호작용하는 방식의 발전을 의미합니다.

## Function Calling (1세대)

**개념:**
- LLM이 미리 정의된 특정 함수를 호출하는 방식
- 함수의 이름, 매개변수, 반환값이 고정적으로 정의됨

**특징:**
```python
# 예시: 날씨 정보 함수
def get_weather(location: str, date: str) -> str:
    return f"{location}의 {date} 날씨 정보"

# LLM이 이 함수를 호출
function_call = {
    "name": "get_weather",
    "arguments": {"location": "서울", "date": "2024-01-15"}
}
```

**한계:**
- 함수별로 개별 구현 필요
- 확장성 제한
- 복잡한 워크플로우 처리 어려움

## Tool Call (2세대)

**개념:**
- 더 포괄적이고 유연한 도구 사용 개념
- 단순 함수를 넘어서 복합적인 도구와 워크플로우 지원

**주요 발전사항:**

### 1. **도구의 추상화**
```python
# Tool Call은 더 일반화된 인터페이스
class Tool:
    def __init__(self, name, description, parameters):
        self.name = name
        self.description = description
        self.parameters = parameters
    
    def execute(self, **kwargs):
        # 실제 도구 실행 로직
        pass
```

### 2. **복합 도구 지원**
- 웹 검색 도구
- 코드 실행 도구
- 파일 시스템 접근 도구
- API 클라이언트 도구
- 데이터베이스 쿼리 도구

### 3. **연쇄적 도구 사용**
```python
# 예시: 복잡한 작업 체인
1. 웹 검색으로 정보 수집
2. 데이터 분석 도구로 처리
3. 차트 생성 도구로 시각화
4. 파일 저장 도구로 결과 저장
```

### 4. **동적 도구 발견**
- 런타임에 사용 가능한 도구 탐색
- 도구 간 의존성 자동 해결
- 상황에 맞는 최적 도구 선택

## 실제 구현 차이

### Function Calling 방식:
```python
# OpenAI Function Calling
functions = [
    {
        "name": "calculate",
        "description": "수학 계산 수행",
        "parameters": {
            "type": "object",
            "properties": {
                "expression": {"type": "string"}
            }
        }
    }
]
```

### Tool Call 방식:
```python
# LangChain Tool 방식
from langchain.tools import Tool, DuckDuckGoSearchRun
from langchain.agents import initialize_agent

tools = [
    DuckDuckGoSearchRun(),
    Tool(
        name="Calculator",
        description="수학 계산 수행",
        func=lambda x: eval(x)
    ),
    # 더 많은 도구들...
]

agent = initialize_agent(tools, llm, agent_type="zero-shot-react-description")
```

## 주요 이점

### 1. **확장성**
- 새로운 도구를 쉽게 추가
- 기존 도구의 조합으로 새로운 기능 생성

### 2. **유연성**
- 상황에 따른 도구 선택
- 다양한 도구 인터페이스 지원

### 3. **자율성**
- AI가 스스로 필요한 도구 판단
- 복잡한 문제 해결을 위한 도구 체인 구성

### 4. **재사용성**
- 도구들의 모듈화
- 다른 AI 시스템에서도 동일한 도구 활용

## 실제 활용 사례

**Function Calling 시대:**
- 날씨 조회
- 간단한 계산
- 데이터베이스 쿼리

**Tool Call 시대:**
- 복합적인 리서치 작업
- 멀티모달 콘텐츠 생성
- 자동화된 워크플로우 실행
- 실시간 데이터 분석 및 시각화

---

## LLM 활용을 위한 6가지 핵심 기술 (상세 정리)
### 1. Function Calling / Tool Call 활용

개념: LLM이 외부 API나 도구를 호출하여 기능 확장
구현 방법:

OpenAI API의 function_calling 파라미터 설정
함수 정의와 파라미터를 JSON 스키마로 정의
LLM이 필요시 자동으로 함수 호출


활용 예시:

실시간 날씨 정보 조회
데이터베이스 쿼리 실행
계산기 기능 통합
외부 서비스 API 연동

### 2. 프롬프트 엔지니어링 (Prompt Engineering)

개념: 효과적인 질문/지시문 작성 기법
핵심 전략:

Few-shot learning: 예시를 포함한 프롬프트
Chain-of-thought: 단계별 사고 과정 유도
Role playing: 특정 역할 부여


최적화 방법:

명확하고 구체적인 지시
컨텍스트와 제약 조건 명시
원하는 출력 형식 지정

### 3. RAG (Retrieval-Augmented Generation) 구현

구성 요소:

문서 임베딩: 텍스트를 벡터로 변환
벡터 데이터베이스: 효율적인 검색을 위한 저장소
검색 엔진: 유사도 기반 문서 검색


구현 단계:

문서 수집 및 전처리
청크 단위로 분할 (chunk_size 설정)
임베딩 생성 및 벡터 DB 저장
쿼리 임베딩과 유사도 검색
검색된 문서로 컨텍스트 생성
LLM에 컨텍스트와 함께 질문 전달

### 4. 파인튜닝 (Fine-tuning) 전략

방법론:

Full fine-tuning: 전체 모델 파라미터 조정
LoRA (Low-Rank Adaptation): 효율적인 부분 학습
QLoRA: 양자화를 통한 메모리 효율성 향상


데이터 준비:

도메인 특화 데이터셋 구축
입력-출력 쌍 형식으로 정리
데이터 품질 관리 및 검증


### 5. 멀티모달 처리 (Multimodal Processing)

지원 형식:

텍스트 + 이미지 동시 처리
음성 인식 및 생성
비디오 분석


구현 방법:

Vision API 활용 (GPT-4V, Claude Vision)
이미지 임베딩과 텍스트 임베딩 결합
크로스 모달 어텐션 메커니즘 활용

### 6. LangChain/LangGraph 프레임워크 활용

핵심 컴포넌트:

Chains: 작업 순차 실행
Agents: 자율적 의사결정
Memory: 대화 맥락 유지
Tools: 외부 도구 통합


고급 기능:

LangGraph로 복잡한 워크플로우 구성
조건부 분기 및 루프 처리
병렬 처리 및 비동기 실행
상태 관리 및 체크포인팅


실제 구현 예시:

문서 Q&A 시스템
대화형 에이전트
데이터 분석 파이프라인
자동화된 리서치 도구