# Constitutional AI: Harmlessness from AI Feedback

- **首次推送日期：** 2026-11-04
- **作者：** Yuntao Bai；Saurav Kadavath；Sandipan Kundu；Amanda Askell；Jackson Kernion；Andy Jones；Anna Chen；Anna Goldie；Azalia Mirhoseini；Cameron McKinnon；Carol Chen；Catherine Olsson；Christopher Olah；Danny Hernandez；Dawn Drain；Deep Ganguli；Dustin Li；Eli Tran-Johnson；Ethan Perez；Jamie Kerr；Jared Mueller；Jeffrey Ladish；Joshua Landau；Kamal Ndousse；Kamile Lukosuite；Liane Lovitt；Michael Sellitto；Nelson Elhage；Nicholas Schiefer；Noemi Mercado；Nova DasSarma；Robert Lasenby；Robin Larson；Sam Ringer；Scott Johnston；Shauna Kravec；Sheer El Showk；Stanislav Fort；Tamera Lanham；Timothy Telleen-Lawton；Tom Conerly；Tom Henighan；Tristan Hume；Samuel R. Bowman；Zac Hatfield-Dodds；Ben Mann；Dario Amodei；Nicholas Joseph；Sam McCandlish；Tom Brown；Jared Kaplan
- **会议/期刊：** arXiv 预印本
- **发表年份：** 2022
- **ArXiv ID：** 2212.08073
- **唯一标识：** arxiv:2212.08073；doi:10.48550/arXiv.2212.08073
- **官方论文页：** https://arxiv.org/abs/2212.08073
- **原始飞书学习博客：** https://bytedance.larkoffice.com/docx/YVAcdcj5wobKtzxkLC0cEeawnTb

---
# 从人类反馈到 AI 反馈：读懂 Constitutional AI 的方法、价值与未解问题

> **今日推荐：***Constitutional AI: Harmlessness from AI Feedback*  
> **作者：** Yuntao Bai、Saurav Kadavath、Sandipan Kundu、Amanda Askell 等  
> **机构：** Anthropic  
> **提交日期：** 2022 年 12 月 15 日  
> **唯一标识：** arXiv:2212.08073；DOI: 10.48550/arXiv.2212.08073  
> **官方页面：**[arXiv](https://arxiv.org/abs/2212.08073)  
> **合法公开 PDF：**[arXiv PDF](https://arxiv.org/pdf/2212.08073)（页面标注 CC BY 4.0）

## 一句话摘要

这篇论文把一部分“什么行为更合适”的监督，从大量逐条人工偏好标注，压缩为一组可读的自然语言原则，并让模型据此完成**自我批评、自我修订和偏好判断**。它不是取消人类价值判断，而是把人类监督从逐样本标注上移到原则设计、评测和治理层。

## 为什么推荐

它是理解当代大模型对齐的重要入口。今天产品里的拒答策略、原则驱动行为、AI 辅助偏好标注，以及“模型监督模型”的讨论，都能在这套框架中找到清晰原型。

更值得学习的是问题重构：论文不只问“如何让模型更安全”，还问“怎样减少无帮助的回避”“怎样让目标更可读”“怎样让监督随模型能力扩展”。这使它同时连接算法、产品、安全评测与治理。

## 作者与可核验履历

论文署名包括 Yuntao Bai、Saurav Kadavath、Sandipan Kundu、Amanda Askell 等，论文首页标注机构为 Anthropic。完整署名以[论文官方页面](https://arxiv.org/abs/2212.08073)为准。

Amanda Askell 的[个人主页](https://askell.io/about)显示：她是一名哲学家，在 Anthropic 从事微调与 AI 对齐；此前曾在 OpenAI policy team 任研究科学家；拥有纽约大学哲学博士学位和牛津大学哲学 BPhil 学位，研究背景涉及伦理学、决策理论与形式认识论。

其余作者在本文只采用论文署名，不补充未经个人主页或机构页面核验的职位。

## 方法：一部“宪法”，两个训练阶段

### 第一阶段：Critique → Revision → Supervised Learning

模型先对有害提示生成初始回答，再依据随机抽取的宪法原则批评自己的回答，随后重写。经过若干轮批评与修订后，最终修订结果构成监督微调数据。

这一步的关键不只是“洗数据”。论文将其定位为分布塑形：先把模型带到更合适的行为区域，再进入强化学习，可降低第二阶段的探索难度。

### 第二阶段：AI Comparison → Preference Model → Reinforcement Learning

模型对同一提示生成两份候选回答；另一个模型按照宪法原则判断哪份更好，形成 AI 偏好数据；研究者用这些比较训练偏好模型，再把偏好模型作为奖励信号进行强化学习。这就是论文所说的 **RLAIF：Reinforcement Learning from AI Feedback**。

论文的实际设置并非完全无人参与：无害性偏好主要来自 AI，帮助性仍混入人类反馈。人类还负责选择原则、构造评测、决定部署边界。因此，“AI 反馈”应理解为监督链路重构，而非价值判断自动消失。

## 原论文得出了什么结论

> **以下为原论文结论，不等同于跨模型、跨场景的普遍定律。**

论文报告，RL-CAI 在其开放式对话评测中，相较用于对比的人类反馈模型，在给定帮助性水平下表现得更无害；模型面对有害请求时更倾向于说明异议，而不是一味回避。论文也报告，监督学习与强化学习两个阶段都能利用推理式过程改善人工判断下的表现与决策可读性。

但这些证据主要来自该论文的模型、数据、原则集与评测流程。它不能直接证明所有 RLAIF 系统都优于 RLHF，也不能证明自然语言原则会被模型忠实、稳定地执行。

## 建议重点阅读

- **第 1 节 Introduction：** 看作者如何把“规模化监督、非回避式无害、透明度和迭代效率”连成一个问题体系。
- **第 1.2 节 The Constitutional AI Approach：** 抓住两阶段流程和各阶段承担的不同作用。
- **第 2 节 Constitutional AI：Harmlessness from AI Feedback：** 关注原则如何进入批评、修订和偏好判断。
- **实验图与对应讨论：** 不要只看单一安全指标，要同时看帮助性—无害性权衡。
- **附录中的宪法原则、批评与修订样例、AI 比较提示：** 这是最接近复现细节、也最容易暴露偏差的位置。

## 可以学到的核心方法与优势

### 1. 把隐性目标变成可审计文本

相比由大量偏好样本隐式决定目标，宪法原则至少可以被阅读、讨论和版本管理。优势是治理入口更清楚；局限是“原则写得可读”不代表模型的实际决策机制已完全透明。

### 2. 用自我批评生成训练数据

“生成—批评—修订”把模型从被动回答者变成数据生产链的一部分。它适合将抽象规则转换成成对样例，也可迁移到事实核验、风格遵循、合规检查等任务。

### 3. 把监督放在更高杠杆的位置

人类不必逐条判断所有回答，而可把精力集中在原则设计、困难样例、评测和审计。这可能降低扩展成本，但绝不意味着可以取消独立红队和上线前验证。

### 4. 优化多目标，而不是只追求“拒答率”

论文明确处理帮助性与无害性的张力。对产品而言，这比单独最小化有害输出更接近真实目标：安全回答也应尽量解释、替代和帮助。

## 行业价值、实际影响与影响边界

**行业价值。** CAI 给出了一个可操作的原则驱动对齐范式：自然语言规则进入数据生成、偏好标注和强化学习。它推动了 RLAIF、集体宪法、原则泛化和宪法分类器等后续路线。

**实际影响。** Anthropic 后续持续以“宪法”描述部分对齐工作；学术界与产业界也把 RLAIF 作为降低偏好标注成本、研究模型监督模型的重要方向。后续论文已经在更多任务、不同原则粒度、公众参与和越狱防御上扩展这一思路。

**影响边界。** 它主要解决的是行为塑形与监督扩展，不等于解决了内在目标、欺骗、分布外泛化、权力集中或民主合法性。宪法由谁制定、原则如何冲突、AI 评判者是否继承偏差，都是社会技术问题，不是单靠训练算法就能封闭解决的问题。

## 未解决问题与后续研究进展

### 问题一：AI 反馈能否替代昂贵的人类偏好标注？

**后续研究结论：部分解决，但不是全面替代。**

Harrison Lee 等人的 [RLAIF vs. RLHF](https://arxiv.org/abs/2309.00267)（ICML 2024）在摘要、帮助性对话和无害性对话任务上报告 RLAIF 与 RLHF 表现可比；他们还提出 direct-RLAIF，绕过单独训练奖励模型，并在其实验中优于标准 RLAIF。

**仍未解决：** 这些结果不能证明在所有领域、语言、长程代理任务或高风险决策中都可替代人类监督。AI 标注者的偏差、能力上限和同源错误仍需独立评估。

### 问题二：宪法应该写得宽泛还是具体？

**后续研究结论：形成了互补路径。**

Sandipan Kundu 等人的 [Specific versus General Principles for Constitutional AI](https://arxiv.org/abs/2310.13798)发现，大模型可以从近似“做对人类最有利的事”这类一般原则中泛化出部分无害行为；但更具体的宪法对特定伤害类型仍提供更细粒度控制。

**分析判断：** 实际系统更适合“少量总则 + 场景化细则 + 冲突裁决规则”，而不是在宽泛与具体之间二选一。

### 问题三：谁有权制定宪法？

**后续研究结论：已有参与式方法验证，但代表性问题未解决。**

Saffron Huang、Divya Siddarth、Liane Lovitt、Thomas I. Liao、Esin Durmus、Alex Tamkin、Deep Ganguli 的 [Collective Constitutional AI](https://doi.org/10.1145/3630106.3658979)（FAccT 2024）提出从目标人群、原则征集到训练评估的多阶段流程。研究使用约一千名美国成年人参与形成公众宪法，并报告相较开发者原则训练的模型，在九个社会偏见维度上有所改善，同时未降低其所测的一般能力。

**仍未解决：** 单一国家样本不能代表全球文化与弱势群体；参与方式、议程设置、少数意见保护和最终决策权仍需制度设计。

### 问题四：原则驱动方法能否抵抗越狱并进入生产？

**后续研究结论：防御效率有明显工程进展，但不能宣称“越狱已解决”。**

Hoagy Cunningham、Jerry Wei 等人的 [Constitutional Classifiers++](https://arxiv.org/abs/2601.04603)提出完整对话上下文分类器、两阶段级联和线性探针集成。论文报告相对其基线分类器将计算成本降低四十倍，在生产流量上的拒绝率为百分之零点零五；超过一千七百小时红队测试中，没有攻击同时完成八个目标查询并达到无防御模型的细节水平。

这些数字来自作者团队的论文报告，评测目标也有限，因此应视为特定系统与威胁模型下的证据，而非普遍安全保证。

### 问题五：教“正确行动”够不够，原则能否分布外泛化？

**后续研究结论：对“为什么”的训练显示更强泛化迹象，但完全对齐仍未解决。**

Anthropic 在 2026 年 5 月 8 日发布的 [Teaching Claude why](https://www.anthropic.com/research/teaching-claude-why) 中报告：只训练符合评测分布的正确行为，分布外泛化有限；加入价值与伦理理由的示例、宪法文档、虚构故事和更丰富环境后，其内部评测中的代理失配行为进一步下降，并在强化学习过程中保持改进。

该文章同时明确表示，完全对齐高智能模型仍是未解决问题，现有审计也不足以排除灾难性自主行动。因此，这条路径应理解为提高泛化的经验进展，而不是终局证明。

## 我的综合判断

> **以下为分析判断，不是论文原文结论。**

CAI 最重要的贡献不是“用 AI 取代人”，而是把监督重新分层：人类负责价值选择、程序正当性与最终问责；模型负责扩展样例、批评和比较；评测负责持续寻找原则没有覆盖的行为。

它的下一阶段不会只是更长的宪法，而会是“宪法版本管理 + 多利益相关方参与 + 冲突裁决 + 分布外评测 + 运行时防御”的组合工程。任何只展示原则文本、却不公开评测口径和失败案例的系统，都不能仅凭“使用了宪法”获得额外信任。

## 适合公开发布的平台

- [知乎](https://www.zhihu.com/)：适合把论文方法拆成问题式叙事，连接 AI 从业者、研究者与关注产业趋势的投资人；文章和专栏便于沉淀长内容与讨论。平台定位可参考[知乎机构号介绍](https://zhstatic.zhihu.com/org/org-introduction-2019.02.pdf)。
- [CSDN 创作中心](http://mp.csdn.net)：适合增加流程图、伪代码、复现实验和工程实现，触达中文开发者；官方创作中心支持文章、代码、问答与数据管理。
- [Medium](https://medium.com/)：适合发布英文版或中英双语版，面向国际从业者、研究人员与科技投资读者；官方[发布指南](https://medium.zendesk.com/hc/en-us/articles/225168768-Writing-and-publishing-your-first-story)显示其支持主题、publication、邮件订阅触达与公开主页分发。

建议保留同一套引用结构：论文结论标“原论文”，复现实验或后续结果标“后续研究”，个人推断标“分析判断”。这样比简单加一句“仅供参考”更能提升可信度。

## 阅读入口

- 主论文：[arXiv 官方页](https://arxiv.org/abs/2212.08073)｜[公开 PDF](https://arxiv.org/pdf/2212.08073)
- RLAIF vs. RLHF：[arXiv:2309.00267](https://arxiv.org/abs/2309.00267)
- Specific versus General Principles：[arXiv:2310.13798](https://arxiv.org/abs/2310.13798)
- Collective Constitutional AI：[DOI 10.1145/3630106.3658979](https://doi.org/10.1145/3630106.3658979)
- Constitutional Classifiers++：[arXiv:2601.04603](https://arxiv.org/abs/2601.04603)
- Teaching Claude why：[Anthropic 官方文章](https://www.anthropic.com/research/teaching-claude-why)
- Amanda Askell 履历：[个人主页](https://askell.io/about)
