# An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale

- **首次推送日期：** 2026-12-01
- **作者：** Alexey Dosovitskiy; Lucas Beyer; Alexander Kolesnikov; Dirk Weissenborn; Xiaohua Zhai; Thomas Unterthiner; Mostafa Dehghani; Matthias Minderer; Georg Heigold; Sylvain Gelly; Jakob Uszkoreit; Neil Houlsby
- **会议/期刊：** ICLR 2021
- **发表年份：** 2021
- **ArXiv ID：** 2010.11929
- **唯一标识：** arxiv:2010.11929 | doi:10.48550/arXiv.2010.11929 | openreview:YicbFdNTTy
- **官方论文页：** https://arxiv.org/abs/2010.11929
- **原始飞书学习博客：** https://bytedance.larkoffice.com/docx/BBDBd06Ono0zAWxHmdvcXYfTnhb

---
<title>从像素到词元：Vision Transformer 的突破、边界与后续答案</title>

# 从像素到词元：重读 Vision Transformer 的真正突破、边界与后续答案

> **当日主推论文**：*An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale*  
> **作者**：Alexey Dosovitskiy、Lucas Beyer、Alexander Kolesnikov、Dirk Weissenborn、Xiaohua Zhai、Thomas Unterthiner、Mostafa Dehghani、Matthias Minderer、Georg Heigold、Sylvain Gelly、Jakob Uszkoreit、Neil Houlsby  
> **发表**：ICLR 2021  
> **唯一标识**：arXiv:2010.11929；DOI:10.48550/arXiv.2010.11929；OpenReview:YicbFdNTTy  
> **官方论文页**：[arXiv](https://arxiv.org/abs/2010.11929)  
> **合法公开 PDF**：[arXiv PDF](https://arxiv.org/pdf/2010.11929)  
> **官方代码与预训练模型**：[Google Research Vision Transformer](https://github.com/google-research/vision_transformer)

## 一、为什么今天仍值得精读这篇论文

ViT 的里程碑意义，不是“第一次把注意力用于视觉”，也不是“证明卷积已无用”。它真正完成的是一次极简而有力的验证：把图像切成固定大小的 patch，将 patch 线性映射为 token 序列，几乎原样使用标准 Transformer Encoder；当预训练数据和模型规模足够大时，这种缺少视觉专用归纳偏置的架构，可以在多个图像识别基准上匹敌或超过强 CNN 基线。[论文原文](https://arxiv.org/pdf/2010.11929)

这篇论文因此特别适合学习三件事：如何用极简设计检验一个大假设；如何把“架构优越性”拆成数据规模、计算预算和迁移性能的受控比较；以及如何在论文中主动暴露结论成立的条件，而不是把局部胜利包装成普遍规律。

## 二、作者与可核验的核心履历

论文署名页显示，作者团队当时来自 **Google Research, Brain Team**；Alexey Dosovitskiy、Lucas Beyer、Alexander Kolesnikov、Dirk Weissenborn、Xiaohua Zhai标注为同等技术贡献，Alexey Dosovitskiy与Neil Houlsby标注为同等指导。[论文 PDF](https://arxiv.org/pdf/2010.11929)

第一作者 Alexey Dosovitskiy 在 ViT 之前已长期研究计算机视觉。弗赖堡大学计算机视觉组的官方研究与出版记录可核验其参与的代表性工作，包括 FlowNet、FlowNet 2.0、用卷积网络生成椅子等物体、视觉表征反演等。[弗赖堡大学计算机视觉组](https://lmb.informatik.uni-freiburg.de/)[FlowNet 2.0 官方论文](https://lmb.informatik.uni-freiburg.de/Publications/2017/IMSKDB17/paper-FlowNet_2_0__CVPR_old_version.pdf)

Neil Houlsby 在本论文中是同等指导作者；论文署名能直接核验其当时同属 Google Research, Brain Team。关于作者此后的最新任职，本文不采用缺乏权威主页直接支持的第三方履历信息，因此不作确定性陈述。

## 三、论文到底做了什么

### 3.1 把图像翻译成 Transformer 可接受的序列

给定图像，ViT 将其划分为不重叠的固定大小 patch，把每个 patch 展平后做可学习的线性投影，得到 patch embeddings。模型在序列前加入可学习的分类 token，并叠加可学习的一维位置编码，再送入标准 Transformer Encoder。编码器使用 Pre-LayerNorm、多头自注意力、MLP 和残差连接；最终用分类 token 的输出表示整幅图像。[论文第 3.1 节](https://arxiv.org/pdf/2010.11929)

高分辨率微调时，patch 大小保持不变，序列随图像分辨率增长；预训练位置编码通过二维插值适配新网格。这一处理连同初始 patch 切分，是原始 ViT 中少数显式引入二维图像结构的地方。[论文第 3.2 节](https://arxiv.org/pdf/2010.11929)

### 3.2 用规模实验回答“归纳偏置能否被数据替代”

论文比较了 ImageNet、ImageNet-21k 和 JFT-300M 等不同预训练规模。作者发现，在较小数据集上，大型 ViT 比同等计算量的 ResNet 更容易过拟合；数据规模增加后，ViT 逐步反超。这支持的不是“归纳偏置没有价值”，而是更精确的条件性判断：**卷积的局部性与平移等变性在数据不足时非常有用；数据充足时，模型可以从数据中学习相关结构。**[论文第 4.3 节](https://arxiv.org/pdf/2010.11929)

在论文报告的最大规模设定中，ViT-H/14 达到 ImageNet 88.55%、ImageNet-ReaL 90.72%、CIFAR-100 94.55%，并在 VTAB 的 19 项任务上取得 77.63% 的平均结果。作者同时提醒，预训练效率不只由架构决定，也受训练日程、优化器和正则化等因素影响。[论文表 2](https://arxiv.org/pdf/2010.11929)

## 四、行业价值、实际影响与影响边界

### 4.1 行业价值

**论文原始结论**：大规模预训练配合迁移学习时，纯 Transformer 可以直接处理图像 patch 序列，并在多项图像分类任务上达到很强的效果；在论文的受控比较中，ViT 在相同性能附近呈现更有利的预训练计算权衡。[论文摘要与第 4.4 节](https://arxiv.org/pdf/2010.11929)

**本文分析判断**：ViT 的产业价值首先是“统一建模接口”。图像被表示为 token 序列后，视觉模型可以大量复用 Transformer 的架构、训练设施和扩展经验。其次，它把模型设计的重心从人工注入局部先验，转向数据、规模、预训练目标和迁移方式的联合设计，为后续视觉基础模型提供了清晰起点。

### 4.2 影响边界

这篇论文不能支持以下夸张结论：

- 不能据此断言 CNN 已被彻底淘汰。原论文明确显示，小规模数据下卷积归纳偏置仍有优势。
- 不能把 JFT-300M 预训练结果直接外推到普通团队的有限数据与有限算力环境。
- 不能把分类结果自动等同于检测、分割、视频理解或真实生产环境中的全面优势。
- 不能仅凭单个准确率比较认定架构更高效；训练配方、硬件实现、数据质量和部署约束都可能改变结论。

## 五、建议重点阅读的章节

1. **第 3.1 节 Vision Transformer**：理解 patch embedding、分类 token、位置编码和标准 Encoder 的最小改造。
2. **第 3.2 节 Fine-tuning and Higher Resolution**：理解不同分辨率迁移时的位置编码插值。
3. **第 4.2 节 Comparison to State of the Art**：核对主要结果与计算成本，不只看准确率。
4. **第 4.3 节 Pre-training Data Requirements**：这是理解 ViT 成败条件最关键的部分。
5. **第 4.4 节 Scaling Study**：观察性能与预训练计算之间的关系。
6. **第 4.5 节 Inspecting Vision Transformer**：理解位置编码和注意力距离呈现出的视觉结构。
7. **第 4.6 节与第 5 节**：直接阅读作者对自监督、密集预测和继续扩展的保留判断。
8. **附录 D**：关注分类 token 与全局平均池化、位置编码变体、模型深度与宽度的消融结果。

## 六、读者可以学习的核心方法与优势

### 6.1 用最少改动验证最大假设

ViT 没有先设计复杂的视觉专用 Transformer，而是尽量保留标准 Transformer，只改变输入表示。这样可以把“Transformer 能否处理图像”这个核心变量暴露出来，减少架构花活对实验解释的干扰。

### 6.2 把结论写成条件句

论文没有回避 ImageNet 规模下的弱点，而是通过多种数据规模展示转折点。值得学习的不是一句“规模胜过归纳偏置”，而是完整条件：模型大小、数据规模、正则化、预训练计算和迁移任务共同决定结果。

### 6.3 同时比较性能与计算

作者不仅给出准确率，还报告预训练计算，并通过受控 scaling study 比较架构。对工程和投资判断而言，这比单看榜单名次更接近真实决策。

### 6.4 把失败项变成研究路线

原论文列出的数据效率、密集预测、自监督差距和继续扩展，后来分别形成清晰的研究分支。高质量论文的开放问题不是礼貌性结尾，而是可以被下一批工作逐项验证的研究接口。

## 七、原论文留下了哪些问题，后来解决了吗

### 7.1 数据效率：部分解决，但不是普遍终结

**原始问题**：ViT 在中等规模数据上缺少 CNN 的归纳偏置，需要大规模外部数据才能充分发挥能力。[ViT 第 4.3 节](https://arxiv.org/pdf/2010.11929)

**后续研究结论**：Hugo Touvron、Matthieu Cord、Matthijs Douze、Francisco Massa、Alexandre Sablayrolles、Hervé Jégou 在 DeiT 中采用强化训练配方，并引入面向 Transformer 的蒸馏 token。PMLR 官方页面报告，其 86M 参数参考模型不使用外部数据，仅在 ImageNet 上训练，单机少于 3 天，top-1 准确率达到 83.1%；蒸馏后的模型达到 85.2%。[DeiT 官方页面](https://proceedings.mlr.press/v139/touvron21a.html)[DeiT 官方 PDF](http://proceedings.mlr.press/v139/touvron21a/touvron21a.pdf)

**判断**：数据效率问题被显著缓解，但不能说已被彻底解决。DeiT 证明 ViT 不必依赖数亿图像才能具有竞争力，却没有证明所有视觉任务、模型规模和低数据场景都已摆脱数据与训练配方约束。

### 7.2 检测与分割：架构路径已得到强力回答

**原始问题**：ViT 主要验证图像分类，作者明确把检测和分割列为后续挑战。[ViT 第 5 节](https://arxiv.org/pdf/2010.11929)

**后续研究结论**：Ze Liu、Yutong Lin、Yue Cao、Han Hu、Yixuan Wei、Zheng Zhang、Stephen Lin、Baining Guo 提出的 Swin Transformer 使用层次化表示、局部窗口和 shifted windows，计算复杂度随图像大小近似线性增长，能作为通用视觉 backbone。CVF 官方页面报告其在 ImageNet-1K 达到 87.3% top-1，在 COCO test-dev 达到 58.7 box AP 与 51.1 mask AP，在 ADE20K val 达到 53.5 mIoU。[Swin Transformer 官方页面](https://openaccess.thecvf.com/content/ICCV2021/html/Liu_Swin_Transformer_Hierarchical_Vision_Transformer_Using_Shifted_Windows_ICCV_2021_paper.html)[官方 PDF](https://openaccess.thecvf.com/content/ICCV2021/papers/Liu_Swin_Transformer_Hierarchical_Vision_Transformer_Using_Shifted_Windows_ICCV_2021_paper.pdf)

**判断**：原始 ViT 的“如何适配密集预测”已经形成成熟且有效的架构路径，但这并不等于所有检测和分割问题都已解决；窗口设计、分辨率、延迟、内存和具体任务仍需权衡。

### 7.3 自监督预训练差距：取得关键突破，但仍是开放领域

**原始问题**：ViT 的初步 masked patch prediction 达到 ImageNet 79.9%，比从头训练提高 2 个百分点，但仍比监督预训练低 4 个百分点。[ViT 第 4.6 节](https://arxiv.org/pdf/2010.11929)

**后续研究结论**：Kaiming He、Xinlei Chen、Saining Xie、Yanghao Li、Piotr Dollár、Ross Girshick 在 MAE 中随机遮挡图像 patch，只用编码器处理可见 patch，并用轻量解码器重建像素；高达 75% 的遮挡比例使任务有效且训练更高效。CVF 官方页面报告训练加速 3 倍以上，仅使用 ImageNet-1K 的 ViT-Huge 达到 87.8%。[MAE 官方页面](https://openaccess.thecvf.com/content/CVPR2022/html/He_Masked_Autoencoders_Are_Scalable_Vision_Learners_CVPR_2022_paper.html)[官方 PDF](https://openaccess.thecvf.com/content/CVPR2022/papers/He_Masked_Autoencoders_Are_Scalable_Vision_Learners_CVPR_2022_paper.pdf)

**判断**：MAE 对 ViT 原论文提出的自监督差距给出了非常有力的解决路径，证明遮挡建模能有效扩展到视觉。但“最佳视觉自监督目标是什么、如何跨模态与跨任务迁移、在不同数据域中是否稳定”截至本文执行日仍无充分证据表明已有统一答案。

### 7.4 继续扩展模型和数据：趋势得到验证，边际收益与成本仍未关闭

**原始问题**：ViT 在论文测试范围内尚未明显饱和，作者预计继续扩展可能提升性能。[ViT 第 4.4 节与第 5 节](https://arxiv.org/pdf/2010.11929)

**判断**：DeiT、Swin、MAE分别说明训练配方、结构先验和预训练目标可以带来巨大收益，因此后续进展不能简单归因于“只要做大”。关于更大模型在数据、能耗、延迟、可靠性和收益递减之间的最优点，尚无脱离具体任务与硬件的统一答案。

## 八、如何复现一条务实的学习路线

第一遍只读摘要、第 1 节、第 3.1 节和第 5 节，写下作者真正声称了什么。第二遍精读第 4.2 至第 4.4 节，把数据规模、模型规模、计算预算和结果放在同一张纸上。第三遍对照 DeiT、Swin 和 MAE，分别回答：训练配方如何改变数据效率、结构如何适配密集预测、预训练目标如何改变表征学习。

实践时，先用官方代码的公开预训练权重完成下游微调，再从较小模型与公开数据开始训练实验。不要把复现 JFT-300M 设定当作理解 ViT 的必要前提；真正重要的是验证数据规模、正则化和迁移策略如何改变结果。

## 九、适合公开发布的平台及优势

以下是发布策略建议，属于本文的分析判断：

- [知乎](https://www.zhihu.com/)：适合中文长文、概念辨析和讨论型内容，便于把“ViT 是否取代 CNN”等争议拆开解释；教授、学生和产业读者容易在同一篇文章下形成讨论。
- [CSDN](https://www.csdn.net/)：适合加入代码、复现步骤、环境配置和工程踩坑，便于触达开发者与算法工程师。
- [掘金](https://juejin.cn/)：适合较紧凑的技术解读与工程实践版，可把本文改写为“原理 + 代码 + 迁移任务”的教程。
- [Medium](https://medium.com/)：适合英文改写和国际技术读者，可突出方法史、视觉基础模型演进和后续论文脉络。
- [Substack](https://substack.com/)：适合持续连载论文学习通讯，建立固定栏目，把 ViT、DeiT、Swin、MAE 做成系列文章。
- [LinkedIn](https://www.linkedin.com/)：适合压缩为面向从业者和投资人的行业影响摘要，重点呈现技术拐点、能力边界和产业判断，不宜堆砌公式。

建议采用“一份母稿、多种切片”：完整博客保留证据链；知乎发布概念辨析版；CSDN或掘金发布复现版；LinkedIn发布行业判断版；英文平台发布经重新编辑的英文版本，而不是机械直译。

## 十、结语

ViT 最值得学习的不是“Transformer 赢了 CNN”，而是一个更耐久的方法论：用最小架构改动提出可证伪假设，用规模实验揭示结论成立的条件，再把失败项清晰交给后续研究。DeiT、Swin 和 MAE之所以重要，正因为它们分别回答了原论文没有回答完的数据效率、密集预测和自监督学习问题。

截至 2026-12-01，更稳妥的结论仍然是：ViT 打开了纯 Transformer 视觉建模的主航道，但数据、任务结构、预训练目标与部署约束依然共同决定模型是否真正合适。
