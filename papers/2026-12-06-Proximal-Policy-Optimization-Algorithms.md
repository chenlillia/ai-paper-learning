# Proximal Policy Optimization Algorithms

- **首次推送日期：** 2026-12-06
- **作者：** John Schulman; Filip Wolski; Prafulla Dhariwal; Alec Radford; Oleg Klimov
- **会议/期刊：** arXiv 预印本
- **发表年份：** 2017
- **ArXiv ID：** 1707.06347
- **唯一标识：** arXiv:1707.06347; DOI:10.48550/arXiv.1707.06347
- **官方论文页：** https://arxiv.org/abs/1707.06347
- **原始飞书学习博客：** https://bytedance.larkoffice.com/docx/TqNodgMVHoxFa8xiF7NcSUyyngg

---
# PPO：从剪切代理目标到 RLHF 的经典策略优化方法

> **今日推荐：***Proximal Policy Optimization Algorithms*（PPO）
> 
> **一句话价值：** PPO 用一个可由常规随机梯度法优化的剪切代理目标，把策略梯度更新做得更易实现、更易调参与更适合重复使用同一批采样数据；它后来也被用于 InstructGPT 的 RLHF 训练流程。但 PPO 的“proximal”并不等于严格信赖域保证，其效果对环境、策略参数化和代码级实现细节都很敏感。
> 
> **证据标签：** 文中明确区分 **论文原始结论**、**后续研究结论** 与 **分析判断**。

**论文信息：** John Schulman、Filip Wolski、Prafulla Dhariwal、Alec Radford、Oleg Klimov，2017 年；ArXiv ID：`1707.06347`；DOI：`10.48550/arXiv.1707.06347`。

**官方论文页：**[arXiv](https://arxiv.org/abs/1707.06347)　**合法公开 PDF：**[arXiv PDF](https://arxiv.org/pdf/1707.06347)　**作者团队发布说明：**[OpenAI PPO](https://openai.com/index/openai-baselines-ppo/)

## 为什么今天值得重读 PPO

PPO 的价值不在于提出了一个形式最严密的策略优化理论，而在于找到了一个工程上极具生命力的折中点：比普通策略梯度更能避免过大的单次更新，又不需要像 TRPO 那样求解带约束的二阶近似问题。原论文将其定位为在样本复杂度、实现简洁性和运行时间之间取得较好平衡的方法；OpenAI 当时也称其因易用性和良好表现成为团队默认的强化学习算法。[[1]](https://arxiv.org/abs/1707.06347)[[2]](https://openai.com/index/openai-baselines-ppo/)

它与生成式 AI 的联系也有明确的一手证据。InstructGPT 论文把训练流程写成监督微调、奖励模型训练、使用 PPO 最大化奖励模型得分三步，并明确说明最后一步采用 PPO。[[3]](https://arxiv.org/abs/2203.02155) 因此，更准确的说法是：**PPO 是已有 RLHF 系统中的一个关键策略优化器**，而不是“PPO 单独造就了大语言模型对齐”。

## 核心方法：剪切代理目标到底做了什么

策略梯度希望增大能带来正优势的动作概率，减小带来负优势的动作概率。PPO 首先比较新旧策略对同一动作给出的概率：

$$r_t(\theta)=\frac{\pi_\theta(a_t\mid s_t)}{\pi_{\theta_{old}}(a_t\mid s_t)}$$

若直接最大化 $r_t(\theta)\hat A_t$，同一批数据上做多轮更新时，新策略可能离采样策略越来越远。PPO-Clip 改用：

$$L^{CLIP}(\theta)=\hat{\mathbb E}_t\left[\min\left(r_t(\theta)\hat A_t,\;\operatorname{clip}(r_t(\theta),1-\epsilon,1+\epsilon)\hat A_t\right)\right]$$

直觉上，`min` 让目标采取更保守的一侧：当更新已朝有利方向走得过远，继续放大概率比率不再得到同等收益；当更新朝不利方向移动时，剪切不会替它“免罚”。原论文称其为对性能的一种悲观代理，并用这一目标支持对同一批轨迹进行多轮小批量更新。[[1]](https://arxiv.org/abs/1707.06347)

这里最容易产生误读。**剪切的是代理目标中的概率比率贡献，不是把最终策略的所有概率比率硬性锁在区间内。** 后续的 Truly PPO 明确指出，原始 PPO 既不能严格限制 likelihood ratio，也不能保证一个定义清晰的信赖域约束。[[4]](https://arxiv.org/abs/1903.07940)

## 算法结构：为什么它容易进入现有训练栈

原论文中的 Actor-Critic 版本把三个部分放进同一优化目标：剪切策略目标、价值函数误差和熵奖励。训练循环则是：用当前策略与环境交互，估计优势，随后对代理目标进行若干轮小批量优化。[[1]](https://arxiv.org/abs/1707.06347)

这一结构的优势是无需专门的约束优化器，能直接使用自动微分和一阶优化；策略网络与价值网络也可以共享参数。对工程团队而言，PPO 的可迁移价值常常来自这个接口层面的简单性，而不是某个单独公式。

## 原论文实验告诉了我们什么

**论文原始结论：** 在论文测试的模拟机器人运动与 Atari 游戏基准上，PPO 相较所比较的在线策略梯度方法取得了有竞争力的表现。连续控制实验中，剪切目标在所测变体里表现最好；Atari 实验中，PPO 的样本复杂度明显优于 A2C，与 ACER 接近，但实现更简单。论文还展示了 PPO 在三维 Humanoid 跑动、转向和受扰恢复任务上的学习结果。[[1]](https://arxiv.org/abs/1707.06347)

**影响边界：** 这些证据主要来自论文当时的 MuJoCo、Roboschool 和 Atari 基准，不能直接推出 PPO 在所有环境、所有策略分布或所有大模型后训练场景都更优。原论文报告的是经验比较，并没有证明 PPO-Clip 对任意问题都具有单调改进保证。

## 作者与可核验履历

论文作者为 John Schulman、Filip Wolski、Prafulla Dhariwal、Alec Radford 和 Oleg Klimov；arXiv 官方页面显示其论文署名机构为 OpenAI。[[1]](https://arxiv.org/abs/1707.06347)

- **John Schulman：** 其个人主页显示，他是 Thinking Machines 联合创始人兼首席科学家；此前曾在 Anthropic Alignment Science 团队工作，是 OpenAI 联合创始人，参与领导 ChatGPT 的创建并在 2022—2024 年共同领导后训练团队；他在 UC Berkeley 获计算机科学博士学位，导师为 Pieter Abbeel，研究方向包括机器人与强化学习。[[5]](http://joschu.net/index.html)
- **Prafulla Dhariwal：** 其个人主页显示，他是 OpenAI 研究科学家，研究生成模型与无监督学习，本科阶段在 MIT 学习计算机、数学和物理；其公开论文列表包含 PPO、GPT-3、扩散模型、DALL·E 与 Glow 等工作。[[6]](https://prafulladhariwal.com/)
- **Filip Wolski、Alec Radford、Oleg Klimov：** 本次能由一手来源确认的是他们在 PPO 论文中的作者身份及当时的 OpenAI 署名机构；未检索到足够可靠、可直接核验的个人官方履历，因此不补写二手简介。

## 行业价值、实际影响与边界

PPO 的行业价值可以概括为三点。第一，它降低了稳定策略优化的实现门槛，使团队能在常规深度学习训练栈中使用一阶优化。第二，它允许对采样数据做多轮小批量更新，改善了普通策略梯度“一批数据只更新一次”的低效做法。第三，它成为连接经典控制、机器人学习与部分 RLHF 系统的一条方法链路；InstructGPT 是公开的一手案例。[[1]](https://arxiv.org/abs/1707.06347)[[3]](https://arxiv.org/abs/2203.02155)

但影响不能被夸大。PPO 不提供通用的严格信赖域保证；其稳定性仍依赖优势估计、奖励尺度、策略参数化、优化器、批量大小、更新轮数和各类剪切设置。尤其在大语言模型后训练中，奖励模型偏差、KL 控制、数据分布与人工偏好代表性是独立问题，不能由 PPO 的剪切目标自动解决。

## 后续研究：原始问题解决到什么程度

### 问题一：剪切是否真的保证“近端”更新

**后续研究结论：部分解决，但未形成对原版 PPO 的普遍保证。** Truly PPO 指出，原版 PPO 无法严格限制概率比率，也不能落实定义清晰的信赖域；作者提出 rollback clipping，并把剪切触发条件改为基于信赖域的条件，报告了样本效率和性能改善。作者包括 Yuhui Wang、Hao He、Chao Wen、Xiaoyang Tan。[[4]](https://arxiv.org/abs/1903.07940)

**分析判断：** 这项工作给出了更接近“真正 proximal”的替代路径，但它没有把原始 PPO-Clip 变成带通用保证的方法，也不意味着所有任务都应直接换成 Truly PPO。

### 问题二：标准设计能否跨环境泛化

**后续研究结论：尚未充分解决。** Chloe Ching-Yun Hsu、Celestine Mendler-Dünner、Moritz Hardt 在 *Revisiting Design Choices in Proximal Policy Optimization* 中走出常用基准范围，展示了标准 PPO 的三类失败模式，并说明代理目标和策略参数化的替代选择可避免这些特定失败。论文强调，许多被当作标准组件的设计其实与特定仿真环境绑定。[[7]](https://arxiv.org/abs/2009.10897)

**分析判断：** 解决路径不是寻找一套永久固定的超参数，而是把动作分布、代理目标和环境几何重新纳入算法设计；跨域部署前必须重新验证。

### 问题三：为什么多种剪切启发式会有效

**后续研究结论：机制得到更深入解释，但不是终局。** Saurabh Garg、Joshua Zhanson、Emilio Parisotto、Adarsh Prasad、Zico Kolter、Zachary Lipton、Sivaraman Balakrishnan、Ruslan Salakhutdinov、Pradeep Ravikumar 在 ICML 论文中发现 PPO 的 actor 梯度呈明显重尾特征，概率比率和优势是主要来源；他们提出用高维鲁棒估计器 GMOM 替代三种剪切技巧，并在一组 MuJoCo 连续控制任务上以更少超参数调节达到与完整 PPO 启发式相当的表现。[[8]](https://proceedings.mlr.press/v139/garg21b.html)

**分析判断：** 这提供了“剪切可能在对抗重尾梯度”这一解释和鲁棒统计路径，但其验证范围仍是特定连续控制基准，尚无充分证据证明可普遍替代 PPO 的工程技巧。

### 问题四：性能来自核心算法还是实现细节

**后续研究结论：归因问题仍未彻底解决。** Logan Engstrom、Andrew Ilyas、Shibani Santurkar、Dimitris Tsipras、Firdaus Janoos、Larry Rudolph、Aleksander Madry 的 ICLR 研究显示，代码级优化对 agent 行为有重大影响，并承担了 PPO 相对 TRPO 的大部分累计回报增益。[[9]](https://arxiv.org/abs/2005.12729)

**分析判断：** 复现 PPO 时，只实现论文中的核心损失并不足够。可信比较应公开实现细节、消融实验、随机种子和训练预算；否则“算法改进”可能只是实现配方改变。

## 建议重点阅读顺序

1. **第 2 节 Background：** 先理解策略梯度、TRPO 代理目标与 KL 约束，明确 PPO 在替代什么。
2. **第 3 节 Clipped Surrogate Objective：** 全文核心。逐项理解概率比率、优势正负号、`min` 和 `clip` 的联合作用，并结合图 1、图 2 看目标如何饱和。
3. **第 5 节 Algorithm：** 看剪切目标如何与价值损失、熵奖励及 GAE 组成可训练的 Actor-Critic 系统。
4. **第 6 节 Experiments：** 将连续控制、Humanoid 和 Atari 分开读，重点关注比较对象、训练预算与评价指标，不只看最终曲线。
5. **附录与后续研究：** 对照超参数表，再读 Implementation Matters 和 Design Choices，识别“算法定义”与“实现配方”的边界。

## 读者可以带走的核心方法与优势

- **把难约束转化为可优化的保守代理：** 不直接求解复杂的硬约束问题，而是设计对过大更新收益进行截断的目标。
- **围绕数据复用设计目标：** 目标函数服务于同一批轨迹的多轮小批量训练，而非只追求单步梯度的形式简洁。
- **把稳定性视为系统属性：** 优势估计、价值损失、熵、归一化、优化器和策略分布共同决定结果。
- **用失败模式校准“标准做法”：** 基准上有效的默认设置，不等于跨环境的普适原则。
- **对算法增益做分层归因：** 核心公式、代码级优化、训练预算和评测协议应分别消融。

## 仍值得继续追问

- 能否构造既保留 PPO 工程简洁性、又能对策略距离与性能退化提供更强保证的更新规则？目前有替代路径，但没有对原始 PPO 的统一修复。
- 在离散语言动作空间与超大策略网络中，token 级概率比率、序列级奖励和 KL 控制之间如何建立更可靠的对应？本次核验到的材料不足以支持“已经解决”的结论。
- 如何将重尾梯度的鲁棒估计扩展到大规模分布式后训练，并证明其收益不是特定任务或实现造成？截至本次执行，尚无充分一手证据可判定已普遍解决。
- 当奖励模型存在系统偏差时，PPO 的稳定优化是否反而会更稳定地放大错误目标？这属于奖励建模与对齐问题，PPO 本身并不提供答案。

## 适合公开发布的平台

- **知乎文章 / 专栏：** 适合中文深度解读、问答联动和学术观点讨论；知乎官方材料将文章与专栏定位为可沉淀内容、建立专业影响力的独立创作空间。[[10]](https://zhstatic.zhihu.com/org/org-introduction-2019.02.pdf)
- **CSDN 博客：** 适合面向 AI 工程师发布含公式、代码与复现实践的技术版本；CSDN 官方创作内容强调开发者与企业的内容创作、分发及效果追踪。[[11]](https://blog.csdn.net/blogdevteam/article/details/160254198)
- **微信公众号：** 适合经营稳定订阅读者、形成系列化中文论文学习栏目；优势在于直接触达已有订阅关系，建议对公式与代码块做移动端排版适配。
- **Medium：** 适合发布英文版并触达国际技术与研究读者；官方帮助中心支持公开故事、主题标签、代码块、图片、第三方嵌入和 publication 投稿。[[12]](https://medium.zendesk.com/hc/en-us/articles/225168768-Writing-and-publishing-your-first-story)
- **LinkedIn Articles / Newsletter：** 适合面向 AI 从业者、企业决策者和投资人强调产业影响、方法边界与团队能力；建议把技术推导压缩，把实验边界和商业含义前置。
- **Substack：** 适合把论文学习做成持续通讯，沉淀跨期读者关系；可将正文、短评和后续研究追踪组织为连续栏目。

## 结语

PPO 最值得学习的不是“剪切万能”，而是如何在理论动机、优化可行性与工程复杂度之间做出高质量折中。它的成功证明了一个足够简单、容易集成、在多类基准上表现可靠的算法可以产生巨大影响；后续研究则提醒我们，简洁的代理目标不等于严格保证，默认实现也不等于普适原理。

如果只记住一条阅读主线，可以记住这句：**PPO-Clip 是实用的保守更新近似，不是严格信赖域本身。**
