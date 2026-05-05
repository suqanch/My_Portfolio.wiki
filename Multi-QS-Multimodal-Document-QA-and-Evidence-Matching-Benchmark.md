# Multi-QS Multimodal Document QA and Evidence Matching Benchmark

## Project Overview

Multi-QS is my capstone project. It looks at a problem that is easy to miss in scientific document QA: a plausible answer is not enough if the model cannot locate the paragraphs, figures, and tables behind it.

I built a question-driven multimodal summarisation benchmark. Each sample keeps the question, intent labels, textual evidence, visual evidence, and grounded summary, so LVLMs can be evaluated on intent understanding, cross-page retrieval, figure/table matching, and evidence-grounded generation.

![Multi-QS model architecture](assets/multiqs-model-architecture.png)

## My Role

I led the main implementation of the benchmark construction and evaluation pipeline:

- Parsed arXiv LaTeX / PDF structure to extract sections, paragraphs, figures, tables, and captions.
- Used LLMs to generate question-intent-evidence triples and designed automatic quality checks.
- Generated descriptions for figures and tables, then selected visual evidence using captions, descriptions, and reranking.
- Designed the benchmark metrics and evaluated Qwen2.5-VL-7B-Instruct and LLaVA-OneVision-1.5-8B-Instruct.

## Data and Task Definition

- Source: 50 arXiv scientific papers.
- Size: 170 question-summary pairs.
- Annotation: question intent, cross-page textual evidence, figure/table evidence, and grounded summary.
- Evaluation targets: intent recognition, textual evidence coverage, visual element coverage, summary faithfulness, and composite score.

Each sample is more than a QA pair. It is a traceable evidence chain: one question maps to supporting paragraphs, up to three visual elements, and a summary grounded in those sources. This avoids relying only on answer similarity, because fluent generation does not prove that the model found the right evidence.

## Construction Pipeline

The dataset was built in these stages:

1. Parse LaTeX source files and keep sections, paragraphs, figures, tables, and captions.
2. Use Qwen3-max to generate questions, intents, candidate textual evidence, and initial answers.
3. Use ROUGE-W to check whether evidence snippets are copied from the source instead of hallucinated.
4. Use QA2D + AlignScore to test whether each question-evidence pair is actually supported by the source document.
5. Use Qwen2.5-VL to describe figures and tables, then rerank candidate visual elements.
6. Generate grounded summaries from textual evidence and visual descriptions.
7. Run LVLM benchmark evaluation on the same task.

![Multi-QS method](assets/multiqs-method.png)

## Key Technical Choices

### Sample Generation Model

I compared GPT-4.1, GPT-5, and Qwen3-max in a small case study. Their generation quality was similar, but Qwen3-max was more practical for batch generation in terms of cost and stability, so I used it for all 50 papers.

The generation step was structure-aware. Instead of giving the model an unstructured full paper, I first preserved sections, paragraphs, figures, tables, and captions. This made later evidence checks possible because each generated evidence item could be traced back to the document.

### Textual Evidence Quality Check

I first tried BERTScore, Qwen Embedding, and Qwen Reranker to judge question-evidence relevance. Manual inspection showed that these relevance scores were often fooled by lexical overlap, with error rates above 40%. Many snippets were topic-related but did not actually answer the question.

I then switched to QA2D + AlignScore. The question-evidence pair is rewritten into a verifiable declarative claim, and AlignScore checks whether the source document supports that claim. I also iterated the QA2D prompt: on 67 manually checked examples, the stronger prompt reduced mistakes from 17/67 to 3/67. This moved the quality check from "is it similar?" to "is it supported?"

### Visual Evidence Matching

Figures and tables are harder to retrieve than text because captions are often too short, while direct image judgment is difficult to batch and compare. I used Qwen2.5-VL to generate visual descriptions, then ranked candidate visuals using the question, caption, and description together.

This intermediate description layer made visual evidence inspectable. It also gave the summary generation step more concrete visual content than captions alone.

## Evaluation Design

The benchmark separates the task into inspectable metrics:

- Intent prediction: subset accuracy and micro-F1.
- Textual evidence coverage: ROUGE-W matching between predicted and gold evidence, followed by coverage F1.
- Visual element coverage: set prediction coverage F1 for selected figures and tables.
- Summary quality: AlignScore for faithfulness, plus BLEU / ROUGE for lexical coverage against the gold summary.
- Composite score: balanced across visual coverage, textual coverage, summary faithfulness, and BLEU.

The goal was not to hide performance behind one number, but to show where the model breaks down.

## Results

Qwen2.5-VL-7B and LLaVA-OneVision-1.5-8B both generated fairly faithful summaries, but evidence localization remained weak.

| Model | Visual Element F1 | Textual Evidence F1 | Summary AlignScore | Final Score |
| --- | ---: | ---: | ---: | ---: |
| Qwen2.5-VL-7B | 0.34 | 0.11 | 0.85 | 0.38 |
| LLaVA-OV-1.5-8B | 0.39 | 0.20 | 0.86 | 0.44 |

The main takeaway is that "the answer sounds good" and "the model found the evidence" are different capabilities. Both models could write summaries that were broadly faithful to the source, but they often failed to recover the complete cross-page textual and visual evidence.

## Tradeoffs

Multi-QS was not designed to maximize dataset size. The 50 papers and 170 samples were chosen to keep the annotation structure complete, evidence traceable, and evaluation reproducible.

The biggest tradeoff was spending more effort on quality control rather than simply generating more samples. Without checks for source grounding and evidence support, the benchmark would treat noisy LLM outputs as gold labels.

## Related Materials

- Presentation material: [multiqs-presentation.pdf](assets/multiqs-presentation.pdf)
- Background image: [multiqs-background.png](assets/multiqs-background.png)
- Method and architecture figures: shown on this page.
