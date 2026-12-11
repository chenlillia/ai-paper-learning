# Chain-of-Thought Prompting Elicits Reasoning in Large Language Models

- **首次推送日期：** 2026-11-07
- **作者：** Jason Wei；Xuezhi Wang；Dale Schuurmans；Maarten Bosma；Brian Ichter；Fei Xia；Ed H. Chi；Quoc V. Le；Denny Zhou
- **会议/期刊：** NeurIPS 2022 Main Conference Track
- **发表年份：** 2022
- **ArXiv ID：** 2201.11903
- **唯一标识：** arXiv:2201.11903；arXiv DOI:10.48550/arXiv.2201.11903；NeurIPS DOI:10.52202/068431-1800；NeurIPS hash:9d5609613524ecf4f15af0f7b31abca4
- **官方论文页：** https://proceedings.neurips.cc/paper_files/paper/2022/hash/9d5609613524ecf4f15af0f7b31abca4-Abstract-Conference.html
- **原始飞书学习博客：** https://bytedance.larkoffice.com/docx/Jv47dKdcKok1pjxJzNZcs4iFnle

---
<title>从直接作答到先想后答：重读 Chain-of-Thought Prompting</title>

# 从“直接作答”到“先想后答”：重读 Chain-of-Thought Prompting

> **今日主推：** Jason Wei 等人的《Chain-of-Thought Prompting Elicits Reasoning in Large Language Models》。这篇 NeurIPS 2022 论文用一个极简改变——在示例中加入自然语言中间推理步骤——打开了大语言模型“测试时推理”的研究主线。它值得读，不仅因为方法经典，更因为今天关于推理模型、验证器、测试时计算与智能体规划的许多讨论，都能从这里找到清晰的起点。

## 一、论文信息与合法公开入口

- **论文标题：** Chain-of-Thought Prompting Elicits Reasoning in Large Language Models
- **作者：** Jason Wei、Xuezhi Wang、Dale Schuurmans、Maarten Bosma、Brian Ichter、Fei Xia、Ed H. Chi、Quoc V. Le、Denny Zhou
- **发表：** NeurIPS 2022 Main Conference Track
- **唯一标识：** arXiv:2201.11903；NeurIPS DOI: 10.52202/068431-1800
- **官方论文页：**[NeurIPS Proceedings](https://proceedings.neurips.cc/paper_files/paper/2022/hash/9d5609613524ecf4f15af0f7b31abca4-Abstract-Conference.html)
- **合法公开 PDF：**[NeurIPS 官方 PDF](https://proceedings.neurips.cc/paper_files/paper/2022/file/9d5609613524ecf4f15af0f7b31abca4-Paper-Conference.pdf)
- **预印本页面：**[arXiv:2201.11903](https://arxiv.org/abs/2201.11903)

## 二、为什么今天仍值得读

**推荐理由。** 这篇论文把“让模型输出中间步骤”从零散技巧提升为可复现实验范式：标准 few-shot 示例只有“输入—答案”，CoT 示例则变为“输入—推理过程—答案”。它没有修改模型参数，也没有增加专用模块，却显著改善了算术、常识与符号推理任务。

更重要的是，它改变了研究问题：模型能力不再只由训练后权重决定，**提示结构、解码过程与推理时计算也会决定可观察能力**。这一视角后来延伸到 Self-Consistency、Least-to-Most、工具辅助验证以及推理模型。

但应准确理解它的边界：CoT 首先是一种**行为诱导与可见输出格式**，并不自动证明模型内部进行了忠实、可靠、可泛化的人类式推理。

## 三、作者与可核验履历

论文共有九位作者。这里重点介绍两位直接推动该研究线的作者，其他作者身份以论文署名为准，不额外推断未经本次核验的现职。

- **Jason Wei：** 其[个人主页](https://www.jasonwei.net/)当前写明，他在 Meta Superintelligence Labs 工作；此前曾在 OpenAI 从事推理与智能体研究，在此之前是 Google Brain 研究科学家。主页将 chain-of-thought、instruction tuning 与大模型涌现能力列为其代表性工作方向。
- **Denny Zhou：** 其[个人主页](https://dennyzhou.github.io/)写明，他是 Google DeepMind 研究科学家，并创立了 Google Brain／DeepMind 的 Reasoning Team；其公开研究与演讲长期聚焦让语言模型通过推理获得更强泛化能力。

**履历说明：** 上述现职与经历均来自作者个人主页在执行当日可见内容；没有用二手媒体补写职位变化。

## 四、原论文到底做了什么

### 4.1 核心方法

**原论文结论：** 在 few-shot prompt 的示例答案中加入一段自然语言推理链，再让模型对新问题先生成推理链、最后给出答案，可以显著提升大模型在复杂推理任务上的表现。

形式上，标准提示是：

- 输入 → 输出

CoT 提示则是：

- 输入 → 中间推理步骤 → 输出

这种方法的价值在于低门槛：不改模型、不需要额外训练，只改变上下文中的示例表达。

### 4.2 实验覆盖

论文主要检验三类任务：

- **算术推理：** 多步数学文字题；
- **常识推理：** 需要组合背景知识或隐含关系；
- **符号推理：** 按规则执行多个离散步骤。

**原论文结论：** CoT 的收益具有明显规模效应，较大的语言模型更容易从中间步骤中获益；小模型并不会因为输出更长就自然获得同等提升。论文还报告，使用少量 CoT 示例的 PaLM 540B 在 GSM8K 上达到当时领先水平。

### 4.3 真正重要的实验设计

这篇论文最值得学习的不是一句“Let's think step by step”，而是它的实验拆解方式：

1. 同一模型、同一任务下比较标准提示与 CoT 提示；
2. 跨模型规模观察能力何时出现；
3. 跨任务类别检验是否只是数学数据集上的偶然现象；
4. 检查推理链长度、示例质量与答案格式等因素。

这使论文的主张被限定为“特定提示能诱导出更好的任务表现”，而不是泛化成“模型已经拥有可靠的通用推理”。

## 五、行业价值、实际影响与影响边界

### 5.1 行业价值

**分析判断：** CoT 最大的产业价值，是把“推理过程”变成可设计的推理时接口。团队无需重新训练底座模型，就能用任务分解、步骤约束和答案格式提高复杂任务的成功率。这直接影响了：

- 数学、代码、知识问答等复杂任务的提示设计；
- 多路径采样与答案聚合；
- 检索、计算器、代码执行器等外部工具接入；
- 智能体中的计划、执行、校验与重试流程；
- 测试时计算预算的产品化配置。

### 5.2 实际影响

后续研究没有停留在“写出一条推理链”，而是沿着三条路径扩展：

- **降低提示成本：** Zero-shot-CoT 用通用指令诱导分步思考；
- **提高答案稳定性：** Self-Consistency 对多条推理路径进行采样，再按答案一致性聚合；
- **增强复杂任务泛化：** Least-to-Most 先分解问题，再顺序求解子问题。

### 5.3 影响边界

CoT 不等于事实正确，也不等于推理忠实。它可能产生流畅但错误的中间步骤；多个错误路径也可能收敛到同一错误答案；在知识密集型任务中，缺少外部证据时仍会幻觉；输出更长还会增加延迟与成本。

因此，在高风险场景中，CoT 不能替代检索证据、程序化校验、人工审核与可追溯记录。公开展示完整推理文本还可能泄露敏感上下文或带来安全风险，产品上通常更适合输出简明依据与可核验证据，而非把冗长生成轨迹当作可信解释。

## 六、建议重点阅读的章节

- **Abstract 与 Introduction：** 看作者如何定义问题，以及为什么“只增大模型”仍不足以解决复杂推理。
- **Chain-of-Thought Prompting：** 理解标准 prompting 与 CoT prompting 的最小差异。
- **Arithmetic Reasoning：** 重点看 GSM8K 等任务上的规模效应与对照实验。
- **Commonsense Reasoning 与 Symbolic Reasoning：** 判断方法是否跨任务成立，以及不同任务上的收益差异。
- **Ablation 与 Discussion：** 关注示例质量、推理链结构、模型规模和失败案例，而不是只看最好成绩。
- **Appendix：** 对照真实 prompt 模板，理解复现实验时容易被忽略的答案格式与示例选择。

## 七、读者可以学到的核心方法与优势

1. **把复杂输出拆成可观察的中间过程。** 即使不展示给最终用户，中间表示也能用于调试、验证与路由。
2. **先用推理时干预验证价值，再决定是否训练。** Prompting 是成本较低的研究探针，可快速判断某类中间步骤是否有效。
3. **用同成本基线评估。** 更长输出、多次采样会消耗更多计算，比较时必须把推理预算纳入。
4. **跨模型规模做判断。** 某方法可能只在足够大的模型上成立，不能把单一模型结果直接外推。
5. **将准确率与可解释性分开。** 中间文本提升任务表现，不代表它忠实反映了模型内部因果过程。

## 八、现存待思考问题，以及后续研究解决到哪一步

### 问题一：必须人工编写 CoT 示例吗？

**后续研究结论：部分解决。** Kojima 等人在 [Large Language Models are Zero-Shot Reasoners](https://papers.nips.cc/paper_files/paper/2022/hash/8bb0d291acd4acf06ef112099c16f326-Abstract-Conference.html) 中提出 Zero-shot-CoT，通过通用的分步思考提示，在不提供任务专属推理示例的情况下诱导多步推理。

**仍未完全解决：** 通用提示对模型、语言、任务与答案格式敏感；免去人工示例不等于获得稳定推理。

### 问题二：单条推理链不稳定怎么办？

**后续研究结论：部分解决。** Xuezhi Wang、Jason Wei、Denny Zhou 等人的 [Self-Consistency](https://arxiv.org/abs/2203.11171) 通过采样多条不同推理路径，并选择最一致的答案，显著提高多类推理基准表现。它不依赖额外微调或专用验证器。

**仍未完全解决：** 多数投票会增加推理成本；当模型系统性偏误或多数路径共享同一错误时，一致性不代表正确性。

### 问题三：复杂问题能否直接泛化到更难组合？

**后续研究结论：部分解决。** Denny Zhou 等人的 [Least-to-Most Prompting](https://arxiv.org/abs/2205.10625) 先把难题分解成更简单的子问题，再利用前序答案逐步求解，为“易到难”的组合泛化提供了路径。

**仍未完全解决：** 分解本身可能错误，错误会沿依赖链传播；开放环境中的子任务边界也未必清晰。

### 问题四：模型能否在没有外部反馈时可靠自纠？

**后续研究结论：尚未解决。** Jie Huang、Xinyun Chen、Denny Zhou 等人在 [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798) 中区分了“内生自纠”与借助外部反馈的修正。其结果显示，在没有可靠外部反馈时，模型的自我修订常常不能改善，甚至可能降低表现。

后续可行路径是引入**可验证反馈**：例如搜索证据、代码执行、规则检查器、形式化验证器或人工反馈。ICLR 2024 论文 [CRITIC](https://proceedings.iclr.cc/paper_files/paper/2024/hash/fef126561bbf9d4467dbb8d27334b8fe-Abstract-Conference.html) 展示了工具交互式批评与修正的方向。

### 问题五：可见 CoT 是否忠实解释模型决策？

**截至执行当日：没有充分证据表明已普遍解决。** 任务准确率、推理文本合理性与内部因果忠实性是三个不同目标。现有工作能改善答案或发现部分错误，但不能据此断言自然语言推理链就是模型真实、完整的内部推理过程。

## 九、实践建议：如何在项目中正确使用 CoT 思想

- 低风险探索任务：可先用结构化分步提示，观察错误类型；
- 有客观答案的任务：结合多路径采样、答案聚合和程序校验；
- 知识密集任务：先检索来源，再要求基于证据回答；
- 高风险决策：保留来源、工具调用和审核记录，不以流畅推理文本替代证据；
- 成本敏感场景：对简单问题直接回答，仅在难题上动态增加推理预算；
- 对外产品：展示可核验的简明依据，不把完整生成轨迹包装成“透明思考”。

## 十、适合公开发布的平台与优势

- **知乎专栏：** 适合面向中文 AI 从业者、研究者与技术管理者展开长文讨论。其专栏形态利于沉淀系列内容、连接问答话题并获得专业读者反馈。入口：[知乎](https://www.zhihu.com/)。
- **CSDN 博客：** 适合加入 prompt 模板、复现实验、代码和工程实践，便于触达开发者与搜索型技术读者；官方社区帮助说明支持文章、资源、问答与视频等内容形态。入口：[CSDN 创作中心](https://mp.csdn.net/)。
- **Hugging Face：** 适合将论文解读与模型、数据集、Demo 或复现仓库绑定，便于国际开源社区继续实验和讨论。入口：[Hugging Face Papers](https://huggingface.co/papers)。
- **Medium：** 适合发布英文版或中英双语版，触达国际工程师、研究者、产品经理和科技投资读者；其 publication 机制便于进入垂直主题受众。官方帮助：[Writing and publishing your first story](https://help.medium.com/hc/en-us/articles/225168768-Writing-and-publishing-your-first-story)。
- **个人站点或 GitHub Pages：** 适合长期维护版本、引用、代码和勘误，掌握内容归档与外链结构；不足是冷启动分发较弱，宜与社区平台同步发布。

如果目标读者偏教授与研究人员，建议优先“个人学术主页／实验室博客 + Hugging Face”；偏 AI 从业者，优先“CSDN + 知乎”；偏投资人与跨行业决策者，可发布一版减少技术细节、强调能力边界与产业含义的 Medium／知乎版本。

## 结语

**分析判断：** CoT 论文真正留下的遗产，不是某一句提示词，而是一个研究范式：把模型的解题过程变成可以设计、采样、比较、验证和分配计算预算的对象。它让行业看到，模型训练结束并不意味着能力形态已经固定；但它也提醒我们，能写出“像推理”的文字，与拥有可靠、忠实、可验证的推理能力之间，仍隔着验证和证据。

阅读这篇论文时，最有价值的问题不是“CoT 还有效吗”，而是：**在你的任务里，哪一种中间过程能被外部检查，哪一种反馈真的能提高正确率，以及增加的推理成本是否值得。**
