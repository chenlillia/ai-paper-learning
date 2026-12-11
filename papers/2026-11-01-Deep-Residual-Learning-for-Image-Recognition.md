# Deep Residual Learning for Image Recognition

- **首次推送日期：** 2026-11-01
- **作者：** Kaiming He；Xiangyu Zhang；Shaoqing Ren；Jian Sun
- **会议/期刊：** CVPR 2016
- **发表年份：** 2016
- **ArXiv ID：** 1512.03385
- **唯一标识：** arxiv:1512.03385; doi:10.1109/CVPR.2016.90
- **官方论文页：** https://arxiv.org/abs/1512.03385
- **原始飞书学习博客：** https://bytedance.larkoffice.com/docx/RkqVd07QOoLqfKxepBlcS1gOngr

---
<title>ResNet：一次改写深度学习网络设计范式的残差学习革命</title>

论文：**Deep Residual Learning for Image Recognition**

作者：Kaiming He、Xiangyu Zhang、Shaoqing Ren、Jian Sun｜CVPR 2016｜ArXiv 1512.03385｜DOI 10.1109/CVPR.2016.90

[arXiv 官方页面](https://arxiv.org/abs/1512.03385)

[CVF 官方公开 PDF](https://www.cv-foundation.org/openaccess/content_cvpr_2016/app/S04-02.pdf)

[DOI 官方入口](https://doi.org/10.1109/CVPR.2016.90)

> 如果只读一篇论文来理解“为什么现代深度网络可以稳定堆叠很多层”，ResNet 是最合适的起点之一。它没有用复杂机制掩盖问题，而是把优化困难重新表述为“学习残差是否比直接学习目标映射更容易”，再用极简的恒等捷径给出答案。

# 为什么推荐这篇论文

ResNet 的价值不只是一套图像分类架构。它提供了一种可迁移的设计思想：当系统难以直接学会复杂变换时，为信息和梯度保留一条低阻力路径，让可学习模块只负责相对基线的增量。论文把问题、假设、结构设计和大规模实验连成了清晰证据链，非常适合学习如何把一个优化障碍转化为架构原则。

**查重说明：**执行前已读取“AI论文推荐去重台账”中“已推送论文”数据表的全部记录。台账当时共有 9 条记录且无后续分页；标准化标题、ArXiv ID 1512.03385、DOI 10.1109/CVPR.2016.90 均未命中，因此本次属于首次推送。

# 作者与可核验履历

- **Kaiming He（何恺明）**：论文发表时任职 Microsoft Research Asia。其 MIT 官方主页显示，他现为 MIT EECS 终身教职副教授，并兼职担任 Google DeepMind Distinguished Scientist；此前曾在 FAIR 和 MSRA 工作。主页同时列出 Faster R-CNN、Mask R-CNN、MoCo、MAE 等代表作。[来源：MIT 个人主页](https://people.csail.mit.edu/kaiming/)
- **Xiangyu Zhang（张祥雨）**：原论文署名机构为 Microsoft Research Asia。旷视官方研究页面可核验其参与 ShuffleNet、DetNAS 等后续工作。由于公开网页存在同名作者风险，本文不对其截至执行日的现职作进一步断言。[来源：Megvii Research](https://en.megvii.com/megvii_research/learning/1/p/14?isposition=true)
- **Shaoqing Ren（任少卿）**：原论文署名机构为 Microsoft Research Asia。蔚来 2024 年公开材料称其为自动驾驶研发副总裁；该信息仅代表该材料发布时状态，不作为 2026 年最新任职证明。[来源：NIO 公开材料](https://us.nio.com/news/nio-in-march)
- **Jian Sun（孙剑）**：原论文署名机构为 Microsoft Research Asia。旷视官方研究页面称其为首席科学家，并列出其团队在计算机视觉、深度学习等方向的研究。[来源：Megvii Research](https://en.megvii.com/megvii_research/learning/1/p/4?isposition=true)

# 论文要解决的真正问题

**论文原始结论：**更深的普通网络并不必然更容易获得更低训练误差。作者观察到，随着深度增加，准确率先饱和、随后快速下降；更关键的是，深层模型的**训练误差也更高**，所以这不是单纯的过拟合。论文把它称为 degradation problem，即退化问题。

这一区分很重要。梯度消失或爆炸会让网络从一开始就难以收敛，而论文讨论的退化发生在归一化初始化和中间归一化已能让深层网络开始收敛之后。作者由此把问题从“梯度是否存在”推进到“优化器是否容易找到至少不差于浅层网络的解”。

# 核心机制：不直接学习 H(x)，而学习 F(x)=H(x)-x

普通堆叠层尝试直接拟合目标映射 H(x)。ResNet 改为让若干权重层拟合残差 F(x)，并通过恒等捷径把输入 x 直接加回：

$$H(x)=F(x)+x$$

**论文原始判断：**如果最优映射接近恒等映射，把残差推向零应当比让多层非线性网络完整地拟合恒等映射更容易。捷径连接不引入额外参数，也不会增加恒等路径上的计算复杂度；当输入与输出维度不同时，论文使用投影捷径或补零等方式对齐维度。

**分析判断：**残差块的关键不只是“多加一条线”，而是把模型的默认行为从“每层都必须重写表示”变成“可以保留已有表示，只学习必要改动”。这是一种优化上的先验，而不是对所有任务都更优的数学保证。

# 实验结果应该怎样读

**论文原始结果：**在 ImageNet 上，残差网络在增加深度后持续获得收益，论文报告的集成模型 top-5 error 为 3.57%，并称其在 ILSVRC 2015 的分类、定位、检测任务中取得领先结果。论文还将残差表示迁移到 PASCAL VOC 与 MS COCO 的检测、分割任务，说明它不只是一个分类器技巧。

**影响边界：**这些结果来自当时的数据集、训练配方和卷积网络范式。它们证明残差学习显著缓解了特定架构的优化退化，但不证明“网络越深越好”，也不证明残差连接会自动解决数据偏差、鲁棒性、可解释性、算力成本或任务错配。

# 建议重点阅读的章节与板块

1. **引言中的 degradation problem 与构造性论证：**先弄清作者为何认为深层网络至少应能复制浅层网络的解。这是全文的问题定义。
2. **第 3 节 Deep Residual Learning：**重点看 residual learning、identity shortcut、维度变化时的 projection shortcut，以及 basic block 与 bottleneck design。
3. **第 4.1 节 ImageNet Classification：**对照 plain network 与 residual network 的训练误差，理解证据为何指向优化难度而非过拟合。
4. **第 4.2—4.4 节检测与分割迁移：**观察作者如何验证表示的通用性，而不是只报告单一分类基准。
5. **图表优先：**先读训练误差曲线、网络结构表和消融对照，再回到公式；这样更容易把机制与证据对应起来。

# 可以带走的核心方法与优势

- **把失败现象精确分类。**训练误差升高与测试误差升高对应不同问题；先区分优化失败和泛化失败，再设计机制。
- **用构造性基线建立反常识。**更深模型理论上可通过额外层实现恒等映射而不差于浅层模型；现实结果更差，便暴露出现有参数化与优化的缺口。
- **让默认路径简单，让学习路径承担增量。**恒等捷径是一条无需学习的基线，残差分支专注于修正。
- **在多尺度任务上验证机制。**论文不只比较单个深度，还覆盖 ImageNet、CIFAR 和检测、分割任务，增强了结论的外部有效性。
- **架构创新要兼顾工程可用性。**恒等捷径参数成本低，bottleneck 结构控制计算量，使“更深”具有可训练和可部署的可能。

# 现存待思考问题，以及后续研究解决到哪里

| 问题 | 截至 2026-11-01 的状态 | 后续路径与证据 |
|-|-|-|
| 残差块内怎样保持更干净的信息与梯度通路？ | 部分解决，形成成熟改进。 | He、Zhang、Ren、Sun 在 *Identity Mappings in Deep Residual Networks* 中分析恒等捷径与激活位置，提出 pre-activation residual unit；论文报告 CIFAR-10 上 1001 层模型的 4.62% error，并给出 ImageNet 200 层实验。[Springer 官方页](https://link.springer.com/chapter/10.1007/978-3-319-46493-0_38) |
| 极深网络训练时间长、有效深度是否都必要？ | 部分缓解，未被普遍“解决”。 | Gao Huang、Yu Sun、Zhuang Liu、Daniel Sedra、Kilian Q. Weinberger 提出 stochastic depth：训练时随机跳过残差块，测试时使用完整深度，以缩短有效训练路径并起到正则化作用。它改善特定卷积网络训练，但不意味着所有深层模型均可无代价扩展。[Springer 官方页](https://link.springer.com/chapter/10.1007/978-3-319-46493-0_39) |
| 特征复用能否比逐块相加更高效？ | 出现了有力替代路径，但没有统一最优答案。 | Gao Huang、Zhuang Liu、Laurens van der Maaten、Kilian Q. Weinberger 在 DenseNet 中让各层接收此前所有层的特征并采用拼接，强调特征传播与复用；论文报告在相近表现下可减少参数或计算，但代价包括连接和内存模式变化。[arXiv 官方页](https://arxiv.org/abs/1608.06993) |
| 残差连接为何有效，是否存在完整统一理论？ | 尚无充分证据表明已有单一理论完全解释。 | 后续工作从优化景观、动力系统、集成视角和信息传播等方向解释 ResNet；不同解释覆盖不同假设与尺度。本文未获得足以支持“统一理论已完成”的一手证据，因此保留为开放问题。 |
| 残差连接能否自动带来鲁棒、公平、可解释和低成本？ | 没有。 | 这些属性受数据、目标函数、训练方法、评测分布与系统约束共同影响。残差结构解决的是表示与优化路径问题，不能替代针对安全、偏差、能耗和可解释性的专门设计与评测。 |

# 行业价值、实际影响与影响边界

**可核验事实：**何恺明的 MIT 主页称残差连接已被用于 Transformer、AlphaGo Zero、AlphaFold 等现代模型，并列出 ResNet 获得 CVPR 2016 Best Paper 与 CVPR 2026 Test of Time Award。这里可以确认的是：残差连接已经从卷积视觉网络扩展为广泛使用的架构组件。

**分析判断：**ResNet 的长期行业价值在于降低了深层表征网络的研发门槛，并提供可复用 backbone 思路；它对检测、分割、识别以及后来的多种深度架构产生了基础设施式影响。但“使用残差连接”不等于“沿用原始 ResNet”，更不能把任何采用 skip connection 的系统成果全部归因于这篇论文。

**投资与产业观察边界：**残差结构是通用技术积木，难以单独形成持久商业壁垒。更值得评估的是团队能否围绕数据、任务定义、训练效率、软硬协同、部署成本和反馈闭环形成系统优势。

# 一条高效学习路线

1. 先复述退化问题，并明确它为什么不等于过拟合或梯度消失。
2. 手写普通映射与残差映射，解释当 H(x) 接近 x 时，为什么学习 F(x) 接近零可能更容易。
3. 对照 plain 与 residual 的训练曲线，只讨论证据支持的结论。
4. 实现一个 basic block 和一个 bottleneck block，检查维度变化时 shortcut 的处理。
5. 阅读 Identity Mappings，理解 pre-activation 如何进一步清理信息路径。
6. 再比较 stochastic depth 与 DenseNet，区分“缩短训练路径”和“增强特征复用”两条演进路线。

# 适合公开发布的平台与优势

| 平台 | 更适合的读者 | 发布优势 |
|-|-|-|
| 微信公众号 | AI 从业者、管理者、投资人 | 适合完整长文、系列化运营与私域传播，可把技术机制与产业判断放在同一篇文章中。 |
| 知乎 | 工程师、学生、研究者 | 搜索可发现性较强，适合围绕“为什么有效”“如何复现”等问题展开讨论，并持续修订。 |
| CSDN | 开发者、工程实践者 | 技术教程与代码检索场景明确，适合补充 PyTorch 实现、消融实验和工程踩坑。 |
| 博客园 | 偏长期沉淀的技术读者 | 适合结构化长文和系列笔记，页面相对克制，便于持续维护个人知识库。 |
| Medium | 国际 AI 从业者与产品、投资读者 | 适合发布英文改写版，扩大国际读者覆盖；需根据读者背景减少本土语境依赖。 |
| LinkedIn | 产业专家、教授、投资人与招聘网络 | 适合发布精炼观点版并链接长文，用职业身份和讨论网络触达跨领域读者。 |
| 个人网站或 GitHub Pages | 研究者、长期关注者 | 内容控制权和可维护性强，便于保留公式、引用、代码与版本记录，形成可积累的论文学习档案。 |

# 结语：ResNet 最值得学的不是一个模块，而是一种提问方式

面对“网络更深却更难训练”，ResNet 没有把问题归结为深度本身，而是追问：有没有一种参数化方式，让更深模型至少容易退回到浅层模型？恒等捷径给出了一个简洁答案。

今天再读这篇论文，最值得带走的是三件事：准确区分失败类型；用可构造的基线暴露优化缺口；让系统保留简单可靠的默认路径，只学习必要的增量。后续研究已经显著改善残差单元、训练效率和特征复用，但关于统一理论、效率边界与可信性的问题仍然开放。

# 来源说明

- 原论文事实：[arXiv 官方页](https://arxiv.org/abs/1512.03385)；[CVF 官方公开 PDF](https://www.cv-foundation.org/openaccess/content_cvpr_2016/app/S04-02.pdf)；[DOI](https://doi.org/10.1109/CVPR.2016.90)。
- 作者履历：[Kaiming He 的 MIT 官方主页](https://people.csail.mit.edu/kaiming/)；[Megvii Research](https://en.megvii.com/megvii_research/learning/1/p/4?isposition=true)；[NIO 公开材料](https://us.nio.com/news/nio-in-march)。
- 后续研究：[Identity Mappings in Deep Residual Networks](https://link.springer.com/chapter/10.1007/978-3-319-46493-0_38)；[Deep Networks with Stochastic Depth](https://link.springer.com/chapter/10.1007/978-3-319-46493-0_39)；[Densely Connected Convolutional Networks](https://arxiv.org/abs/1608.06993)。

**结论标注规则：**文中“论文原始结论”指 ResNet 原论文直接提出或报告的内容；“后续研究结论”来自列明的后续论文；“分析判断”是基于上述证据的解释，不应当作原作者主张。
