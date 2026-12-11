# Transformers are SSMs: Generalized Models and Efficient Algorithms Through Structured State Space Duality

- **首次推送日期：** 2026-11-24
- **作者：** Tri Dao；Albert Gu
- **会议/期刊：** ICML 2024 / PMLR 235
- **发表年份：** 2024
- **ArXiv ID：** 2405.21060
- **唯一标识：** arxiv:2405.21060；doi:10.48550/arXiv.2405.21060；pmlr:pmlr-v235-dao24a
- **官方论文页：** https://proceedings.mlr.press/v235/dao24a.html
- **原始飞书学习博客：** https://bytedance.larkoffice.com/docx/AhYydOrjXoMJ4vxBgOycEpFBnxh

---
# 论文学习博客：Mamba-2 / Transformers are SSMs

> **今日结论**：Mamba-2 值得读，不是因为它宣布“Transformer 已经过时”，而是因为它给出了一个更有用的视角：一部分结构化状态空间模型与一部分注意力机制，可以通过结构化半可分矩阵放进同一套数学框架。这个统一视角既产生了 Mamba-2，也为模型转换、混合架构和推理优化打开了后续路线。

**论文：***Transformers are SSMs: Generalized Models and Efficient Algorithms Through Structured State Space Duality*  
**作者：** Tri Dao、Albert Gu  
**发表：** ICML 2024，PMLR 235  
**官方论文页：**[PMLR](https://proceedings.mlr.press/v235/dao24a.html)  
**合法公开 PDF：**[PMLR PDF](https://raw.githubusercontent.com/mlresearch/v235/main/assets/dao24a/dao24a.pdf)｜[arXiv PDF](https://arxiv.org/pdf/2405.21060)  
**唯一标识：** arXiv:2405.21060；PMLR: pmlr-v235-dao24a；DOI: [10.48550/arXiv.2405.21060](https://doi.org/10.48550/arXiv.2405.21060)

---

## 为什么今天推荐它

Mamba-2 处在一个关键交叉点：它既是一篇理论论文，也是一篇算法和系统论文。

第一，它没有把 Transformer 与状态空间模型简单处理成两条彼此竞争的路线，而是把两者都写成序列上的结构化矩阵变换，再用 **Structured State Space Duality（SSD）** 解释它们何时存在对偶形式。第二，这套理论直接导出新的 SSD 计算算法和 Mamba-2 架构。作者在论文中报告，专用 SSD 实现相对 Mamba 的优化 selective scan 核心层快 **2–8 倍**，同时在语言建模上保持与 Transformer 竞争的表现；这是论文原始实验结论，适用范围受模型规模、序列长度、硬件与实现约束，不能外推成“所有任务、所有硬件都快 2–8 倍”。原始摘要和正式出版信息见 [PMLR 官方页](https://proceedings.mlr.press/v235/dao24a.html)。

更重要的是，它改变了问题的问法。真正值得追问的已不只是“Attention 还是 SSM”，而是：**什么结构的序列混合器，能同时拥有并行训练、递归解码、长序列效率和足够表达力？**

## 作者与可核验履历

**Tri Dao** 现任普林斯顿大学计算机科学助理教授，领导 Dao AI Lab，同时是 Together AI 联合创始人兼首席科学家；此前在斯坦福大学计算机系取得博士学位。他长期研究机器学习系统、硬件感知算法、高效训练与推理，也是 FlashAttention 系列和 Mamba 系列的核心作者。以上信息可由其[个人主页](https://tridao.me/)核验。

**Albert Gu** 现任卡内基梅隆大学机器学习系助理教授；其研究聚焦深度学习、表示学习和深度序列模型，官方履历见 [CMU Machine Learning faculty 页面](https://www.ml.cmu.edu/people/core-faculty.html)。他的 [OpenReview 主页](https://openreview.net/profile?id=~Albert_Gu1)还列出斯坦福博士经历以及 Mamba、Mamba-2、Mamba-3 等论文。关于其领导 Goomba Lab、担任 Cartesia 联合创始人兼首席科学家的信息，本次检索获得了多方资料，但未在已打开的 CMU 官方 faculty 页面中完整呈现，因此本文不把这两项作为已由该页面独立核实的核心履历。

两位作者的共同特点，是把数学结构、模型设计和底层实现放在同一条研究链上。理解这点，有助于理解为什么论文花了大量篇幅讨论矩阵结构，而不只给出新的网络模块。

## 论文到底做了什么

### 原论文结论一：用结构化矩阵连接 SSM 与注意力

论文把序列模型的核心层看作一个矩阵混合器：输入序列经过一个结构化矩阵，得到输出序列。SSM 的递归形式、某些注意力的二次形式，以及半可分矩阵的分解，由此可以在同一框架中比较。

作者提出的 SSD 不等于“任意 Transformer 都等价于任意 SSM”。更准确地说，论文识别了二者的一个重要交集，并证明：具备快速递归形式的核注意力方法属于 SSM。这是一个有边界的结构性结论，而不是对所有 softmax Attention、所有 Transformer 模块的无条件等价证明。建议重点阅读论文第 3–5 节，尤其是矩阵混合器、半可分矩阵与 State Space Duality 的定义和推导。

### 原论文结论二：把递归形式与块矩阵计算结合

SSM 擅长递归更新，注意力式表达则更容易利用现代加速器的大规模矩阵乘法。SSD 算法通过分块分解，把同一计算拆成块内与块间两部分：块内更多利用矩阵乘法，块间保留递归传播。

这里最值得学习的不是某个单独公式，而是算法设计方法：

- 先找到同一算子的多种等价表示；
- 再按照硬件擅长的计算粒度进行分块；
- 最后在计算量、显存访问、并行度和递归状态之间寻找共同最优点。

建议重点阅读第 6 节的 SSD 算法，并结合附录理解块分解的正确性与复杂度。

### 原论文结论三：Mamba-2 是理论框架的工程化落点

Mamba-2 将 SSD 作为核心序列层，并重排 Mamba block 中部分投影，使参数生成与主输入路径更并行。论文还引入类似多头注意力的 head 组织方式，使状态维度与通道维度的配置更灵活。

论文报告的主要结果包括：SSD 核心层相对 Mamba selective scan 有 **2–8 倍**加速；Mamba-2 在作者测试的语言建模设置中保持竞争力；更大的状态维度可以在较小额外代价下运行。阅读时应把“核心层基准”和“端到端模型吞吐”分开，也应把“在论文设置下竞争”与“已经全面替代 Transformer”分开。

## 行业价值、实际影响与边界

### 已有证据支持的价值

**统一研究语言。** SSD 让 SSM、线性注意力和其他矩阵混合器可在同一框架中讨论，降低了理论与实现之间的沟通成本。

**硬件友好设计。** Mamba-2 将更多工作转成现代 GPU、TPU 擅长的矩阵乘法。它影响的不是单个模型名字，而是一类“把递归模型改写成高吞吐块算法”的设计方法。

**模型转换与混合架构。** 后续工作已经利用 Mamba-2 的矩阵混合器视角，把 Transformer 的能力迁移到 SSM 或混合模型。例如，Aviv Bick、Kevin Y. Li、Eric P. Xing、J. Zico Kolter、Albert Gu 在 NeurIPS 2024 论文 [*Transformers to SSMs: Distilling Quadratic Knowledge to Subquadratic Models*](https://papers.nips.cc/paper_files/paper/2024/file/3848fef259495bfd04d60cdc5c1b4db7-Paper-Conference.pdf) 中提出 MOHAWK，逐级匹配混合矩阵、block 表示和输出预测，把预训练 Transformer 蒸馏到 Mamba-2 变体。Junxiong Wang、Daniele Paliotta、Avner May、Alexander M. Rush、Tri Dao 的 NeurIPS 2024 论文 [*The Mamba in the Llama*](https://papers.nips.cc/paper_files/paper/2024/file/723933067ad315269b620bc0d2c05cba-Paper-Conference.pdf) 则研究聊天模型向 Mamba/Mamba-2 混合架构的蒸馏。

### 影响边界

**高效不等于无损记忆。** 固定大小递归状态必须压缩历史信息。Samy Jelassi、David Brandfonbrener、Sham M. Kakade、Eran Malach 在 [*Repeat After Me: Transformers are Better than State Space Models at Copying*](https://arxiv.org/abs/2402.01032) 中给出复制任务上的理论分离：若要解决更长复制任务，SSM 的潜在状态需要随序列长度增长。该结论针对论文定义的模型和复制任务，不应外推为“SSM 不会推理”，但它清楚说明了固定状态压缩的代价。

**理论交集不覆盖完整 Transformer。** softmax、非线性模块、训练配方、数据、位置表示和系统栈都会影响最终效果。SSD 解释了核心序列变换的一部分结构关系，不等同于整个模型栈完全等价。

**速度高度依赖实现和硬件。** 专用 kernel、序列长度、batch、精度和加速器都会改变收益。没有对应 kernel 的环境，理论复杂度优势不一定转化为壁钟时间优势。

**大规模质量仍需任务级验证。** 原论文的表述是“小到中等规模”语言建模具有竞争力。对超大规模、多轮对话、检索、工具调用和多模态任务，必须依据单独实验，不能仅凭论文结论推定。

## 建议重点阅读路线

如果只有一小时，建议按以下顺序：

1. **摘要与第 1 节**：先抓住论文要解决的“理论—算法—硬件”三层问题。
2. **第 3–5 节**：理解结构化矩阵、半可分矩阵与 SSD 的关系；这是论文最不可替代的部分。
3. **第 6 节**：理解块算法如何同时利用递归与矩阵乘法。
4. **第 7 节**：看多头模式及从统一框架推导架构选择的方法。
5. **第 8 节与附录实验**：核对速度、困惑度、模型规模和硬件条件，不只看摘要中的倍数。

如果目标是做系统优化，优先读第 6 节和 kernel 实现；如果目标是做模型研究，优先读第 5、7 节；如果目标是做投资或产业判断，应重点看第 8 节实验条件和后续研究是否进入真实服务栈。

## 可以学走的核心方法

**从“模型名字”上升到“算子结构”。** 比较架构时，不停留在 Transformer、RNN、SSM 标签，而是分析其对应矩阵具有什么结构、能否分块、是否有对偶表示。

**算法与硬件协同设计。** 理论上少一次乘法未必更快；把计算组织成加速器擅长的形状，减少内存读写，常常更重要。

**把统一理论变成迁移接口。** SSD 不只解释已有模型，还让注意力侧的优化、蒸馏和多头设计迁移到 SSM 侧。好的理论框架应能产生新算法，而不只是重新命名旧现象。

**严格区分层级指标。** 核心层速度、整模型吞吐、训练效率、解码延迟和下游质量是不同指标。阅读任何“倍数提升”时，都要回到测量对象和实验配置。

## 截至 2026-11-24，哪些问题已被后续研究推进

### 问题一：Mamba-2 的状态动态还能否更强

**状态：部分推进，尚不能视为彻底解决。**

Aakash Lahoti、Kevin Li、Berlin Chen、Caitlin Wang、Aviv Bick、J. Zico Kolter、Tri Dao、Albert Gu 的 [Mamba-3](https://arxiv.org/abs/2603.15569)（ICLR 2026 Oral）进一步引入指数—梯形离散化、复值状态与 MIMO 架构，目标是改善状态表达和语言建模效率。它说明 SSD 路线仍可通过更好的连续—离散设计与状态参数化继续演进，但这不是对所有任务表达力问题的普遍证明。

### 问题二：固定递归状态如何支持更灵活的推理服务

**状态：服务路径得到实质推进，但适用范围有限。**

Ze-Wei Liou、Harris Nover、Amey Naik、Andrii Skliar、Igor Shovkun、Ido Shahaf、Tri Dao 的 [ReplaySSM](https://arxiv.org/abs/2610.13778) 不再在每一步完整读写 SSM 状态，而是保存 checkpoint 与近期 SSM 输入缓冲。论文报告，在其四个混合模型与指定硬件、batch 设置下，相对调优的 vLLM 基线，标准解码端到端加速 **1.20–1.47 倍**，并改善投机解码回滚和低精度状态误差累积问题。它解决的是服务实现中的状态管理瓶颈，不是模型表达力本身。

### 问题三：能否复用强 Transformer，而不是从零训练 SSM

**状态：已有可行路线，尚未形成普适结论。**

MOHAWK 与 *The Mamba in the Llama* 都表明，可以通过多阶段蒸馏把预训练 Transformer 的部分能力迁移到 Mamba-2 或混合模型。2026 年的 [*Priming: Hybrid State Space Models From Pre-trained Transformers*](https://arxiv.org/abs/2605.08301) 继续沿“从预训练 Transformer 初始化混合 SSM”推进。现有证据支持“转换是可行的”，但不同教师模型、目标架构、任务和训练预算下的质量保持仍需逐案验证。

### 问题四：双向或非因果任务如何使用这套框架

**状态：已出现明确扩展，但不是单一标准答案。**

Sukjun Hwang、Aakash Lahoti、Ratish Puduppully、Tri Dao、Albert Gu 的 NeurIPS 2024 论文 [Hydra](https://papers.nips.cc/paper_files/paper/2024/file/c7f795dc3b4eb6ae630695d90001a2f8-Paper-Conference.pdf) 从广义矩阵混合器视角构建双向 SSM。视觉领域还有非因果 SSD 等不同设计。它们说明 SSD 的矩阵视角可迁移到非自回归场景，但最优结构仍依赖具体模态和任务。

### 问题五：SSM 是否已经克服复制、精确检索和长程记忆的理论边界

**状态：没有充分证据表明已普遍解决。**

Mamba-3、混合注意力、外部检索、扩大状态和层级记忆等路线都在缓解问题；但 *Repeat After Me* 所揭示的固定状态压缩边界，并未被一个通用架构彻底消除。混合模型保留部分注意力，恰恰说明工程上常选择绕开而非宣称边界消失。

## 我的分析判断

以下是基于上述论文链的分析，不是 Mamba-2 原文结论。

**判断一：短期更可能胜出的是混合架构，而非纯粹阵营替代。** 注意力提供可寻址记忆，SSM 提供固定状态和流式效率；后续蒸馏、Hydra、ReplaySSM 都在把二者放入同一系统，而不是要求只留一个。

**判断二：SSD 的长期价值可能大于 Mamba-2 这个具体版本。** 架构会继续变化，但“寻找可递归、可分块、可用 GEMM 高效实现的结构化矩阵”已经成为可复用研究范式。

**判断三：产业评估应看端到端服务，而不只看渐近复杂度。** 真正影响成本的是 kernel 覆盖、batch、缓存、量化、投机解码、编译器和模型质量共同形成的系统结果。ReplaySSM 的出现说明，即使状态大小不随上下文增长，每步状态 I/O 仍可能成为瓶颈。

## 一份可执行的学习练习

先手推一个标量 SSM 的递归展开，把输出写成下三角矩阵乘输入；再观察矩阵元素如何由状态转移连乘得到。随后把序列切成小块，区分块内直接矩阵乘和块间状态传递。最后对照论文第 6 节，检查自己的分块表达与 SSD 算法在哪些地方一致、在哪些地方遗漏了多头和批量维度。

若有 GPU 环境，再比较三组指标：同一长度下 selective scan 与 SSD 核心层时间；不同长度下显存与吞吐曲线；核心层加速最终能转化成多少端到端模型加速。这个练习能帮助你避免把 kernel benchmark 当成整模型结论。

## 适合公开发布的平台

- **知乎专栏**（[平台介绍](https://zhstatic.zhihu.com/org/org-introduction-2019.02.pdf)）：中文知识社区适合发表带推导解释、争议边界和问答入口的长文，便于触达 AI 从业者和泛技术读者。
- **Substack**（[官方帮助](https://support.substack.com/hc/en-us/articles/360060687771-How-can-I-create-multiple-newsletters-or-podcasts-under-one-publication)）：适合持续经营论文通讯，通过邮件订阅直接触达研究者、创业者与投资人，也可按主题设置栏目。
- **GitHub Pages**（[官方文档](https://docs.github.com/en/pages/getting-started-with-github-pages)）：适合沉淀含公式、代码、复现实验和版本记录的长期知识库，能与代码仓库、Issue 和更新历史自然连接。
- **LinkedIn Articles**（[LinkedIn](https://www.linkedin.com/)）：适合面向国际产业研究者、技术管理者和投资从业者发布短版英文观点，并建立职业身份与行业讨论连接。
- **个人或实验室主页**：最适合保留稳定 URL、完整引用与长期可检索档案；教授和研究团队还可将文章与课程、论文、代码和讲座组织在同一站点。

实际发布时建议采用“一篇完整母稿，多平台适配”的方式：知乎保留问题意识和中文解释；Substack增加开头摘要和订阅导语；GitHub Pages补充公式、代码与复现记录；LinkedIn发布精简英文版并链接回母稿。

---

**事实层级说明**：本文将 PMLR/arXiv 中 Mamba-2 的陈述标为“原论文结论”；将 Mamba-3、ReplaySSM、MOHAWK、Hydra 等标为“后续研究结论”；“我的分析判断”仅代表基于这些证据的综合判断。未获得充分一手证据的内容未作为确定事实写入。
