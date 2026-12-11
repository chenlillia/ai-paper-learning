# Toolformer: Language Models Can Teach Themselves to Use Tools

- **首次推送日期：** 2026-11-11
- **作者：** Timo Schick；Jane Dwivedi-Yu；Roberto Dessì；Roberta Raileanu；Maria Lomeli；Eric Hambro；Luke Zettlemoyer；Nicola Cancedda；Thomas Scialom
- **会议/期刊：** NeurIPS 2023
- **发表年份：** 2023
- **ArXiv ID：** 2302.04761
- **唯一标识：** arxiv:2302.04761；doi:10.48550/arXiv.2302.04761；doi:10.52202/075280-2997；neurips:d842425e4bf79ba039352da0f658a906
- **官方论文页：** https://proceedings.neurips.cc/paper_files/paper/2023/hash/d842425e4bf79ba039352da0f658a906-Abstract-Conference.html
- **原始飞书学习博客：** https://bytedance.larkoffice.com/docx/BQRRd8cX5ouzvJxZxo1crTiWnbc

---
<title>Toolformer 精读：语言模型如何‘自学’调用工具，以及它为何仍不是完整 Agent</title>

# Toolformer 精读：语言模型如何“自学”调用工具，以及它为何仍不是完整 Agent

> **今日推荐：***Toolformer: Language Models Can Teach Themselves to Use Tools*，NeurIPS 2023。它提出一种低人工标注成本的路径：让语言模型生成候选 API 调用，再用调用结果是否降低后续 token 预测损失来筛选训练样本，最终学会何时、如何调用工具。

**官方论文页：**[NeurIPS](https://proceedings.neurips.cc/paper_files/paper/2023/hash/d842425e4bf79ba039352da0f658a906-Abstract-Conference.html)  
**公开合法 PDF：**[NeurIPS PDF](https://proceedings.neurips.cc/paper_files/paper/2023/file/d842425e4bf79ba039352da0f658a906-Paper-Conference.pdf)  
**arXiv：**[2302.04761](https://arxiv.org/abs/2302.04761)  
**唯一标识：** arXiv:2302.04761；DOI:10.52202/075280-2997；NeurIPS hash:d842425e4bf79ba039352da0f658a906

## 一、为什么值得读

Toolformer 的历史价值不在于“第一个让模型访问外部工具”，而在于把**工具使用能力的数据生成**转化为一种近似自监督流程。传统方案往往需要大量人工演示，或只针对单一任务设计工具链；Toolformer 只要求每个 API 有少量示例，就让模型在普通文本中提出候选调用、执行调用，并依据结果是否改善语言建模目标进行筛选。

这篇论文抓住了一个后来成为 Agent 系统核心的问题：模型不仅要会生成 API 参数，还要判断**何时值得调用、调用哪个工具、结果如何进入后续生成**。它把这些问题放进同一个 next-token prediction 框架中，因此是理解 function calling、工具增强模型与 Agent 训练数据构造的重要起点。

## 二、作者与可核验履历

论文作者为 Timo Schick、Jane Dwivedi-Yu、Roberto Dessì、Roberta Raileanu、Maria Lomeli、Eric Hambro、Luke Zettlemoyer、Nicola Cancedda、Thomas Scialom；NeurIPS 官方页面列出论文属于 2023 年主会论文，论文正文标注主要机构为 Meta AI Research，Roberto Dessì 同时标注 Universitat Pompeu Fabra。

两位作者的核心履历可由官方资料进一步核验：

- **Roberta Raileanu：** 其官方履历显示，现任 Google DeepMind Senior Staff Research Scientist、Open-Endedness Team Lead，并任 UCL Adjunct Professor；此前任 Meta Research Scientist，纽约大学计算机科学博士，研究涉及开放式学习、科学发现、强化学习与 LLM Agents。[官方履历](https://rraileanu.github.io/cv.pdf)
- **Luke Zettlemoyer：** 华盛顿大学 Paul G. Allen School 教授、Meta Research Director，研究聚焦自然语言语义与大语言模型训练部署；官方页面同时列出 ACL Fellow、PECASE 与 Allen Distinguished Investigator 等荣誉。[华盛顿大学官方页面](https://www.cs.washington.edu/people/faculty-members/luke-zettlemoyer/)

对其他作者，本文只采用论文官方署名与机构信息，不扩写未经一手资料核验的个人履历。

## 三、论文到底做了什么

### 1. 采样候选 API 调用

模型在普通文本的多个位置预测是否应生成 API 起始标记，并继续生成工具名与参数。论文给每个工具提供少量人工示例，用 in-context learning 诱导模型生成候选调用。

### 2. 执行调用

候选调用被真实执行，结果转成文本。论文实验接入问答系统、计算器、Wikipedia 搜索、机器翻译和日历等工具。

### 3. 用“是否降低预测损失”过滤

这是论文最关键的设计。对于某个调用位置，作者比较“提供 API 调用及结果”与“不提供有效结果”时，模型预测后续 token 的加权交叉熵损失。如果工具结果使损失下降达到阈值，该调用才进入训练集。

换句话说，论文没有要求人类逐条判断工具是否有用，而是让模型的语言建模目标充当弱监督信号。这个信号并不等于任务成功，但提供了可扩展的数据筛选机制。

### 4. 微调并在推理时自主调用

筛选后的 API 调用被插入原始文本，用于微调模型。推理时，模型在生成普通文本与 API 标记之间自行选择；生成调用后，系统执行工具并把结果放回上下文。

## 四、论文原始结论

以下内容是论文自身实验结论，不外推到未测试场景：

- Toolformer 基于 **6.7B 参数的 GPT-J**。论文报告它在若干零样本任务上明显优于同规模基线，并在部分任务上超过更大的 OPT 66B 与 GPT-3 175B；但在通用问答数据上仍落后于 GPT-3，作者将部分原因归于搜索工具简单且模型不能交互式改写查询。
- 在数学数据集上，允许调用计算器后，论文表中的 ASDiv、SVAMP、MAWPS 分数分别为 **40.4、29.4、44.0**；禁用 API 时分别为 **14.8、6.3、15.0**。这说明提升主要来自可执行计算，而不是仅靠额外微调。
- 在 WikiText 与 CCNet 的语言建模评估中，加入 API 调用训练没有造成禁用 API 时的困惑度上升；论文据此认为核心语言建模能力未被明显牺牲。
- 缩放实验覆盖 GPT-2 系列的 **124M、355M、775M、1.6B** 参数模型。论文观察到有效利用工具的能力大约从 **775M** 参数附近出现；这只是该实验设置下的观察，不应被视为所有模型与工具的普适阈值。

## 五、行业价值、实际影响与边界

### 行业价值

Toolformer 提供了一种“模型生成候选数据 + 可计算信号过滤”的工具学习范式。它直接启发三个工程方向：自动构造 function-calling 训练数据；让模型学习工具调用时机而非强制每题调用；把外部工具结果作为生成过程的一部分，而非生成结束后的人工补丁。

### 实际影响

后续工作迅速把 Toolformer 的小规模、单步工具环境扩展到真实 API、大工具库、多轮规划、执行反馈和动态文档检索。今天常见的 Agent 训练与评测框架，仍在处理它提出的核心问题：工具选择、参数生成、调用时机和结果利用。

### 影响边界

Toolformer 不是完整的通用 Agent。原论文明确指出：它不能把一个工具的输出继续作为另一个工具的输入形成工具链；不同工具的训练调用独立生成；模型对输入措辞较敏感。实验中的工具数量有限，搜索不能交互式重写查询，也没有系统解决权限、安全、调用成本、API 版本漂移与长程计划。

## 六、建议重点阅读

- **第 2 节 Approach：** 重点看 Sampling、Executing、Filtering 三步，以及损失差阈值如何把“有帮助的调用”转成训练数据。
- **第 3 节 Tools：** 看不同工具如何被统一为文本接口，也要注意这种统一会丢失结构化类型与错误语义。
- **第 4.2 节 Downstream Tasks：** 对照“启用 API / 禁用 API”结果，区分工具带来的收益与继续预训练带来的收益。
- **第 4.3 节 Language Modeling：** 检查作者关于“不损伤通用语言能力”的证据范围。
- **第 4.4 节 Scaling Laws：** 理解工具使用并非对所有模型规模都自然有效。
- **第 5 节 Analysis 与第 7 节 Limitations：** 这两部分最适合做工程复现前的风险清单。
- **附录 A：** 查看每种 API 的提示词与实现细节，理解“少量示例”具体意味着什么。

## 七、读者可以学习的核心方法与优势

第一，**把昂贵的人类标注替换为可计算的代理目标**。代理目标不完美，但只要与真正目标正相关，就能先规模化生成候选，再做更严格的执行验证。

第二，**把是否调用工具也作为模型行为学习**。许多系统只训练参数格式，却忽略“何时不调用”。Toolformer 的目标至少显式包含调用位置选择。

第三，**用消融实验隔离收益来源**。论文同时比较 GPT-J、继续预训练模型、Toolformer 禁用 API 与启用 API，帮助判断性能提升来自训练数据还是运行时工具。

第四，**承认工具接口本身是系统瓶颈**。问答结果落后时，作者没有把问题全部归因于模型，而是指出搜索质量和缺乏交互式查询同样限制上限。

## 八、待思考问题与后续研究进展

### 问题 1：能否从单次调用扩展到多工具、多步骤规划？

**后续进展：部分解决。**[ToolLLM](https://openreview.net/forum?id=dHng2O0Jjr) 由 Yujia Qin 等提出，构建覆盖 **16,464 个真实 REST API、49 个类别**的 ToolBench，并用深度优先搜索决策树生成和探索多轮调用路径。它显著扩展了工具规模与多工具任务，但真实 API 可用性、评测器偏差和执行成本仍是限制。

### 问题 2：模型如何从执行失败中学习，而不是只看成功结果？

**后续进展：部分解决。** Shuofei Qiao、Honghao Gui、Chengfei Lv、Qianghuai Jia、Huajun Chen、Ningyu Zhang 在 [TRICE](https://aclanthology.org/2024.naacl-long.195/) 中引入两阶段执行反馈学习，目标是提高正确工具使用并减少不必要调用。该工作说明执行反馈能改善“何时与如何用工具”，但不意味着开放环境中的错误恢复已完全可靠。

### 问题 3：如何面对频繁变化的大规模 API 文档？

**后续进展：部分解决。** Shishir G. Patil、Tianjun Zhang、Xin Wang、Joseph E. Gonzalez 提出的 [Gorilla](https://papers.nips.cc/paper_files/paper/2024/hash/e4c61f578ff07830f5c37378dd3ecb0d-Abstract-Conference.html) 使用 Retriever Aware Training 与文档检索，论文报告其能适应测试时文档变化并减少 API 幻觉。这条路线把“记住 API”转成“检索当前文档后生成调用”，但检索错误、文档歧义与权限配置仍会传导到执行层。

### 问题 4：如何建立可运行、可比较的工具能力评测？

**后续进展：已有基准，但未终结。** Minghao Li 等在 [API-Bank](https://aclanthology.org/2023.emnlp-main.187/) 中构建包含 **73 个可运行 API 工具、314 段工具对话和 753 次 API 调用**的评测系统，并提供跨 **1,000 个领域、2,138 个 API**的训练集。它把规划、检索与调用纳入评测，但工具环境与现实世界仍有差距。

### 问题 5：安全、权限、成本与长程可靠性是否已经解决？

**截至 2026-11-11：尚无充分证据表明已解决。** 现有后续工作分别改善规划、检索、执行反馈和评测，但不能据此推出开放环境 Agent 已具备完全可靠执行。尤其是越权调用、提示注入、动态工具变化、不可逆操作确认、预算控制与长时任务状态恢复，仍需要系统级防护与独立评测。

## 九、我的分析判断

Toolformer 最重要的遗产不是某个具体分数，而是一个训练思想：**先让模型提出行动，再用环境或目标函数筛选行动是否有价值。** 这条思想后来在工具数据合成、执行反馈、搜索式规划和自我改进中反复出现。

但它的过滤信号只衡量“是否帮助预测后续文本”，不等价于“事实正确、任务完成、成本合理、安全合规”。面向生产系统，至少还需要可执行验证、权限隔离、错误类型建模、调用预算、审计日志与高风险动作确认。把 Toolformer 当作 Agent 的起点是准确的；把它当作生产级 Agent 方案则会高估论文覆盖范围。

## 十、适合公开发布的平台

- **知乎：** 适合长篇方法拆解、争议讨论与搜索沉淀，便于触达 AI 从业者和学生。
- **微信公众号：** 适合系列化运营和私域订阅，图文排版与后续课程、社群内容衔接方便。
- **CSDN：** 技术检索流量稳定，适合加入复现代码、工程坑点和 API 调用示例。
- **掘金：** 工程师读者集中，适合突出 Agent 系统设计、function calling 与生产实践。
- **Medium：** 英文技术内容分发成熟，适合将文章改写为国际读者版本。
- **Substack：** 适合持续更新论文通讯，建立邮件订阅与长期读者关系。
- **LinkedIn Articles：** 适合面向研究负责人、产品负责人和投资人呈现行业意义与能力边界。
- **Hugging Face Community：** 适合配套模型、数据集、Demo 或复现仓库，便于研究与开源社区讨论。

平台优势属于发布策略分析，不是论文结论。若面向教授与研究者，建议同步发布英文摘要、实验边界和引用信息；若面向投资人，应把“能力提升”与“生产可靠性”分开讨论，避免用 benchmark 分数替代商业可用性。
