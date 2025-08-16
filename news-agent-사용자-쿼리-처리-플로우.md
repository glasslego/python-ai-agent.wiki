## 전체 시스템 플로우

```
사용자 쿼리 입력
      ↓
쿼리 전처리 및 파싱
      ↓
LLM 의도 분류
      ↓
매개변수 추출
      ↓
적절한 분석 함수 호출
      ↓
데이터 분석 수행
      ↓
결과 후처리
      ↓
LLM 응답 생성
      ↓
사용자에게 답변 반환
```

## 상세 구현 플로우

### 1. 쿼리 처리 엔진

```python
class QueryProcessor:
    def __init__(self, llm_client, news_analyzer):
        self.llm_client = llm_client
        self.analyzer = news_analyzer
        self.intent_classifier = IntentClassifier()
        self.parameter_extractor = ParameterExtractor()
    
    async def process_query(self, user_query: str) -> str:
        # Step 1: 쿼리 전처리
        processed_query = self.preprocess_query(user_query)
        
        # Step 2: 의도 분류
        intent_result = await self.classify_intent(processed_query)
        
        # Step 3: 매개변수 추출
        parameters = await self.extract_parameters(processed_query, intent_result)
        
        # Step 4: 분석 함수 호출
        analysis_result = await self.execute_analysis(intent_result, parameters)
        
        # Step 5: 응답 생성
        response = await self.generate_response(user_query, analysis_result)
        
        return response
```

### 2. 의도 분류 시스템

```python
class IntentClassifier:
    def __init__(self):
        self.intent_patterns = {
            'keyword_analysis': {
                'patterns': ['키워드', '인기', '트렌드', '많이 나온', '화제'],
                'analysis_type': 'tfidf_keywords'
            },
            'topic_modeling': {
                'patterns': ['토픽', '주제', '분류', '카테고리'],
                'analysis_type': 'lda_topics'
            },
            'sentiment_analysis': {
                'patterns': ['감정', '긍정', '부정', '분위기', '반응'],
                'analysis_type': 'sentiment'
            },
            'clustering': {
                'patterns': ['클러스터', '그룹', '묶어서', '분류해서'],
                'analysis_type': 'kmeans_clustering'
            },
            'similarity': {
                'patterns': ['유사한', '비슷한', '관련된'],
                'analysis_type': 'document_similarity'
            },
            'summary': {
                'patterns': ['요약', '핵심', '중요한 내용'],
                'analysis_type': 'text_summarization'
            },
            'trend_analysis': {
                'patterns': ['변화', '추세', '흐름', '시계열'],
                'analysis_type': 'trend_analysis'
            }
        }
```

## 쿼리별 상세 처리 예시

---

## 예시 1: "최근 1주일 IT 뉴스에서 인기 키워드 10개 뽑아줘"

### Step 1: 쿼리 전처리
```python
def preprocess_query(query):
    # 정규화 및 토큰화
    tokens = tokenize(query.lower())
    # 결과: ['최근', '1주일', 'it', '뉴스', '인기', '키워드', '10개', '뽑아줘']
    return {
        'original': query,
        'tokens': tokens,
        'normalized': "최근 1주일 it 뉴스 인기 키워드 10개"
    }
```

### Step 2: 의도 분류
```python
async def classify_intent(processed_query):
    prompt = f"""
    사용자 쿼리: {processed_query['original']}
    
    다음 중 어떤 분석을 원하는지 분류해주세요:
    1. keyword_analysis - 키워드 추출 및 빈도 분석
    2. topic_modeling - 토픽 모델링
    3. sentiment_analysis - 감정 분석
    4. clustering - 뉴스 클러스터링
    5. similarity - 문서 유사도
    6. summary - 뉴스 요약
    7. trend_analysis - 트렌드 분석
    
    응답 형식: {{"intent": "keyword_analysis", "confidence": 0.95}}
    """
    
    result = await self.llm_client.generate(prompt)
    # 결과: {"intent": "keyword_analysis", "confidence": 0.95}
    return json.loads(result)
```

### Step 3: 매개변수 추출
```python
async def extract_parameters(processed_query, intent_result):
    prompt = f"""
    사용자 쿼리: {processed_query['original']}
    분석 의도: {intent_result['intent']}
    
    다음 매개변수를 추출해주세요:
    - time_period: 기간 (예: 7일, 1개월)
    - category: 카테고리 (예: IT, 경제, 스포츠)
    - count: 개수 (예: 10개, 5개)
    - sort_by: 정렬 기준
    
    응답 형식: JSON
    """
    
    result = await self.llm_client.generate(prompt)
    # 결과: {
    #     "time_period": 7,
    #     "category": "IT",
    #     "count": 10,
    #     "sort_by": "frequency"
    # }
    return json.loads(result)
```

### Step 4: 분석 함수 호출
```python
async def execute_analysis(intent_result, parameters):
    if intent_result['intent'] == 'keyword_analysis':
        return await self.analyzer.extract_keywords(
            days=parameters.get('time_period', 7),
            category=parameters.get('category', None),
            top_k=parameters.get('count', 10)
        )
```

```python
# NewsAnalyzer 클래스의 키워드 추출 메소드
async def extract_keywords(self, days=7, category=None, top_k=10):
    # DataFrame에서 최근 N일 데이터 필터링
    end_date = datetime.now()
    start_date = end_date - timedelta(days=days)
    
    filtered_df = self.news_df[
        (self.news_df['date'] >= start_date) &
        (self.news_df['date'] <= end_date)
    ]
    
    if category:
        filtered_df = filtered_df[
            filtered_df['category'].str.contains(category, case=False, na=False)
        ]
    
    # TF-IDF 계산
    tfidf_matrix = self.tfidf_vectorizer.fit_transform(filtered_df['content'])
    feature_names = self.tfidf_vectorizer.get_feature_names_out()
    
    # 키워드 점수 계산
    scores = tfidf_matrix.sum(axis=0).A1
    keyword_scores = list(zip(feature_names, scores))
    keyword_scores.sort(key=lambda x: x[1], reverse=True)
    
    top_keywords = keyword_scores[:top_k]
    
    return {
        'keywords': top_keywords,
        'period': f"{start_date.strftime('%Y-%m-%d')} ~ {end_date.strftime('%Y-%m-%d')}",
        'total_articles': len(filtered_df),
        'category': category or '전체'
    }
```

### Step 5: 응답 생성
```python
async def generate_response(user_query, analysis_result):
    prompt = f"""
    사용자 질문: {user_query}
    
    분석 결과:
    - 기간: {analysis_result['period']}
    - 카테고리: {analysis_result['category']}
    - 분석 기사 수: {analysis_result['total_articles']}개
    - 인기 키워드:
    {chr(10).join([f"{i+1}. {kw[0]} (점수: {kw[1]:.3f})" for i, kw in enumerate(analysis_result['keywords'])])}
    
    위 분석 결과를 바탕으로 사용자가 이해하기 쉽게 한국어로 답변해주세요.
    키워드의 의미와 트렌드에 대한 해석도 포함해주세요.
    """
    
    return await self.llm_client.generate(prompt)
    
    # 결과 예시:
    # "최근 1주일간 IT 뉴스 124개 기사를 분석한 결과, 
    #  가장 인기있는 키워드는 다음과 같습니다:
    #  1. 인공지능 (0.234) - AI 기술 발전이 주목받고 있습니다
    #  2. 챗GPT (0.198) - 생성형 AI의 급속한 확산
    #  ..."
```

---

## 예시 2: "삼성전자 관련 뉴스들의 감정을 분석해줘"

### Step 1-3: 쿼리 처리 (동일한 과정)
```python
# 의도 분류 결과
intent_result = {"intent": "sentiment_analysis", "confidence": 0.92}

# 매개변수 추출 결과  
parameters = {
    "keyword": "삼성전자",
    "time_period": 30,  # 기본값
    "analysis_type": "sentiment"
}
```

### Step 4: 감정 분석 실행
```python
async def analyze_sentiment(self, keyword, days=30):
    # 키워드 관련 뉴스 필터링
    filtered_df = self.news_df[
        self.news_df['title'].str.contains(keyword, case=False, na=False) |
        self.news_df['content'].str.contains(keyword, case=False, na=False)
    ]
    
    # 최근 기간으로 제한
    end_date = datetime.now()
    start_date = end_date - timedelta(days=days)
    filtered_df = filtered_df[
        (filtered_df['date'] >= start_date) & 
        (filtered_df['date'] <= end_date)
    ]
    
    # 감정 분석 수행
    sentiments = []
    for _, row in filtered_df.iterrows():
        text = row['title'] + ' ' + row['content']
        sentiment_score = self.sentiment_analyzer.polarity_scores(text)
        sentiments.append({
            'date': row['date'],
            'title': row['title'],
            'compound': sentiment_score['compound'],
            'positive': sentiment_score['pos'],
            'negative': sentiment_score['neg'],
            'neutral': sentiment_score['neu']
        })
    
    # 통계 계산
    df_sentiments = pd.DataFrame(sentiments)
    
    return {
        'keyword': keyword,
        'period': f"{start_date.strftime('%Y-%m-%d')} ~ {end_date.strftime('%Y-%m-%d')}",
        'total_articles': len(filtered_df),
        'avg_sentiment': df_sentiments['compound'].mean(),
        'positive_ratio': (df_sentiments['compound'] > 0.05).sum() / len(df_sentiments),
        'negative_ratio': (df_sentiments['compound'] < -0.05).sum() / len(df_sentiments),
        'neutral_ratio': (abs(df_sentiments['compound']) <= 0.05).sum() / len(df_sentiments),
        'daily_trends': df_sentiments.groupby(df_sentiments['date'].dt.date)['compound'].mean().to_dict(),
        'sample_articles': {
            'most_positive': df_sentiments.loc[df_sentiments['compound'].idxmax()],
            'most_negative': df_sentiments.loc[df_sentiments['compound'].idxmin()]
        }
    }
```

### Step 5: 응답 생성
```python
# "삼성전자 관련 뉴스 45개를 분석한 결과:
#  - 전체적인 감정: 중립적 (평균 점수: 0.12)  
#  - 긍정적 뉴스: 42.2% (19개)
#  - 부정적 뉴스: 24.4% (11개)  
#  - 중립적 뉴스: 33.3% (15개)
#  
#  최근 삼성전자에 대한 뉴스는 전반적으로 중립적이며,
#  긍정적인 뉴스가 부정적인 뉴스보다 많은 편입니다..."
```

---

## 예시 3: "AI 관련 뉴스들을 5개 그룹으로 클러스터링해줘"

### Step 4: 클러스터링 분석
```python
async def cluster_news(self, keyword, n_clusters=5, days=30):
    # 키워드 관련 뉴스 필터링 (위와 동일)
    filtered_df = self.filter_news_by_keyword(keyword, days)
    
    # TF-IDF 벡터화
    tfidf_matrix = self.tfidf_vectorizer.fit_transform(filtered_df['content'])
    
    # K-Means 클러스터링
    kmeans = KMeans(n_clusters=n_clusters, random_state=42)
    cluster_labels = kmeans.fit_predict(tfidf_matrix)
    
    # 클러스터별 분석
    clusters = {}
    for i in range(n_clusters):
        cluster_indices = np.where(cluster_labels == i)[0]
        cluster_docs = filtered_df.iloc[cluster_indices]
        
        # 클러스터 대표 키워드 추출
        cluster_tfidf = tfidf_matrix[cluster_indices]
        feature_names = self.tfidf_vectorizer.get_feature_names_out()
        centroid = cluster_tfidf.mean(axis=0).A1
        top_features_idx = centroid.argsort()[-10:][::-1]
        top_keywords = [feature_names[idx] for idx in top_features_idx]
        
        clusters[f'cluster_{i}'] = {
            'size': len(cluster_docs),
            'representative_keywords': top_keywords,
            'sample_titles': cluster_docs['title'].head(3).tolist(),
            'avg_sentiment': cluster_docs['sentiment'].mean() if 'sentiment' in cluster_docs.columns else None,
            'date_range': {
                'start': cluster_docs['date'].min().strftime('%Y-%m-%d'),
                'end': cluster_docs['date'].max().strftime('%Y-%m-%d')
            }
        }
    
    return {
        'keyword': keyword,
        'n_clusters': n_clusters,
        'total_articles': len(filtered_df),
        'clusters': clusters
    }
```

---

## 예시 4: "오늘 경제 뉴스 요약해줘"

### Step 4: 뉴스 요약 분석
```python
async def summarize_news(self, category, date_filter='today'):
    if date_filter == 'today':
        target_date = datetime.now().date()
        filtered_df = self.news_df[
            (self.news_df['date'].dt.date == target_date) &
            (self.news_df['category'].str.contains(category, case=False, na=False))
        ]
    
    # 중요 뉴스 선별 (조회수, 댓글수, 소스 신뢰도 등 고려)
    if 'importance_score' in filtered_df.columns:
        important_news = filtered_df.nlargest(10, 'importance_score')
    else:
        important_news = filtered_df.head(10)
    
    # 각 뉴스별 요약 생성
    summaries = []
    for _, news in important_news.iterrows():
        summary_prompt = f"""
        다음 뉴스를 2-3문장으로 요약해주세요:
        
        제목: {news['title']}
        내용: {news['content'][:1000]}...
        
        핵심 내용만 간단히 요약:
        """
        
        summary = await self.llm_client.generate(summary_prompt)
        summaries.append({
            'title': news['title'],
            'summary': summary,
            'source': news['source'],
            'url': news['url']
        })
    
    return {
        'date': target_date.strftime('%Y-%m-%d'),
        'category': category,
        'total_articles': len(filtered_df),
        'summaries': summaries,
        'key_trends': self.extract_daily_trends(filtered_df)
    }
```

## 에러 처리 및 폴백 시스템

```python
class QueryProcessor:
    async def process_query_with_fallback(self, user_query):
        try:
            return await self.process_query(user_query)
        except IntentClassificationError:
            return await self.fallback_general_search(user_query)
        except InsufficientDataError:
            return "죄송합니다. 해당 조건에 맞는 뉴스 데이터가 충분하지 않습니다."
        except Exception as e:
            logger.error(f"Query processing error: {e}")
            return "일시적인 오류가 발생했습니다. 다시 시도해주세요."
    
    async def fallback_general_search(self, query):
        # 단순 키워드 검색으로 폴백
        search_results = self.search_news_by_keywords(query)
        return f"관련 뉴스 {len(search_results)}개를 찾았습니다:\n" + \
               "\n".join([f"- {news['title']}" for news in search_results[:5]])
```

이러한 상세한 플로우를 통해 사용자의 다양한 질문에 대해 정확하고 유용한 분석 결과를 제공할 수 있습니다.