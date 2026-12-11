# FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning

- **首次推送日期：** 2026-11-09
- **作者：** Tri Dao
- **会议/期刊：** ICLR 2024
- **发表年份：** 2023
- **ArXiv ID：** 2307.08691
- **唯一标识：** arxiv:2307.08691; doi:10.48550/arXiv.2307.08691; iclr:98ed250b203d1ac6b24bbcf263e3d4a7
- **官方论文页：** https://arxiv.org/abs/2307.08691
- **原始飞书学习博客：** https://bytedance.larkoffice.com/docx/AOKfdGuPYofJaLxWWTLcBqLunhh

---
# FlashAttention-2 精读：从 IO 感知到 GPU 工作划分，为什么注意力还能再快一倍

> **今日主推：***FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning*  
> **作者：** Tri Dao  
> **发表：** ICLR 2024；预印本首次提交于 2023 年 7 月 17 日  
> **唯一标识：** arXiv:2307.08691；DOI: 10.48550/arXiv.2307.08691  
> **官方页面：**[arXiv](https://arxiv.org/abs/2307.08691)｜[ICLR 官方论文 PDF](https://proceedings.iclr.cc/paper_files/paper/2024/file/98ed250b203d1ac6b24bbcf263e3d4a7-Paper-Conference.pdf)｜[arXiv 合法公开 PDF](https://arxiv.org/pdf/2307.08691)

## 一、为什么今天推荐它

FlashAttention 初代建立了一个重要范式：优化深度学习算子，不能只数 FLOPs，还要把 GPU 的分层存储和数据搬运成本纳入算法设计。FlashAttention-2 则进一步说明，**有了正确算法还不够，线程块、warp 与序列维度上的工作划分同样决定真实性能**。

这篇论文适合三类读者：做大模型训练与推理系统的工程师，可以学习如何从性能剖析走向内核重构；做算法研究的人，可以理解“数学等价、实现不同”为何会产生数量级明显的吞吐差异；关注 AI 基础设施的研究者与投资人，可以据此判断算力效率提升究竟来自模型结构、数值精度，还是软硬件协同。

台账查重结果也支持本次推荐：历史记录中已有 FlashAttention 初代（arXiv:2205.14135），但没有 FlashAttention-2。两者标题、ArXiv ID 与 DOI 均不同；后者是同一研究系列中的独立后续论文，符合“系列后续论文可推荐、唯一标识必须不同”的规则。

## 二、作者及可核验履历

论文作者 Tri Dao 目前是普林斯顿大学计算机科学助理教授，领导 Dao AI Lab，同时担任 Together AI 联合创始人兼首席科学家；此前在斯坦福大学计算机科学系取得博士学位。他的个人主页将研究方向概括为机器学习与系统，重点包括硬件感知算法、训练与推理效率，以及具有长程记忆的序列模型。[作者主页](https://tridao.me/)

其公开履历显示，他也是 FlashAttention、Mamba 与结构化状态空间模型等研究线的重要作者。个人主页列出的荣誉包括 ICML 2022 Outstanding Paper runner-up、COLM 2024 Outstanding Paper，以及 MLSys 2026 Best Paper Honorable Mention。这些信息来自作者本人维护的主页与公开简历，而非二手人物介绍。

## 三、论文原始问题：FlashAttention 为什么仍不够快

**以下是论文原始结论。**

FlashAttention 初代通过 tiling 与重计算，避免把巨大的注意力中间矩阵反复写入和读出 HBM，在不做近似的情况下显著降低显存占用与运行时间。然而，FlashAttention-2 论文指出，初代实现仍只达到理论峰值 FLOPs/s 的 25%–40%，明显落后于高度优化的矩阵乘法 GEMM。

作者将低效归因于两类工作划分问题：不同 thread block 之间的并行度不足，可能造成低 occupancy；同一 thread block 内不同 warp 的分工不理想，带来额外的共享内存读写与同步。换句话说，瓶颈已不再只是 HBM 数据搬运，而是“如何让更多计算单元持续做高价值的矩阵乘法”。

## 四、三项核心改进

### 1. 减少非矩阵乘法 FLOPs

**论文原始结论：** 作者调整在线 softmax 与输出更新的计算顺序，减少 rescaling、边界检查等非 matmul 运算。原因很直接：GPU 对矩阵乘法的执行能力远高于通用浮点运算；相同数量的 FLOPs，非 matmul 操作往往更昂贵。

**可学习的方法：** 优化目标不应是笼统的“减少总 FLOPs”，而要按硬件执行单元拆分 FLOPs。高吞吐算子设计应尽量把工作推向最擅长的单元，并压缩无法被专用矩阵单元吞吐的操作。

### 2. 沿序列维度增加 thread block 并行

**论文原始结论：** 初代主要沿 batch size 与 attention head 维度并行。当 batch 较小或 head 数较少时，GPU 上可并行的 thread block 不够。FlashAttention-2 进一步沿序列维度切分，即使是单个 attention head，也能由多个 thread block 并行计算，从而提高 occupancy。

**可学习的方法：** 并行轴不是固定的。面对大张量算子，需要根据真实工作负载检查 batch、head、sequence、feature 等维度，寻找能够暴露更多独立任务且不会引入过高归并成本的轴。

### 3. 重划 warp 间工作，减少共享内存通信

**论文原始结论：** FlashAttention-2 重新设计同一 thread block 内各 warp 对 Q、K、V 的处理方式，让 warp 之间减少通过共享内存交换中间结果。其核心不是简单增加 warp，而是减少同步与共享状态。

**可学习的方法：** 并行程序的有效吞吐由计算、通信、同步三者共同决定。把计算平均分配给更多执行单元，不代表更快；如果划分产生大量跨 warp 通信，理论并行度会被同步开销抵消。

## 五、性能结果应该怎样读

**论文原始结论：** 在 A100 上，FlashAttention-2 相比 FlashAttention 约有 2 倍加速，达到理论峰值 FLOPs/s 的 50%–73%。用于端到端训练 GPT 风格模型时，论文报告单张 A100 最高达到 225 TFLOPs/s，并达到 72% model FLOPs utilization。

这些结果的价值在于，论文不仅报告微内核加速，也给出端到端训练验证。但不能把单一硬件上的峰值数字直接外推到所有部署环境：速度取决于 GPU 代际、序列长度、head dimension、是否使用 causal mask、训练或推理阶段，以及整个模型中 attention 的耗时占比。

## 六、行业价值、实际影响与边界

### 行业价值

FlashAttention-2 展示了一条可复用的基础设施路线：保持精确 softmax attention 的数学语义，通过算法与 GPU 内核协同，换取更高训练吞吐和更低显存压力。它尤其适合长上下文训练、微调与 prefill 阶段，因为这些场景需要处理较大的注意力矩阵，并有较充分的并行工作量。

它还把“硬件感知算法”从理念推进为工程方法：先用 roofline、occupancy、共享内存流量与 warp 通信分析瓶颈，再改算法与调度，而不是只在 Python 层堆叠算子融合。

### 影响边界

**分析判断：** FlashAttention-2 优化的是精确注意力的实现效率，并没有改变 self-attention 随序列长度增长的二次计算复杂度。它降低了中间矩阵的显存物化成本，但不是线性注意力，也不能从根本上消除超长上下文的计算增长。

其论文数字主要来自 NVIDIA A100。不同 GPU 的计算、共享内存、特殊函数单元与异步流水能力不同，因此内核需要随硬件代际重做。对单 token decode 而言，瓶颈常偏向 KV cache 读取与内存带宽，FlashAttention-2 的收益通常不如训练和 prefill 阶段稳定。

此外，算子更快不等于应用质量更好。它保持数学等价，主要改变成本与速度；模型能否有效利用更长上下文，仍取决于训练数据、位置编码、检索策略与评测设计。

## 七、建议重点阅读的章节

- **摘要与 Introduction：** 先建立性能问题与三项贡献的整体框架，注意作者如何从初代 FlashAttention 的 FLOPs 利用率反推新瓶颈。
- **Background：** 重点理解标准 attention、online softmax、HBM 与 SRAM 之间的数据移动，以及 FlashAttention 初代的 tiling 逻辑。
- **FlashAttention-2 Algorithm：** 精读减少非 matmul FLOPs、序列维度并行和 warp 工作划分三部分；这是全文的核心。
- **Empirical Evaluation：** 分开看 attention kernel benchmark 与端到端 GPT 训练结果，避免用微内核峰值替代系统级收益。
- **Discussion 与限制：** 对照硬件型号、head dimension、mask、精度和工作负载，建立可迁移与不可迁移的边界。

## 八、读者可学习的核心方法与优势

- **从“复杂度”走向“硬件成本模型”：** 同样的渐进复杂度，HBM 流量、共享内存通信和占用率可以造成巨大实际差异。
- **把性能剖析转化为算法改写：** 论文不是对现有 CUDA 代码做局部调参，而是根据瓶颈重新组织计算与并行结构。
- **端到端验证：** 同时报告 kernel 与模型训练结果，有助于识别局部加速能否传导到系统吞吐。
- **保持数学精确性：** 与稀疏或近似注意力不同，FlashAttention-2 不通过牺牲注意力计算精度来换取速度，降低了模型迁移与效果回归风险。
- **系列化适配硬件：** 后续 FlashAttention-3 与 FlashAttention-4 表明，高性能内核不是“一次写完”，而是随 GPU 架构变化持续重构。

## 九、现存待思考问题与截至 2026 年 11 月 9 日的进展

### 问题 1：能否充分利用新一代 GPU 的异步能力与低精度计算？

**截至执行日：已被部分解决，但不是一次性解决。**

后续论文 [FlashAttention-3](https://arxiv.org/abs/2407.08608) 由 Jay Shah、Ganesh Bikshandi、Ying Zhang、Vijay Thakkar、Pradeep Ramani、Tri Dao 合作完成，并发表于 NeurIPS 2024。它针对 NVIDIA Hopper H100，引入异步执行、warp specialization 与 FP8 支持。论文报告 FP16 相比 FlashAttention-2 的前向加速为 1.5–2.0 倍，最高达到 740 TFLOPs/s；FP8 接近 1.2 PFLOPs/s，并通过 block quantization 与 incoherent processing 降低低精度数值误差。

这说明 FlashAttention-2 留下的 H100 与 FP8 方向有明确后续路径，但解决方案依赖 Hopper 特性，不能视为跨硬件的普适终局。

### 问题 2：当硬件各单元非对称升级时，旧内核还能直接迁移吗？

**截至执行日：Blackwell 场景已有后续方案，但硬件迁移问题仍长期存在。**

[FlashAttention-4](https://proceedings.mlsys.org/paper_files/paper/2026/hash/ae8b0b5838ba510daff1198474e7b984-Abstract-Conference.html) 由 Ted Zadouri、Markus Hoehnerbach、Jay Shah、Timmy Liu、Vijay Thakkar、Tri Dao 完成，发表于 MLSys 2026，并获 Best Paper Honorable Mention。论文针对 B200 与 GB200 的非对称硬件扩展，重新设计流水线、指数函数处理、softmax rescaling 与后向传播的数据移动；官方摘要报告 BF16 在 B200 上相对 cuDNN 9.13 最高加速 1.3 倍，相对 Triton 最高加速 2.7 倍，达到 1613 TFLOPs/s 与 71% 利用率。

**后续研究结论：** 同一个 attention 算法家族必须随硬件重新识别瓶颈。张量核心变快后，共享内存、指数运算等非 matmul 单元会成为新限制。

### 问题 3：能否跨 NVIDIA GPU，扩展到 AMD、NPU、TPU 等硬件？

**截至执行日：有探索，但尚无充分证据表明已形成统一、成熟、等性能的跨硬件方案。**

FlashAttention-2 作者在发布时就把 AMD GPU 与其他设备列为未来方向。后续存在面向 NPU、低资源 GPU 和多种编译框架的工作，但本次核验未获得足够的一手证据，证明一个统一实现可以在不同硬件上同时达到与各自手工优化内核相当的性能。因此，这仍是开放的系统研究问题。

### 问题 4：能否解决解码阶段的 KV cache 与带宽瓶颈？

**截至执行日：仅部分解决，且需要与注意力结构或服务系统联合设计。**

FlashAttention-2 对大块矩阵计算更有优势，而增量解码常需读取不断增长的 KV cache。后续研究开始从共享或压缩 KV 状态、提高算术强度、分页缓存、prefix caching 与专用 decode attention 等路径切入。这些路径并非由 FlashAttention-2 单独完成，说明“训练／prefill 内核优化”和“decode 服务优化”应被视为不同问题。

### 问题 5：能否突破二次复杂度？

**截至执行日：FlashAttention 系列没有解决这一问题。**

FlashAttention-3 与 FlashAttention-4 继续优化精确 softmax attention 的硬件效率，但计算量仍随序列长度二次增长。线性注意力、状态空间模型、稀疏注意力和混合架构提供了不同方向，却通常改变模型结构、归纳偏置或训练方式。它们是替代路径，不应被表述为 FlashAttention-2 的直接“问题已解决”。

## 十、复现实验与工程检查清单

先固定硬件、CUDA／编译器版本、精度、序列长度、head dimension、causal mask 与 dropout，再比较实现；同时记录 kernel latency、端到端吞吐、峰值显存和数值误差。微基准应包含 warm-up 与重复测量，端到端实验则需要说明模型其余算子是否已优化。

如果要迁移到业务，建议逐步验证：先做 attention 输出与梯度一致性，再做单层性能，最后做完整模型训练或推理。只有 kernel 更快但模型总耗时不变时，应重新检查 attention 在整体 profile 中的占比，而不是继续微调该内核。

## 十一、适合公开发布的平台与优势

以下为发布策略建议，属于分析判断，不是论文结论。

- **知乎：** 适合长文精读、概念拆解与问答传播，便于覆盖 AI 从业者、学生和跨领域读者。
- **微信公众号：** 适合建立稳定订阅关系，承载系列化论文解读，并可围绕训练系统、推理优化形成专题。
- **掘金：** 工程读者集中，适合加入 CUDA、PyTorch、Triton 或性能调优实践，突出可复现步骤。
- **CSDN：** 搜索覆盖较广，适合发布带环境配置、代码入口与排错记录的技术版本。
- **GitHub Pages／个人博客：** 便于长期维护、版本更新、托管公式与代码，并形成可引用的个人知识库。
- **Medium／Substack：** 适合英文改写后触达国际研究、工程和投资读者，也便于持续经营专题通讯。

建议采用“一篇母稿、多平台适配”：个人博客保存最完整版本；知乎和公众号突出叙事与影响边界；掘金、CSDN 增加复现细节；Medium 或 Substack 再做英文改写。不要把论文中的 A100 峰值数字直接改写成普遍成本承诺。

## 结语

FlashAttention-2 最值得学习的，不只是“注意力快了约一倍”，而是一套研究方法：用硬件成本模型定位瓶颈，以算法重排和并行划分解决瓶颈，再用微内核与端到端任务双重验证。后续 FlashAttention-3 与 FlashAttention-4 又证明，软硬件协同不是一次优化，而是一条随硬件演进不断重做性能模型的研究路线。

如果只记住一句话，可以是：**高性能 AI 系统的关键，不只是减少计算，而是把正确的计算放到正确的硬件单元，并用正确的并行方式持续喂饱它。**
