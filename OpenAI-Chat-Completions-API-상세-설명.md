# OpenAI Chat Completions API 상세 설명

## 📋 기본 구조

```python
response = self.openai_client.chat.completions.create(
    model="gpt-3.5-turbo",
    messages=[
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": text}
    ],
    temperature=0.1
)
```

## 🤖 model (모델 선택)

### 사용 가능한 모델들

```python
# GPT-4 시리즈 (가장 강력, 높은 비용)
"gpt-4"                 # 기본 GPT-4
"gpt-4-turbo"           # 더 빠른 GPT-4
"gpt-4o"                # 최신 GPT-4 Omni

# GPT-3.5 시리즈 (균형잡힌 성능/비용)
"gpt-3.5-turbo"         # 가장 많이 사용
"gpt-3.5-turbo-16k"     # 더 긴 컨텍스트 지원
```

### 모델별 특징 비교

| 모델 | 컨텍스트 길이 | 비용 | 성능 | 사용 케이스 |
|------|---------------|------|------|-------------|
| gpt-4 | 8K tokens | 높음 | 최고 | 복잡한 추론, 창작 |
| gpt-4-turbo | 128K tokens | 중상 | 최고 | 긴 문서 분석 |
| gpt-3.5-turbo | 4K tokens | 낮음 | 좋음 | 일반적인 챗봇, 요약 |

## 💬 messages (대화 메시지 배열)

### 메시지 구조

```python
messages = [
    {"role": "system", "content": "시스템 지시사항"},
    {"role": "user", "content": "사용자 입력"},
    {"role": "assistant", "content": "AI 응답"},
    {"role": "user", "content": "후속 질문"}
]
```

### role 타입별 상세 설명과 활용법

#### 🛠️ "system" 역할 - AI의 정체성과 규칙 설정

**언제 사용하나요?**
- AI의 성격, 전문성, 응답 스타일을 정의할 때
- 출력 형식을 강제할 때 (JSON, XML, 특정 구조)
- 금지사항이나 제약조건을 설정할 때

**상세 예시들:**

```python
# 1. 전문가 페르소나 설정
system_news_analyst = """
당신은 20년 경력의 전문 뉴스 분석가입니다.
- 객관적이고 중립적인 관점 유지
- 감정적 표현보다는 사실 기반 분석
- 정치적 편향성 배제
- 통계와 데이터를 중시하는 분석 스타일
"""

# 2. 구조화된 출력 강제
system_json_format = """
모든 응답을 반드시 다음 JSON 형식으로 제공하세요:
{
    "sentiment": "positive/negative/neutral",
    "confidence": 0.0-1.0,
    "keywords": ["키워드1", "키워드2", "키워드3"],
    "category": "정치/경제/사회/문화/국제/스포츠",
    "summary": "3줄 요약",
    "impact_score": 1-10
}
다른 형태의 응답은 절대 하지 마세요.
"""

# 3. 제약조건과 금지사항
system_safe_analysis = """
뉴스 분석 시 다음 규칙을 준수하세요:
- 개인 사생활 관련 추측 금지
- 확인되지 않은 정보에 대한 단정적 판단 금지  
- 선정적이거나 자극적인 표현 사용 금지
- 특정 정치 성향으로 치우친 해석 금지
- 불확실한 내용은 반드시 "추정", "가능성" 등의 표현 사용
"""

# 4. 단계별 분석 프로세스 지시
system_step_by_step = """
뉴스 분석을 다음 단계로 수행하세요:
1. 핵심 사실 추출 (5W1H)
2. 관련 이해관계자 파악
3. 사회적 영향도 평가
4. 감정적 톤 분석
5. 향후 전망 및 시사점 도출
각 단계마다 명확히 구분하여 설명하세요.
"""
```

#### 👤 "user" 역할 - 실제 작업 요청과 데이터

**언제 사용하나요?**
- 분석할 실제 데이터를 전달할 때
- 구체적인 질문이나 요청을 할 때
- 추가 정보나 맥락을 제공할 때

**상세 예시들:**

```python
# 1. 기본 뉴스 분석 요청
user_basic_request = """
다음 뉴스를 분석해주세요:

[뉴스 제목] 정부, 내년 최저임금 1만2천원으로 인상 발표
[뉴스 내용] 정부는 오늘 내년도 최저임금을 시간당 1만2천원으로 확정했다고 발표했다. 
이는 올해 대비 8.3% 인상된 금액으로, 노동계는 환영하는 반면 경영계는 부담을 호소하고 있다...
"""

# 2. 비교 분석 요청
user_comparison_request = """
다음 두 뉴스의 관점 차이를 분석해주세요:

[뉴스A - 조선일보] "최저임금 급상승, 중소기업 고용 위축 우려"
[내용A] ...

[뉴스B - 한겨레] "최저임금 인상, 소득격차 해소 기대"  
[내용B] ...

두 언론사의 프레이밍 차이와 숨겨진 관점을 분석해주세요.
"""

# 3. 특정 관점에서의 분석 요청
user_specific_perspective = """
투자자 관점에서 다음 뉴스를 분석해주세요:

[뉴스] 테슬라, 한국에 슈퍼차저 스테이션 100개소 추가 설치 계획 발표

다음 항목에 대해 분석해주세요:
- 관련 한국 기업들에게 미칠 영향
- 주식 시장 반응 예측
- 투자 기회 및 리스크 요인
"""

# 4. 데이터와 함께 복합 분석 요청
user_with_data = """
첨부된 여론조사 데이터와 함께 다음 뉴스를 분석해주세요:

[뉴스] 정부 부동산 정책에 대한 국민 여론 조사 결과 발표

[여론조사 데이터]
- 찬성: 35%
- 반대: 45% 
- 모름/무응답: 20%
- 연령별 차이: 20대 찬성 55%, 50대 찬성 18%

여론조사 결과와 뉴스 보도 사이의 간극이 있다면 그 원인을 분석해주세요.
"""
```

#### 🤖 "assistant" 역할 - 대화 맥락과 연속성 유지

**언제 사용하나요?**
- 이전 대화 내용을 참조해야 할 때
- 다단계 분석이나 후속 질문이 있을 때
- AI의 이전 응답을 기반으로 계속 진행할 때

**상세 예시들:**

```python
# 1. 연속 대화 - 심화 분석
conversation_deepdive = [
    {"role": "user", "content": "삼성전자 실적 발표 뉴스 분석해줘"},
    {"role": "assistant", "content": """
    삼성전자 Q3 실적 분석:
    - 매출: 67조원 (전년 동기 대비 12% 증가)
    - 영업이익: 10.8조원 (전년 동기 대비 8% 감소)
    - 메모리 반도체 부문이 주요 성장 동력
    - 스마트폰 부문은 경쟁 심화로 수익성 하락
    """},
    {"role": "user", "content": "그럼 경쟁사인 애플과 비교하면 어떨까?"}, # 맥락 유지
    {"role": "assistant", "content": """
    삼성 vs 애플 비교 분석:
    앞서 분석한 삼성전자 실적을 기준으로...
    """},
    {"role": "user", "content": "투자자 관점에서 어느 쪽이 더 유리해?"} # 추가 심화
]

# 2. 다단계 분석 프로세스
multi_step_analysis = [
    {"role": "user", "content": "기후변화 관련 뉴스들을 종합 분석해줘"},
    {"role": "assistant", "content": "5개 주요 뉴스를 분석했습니다: 1) COP28 결과, 2) 극한 기후 현상..."},
    {"role": "user", "content": "이 중에서 한국에 가장 직접적 영향을 주는 건 뭐야?"},
    {"role": "assistant", "content": "앞서 분석한 5개 뉴스 중 한국에 가장 직접적인 영향은..."},
    {"role": "user", "content": "그럼 정부가 대응해야 할 우선순위는?"} # 연속적 심화
]

# 3. 오류 수정 및 보완
error_correction = [
    {"role": "user", "content": "북한 관련 뉴스 분석해줘"},
    {"role": "assistant", "content": "북한 미사일 발사 관련 분석... [일부 부정확한 정보 포함]"},
    {"role": "user", "content": "아니야, 이건 미사일이 아니라 위성 발사였어"},
    {"role": "assistant", "content": "죄송합니다. 제가 잘못 이해했네요. 위성 발사로 수정하여 다시 분석하겠습니다..."}
]

# 4. 개인화된 연속 분석
personalized_flow = [
    {"role": "user", "content": "IT 업계 트렌드 뉴스 분석해줘. 나는 AI 스타트업 CEO야"},
    {"role": "assistant", "content": "AI 스타트업 CEO 관점에서 분석드리겠습니다..."},
    {"role": "user", "content": "우리 회사는 B2B SaaS 중심이야"},
    {"role": "assistant", "content": "B2B SaaS 스타트업 CEO라는 배경을 고려하여 앞선 분석을 보완하면..."},
    {"role": "user", "content": "경쟁사 동향도 알고 싶어"} # 개인 맥락 축적
]
```

### 🎯 role 조합 전략과 베스트 프랙티스

#### 효과적인 role 조합 패턴

```python
# 패턴 1: 전문가 + 구조화된 요청
def create_expert_analysis_prompt(news_text, expertise_area):
    return [
        {
            "role": "system", 
            "content": f"당신은 {expertise_area} 전문가입니다. 항상 JSON 형식으로 응답하세요."
        },
        {
            "role": "user",
            "content": f"다음 뉴스를 전문가 관점에서 분석해주세요:\n{news_text}"
        }
    ]

# 패턴 2: 단계별 가이드 + 예시 제공
def create_guided_analysis_prompt(news_text):
    return [
        {
            "role": "system",
            "content": "단계별로 체계적인 뉴스 분석을 수행하세요."
        },
        {
            "role": "user",
            "content": "예시: 이런 식으로 분석해주세요"
        },
        {
            "role": "assistant",
            "content": "네, 단계별 분석 예시를 보여드리겠습니다..."
        },
        {
            "role": "user",
            "content": f"이제 이 뉴스를 같은 방식으로 분석해주세요:\n{news_text}"
        }
    ]

# 패턴 3: 다중 관점 분석
def create_multi_perspective_prompt(news_text):
    return [
        {
            "role": "system",
            "content": "같은 뉴스를 서로 다른 3가지 관점에서 분석하세요."
        },
        {
            "role": "user",
            "content": f"뉴스: {news_text}\n\n1.정부 관점 2.시민 관점 3.기업 관점에서 각각 분석"
        }
    ]
```

#### 🚫 흔한 실수와 주의사항

```python
# ❌ 잘못된 사용법
bad_examples = [
    # 1. system에 데이터 포함
    {"role": "system", "content": "이 뉴스를 분석하세요: [긴 뉴스 텍스트]"},  # 잘못됨
    
    # 2. user에 설정 정보 포함  
    {"role": "user", "content": "당신은 전문가입니다. 이 뉴스 분석하세요."},  # 잘못됨
    
    # 3. assistant를 임의로 조작
    {"role": "assistant", "content": "제가 만든 가짜 응답입니다."}  # 잘못됨
]

# ✅ 올바른 사용법
good_examples = [
    # 1. 역할 분리 명확히
    {"role": "system", "content": "당신은 뉴스 전문가입니다."},
    {"role": "user", "content": "이 뉴스를 분석하세요: [뉴스 텍스트]"},
    
    # 2. 실제 대화 기록만 assistant에 포함
    {"role": "assistant", "content": "실제 AI가 응답한 내용만 포함"}
]
```

## 🌡️ temperature (창의성 조절)

### 값 범위와 의미

- **범위**: 0.0 ~ 2.0
- **0.0**: 가장 결정론적, 항상 같은 답변
- **1.0**: 기본값, 균형잡힌 창의성
- **2.0**: 매우 창의적, 예측 불가능

### 용도별 권장 설정

```python
temperature_guide = {
    0.0: "번역, 문법 검사, 정확한 분류",
    0.1: "뉴스 분석, 감정 분석, 데이터 처리",
    0.3: "요약, 질문 답변",
    0.7: "일반 대화, 브레인스토밍",
    1.0: "창작, 아이디어 생성",
    1.5: "시, 소설 창작",
    2.0: "실험적 창작 (일관성 떨어질 수 있음)"
}
```

## 🔧 추가 중요 매개변수들

### max_tokens (응답 길이 제한)

```python
response = client.chat.completions.create(
    model="gpt-3.5-turbo",
    messages=messages,
    max_tokens=500,  # 최대 500 토큰까지만 응답
    temperature=0.1
)
```

### top_p (핵심 샘플링)

```python
# temperature 대신 사용 가능
top_p=0.1  # 상위 10% 확률의 토큰만 고려
```

### stop (응답 중단 문자열)

```python
stop=["\n", "END", "---"]  # 이 문자들을 만나면 응답 중단
```

### presence_penalty & frequency_penalty (반복 제어)

```python
presence_penalty=0.6,    # 새로운 주제 장려
frequency_penalty=0.5    # 반복 단어 억제
```

## 💡 뉴스 분석용 최적화 예시

```python
def analyze_news_with_llm(self, news_text, analysis_type):
    # 분석 유형별 시스템 프롬프트
    system_prompts = {
        "sentiment": """당신은 전문 감정 분석가입니다. 
        뉴스 기사의 감정을 분석하여 다음 형태로 응답하세요:
        {"sentiment": "positive/negative/neutral", "confidence": 0.85, "reason": "판단 근거"}""",
        
        "summary": """당신은 뉴스 요약 전문가입니다. 
        복잡한 뉴스를 3줄로 요약하고, 핵심 키워드 3개를 추출하세요.""",
        
        "topic": """당신은 토픽 분류 전문가입니다.
        뉴스를 다음 카테고리로 분류하세요: 정치, 경제, 사회, 문화, 국제, 스포츠"""
    }
    
    response = self.openai_client.chat.completions.create(
        model="gpt-3.5-turbo",
        messages=[
            {"role": "system", "content": system_prompts[analysis_type]},
            {"role": "user", "content": f"다음 뉴스를 분석해주세요:\n\n{news_text}"}
        ],
        temperature=0.1,  # 일관된 분석을 위해 낮게 설정
        max_tokens=300,   # 응답 길이 제한
        top_p=0.9        # 다양성은 유지하되 안정성 중시
    )
    
    return response.choices[0].message.content
```

## 📊 비용 최적화 팁

1. **모델 선택**: 용도에 맞는 최소 성능 모델 사용
2. **토큰 관리**: `max_tokens`로 응답 길이 제한
3. **배치 처리**: 여러 분석을 한 번에 요청
4. **캐싱**: 동일한 뉴스는 결과 저장 후 재사용

