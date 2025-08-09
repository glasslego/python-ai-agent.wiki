## NLTK (Natural Language Toolkit)
**NLTK (Natural Language Toolkit)**는 파이썬에서 자연어 처리를 위한 가장 대표적인 라이브러리입니다.
* https://www.nltk.org/

주요 특징
- 교육용 목적으로 설계되어 이해하기 쉬움
- 50개 이상의 말뭉치(corpus)와 다양한 언어 리소스 제공
- 텍스트 분류, 토큰화, 형태소 분석, 구문 분석 등 포괄적 기능
- 학술 연구와 프로토타이핑에 널리 사용

```python
import nltk

# 필수 모듈 다운로드
nltk.download("punkt_tab")
nltk.download("punkt")
nltk.download("stopwords")
nltk.download("wordnet")
nltk.download("averaged_perceptron_tagger")

# 또는 인기 패키지 모두 다운로드
# nltk.download('popular')
```

### 1. punkt & punkt_tab
기능: 문장 및 단어 토큰화
```python
from nltk.tokenize import sent_tokenize, word_tokenize

text = "Hello world. How are you? I'm fine."
sentences = sent_tokenize(text)
# 결과: ['Hello world.', 'How are you?', "I'm fine."]

words = word_tokenize(text)
# 결과: ['Hello', 'world', '.', 'How', 'are', 'you', '?', 'I', "'m", 'fine', '.']
```

### 2. stopwords
기능: 불용어 제거
```python
from nltk.corpus import stopwords

stop_words = set(stopwords.words('english'))
words = ['this', 'is', 'a', 'sample', 'sentence']
filtered = [w for w in words if w.lower() not in stop_words]
# 결과: ['sample', 'sentence']

# 지원 언어 확인
print(stopwords.fileids())
```

### 3. wordnet
기능: 어휘 의미망 및 어간 추출
```python
from nltk.corpus import wordnet
from nltk.stem import WordNetLemmatizer

# 동의어 찾기
synonyms = wordnet.synsets('good')
print(synonyms[0].lemmas()[0].name())

# 어간 추출
lemmatizer = WordNetLemmatizer()
print(lemmatizer.lemmatize('running', 'v'))  # 'run'
print(lemmatizer.lemmatize('better', 'a'))   # 'good'
```

### 4. averaged_perceptron_tagger
기능: 품사 태깅
```python
from nltk import pos_tag, word_tokenize

text = "The quick brown fox jumps"
tokens = word_tokenize(text)
pos_tags = pos_tag(tokens)
# 결과: [('The', 'DT'), ('quick', 'JJ'), ('brown', 'JJ'), ('fox', 'NN'), ('jumps', 'VBZ')]
```

### 5. 텍스트 전처리 파이프라인
```python
import nltk
from nltk.tokenize import sent_tokenize, word_tokenize
from nltk.corpus import stopwords
from nltk.stem import WordNetLemmatizer
from nltk import pos_tag

def preprocess_text(text):
    """완전한 텍스트 전처리 함수"""
    
    # 1. 문장 토큰화
    sentences = sent_tokenize(text)
    
    # 2. 단어 토큰화
    words = word_tokenize(text.lower())
    
    # 3. 불용어 제거 (알파벳이고 불용어가 아닌 단어만 선택)
    stop_words = set(stopwords.words('english'))
    words = [w for w in words if w.isalpha() and w not in stop_words]
    
    # 4. 어간 추출
    lemmatizer = WordNetLemmatizer()
    words = [lemmatizer.lemmatize(w) for w in words]
    
    # 5. 품사 태깅
    pos_tags = pos_tag(words)
    
    return {
        'sentences': sentences,
        'processed_words': words,
        'pos_tags': pos_tags
    }

# 사용 예시
text = "Natural Language Processing is fascinating. It helps computers understand human language."
result = preprocess_text(text)
print(result)
```

