# Multi-QS 多模态文档问答与证据匹配 Benchmark

## 项目概览

Multi-QS 是我的毕业设计项目。它关注的是科研文档问答里经常被忽略的一点：模型不只要给出一个看起来合理的回答，还应该能指出回答依据来自哪些正文段落、图像或表格。

我构建了一个 question-driven multimodal summarisation benchmark。每个样本都记录问题、意图标签、文本证据、视觉证据和 grounded summary，用来评估 LVLM 的意图理解、跨页证据检索、图表匹配和有依据生成能力。

![Multi-QS 模型架构](assets/multiqs-model-architecture.png)

## 我负责的部分

我负责 benchmark 构建和评测流程的主要实现，包括：

- 解析 arXiv 论文的 LaTeX / PDF 结构，抽取章节、段落、图表和 caption。
- 使用 LLM 生成 question-intent-evidence triples，并设计自动质检流程。
- 为图像和表格生成描述，结合 caption、description 和问题做视觉证据筛选。
- 设计评测指标，并在 Qwen2.5-VL-7B-Instruct 和 LLaVA-OneVision-1.5-8B-Instruct 上运行 benchmark。

## 数据与任务定义

- 数据来源：50 篇 arXiv 科研论文。
- 样本规模：170 组 question-summary pairs。
- 标注内容：问题意图、跨页文本证据、图像 / 表格证据、grounded summary。
- 评测目标：意图识别、文本证据覆盖、视觉元素覆盖、summary 忠实度和综合分。

每个样本不是简单的问答对。它更像一条可追溯的证据链：一个问题对应若干段正文证据、最多三个相关视觉元素，以及由这些证据支持的 summary。这样设计是为了避免只用答案相似度评估模型，因为答案流畅不代表模型真的找到了依据。

## 构建流程

数据构建流程如下：

1. 解析论文 LaTeX 源文件，保留 section、paragraph、figure、table 和 caption。
2. 使用 Qwen3-max 生成问题、意图、候选文本证据和初始回答。
3. 用 ROUGE-W 检查证据是否来自原文，避免 LLM 编造证据片段。
4. 用 QA2D + AlignScore 判断 question-evidence pair 是否真的被原文支持。
5. 用 Qwen2.5-VL 为图像 / 表格生成描述，再用 reranker 选择相关视觉元素。
6. 基于文本证据和视觉描述生成 grounded summary。
7. 在 LVLM 上测试同一任务，比较模型找证据和生成 summary 的能力。

![Multi-QS 方法图](assets/multiqs-method.png)

## 关键技术选择

### 样本生成模型

我先在小规模 case study 中比较了 GPT-4.1、GPT-5 和 Qwen3-max。三者生成质量接近，但 Qwen3-max 在批量生成成本和稳定性上更合适，所以最终用于处理 50 篇论文。

生成时没有把整篇论文直接交给模型，而是先保留文档结构，再让模型基于 section、paragraph、figure、table 和 caption 生成样本。这样后续才能检查证据是否能追溯到原文位置。

### 文本证据质检

早期我尝试用 BERTScore、Qwen Embedding 和 Qwen Reranker 判断问题与证据是否相关。人工抽查后发现，这类相关性分数容易被词汇重合误导，误判率超过 40%。很多证据“看起来相关”，但并不能真正回答问题。

后续改成 QA2D + AlignScore：先把 question-evidence pair 改写成可验证的陈述句，再判断该陈述是否被原文支持。QA2D prompt 也做过迭代，在 67 条人工标注样本中，较好的 prompt 将误判从 17/67 降到 3/67。这个变化让质检目标从“相似”转向“是否被证据支持”。

### 视觉证据匹配

图像和表格比文本更难检索，因为 caption 常常太短，直接让模型批量判断图片又不稳定。我的处理方式是先用 Qwen2.5-VL 生成视觉元素描述，再把 description、caption 和 question 放进同一个 reranking 流程。

这个中间层有两个好处：一是视觉证据可以被排序和检查；二是后续 summary 生成时，模型能引用更具体的图表内容，而不是只依赖 caption。

## 评测设计

评测时，我把任务拆成几个可单独观察的部分：

- 意图预测：使用 subset accuracy 和 micro-F1。
- 文本证据覆盖：用 ROUGE-W 匹配 predicted evidence 和 gold evidence 后计算 coverage F1。
- 视觉元素覆盖：把图像 / 表格选择看作 set prediction，计算 coverage F1。
- Summary 质量：用 AlignScore 衡量忠实度，用 BLEU / ROUGE 观察与 gold summary 的词汇覆盖。
- 综合分：平衡视觉覆盖、文本覆盖、summary 忠实度和 BLEU。

这样做的目的不是追求一个漂亮总分，而是看清楚模型到底卡在哪一步。

## 实验结果

在 Qwen2.5-VL-7B 和 LLaVA-OneVision-1.5-8B 上的结果显示，两个模型都能生成较忠实的 summary，但证据定位明显不足。

| 模型 | 视觉元素 F1 | 文本证据 F1 | Summary AlignScore | Final Score |
| --- | ---: | ---: | ---: | ---: |
| Qwen2.5-VL-7B | 0.34 | 0.11 | 0.85 | 0.38 |
| LLaVA-OV-1.5-8B | 0.39 | 0.20 | 0.86 | 0.44 |

这个结果说明，模型可以写出看起来可靠、并且与原文大体一致的 summary，但未必找到了完整的跨页证据。Multi-QS 想暴露的正是这个差距：文档问答系统不能只看最终回答，还要看它是否能把回答连接回原始文档证据。

## 取舍

这个 benchmark 没有追求最大数据规模。50 篇论文、170 组样本的重点是标注结构完整、证据可检查、评测流程可复现。

最大的取舍在于自动质检。LLM 可以快速生成样本，但如果不检查证据是否来自原文、是否真的支持问题，benchmark 会把噪声当成 gold label。相比继续扩大样本量，我优先把证据链和质量控制做好。

## 相关材料

- 展示材料：[multiqs-presentation.pdf](assets/multiqs-presentation.pdf)
- 背景图：[multiqs-background.png](assets/multiqs-background.png)
- 方法图与架构图：见本页图片。
