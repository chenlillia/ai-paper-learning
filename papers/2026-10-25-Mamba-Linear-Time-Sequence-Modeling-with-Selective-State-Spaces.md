# Mamba: Linear-Time Sequence Modeling with Selective State Spaces

- **首次推送日期：** 2026-10-25
- **作者：** Albert Gu；Tri Dao
- **会议/期刊：** COLM 2024 Outstanding Paper
- **发表年份：** 2023
- **ArXiv ID：** 2312.00752
- **唯一标识：** arxiv:2312.00752；doi:10.48550/arXiv.2312.00752
- **官方论文页：** https://arxiv.org/abs/2312.00752
- **原始飞书学习博客：** https://bytedance.larkoffice.com/docx/T2oFdkZn8orVbxxtZnzcseyAnSh

---
<title>Mamba 论文精读：选择性状态空间模型如何重写高效序列建模</title>

<callout emoji="💡">
**阅读结论：**《Mamba: Linear-Time Sequence Modeling with Selective State Spaces》最值得学习的，不是“Transformer 已被替代”，而是它把**内容选择、有限状态压缩与硬件感知算法**组合成了一条可扩展的架构路线。后续证据显示：纯 SSM 在复制、上下文学习和部分长上下文推理上仍有缺口；Mamba-2、混合架构与 Mamba-3 分别从理论统一、注意力补偿和更强状态更新三个方向推进，但截至 2026 年 10 月 25 日，尚无充分证据表明这些问题已经被统一解决。
</callout>

**论文：**[Mamba: Linear-Time Sequence Modeling with Selective State Spaces](https://arxiv.org/abs/2312.00752)

**作者：**Albert Gu；Tri Dao　**唯一标识：**arXiv:2312.00752；DOI: 10.48550/arXiv.2312.00752

**公开 PDF：**[arXiv 合法公开版本](https://arxiv.org/pdf/2312.00752)（页面标注 CC BY 4.0）　**会议：**COLM 2024 Outstanding Paper

# 为什么推荐这篇论文

Mamba 是理解 2023 年以来高效序列模型浪潮的一篇关键入口。它没有把注意力简单替换成另一种算子，而是先提出一个更基本的问题：序列模型如何把越来越长的上下文压缩进有限状态，同时保留真正有用的信息？论文将 SSM 参数设为输入的函数，使模型能根据当前 token 选择传播或遗忘信息，再配合面向现代硬件的并行扫描算法，形成不含注意力、甚至不含传统 MLP 子块的统一架构。

这篇论文适合三类读者。AI 从业者可以学习“算法结构与硬件执行共同设计”；研究者可以沿着有限状态、选择机制和召回能力继续追问；教授与投资人则可借它判断线性序列模型的真实机会与能力边界，而不是停留在“线性复杂度”这一单一标签。

# 作者与可核验履历

## Tri Dao

Tri Dao 的[个人主页](https://tridao.me/)显示，他是普林斯顿大学计算机科学助理教授，领导 Dao AI Lab，同时是 Together AI 联合创始人兼首席科学家；此前在斯坦福大学计算机科学系获得博士学位。其研究聚焦高效训练与推理、硬件感知算法和长程记忆序列模型。主页列出的荣誉包括 COLM 2024 Outstanding Paper，这与 Mamba 的获奖信息相互印证。

## Albert Gu

卡内基梅隆大学[Goomba Lab 官方页面](https://goombalab.github.io/)显示，该研究组隶属 CMU Machine Learning Department，由 Albert Gu 教授领导。其研究脉络从结构化状态空间模型延伸到 Mamba、Mamba-2 与 Mamba-3，是现代 SSM 路线的核心作者之一。此处不补充官方页面未明确列出的学位或任职经历。

# 原论文到底解决了什么

<callout emoji="💡">
**以下为原论文结论。**性能数字只代表论文报告的模型规模、任务、实现与硬件条件，不应外推为所有部署环境的普遍结论。
</callout>

## 从固定动力学转向输入依赖的选择

传统线性时不变 SSM 对所有输入采用固定动力学，难以对离散、信息密集的语言 token 做内容依赖的路由。Mamba 让部分 SSM 参数随输入变化，使模型可按 token 决定保留、更新或遗忘状态。作者用 selective copy 与 induction heads 等任务解释：高效序列建模的核心不是无差别记忆，而是有条件地压缩上下文。

## 用硬件感知并行算法补回效率

输入依赖参数打破了传统 SSM 可直接卷积化的条件。论文因此设计硬件感知的并行扫描与内存层级优化：训练时保留并行性，生成时以递归形式维持固定大小状态。原论文报告推理吞吐最高达到 Transformer 的 5 倍，并随序列长度线性扩展；该数字仅适用于其基准设置。

## 把机制简化为统一 Mamba 块

作者将选择性 SSM 与门控投影整合为重复堆叠的 Mamba 块，不使用注意力，也不保留 Transformer 式交替 MLP 子块。原论文报告：Mamba-3B 在其语言建模预训练和下游评测中优于同尺寸 Transformer，并与两倍尺寸 Transformer 相当；同时在音频、基因组等模态取得有竞争力或当时最佳结果。

# 建议重点阅读的板块

| 板块 | 阅读任务 | 应带走的问题 |
|-|-|-|
| 第 2 节：State Space Models | 理解连续 SSM、离散化、递归与卷积两种计算视角 | 同一动力系统为何既能并行训练，又能逐 token 推理？ |
| 第 3.1 节：Selection as a Means of Compression | 理解 selective copy、induction heads 与有限状态压缩 | 模型应该记住什么，又应该主动忘掉什么？ |
| 第 3.2 节：Selective SSMs | 追踪输入如何控制状态更新参数 | 内容选择提升了表达力，也引入了哪些稳定性与实现代价？ |
| 第 3.3 节：Hardware-aware State Expansion | 把算法复杂度与 GPU 内存层级、kernel 融合联系起来 | 理论线性复杂度为何不自动等于真实硬件更快？ |
| 第 3.4—3.5 节：Architecture 与 Properties | 理解统一 Mamba 块及选择机制的泛化意义 | 哪些设计属于 SSM 本质，哪些只是这一版架构选择？ |
| 第 4 节及附录实验 | 核查语言、音频、基因组、长序列与消融实验 | 结论依赖哪些模型规模、数据、任务和实现条件？ |

# 可学习的核心方法与优势

1. **先把架构问题改写成信息压缩问题。**注意力显式保留上下文，递归模型将上下文压入固定状态。Mamba 的方法论价值在于正面设计“选择性压缩”，而不是只追求更低复杂度。
2. **把参数化表达力与执行算法一起设计。**输入依赖带来表达力，硬件感知扫描解决执行瓶颈。只改公式、不改 kernel，往往无法兑现系统收益。
3. **用合成任务定位机制缺陷。**selective copy 和 induction heads 不是最终业务指标，却能暴露信息选择与路由能力。机制测试、规模实验和真实任务应共同使用。
4. **区分训练并行与推理解码。**同一层可在训练阶段并行展开，在自回归推理中递归更新固定状态。评估新架构时，应分别核算训练吞吐、首 token 延迟、逐 token 延迟、显存和上下文长度。
5. **把“纯架构”与“混合系统”分开评估。**后续研究显示，少量注意力可能显著补足复制和上下文学习。工程最优解未必是理论上最纯粹的解。

# 行业价值、实际影响与边界

## 行业价值

Mamba 证明了高质量语言建模并非只能建立在标准 softmax attention 上，并推动 SSM、线性注意力与混合架构进入基础模型主干设计。它的直接价值集中在长序列、流式生成和受 KV cache 约束的推理场景；其更深层影响是促使研究者同时优化模型表达、状态容量、并行算法和硬件 kernel。

## 实际影响

后续路线迅速扩展：Mamba-2 用结构化状态空间对偶统一部分 SSM 与注意力视角；大规模对照实验把纯 Mamba、Mamba-2、Transformer 与混合模型放到相同数据和训练预算下比较；Mamba-3 又从离散化、复数状态与多输入多输出状态更新继续推进。这说明 Mamba 已成为一个持续演化的研究平台，而不只是单篇模型。

## 影响边界

- 线性时间与固定状态不等于任意长度信息都能无损保留；有限状态必然带来容量与召回权衡。
- 论文中的最高吞吐提升依赖具体模型、序列长度、batch、精度、kernel 与硬件，不能直接换算为线上成本降幅。
- 纯 SSM 在复制、强上下文学习和部分长上下文推理任务上仍可能落后于 Transformer。
- 跨音频、基因组和语言的结果证明通用潜力，但不证明同一配置可无条件迁移到所有模态。
- 混合模型的成功意味着注意力与 SSM 更可能长期互补，而非短期内由单一路线完全替代。

# 开放问题与后续研究：解决到哪一步

<callout emoji="💡">
**以下为后续研究结论与截至 2026 年 10 月 25 日的核验状态。**“部分解决”指已出现针对性改进和实验增益，不代表跨规模、跨任务、跨硬件的普遍解决。
</callout>

## 问题一：固定大小状态能否可靠召回远处信息

**后续证据：**[Zoology: Measuring and Improving Recall in Efficient Language Models](https://proceedings.iclr.cc/paper_files/paper/2024/file/448fc91f669c15d10364ee01d512cc10-Paper-Conference.pdf)（Simran Arora、Sabri Eyuboglu、Aman Timalsina、Isys Johnson、Michael Poli、James Zou、Atri Rudra、Christopher Ré）将高效模型与注意力的质量差距集中到关联召回，并报告该能力解释其研究设置中平均 82% 的困惑度差距。[Just Read Twice: Closing the Recall Gap for Recurrent Language Models](https://arxiv.org/abs/2407.05483)（Simran Arora 等）进一步指出，因果固定记忆模型的召回质量会受信息在上下文中出现顺序影响，并提出通过第二次读取与非因果编码改善可靠性。

**状态：部分解决。**更好的任务设计、更大状态、线性注意力或二次读取可以缩小召回差距，但会改变状态规模、计算路径或因果约束。尚无充分证据证明固定大小纯 SSM 在任意长上下文上达到注意力式精确检索。

## 问题二：纯 SSM 能否在大规模语言模型中替代 Transformer

**后续证据：**[An Empirical Study of Mamba-based Language Models](https://arxiv.org/abs/2406.07887)（Roger Waleffe、Wonmin Byeon、Duncan Riach、Brandon Norick、Vijay Korthikanti、Tri Dao、Albert Gu 等）在相同数据条件下比较 8B 参数 Mamba、Mamba-2 与 Transformer，训练数据最高到 3.5T tokens。研究报告纯 SSM 在多项任务上可匹配或超过 Transformer，但在强复制、上下文学习和长上下文推理任务上落后。由 43% Mamba-2、7% attention、50% MLP 层构成的 8B 混合模型，在其评估的 12 项标准任务上均超过 8B Transformer，平均高 2.65 分；这是特定配比和实验设置下的结果。

**状态：纯替代尚未解决；混合路线已有强证据。**当前更稳妥的工程判断是：保留少量注意力承担精确检索和上下文路由，让 SSM 承担大部分高效顺序建模。

## 问题三：SSM 与注意力是竞争关系，还是可统一设计

**后续证据：**[Transformers are SSMs: Generalized Models and Efficient Algorithms Through Structured State Space Duality](https://arxiv.org/abs/2405.21060)（Tri Dao、Albert Gu，ICML 2024）提出 Structured State Space Duality，通过结构化半可分矩阵连接一类 SSM 与注意力变体。由此得到的 Mamba-2 核心层在论文设置中快 2—8 倍，并保持与 Transformer 有竞争力的语言建模表现。

**状态：理论连接得到显著推进，但不是完全等价。**该对偶统一的是特定结构化矩阵类别，不能据此断言一般 SSM 与标准 softmax attention 在表达与算法上完全相同。

## 问题四：近期偏置、过平滑与复杂状态追踪能否克服

**后续证据：**[Understanding and Mitigating Bottlenecks of State Space Models through the Lens of Recency and Over-Smoothing](https://proceedings.iclr.cc/paper_files/paper/2025/file/ccdfe117c6729267c1595cdf0a587da8-Paper-Conference.pdf)（Peihao Wang、Ruisi Cai、Yuehao Wang、Jiajun Zhu、Pragya Srivastava、Zhangyang Wang、Pan Li，ICLR 2025）从近期偏置与层间过平滑解释复杂长程依赖瓶颈。[Mamba-3: Improved Sequence Modeling using State Space Principles](https://arxiv.org/abs/2603.15569)（Aakash Lahoti、Kevin Y. Li、Berlin Chen、Caitlin Wang、Aviv Bick、J. Zico Kolter、Tri Dao、Albert Gu，ICLR 2026）加入更具表达力的 SSM 离散化、复数状态更新和 MIMO 形式；论文报告其在检索、状态追踪和下游语言建模上提升，并在 1.5B 规模下相对下一最佳模型提高 0.6 个百分点，MIMO 变体再提高 1.2 个百分点。

**状态：部分解决。**Mamba-3 提供了直接的架构改进与实验进展，但当前证据仍集中于其报告的模型规模和评测集，不能推导为所有状态追踪与长程推理难题已解决。

# 分析判断：如何正确看待 Mamba

<callout emoji="💡">
**以下为分析判断，不是任何单篇论文的原始结论。**
</callout>

第一，Mamba 的里程碑意义更像是“打开设计空间”，而不是“终结 Transformer”。它证明内容依赖的递归状态可以兼顾质量与效率，并让有限状态模型重新成为基础模型架构的核心候选。

第二，未来的主线很可能是状态容量、精确检索与硬件效率的联合优化。纯 SSM 提供顺序建模和固定状态优势，注意力提供灵活的 token 间路由；混合层、稀疏注意力、外部记忆与更强状态更新可分别承担不同信息路径。

第三，架构决策必须以工作负载为中心。流式生成、长音频、基因组和端侧场景可能更看重固定状态与线性扩展；需要高保真复制、多示例上下文学习或随机访问检索的任务，则应保留注意力或显式检索模块。

第四，投资与产业判断不应只看理论复杂度。真正的壁垒还包括训练稳定性、kernel 成熟度、并行策略、推理引擎适配、模型生态和任务质量。理论上的 O(n) 只有转化为端到端吞吐、延迟、显存与质量的可复现实测，才构成商业价值。

# 一份可复用的阅读与复现实验清单

1. 先复述标准离散 SSM 的递归形式，明确状态、输入、输出与离散化参数的作用。
2. 在 selective copy 上比较固定 SSM 与输入依赖 SSM，观察“选择”如何改变记忆。
3. 分别记录训练并行、prefill、decode 的时间和显存，不用单一吞吐数字代表全部效率。
4. 在复制、Phonebook、few-shot 与长上下文推理任务上单独评估，避免平均分掩盖能力缺口。
5. 比较纯 Mamba、Mamba-2、Transformer 与少量注意力混合模型，保持数据、参数量和训练预算尽可能一致。
6. 检查长度外推、状态大小和信息位置变化，识别近期偏置与有效感受野。
7. 最后再判断目标业务是否真的需要“纯 SSM”，还是需要一个针对工作负载优化的混合系统。

# 适合公开发布的平台及优势

| 平台 | 更适合的读者 | 优势与建议 |
|-|-|-|
| 知乎 | AI 从业者、研究生、技术管理者 | 适合长篇机制解释、问答传播与持续修订；标题可聚焦“为什么 Mamba 仍不能完全替代注意力”。 |
| 微信公众号 | 中文产业读者、教授、投资人与企业决策者 | 适合完整叙事、系列化运营和私域传播；建议保留原论文、后续研究与个人判断三层标识。 |
| 掘金 | 工程师、推理优化与系统开发者 | 适合增加实现、kernel、benchmark 与复现代码，强化从公式到系统性能的连接。 |
| CSDN | 广泛中文开发者与入门学习者 | 搜索覆盖和教程沉淀能力强；建议拆出 SSM 基础、Mamba 代码阅读、复现实验三个子篇。 |
| LinkedIn Articles / Newsletter | 国际 AI 从业者、教授、创业者与投资人 | [LinkedIn 官方发布页](https://business.linkedin.com/advertise/linkedin-pages/publishing)强调长文、评论互动、受众画像与传播分析；适合英文版行业判断和系列通讯。 |
| Medium | 国际技术读者与跨领域产品团队 | 适合英文长文、图文解释和跨社区分享；建议弱化本土语境，强化机制图、复现实验和限制条件。 |
| 个人博客 / GitHub Pages | 研究者、招聘方与长期关注者 | 拥有版本、引用、SEO 和内容结构的自主权；可与代码仓库、实验日志和勘误长期绑定。 |

发布时建议保留本文的一手来源链接，并在显著位置注明：性能数字来自对应论文的特定实验设置；后续论文的改进不代表问题已普遍解决。若加入个人复现实验，应把硬件、软件版本、batch、精度、序列长度和测量口径完整公开。

# 结语

Mamba 最重要的启示，是高效序列建模不能只讨论复杂度，也不能只讨论模型分数。真正可持续的路线，需要同时回答三个问题：信息如何被选择与压缩，算法如何在硬件上高效执行，以及被压缩掉的信息会在哪些任务上造成不可接受的损失。沿着这三个问题阅读 Mamba、Mamba-2、大规模实证研究和 Mamba-3，才能看清这条路线已经走到哪里、又还缺什么。

# 主要来源

- [Mamba 官方 arXiv 页面](https://arxiv.org/abs/2312.00752)
- [Mamba-2 / Structured State Space Duality 官方 arXiv 页面](https://arxiv.org/abs/2405.21060)
- [8B 规模 Mamba 实证研究官方 arXiv 页面](https://arxiv.org/abs/2406.07887)
- [Mamba-3 官方 arXiv 页面](https://arxiv.org/abs/2603.15569)
- [Tri Dao 个人主页](https://tridao.me/)
- [CMU Goomba Lab 官方页面](https://goombalab.github.io/)
