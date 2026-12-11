# The Lottery Ticket Hypothesis: Finding Sparse, Trainable Neural Networks

- **首次推送日期：** 2026-11-29
- **作者：** Jonathan Frankle; Michael Carbin
- **会议/期刊：** ICLR 2019（Best Paper）
- **发表年份：** 2019
- **ArXiv ID：** 1803.03635
- **唯一标识：** arXiv:1803.03635; DOI:10.48550/arXiv.1803.03635
- **官方论文页：** https://arxiv.org/abs/1803.03635
- **原始飞书学习博客：** https://bytedance.larkoffice.com/docx/XAofdhXXZopnWDx6zBNc7XtVnve

---
# 从“中奖彩票”到稀疏训练：Lottery Ticket Hypothesis 论文精读与七年研究演进

> **今日论文：** Jonathan Frankle、Michael Carbin，*The Lottery Ticket Hypothesis: Finding Sparse, Trainable Neural Networks*，ICLR 2019。  
> **官方论文页：**[arXiv:1803.03635](https://arxiv.org/abs/1803.03635)  
> **合法公开 PDF：**[arXiv PDF](https://arxiv.org/pdf/1803.03635)  
> **唯一标识：** arXiv:1803.03635；DOI: [10.48550/arXiv.1803.03635](https://doi.org/10.48550/arXiv.1803.03635)

## 一、为什么今天仍值得读这篇论文

神经网络剪枝原本主要被理解为“先训练大模型，再压缩部署”。这篇论文改变了问题的方向：**大模型在随机初始化时，是否已经包含一个能够独立训练成功的稀疏子网络？**

Frankle 与 Carbin 将这类子网络称为“winning tickets（中奖彩票）”。论文报告，在 MNIST 与 CIFAR-10 上的多种全连接和卷积网络中，迭代幅值剪枝可以找到只保留原网络约 **10%—20%** 参数、但从原始初始化重新训练后仍能达到与稠密网络相近测试精度、训练步数也相近的子网络。[[1]](https://arxiv.org/abs/1803.03635)

这项工作的价值不只是提出一种剪枝方法。它把**过参数化、初始化、优化难度、稀疏结构和泛化**放进同一个实验框架，推动研究者从“训练后如何压缩”进一步追问“训练为何需要大模型”“稀疏模型能否从一开始就高效训练”。

## 二、作者与可核验履历

**Jonathan Frankle** 现任 Databricks Chief AI Scientist。Databricks 官方介绍显示，他通过 Databricks 收购 MosaicML 加入公司，曾是 MosaicML 创始团队成员；他在 MIT 完成博士学位，研究神经网络如何学习，其 Lottery Ticket Hypothesis 获 ICLR Best Paper。[[2]](https://www.databricks.com/dataaisummit/speaker/jonathan-frankle)

**Michael Carbin** 是 MIT 电子工程与计算机科学系副教授、MIT CSAIL Programming Systems Group 负责人。他的官方主页列出 ICLR 2019 Best Paper、Sloan Research Fellowship 与 NSF CAREER Award 等经历，并将本论文列为 ICLR 2019 Best Paper Award。[[3]](https://people.csail.mit.edu/mcarbin/)

## 三、论文原始结论：它究竟证明了什么

### 1. “中奖彩票”的定义

论文研究稠密随机初始化网络中的掩码子网络。一个子网络如果保留**原始初始化权重**，单独训练时能在相近训练迭代内达到与原网络相当的测试精度，就被称为 winning ticket。

这里有两个容易忽视的限定：一是“相当表现”包含训练速度与测试精度；二是子网络要使用原始初始化，而不是重新随机初始化。作者的随机重初始化对照实验显示，结构相同但权重重新抽样后，稀疏子网络通常学得更慢、最终精度更低。[[1]](https://arxiv.org/abs/1803.03635)

### 2. 发现算法：迭代幅值剪枝

实验流程可以概括为：

1. 随机初始化并训练稠密网络；
2. 删除训练后绝对值最小的一部分权重；
3. 将保留下来的权重重置到其**初始值**；
4. 重新训练该子网络，并重复以上过程。

这不是一种廉价搜索。原论文在“Limitations and Future Work”中明确指出，迭代剪枝可能需要连续训练网络 **15 次或更多**，因此没有在 ImageNet 上完成同类研究。[[4]](https://arxiv.org/html/1803.03635v5#S6)

### 3. 初始化与结构缺一不可

论文认为，中奖彩票的成功来自稀疏结构与特定初始化的组合。随机重初始化的对照结果说明，不能把全部收益简单归因于“找到了一个好结构”。作者进一步提出分析判断：特定初始化可能使子网络处在一个更适合既定优化器、数据集与模型的损失区域；但论文并未直接证明这一机制。[[5]](https://arxiv.org/html/1803.03635v5#S5)

### 4. 深层网络对训练超参数敏感

在 CIFAR-10 的 VGG-19 和 ResNet-18 实验中，直接使用较高初始学习率时，迭代剪枝难以找到中奖彩票；降低学习率或加入 warmup 后才恢复彩票现象。作者由此把“为什么 warmup 必要”列为未来工作。[[6]](https://arxiv.org/html/1803.03635v5#S4)

## 四、建议重点阅读的章节

- **摘要与第 1 节 Introduction：** 把“压缩后的网络能否从头训练”与“稠密网络为何容易优化”连接起来。
- **第 2—3 节：** 理解中奖彩票的操作性定义、迭代幅值剪枝、随机重初始化对照，以及 MNIST/CIFAR-10 的基础证据。
- **第 4 节 VGG and ResNet for CIFAR10：** 这是认识论文边界的关键章节，重点看全局剪枝、学习率和 warmup 对结论的影响。[[6]](https://arxiv.org/html/1803.03635v5#S4)
- **第 5 节 Discussion：** 重点阅读初始化、结构、泛化和过参数化之间的关系；注意其中若干内容是作者提出的解释或猜想，并非已证实定理。[[5]](https://arxiv.org/html/1803.03635v5#S5)
- **第 6 节 Limitations and Future Work：** 直接列出小数据集、非硬件友好非结构化稀疏、搜索成本高、深层网络依赖 warmup 等限制。[[4]](https://arxiv.org/html/1803.03635v5#S6)

## 五、行业价值、实际影响与边界

### 行业价值

**第一，建立了稀疏训练的研究议程。** 论文让“训练后剪枝”之外的路线受到系统关注：初始化时剪枝、训练早期识别、动态稀疏训练、权重回绕，以及预训练模型中的彩票现象。

**第二，提供了分析训练动力学的实验工具。** 掩码、初始化和训练过程可以分别置换，使研究者能够更清楚地区分结构效应、权重效应与优化效应。

**第三，启发了训练成本优化。** 后续 Early-Bird Tickets 尝试在训练早期识别稀疏结构；RigL 则在训练全过程保持固定稀疏参数量与计算成本，并动态更新连接拓扑。[[7]](https://arxiv.org/abs/1909.11957)[[8]](https://proceedings.mlr.press/v119/evci20a.html)

### 影响边界

**它不是“稀疏模型一定比稠密模型快”的工程保证。** 原论文得到的主要是非结构化稀疏连接，作者明确指出其结构并未针对现代库和硬件优化。参数更少不自动等价于端到端训练或推理延迟更低。[[4]](https://arxiv.org/html/1803.03635v5#S6)

**它没有证明任意规模、任意任务都存在同样的彩票。** 原始证据集中于 MNIST、CIFAR-10 和当时的视觉网络，未覆盖大语言模型、跨模态系统或真实生产负载。

**它的发现算法本身可能比训练稠密模型更昂贵。** 因而原始 IMP 更适合研究和离线压缩，不应直接被宣传成低成本训练方案。

## 六、读者可以学习的核心方法与优势

### 1. 用“替换实验”识别因果因素

论文保持子网络结构不变，只替换初始化；或保持训练流程不变，比较稠密网络、中奖彩票与随机重初始化子网络。这种设计比只报告最终精度更能回答“收益来自哪里”。

### 2. 把抽象命题转成可检验定义

“网络里存在更小的好模型”很模糊；论文把它转化为掩码、初始化、训练迭代数和测试精度四个可测条件。研究者可借鉴这种方式，把概念性假设变成可证伪的实验标准。

### 3. 把失败结果写进主结论

VGG-19、ResNet-18 在高学习率下找不到彩票，并没有被隐藏；它直接促成了 warmup 和训练稳定性问题。这类负结果能界定方法适用范围，也为后续研究提供靶点。

### 4. 把“存在性”和“可用性”分开

论文主要证明某些实验设置中的**存在性**；后续研究才分别处理低成本发现、规模扩展、硬件效率和机制解释。阅读论文时，应避免用存在性证据替代生产可用性验证。

## 七、现存待思考问题，以及后续研究解决到什么程度

### 问题 1：中奖彩票能否扩展到更大模型和数据集？

**截至 2026-11-29：部分解决。**

*Linear Mode Connectivity and the Lottery Ticket Hypothesis* 将研究推进到 ResNet-50、Inception-v3 与 ImageNet，并发现大规模设置中需要把权重回绕到训练早期，而非总是回到初始化；能够达到完整精度的子网络与对 SGD 噪声的稳定性相关。作者为 Jonathan Frankle、Gintare Karolina Dziugaite、Daniel Roy、Michael Carbin。[[9]](https://proceedings.mlr.press/v119/frankle20a.html)

*Comparing Fine-tuning and Rewinding in Neural Network Pruning*（Alex Renda、Jonathan Frankle、Michael Carbin，ICLR 2020 Oral）进一步系统比较 fine-tuning 与 rewinding；论文身份及会议信息可由 Michael Carbin 官方出版列表与 [arXiv:2003.02389](https://arxiv.org/abs/2003.02389) 交叉核验。[[3]](https://people.csail.mit.edu/mcarbin/)

但“所有现代基础模型都存在可低成本发现、可硬件加速的同类彩票”仍没有充分证据。

### 问题 2：必须先完整训练再迭代剪枝吗？

**截至 2026-11-29：出现多条替代路径，但没有统一解决。**

SNIP（Namhoon Lee、Thalaiyasingam Ajanthan、Philip H. S. Torr）根据连接敏感度在初始化时一次剪枝，目标是消除预训练和复杂剪枝日程。[[10]](https://arxiv.org/abs/1810.02340)

Early-Bird Tickets（Haoran You 等）提出在训练早期通过掩码距离识别“早鸟票”，论文报告在其实验设置中最高达到 **4.7 倍**节能，同时保持相近或更好的精度。[[7]](https://arxiv.org/abs/1909.11957)

RigL（Utku Evci、Trevor Gale、Jacob Menick、Pablo Samuel Castro、Erich Elsen）不再寻找固定彩票，而是在固定稀疏度和计算预算下动态更新拓扑，并在 ResNet-50、MobileNet、RNN 等设置上报告稀疏训练结果。[[8]](https://proceedings.mlr.press/v119/evci20a.html)

这些方案分别减少搜索成本或避免先稠密后稀疏，但各自仍依赖任务、稀疏度、训练配方和硬件实现。

### 问题 3：初始化时的逐权重剪枝真的找到了“特殊连接”吗？

**截至 2026-11-29：关键质疑仍成立。**

Frankle、Dziugaite、Roy 与 Carbin 在 ICLR 2021 的 *Pruning Neural Networks at Initialization: Why are We Missing the Mark?* 中评估 SNIP、GraSP、SynFlow 和幅值剪枝。论文发现，这些初始化时剪枝方法虽优于随机剪枝，但仍低于训练后幅值剪枝；在层内打乱被保留的权重或重新采样初始值，性能可以保持甚至改善，因此逐权重选择可能主要等价于决定每层保留多少参数。[[11]](https://arxiv.org/abs/2009.08576)

这意味着“初始化阶段即可精确识别关键连接”尚不能视为已解决问题。本文未单独核验 GraSP 原论文的一手页面，因此不对其具体性能作额外陈述。

### 问题 4：稀疏参数能否转化为真实硬件收益？

**截至 2026-11-29：部分解决，仍高度依赖系统协同。**

RigL 和 Early-Bird Tickets 展示了降低训练 FLOPs 或能耗的路径，但原始中奖彩票的非结构化稀疏并不天然适配通用加速器。实际收益取决于稀疏算子、内存访问、批量大小、目标设备与结构化程度。论文级参数量下降不能直接替代端到端延迟、吞吐、能耗和总训练成本测量。

### 问题 5：中奖彩票为何存在？

**截至 2026-11-29：尚无统一机制解释。**

线性模式连通性工作把彩票成功与训练稳定性联系起来；原论文则提出初始化、稀疏结构、优化器与数据共同塑造可优化区域的解释。但这些结果尚未形成对不同架构、数据分布与训练算法都成立的统一理论。这里应明确区分：**实验相关性已得到扩展验证，普适因果机制仍未解决。**

## 八、我的分析判断：今天应该怎样理解“彩票假设”

第一，彩票假设最持久的贡献不是某个固定剪枝配方，而是一个研究视角：**稠密网络的优势可能来自它包含大量候选子网络，从而提高找到可优化路径的机会。** 这是作者在 Discussion 中提出的猜想，不应误写成已证明定理。[[5]](https://arxiv.org/html/1803.03635v5#S5)

第二，后续研究已经把“彩票”从静态对象扩展成动态过程：权重回绕强调训练早期状态，Early-Bird 强调掩码早期稳定，RigL 强调拓扑持续演化。由此看，真正关键的可能不是初始时刻藏着一张固定中奖彩票，而是训练过程能否有效发现并维持高质量稀疏计算路径。

第三，在大模型工程中，更稳妥的决策方式是将彩票假设视为**候选原理**，而非直接采用的压缩承诺。部署前仍需测量目标硬件上的吞吐、延迟、显存、训练总成本与精度恢复情况。

## 九、适合公开发布的平台与优势

- **知乎文章 / 专栏：** 适合中文深度解读、概念辨析和研究争议讨论；搜索与问答语境有利于内容长期被发现。知乎官方材料将文章与专栏定位为可沉淀内容、建立专业影响力的创作空间。[[12]](https://zhstatic.zhihu.com/org/org-introduction-2019.02.pdf)
- **微信公众号：** 适合面向产业从业者、教授和投资人做持续订阅分发，支持图文草稿发布并形成永久文章链接。[[13]](https://developers.weixin.qq.com/doc/subscription/api/public/api_freepublish_submit.html)
- **Medium：** 适合英文版或中英双语版，便于触达国际技术读者，也可投稿到主题 publication 扩大分发。[[14]](https://help.medium.com/hc/en-us/articles/225168768-Writing-and-publishing-your-first-story)[[15]](https://help.medium.com/hc/en-us/articles/213904978-How-to-submit-a-story-to-a-publication)
- **GitHub Pages：** 适合长期维护系列论文笔记、代码复现和可版本化引用；内容可由仓库直接发布为网站，并支持自定义域名。[[16]](https://githubpages.com)
- **个人或机构研究博客：** 最适合沉淀完整来源、勘误记录和后续更新，内容控制力强；建议同时在知乎或公众号发布摘要，把流量导向可持续维护的主站。

若面向 **AI 从业者**，优先选择知乎、微信公众号和 GitHub Pages；面向 **教授与研究者**，优先选择英文研究博客、Medium，并附可复现实验仓库；面向 **投资人**，应在完整技术稿之外增加一页式摘要，突出可实现的成本收益、工程前提与尚未解决的风险，避免把参数稀疏率直接等同于商业收益。

## 十、结语

Lottery Ticket Hypothesis 的魅力，在于它把一个看似工程化的剪枝问题变成了关于学习机制的基础问题：大网络为什么容易训练？初始化究竟提供了什么？稀疏结构何时形成？

七年后的答案不是“彩票假设已经被完全证实”或“已经被推翻”，而是更细致：某些网络中确实存在可独立训练的高质量稀疏子网络；权重回绕、训练早期识别和动态稀疏训练扩展了原始路线；但低成本发现、硬件收益和统一机制解释仍没有一次性解决。正因如此，这篇论文仍是理解模型压缩、稀疏训练和过参数化的理想入口。
