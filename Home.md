# 何贞元 | Data Science / NLP Portfolio

[English Version](https://github.com/suqanch/My_Portfolio/wiki/English-Home)

我关注的是一类很实际的问题：当输入是口语、长文档或大规模证据库时，系统怎样才能找到可靠信息，并把结果做成可检查、可评估、可接入业务流程的输出。

这个 portfolio 收录了三个项目：实习中的订餐时间理解模块、毕业设计中的多模态文档问答 benchmark，以及课程项目中的气候事实核查系统。它们的共同点不是单纯追求更大的模型，而是在数据有限、证据复杂或评估困难的场景里，把任务拆清楚，并通过检索、抽取、重排、归一化或质检流程提高系统稳定性。

## 精选项目

### 1. Kamfu 自动订餐时间理解系统

**关键词：** 信息抽取、时间理解、spaCy NER、关系判定、BERT 表征、JioNLP、日期归一化

广东金赋科技实习项目。自动订餐系统需要从用户的口语请求中识别日期和时间，例如“今日下昼”“听晚七点后”。通用工具能识别一部分词，但在粤语、方言和不完整表达上不稳定。

我把任务拆成 DATE / TIME 实体识别、实体间 `combined` 关系判定、日期归一化三个步骤，并通过错误样本回收补充训练数据。内部验收准确率从 0.78 提升到 0.96。

[查看项目](https://github.com/suqanch/My_Portfolio/wiki/Kamfu-自动订餐时间理解系统)

### 2. Multi-QS 多模态文档问答与证据匹配 Benchmark

**关键词：** 多模态文档理解、LVLM 评测、LaTeX 解析、文本 / 图像证据匹配、QA2D、AlignScore、Qwen、LLaVA

毕业设计项目。它不是只评估模型“能不能回答”，而是评估模型能不能找到回答所依据的正文段落、图像和表格。

我从 50 篇 arXiv 论文构建了 170 组 question-summary 样本，保留问题意图、文本证据、视觉证据和 grounded summary，并用 Qwen2.5-VL-7B 与 LLaVA-OneVision-1.5-8B 做基准评测。结果显示，模型生成的 summary 较忠实，但跨页证据定位仍然明显不足。

[查看项目](https://github.com/suqanch/My_Portfolio/wiki/Multi-QS-多模态文档问答与证据匹配-Benchmark)

### 3. 气候领域事实核查系统

**关键词：** 事实核查、RAG、SimCSE、FAISS、BERTopic、BM25、MiniLM、cross-encoder reranking、TinyLlama

课程团队项目。任务是在约 120 万条证据中，为气候相关 claim 找到 Top-5 证据，再判断 claim 的真实性标签。

我主要负责 SimCSE 检索、FAISS + perplexity 过滤、BERTopic 探索和 compact LLM 判别实验。最终团队 pipeline 采用 BM25 与 MiniLM 混合召回、MiniLM cross-encoder 重排、TinyLlama 判别，development set 上 F-A HM 达到 0.283。

[查看项目](https://github.com/suqanch/My_Portfolio/wiki/气候领域事实核查系统)

## 资料与联系方式

- 中文简历：[PDF](assets/he-zhenyuan-resume-cn.pdf)
- 英文简历：[PDF](assets/zhenyuan-he-resume-en.pdf)
- 邮箱：mileshe2002@gmail.com
- 代码仓库：[FactChecking_2025](https://github.com/suqanch/FactChecking_2025)
