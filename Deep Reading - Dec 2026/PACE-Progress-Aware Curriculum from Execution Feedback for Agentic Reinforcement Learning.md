---
user_id: "cheng tan"
paper_id: 25131
arxiv_id: "2612.23090v1"
title: "PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning"
publish_date: "2026-12-14"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.23090v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.23090v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-19T23:08:57"
---
# PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：agentic reinforcement learning · partial rollout · curriculum learning · execution feedback

## 一句话总结

PACE 针对 LLM agent 强化学习中全轨迹收集成本高、局部重放难以按失败模式和学习进展分配的问题，提出由执行反馈驱动的进展感知课程：按任务类型与错误类型组织 pre-error 上下文池，用近期错误发生率下降选择类别、用策略漂移/复用历史和熵差选择上下文，并以错误发生率缩放 skill-conditioned 自蒸馏与结果优势的局部更新，在 ALFWorld、WebShop 和 Search-based QA 上验证。

## 摘要

> Reinforcement learning for LLM agents is costly because trajectory collection requires repeated model generation and environment interaction. Partial rollouts from historical pre-error contexts avoid regenerating prefixes and concentrate exploration near failures, but their allocation must account for learning progress across failure modes and the changing relevance of historical contexts to the evolving policy. We propose PACE, a Progress-Aware Curriculum from Execution Feedback that combines hierarchical curriculum scheduling, skill-conditioned on-policy self-distillation, and error-incidence-weighted policy updates. PACE maintains a pool of pre-error contexts grouped by task type and diagnosed error type, then prioritizes categories with larger recent reductions in diagnosed error incidence. Within each selected category, it favors contexts with lower prefix policy drift, less recent reuse, and larger predictive entropy differences relative to the task's initial context. The current policy learns jointly from fresh partial and full-task rollouts using outcome advantages and skill-derived token-level advantages, with current category error incidence scaling their combination for local updates. Full-task rollouts preserve learning from initial states and continually refresh the error statistics and context pool. Experiments on ALFWorld, WebShop, and search-based question answering across two model sizes demonstrate the effectiveness of PACE.

Q1: 这篇论文试图解决什么问题？

1. 核心成本问题。LLM agent 通过多步决策与环境交互完成长时程任务，RL 需要采样大量完整轨迹；从初始状态反复尝试意味着后段决策的探索必须重新生成前面所有交互前缀，生成和环境交互成本随任务长度累积。论文把这一成本视为 agentic RL 的主要瓶颈之一。
2. Partial rollout 的机会与分配难题。从历史 pre-error context 恢复并采样新的 continuation，可以跳过已生成前缀，把额外探索集中在已诊断失败附近，同时保留任务结果作为学习信号。但“从哪里恢复、恢复后练多少”不是免费选择：失败模式异质，历史上下文会随策略更新而变得 off-policy，若均匀分配局部练习预算，可能把算力浪费在已学会的类别或过时上下文上。
3. 失败类别级的学习进展信号。论文假设不同 error category 的学习趋势不同，并用以近期诊断错误发生率下降为核心的 progress 信号决定类别优先级。这里的关键设计问题是：进度应看绝对错误率还是下降幅度、窗口多长、如何处理小样本类别、是否会让已经快速进步的类别持续占据预算。论文在 limitation 中明确承认，优先近期有进展的类别可能让 persistent errors 练习不足。
4. 上下文级的时效性与信息量。历史 pre-error context 生成时使用旧策略，当前策略继续采样时存在分布偏移；PACE 用 prefix policy drift 衡量这种偏移，偏好 drift 更低的上下文。同时用 less recent reuse 鼓励覆盖不同上下文，用相对任务初始上下文的 predictive entropy difference 衡量恢复该前缀后策略预测的变化。这些信号是否真的预测局部练习收益，论文通过控制实验间接支持，但其理论性质（例如熵差大究竟代表信息量、探索空间还是噪声）需要进一步核对。
5. 信用分配与更新权重。Partial rollout 的结果奖励可能稀疏且受恢复点影响，PACE 沿用 OPID 的 skill-conditioned on-policy self-distillation advantage，把 skill feedback 转成 token-level advantage，再与 outcome advantage 组合；当前类别错误发生率缩放组合，用于局部更新。这里隐含假设是 skill 反馈质量足够、token-level 优势与结果优势可加、类别错误率能代表局部学习难度。若诊断错误类型不准，错误率统计和权重会被污染。
6. 系统闭环。Full-task rollouts 不只是基线数据，还负责刷新错误统计和上下文池；PACE 用 full rollout 维持从初始状态的学习，用 partial rollout 做局部强化。这要求环境状态可恢复、诊断模型可调用、上下文元数据可存储。反例/失败模式包括：冷启动阶段池为空或类别样本少；诊断模型把非最早错误或非错误步骤标错；恢复状态不完整导致 continuation 与真实环境不一致；某些持久错误类别长期得不到预算；partial rollout 只覆盖历史失败模式，无法发现新失败模式；nominal query 节省不等于 wall-clock 节省。
7. 评价边界。论文在 ALFWorld、WebShop、Search-based QA 上评估，模型为 Qwen3-1.7B/4B，训练 200 iterations 并取 final checkpoint。跨模型规模、跨任务和更长训练的泛化需要外部验证；成本分析中的 nominal query 是插值估计，需核对是否计入诊断、环境重置和恢复开销。

Q2: 有哪些相关研究？

1. Agent RL 与全任务轨迹优化。论文以 GRPO 类 outcome-reward 方法为强基线，目标是从任务初始状态优化期望回报；GRPO 在表中作为核心 RL baseline，代表只用 outcome reward 的 full-task 训练。PACE 不替代这一目标，而是在其之上增加局部练习调度。
2. 数据选择与课程学习。Introduction 将现有训练分配方法分为不同粒度：在线 batch selection（Hong et al., 2024; Zhao et al., 2025）和预训练语料 curation（Fan et al., 2025a,b）关注数据选择；任务级课程 Prompt Curriculum Learning（PCL; Gao et al., 2026）把 prompt 选择适配到当前策略并 targeting intermediate difficulty。PACE 的差异在于把课程下移到执行级/错误类别级，并用执行反馈中的诊断错误发生率变化定义进展。
3. Partial rollouts 与局部重试。Yi et al., 2026 和 Guo et al., 2026 被论文归为 local sampling methods：从 demonstration trajectories 收集 rollouts，或从 pivotal erroneous turns 重试。PACE 继承“从 pre-error context 恢复、避免重新生成前缀”的思路，但进一步处理局部练习预算在类别和上下文之间的分配，以及历史上下文随策略演化失效的问题。这是论文声称的主要空白。
4. Skill feedback 与 on-policy self-distillation。OPID（Yang et al., 2026b）是 PACE 的直接学习信号来源：它加入 skill feedback，并使用 skill-conditioned self-distillation advantage formulation。PACE 把 OPID 的 outcome/skill 组合信号与两级调度、error-incidence weighting 结合。实验表中的 OPSD、Skill-SD、PivotRL 等也属于相关对比方法；从名称和表中分组看，它们涉及 on-policy self-distillation、skill distillation 或 pivotal 局部采样，但片段未给完整机制，不能在此展开。
5. 基准与环境。ALFWorld（Shridhar et al., 2020）是文本家务任务环境，表中按 Pick、Look、Clean、Heat、Cool、Pick2 等任务类型报告；WebShop（Yao et al., 2022）是网页购物环境，报告 Score、Succ.、Avg；Search-based QA 使用 NQ、Triv、Pop、Hotp、2Wiki、MuS、Bam 等数据集并报告 Avg。这些基准被用来检验跨任务类型和跨环境的泛化。
6. 实验基线。表中可见 Vanilla、OPSD、GRPO、GRPO+OPSD、LESS、PCL、DIEM、Skill-SD、PivotRL、OPID。PCL 对应任务级课程，LESS 对应数据选择类基线，GRPO 对应 outcome-reward RL，OPID/Skill-SD/OPSD 对应 skill/self-distillation 路线。片段没有给出每个基线的完整实现细节，阅读时应回原文核对公平性，例如是否共享 full/partial rollout 预算、诊断模型和训练轮数。

Q3: 论文如何解决这个问题？

1. 问题形式化与目标。论文把语言 agent 写成策略 πθ(a_t | h_t)，h_t 包含任务与已观察交互历史；环境有状态 s_t，且不一定完全可观测。任务 x 从分布 D 采样，完整轨迹 τ 获得奖励 R(τ)，训练目标是从任务初始状态优化 J(θ)=E[R(τ)]。在第 k 轮迭代使用策略 θ_k。PACE 不改变这个基本目标，而是改变“额外局部练习预算如何分配、从哪里恢复、以什么权重更新”。
2. 错误反馈与 pre-error context 池。外部诊断模型对每个失败的全任务 rollout 判断最早出错步骤，并从固定 taxonomy 分配一个错误类型。该错误动作之前、策略可见的上下文成为候选恢复点并进入池中。诊断失败按 error category b=(q,e) 分组，其中 q 是环境定义的任务类型，e 是诊断错误类型。据 Method 片段，池中条目还记录 token、source-policy log probabilities、restoration metadata 和 replay history，供后续调度和局部训练使用；第 k 轮的有效候选集记为 C_b,k。Full-task rollouts 的诊断结果持续刷新错误统计与池。
3. 类别级进度调度。PACE 维护类别级近期诊断错误发生率的变化，以学习进展 G 作为课程信号；优先选择近期错误发生率下降更大的类别。Method 片段给出的类别相对权重形式为 w_b,k = r_tilde_b,k / (|B_k|^{-1} Σ_{b'∈B_k} r_tilde_b',k)，即用相对分数归一化到平均约 1；所有 local group continuations 共享其类别权重，片段称没有额外 weight clipping。Full-rollout 行使用 w_u=1，valid partial-rollout 行使用类别权重。由于公式片段存在乱序和截断，r_tilde 的精确定义、是否同时包含 error incidence 缩放、以及 B_k 的筛选条件需回原文核对。
4. 上下文级选择。每个被选类别内部，PACE 用优先级 V 选择恢复起点，偏好三类信号：prefix policy drift 更低、最近复用次数更少、相对任务初始上下文的 predictive entropy difference 更大。低 drift 意味着历史前缀与当前策略的偏离较小，更接近 on-policy，训练信号更可信；低复用鼓励覆盖不同上下文，避免对同一恢复点过采样；熵差较大可能表示该前缀对当前策略的预测行为影响更大或信息量更高。最后一点是合理推断，论文片段只给出选择方向，未给完整理论解释。
5. 学习信号与局部更新。当前策略从 fresh partial rollouts 和 full-task rollouts 联合学习。Partial rollout 使用从恢复上下文继续采样的新 continuation；学习信号包括 outcome advantages 和 OPID 的 skill-conditioned on-policy self-distillation advantage，后者把 skill feedback 转成 token-level advantages。摘要称当前类别 error incidence 会缩放二者的组合，用于局部更新；Method 片段则显示类别权重 w_b,k 乘以局部组。两者可能是同一权重体系的不同表述，也可能存在额外缩放因子，需核对原文公式。
6. 训练闭环。每轮先用 preceding full-task rollout 统计选择类别和上下文，再执行 partial rollouts；同时保留 full-task rollouts 从初始状态学习。新 full-task rollout 的诊断结果刷新错误发生率、上下文池和 replay 历史。实验片段显示前 10 个 full-rollout warmup iterations 后才开始调度，并使用相邻 5 个迭代窗口计算进展；ALFWorld 和 WebShop 最多选择 6 个 progress-ranked 类别（片段在此截断，Search 的设置未完整显示）。
7. 与 OPID 的关系。PACE 不是提出全新的 outcome RL 目标，而是把 OPID 的 skill-conditioned self-distillation 学习信号嵌入一个执行级课程：类别进展决定练什么，上下文优先级决定从哪练，错误发生率与类别权重决定局部更新强度。论文贡献应理解为调度与分配机制，而不是替代 OPID 的 advantage 形式。

Q4: 论文做了哪些实验？

1. 模型与基准。论文使用 Qwen3-1.7B 和 Qwen3-4B，在 ALFWorld、WebShop、Search-based QA 三个任务族上评估。ALFWorld 按 Pick、Look、Clean、Heat、Cool、Pick2 和 Avg 报告；WebShop 报告 Score、Succ.、Avg；Search-based QA 在 NQ、Triv、Pop、Hotp、2Wiki、MuS、Bam 上报告并给出 Avg。
2. 训练协议。所有 trained methods 使用 200 training iterations 并取 final checkpoint。每个 group 采样 8 个 rollout；ALFWorld 和 WebShop 使用 32 个 group，Search 使用 128 个 group。前 10 个 full-rollout warmup iterations 之后才开始调度，调度使用相邻 5 个迭代窗口。结果片段还显示 ALFWorld 和 WebShop 每轮最多选择 6 个 progress-ranked 类别，后续文字被截断。
3. 对比方法。表中可见 Vanilla、OPSD、GRPO、GRPO+OPSD、LESS、PCL、DIEM、Skill-SD、PivotRL、OPID。PACE 与这些方法在相同训练轮数和最终 checkpoint 下比较。片段未给每个基线的完整超参和预算对齐方式，因此公平性需要回原文核对，尤其是 full/partial rollout 比例、诊断模型调用和 group 数是否一致。
4. 主结果。结论声称 PACE 在 ALFWorld、WebShop、Search-based QA 的多数聚合指标上取得最强结果。Results 片段给出：Search 相对 OPID 的提升在 1.7B 和 4B 上分别为 5.63 和 4.72 个百分点，4B Search Avg 达到 49.78%；PACE 在两个模型尺寸的 WebShop Score 上领先，并在 4B WebShop Success 上领先。片段同时指出 1.7B WebShop 上 OPID 的 success 为 57.81%，高于 PACE，具体差值因截断不可见。
5. 表格中可核对的 Qwen3-4B 基线。ALFWorld Avg：GRPO 77.55、Skill-SD 84.85、OPID 83.39；Search Avg：GRPO 41.45、Skill-SD 40.69、OPID 45.06；WebShop Score：GRPO 76.91、Skill-SD 83.30、OPID 79.16。PACE 的完整行在检索片段中被截断，因此这些数字只能说明对比背景，不能当作 PACE 的结果。
6. 控制实验与消融。Conclusion 明确说，在 ALFWorld 上的 controlled comparisons 显示两级选择（类别分配与上下文选择）一起使用效果更好，且优先近期学习进展能改善局部练习分配。片段未给具体消融数值和显著性检验，需回原文。
7. 成本分析。Results 片段称插值估计显示 PACE 比 OPID 少约 32% 的 nominal queries；Appendix E 提供计算和 task-type 分析，Appendix F 检查 error-pool composition。图 3 片段提到 full rollout success、rollout tokens 和 nominal query budget 三条对比，但具体曲线数值未完整呈现。需要注意 nominal query 不是直接 wall-clock，诊断模型调用、环境重置和上下文恢复开销是否计入需核对。
8. 评测边界。实验覆盖两个模型尺寸和三个任务族，但训练轮数固定为 200，最终 checkpoint 评估；没有在片段中看到跨训练预算、跨模型家族或更多 agent 环境的泛化实验。

Q5: 发现了什么实验现象？

1. 总体领先但并非单项全胜。结论称 PACE 在多数聚合指标最强；Results 片段却显示 1.7B WebShop 上 OPID 的 success 为 57.81%，高于 PACE，而 4B WebShop 上 PACE 在 Score 和 Success 都领先。这说明收益具有模型尺寸和指标依赖性，不能简单概括为所有单项一致提升。
2. Search-based QA 是 PACE 相对 OPID 的明显增益区。片段报告 PACE 相对 OPID 在 1.7B 和 4B 上分别提升 5.63 和 4.72 个百分点，4B Search Avg 达到 49.78%。这可能说明多数据集、稀疏结果奖励的搜索任务更受益于错误类别级局部练习；但片段未给每个子数据集的分解，不能判断增益集中在哪些任务类型。
3. 两级课程存在协同。Conclusion 明确说 ALFWorld 控制实验中，类别选择与上下文选择两个层级一起工作优于单独使用，且按近期学习进展分配优于不按进展分配。这是支持“分层课程”设计的关键消融现象；具体交互效应大小和统计显著性未在片段中呈现。
4. 成本-性能存在 nominal query 口径。Results 片段给出约 32% fewer nominal queries than OPID 的插值估计，说明 PACE 可能在达到相近成功率时减少查询预算。但 nominal query 是插值估计，且片段未说明是否计入诊断模型、环境重置和上下文恢复开销；若这些成本高，实际 wall-clock 节省会小于 nominal 数字（合理推断）。
5. 简单叠加 skill distillation 不一定增益。据 Qwen3-4B 表格片段，GRPO+OPSD 的 ALFWorld Avg 为 65.97，低于 GRPO 的 77.55；WebShop Avg 为 61.48，低于 GRPO 的 63.13；但 Search Avg 为 43.59，高于 GRPO 的 41.45。OPSD 单独在 Search Avg 为 27.30，低于 Vanilla 的 27.80。这揭示 outcome RL 与 skill/self-distillation 的组合方式高度任务相关，不能把 PACE 的收益归因于“加入 skill 信号”本身。
6. 基线排名随任务变化。片段中 Skill-SD 的 ALFWorld Avg 84.85 高于 OPID 83.39，WebShop Score 83.30 高于 OPID 79.16，但 Search Avg 40.69 低于 OPID 45.06。这种交叉排名说明不同方法在不同环境上的优势不一致，PACE 的 aggregate 领先需要结合子任务和模型尺寸解读。
7. 持久错误可能被 progress 课程低估。Limitations 明确承认，PACE 优先近期有学习进展的类别，可能让 persistent errors 得不到足够局部练习；作者提出未来可保留部分预算给持续错误，但会减少已进步类别的机会。这是一个结构性风险，片段中没有给出持久错误类别的实验分解。
8. 错误池组成与任务类型分析在附录。Results 片段提到 Appendix F examines error-pool composition，Appendix E 提供 task-type 分析；但具体结论未出现在检索片段中，无法判断错误池是否偏向某些任务类型或错误类型。
9. 训练曲线层面的现象。图 3 片段提到 full rollout success、rollout tokens 与 nominal query budget 的对比，说明作者不仅报告最终成功率，也关注训练过程中的 token 和查询预算。但曲线走势、交叉点和置信区间未在片段中完整给出，不能据此判断 PACE 在早期/晚期训练的相对优势。

Q6: 有什么可以进一步探索的点？

1. 持久错误与快速进步类别的预算平衡。Limitations 已指出，优先近期有进展的类别可能饿死 persistent errors；未来可研究保留固定比例预算、按错误严重度加权、或根据类别学习曲线自适应切换探索/巩固。需要实验验证这种保留是否会降低总体 aggregate 收益。
2. 诊断模型的鲁棒性与错误 taxonomy。PACE 依赖外部诊断模型识别最早错误步骤和错误类型；未来可探索多诊断器集成、置信度加权、自动扩展错误类型、区分根因错误与表面错误，以及诊断噪声对 progress 统计和上下文池的传播。
3. 上下文恢复的保真度与可复现性。Partial rollout 依赖 restoration metadata 和环境状态重置；未来可研究不完全可观测状态下的恢复误差、状态快照压缩、跨环境恢复协议，以及恢复失败时的回退策略。
4. 上下文选择信号的理论化。Prefix policy drift、recent reuse 和 predictive entropy difference 目前更像启发式优先级；未来可用 importance ratio、KL 约束、不确定性分解或信息增益来替代/校准，并分析这些信号与局部学习收益的因果关系。
5. Full/partial rollout 混合比例与局部更新权重。PACE 保留了 full-task rollouts，但混合比例、类别权重归一化和 error-incidence 缩放的具体形式可能影响稳定性；未来可研究自适应预算、按类别错误率动态调整局部更新强度、以及避免权重过大的 clipping/正则化。
6. 成本核算与系统效率。约 32% fewer nominal queries 是插值估计；未来需要把诊断模型调用、环境交互、状态恢复、replay 存储和 wall-clock 时间纳入统一成本模型，并报告不同硬件和并行度下的实际吞吐。
7. 跨模型、跨任务和更长训练。实验限于 Qwen3-1.7B/4B、200 iterations 和三个任务族；未来可检验更大模型、不同模型家族、更多 agent 环境、更长训练以及任务分布变化下的课程稳定性。
8. 与 off-policy 校正和经验回放的结合。历史 pre-error contexts 本质上是旧策略数据，未来可把 PACE 的 drift 信号与 importance sampling、V-trace、行为克隆正则或优先经验回放结合，研究局部更新偏差与方差之间的权衡。
9. 技能反馈质量与 token-level 信用分配。Skill-conditioned self-distillation 的收益取决于技能反馈是否准确；未来可研究技能标签噪声、多技能组合、token-level advantage 与 outcome advantage 的自适应门控，以及失败轨迹中技能归因的可解释性。
10. 安全与评估风险。错误类别调度可能放大某些失败模式的采样，若诊断或奖励有偏，课程可能强化错误行为；未来需要监控类别级失败率、上下文池分布和策略行为漂移，并设计安全回退。以上第 2 至 10 条多为基于方法结构的合理推断，论文片段未逐条讨论。

Q7: 总结一下论文的主要内容

一、问题主线。论文关注 LLM agent 强化学习的采样成本：agent 通过多步决策与环境交互完成任务，完整轨迹收集需要反复生成与环境交互；从初始状态重试时，后段探索必须重新生成前面所有前缀。Partial rollouts 从历史 pre-error contexts 恢复并采样新的 continuation，可以跳过前缀、把探索集中在已诊断失败附近，同时保留任务结果作为学习信号。但局部练习预算有限，且失败模式异质、历史上下文会随策略演化而失效，因此需要回答两个问题：哪些错误类别值得优先练，类别内从哪个历史上下文恢复。
二、方法主线。PACE 由三个部分组成。第一是错误反馈与上下文池：外部诊断模型对失败的全任务 rollout 判断最早错误步骤并分配固定 taxonomy 的错误类型；该动作前的策略可见上下文进入池中，按任务类型 q 与错误类型 e 组成类别 b=(q,e)；池条目记录 token、source-policy log probabilities、restoration metadata 和 replay history，full-task rollouts 持续刷新统计与池。第二是两级课程：类别级用近期诊断错误发生率下降衡量学习进展 G，优先进展更大的类别，并按 Method 片段给出的相对权重 w_b,k = r_tilde_b,k / (|B_k|^{-1} Σ r_tilde_b',k) 归一化，局部组共享类别权重；上下文级用优先级 V 选择恢复点，偏好 prefix policy drift 更低、最近复用更少、相对任务初始上下文 predictive entropy difference 更大的上下文。第三是学习信号：当前策略从 fresh partial 和 full-task rollouts 联合学习，使用 outcome advantages 与 OPID 的 skill-conditioned on-policy self-distillation advantage（skill-derived token-level advantages），并由当前类别 error incidence 缩放组合用于局部更新。PACE 不提出全新的 RL 目标，而是把 OPID 信号嵌入执行级课程与错误感知加权。
三、实验主线。论文在 Qwen3-1.7B 和 Qwen3-4B 上评估 ALFWorld、WebShop、Search-based QA；所有 trained methods 训练 200 iterations 并取 final checkpoint；每组 8 个 rollout，ALFWorld/WebShop 用 32 组，Search 用 128 组；前 10 个 full-rollout warmup iterations 后开始调度，使用相邻 5 个迭代窗口；ALFWorld/WebShop 最多选择 6 个 progress-ranked 类别（片段截断）。对比方法包括 Vanilla、OPSD、GRPO、GRPO+OPSD、LESS、PCL、DIEM、Skill-SD、PivotRL、OPID。结论声称 PACE 在多数聚合指标上最强；Results 片段报告 Search 相对 OPID 在 1.7B/4B 上分别提升 5.63/4.72 个百分点，4B Search Avg 达到 49.78%；PACE 在两个模型尺寸的 WebShop Score 上领先，并在 4B WebShop Success 上领先；1.7B WebShop 上 OPID 的 success 为 57.81%，高于 PACE。成本方面，插值估计显示约 32% fewer nominal queries than OPID，Appendix E 提供计算，Appendix F 检查 error-pool composition。ALFWorld 控制实验显示类别选择与上下文选择两级协同，且优先近期学习进展有效。
四、证据边界与结论。检索片段没有给出 PACE 在 Qwen3-4B 表格中的完整行、类别权重和 error-incidence 缩放的完整公式、诊断模型细节、消融数值和附录结论；因此本报告对“多数指标最强”“5.63/4.72 点”“49.78%”“32% fewer nominal queries”等采用原文片段表述，对机制解释中超出片段的部分标注合理推断。论文明确承认的局限是：优先近期有进展的类别可能让 persistent errors 练习不足，未来需在持久错误覆盖与已进步类别机会之间调整平衡。整体上，PACE 的贡献是把执行反馈中的错误诊断变成类别级和上下文级的课程信号，并与 skill-conditioned 自蒸馏及错误发生率加权结合，形成 full-task 与 partial-rollout 联合训练的闭环。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与当前画像的 agent 方向直接相关：PACE 处理 LLM agent 长时程 RL 的轨迹采样效率和失败驱动课程，核心问题是“局部练习预算如何分配”。

## 基本信息

- 作者：Hongyu Wang, Li Wang, Zhechen He, Haotian Zhou, Haoxuan Ma, Haoran Xu, Huiming Wang, Lei Lv, Feng Hong, Mengyu Zhou, Dexin Wang, Ruihui Li, Xiaoxi Jiang, Guanjun Jiang
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CL
- 日期：2026-12-14
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.23090v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了 PDF 语义检索证据（Introduction/Method/Results/Conclusion 的命中片段，chunk_count=90），并清理了启发式草稿中的公式碎片；机构信息未在元数据或片段中出现，故 institution 留空。
