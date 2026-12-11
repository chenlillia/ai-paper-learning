# FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness

- **首次推送日期：** 2026-10-23
- **作者：** Tri Dao；Daniel Y. Fu；Stefano Ermon；Atri Rudra；Christopher Ré
- **会议/期刊：** NeurIPS 2022
- **发表年份：** 2022
- **ArXiv ID：** 2205.14135
- **唯一标识：** neurips:67d57c32e20fd0a7a302cb81d36e40d5
- **官方论文页：** https://papers.neurips.cc/paper_files/paper/2022/file/67d57c32e20fd0a7a302cb81d36e40d5-Paper-Conference.pdf
- **原始飞书学习博客：** https://bytedance.larkoffice.com/docx/GsmDdTdbKolpuixxTffcRgJenIb

---
<title>FlashAttention：真正的突破，往往不是少算，而是少搬数据</title>

<callout emoji="💡">
**今日论文：**FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness，NeurIPS 2022。适合希望理解大模型训练、长上下文与 GPU 内核优化的 AI 从业者、研究者和技术投资人。本文核验日期：2026 年 10 月 23 日。
</callout>

**官方页面：**[NeurIPS 论文页面](https://papers.neurips.cc/paper_files/paper/2022/hash/67d57c32e20fd0a7a302cb81d36e40d5-Abstract-Conference.html)

**合法公开 PDF：**[NeurIPS 官方 PDF](https://papers.neurips.cc/paper_files/paper/2022/file/67d57c32e20fd0a7a302cb81d36e40d5-Paper-Conference.pdf)

**官方开源实现：**[Dao-AILab / flash-attention](https://github.com/Dao-AILab/flash-attention)

# 为什么今天仍值得读这篇论文

很多“高效注意力”工作从减少浮点运算量出发，但理论上的 FLOPs 降低不必然转化为真实运行时间下降。FlashAttention 改变了问题的坐标系：它首先问，GPU 在计算注意力时，究竟花了多少时间把数据在高带宽内存 HBM 与片上 SRAM 之间搬来搬去？

它的关键价值不是提出一种新的近似注意力，而是在不改变标准注意力数学结果的前提下，通过分块、在线 softmax 与反向重计算，避免把巨大的注意力矩阵完整写入 HBM。这个思想随后演化出 FlashAttention-2、FlashAttention-3 和 FlashAttention-4，也影响了 FlexAttention、低比特注意力、稀疏注意力和编译器自动生成内核等路线。

**推荐理由：**这是一篇少见的“算法—体系结构—工程实现”三层闭环论文。它训练读者用端到端吞吐、内存层级和硬件利用率评价算法，而不是只看渐进复杂度或 FLOPs。

# 作者与可核验的核心履历

| 作者 | 核心履历与来源 |
|-|-|
| Tri Dao | 论文发表时为斯坦福大学计算机科学系研究者；截至核验日，其个人主页显示为普林斯顿大学计算机科学助理教授、Dao AI Lab 负责人，并任 Together AI 联合创始人兼首席科学家，研究聚焦高效训练与推理、硬件感知算法和长程序列模型。[官方主页](https://tridao.me/) |
| Daniel Y. Fu | 论文发表时为斯坦福大学计算机科学系研究者；其个人主页显示为加州大学圣迭戈分校计算机科学与工程系助理教授、Sandy Research Lab 负责人，并任 Together AI 创始研究高级副总裁，研究方向为机器学习系统、推理优化与 GPU 内核。[官方主页](https://danfu.org/) |
| Stefano Ermon | 斯坦福大学官方档案显示其为计算机科学副教授、Woods Institute for the Environment 高级研究员，研究包括可扩展推断、统计建模、组合优化与不确定性下的决策。[斯坦福官方档案](https://profiles.stanford.edu/stefano-ermon) |
| Atri Rudra | 布法罗大学官方个人页显示其为 Katherine Johnson 人工智能讲席教授、AI and Society 系主任及计算机科学与工程教授；研究包括理论计算机科学、结构化线性代数、数据库算法和纠错码。[布法罗大学官方主页](https://www.cse.buffalo.edu/~atri/) |
| Christopher Ré | 论文发表时为斯坦福大学计算机科学系作者之一。其斯坦福官方页面将其研究定位于机器学习系统与数据系统；FlashAttention 源自其所在 Hazy Research 的研究生态。[斯坦福官方主页](https://cs.stanford.edu/people/chrismre/) |

**核验边界：**作者当前职务会变化；上表只采用作者个人主页或高校官方页面。Christopher Ré 的官方主页在本次抓取中出现网络超时，但链接由斯坦福官方检索结果定位；其当前具体头衔未在本文中展开，以免过度断言。

# 论文到底解决了什么

## 原始问题：标准注意力的瓶颈不只在计算

标准注意力通常先计算 $S=QK^T$，再计算 $P=softmax(S)$，最后得到 $O=PV$。朴素实现会把中间矩阵 S 与 P 写入 HBM；当序列变长时，中间矩阵按序列长度平方增长。论文指出，softmax、mask、dropout 等操作往往受内存带宽限制，仅减少 FLOPs 未必能缩短真实运行时间。

## 核心方法：tiling、在线 softmax 与重计算

- **分块：**把 Q、K、V 切成能放入片上 SRAM 的块，在快内存中完成局部计算。
- **在线 softmax：**维护逐块更新的最大值和归一化因子，使分块计算仍能得到标准 softmax 的结果。
- **内核融合：**把相关操作融合进一个 GPU kernel，减少中间结果往返 HBM。
- **反向重计算：**不保存完整注意力矩阵，保存少量统计量，在反向传播时于片上重算必要值，以额外计算换取更少的内存访问。

## 论文原始结论

论文在所测硬件、模型、序列长度和实现条件下报告：BERT-large 端到端训练相对当时的 MLPerf 1.1 训练速度纪录提升 15%；GPT-2 训练相对所用基线达到 3 倍加速；Long Range Arena 达到 2.4 倍加速。论文还报告通过更长上下文改善 GPT-2 困惑度和长文档分类表现，并在 Path-X 与 Path-256 上取得高于随机水平的结果。上述数字是**论文实验结论**，不是对任意模型、GPU 或生产负载的保证。[原论文 PDF](https://papers.neurips.cc/paper_files/paper/2022/file/67d57c32e20fd0a7a302cb81d36e40d5-Paper-Conference.pdf)

# 行业价值、实际影响与边界

## 行业价值

FlashAttention 把系统优化的关注点从“算术复杂度”推进到“数据移动复杂度”。这套思维可迁移到注意力之外：在现代加速器上，算法设计需要与内存层级、专用矩阵单元、线程块调度和精度格式协同。其开源实现也把研究成果变成可复用基础设施，而不只是一组论文数字。

## 实际影响

**后续研究事实：**FlashAttention-2 继续减少非矩阵乘 FLOPs，并改进线程块和 warp 的并行划分；FlashAttention-3 针对 Hopper GPU 引入异步执行、warp specialization 和低精度路径；FlashAttention-4 面向 Blackwell 的非对称硬件扩展重新设计流水线，并采用 CuTe-DSL。PyTorch 在 2026 年公开了 FlexAttention 与 FlashAttention-4 后端的结合，用统一接口支持 score modification 与 block sparsity。[FlashAttention-2](https://proceedings.iclr.cc/paper_files/paper/2024/file/98ed250b203d1ac6b24bbcf263e3d4a7-Paper-Conference.pdf)；[FlashAttention-3](https://arxiv.org/abs/2407.08608)；[FlashAttention-4](https://proceedings.mlsys.org/paper_files/paper/2026/file/ae8b0b5838ba510daff1198474e7b984-Paper-Conference.pdf)；[PyTorch 官方博客](https://pytorch.org/blog/flexattention-flashattention-4-fast-and-flexible/)

## 影响边界

- 它降低的是注意力的内存占用与真实运行时间常数，并未把稠密标准注意力的二次计算复杂度变成线性。
- 加速依赖硬件、数据类型、head dimension、序列长度、因果掩码、前向或反向阶段，以及 kernel 与框架版本；论文数字不能外推为统一倍数。
- 训练阶段的收益不等于逐 token 解码阶段的收益。解码时 query 很短、KV cache 和内存访问模式不同，瓶颈也不同。
- 更快的注意力不会自动带来更好的模型质量。论文中的质量改善主要来自能够训练更长上下文，而非注意力函数本身改变。
- 对自定义 attention、复杂 mask、非 NVIDIA 硬件或新架构，仍可能需要专门实现、编译器生成或替代内核。

# 建议重点阅读的章节

1. **第 1 节 Introduction：**先理解为什么 FLOPs 不是完整成本模型，以及 IO-aware 的问题重构。
2. **第 2.1 节 Hardware Performance：**建立 HBM、SRAM、算术强度、memory-bound 与 compute-bound 的基本心智模型。
3. **第 3.1 节 Efficient Attention Algorithm：**精读 Algorithm 1，重点跟踪分块、running max、归一化因子和输出累积。
4. **第 3.2 节 IO Complexity：**理解论文如何把系统直觉形式化，并给出特定 SRAM 范围下的下界。
5. **第 4.3 节 Benchmarking Attention：**区分 kernel 级速度、端到端速度、显存与序列长度的关系。
6. **附录 B 与 C：**分别理解反向传播的重计算机制和 IO 复杂度证明。若只做应用，可先略读证明；若做 ML Systems 研究，应细读。

# 读者可以学到的核心方法与优势

- **先建真实成本模型：**不要用 FLOPs 替代延迟、吞吐或能耗；先判断算子受计算、带宽、通信还是调度限制。
- **用重计算换数据移动：**当算力增长快于内存带宽时，多做一些便宜计算，可能比读写大中间张量更快。
- **保持语义、重排执行：**创新不一定来自修改模型数学形式，也可以来自改变等价计算的执行顺序。
- **理论下界与工程 benchmark 互证：**IO 复杂度解释“为什么可能快”，端到端实验确认“在什么条件下真的快”。
- **把硬件演进视为持续变量：**FlashAttention-2/3/4 说明不存在一次写完、永久最优的 kernel；硬件资源比例变化后，瓶颈会迁移。

**分析判断：**FlashAttention 最值得学习的不是某段 CUDA 技巧，而是“从瓶颈出发重新组织等价计算”的研究范式。这一范式比某个具体 GPU 世代更耐久。

# 待思考问题与截至今日的解决状态

| 问题 | 状态 | 解决路径、相关论文与作者 |
|-|-|-|
| 能否充分利用后续 GPU 架构？ | 阶段性解决 | FlashAttention-2（Tri Dao）优化并行度与工作划分；FlashAttention-3（Jay Shah、Ganesh Bikshandi、Ying Zhang、Vijay Thakkar、Pradeep Ramani、Tri Dao）面向 Hopper；FlashAttention-4（Ted Zadouri、Markus Hoehnerbach、Jay Shah、Timmy Liu、Vijay Thakkar、Tri Dao）面向 Blackwell。每代硬件仍需重新适配，因此不是永久解决。 |
| 能否降低稠密注意力的二次计算量？ | 未由本路线解决 | FlashAttention 优化 IO 与常数，不改变稠密精确注意力的二次计算量。动态稀疏、线性注意力与状态空间模型从改变计算结构入手，但通常引入近似、模型改造或不同归纳偏置，尚无充分证据表明存在对所有任务统一占优的替代。 |
| 低精度 attention 能否兼顾速度与准确性？ | 部分解决 | FlashAttention-3 探索 FP8；SageAttention（Jintao Zhang、Jia Wei、Haofeng Huang、Pengle Zhang、Jun Zhu、Jianfei Chen）针对直接低比特量化的误差设计更稳健的量化方案，后续 SageAttention2/3 继续推进更低精度与训练场景。跨模型、跨训练阶段的无损性仍需逐任务验证。[SageAttention](https://arxiv.org/abs/2410.02367) |
| 能否高效支持自定义 mask 与新 attention 变体？ | 显著缓解 | FlexAttention（Juechu Dong、Boyuan Feng、Driss Guessous、Yanbo Liang、Horace He）提供可编程 score/mask 修改；2026 年 PyTorch 将其接入 FlashAttention-4 后端。FlashLight 则把更多 attention 变体的融合与分块转为编译器问题。复杂数据依赖模式仍可能需要定制。[FlexAttention](https://arxiv.org/abs/2412.05496)；[FlashLight](https://arxiv.org/abs/2511.02043) |
| 多 GPU 超长上下文如何扩展？ | 部分解决 | DistFlashAttn（Dacheng Li、Rulin Shao、Anze Xie、Eric P. Xing、Xuezhe Ma、Ion Stoica、Joseph E. Gonzalez、Hao Zhang）沿序列维度分布计算，引入因果负载均衡、通信计算重叠和面向重计算的 checkpoint。通信、负载均衡与集群拓扑仍是边界。[DistFlashAttn](https://arxiv.org/abs/2310.03294) |
| 能否跨 GPU 厂商和设备普适？ | 证据不足 | 公开实现已扩展至多类 NVIDIA GPU，并出现 AMD、TPU 等相关 kernel 工作；但不同后端的功能覆盖、精度、维护状态与性能差异较大。截至核验日，没有充分证据支持“同一实现跨所有加速器近似最优”。 |
| 更快 attention 是否等于长上下文能力已解决？ | 没有 | FlashAttention 使更长序列在资源上更可行，但信息检索、位置外推、长程推理、KV cache、数据质量和评测仍是独立问题。系统容量不等于模型能有效使用全部上下文。 |

**结论边界：**“阶段性解决”表示已有公开论文在特定硬件、任务或实现范围内给出方案，不表示问题已普遍关闭；“部分解决”表示关键障碍得到缓解但适用性仍有限；“证据不足”表示本次检索未获得足以支持强结论的一手证据。

# 如何把这篇论文转化为自己的能力

1. 先画出标准 attention 的张量生命周期：每一步在哪个内存层级、读写什么、哪些中间量按序列长度平方增长。
2. 手推一个分块在线 softmax 的小例子，验证分块结果与整行 softmax 一致。
3. 把论文实验表拆成 kernel microbenchmark 与端到端训练两类，不混用速度数字。
4. 对照 FlashAttention-2/3/4，记录每一代“硬件变化—新瓶颈—算法或调度调整”的因果链。
5. 在自己的模型上比较原生 SDPA 与 FlashAttention 时，同时记录序列长度、head dimension、数据类型、前向/反向、GPU 型号、显存峰值和端到端吞吐。

# 适合公开发布的平台

- **知乎：**适合发布带问题意识的深度技术解读，读者覆盖 AI 从业者、研究生、教师与科技投资群体，长文讨论和持续修订较友好。[平台入口](https://www.zhihu.com/)
- **微信公众号：**适合沉淀个人或机构的稳定读者，并通过社交关系传播；排版与系列化运营能力强，但外部检索和链接跳转体验需额外考虑。[平台入口](https://mp.weixin.qq.com/)
- **掘金：**开发者密度高，适合增加代码、benchmark 与工程实践，便于触达后端、基础设施和算法工程读者。[平台入口](https://juejin.cn/)
- **CSDN：**中文技术搜索覆盖广，适合教程化、可复现的版本；需要强化来源、环境与版本说明以建立专业辨识度。[平台入口](https://www.csdn.net/)
- **Hugging Face Blog：**适合英文版或中英双语版，全球开源 AI 社区相关性高，可与模型、数据集和 Space 项目联动。[平台入口](https://huggingface.co/blog)
- **Medium：**适合面向国际从业者与投资人发布英文叙事版，跨圈传播较方便；应保留论文、代码和作者主页的原始链接。[平台入口](https://medium.com/)
- **LinkedIn Articles：**适合突出产业影响、人才与基础设施趋势，容易触达研究负责人、创业者和投资人；技术细节可链接到完整博客。[平台入口](https://www.linkedin.com/)
- **个人博客或 GitHub Pages：**可长期维护、版本化并掌握内容所有权，适合作为权威母版，再向其他平台分发摘要。[GitHub Pages](https://pages.github.com/)

**发布建议：**以个人博客或 GitHub Pages 保存完整母版；知乎或公众号发布中文叙事版；掘金增加复现实验；Hugging Face Blog 或 Medium 发布英文版；LinkedIn 只发布产业影响摘要并回链全文。

# 来源与结论标注说明

文中“论文原始结论”来自 NeurIPS 官方论文页面与 PDF；“后续研究事实”来自相应会议、arXiv、作者主页或 PyTorch 官方材料；“分析判断”均明确标注，不冒充论文结论。速度数字仅保留来源报告的实验口径，不转换为普遍承诺。

- [FlashAttention，NeurIPS 2022 官方页面](https://papers.neurips.cc/paper_files/paper/2022/hash/67d57c32e20fd0a7a302cb81d36e40d5-Abstract-Conference.html)
- [FlashAttention-2，ICLR 官方 PDF](https://proceedings.iclr.cc/paper_files/paper/2024/file/98ed250b203d1ac6b24bbcf263e3d4a7-Paper-Conference.pdf)
- [FlashAttention-3，arXiv 页面](https://arxiv.org/abs/2407.08608)
- [FlashAttention-4，MLSys 2026 官方 PDF](https://proceedings.mlsys.org/paper_files/paper/2026/file/ae8b0b5838ba510daff1198474e7b984-Paper-Conference.pdf)
- [FlashAttention 官方开源仓库](https://github.com/Dao-AILab/flash-attention)
