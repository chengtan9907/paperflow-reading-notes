---
user_id: "cheng tan"
paper_id: 24343
arxiv_id: "2612.14065v1"
title: "Which Way Does the Bias Go? The Implied Objectives of Reward-Dependent Sampling in RLVR"
publish_date: "2026-12-08"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.14065v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.14065v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-14T00:19:35"
---
# Which Way Does the Bias Go? The Implied Objectives of Reward-Dependent Sampling in RLVR

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：reinforcement learning with verifiable rewards · reward-dependent sampling · implied objective · group-mean centering

## 一句话总结

论文提出“隐含目标微积分”，证明 DAPO 式动态补样在二值奖励与组均值中心化下只改变全局尺度而不改变提示相对权重，指出固定样本量估计器只能实现多项式提示权重、无法精确实现对数或对数几率目标，并提出 stopped-sum 自适应估计器以在硬 rollout 上限下改善 pass@1。

## 摘要

> guide the estimator or the data collection process: virtual re-
> wards create nonzero gradients within homogeneous groups
> Reward-dependent sampling is widely used in reinforcement
> (He et al. 2026); DAPO discards groups whose responses learning with verifiable rewards to avoid uninformative roll-
> all agree and refills the batch with newly sampled prompts2026 out groups, yet its implied objective often remains unclear.
> In this paper, we introduce an implied-objective calculus that (Yu et al. 2025); and Reinforce-Ada allocates rollouts adap-
> maps sampling procedures and gradient estimators to their tively, downsamples each response pool to a fixed-size up-
> implied prompt-level objectives. Under binary rewards and date group, and motivates nonlinear prompt objectives thatDec group-mean centering, we prove that dynamic refill, as used emphasize harder prompts (Xiong et al. 2025); other meth-
> in DAPO, preserves the relative prompt weights of the under- ods reweight prompts by estimated success rates (Heckel,8
> lying estimator up to a global scaling factor. Although refill Soltanolkotabi, and Thramboulidis 2026).
> retains prompts of intermediate difficulty more frequently,
> However, these interventions can systematically alter this shift is exactly offset by the conditional gradients of the
> the expected policy update by changing which prompts retained groups. We further show that a broad class of fixed-
> size estimators can realize only polynomial prompt weights, contribute and how strongly they are weighted. Prior
> ruling out exact realization of logarithmic and log-odds objec- work has analyzed finite-group advantage bias, token-level
> tives. To overcome this limitation, we propose stopped-sum, an importance-ratio bias, and the objectives induced by fixed-[cs.LG] adaptive estimator that samples until both reward outcomes sample weighting schemes (Yang et al. 2026; Zhang et al.
> appear and sums the gradient contributions of all sampled 2026; Davis and Recht 2025; Zheng 2026), but not the ob-
> rollouts using a predictable baseline. Without a rollout cap, jective induced when observed rewards decide whether to
> stopped-sum exactly induces the objective logit(p) −p. A continue sampling and which groups to retain (Xiong et al.
> finite cap smoothly limits the emphasis on prompts with ex- 2025; Zhang et al. 2025). This leaves a basic question:
> treme success probabilities, providing interpretable control
> over the implied objective through the rollout budget. Ex- What objective is induced when observed rewards govern
> periments with Qwen2.5-Math-1.5B on GSM8K and MATH sampling and selection? The answer cannot be inferred from
> levels 3–5 validate the predicted sampling and gradient alloca- the distribution of selected prompts alone. A prompt’s ex-
> tion. Under a hard rollout cap, stopped-sum improves bench- pected contribution depends jointly on how likely its group
> mark pass@1 over GRPO under both training distributions, is to be selected and on the conditional gradient carried by
> maintains pass@32 on three of five benchmarks, and signifi- the group when selected.
> cantly improves it on one. A fixed-size control on MATH500
> In this paper, we answer this question with a stopped-
> attributes most of the pass@1 gain to the predictable baseline,
> sum estimator that converts reward-dependent computation with the remaining gain associated with adaptive stopping.
> directly into a prompt weight. For each prompt, we sam-
> ple until both reward outcomes have been observed or a

Q1: 这篇论文试图解决什么问题？

1. 核心问题：采样器不是中立的。RLVR 通常对每个 prompt 采样一组 response，用可验证奖励判断对错，再做 group-relative policy optimization。若组内全对或全错，组均值中心化后的 advantage 全为零，该组对梯度没有贡献。于是 DAPO 等方法会丢弃这类“无信息”组，并从新 prompt 补样；Reinforce-Ada 等方法则动态分配 rollout、下采样到固定大小更新组，或按估计成功率给 prompt 重新加权。这些操作表面上是“提高数据效率”，实际上改变了哪些 prompt 进入训练、以多大权重进入训练，从而改变优化目标。

2. 现有分析只覆盖局部偏差。已有工作分析了 finite-group advantage bias、token-level importance-ratio bias，以及固定样本加权方案诱导的目标，但摘要明确指出，这些工作没有回答“动态采样过程整体诱导了什么 prompt-level 目标”。仅看被选 prompt 的分布也不够：一个 prompt 的期望贡献取决于它被选中的概率与它在被选中条件下的梯度，两者可能同向，也可能反向。标题中的“Which Way Does the Bias Go?”正是这个问题的凝练：采样偏差到底把优化推向更容易还是更难的 prompt，不能凭直觉判断。

3. 具体理论缺口。DAPO 式 refill 更常保留中等难度 prompt，直觉上会偏向“可学习”的样本；但保留组的条件梯度可能因组内奖励结构而变化。若只看保留频率，会得出“目标被重新加权”的结论；若把条件梯度算进去，结论可能相反或抵消。论文要给出精确的映射与可证明的权重关系。另一方面，固定 group size 的估计器在表达 prompt 权重时存在结构性限制：一大类方法只能产生多项式权重，无法精确表达对数或对数几率这类在成功率接近 0 或 1 时发散的目标。这解释了为什么仅靠调 group size、补样或固定加权，难以实现某些理想课程。

4. 实践问题。若动态采样确实改变了目标，那么方法之间的比较就不能只看 pass@1，还要看它们隐含优化的是哪些 prompt、在 hard rollout cap 下如何分配预算。论文提出 stopped-sum 的动机，是在固定 rollout 预算下构造一个更接近理想 log-odds 或 logarithmic 目标的估计器，同时避免固定样本量估计器的表达限制。摘要没有给出全部假设与证明细节，以上关于“条件梯度抵消”的机制解释属于基于摘要的合理推断，具体公式需回原文核验。

Q2: 有哪些相关研究？

1. RLVR 与组相对策略优化。论文处在 RLVR 与 GRPO 这一支：对每个 prompt 采样一组 response，用可验证奖励计算组内相对 advantage；全对或全错组无梯度。GRPO 是摘要中明确出现的基线。DAPO（Yu et al. 2025）丢弃全对或全错组并用新采样 prompt 补批，是本文重点分析的 dynamic refill 对象。

2. Reward-dependent sampling 与自适应 rollout。Reinforce-Ada（Xiong et al. 2025）自适应分配 rollout，把每个 response pool 下采样到固定大小的 update group，并强调 harder prompts 的非线性 prompt 目标；He et al. 2026 讨论 virtual rewards 在 homogeneous groups 内制造非零梯度；Heckel, Soltanolkotabi, and Thramboulidis 2026 按估计成功率重新加权 prompt。这些方法都在“采样或加权”层面干预，本文则试图给出它们各自诱导的 prompt-level 目标。

3. 估计器偏差的理论分析。Yang et al. 2026、Zhang et al. 2026、Davis and Recht 2025、Zheng 2026 分别分析 finite-group advantage bias、token-level importance-ratio bias、固定样本加权方案诱导的目标等。本文的差异在于：不只看某个偏差项，而是把采样程序与梯度估计器整体映射为隐含目标，并比较不同方法的 prompt 权重函数。

4. 与对数几率或对数目标的关系。二值奖励下，组均值中心化的自然梯度与成功概率 p 的梯度、log-odds 的梯度有紧密联系；若希望优化 log p 或 log(p/(1-p))，需要对 prompt 权重做特定形式的逆概率加权。本文的“固定样本量只能实现多项式权重”结论，正是相对于这类理想权重而言的。具体形式化定义与定理条件需以原文为准。

5. 与课程学习或难例挖掘的关系。Reinforce-Ada 等工作强调 harder prompts；本文指出“保留更难 prompt”不等于“目标更偏向难 prompt”，因为条件梯度会改变实际权重。这为课程学习中的经验性重加权提供了理论警示。

Q3: 论文如何解决这个问题？

1. 总体框架：implied-objective calculus。作者把一次 RLVR 更新看成由两部分组成：采样程序 S 决定每个 prompt 被选中或保留的概率 q_S(p)（p 为该 prompt 的成功概率），梯度估计器 G 决定在给定组内 reward 模式下产生多大的条件梯度 g_G(p)。若期望更新可写成 Σ_p w(p) ∇ℓ_p(θ)，则 w(p)=q_S(p)·E[g_G(p)|selected] 就是该采样、估计器组合的隐含 prompt 权重，ℓ_p 是对应目标。论文的核心是推导不同 S、G 组合下的 w(p)，并比较其函数形式。

2. 定理一：dynamic refill 的权重不变性。在二值奖励、组均值中心化、每组固定 G 个 rollouts 的设定下，DAPO 式 refill 会提高中等难度 prompt 的保留概率：全对或全错组被丢弃后，p 接近 0 或 1 的 prompt 更可能被丢弃，p 接近中间值的 prompt 更可能被保留。直觉上这会重新加权目标。但作者证明，保留组的条件梯度恰好按 1/q_refill(p) 的比例放大，与保留概率相乘后抵消，因此隐含 prompt 相对权重与底层估计器相同，只差一个全局 scaling factor。换句话说，refill 改变的是“哪些 prompt 被看到”的频率，不是“不同 prompt 在目标中的相对权重”。这是本文最反直觉、也最核心的结论。

3. 定理二：固定样本量估计器的多项式上限。作者进一步考察一大类固定样本量估计器：每个 prompt 的 rollout 数不随奖励结果自适应变化，估计器只对固定数量的样本做加权或中心化。此类估计器的保留概率与条件梯度都是 p 的多项式（或可由多项式表达），因此隐含权重 w(p) 只能落在多项式族中。对数目标（如 log p）和对数几率目标（log(p/(1-p))）在 p→0 或 p→1 时具有奇异性，不能由多项式精确表示。于是，无论怎样在固定样本量框架内调参，都无法精确实现这些理想课程；这解释了 reward-dependent sampling 的一个结构性限制。

4. stopped-sum：自适应停时估计器。为突破固定样本量的限制，作者提出 stopped-sum：对每个 prompt 持续采样，直到至少出现一次成功和一次失败（两种 reward outcome 都出现），然后把所有已采样 rollout 的梯度贡献求和，并使用一个“可预测基线”（predictable baseline）。“可预测”意味着基线只依赖停时之前已观测到的信息，不依赖未来样本，从而在可选停止（optional stopping）下保持估计的无偏或低偏。由于停时长度本身携带奖励信息，stopped-sum 的权重可以突破固定样本量的多项式族，向 log-odds 或 logarithmic 目标靠拢。摘要没有给出完整算法伪代码与定理，以上关于可预测基线的作用属于合理推断，需回原文确认。

5. 与 DAPO 的区别。DAPO 的 refill 是在 batch 层面替换无信息组，保持固定 group size；stopped-sum 是在 prompt 层面自适应决定采样次数，直到奖励结果覆盖两类。前者不改变相对权重，后者试图改变权重函数本身。论文在 hard rollout cap 下与 GRPO 比较 pass@1，说明自适应停时在预算受限时可能更有效。

Q4: 论文做了哪些实验？

1. 理论预测的经验校验。摘要残片提到对预测的采样与梯度分配进行验证（原文出现“levels 3–5 validate the predicted sampling and gradient allocation”一类表述，具体指代需查原文）。这类实验通常会比较不同难度 prompt 的实际保留频率、组内奖励构成、条件梯度范数或方向，检查 refill 的“保留概率上升”是否被“条件梯度下降”抵消。摘要没有给出具体指标与数值。

2. 主实验：hard rollout cap 下的 pass@1。作者在硬 rollout 上限下比较 stopped-sum 与 GRPO，报告 benchmark pass@1。结论是 stopped-sum 在两种训练分布上都优于 GRPO，并在其中一个分布上显著提升。“两种训练分布”具体是什么（数据集、难度分布、模型规模）摘要未说明；“显著”的统计检验、效应量、置信区间也未给出。不能从摘要推断提升幅度。

3. 实验设计的关键变量。可推断的自变量包括：采样器（stopped-sum 与 GRPO 或固定样本基线）、rollout cap、训练分布（两种）、prompt 难度或成功率。因变量是 pass@1。潜在的控制变量包括模型、训练步数、batch size、group size、学习率、评测 benchmark。由于正文缺失，无法判断这些变量是否对齐，尤其是 stopped-sum 的自适应采样可能消耗不同数量的 rollout，hard cap 是否按总 rollout 数还是按每 prompt 上限计算，会直接影响公平性。

4. 缺失的实验维度。摘要没有显示：与 DAPO、Reinforce-Ada 等 reward-dependent sampling 方法的直接比较；不同 cap 的 scaling trend；pass@k、训练稳定性、方差、wall-clock；消融 stopped-sum 的停时条件与可预测基线；非二值奖励下的表现。若原文有这些实验，摘要未体现；若没有，则是明显的外部有效性缺口。以上为基于摘要的实验清单重构，不是对论文实际实验的完整列举。

Q5: 发现了什么实验现象？

1. 最核心的反直觉现象：保留频率与目标权重方向相反。DAPO 式 refill 更常保留中等难度 prompt，直觉上会把目标推向“可学习”的中间区域；但作者证明条件梯度会按保留概率的倒数放大，二者相乘后相对权重不变。也就是说，采样层面的偏差被梯度层面的条件效应精确抵消。这个现象直接回应标题：不能从“哪些 prompt 被保留”推断“目标偏向哪些 prompt”。

2. 固定样本量的“表达天花板”。论文给出一个负结果：一大类固定样本量估计器只能实现多项式 prompt 权重，无法精确实现 log 或 log-odds 目标。这不是某个超参没调好，而是函数族的结构性限制。其现实含义是：在固定 group size 下，无论怎样做 reward-dependent 筛选或补样，都无法精确复现某些理想课程；若要逼近这些目标，必须让采样次数随奖励结果自适应。

3. stopped-sum 的收益具有分布依赖性。摘要说 stopped-sum 在两种训练分布上都提升 pass@1，但只在其中一个分布上显著。这说明自适应停时的收益不是普适的，可能与训练分布中 prompt 难度分布、成功与失败比例、cap 松紧有关。由于摘要没有给出效应量和方差，无法判断“提升但其中一个不显著”是因为效应小、方差大，还是因为该分布下 stopped-sum 的停时经常被 cap 截断。

4. hard cap 下的权衡。stopped-sum 的采样次数是随机的：越接近中等难度，越容易较快看到两种结果；极难或极易 prompt 可能需要很多样本，甚至永远等不到另一种结果。hard rollout cap 会截断这些长停时，可能把“自适应”变成“对极端 prompt 的隐性丢弃”。这既可能保护预算，也可能引入新的选择偏差。摘要出现“Without a rollout cap”的残片，提示作者可能讨论了无上限时的行为；若无限采样并不更好，则 stopped-sum 的价值主要在预算受限场景，而非无约束场景。

5. 指标间的张力。主指标是 pass@1，但 stopped-sum 的 rollout 消耗是随机的；若 cap 按总预算计，pass@1 提升可能来自更聪明的预算分配，而不是单位样本效率提升。摘要没有报告 rollout 数、训练时间或单位 compute 的 pass@1，因此无法区分这两种解释。另一个张力是训练分布上的平均提升与单一分布显著：前者说明稳健性，后者说明异质性，二者需要同时看。

6. 理论验证的层级。摘要残片提到对预测的采样与梯度分配进行验证，说明作者不只报告最终性能，还试图检查中间机制。但摘要没有给出验证结果的具体形态（例如保留频率曲线、梯度范数对比、权重函数拟合）。这些是判断理论是否真正被数据支持的关键，需回原文看。

Q6: 有什么可以进一步探索的点？

1. 推广到非二值奖励。本文理论建立在二值奖励与组均值中心化上。现实 RLVR 可能有多级奖励、部分 credit、reward model 的连续分数，或带格式与工具调用的复合奖励。需要研究：stopped-sum 的停时条件如何定义（“两种结果”不再成立）；多项式权重上界是否仍成立；log-odds 目标是否有自然推广。

2. 超越组均值中心化。若使用 leave-one-out baseline、batch-level baseline、value function、advantage normalization 或 token-level credit assignment，隐含目标会改变。一个有价值的方向是把 implied-objective calculus 扩展到这些估计器，给出统一的权重函数分类，并判断哪些组合仍保持 refill 不变性。

3. stopped-sum 的有限样本理论。需要给出停时期望、方差、尾风险、cap 截断偏差的显式界；比较不同可预测基线（常数、running mean、停时依赖基线）的方差与偏差权衡；分析 cap 很紧时是否退化为固定样本估计器。还可研究自适应 cap：根据 prompt 难度估计动态分配预算，而不是全局硬 cap。

4. 近似实现 log 或 log-odds 目标。虽然固定样本量不能精确实现，但可以用混合策略、随机化 group size、加权固定样本估计器做近似。需要给出近似误差与采样成本的 Pareto 前沿：用多少额外 rollout 换取多少目标逼近。也可能存在“多项式加少量自适应”的中间方案。

5. 与课程学习或难例挖掘结合。本文说明“保留中间难度”不等于“目标偏向中间难度”。后续可以把 implied weight 作为诊断量，设计显式的课程：先估计 p，再按目标权重 w(p) 采样，而不是依赖启发式 refill。需要防止成功率估计误差与采样偏差相互放大。

6. 实验范围扩展。应在更多模型规模、数学、代码、agentic 任务、长 CoT、多轮交互、OOD 评测上验证；报告 pass@1、pass@k、方差、rollout 成本、wall-clock；与 DAPO、Reinforce-Ada、固定样本加权等基线在统一 cap 下比较。特别需要测试极端难度 prompt 和奖励稀疏场景，因为那里停时最长、cap 截断最严重。

7. 理论统一。把 DAPO、Reinforce-Ada、success-rate reweighting 等纳入同一权重函数分类，回答“哪些方法在什么条件下等价或不等价”。还可探索与 off-policy correction、importance sampling、拒绝采样、sequential testing 的联系；stopped-sum 的停时视角可能与 optional stopping 或 martingale estimation 有更一般的理论连接。

8. 诊断工具。开发可复用的“隐含目标审计”：给定采样器和估计器，数值估计 w(p)，在训练前预测它会偏向简单、困难还是中间 prompt。这对 RLVR 的 prompt 数据配比、课程设计和 benchmark 解释都有直接价值。

Q7: 总结一下论文的主要内容

一、问题。论文研究 RLVR 中一个容易被忽略的问题：按奖励结果决定采样与保留哪些 prompt 或 rollout，会隐含地改变策略优化的 prompt-level 目标。典型做法是 group-relative RL：每个 prompt 采样一组 response，用可验证奖励算组均值中心化 advantage；全对或全错的组梯度为零，于是 DAPO 丢弃这些组并用新 prompt 补批，Reinforce-Ada 自适应分配 rollout 并下采样到固定 update group，其他方法按估计成功率重加权 prompt。这些方法都被视为提高样本效率，但作者指出，它们同时改变了“哪些 prompt 被优化、以多大权重被优化”。已有理论分析了 finite-group advantage bias、token-level importance-ratio bias 和固定样本加权目标，却没有给出动态采样过程整体诱导的目标。

二、方法主线。作者提出 implied-objective calculus：把采样程序 S 和梯度估计器 G 放在一起，推导期望策略更新对应的 prompt-level 目标。直观上，每个 prompt 的隐含权重等于“被采样或保留的概率”乘以“在保留条件下估计器产生的条件梯度”。只看前者会误判偏差方向；必须两者相乘。论文在二值奖励、组均值中心化、每组固定 G 个 rollouts 的设定下展开分析。

三、第一个理论结果。DAPO 式 dynamic refill 会提高中等难度 prompt 的保留频率：全对或全错组被丢弃后，成功率接近 0 或 1 的 prompt 更可能被丢弃，成功率居中的 prompt 更可能被保留。直觉上这会重新加权目标，偏向中等难度。但作者证明，保留组的条件梯度恰好按保留概率的倒数放大，与保留概率相乘后抵消；因此 refill 只改变一个全局 scaling factor，不改变各 prompt 的相对权重。换言之，refill 改变的是“看到哪些 prompt 的频率”，不是“目标中不同 prompt 的相对重要性”。这是论文最核心、也最反直觉的结论，直接回应标题“Which Way Does the Bias Go?”。

四、第二个理论结果。作者进一步证明，一大类固定样本量估计器只能实现多项式形式的 prompt 权重。固定样本量意味着每个 prompt 的 rollout 数不随奖励结果自适应变化；此类估计器的保留概率或条件梯度由 p 的多项式表达，故隐含权重落在多项式族。对数目标 log p 与对数几率目标 log(p/(1-p)) 在 p→0 或 p→1 时具有奇异性，不能被多项式精确表示。因此，无论怎样在固定 group size 内做筛选、补样或加权，都无法精确实现这些理想课程；这是结构性限制，不是调参问题。

五、stopped-sum。为突破固定样本量的表达限制，作者提出 stopped-sum：对每个 prompt 持续采样，直到成功和失败两种奖励结果都出现；然后把所有已采样 rollout 的梯度贡献求和，并使用可预测基线（predictable baseline）。停时长度本身携带奖励信息，因而可以产生非多项式权重，向 log-odds 或 logarithmic 目标靠拢。可预测基线只依赖停时前的历史，目的是在可选停止下控制偏置或方差。摘要没有给出完整伪代码与定理，具体停时定义、基线形式和理论保证需回原文确认；从摘要看，stopped-sum 是“用自适应采样换取目标表达能力”的估计器。

六、实验主线。论文在硬 rollout 上限下比较 stopped-sum 与 GRPO，报告 benchmark pass@1：stopped-sum 在两种训练分布上都优于 GRPO，并在其中一个分布上显著提升。摘要还提到对预测的采样与梯度分配进行验证（原文残片出现“levels 3–5”字样，具体指代需查原文），说明作者不仅看最终性能，也检查中间机制。但摘要没有给出数据集、模型规模、cap 大小、效应量、方差、rollout 成本等关键信息，无法判断提升幅度与稳健性；也没有显示与 DAPO、Reinforce-Ada 的直接比较。“两种分布上均提升、仅一个显著”提示收益具有分布依赖性，可能与难度分布和 cap 截断有关。

七、意义与边界。论文的贡献不只是提出一个新估计器，更是给出一种分析范式：把采样器与估计器映射到隐含目标，用权重函数比较不同 RLVR 采样策略。它提醒研究者，仅根据“保留了哪些 prompt”判断偏差方向会出错；必须同时考虑条件梯度。其理论边界也很清楚：二值奖励、组均值中心化、prompt-level 目标；在多值奖励、token-level credit、value baseline、有限 batch 非线性优化下，结论需要重新检验。stopped-sum 的停时可能很长，硬 cap 会截断极端 prompt，带来新的选择偏差；无 cap 时成本可能不可接受。总体而言，这是一篇“机制分析、不可能性与新估计器、受控实验”相结合的论文，适合作为 RLVR 采样偏差与隐含目标研究的参考框架。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：对 agentic RL：多轮 agent 训练常用 group-based RLVR 和按成功率筛选 prompt；本文提示“筛选后谁被加权”不能只看采样频率，需要看条件梯度。

## 基本信息

- 作者：Xiangyu Zhang
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.LG, stat.ML
- 日期：2026-12-08
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.14065v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成主要依据 PDF 检索命中的摘要片段与少量跨栏残片，正文各节为空；涉及公式机制、停时性质和实验细节的判断已标注为合理推断或待原文确认。
