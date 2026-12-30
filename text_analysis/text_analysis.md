# 01. NLP

[실습 노트북](codes/NLP/01_nlp.ipynb) · [한국어 텍스트 분석](korean_text_analysis.md)

## (1) 문장 토큰화 (Sentence Tokenization)

- 문장 단위로 분리

```python
from nltk.tokenize import sent_tokenize
sentences = sent_tokenize(text)
```

## (2) 단어 토큰화 (Word Tokenization)

- 단어 단위로 분리

```python
from nltk.tokenize import word_tokenize
tokens = word_tokenize(text)
```

```python
from nltk.tokenize import WordPunctTokenizer
tokens = WordPunctTokenizer().tokenize(text)
```

## (3) 노이즈 (Noise)

- 자연어 분석에 사용하지 않는, 의미 없는 기호 등

```python
from nltk.tokenize import RegexpTokenizer
tokens = RegexpTokenizer(r"[\w']{3,}").tokenize(text.lower())  # 지정한 문자 3개 이상
```

## (4) 불용어 (Stopwords)

- 노이즈는 아니지만, 자주 등장하거나 희소하게 등장해 자연어 분석에 의미가 없는 것들

```python
from nltk.corpus import stopwords
english_stops = set(stopwords.words("english"))  # 영어 불용어 집합
```

## (5) 정규화 (Normalization)

### 어간(stem) 추출

- 형식적 의미의 단어 기본형

```python
from nltk.stem import PorterStemmer
stem = PorterStemmer().stem(word)
```

```python
from nltk.stem import LancasterStemmer
stem = LancasterStemmer().stem(word)
```

### 표제어 추출 (Lemmatization)

- 의미를 가진 단위의 단어 기본형

```python
from nltk.stem import WordNetLemmatizer
lemma = WordNetLemmatizer().lemmatize("cooking", pos="v")  # 동사 기준으로 cook 반환
```

## (6) 품사 태깅 (POS Tagging)

- 형태소에 대해 품사를 파악하여 품사를 '태깅'하는 작업

```python
from nltk import pos_tag
tagged_tokens = pos_tag(tokens)
```

# 02. Word Graph & Word Cloud

[실습 노트북](codes/NLP/02_graph_wordcloud.ipynb)

- count기반 전통적인 T.A 시각화
- 일반적이고 직관적인 방식

## (1) 단어 빈도 분석 (Word Frequency)

```python
from collections import Counter
word_count = Counter(tokens)
```

## (2) 단어 빈도 그래프 (Word Graph)

```python
import matplotlib.pyplot as plt
plt.barh(words, counts)  # 단어 목록과 같은 순서의 출현 횟수
```

## (3) 워드 클라우드 (Word Cloud)

### 원본 텍스트 기반

```python
from wordcloud import WordCloud
cloud = WordCloud().generate(text)
```

### 단어 빈도 사전 기반

```python
from wordcloud import WordCloud
cloud = WordCloud().generate_from_frequencies(word_count)
```

# 03. BoW & TF-IDF

[실습 노트북](codes/CountVector/03_bow_tfidf.ipynb)

## (1) BoW (Bag of Words)

- 단어의 등장 횟수(count)를 기준으로 문서를 벡터화

```python
from sklearn.feature_extraction.text import CountVectorizer
X_count = CountVectorizer().fit_transform(documents)  # 어휘 사전 구축과 문서 벡터화
```

## (2) 문서 단어 행렬 (Document-Term Matrix, DTM)

- 행은 문서, 열은 단어, 값은 문서 내 단어의 등장 횟수

- 희소행렬(Sparse Matrix)은 대부분의 값이 0인 행렬

## (3) 어휘 사전 (Vocabulary)

- 단어와 해당 단어의 칼럼 번호를 매핑

```python
from sklearn.feature_extraction.text import CountVectorizer
cv = CountVectorizer().fit(documents)
```

## (4) 벡터화 주요 파라미터

```python
from sklearn.feature_extraction.text import CountVectorizer
cv = CountVectorizer(min_df=5, max_df=0.5, max_features=2000)  # 5개 이상, 전체의 50% 이하 문서에 등장한 단어 중 빈도 상위 2,000개
```

## (5) TF-IDF (Term Frequency–Inverse Document Frequency)

- TF는 문서 내 단어의 등장 빈도
- DF는 해당 단어가 등장한 문서 수
- IDF는 DF가 클수록 작아지는 가중치
- TF-IDF = TF × IDF

### TfidfTransformer

```python
from sklearn.feature_extraction.text import TfidfTransformer
X_tfidf = TfidfTransformer().fit_transform(X_count)
```

### TfidfVectorizer

```python
from sklearn.feature_extraction.text import TfidfVectorizer
X_tfidf = TfidfVectorizer().fit_transform(documents)
```

## (6) 코사인 유사도 (Cosine Similarity)

- 문서 벡터 간의 각도를 이용한 문서 유사도 측정

```python
from sklearn.metrics.pairwise import cosine_similarity
similarity = cosine_similarity(X_tfidf[:1], X_tfidf)  # 첫 문서와 전체 문서 비교
```

# 04. 문서 분류(Classification)

[실습 노트북](codes/CountVector/04_docs_classification.ipynb)

## (1) 다항 나이브 베이즈 (Multinomial Naive Bayes)

- 카테고리별 단어의 등장 확률을 이용해 문서를 분류

```python
from sklearn.naive_bayes import MultinomialNB
nb = MultinomialNB(alpha=1.0).fit(X_train, y_train)  # alpha는 스무딩 강도
```

## (2) 카테고리별 주요 단어 추출

```python
import numpy as np
top10 = np.argsort(-nb.feature_log_prob_[i])[:10]  # 조건부 확률이 높은 단어 10개의 열 번호
```

## (3) 성능 향상

### 사용자 정의 토크나이저 (Custom Tokenizer)

```python
from sklearn.feature_extraction.text import TfidfVectorizer
tfidf = TfidfVectorizer(tokenizer=my_tokenizer, token_pattern=None)  # 사용자 정의 토크나이저 적용
```

# 05. N-gram

[실습 노트북](codes/CountVector/05_ngram.ipynb)

## (1) BoW의 word count 방식

- 문장과 단어의 시퀀스를 반영하지 못한다는 한계 (문맥 미반영)

## (2) N-gram

- n개의 연속된 단어 칼럼을 생성
- 언어모델(Language Model)에서 문장 및 단어의 등장 확률 표현 가능

## (3) N-gram의 종류

- Unigram (단어 1개)
- Bigram (연속된 단어 2개)
- Trigram (연속된 단어 3개)

```python
from sklearn.feature_extraction.text import TfidfVectorizer
tfidf = TfidfVectorizer(ngram_range=(1, 2))  # Unigram + Bigram
```
