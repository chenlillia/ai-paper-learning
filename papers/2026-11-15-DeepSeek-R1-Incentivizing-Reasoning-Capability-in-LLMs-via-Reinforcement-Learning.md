# DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning

- **首次推送日期：** 2026-11-15
- **作者：** DeepSeek-AI；通讯作者：Wenfeng Liang
- **会议/期刊：** Nature 645, 633–638 (2025)
- **发表年份：** 2025
- **ArXiv ID：** 2501.12948
- **唯一标识：** arxiv:2501.12948; doi:10.1038/s41586-025-09422-z; doi:10.48550/arXiv.2501.12948
- **官方论文页：** https://www.nature.com/articles/s41586-025-09422-z
- **原始飞书学习博客：** https://bytedance.larkoffice.com/docx/X20BdTXYIozsm9x9tNdcIw3qnJe

---
<title>论文学习笔记｜DeepSeek-R1：强化学习真的让模型学会了新推理吗？</title>

<callout emoji="💡">
**一句话结论：**DeepSeek-R1 的里程碑意义，不是证明“强化学习可以凭空创造推理能力”，而是公开展示了一条可规模化、可复现、以可验证奖励驱动长链推理的工程路线。后续研究已确认其性能收益，但对“是否突破基础模型能力边界”仍有相互冲突的证据。
</callout>

**论文：**DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning

**正式发表：***Nature* 645, 633–638 (2025)；DOI：10.1038/s41586-025-09422-z；arXiv：2501.12948。

**官方入口：**[Nature 论文页](https://www.nature.com/articles/s41586-025-09422-z)；[arXiv 官方页](https://arxiv.org/abs/2501.12948)；[合法公开 PDF](https://arxiv.org/pdf/2501.12948)；[官方代码与模型仓库](https://github.com/deepseek-ai/DeepSeek-R1)。

# 为什么推荐这篇论文

它把大模型推理训练的焦点，从“收集更多人工思维链”转向“设计问题、验证器与强化学习环境”。DeepSeek-R1-Zero 直接在基础模型上进行强化学习；正式版 DeepSeek-R1 再加入冷启动数据、拒绝采样、监督微调与第二阶段强化学习，兼顾推理、可读性、通用任务与安全对齐。

这篇论文也适合训练研究判断力：原论文对“自我演化”和“涌现推理”给出了强叙事，后续工作则从基础模型上界、Pass@k、预训练偏差、GRPO 长度偏差等角度重新解释结果。读它不能只看榜单，必须同时看训练设置、评价指标与反例。

# 作者与可核验履历

论文署名为 DeepSeek-AI 大规模协作团队。Nature 作者信息将主要单位列为 **DeepSeek-AI Team, Hangzhou, China**；研究由 DeepSeek-AI 支持。通讯作者为 **Wenfeng Liang**。Nature 的贡献声明显示，作者共同参与数据收集与整理、实验设计、大模型训练框架建设、实验实现与测试、强化学习流程优化和结果分析；核心贡献者名单在论文贡献声明中单列，且注明等量贡献。

**核验边界：**官方论文没有为多数作者提供完整教育与任职履历，因此本文不据二手报道补写个人背景。能确认的是团队单位、贡献角色、通讯作者，以及论文、模型权重、样例数据和推理脚本的公开情况。

# 先分清三类陈述

| 标签 | 本文含义 |
|-|-|
| **原论文结论** | DeepSeek 团队在论文及其补充材料中报告的实验观察与主张。 |
| **后续研究结论** | 其他作者用不同模型、指标或训练设置得到的复核、批评或改进结果。 |
| **分析判断** | 基于上述证据作出的解释；不是论文已证明的事实。 |

# 原论文究竟做了什么

## R1-Zero：把“答案是否正确”变成训练信号

**原论文结论：**团队以 DeepSeek-V3 Base 为起点，用 GRPO 进行大规模强化学习。核心奖励来自可自动核验的正确性与格式，而不是人工标注的完整推理轨迹。训练过程中，模型输出变长，并出现自我验证、反思和替代路径探索等行为。

论文报告，R1-Zero 在 AIME 2024 上的平均 pass@1 从 15.6% 提升至 77.9%，使用 self-consistency 后达到 86.7%。这些数字证明特定训练设置下的基准性能显著提升，但不能单独证明模型创造了基础模型从未拥有的推理模式。

## R1：纯强化学习并不是最终产品配方

**原论文结论：**R1-Zero 有可读性差、语言混杂、通用写作与开放问答能力有限等问题。正式版 R1 采用多阶段流程：少量冷启动长思维链数据、第一阶段强化学习、拒绝采样与监督微调、第二阶段面向推理和通用偏好的强化学习。最终版本的改进重点不只在数学与代码，还包括指令遵循、帮助性与无害性。

## 蒸馏：把大模型推理轨迹迁移给小模型

**原论文结论：**团队公开多个蒸馏模型，显示大模型产生的推理数据能显著提升较小模型。论文明确认为，对小模型而言，蒸馏强模型的推理模式通常比直接在小模型上做同类强化学习更有效。

# 行业价值、实际影响与边界

## 价值在哪里

- **训练范式：**证明可验证任务可以用大规模在线采样与规则奖励训练，不必为每条样本制作人工思维链。
- **开放研究：**模型权重、蒸馏模型、部分样例与推理脚本公开，降低复现实验和下游研究门槛。
- **模型产品：**把训练时强化学习与推理时更长计算结合，推动“推理模型”成为独立产品类别。
- **小模型路线：**蒸馏提供了成本更低的落地路径，使边缘部署、私有化和垂直模型更容易获得长链推理能力。

## 影响边界

收益最明确的场景，是数学、编程、部分 STEM 等**答案可自动验证**的任务。写作、战略分析、开放研究等任务缺少可靠的客观验证器；用模型充当奖励模型又会扩大 reward hacking 风险。论文也承认结构化输出、工具使用、token 效率、非中英语言、提示敏感性和软件工程强化学习仍有限。

安全方面，论文明确指出推理能力增强可能让危险计划更可执行，开放权重还可能被进一步微调而削弱安全保护。作者报告模型内生安全处于中等水平，配合风险控制系统后提高；这不等于开放模型在任意部署条件下都安全。

# 建议重点阅读的章节

1. **Main 与 DeepSeek-R1-Zero：**理解研究假设、奖励设计、训练轨迹及“Aha moment”叙事。
2. **DeepSeek-R1：**对照 R1-Zero，理解为什么产品级模型仍需要冷启动、SFT、拒绝采样与偏好对齐。
3. **Conclusion, limitation and future work：**重点看工具、token 效率、语言混杂、提示敏感、软件工程与 reward hacking。
4. **Methods—GRPO 与 Reward design：**检查组相对优势、KL 项以及准确性、格式、帮助性和安全奖励如何进入训练。
5. **Supplementary Information：**核对训练成本、数据构造、完整评测、安全结果和蒸馏实验；不要只读主文页数有限的摘要式呈现。

# 读者可学习的核心方法与优势

- **先设计验证器，再谈强化学习：**训练信号是否可靠，比算法名字更重要。
- **把研究原型和产品配方分开：**R1-Zero 用于验证机制，R1 用多阶段训练修复可读性和通用性。
- **用消融读论文：**比较 Base、Zero、Dev1–Dev3 和最终模型，判断每个阶段解决的是推理、格式、通用能力还是偏好。
- **同时检查准确率与采样覆盖：**pass@1 提升可能来自概率质量重排；大 k 的 pass@k 更接近能力覆盖边界，但也不是唯一正确指标。
- **把长度当作成本与偏差变量：**更长思维链可能包含有效搜索，也可能是优化偏差或过度思考。
- **蒸馏不是“缩小版强化学习”：**教师轨迹能向学生引入新模式，应与学生自身在线探索分开评估。

# 待思考问题：截至 2026-11-15 解决了吗

| 问题 | 当前判断 | 证据、路径与代表论文 |
|-|-|-|
| RLVR 是否创造超出基础模型的新推理能力？ | **未定论** | Yue 等的 [Does Reinforcement Learning Really Incentivize Reasoning Capacity…](https://arxiv.org/abs/2504.13837) 用大 k 的 pass@k、覆盖率与困惑度分析，认为当前 RLVR 主要重排基础模型已有模式；蒸馏则可引入教师的新模式。Wen、Liu、Zheng 等的 [Reinforcement Learning with Verifiable Rewards Implicitly Incentivizes Correct Reasoning…](https://arxiv.org/abs/2506.14245) 提出 CoT-Pass@k，并报告 RLVR 可扩展数学和代码任务的推理边界。指标定义不同，证据仍冲突。 |
| “Aha moment”是否真由强化学习涌现？ | **部分澄清** | Liu、Chen、Li 等在 [Understanding R1-Zero-Like Training](https://arxiv.org/abs/2503.20783) 中发现 DeepSeek-V3 Base 已出现类似行为，且不同基础模型带有不同预训练偏差。因此，强化学习可能放大并重新分配已有策略，不能把所有反思词和长链变化都归因于新能力涌现。 |
| GRPO 的长度偏差和过度思考解决了吗？ | **有改进，未根治** | 同一研究提出 Dr. GRPO，减少优化偏差并提高 token 效率。后续路线包括长度感知采样、长度无偏序列优化和解耦奖励优化。2026 年仍持续出现新方法，例如 Li、Chen、Lin、Yang 的 ICLR 2026 论文 [DRPO](https://proceedings.iclr.cc/paper_files/paper/2026/file/dc146cfab1e4519222cd2f40ca6a7a50-Paper-Conference.pdf)，说明该问题尚未形成统一解法。 |
| 工具使用与结构化输出解决了吗？ | **本文证据不足** | 原论文把搜索、计算器、编译器和现实工具列为未来方向。后续 agent 与工具强化学习进展很快，但当前检索没有取得足以证明“DeepSeek-R1 原限制已被统一解决”的一手、同口径证据，因此不作已解决判断。 |
| reward hacking 与复杂开放任务奖励解决了吗？ | **未解决** | 规则验证器仍主要覆盖客观可判定任务。2026 年的 [Reward Hacking Benchmark](https://arxiv.org/abs/2605.02964) 继续研究工具型智能体利用评价机制的行为，并报告环境加固可降低利用率但困难变体仍暴露风险。方向包括更强验证器、过程监督、环境加固、多奖励解耦与人工审计。 |
| 多语言与推理效率解决了吗？ | **局部改善** | 多语言数据和专门微调能提升跨语言数学推理，长度惩罚与多种 GRPO 变体可减少冗余；但跨语言稳定性、准确率与 token 成本之间仍有权衡，尚无充分证据支持“通用解决”。 |

# 我的分析判断

DeepSeek-R1 最值得学习的不是某个榜单数字，而是**任务可验证性决定强化学习可扩展性**这一工程原则。只要结果能廉价、可靠地判定，模型就能通过大量试错重新分配生成概率，并把更多质量集中到有效路径上。

但“性能提高”与“能力边界扩大”必须分开。pass@1、pass@k、CoT-Pass@k 分别测量不同对象；任何一个指标都不足以独占“真正推理”的定义。更稳妥的结论是：RLVR 已被证明能显著改善可验证任务上的有效采样与单次表现；它能否稳定产生基础模型范围外的新算法，仍取决于指标、基础模型、训练规模和环境交互方式。

对产业而言，合理路线不是把所有任务都改造成纯 RL，而是分层：可验证核心用 RLVR；难验证部分用高质量监督、偏好学习与人工评审；知识获取交给检索和工具；高风险执行增加环境约束与审计。DeepSeek-R1 本身的正式训练流程已经体现了这种混合现实主义。

# 适合公开发布的平台

| 平台 | 优势 | 建议 |
|-|-|-|
| [微信公众号](https://mp.weixin.qq.com/) | 适合中文长文、订阅分发与私域沉淀。 | 面向 AI 从业者与管理者；压缩公式，突出结论、争议与实践启示。 |
| [知乎](https://www.zhihu.com/creator) | 适合问题驱动的深度讨论，搜索与长尾传播较强。 | 可改写为“RLVR 是否真的创造新推理能力”，把争议证据放在前半篇。 |
| [Hugging Face Community Blog](https://huggingface.co/new-blog) | 读者更接近模型开发、开源与研究社区，便于连接模型卡和代码。 | 建议发布英文或双语版，补充复现实验与可运行代码。 |
| [Medium](https://medium.com/) / [Substack](https://substack.com/) | 适合国际技术长文与持续订阅。 | 面向研究者和技术投资人时，强调训练经济性、开放模型生态和证据边界。 |
| [LinkedIn Articles](https://www.linkedin.com/) | 便于触达产业研究、创业与投资网络。 | 用短版观点文章引流至完整版，保留 Nature、arXiv 与后续论文链接。 |

# 阅读与引用清单

- DeepSeek-AI et al. [DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning](https://www.nature.com/articles/s41586-025-09422-z), *Nature*, 2025。
- DeepSeek-AI et al. [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning](https://arxiv.org/abs/2501.12948), arXiv:2501.12948。
- Yang Yue et al. [Does Reinforcement Learning Really Incentivize Reasoning Capacity in LLMs Beyond the Base Model?](https://arxiv.org/abs/2504.13837), NeurIPS 2025 Oral。
- Zichen Liu et al. [Understanding R1-Zero-Like Training: A Critical Perspective](https://arxiv.org/abs/2503.20783), arXiv:2503.20783。
- Xumeng Wen et al. [Reinforcement Learning with Verifiable Rewards Implicitly Incentivizes Correct Reasoning in Base LLMs](https://arxiv.org/abs/2506.14245), arXiv:2506.14245。
- Gang Li et al. [DRPO: Efficient Reasoning via Decoupled Reward Policy Optimization](https://proceedings.iclr.cc/paper_files/paper/2026/file/dc146cfab1e4519222cd2f40ca6a7a50-Paper-Conference.pdf), ICLR 2026。

---

**证据说明：**原论文事实以 Nature 正式论文、arXiv 页面和官方仓库为准；后续研究结论以各论文作者的摘要或正式论文为准；“未解决/局部改善/未定论”是截至 2026-11-15、基于本次取得证据的校准判断，不代表穷尽全部研究。
