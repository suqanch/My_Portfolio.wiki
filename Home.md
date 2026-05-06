# Zhenyuan He | Data Science / NLP Portfolio

[中文版本](https://github.com/suqanch/My_Portfolio/wiki/Chinese-Home)

I work on NLP and data systems that turn messy language, long documents, and large evidence collections into outputs that can be inspected, evaluated, and used by downstream workflows.

This portfolio includes three projects: a time understanding module from an industry internship, a multimodal document QA benchmark from my capstone project, and a climate fact-checking system from a course project. Across these projects, my focus has been on defining the task clearly, building reliable retrieval or extraction pipelines, and making the result measurable rather than only fluent.

## Selected Projects

### 1. Kamfu Automatic Meal Ordering Time Understanding System

**Keywords:** information extraction, time understanding, spaCy NER, relation classification, BERT representations, JioNLP, date normalization

Industry internship project at Guangdong Kamfu Technology. The ordering system needed to understand dates and times in short spoken requests such as "今日下昼" and "听晚七点后". General-purpose tools handled some expressions, but they were unstable on Cantonese, dialectal phrases, and incomplete time expressions.

I split the task into DATE / TIME entity recognition, `combined` relation classification, and date normalization. With error-case recycling and controlled data augmentation, internal validation accuracy improved from 0.78 to 0.96.

[View Project](https://github.com/suqanch/My_Portfolio/wiki/Kamfu-Time-Understanding-System)

### 2. Multi-QS Multimodal Document QA and Evidence Matching Benchmark

**Keywords:** multimodal document understanding, LVLM evaluation, LaTeX parsing, textual / visual evidence matching, QA2D, AlignScore, Qwen, LLaVA

Capstone project. Multi-QS evaluates not only whether a model can answer a question, but whether it can locate the paragraphs, figures, and tables that support that answer.

I built a benchmark from 50 arXiv papers with 170 question-summary samples. Each sample keeps the question intent, textual evidence, visual evidence, and grounded summary. Benchmarking Qwen2.5-VL-7B and LLaVA-OneVision-1.5-8B showed a clear pattern: generated summaries were fairly faithful, but cross-page evidence localization remained weak.

[View Project](https://github.com/suqanch/My_Portfolio/wiki/Multi-QS-Multimodal-Document-QA-and-Evidence-Matching-Benchmark)

### 3. Climate Fact-Checking System

**Keywords:** fact checking, RAG, SimCSE, FAISS, BERTopic, BM25, MiniLM, cross-encoder reranking, TinyLlama

Team course project. The task was to retrieve Top-5 evidence from around 1.2 million passages for a climate-related claim, then predict the claim label.

My main work covered SimCSE retrieval, FAISS + perplexity filtering, BERTopic exploration, and compact LLM classification experiments. The final team pipeline used BM25 and MiniLM hybrid retrieval, MiniLM cross-encoder reranking, and TinyLlama classification, reaching 0.283 F-A HM on the development set.

[View Project](https://github.com/suqanch/My_Portfolio/wiki/Climate-Fact-Checking-System)

## Materials and Contact

- Chinese resume: [PDF](assets/he-zhenyuan-resume-cn.pdf)
- English resume: [PDF](assets/zhenyuan-he-resume-en.pdf)
- Email: mileshe2002@gmail.com
- Code repository: [FactChecking_2025](https://github.com/suqanch/FactChecking_2025)
