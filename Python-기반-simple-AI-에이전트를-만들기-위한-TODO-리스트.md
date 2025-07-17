## 1주차: 프로젝트 기반 다지기 & 핵심 기능 구현
목표: python 프로젝트 환경을 설정하고, agent 핵심이 될 외부 API 연동 완료

[ ] 프로젝트 생성

[ ] GitHub에서 simple-ai-agent 이름으로 새로운 원격 저장소(Repository) 생성하기

[ ] 내 컴퓨터에 프로젝트 폴더를 만들고, 생성한 원격 저장소를 git clone 하기

[ ] 개발 환경 설정

[ ] Python 가상환경 설정하기 (venv 또는 conda 사용)


[ ] 핵심 기능 구현

[ ] 기능 정의: 에이전트의 핵심 기능을 하나 정하기 (예: "오늘 서울 날씨 알려주기", "IT 분야 최신 뉴스 3개 요약하기")

[ ] API 선정: 정의한 기능에 필요한 외부 API 찾고 API Key 발급받기 (예: OpenWeatherMap, NewsAPI 등)

[ ] 코딩: requests 라이브러리로 API를 호출하고, 응답으로 받은 JSON 데이터를 파싱하여 원하는 정보만 추출하는 Python 함수 만들기

[ ] 버전 관리

[ ] git add . 와 git commit -m "Feat: Implement core API call function" 명령어로 첫 기능 구현을 로컬 저장소에 기록하기

[ ] git push로 GitHub 원격 저장소에 업로드하기

## 2주차: LLM 연동 및 프롬프트 엔지니어링
목표: LLM의 기본 원리 이해, Prompt 설계법 익히기

[ ] 브랜치 생성

[ ] LLM 연동 작업을 위한 새로운 브랜치(branch) 생성하기 (git checkout -b feature/llm-integration)

[ ] LLM 연동

[ ] OpenAI 또는 다른 LLM 서비스의 API Key 발급받기

[ ] openai 라이브러리 설치

[ ] 1주차에 얻은 데이터를 LLM에게 전달하여, 사람이 이해하기 쉬운 문장으로 답변을 생성하도록 요청하는 함수 구현하기

[ ] 프롬프트 엔지니어링

[ ] 프롬프트 설계: LLM이 원하는 역할을 명확히 수행하도록 지시하는 프롬프트(Prompt) 초안 작성하기 (예: "너는 날씨 캐스터야. 다음 데이터를 가지고 오늘 날씨를 친절하게 설명해줘.")

[ ] 실험: temperature, max_tokens 같은 파라미터를 바꿔보며 가장 자연스러운 답변을 찾는 실험 진행하기

[ ] 버전 관리

[ ] LLM 연동 기능 구현 내용을 commit하고 push하기

[ ] GitHub에서 main 브랜치로 Pull Request(PR)를 생성하고, 직접 merge하며 코드 합치기 연습하기

## 3주차: LangChain으로 구조화하기
목표: RAG 기본 개념 이해, LangChain 프레임워크를 사용해 더 체계적인 구조로 개선

[ ] 브랜치 생성

[ ] LangChain 도입을 위한 새로운 브랜치 생성하기 (git checkout -b feature/langchain-refactor)

[ ] LangChain 도입

[ ] langchain 라이브러리 설치 및 requirements.txt에 추가하기

[ ] 학습: LangChain의 기본 개념(LCEL, Chain)과 동작 원리 간단히 학습하기

[ ] 코드 리팩토링

[ ] 기존의 API 호출 함수와 LLM 호출 함수를 LangChain의 Runnable 형태로 각각 감싸기

[ ] 두 Runnable을 파이프(|)로 연결하여, API 호출부터 LLM 답변 생성까지 이어지는 하나의 'Chain'으로 만들기

[ ] 버전 관리

[ ] LangChain으로 코드를 리팩토링한 내용을 commit하고 push하기

[ ] GitHub에서 main 브랜치로 Pull Request(PR) 생성 및 merge하기

## 4. 주차: Function Calling으로 에이전트 완성하기
목표: LLM이 스스로 상황을 판단하고, 정의된 함수(API 호출)를 직접 실행하는 '에이전트'를 완성한다.

[ ] 브랜치 생성

[ ] Function Calling 기능 추가를 위한 브랜치 생성하기 (git checkout -b feature/function-calling-agent)

[ ] Function Calling 구현

[ ] Tool 정의: 1주차에 만들었던 '날씨 API 호출 함수'를 LLM이 이해할 수 있도록 설명(Docstring)과 함께 명확하게 정의하기

[ ] 에이전트 생성: LangChain 또는 OpenAI의 Function Calling 기능을 사용하여, 사용자 질문("서울 날씨 어때?")을 받으면 LLM이 스스로 판단하여 정의된 함수(get_weather(city="seoul"))를 호출하도록 에이전트 만들기

[ ] 최종 통합: 에이전트가 함수를 호출하고 얻은 결과를 다시 LLM에게 넘겨, 최종 답변을 생성하도록 전체 흐름 완성하기

[ ] 프로젝트 마무리

[ ] 에러 처리: API 호출 실패나 예상치 못한 입력에 대한 예외 처리 코드 추가하기

[ ] 문서화: README.md 파일에 프로젝트에 대한 설명, 설치 방법, 사용 예시 등을 상세하게 작성하기

[ ] 버전 관리

[ ] 완성된 에이전트 코드를 commit하고 push하기

[ ] 마지막 Pull Request를 main 브랜치에 merge하며 프로젝트 성공적으로 마무리하기