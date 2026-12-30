# 01. 한글 NLP

[실습 노트북](codes/NLP/01_nlp.ipynb) · [일반 텍스트 분석](text_analysis.md)

## (1) 형태소 분석 (Morphological Analysis)

- 형태소는 의미를 가진 최소 단위

```python
from konlpy.tag import Okt
okt = Okt()
```

## (2) 형태소 추출 (Morphemes)

```python
from konlpy.tag import Okt
tokens = Okt().morphs(text)
```

## (3) 명사 추출 (Nouns)

```python
from konlpy.tag import Okt
nouns = Okt().nouns(text)
```

## (4) 품사 태깅 (POS Tagging)

```python
from konlpy.tag import Okt
tagged_tokens = Okt().pos(text)
```

# 02. 한국어 단어 빈도와 워드 클라우드

[실습 노트북](codes/NLP/02_graph_wordcloud.ipynb)

## (1) 명사 빈도 분석

```python
from collections import Counter
word_count = Counter(word for word in nouns if len(word) > 1)  # 두 글자 이상인 명사만 집계
```

## (2) 한국어 워드 클라우드 (Word Cloud)

```python
from wordcloud import WordCloud
cloud = WordCloud(font_path=font_path).generate_from_frequencies(word_count)  # font_path는 한글 글꼴 경로
```

# 03. Korean Language Count Vectorization

[실습 노트북](codes/CountVector/03_bow_tfidf.ipynb)

## (1) 형태소 기반 벡터화

- 형태소를 단위로 문서를 벡터화

```python
from sklearn.feature_extraction.text import CountVectorizer
cv = CountVectorizer(tokenizer=okt.morphs, token_pattern=None)  # 모든 형태소 사용
```

## (2) 명사 기반 벡터화

```python
from sklearn.feature_extraction.text import CountVectorizer
cv = CountVectorizer(tokenizer=okt.nouns, token_pattern=None)  # 명사만 사용
```

## (3) 특정 품사 선택

```python
from konlpy.tag import Okt
tokens = [word for word, pos in Okt().pos(text) if pos in {"Noun", "Verb", "Adjective"}]
```

## (4) 형태소 기반 TF-IDF

```python
from sklearn.feature_extraction.text import TfidfVectorizer
tfidf = TfidfVectorizer(tokenizer=okt.morphs, token_pattern=None)  # 형태소 단위
```
