# Zhenyuan He | Data Science / NLP / Algorithm Engineering Portfolio

[中文版本](https://github.com/suqanch/My_Portfolio/wiki/Home)

This portfolio collects several data science and NLP projects I have worked on. They are connected by a common question: how to find reliable information from complex text, documents, or large-scale evidence collections, and turn it into results that can be used, evaluated, or explained by a system.

The current version includes three projects: a time understanding system from an industry internship, a multimodal document QA benchmark from my capstone project, and a climate fact-checking system from a course project. Each page keeps the project background, method choices, results, and my own understanding of the problem.

## Selected Projects

### 1. Kamfu Automatic Meal Ordering Time Understanding System

Keywords: information extraction, time understanding, entity recognition, relation classification, BERT, spaCy, JioNLP, date normalization.

This project came from my internship at Guangdong Kamfu Technology. The problem was concrete: an automatic meal ordering system needed to understand dates and times in spoken user requests, but Cantonese, dialectal expressions, and relative time phrases made general-purpose tools unstable. I decomposed the task into entity recognition, entity relation classification, and date normalization. The final system improved internal validation accuracy from 0.78 to 0.96.

[View Project](https://github.com/suqanch/My_Portfolio/wiki/Kamfu-Time-Understanding-System)

### 2. Multi-QS Multimodal Document QA and Evidence Matching Benchmark

Keywords: multimodal document understanding, LVLM evaluation, textual evidence retrieval, text / image evidence matching, image-text alignment, prompt engineering, QA2D, AlignScore.

This is my capstone project. It focuses on the evidence problem in scientific document QA: a model should not only answer a question, but also locate the paragraphs, figures, or tables that support the answer. The project processed 50 arXiv papers, built 170 samples with textual and visual evidence, and evaluated Qwen2.5-VL-7B and LLaVA-OV-1.5-8B.

[View Project](https://github.com/suqanch/My_Portfolio/wiki/Multi-QS-Multimodal-Document-QA-and-Evidence-Matching-Benchmark)

### 3. Climate Fact-Checking System

Keywords: RAG, fact checking, semantic retrieval, BM25, FAISS, BERTopic, MiniLM, SimCSE, reranking, LLM-based judgment.

This was a course project for checking climate-related claims against an evidence collection of around 1.2 million passages. The project evolved from an initial FAISS + SimCSE retrieval setup to a hybrid BM25 and MiniLM retrieval pipeline with MiniLM cross-encoder reranking. After the update, Top-5 evidence coverage F1 improved from 0.11 to 0.22, and claim classification accuracy improved from 0.35 to 0.42.

[View Project](https://github.com/suqanch/My_Portfolio/wiki/Climate-Fact-Checking-System)

## Materials and Contact

- Chinese resume: [PDF](assets/he-zhenyuan-resume-cn.pdf)
- English resume: [PDF](assets/zhenyuan-he-resume-en.pdf)
- Email: mileshe2002@gmail.com
- Code repository: [FactChecking_2025](https://github.com/suqanch/FactChecking_2025)
