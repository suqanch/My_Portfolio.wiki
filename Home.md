# 何贞元 | 数据科学 / NLP / 算法工程 Portfolio

这里整理了我做过的几个数据科学与 NLP 项目。它们都围绕一个共同的问题：如何从复杂文本、文档或大规模证据中找到可靠的信息，并把它转化成可以被系统使用、评估或解释的结果。

目前收录三个项目：一个来自工业实习中的时间理解系统，一个来自毕业设计的多模态文档问答 benchmark，一个来自课程项目的气候事实核查系统。每个页面都保留项目背景、方法选择、结果和我对问题的理解。

## 项目中用到的能力

| 方向 | 关键词 | 相关项目 |
| --- | --- | --- |
| 信息抽取与时间理解 | 实体识别、关系判定、BERT、spaCy、JioNLP、日期归一化 | [Kamfu 自动订餐时间理解系统](Kamfu-自动订餐时间理解系统.md) |
| RAG 与事实核查 | 语义检索、BM25、FAISS、BERTopic、重排、MiniLM、SimCSE、LLM 判别 | [气候领域事实核查系统](气候领域事实核查系统.md) |
| 多模态文档理解 | LVLM 评测、文本证据检索、文本/图像证据匹配、图文对齐、回答生成 | [Multi-QS 多模态文档问答与证据匹配 Benchmark](Multi-QS-多模态文档问答与证据匹配-Benchmark.md) |
| Benchmark 与质检 | Prompt Engineering、LLM 样本生成、忠实度/覆盖度质检、BERTScore、Qwen Embedding、Qwen Reranker、QA2D、AlignScore | [Multi-QS 多模态文档问答与证据匹配 Benchmark](Multi-QS-多模态文档问答与证据匹配-Benchmark.md) |
| 基础工具 | Python、SQL、R、Linux、Git、PyTorch | 相关项目 |

## 精选项目

### 1. Kamfu 自动订餐时间理解系统

这个项目来自我在广东金赋科技股份有限公司的实习。问题很具体：自动订餐系统需要理解用户口语中的日期和时间，但粤语、方言和相对时间表达会让通用工具表现不稳定。我把任务拆成实体识别、实体关系判定和日期归一化三个步骤，最终将内部验收准确率从 0.78 提升到 0.96。

[查看项目](Kamfu-自动订餐时间理解系统.md)

### 2. Multi-QS 多模态文档问答与证据匹配 Benchmark

这是我的毕业设计项目。它关注的是科研文档问答中的“依据”问题：模型不只要回答问题，还要找到支持回答的段落、图像或表格。项目处理了 50 篇 arXiv 论文，形成 170 组带有文本和视觉证据的样本，并用 Qwen2.5-VL-7B 和 LLaVA-OV-1.5-8B 做了基准评测。

[查看项目](Multi-QS-多模态文档问答与证据匹配-Benchmark.md)

### 3. 气候领域事实核查系统

这是一个课程项目，目标是在 120 万级证据库中核查气候相关断言。项目从最初的 FAISS + SimCSE 检索方案，迭代到 BM25 与 MiniLM 混合召回、MiniLM 交叉编码器重排的方案。改进后，Top-5 证据覆盖 F1 从 0.11 提升到 0.22，断言判别准确率从 0.35 提升到 0.42。

[查看项目](气候领域事实核查系统.md)

## 资料与联系方式

- 中文简历：[PDF](assets/he-zhenyuan-resume-cn.pdf)
- 邮箱：mileshe2002@gmail.com
- 代码仓库：[FactChecking_2025](https://github.com/suqanch/FactChecking_2025)
