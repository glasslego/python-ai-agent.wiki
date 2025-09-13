# Function Calling과 Tool Calling 

## Function Calling이란?

**Function Calling**은 LLM(Large Language Model)이 단순히 텍스트만 생성하는 것을 넘어서, 외부 도구나 API를 직접 호출할 수 있게 해주는 기능입니다.

### 기본 개념

일반적인 LLM은 이렇게 작동합니다:
- 사용자: "오늘 서울 날씨 어때?"
- LLM: "죄송합니다. 실시간 정보는 제공할 수 없습니다..."

하지만 Function Calling이 가능한 LLM은:
- 사용자: "오늘 서울 날씨 어때?"
- LLM: 날씨 API를 호출 → 실제 날씨 데이터를 받아옴 → "서울은 현재 15도이고 맑습니다"

### Function Calling의 작동 원리

1. **함수 정의**: 먼저 LLM이 사용할 수 있는 함수들을 정의합니다
   ```json
   {
     "name": "get_weather",
     "description": "특정 도시의 현재 날씨를 가져옵니다",
     "parameters": {
       "city": "도시명"
     }
   }
   ```

2. **의도 파악**: LLM이 사용자 질문을 분석해서 어떤 함수를 호출해야 하는지 판단

3. **함수 호출**: 적절한 매개변수와 함께 함수를 호출

4. **결과 활용**: 함수 실행 결과를 받아서 자연스러운 응답으로 가공

### 실제 활용 사례

- **계산기**: 복잡한 수학 계산
- **데이터베이스 조회**: 사용자 정보나 제품 정보 검색
- **외부 API 연동**: 날씨, 뉴스, 주식 정보 등
- **파일 조작**: 파일 읽기/쓰기/삭제
- **이메일 발송**: 자동으로 메일 전송

## RAG와의 차이점

### RAG (Retrieval-Augmented Generation)

RAG는 **정보 검색 + 생성**의 조합입니다:

1. **검색 단계**: 질문과 관련된 문서나 정보를 데이터베이스에서 찾음
2. **생성 단계**: 찾은 정보를 바탕으로 답변 생성

**예시:**
- 사용자: "우리 회사 휴가 정책이 어떻게 되지?"
- RAG 시스템: 회사 문서에서 휴가 관련 내용 검색 → 해당 내용을 바탕으로 답변 생성

### 주요 차이점

| 구분 | Function Calling | RAG |
|------|-----------------|-----|
| **목적** | 실시간 작업 수행 | 기존 정보 활용 |
| **데이터** | 동적 데이터 (API, DB) | 정적 문서/지식 |
| **작업 유형** | 계산, 조작, 실행 | 검색, 참조, 설명 |
| **실시간성** | 높음 | 낮음 (저장된 정보 기준) |

### 언제 어떤 걸 사용할까?

**Function Calling이 적합한 경우:**
- "지금 주식 가격은?"
- "이메일 보내줘"
- "파일을 삭제해줘"
- "계산해줘: 234 × 567"

**RAG가 적합한 경우:**
- "회사 규정에 따르면 연차는 어떻게 사용하지?"
- "이 제품의 사용법을 알려줘"
- "법률 조항을 찾아줘"

### 함께 사용하기

실제로는 두 기술을 함께 사용하는 경우가 많습니다:

1. RAG로 관련 정보를 찾고
2. Function Calling으로 추가 작업 수행
3. 종합적인 답변 제공

예를 들어, "우리 회사 매출 현황을 분석해줘"라는 질문에:
- RAG: 회사 문서에서 매출 관련 정보 검색
- Function Calling: 데이터베이스에서 최신 매출 데이터 조회 + 차트 생성
---
## Function Calling vs Tool Calling

### Function Calling (1세대)
```json
{
  "function_call": {
    "name": "get_weather",
    "arguments": {
      "city": "Seoul"
    }
  }
}
```
- 하나의 함수만 호출 가능
- 함수 완료 후 다시 사용자 입력 필요

### Tool Calling (2세대)
```json
{
  "tool_calls": [
    {
      "id": "call_1",
      "type": "function", 
      "function": {
        "name": "get_weather",
        "arguments": {"city": "Seoul"}
      }
    },
    {
      "id": "call_2", 
      "type": "function",
      "function": {
        "name": "search_restaurants", 
        "arguments": {"city": "Seoul", "weather": "sunny"}
      }
    }
  ]
}
```

## Tool Calling의 핵심 개선사항

### 1. **병렬 실행 (Parallel Execution)**

**기존 Function Calling:**
```
1. 날씨 조회 → 완료 대기
2. 식당 검색 → 완료 대기  
3. 일정 확인 → 완료 대기
```

**Tool Calling:**
```
1. 날씨 조회 }
2. 식당 검색 } ← 동시 실행
3. 일정 확인 }
```

### 2. **연속 호출 (Sequential Chaining)**

```python
# 사용자: "내일 데이트 계획 세워줘"

# 1단계: 여러 정보를 동시에 수집
tool_calls = [
    get_weather("서울", "내일"),
    get_my_schedule("내일"), 
    get_budget("데이트")
]

# 2단계: 수집된 정보를 바탕으로 추가 작업
if weather == "맑음" and budget > 100000:
    tool_calls = [
        search_outdoor_activities("서울"),
        make_restaurant_reservation("야외 테라스")
    ]
```

### 3. **조건부 실행 (Conditional Execution)**

```python
# 스마트한 의사결정
weather_info = get_weather("서울")

if weather_info["rain"] > 50:
    # 비 올 확률 높으면
    activities = search_indoor_activities("서울")
    send_message("우산 챙기세요!")
else:
    # 날씨 좋으면  
    activities = search_outdoor_activities("서울")
    book_picnic_spot("한강공원")
```

## Tool Call의 고급 기능들

### 1. **Tool Selection Strategy**

```python
# 상황에 따른 도구 선택
def select_tools(user_query, context):
    if "계산" in user_query:
        return [calculator, math_solver]
    elif "검색" in user_query:
        return [web_search, database_search]
    elif "창작" in user_query:
        return [text_generator, image_generator]
```

### 2. **Error Handling & Retry**

```python
try:
    result = call_tool("payment_api", amount=50000)
except ToolError:
    # 실패 시 대안 도구 사용
    result = call_tool("backup_payment_api", amount=50000)
    send_notification("주 결제 시스템 장애로 대안 시스템 사용")
```

### 3. **Context Awareness**

```python
# 이전 도구 호출 결과를 다음 호출에 활용
user_location = get_location()
weather = get_weather(user_location)
recommendations = get_activities(
    location=user_location, 
    weather=weather,  # 이전 결과 활용
    time="오후"
)
```

## 실제 Tool Call 시나리오

### 시나리오: "주말 여행 계획 세워줘"

**1단계: 정보 수집 (병렬 실행)**
```json
{
  "tool_calls": [
    {"id": "1", "function": {"name": "get_weather_forecast", "arguments": {"days": 2}}},
    {"id": "2", "function": {"name": "check_my_calendar", "arguments": {"date_range": "이번 주말"}}},  
    {"id": "3", "function": {"name": "get_budget_info", "arguments": {"category": "여행"}}},
    {"id": "4", "function": {"name": "get_travel_preferences", "arguments": {"user_id": "me"}}}
  ]
}
```

**2단계: 분석 및 추가 조회**
```json
{
  "tool_calls": [
    {"id": "5", "function": {"name": "search_destinations", "arguments": {"budget": 200000, "weather": "맑음", "distance": "2시간 이내"}}},
    {"id": "6", "function": {"name": "find_accommodations", "arguments": {"location": "강릉", "check_in": "토요일", "budget": 80000}}}
  ]
}
```

**3단계: 예약 및 일정 등록**
```json
{
  "tool_calls": [
    {"id": "7", "function": {"name": "book_accommodation", "arguments": {"hotel_id": "123", "dates": "토-일"}}},
    {"id": "8", "function": {"name": "create_calendar_event", "arguments": {"title": "강릉 여행", "dates": "토-일"}}},
    {"id": "9", "function": {"name": "send_itinerary_email", "arguments": {"recipients": ["friend@example.com"]}}}
  ]
}
```

## 실제 활용 사례

### 1. **개발 Assistant**
```
사용자: "쇼핑몰 웹사이트 만들어줘"
Agent:
1. 요구사항 분석
2. 프로젝트 구조 생성
3. 데이터베이스 스키마 설계
4. 프론트엔드 코드 작성
5. 백엔드 API 구현
6. 테스트 코드 생성
7. 배포 설정
```

### 2. **비즈니스 분석 Agent**
```
사용자: "Q4 매출 분석 보고서 작성해줘"
Agent:
1. 데이터베이스에서 매출 데이터 추출
2. 경쟁사 데이터 수집
3. 시장 트렌드 조사
4. 차트와 그래프 생성
5. 인사이트 도출
6. PowerPoint 보고서 자동 생성
7. 이메일로 관련자들에게 발송
```

## Tool Call의 장점

### 1. **효율성**
- 병렬 처리로 응답 속도 향상
- 불필요한 대기 시간 감소

### 2. **지능성** 
- 상황에 맞는 도구 선택
- 실패 시 자동 대안 실행

### 3. **확장성**
- 새로운 도구 쉽게 추가
- 도구 간 조합 무한 확장

### 4. **사용자 경험**
- 한 번의 요청으로 복잡한 작업 완료
- 중간 과정 자동 처리

## 최신 트렌드

### 1. **Multi-Modal Tools**
```python
tool_calls = [
    image_analysis("사진.jpg"),      # 이미지 분석
    text_extraction("문서.pdf"),     # 텍스트 추출  
    voice_synthesis("안녕하세요")     # 음성 합성
]
```

### 2. **Streaming Tool Calls**
```python
# 실시간으로 도구 실행 결과 스트리밍
for result in stream_tool_calls([
    long_running_analysis(),
    real_time_monitoring(),
    live_translation()
]):
    print(f"진행 상황: {result}")
```

### 3. **Adaptive Tool Selection**
```python
# AI가 상황에 따라 최적의 도구 조합을 학습
best_tools = ai_optimizer.recommend_tools(
    task="데이터 분석",
    context=user_context,
    performance_history=past_results
)
```
---

## Function Calling의 발전 과정

### 1단계: 단순 Function Calling
- 한 번에 하나의 함수만 호출
- 사용자가 명시적으로 요청한 작업만 수행

### 2단계: Multi-Function Calling & Tool Use
- 여러 함수를 연속적으로 호출
- 더 복잡한 작업 체인 실행

### 3단계: **AI Agent** (가장 발전된 형태)

## AI Agent란?

**AI Agent**는 목표를 달성하기 위해 스스로 계획을 세우고, 여러 도구를 조합해서 자율적으로 작업을 수행하는 AI 시스템입니다.

### 기존 Function Calling vs AI Agent

**기존 Function Calling:**
```
사용자: "날씨 알려줘"
AI: get_weather() 호출 → 결과 반환
```

**AI Agent:**
```
사용자: "내일 소풍 준비해줘"
AI: 
1. get_weather() 호출 → 내일 비 온다는 걸 확인
2. search_indoor_activities() 호출 → 실내 대안 찾기
3. send_email() 호출 → 친구들에게 장소 변경 통보
4. create_calendar_event() 호출 → 일정 수정
```

### AI Agent의 핵심 특징

#### 1. **자율성 (Autonomy)**
- 사용자가 세부 단계를 지시하지 않아도 스스로 판단
- 상황에 따라 다른 전략 선택

#### 2. **계획 수립 (Planning)**
- 복잡한 목표를 작은 단위로 분해
- 실행 순서와 전략 결정

#### 3. **도구 조합 (Tool Orchestration)**
- 여러 도구를 적절히 조합해서 사용
- 한 도구의 결과를 다른 도구의 입력으로 활용

#### 4. **피드백 루프 (Feedback Loop)**
- 중간 결과를 평가하고 다음 행동 수정
- 실패 시 대안 전략 시도

## 주요 Agent 패턴들

### 1. **ReAct Agent** (Reason + Act)
```
생각 → 행동 → 관찰 → 생각 → 행동...
```

**예시:**
- 생각: "사용자가 여행 계획을 요청했으니 먼저 날씨를 확인해야겠다"
- 행동: get_weather("제주도", "2024-03-15")
- 관찰: "3월 15일 제주도 날씨가 좋다"
- 생각: "날씨가 좋으니 야외 활동을 추천하고 항공료도 확인해보자"
- 행동: search_flights("서울", "제주도", "2024-03-15")

### 2. **Plan-and-Execute Agent**
```
전체 계획 수립 → 단계별 실행 → 결과 검증
```

### 3. **Multi-Agent System**
여러 전문 Agent들이 협업:
- 연구 Agent: 정보 수집 전담
- 분석 Agent: 데이터 분석 전담
- 실행 Agent: 실제 작업 수행

## Tool Use의 진화

### 기본 Tool Use
```python
# 단일 도구 사용
calculator.add(5, 3)
```

### 고급 Tool Use
```python
# 도구들을 체인으로 연결
weather_data = weather_api.get_forecast("서울")
if weather_data["rain_probability"] > 70:
    calendar.reschedule_event("소풍")
    email.send_notification("비 예보로 일정 변경")
```

### 동적 Tool Selection
Agent가 상황에 따라 적절한 도구를 선택:
```
질문 유형이 계산 → calculator 선택
질문 유형이 검색 → search_engine 선택
질문 유형이 이미지 → image_generator 선택
```