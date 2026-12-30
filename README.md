# NLP & LLM

## 01. Introduction

**텍스트 분석 (Text Analysis)** 학습 기록 저장소

**학습 기간** 2026.12.26 ~ 진행 중


**학습 목표**
- **텍스트 전처리(NLP)** 이해
- 분류, 토픽, 감성 등 **전통적인 텍스트 분석 기법** 이해
- **Transformer, Subwords, LLM**의 아키텍쳐 및 학습 원리 이해
- **로컬 LLM 구축 및 파인튜닝**을 통한 데이터 분석 업무 최적화 목표


## 02. Learning Objectives

### 1. 전통적 텍스트 마이닝과 자연어 처리

- 한국어와 영어의 특성에 따른 **토큰화·형태소 분석·품사 태깅** 방식 비교 및 실습
- BoW와 TF-IDF를 활용한 **문서 벡터화** 및 코사인 유사도 측정
- Naive Bayes 기반 **문서 분류** 및 주제별 핵심 단어 추출
- 전통적 텍스트 분석과 LLM 기반 분석에서 **단어의 순서와 문맥**을 다루는 방식 비교

### 2. 현대적 자연어 처리와 LLM

- Embedding과 Attention의 원리 이해 및 **Transformer 핵심 구조 구현**
- BERT와 GPT의 **문맥 처리 방식** 비교 및 GPT의 텍스트 생성 원리 이해

### 3. AI Agent의 구조와 작동 원리

- LLM과 AI Agent의 역할 구분 및 **문제 해결 전략**(CoT, Act, ReAct) 비교
- 실제 Codex 사용 기록을 바탕으로 AI Agent의 **문맥 구성과 메모리 활용 방식** 분석


## 03. Study Topics

| 주제 | 내용 | 실습 |
| --- | --- | --- |
| 01. **텍스트 전처리** | Tokenization, Stopword Removal, Normalization, POS Tagging | [`01_nlp.ipynb`](text_analysis/codes/NLP/01_nlp.ipynb) |
| 02. **텍스트 시각화** | Word Frequency, Bar Chart, Word Cloud | [`02_graph_wordcloud.ipynb`](text_analysis/codes/NLP/02_graph_wordcloud.ipynb) |
| 03. **문서 벡터화** | BoW, TF-IDF, Cosine Similarity | [`03_bow_tfidf.ipynb`](text_analysis/codes/CountVector/03_bow_tfidf.ipynb) |
| 04. **문서 분류** | Multinomial Naive Bayes, Top Words per Class | [`04_docs_classification.ipynb`](text_analysis/codes/CountVector/04_docs_classification.ipynb) |
| 05. **Ngram** | Unigram, Bigram | [`05_ngram.ipynb`](text_analysis/codes/CountVector/05_ngram.ipynb) |

[텍스트 분석 정리](text_analysis/text_analysis.md) · [한국어 텍스트 분석 정리](text_analysis/korean_text_analysis.md)


한국어 영화 리뷰 실습용 원자료는 포함하지 않습니다.

## 04. References

### Books

- 박상언 외, 『파이썬 텍스트 마이닝 완벽 가이드』, 위키북스

### Documentation

- [NLTK](https://www.nltk.org/) — 영어 자연어 처리
- [KoNLPy](https://konlpy.org/ko/latest/morph/) — 한국어 형태소 분석 및 품사 태깅
- [Unrolling the Codex Agent Loop](https://openai.com/index/unrolling-the-codex-agent-loop/) — Codex의 Agent 작동 및 Context 구성 방식

### Research Papers

**LLM Architecture**

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762) (2017) — Transformer
- [Improving Language Understanding by Generative Pre-Training](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf) (2018) — GPT
- [BERT](https://arxiv.org/abs/1810.04805) (2018) — 양방향 문맥 학습

**AI Agent & Reasoning**

- [Chain-of-Thought Prompting](https://arxiv.org/abs/2201.11903) (2022) — 단계적 추론
- [ReAct](https://arxiv.org/abs/2210.03629) (2022) — 추론과 행동의 결합
- [Lost in the Middle](https://arxiv.org/abs/2307.03172) (2023) — Context 내 정보 위치에 따른 성능 차이
