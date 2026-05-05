# Climate Fact-Checking System

## Project Overview

This was a team course project on climate misinformation. The task was to retrieve Top-5 evidence from around 1.2 million passages for a climate-related claim, then predict the claim label.

The most useful part of the project was studying the link between retrieval and classification. If the retrieval stage does not find evidence that can actually support or refute the claim, the later classifier has little chance to recover.

![FactChecking pipeline](assets/factchecking-pipeline-en.svg)

## My Role

I participated in system design and report writing, with a focus on the following experiments:

- Reproduced and implemented SimCSE sentence embeddings for claim-evidence semantic retrieval.
- Replaced a pure similarity view with a Bradley-Terry ranking score, focusing on whether positive evidence ranks above negative samples.
- Designed FAISS + perplexity-based filtering to reduce noise in the million-scale evidence pool.
- Applied BERTopic for unsupervised topic clustering and climate-domain evidence filtering.
- Ran compact LLM in-context classification experiments over evidence from different retrieval methods, including TinyLlama, Qwen1.5, and Phi-1.5.

The final team pipeline also included BM25, MiniLM bi-encoder retrieval, and MiniLM cross-encoder reranking. I describe those below as part of the team system rather than claiming every component as my individual implementation.

## Task Definition

- Input: climate-domain claim.
- Evidence collection: around 1.2 million candidate passages.
- Output 1: Top-5 evidence.
- Output 2: claim label, including SUPPORTS, REFUTES, NOT_ENOUGH_INFO, and DISPUTED.
- Retrieval metrics: evidence precision, recall, F1, plus claim-level / instance-level coverage.
- Classification metric: classification accuracy.
- Combined metric: harmonic mean of evidence F1 and classification accuracy, called F-A HM.

## My Experiment Track

### SimCSE + FAISS Retrieval

I first implemented a SimCSE embedding model with contrastive learning to represent claims and evidence, then used FAISS for vector search. This approach was efficient and could retrieve semantically similar text, but Top-5 gold evidence F1 remained low.

The key finding was that semantic similarity is not the same as evidence support. Some passages were clearly on the same topic as the claim, but they did not contain enough information to verify it. This later motivated the team move toward multi-stage retrieval and reranking.

### Perplexity Filtering and BERTopic

The evidence pool contained a large amount of noisy or weakly related text. I tested perplexity-based filtering to reduce noise and used BERTopic to explore whether unsupervised topic clusters could help isolate climate-related evidence.

BERTopic was useful for understanding the corpus and adding a filtering signal, but its topic granularity was too coarse for final Top-5 retrieval. Fact checking needs evidence that determines a label, not only text from the same topic.

### Compact LLM Classification

For classification, I formatted Top-5 evidence from different retrieval methods into prompts and tested small models such as Qwen1.5, Phi-1.5, and TinyLlama in a zero-shot / in-context setup.

The results showed that classification accuracy was strongly tied to evidence quality. TinyLlama performed best under the strongest team retrieval pipeline, but when key evidence was missing, prompt design alone could not fix the prediction.

## Final Team Pipeline

The best-performing team system used a multi-stage retrieval structure:

1. Apply stage-specific preprocessing to claims and evidence.
2. Retrieve Top-100 candidates with BM25 for keyword and entity coverage.
3. Retrieve Top-100 candidates with a MiniLM bi-encoder for semantic coverage.
4. Merge candidates into a rerank pool averaging around 183.76 passages per claim.
5. Use a MiniLM cross-encoder to rerank candidates and select Top-5.
6. Feed Top-5 evidence into TinyLlama for final label prediction.

The design tradeoff was "wide recall, focused reranking". BM25 and dense retrieval reduce the chance of missing useful candidates, while the cross-encoder performs a more precise claim-evidence match on a much smaller pool.

## Results

| Metric | Baseline / SimCSE-Related Setup | Best Team Setup |
| --- | ---: | ---: |
| Evidence F1 | about 0.0639-0.11 | 0.2143 |
| Claim classification accuracy | about 0.35-0.41 | 0.4156 |
| F-A HM | around 0.11 | 0.2828 / 0.283 |

The best setup was BM25 lexical retrieval + MiniLM dense retrieval + MiniLM cross-encoder reranking + TinyLlama classification, reaching about 0.283 F-A HM on the development set.

The result was not high in absolute terms, but the direction was clear: single-stage semantic retrieval often finds passages that are related but not discriminative, while multi-stage retrieval and reranking better match the needs of fact checking.

## Tradeoffs and Takeaway

This project made it clear that RAG and fact-checking systems cannot be judged only by the final classifier. Evidence granularity, candidate set size, negative sampling, and reranking strategy directly affect the final label.

For climate misinformation, topic relevance and evidence support are different. A practical system needs to separate them: retrieve broadly enough to avoid missing candidates, then rerank carefully for evidence that can actually determine truth.

## Related Materials

- Project report: [factchecking-report.pdf](assets/factchecking-report.pdf)
- GitHub repository: [FactChecking_2025](https://github.com/suqanch/FactChecking_2025)
- Architecture figure: shown on this page.
