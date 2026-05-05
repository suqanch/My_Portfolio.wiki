# Climate Fact-Checking System

## Project Overview

This was a course project on climate misinformation. The goal was to find useful evidence for a climate-related claim from an evidence collection of around 1.2 million passages, and then judge whether the claim was supported by that evidence.

![FactChecking pipeline](assets/factchecking-pipeline-en.svg)

## Background and Motivation

Climate misinformation often mixes scientific terms, policy statements, and partial data. If an automatic fact-checking system only uses keyword matching, it can miss semantically relevant evidence. If it only uses dense retrieval, it may retrieve many passages that are semantically similar but not useful for judgment.

Therefore, the project did not focus only on final classification. It first treated evidence reliability as a separate problem, then studied how retrieval quality affected final claim classification.

## My Work

I participated in system design, retrieval model experiments, and report writing. My main work included the SimCSE embedding model, the FAISS + BERTopic retrieval setup, LLM-based judgment experiments, and analysis of related experimental results.

## Data and Task Definition

- Input: climate-domain claim.
- Evidence collection size: around 1.2 million candidate passages.
- Output 1: Top-5 relevant evidence.
- Output 2: truth label of the claim.
- Retrieval metrics: evidence precision, recall, F1, plus claim-level / instance-level coverage.
- Classification metric: classification accuracy.
- Combined metric: harmonic mean of evidence F1 and classification accuracy, named F-A HM.

The task has two layers. The first is evidence retrieval: the system must find evidence that truly supports or refutes the claim from a large corpus. The second is claim classification: the system predicts the truth label based on retrieved evidence. These two layers cannot be evaluated in isolation, because classification accuracy depends heavily on whether the retrieval stage finds the key evidence.

## System Architecture

The final pipeline was:

1. Clean claims and evidence, then apply domain filtering.
2. Use BM25 to retrieve Top-100 candidates for keyword coverage.
3. Use a MiniLM bi-encoder to retrieve Top-100 candidates for semantic coverage.
4. Merge candidate sets.
5. Use a MiniLM cross-encoder to rerank candidate evidence and select Top-5.
6. Feed Top-5 evidence into an LLM / small classifier to predict the claim label.

## Method Design

### Plan A: FAISS + BERTopic + SimCSE

The initial plan used BERTopic for domain filtering, SimCSE to represent claims and evidence, and FAISS to build a vector index for Top-5 evidence retrieval. This setup was fast and could capture some semantic similarity, but in a million-scale corpus it often retrieved evidence that was topic-related but not sufficient for judgment. The Top-5 evidence F1 was low.

The problem was that semantic similarity is not the same as evidence support for fact checking. Many candidate passages belonged to the same topic as the claim, but did not provide enough information to judge whether the claim was true or false. FAISS + SimCSE could quickly find similar text, but without finer reranking, the Top-5 results contained many passages that looked relevant but were not actually usable.

### Plan B: BM25 + MiniLM Retrieval + MiniLM Reranking

The improved plan combined sparse retrieval and dense retrieval. BM25 preserved keyword matching, a MiniLM bi-encoder added semantic recall, and a MiniLM cross-encoder reranked the candidate evidence. The cross-encoder was more expensive, but it only ran on the merged candidate set, so the overall cost remained manageable.

For final claim judgment, the project tried small models such as TinyLlama and selected the best overall pipeline based on both evidence retrieval quality and classification accuracy.

The BM25 and MiniLM combination was a practical compromise. BM25 is sensitive to keywords and entities, which helps capture explicit signals in the claim. The MiniLM bi-encoder adds semantically related evidence when surface words do not fully overlap. The MiniLM cross-encoder then performs a finer match over claim-evidence pairs. This structure is slower than single-stage retrieval, but far more realistic than running a cross-encoder over the full corpus.

## Development Process

The project started with retrieval because final classification is difficult to correct if the key evidence is missing. The early pipeline used BERTopic for topic filtering, SimCSE sentence embeddings, and FAISS for Top-5 retrieval. This was a direct and useful baseline.

After the first round of experiments, the main issue was evidence quality. Many retrieved passages were close to the claim in topic, but they could not support or refute it. In other words, the retrieval model learned relevance, while fact checking required evidence that was discriminative. This motivated the later reranking stage.

The second iteration separated recall and reranking. BM25 and MiniLM bi-encoder each retrieved Top-100 candidates to expand coverage, and a MiniLM cross-encoder reranked the candidate set to select Top-5 for classification. This sacrificed some speed but clearly improved evidence coverage.

The classification stage depended heavily on retrieved evidence quality. The project tested small models such as TinyLlama for final judgment, but the experiments showed that improvements in classification accuracy were tied to improvements in evidence F1. In this task, retrieval was not just preprocessing. It was part of the fact-checking capability itself.

## Experiments and Results

| Metric | Initial / Baseline | Improved Pipeline | Change |
| --- | ---: | ---: | --- |
| Top-5 evidence coverage F1 | 0.11 | 0.22 | +0.11 |
| Claim classification accuracy | 0.35 | 0.42 | +0.07 |
| Best F-A HM | around 0.11 | 0.283 | clear improvement |

The best reported setup was BM25 lexical retrieval + MiniLM dense retrieval + MiniLM cross-encoder reranker + TinyLlama final classification, reaching F-A HM 0.283 on the development set.

Although the absolute value was still not high, the direction was clear. Moving from pure semantic retrieval to a multi-stage structure with keyword recall, semantic recall, and cross-encoder reranking improved both Top-5 evidence coverage and final classification accuracy.

## Challenges and Tradeoffs

The main challenge was the strong coupling between evidence retrieval and claim classification. The classifier relies on Top-5 evidence. If retrieval misses the key evidence, the later classifier has little chance to recover. The project therefore prioritized evidence coverage before final classification.

Another challenge was efficiency over a million-scale evidence collection. Single-stage dense retrieval struggled to provide both retrieval quality and stability. The final "wide recall + cross-encoder reranking" structure concentrated computation on a smaller and more likely relevant candidate set.

One takeaway from this project is that RAG or fact-checking systems cannot be evaluated only by the generation or classification model. Evidence granularity, candidate set size, and reranking strategy all directly affect the final result. In misinformation settings, there is a clear difference between relevant text and evidence that can actually determine truth. The system design has to reflect that difference.

## Related Materials

- Project report: [factchecking-report.pdf](assets/factchecking-report.pdf)
- GitHub repository: [FactChecking_2025](https://github.com/suqanch/FactChecking_2025)
- Architecture figure: shown on this page.
