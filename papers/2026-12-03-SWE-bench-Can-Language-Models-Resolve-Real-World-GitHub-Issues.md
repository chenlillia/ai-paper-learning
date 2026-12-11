# SWE-bench: Can Language Models Resolve Real-World GitHub Issues?

- **首次推送日期：** 2026-12-03
- **作者：** Carlos E. Jimenez; John Yang; Alexander Wettig; Shunyu Yao; Kexin Pei; Ofir Press; Karthik R. Narasimhan
- **会议/期刊：** ICLR 2024 Oral
- **发表年份：** 2024
- **ArXiv ID：** 2310.06770
- **唯一标识：** arxiv:2310.06770; doi:10.48550/arXiv.2310.06770; openreview:VTF8yNQM66
- **官方论文页：** https://arxiv.org/abs/2310.06770
- **原始飞书学习博客：** https://bytedance.larkoffice.com/docx/UZ82d3y3foawUOxuTPncp6yvnFe

---
# SWE-bench：从代码生成到真实软件工程智能体

> **今日推荐**：SWE-bench: Can Language Models Resolve Real-World GitHub Issues?  
> **一句话价值**：它把代码模型评测从“写一个函数”推进到“读懂真实仓库、定位问题、修改多处代码并通过回归测试”，由此成为软件工程智能体研究的重要起点。  
> **论文身份**：ICLR 2024 Oral；arXiv:2310.06770；OpenReview: VTF8yNQM66。  
> **核验日期**：2026-12-03。

## 论文与合法公开资源

- [官方项目页](https://www.swebench.com/SWE-bench/)
- [arXiv 论文页](https://arxiv.org/abs/2310.06770)
- [合法公开 PDF](https://arxiv.org/pdf/2310.06770)
- [ICLR / OpenReview 页面](https://openreview.net/forum?id=VTF8yNQM66)
- [官方代码仓库](https://github.com/SWE-bench/SWE-bench)

## 为什么今天仍值得读

很多代码模型评测回答的是“模型会不会写代码”，SWE-bench 则追问一个更接近生产环境的问题：**给模型一个真实 GitHub issue 和对应代码仓库，它能否自主找到应改位置、生成补丁，并让问题相关测试与既有回归测试全部通过？**

**原论文结论**：SWE-bench 从真实开源项目中构造仓库级任务。官方项目页记录，其初始版本包含 **2,294 个任务、来自 12 个热门 Python 仓库**；最初的检索增强生成基线只解决 **1.96%** 的任务。这说明，即使模型能完成函数级代码生成，面对代码定位、跨文件理解、依赖环境和可执行验证时仍会遭遇明显断层。[官方项目页](https://www.swebench.com/SWE-bench/)

**后续研究结论**：这个断层迅速催生了 SWE-agent、SWE-bench Verified、SWE-bench Multimodal、SWE-smith 等独立工作，研究重点也从“更强的补丁生成模型”扩展到智能体交互界面、评测集质量、多模态软件任务和规模化训练数据。

**分析判断**：SWE-bench 的里程碑意义不只是提供一张排行榜，而是重新定义了 coding agent 的最小闭环：**理解需求—浏览仓库—编辑代码—运行测试—依据反馈修正**。今天评估编码智能体，仍应先理解这套闭环及其局限。

## 作者与可核验的核心履历

论文作者为 Carlos E. Jimenez、John Yang、Alexander Wettig、Shunyu Yao、Kexin Pei、Ofir Press、Karthik R. Narasimhan。

- **Carlos E. Jimenez**：在个人主页中自述于 Princeton 完成博士，导师为 Karthik Narasimhan，研究方向包括 agentic AI、AI for software engineering 与 Human-AI interaction，并以 SWE-bench、SWE-agent 工作著称。[作者主页](https://closji.com/#/about/@closji/)
- **John Yang**：其公开发表列表覆盖 SWE-bench、SWE-agent、SWE-bench Multimodal、SWE-smith 等软件工程智能体研究，显示其持续推动该评测与训练生态。[作者主页](https://john-b-yang.github.io/)
- **Alexander Wettig**：个人主页显示其于 Princeton 完成博士，研究聚焦语言模型训练数据与方法，曾参与构建 SWE-bench、SWE-agent，并曾是 Cursor Composer 模型系列的核心贡献者。[作者主页](https://codecreator.github.io/)
- **Shunyu Yao**：个人主页标注其为 OpenAI researcher，研究 agents；代表作还包括 ReAct、Tree of Thoughts、SWE-agent、τ-bench 等。[作者主页](https://ysymyth.github.io/)
- **Kexin Pei**：University of Chicago 计算机科学系 Neubauer Family Assistant Professor，研究位于安全、软件工程与机器学习交叉地带，并与 Google DeepMind Learning for Code 团队合作。[院系主页](https://cs.uchicago.edu/people/kexin-pei/)
- **Ofir Press**：长期研究神经语言模型、推理与 benchmark 设计，其个人网站专门讨论如何构建好的语言模型基准。[作者主页](https://ofir.io/)
- **Karthik R. Narasimhan**：Princeton 计算机科学副教授、Princeton Language and Intelligence 副主任，研究可在复杂环境中交互和适应的自主智能体；其主页还记录了曾任 OpenAI research scientist 和 Sierra head of research。[作者主页](https://karthiknarasimhan.com/)

上述履历只采用作者本人或所属院系的公开页面；未从论文作者顺序推断贡献分工。

## 原论文究竟做了什么

### 1. 把评测单位从“函数”升级为“仓库中的真实问题”

每个任务由一个真实 GitHub issue、问题发生时的代码仓库，以及后来解决该问题的 pull request 构造而成。模型只获得 issue 文本和代码库，需要输出补丁，而不是填补预先指定位置的代码。

### 2. 用三阶段流水线构造任务

**原论文结论**：论文 Section 2.1 描述了三阶段流程：

1. **仓库选择与数据抓取**：从热门、维护较好且测试覆盖相对完善的 Python 仓库抓取 pull request；
2. **基于属性的过滤**：保留与 issue 关联、已经合并并包含测试相关修改的候选；
3. **执行与验证**：在 pull request 的基础提交上搭建可执行环境，验证补丁应用前后测试状态发生预期变化。

这套方法的关键不是“从 GitHub 抓很多数据”，而是把自然形成的软件协作记录转成**可执行、可判分、可复现**的研究任务。

### 3. 以测试状态变化定义成功

官方项目页说明：在没有应用解决方案时，问题相关测试失败；应用合并后的改动后，同一组测试通过，这些被称为 **Fail-to-Pass** 测试。后续规范还要求 **Pass-to-Pass** 测试保持通过，以防补丁破坏无关功能。[官方项目页](https://www.swebench.com/SWE-bench/)

**分析判断**：这比字符串相似度或参考答案匹配更接近工程目标，因为模型可以生成不同于原 pull request、但行为正确的补丁。不过，“测试通过”仍不等于“软件在所有场景都正确”，评测质量受测试覆盖范围直接约束。

### 4. 早期结果揭示能力断层

**原论文结论**：初始 RAG 基线的解决率为 **1.96%**。这并不等于当时语言模型“不会编程”，而是说明真实仓库任务还要求模型完成检索、长上下文理解、跨文件编辑、环境操作和执行反馈闭环。[官方项目页](https://www.swebench.com/SWE-bench/)

## 行业价值、实际影响与影响边界

### 行业价值

1. **形成 coding agent 的共同测量语言**：模型公司、开源社区与学术团队可以在同类真实任务上比较系统，而不只比较短代码题。
2. **把系统设计纳入能力评估**：同一个基础模型，在检索、工具、提示、轨迹控制和重试机制不同的 scaffold 中，结果可能显著不同。OpenAI 在 Verified 分析中也强调，模型外部系统会改变最终能力表现。[OpenAI 官方分析](https://openai.com/index/introducing-swe-bench-verified/)
3. **推动训练与产品闭环**：任务天然对应 issue、仓库、补丁和测试，便于用于训练数据生成、智能体迭代和错误分类。
4. **连接能力评估与安全评估**：OpenAI 将自主完成软件工程任务作为其模型自主性风险评估的一部分，但同时明确指出 SWE-bench 只覆盖其中较窄的分布，必须由其他评测补充。[OpenAI 官方分析](https://openai.com/index/introducing-swe-bench-verified/)

### 实际影响

**后续研究结论**：官方项目页记录，SWE-agent 将 SWE-bench 上的结果提升到 **12.47%**，显示 agent-computer interface 与交互式执行反馈能显著优于原始 RAG 基线。[SWE-bench 官方页](https://www.swebench.com/SWE-bench/)

SWE-bench 随后形成了一系列独立论文与资源：更可靠的人工核验子集、更重视视觉信息的软件任务、规模化训练任务生成，以及更简化的 agent scaffold。它的影响因此不限于一篇 benchmark 论文，而是形成了研究基础设施。

### 影响边界

- **静态公开数据的污染风险**：任务来自公开 GitHub 仓库，互联网预训练模型可能见过 issue、代码或补丁。OpenAI 明确将此列为静态评测的固有限制。
- **测试判分不等于完整正确性**：测试可能过窄、过于贴合原补丁，或没有覆盖所有合理解决方案。
- **环境可复现性会污染能力测量**：依赖、构建工具、浏览器或系统环境漂移，可能让正确补丁被判失败。
- **Python 与开源仓库分布有限**：原始版本主要覆盖热门 Python 项目，不能直接代表其他语言、企业私有代码库或复杂组织协作。
- **排行榜分数不是生产力指标**：评测没有完整覆盖需求澄清、代码评审、上线风险、长期维护、团队沟通与责任边界。
- **模型与 scaffold 难以解耦**：最终得分同时反映基础模型、工具接口、搜索策略、上下文管理和重试预算，不宜把系统得分简单归因于模型本身。

## 建议重点阅读的章节或板块

1. **摘要与引言**：理解论文为什么认为传统代码生成评测不足，以及它如何定义仓库级问题解决。
2. **Section 2.1 Benchmark Construction**：重点看三阶段数据构造流水线，以及真实 GitHub 数据如何被过滤成可执行任务。
3. **评测协议相关部分**：弄清 Fail-to-Pass 与 Pass-to-Pass 的角色、执行环境和“resolved”的严格定义。
4. **基线设计**：比较检索、上下文选择、直接补丁生成与微调设置；关注失败来自模型本身还是上下文与系统设计。
5. **实验与错误分析**：不要只读总分，要看仓库差异、任务长度、检索瓶颈和补丁生成失败类型。
6. **限制与伦理讨论**：结合后来的 Verified 工作反读原 benchmark，理解评测数据质量为什么会改变能力结论。

## 可以学到的核心方法与优势

### 方法一：从真实过程提取“自然监督”

issue 给出需求，pull request 给出人类解决方案，测试给出可执行验收信号。这个结构可推广到其他 agent 评测：寻找真实工作流中自然存在的“任务—行动—结果—验收”链条。

### 方法二：把 benchmark 设计成可执行系统

高质量评测不是一份静态问答表，而是数据、环境、依赖、测试和判分器共同组成的系统。任何一层不稳定，都会让最终分数失真。

### 方法三：用前后状态差构造因果性更强的判分信号

补丁前失败、补丁后通过，比“生成文本与参考答案相似”更接近任务是否被解决。这类状态转换也适合数据分析、运维、网页操作等智能体任务。

### 方法四：把检索与行动纳入能力定义

仓库级任务要求模型自己找到应修改的位置。SWE-bench 的优势在于不把“关键文件已知”当成默认条件，从而暴露检索和行动规划的真实难点。

## 原论文暴露的待思考问题

1. 如何判断 issue 描述是否足以唯一确定正确行为？
2. 如何确保测试不会拒绝与原补丁不同但同样正确的实现？
3. 如何把环境安装失败与模型能力失败分开？
4. 如何降低公开数据污染，让高分更能代表泛化？
5. 如何区分基础模型能力与 agent scaffold 的贡献？
6. 如何覆盖视觉信息、非 Python 语言、私有仓库和跨团队协作？
7. 如何把“通过测试”连接到真实生产力、维护成本与安全风险？

## 后续研究解决到了哪一步

### SWE-agent：部分解决“模型如何有效操作仓库”

**后续研究结论**：SWE-agent 研究 agent-computer interface，让模型通过工具浏览、编辑和执行代码。SWE-bench 官方页记录其在原 benchmark 上达到 **12.47%**。当前官方文档说明，原 SWE-agent 已进入维护模式，并推荐结构更简单、性能相当的 mini-swe-agent。[SWE-agent 官方文档](https://swe-agent.com/latest/)

**解决状态**：部分解决。它证明交互界面与执行反馈很重要，但没有消除 benchmark 污染、测试公平性和真实生产力外推问题。

**相关作者**：John Yang、Carlos E. Jimenez、Alexander Wettig、Kilian Lieret、Shunyu Yao、Karthik Narasimhan、Ofir Press。[论文页](https://arxiv.org/abs/2405.15793)

### SWE-bench Verified：较直接地改善任务质量与环境可靠性

**后续研究结论**：OpenAI 与 SWE-bench 作者合作，组织 **93 名有 Python 经验的软件开发者**，人工标注 **1,699 个随机样本**；每个样本由 **3 名标注者**评估。分析中，**38.3%** 的样本被标记为问题描述不充分，**61.1%** 被标记为测试可能不公平，最终 **68.3%** 的样本因描述、测试或其他问题被过滤，形成 **500 个样本**的 Verified 子集。OpenAI 还报告 GPT-4o 在 Verified 上解决 **33.2%** 的样本。[OpenAI 官方说明](https://openai.com/index/introducing-swe-bench-verified/)

**解决状态**：对“描述不清、测试过窄、环境不稳”有实质改进；但它仍是公开、静态、有限分布的数据集，污染与覆盖边界没有被完全解决。

**相关作者**：OpenAI 文中列出 Neil Chowdhury、James Aung、Chan Jun Shern、Oliver Jaffe、Dane Sherburn、Giulio Starace 等，并明确感谢原 SWE-bench 作者共同开发改进版本。[OpenAI 官方说明](https://openai.com/index/introducing-swe-bench-verified/)

### SWE-bench Multimodal：扩展到带视觉信息的软件任务

**后续研究结论**：该独立论文引入包含截图、界面缺陷、设计稿、线框图、图示与视觉错误信息的任务。官方页记载，初始发布包含 **517 个**带视觉元素的问题；2026 年发布的 v2 保留 **480 个**可复现任务，并移除已知 flaky 或不可判分测试，重建环境以处理依赖与浏览器漂移。[官方项目页](https://www.swebench.com/multimodal/)

**解决状态**：部分解决原始 benchmark 对视觉软件域覆盖不足的问题；尚不能代表全部前端、移动端或设计协作场景。

**相关作者**：John Yang、Carlos E. Jimenez、Alex L. Zhang、Kilian Lieret、Joyce Yang、Xindi Wu、Ori Press、Niklas Muennighoff、Gabriel Synnaeve、Karthik Narasimhan、Diyi Yang、Sida I. Wang、Ofir Press。[论文页](https://arxiv.org/abs/2410.03859)

### SWE-smith：扩展训练数据规模

**后续研究结论**：SWE-smith 提供从 GitHub 仓库生成软件工程任务的流水线。官方项目页报告已生成 **超过 50,000 个任务、覆盖 128 个热门 GitHub 仓库**，并训练 SWE-agent-LM-32B，在 SWE-bench Verified 上达到 **40% pass@1**。[官方项目页](https://swesmith.com/)

**解决状态**：在“软件工程智能体训练数据稀缺”上前进明显，但合成任务与真实需求的分布差异、生成任务质量、跨语言覆盖和数据污染仍需持续审计。

**相关作者**：John Yang、Kilian Lieret、Carlos E. Jimenez、Alexander Wettig、Kabir Khandpur、Yanzhe Zhang、Binyuan Hui、Ofir Press、Ludwig Schmidt、Diyi Yang。[论文页](https://arxiv.org/abs/2504.21798)

### 截至核验日仍缺乏充分证据的问题

截至 2026-12-03，基于本次查阅的一手材料，尚无充分证据证明以下问题已经被完全解决：

- 静态公开 benchmark 的训练数据污染；
- 测试通过与真实软件质量、长期可维护性之间的稳定映射；
- 基础模型、工具链和 scaffold 对最终成绩的可识别贡献；
- 从开源 Python 仓库到企业私有、多语言、多人协作软件工程的可靠外推；
- benchmark 高分与真实开发者净生产力、上线风险下降之间的因果关系。

## 给不同读者的阅读任务

**AI 从业者**：复现一个任务的完整轨迹，记录检索、编辑、测试和修复循环各自消耗的上下文与时间；不要只比较模型输出补丁。

**教授与研究者**：重点审视任务有效性、环境稳定性、污染控制和置信区间；把 benchmark 当成测量仪器，而不是不可质疑的标准答案。

**投资人与产业观察者**：区分“榜单得分”“产品可用性”和“组织级价值”。重点询问任务分布、人工接管率、失败成本、数据权限、审计性和单位成功任务成本。

## 适合公开发布的平台及优势

- **知乎专栏**：适合发布中文长文、方法拆解和争议讨论。优势是便于用问答语境解释 benchmark 分数为何不能直接等同于生产力，适合触达 AI 从业者与跨专业读者。[知乎](https://www.zhihu.com/)
- **机器之心**：适合面向中文 AI 研究与产业读者的论文解读。优势是受众集中，便于突出论文脉络、后续研究和产业影响。[机器之心](https://www.jiqizhixin.com/)
- **个人博客或 GitHub Pages**：适合保存可持续更新的“活文档”，可直接嵌入代码、复现实验与版本变更；作者对结构和链接有更完整控制。[GitHub Pages](https://pages.github.com/)
- **arXiv**：若内容进一步发展为包含原创实验、严格方法与可复现证据的研究稿件，可考虑作为预印本公开分享。优势是研究传播与版本留档，但 arXiv 的提交审核不等同于同行评审，不适合把普通学习笔记包装成学术论文。[arXiv About](https://info.arxiv.org/about/index.html)
- **LinkedIn**：适合发布面向国际产业读者的短版观点与英文摘要。优势是能把技术结论与产品、团队和行业判断连接起来；完整证据链仍建议链接回长文。[LinkedIn](https://www.linkedin.com/)

**发布建议（分析判断）**：中文完整版优先放个人博客或知乎，机器之心适合编辑化传播；LinkedIn 发布一页英文摘要；只有加入原创研究贡献后，才考虑 arXiv。不要把同一篇长文原样搬运到所有平台，应根据受众调整开头、术语密度和证据深度。

## 最后总结

**原论文结论**：SWE-bench 证明，真实仓库级问题解决远比函数级代码生成困难，并提供了可执行评测框架。

**后续研究结论**：SWE-agent 改进交互方式，Verified 改进任务质量，Multimodal 扩展任务模态，SWE-smith 扩展训练数据；这些进展解决了原工作暴露的部分问题，但都没有消除静态公开 benchmark 的根本边界。

**分析判断**：读这篇论文最值得带走的，不是某个已经过时的排行榜数字，而是一套评估智能体的思维方式：先定义真实闭环，再构造可执行环境；先确认测量有效，再讨论模型进步；永远把“通过 benchmark”与“创造真实价值”分开验证。
