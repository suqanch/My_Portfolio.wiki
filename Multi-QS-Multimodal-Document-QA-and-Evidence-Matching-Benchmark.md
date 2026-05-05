# Multi-QS Multimodal Document QA and Evidence Matching Benchmark

## Project Overview

Multi-QS is my capstone project. It focuses not on whether a model can generate an answer that looks reasonable, but on whether the evidence behind that answer can be found, checked, and evaluated.

In scientific document QA, a question often requires paragraphs, figures, tables, and captions at the same time. This project builds a benchmark around that setting to evaluate LVLMs on intent understanding, cross-page textual evidence retrieval, figure / table evidence matching, and evidence-grounded answer generation.

![Multi-QS model architecture](assets/multiqs-model-architecture.png)

## Background and Motivation

Scientific paper QA is usually not a single-page reading task. One question may require evidence from multiple sections, figures, tables, and formula descriptions. Many LVLMs can generate fluent summaries, but they do not always identify which paragraphs and visual elements actually support the answer.

Therefore, this project breaks the answer into several inspectable parts: what the question intent is, where the textual evidence is, where the image or table evidence is, and whether the final answer is faithful to these pieces of evidence. The goal is to make document QA evaluation go beyond generated text alone.

## My Work

I was responsible for the main implementation of benchmark construction and evaluation, including LaTeX document parsing, LLM-based sample generation, multimodal evidence filtering, faithfulness / coverage quality checks, metric design, and LVLM benchmark evaluation.

## Data and Task Definition

- Data source: 50 arXiv scientific papers.
- Sample size: 170 high-quality question-summary pairs.
- Annotations: question intent, cross-page textual evidence, image / table evidence, and grounded summary.
- Evaluated models: Qwen2.5-VL-7B-Instruct and LLaVA-OneVision-1.5-8B-Instruct.
- Evaluation targets: intent recognition, textual evidence coverage, visual element coverage, answer faithfulness, and overall score.

Each sample is not just a question-answer pair. It contains several connected components: the question, its intent, supporting textual paragraphs, related figures or tables, and a summary generated from the evidence. This design reflects the fact that the main challenge in multimodal document QA is often not generating a sentence, but determining whether the answer is truly supported by document evidence.

For evaluation, I split the task into several metrics. Textual evidence and visual elements are measured with coverage F1, answer faithfulness is assisted by AlignScore, and the final result is combined into an overall score. This prevents fluent generation from hiding weak evidence localization.

## System Architecture

The data construction process was:

1. Parse LaTeX source files and extract sections, paragraphs, figures, tables, and captions.
2. Use an LLM to generate questions, intents, candidate evidence, and initial answers.
3. Run coverage and faithfulness checks for textual evidence.
4. Generate visual element descriptions, then use similarity retrieval and reranking to select relevant figures / tables.
5. Generate grounded summaries and build evaluation samples.
6. Run LVLM benchmark evaluation and compare evidence localization and answer quality.

![Multi-QS method](assets/multiqs-method.png)

## Method Design

### Sample Generation

The project used the Qwen3-max API as the main sample generation model. In the early stage, I compared GPT-4.1, GPT-5, and Qwen3-max on a small case study and found their generation quality to be similar. Considering cost and stability for batch generation, I used Qwen3-max for all 50 papers.

Sample generation was not done in a single step. I first extracted sections, paragraphs, figures, tables, and captions from the LaTeX source files, then asked the LLM to generate questions, candidate evidence, and answers based on the document structure. This preserved structural information, which later made it possible to check whether a model found the correct paragraphs or visual elements.

### Textual Evidence Quality Check

I first tried BERTScore, Qwen Embedding, and Qwen Reranker to judge the relevance between questions and evidence. Manual inspection showed that relevance-based methods were easily misled by lexical overlap, with an error rate above 40%.

I later changed to QA2D + AlignScore. The question and evidence were first rewritten into a declarative statement, and AlignScore was then used to judge whether the statement was supported by the source document. This change was important because the target changed from "are these two texts similar" to "can this evidence support this answer". The error rate dropped to around 15%.

### Visual Evidence Matching

For figures and tables, the project first used Qwen2.5-VL to generate visual element descriptions, then used Qwen Reranker to select the most relevant visual evidence based on the question and description. This does not mean turning the multimodal task entirely into a text task. Instead, it creates an intermediate representation that can be compared and inspected before checking whether the visual element actually supports the answer.

Visual evidence is harder to process than text because images and tables do not have a unified searchable text format. Captions can be too short to describe the content, while directly asking a model to judge images is hard to scale and compare consistently. I therefore generated visual descriptions first, then placed descriptions, captions, and questions into the same ranking process. This created a checkable intermediate layer rather than relying on direct final judgment.

## Development Process

At the beginning, the focus was the data structure rather than model evaluation. If a sample does not clearly record the relationship among question, textual evidence, visual evidence, and answer, later evaluation can only rely on answer similarity. To solve this, I first built the LaTeX parsing and sample schema pipeline, so each sample could be traced back to the original document location.

The second stage was sample generation. LLMs can quickly produce questions and answers, but their evidence is not always reliable. Some evidence is only topic-related and cannot answer the question. Some answers contain inferences that are not clearly supported by the document. The main work in this stage was not to generate more samples, but to determine which samples should be filtered.

The third stage was quality-check iteration. Embedding, reranker, and BERTScore methods were attractive because they were easy to run in batch. However, manual inspection showed that they often treated lexical similarity as evidence support. QA2D + AlignScore improved this by converting question-evidence pairs into declarative statements and then checking support.

Only after data construction and quality checks became stable did I run LVLM evaluation. This order mattered: if the dataset and filtering pipeline were noisy, model evaluation results would reflect data noise rather than model capability.

## Experiments and Results

Evaluation on Qwen2.5-VL-7B and LLaVA-OV-1.5-8B showed that both models could generate relatively faithful answers, but cross-page evidence localization remained a bottleneck.

| Model | Visual Element F1 | Textual Evidence F1 | Observation |
| --- | ---: | ---: | --- |
| Qwen2.5-VL-7B | 0.34 | 0.11 | Faithful answers, weak textual evidence coverage |
| LLaVA-OV-1.5-8B | 0.39 | 0.20 | Slightly better overall, but still unstable in cross-page evidence localization |

The summaries from both models had relatively high AlignScore, which shows that generated content itself was not the only bottleneck. The harder problem was locating the full textual paragraphs and visual elements that supported the answer.

This result also shows that "the answer looks good" and "the model actually found the evidence" are different things. Qwen2.5-VL-7B and LLaVA-OV-1.5-8B can both generate fluent and relatively faithful summaries, but they still struggle with cross-page textual and visual evidence localization. This is exactly the problem Multi-QS is designed to expose: models should be evaluated not only by generation quality, but also by their ability to connect answers back to document evidence.

## Challenges and Tradeoffs

The first challenge was sample quality control. LLMs can generate questions and evidence quickly, but if the evidence does not truly support the question, the benchmark will treat noise as annotation. The project therefore spent substantial effort on automatic quality checks and manual sampling.

The second challenge was the comparability of multimodal evidence. Text paragraphs, images, and tables have different granularities, so a single unified evaluation would be unrealistic. I therefore separated evaluation into textual evidence coverage, visual element coverage, and answer faithfulness, then combined them into an overall score.

The third tradeoff was data scale. The dataset of 50 papers and 170 samples was not designed to maximize size. It prioritized complete annotation structure, checkable evidence, and reproducible evaluation.

This project made me realize that the core of a benchmark is not simply collecting more samples, but defining what counts as correct. In multimodal document QA, many evidence localization errors are hidden if only the final answer is evaluated. Once evidence is evaluated separately, the model's capability boundary becomes much clearer.

## Related Materials

- Presentation material: [multiqs-presentation.pdf](assets/multiqs-presentation.pdf)
- Background image: [multiqs-background.png](assets/multiqs-background.png)
- Method and architecture figures: shown on this page.
