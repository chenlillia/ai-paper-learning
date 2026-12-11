# Let's Verify Step by Step

- **首次推送日期：** 2026-12-04
- **作者：** Hunter Lightman；Vineet Kosaraju；Yura Burda；Harri Edwards；Bowen Baker；Teddy Lee；Jan Leike；John Schulman；Ilya Sutskever；Karl Cobbe
- **会议/期刊：** ICLR 2024
- **发表年份：** 2023
- **ArXiv ID：** 2305.20050
- **唯一标识：** arxiv:2305.20050；doi:10.48550/arXiv.2305.20050；iclr:aca97732e30bcf1303bc22ac3924fd16
- **官方论文页：** https://proceedings.iclr.cc/paper_files/paper/2024/hash/aca97732e30bcf1303bc22ac3924fd16-Abstract-Conference.html
- **原始飞书学习博客：** https://bytedance.larkoffice.com/docx/WfjCdzFKLozqAQxd6uZcWmICnqg

---
# 论文学习｜Let's Verify Step by Step：过程监督如何提升推理可靠性

## 今日推荐卡

**论文：***Let's Verify Step by Step*  
**会议：** ICLR 2024  
**作者：** Hunter Lightman、Vineet Kosaraju、Yura Burda、Harri Edwards、Bowen Baker、Teddy Lee、Jan Leike、John Schulman、Ilya Sutskever、Karl Cobbe  
**官方页面：**[ICLR 2024 官方论文页](https://proceedings.iclr.cc/paper_files/paper/2024/hash/aca97732e30bcf1303bc22ac3924fd16-Abstract-Conference.html)  
**合法公开 PDF：**[ICLR 官方 PDF](https://proceedings.iclr.cc/paper_files/paper/2024/file/aca97732e30bcf1303bc22ac3924fd16-Paper-Conference.pdf)；[arXiv PDF](https://arxiv.org/pdf/2305.20050)  
**唯一标识：** arXiv:2305.20050；DOI: 10.48550/arXiv.2305.20050；ICLR: aca97732e30bcf1303bc22ac3924fd16

> **一句话推荐：** 这篇论文把“只看最终答案”改成“逐步检查推理过程”，不只提出过程奖励模型（PRM）的重要实验依据，还开放了 PRM800K，直接推动了大模型数学推理、过程验证与可扩展监督这条研究主线。

## 为什么今天推荐它

大模型会给出正确答案，却不一定拥有可靠的推理过程；也会在中间犯错后“碰巧”得到正确结果。*Let's Verify Step by Step* 把这个问题具体化为两种监督方式的比较：结果监督只评价最终答案，过程监督则评价每一个中间步骤。

**原论文结论：** 在论文设定的 MATH 代表性测试子集与 Best-of-N 选择实验中，过程监督训练的奖励模型优于结果监督。大规模实验的 Best-of-1860 解题率为：PRM **78.2%**、ORM **72.4%**、多数投票 **69.6%**。论文同时估算，主动学习让过程监督的数据效率提升约 **2.6 倍**。[[1]](https://proceedings.iclr.cc/paper_files/paper/2024/file/aca97732e30bcf1303bc22ac3924fd16-Paper-Conference.pdf)

**分析判断：** 它的真正价值不只是一个更高的数学分数，而是把“监督推理轨迹”推进成了可实验、可复用的数据与模型范式。今天常见的过程奖励、步骤验证、critic、测试时搜索和推理强化学习，都在直接或间接回应这篇论文提出的问题。

## 作者与可核验履历

论文官方版本列出十位作者，论文首页署名机构为 **OpenAI**。[[1]](https://proceedings.iclr.cc/paper_files/paper/2024/file/aca97732e30bcf1303bc22ac3924fd16-Paper-Conference.pdf)

- **Jan Leike：** 其个人主页称，他长期研究大模型对齐与可扩展监督，曾在 OpenAI 共同领导 Superalignment 团队，此前在 DeepMind 从事对齐研究；拥有澳大利亚国立大学强化学习理论博士学位。该履历来自本人主页，核验于 2026-12-04。[[2]](https://jan.leike.name/)
- **John Schulman：** 其个人主页称，他是 OpenAI 联合创始人，曾领导 ChatGPT 的创建，并在 2022—2024 年共同领导后训练团队；拥有 UC Berkeley 计算机科学博士学位，研究背景包括机器人与强化学习。该履历来自本人主页，核验于 2026-12-04。[[3]](http://joschu.net/index.html)
- **其余作者：** 本文只采用官方论文可核验的署名信息，不依据不稳定的搜索摘要补写个人履历。可确认的是，论文作者团队围绕奖励模型、数学推理与对齐研究完成了这项工作。[[1]](https://proceedings.iclr.cc/paper_files/paper/2024/file/aca97732e30bcf1303bc22ac3924fd16-Paper-Conference.pdf)

## 核心方法：把“答案对不对”拆成“每一步是否可靠”

### 结果监督与过程监督

结果奖励模型（ORM）只根据最终答案训练；过程奖励模型（PRM）则在每个推理步骤之后预测该步骤是否正确。直观上，ORM 的监督便宜但稀疏，PRM 的监督密集、可定位错误，却更昂贵。

### PRM800K

**原论文结论：** PRM800K 训练集包含 **800K 个步骤级标签**，覆盖 **75K 个解答**与 **12K 道题**。论文不是简单给完整解答打一个总分，而是把监督落到推理步骤。[[1]](https://proceedings.iclr.cc/paper_files/paper/2024/file/aca97732e30bcf1303bc22ac3924fd16-Paper-Conference.pdf)

### 主动学习

论文先用选择器找出更值得人工标注的解答，重点覆盖“看起来有说服力但答案错误”的样本。**原论文结论：** 相比均匀标注，论文估算该方案约有 **2.6 倍**的数据效率；但最大规模点略低于趋势线，作者推测候选池多样性不足可能限制收益。[[1]](https://proceedings.iclr.cc/paper_files/paper/2024/file/aca97732e30bcf1303bc22ac3924fd16-Paper-Conference.pdf)

## 建议重点阅读

1. **Section 2 Methods：** 先建立 ORM、PRM、Best-of-N 和步骤标签的共同语言；重点看 PRM 如何在每一步之后输出正确性预测。
2. **Section 3 Large-Scale Supervision：** 看 PRM、ORM 与多数投票的主结果，也要注意两类训练集并非严格同构，不能把结果外推成“过程监督在任何条件下都必胜”。
3. **Section 4 Small-Scale Synthetic Supervision：** 这是理解因果对比的关键。作者尝试隔离训练集规模、标签来源与错误答案偏置等混杂因素。
4. **Section 4.2 Active Learning：** 重点理解数据选择为什么能提高标注效率，以及候选池多样性带来的边界。
5. **Limitations / Appendices：** 关注代表性测试子集、过程标签定义、评分聚合方式与实验可比性。

## 可以学到的核心方法与优势

- **把终局指标变成密集反馈。** 当任务包含多步决策时，最终成败不足以定位问题；步骤级监督能改善信用分配，也能生成可诊断信号。
- **把数据选择纳入监督系统设计。** 标注预算有限时，不应平均花费；优先选择模型最容易自信犯错的轨迹，可能比单纯扩大随机样本更有效。
- **把 verifier 与 generator 分开思考。** 生成模型负责提出候选，验证器负责筛选路径。这一分工后来成为测试时计算扩展的重要结构。
- **用大模型监督小模型，但保留独立评估。** 论文展示了大型 PRM 可近似人工监督并辅助小模型实验；优势是提速，风险是把教师偏差复制给学生。
- **在高分之外保留可解释的失败位置。** PRM 不只用于重排答案，还能指向第一个可疑步骤，为调试、数据清洗和人机协作提供接口。

## 行业价值、实际影响与边界

### 行业价值与实际影响

**原论文结论：** PRM 在该实验中比 ORM 更适合从大量候选解答中找出可靠路径，并随候选数量增加保持更好的表现。[[1]](https://proceedings.iclr.cc/paper_files/paper/2024/file/aca97732e30bcf1303bc22ac3924fd16-Paper-Conference.pdf)

**分析判断：** 这为以下场景提供了直接启发：数学与代码推理中的候选重排；Agent 长链路任务的中间检查；模型训练中的步骤级奖励；高风险业务中的推理审计；通过测试时搜索换取更高可靠性。其影响还体现在开放数据集 PRM800K 成为后续 PRM 训练与评测的重要基线。

### 影响边界

- 实验集中于可验证的数学推理，不能直接证明同样的方法会在开放式写作、战略分析或现实决策中成立。
- 步骤标签本身可能有歧义；“局部步骤正确”不必然意味着整条思路高效、诚实或最终正确。
- 大规模 PRM 与 ORM 的训练数据构造不同，主结果不是完全受控的单变量实验；论文用小规模实验补充比较，但仍不能消除全部外推风险。
- Best-of-N 的提升需要生成更多候选，增加推理成本；验证器自身也会出现分布外失效与奖励投机。
- 论文证明的是特定模型、数据与评估设置下的效果，不能被解读为过程监督已全面解决“模型是否真的在推理”。

## 待思考问题与后续研究进展

### 问题一：人工步骤标注昂贵，能否摆脱大规模人工过程标签？

**截至 2026-12-04：部分解决，尚未彻底解决。**

**后续研究结论：***AlphaMath Almost Zero* 通过 MCTS 从模型自身生成正确与错误路径，训练策略模型和步骤价值模型。其实验只使用 **15K 个问题—答案对**、**0 条人工解题过程**并迭代 **3 轮**；在 DeepSeekMath-Base 7B 设置中，配合步骤级 beam search 或 MCTS，在 GSM8K、MATH、GaoKao2023 与 OCW 上均比基础模型明显提高。[[4]](https://papers.nips.cc/paper_files/paper/2024/file/30dfe47a3ccbee68cffa0c19ccb1bc00-Paper-Conference.pdf)

**解决路径：** 用可验证最终答案产生自动 rollout，通过 MCTS 估计中间状态价值，再把生成的数据用于策略与价值模型的共同训练。

**仍存边界：** 它仍依赖问题的最终答案或可执行验证器；开放域任务缺少明确真值时，自动过程监督更难保证质量。

**相关作者：** Guoxin Chen、Minpeng Liao、Chengxi Li、Kai Fan。[[4]](https://papers.nips.cc/paper_files/paper/2024/file/30dfe47a3ccbee68cffa0c19ccb1bc00-Paper-Conference.pdf)

### 问题二：PRM 能否泛化到更难、更不同的数学题？

**截至 2026-12-04：仍未解决。**

**后续研究结论：** ACL 2025 的 *PROCESSBENCH* 构建了 **3,400 个**专家标注案例，主要覆盖竞赛与奥赛级数学题。评测显示，难度从 GSM8K、MATH 上升到 OlympiadBench、Omni-MATH 时，PRM 与 critic 都会下降，PRM 通常下降更明显。以论文训练的 Qwen2.5-Math-7B-PRM800K 为例，四个子集的 F1 依次为 **68.2、62.6、50.7、44.3**。[[5]](https://aclanthology.org/2025.acl-long.50.pdf)

该研究还发现，提示驱动的通用 critic 往往优于当时的开源 PRM；QwQ-32B-Preview 的平均 F1 为 **71.5**，o1-mini 为 **87.9**。这说明“训练一个专用步骤打分器”不是唯一方向，更强的推理型 critic 可能通过额外思考获得更好的错误定位。[[5]](https://aclanthology.org/2025.acl-long.50.pdf)

**相关作者：** Chujie Zheng、Zhenru Zhang、Beichen Zhang、Runji Lin、Keming Lu、Bowen Yu、Dayiheng Liu、Jingren Zhou、Junyang Lin。[[5]](https://aclanthology.org/2025.acl-long.50.pdf)

### 问题三：过程奖励应衡量“正确性”，还是衡量“取得了多少进展”？

**截至 2026-12-04：出现了有力的新路径，但结论仍受实验范围限制。**

**后续研究结论：** ICLR 2025 的 *Rewarding Progress* 提出 Process Advantage Verifier（PAV），把步骤奖励定义为 prover policy 下成功概率的变化，即“进度/优势”，而不是只判断该步骤的绝对正确性。[[6]](https://proceedings.iclr.cc/paper_files/paper/2025/file/98711dea460bdefe0e651ca23ec98ba2-Paper-Conference.pdf)

在 Gemma 2B、9B、27B 的实验中，论文报告 PAV 引导的测试时搜索相对 ORM **准确率提升超过 8%**、达到相同性能时的计算效率为 **1.5—5 倍**；PAV-RL 相对 ORM-RL 报告 **6 倍样本效率**与超过 **7%** 的测试准确率提升。[[6]](https://proceedings.iclr.cc/paper_files/paper/2025/file/98711dea460bdefe0e651ca23ec98ba2-Paper-Conference.pdf)

**解决路径：** 用与基础策略互补的 prover 估计每一步的 advantage，把结果奖励用于利用、过程 advantage 用于探索，再用于 beam search 或在线强化学习。

**仍存边界：** prover 过弱或过强都可能无法提供有效区分；结果主要来自数学任务与 Gemma 系列，尚不足以证明开放域普适性。

**相关作者：** Amrith Setlur、Chirag Nagpal、Adam Fisch、Xinyang Geng、Jacob Eisenstein、Rishabh Agarwal、Alekh Agarwal、Jonathan Berant、Aviral Kumar。[[6]](https://proceedings.iclr.cc/paper_files/paper/2025/file/98711dea460bdefe0e651ca23ec98ba2-Paper-Conference.pdf)

### 问题四：步骤标签能否等价于真实、忠实的推理？

**截至 2026-12-04：尚无充分证据证明已经解决。**

**分析判断：** PRM 判断的是文本化步骤是否看起来正确，未必能证明这些步骤忠实反映模型内部计算。PROCESSBENCH 改善了错误定位评测，AlphaMath 与 PAV 改善了自动监督和搜索效率，但它们都没有证明自然语言推理轨迹就是模型真实因果过程。对此应保留“可验证文本过程”与“机制层面的忠实推理”之间的区别。

## 如何把这篇论文转化为实践

如果你在做推理模型、Agent 或复杂工作流，可以从一个小闭环开始：定义可分步的轨迹；为每步设置可检查标准；先用最终结果构造 ORM 基线；再加入步骤验证器；比较同一候选预算下的选择质量；记录分布外失败；最后评估增加的验证计算是否值得。

产品上不要只看最终成功率，还应同时记录：首个错误位置识别率、正确轨迹误杀率、错误轨迹漏检率、不同难度/领域下的性能衰减、每个成功任务增加的验证成本。这样才能判断 PRM 是真正提高了可靠性，还是只在熟悉分布上提高了排序分数。

## 公开发布平台建议

- **知乎：** 适合发布中文深度解读，长文结构、公式与讨论氛围较友好，能触达 AI 从业者、研究生和跨行业读者。
- **微信公众号：** 适合沉淀系列化内容和私域订阅，可把“论文结论—产业价值—待解决问题”做成稳定栏目。
- **掘金：** 工程实践读者集中，适合补充 PRM 训练、verifier 部署、Best-of-N 搜索等实现视角。
- **CSDN：** 搜索覆盖广，适合教程化拆解与代码复现；标题和摘要应强调可执行方法，避免只做概念综述。
- **Hugging Face Community / Blog：** 国际开源与模型社区集中，适合附数据集、模型卡、复现实验和 Demo，便于与研究者及工程师交流。
- **Medium：** 英文长文传播与外部引用方便，适合面向全球 AI 从业者、研究者与技术投资人发布翻译版或观点版。
- **LinkedIn：** 适合精炼成行业影响、商业边界与团队能力建设，触达企业技术负责人、教授和投资人。
- **Substack：** 适合建立连续的英文研究通讯，订阅关系稳定，便于长期跟踪“过程监督—critic—推理强化学习”的演进。

## 结语

*Let's Verify Step by Step* 的核心洞察非常朴素：要让模型更可靠，不能只在终点判分，也要检查它如何抵达终点。论文证明了步骤级监督在特定数学推理设置中的价值，PRM800K 又让研究社区有了可继续推进的共同资产。

但后续研究同样提醒我们：昂贵标注、困难题泛化、验证器偏差、推理成本和轨迹忠实性都没有消失。更稳妥的结论不是“PRM 已经解决推理可靠性”，而是：**过程监督建立了一条重要且仍在快速演化的技术路线；下一阶段的关键，是让监督更自动、验证更泛化、奖励更贴近真正的进展。**
