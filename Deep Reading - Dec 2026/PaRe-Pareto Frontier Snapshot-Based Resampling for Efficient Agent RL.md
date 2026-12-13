---
user_id: "cheng tan"
paper_id: 23844
arxiv_id: "2612.07066"
title: "PaRe: Pareto Frontier Snapshot-Based Resampling for Efficient Agent RL"
publish_date: "2026-12-07"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.07066.pdf"
pdf_url: "https://arxiv.org/pdf/2612.07066"
abs_url: "https://arxiv.org/abs/2612.07066"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-08T00:53:52"
---
# PaRe: Pareto Frontier Snapshot-Based Resampling for Efficient Agent RL

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：agent reinforcement learning · multi-turn tool use · snapshot resampling · entropy-weighted residual

## 一句话总结

PaRe 在长时程多轮工具智能体的 RL 训练中记录工作区快照与准则级进展，用熵加权残差挑选接近模型能力边界的前沿状态，并从该快照重采样后缀，以较低 rollout 开销在 ClawGym 上取得优于 GRPO 的 Average@3 与 Best-of-3。

## 摘要

> 论文关注长时程、多轮工具使用智能体的 agent RL。此类任务需要反复推理并与外部环境交互，推理与工具执行成本高；而轨迹级策略更新把同一个 advantage 分配给轨迹内全部生成 token，忽略不同轮次在信息获取和任务推进上的差异。均匀分配 rollout 计算因此可能把资源花在低信息量的常规步骤上。PaRe 的核心是 criterion-entropy-weighted snapshot resampling：在一次完整 rollout 中记录每个 turn 的工作区快照与 K 个评价准则的进展分数，用组内准则分数的归一化经验熵对残差加权，从整个任务组的快照中选出一个 frontier snapshot；恢复该快照对应的工作区，以原前缀为上下文启动新的 agent session，只生成后续 suffix，并对新 suffix 做损失与更新；若快照不可用或所有中间准则进展分数为零，则回退到初始工作区。实验在 ClawGym 上进行，以 Qwen3-4B-Instruct-2507 和 ClawGym-Light-4B SFT checkpoint 初始化，训练 100 个优化步。PaRe-100 的 Average@3 为 0.313、Best-of-3 为 0.427，高于 GRPO-100 的 0.302/0.418 与 SFT 的 0.285/0.416；论文还报告了 rollout 成本或执行时间的下降，但可见 PDF 片段中的成本表列名和具体数字存在抽取错位，不能完整复核。

Q1: 这篇论文试图解决什么问题？

1. 任务层面的成本结构
论文要解决的主要是长时程、多轮工具智能体 RL 中 rollout 计算在时间轴上的分配问题，而非单轮推理的样本效率。这类 agent 通过 ReAct 式循环反复推理、调用工具、修改持久工作区；轨迹可写为 τ=(o1,a1,...,oT,aT)，每轮后的 workspace state 可记为 st。恢复 st 可以复用前缀副作用而不重放工具调用。随着 horizon 增长，推理 token、工具延迟、环境执行和重复前缀成为主要成本，因此“每一步都完整展开”在预算上越来越不可行。

2. 训练信号层面的粒度错配
轨迹级 RL 用最终结果构造 group-relative advantage，并把同一个 advantage 分配给轨迹内所有生成 token。GRPO 的组内归一化缓解了奖励尺度问题，但不改变这种粗粒度 credit assignment。论文的核心经验判断是：并非所有中间步骤对最终轨迹质量同等重要；靠近能力边界、仍可能改变结果的状态更有学习价值。可见片段只把这一点作为动机陈述，没有给出逐轮信息增益的直接测量，因此它是方法的设计假设，而不是已由检索证据充分验证的结论。

3. 现有计算分配方式的缺口
Tree-based rollout 方法探索结构化采样和 prefix sharing，把计算分配到中间状态；AgentCollab 则在推理时通过不同推理能力模型之间的熵加权自评进行协作。PaRe 的定位不同于这两类工作：它要在 RL 训练中识别“值得从哪个中间状态重新开始”的前沿点，并在轨迹大幅分叉之前重采样，而不是只在推理时做多模型协作，也不是对所有节点做统一树展开。

4. PaRe 试图回答的具体问题
在固定 rollout 预算下，应该从哪个中间 workspace state 继续分支？如何用一个组内可计算的信号识别 frontier state？如何把快照恢复、后缀生成和策略更新接起来，同时避免重放昂贵前缀？这些问题共同构成论文的技术路线：先完整 rollout 收集快照与准则分数，再用熵加权残差选点，最后只优化新生成 suffix。

5. 关键隐含假设
方法依赖若干强假设：每个 turn 的 K 个准则进展分数可得、可比且与最终任务质量相关；组内熵和残差能够指示学习潜力；workspace 快照可以忠实恢复，外部工具副作用可以回滚；每个任务组八条轨迹足以稳定估计准则熵；只更新 suffix 不会造成严重 credit bias；前沿选择不会把采样过度集中到高方差任务上。这些假设决定方法的适用边界；在真实工具环境中，快照/回滚和准则评分往往比论文设定更困难。

6. 评价上的难点
需要同时看 Average@3、Best-of-3、rollout token、工具调用数、wall-clock、快照存储与恢复开销。只看准确率会高估方法，只看成本会忽略性能损失；而主结果提升幅度较小，若没有置信区间和多随机种子，难以判断 0.011 的 Average@3 提升是否超出噪声。论文的可见片段也没有展示逐轮重要性分析或 frontier 选择质量的正向验证，因此“把计算转移到更有信息量的步骤”这一机制解释仍需更直接的证据。

Q2: 有哪些相关研究？

可见文本没有完整 Related Work 小节，以下依据 Abstract、Introduction 和引用线索组织；未在片段中出现的具体论文标题不补造。

1. 长时程工具智能体
论文以 ReAct 作为交互范式代表，并提到 ClawGym 与 WebArena 作为真实工具使用任务的评测环境（Yao et al., 2023; Bai et al., 2026; Zhou et al., 2024）。这一脉络关注多轮推理、文件操作、命令执行和工作区检查等长时程行为，其共同问题是 rollout 需要真实环境执行，成本和延迟远高于纯文本生成。

2. LLM 推理 RL 与 GRPO
论文引用 outcome-based optimization 和 group-relative updates（Shao et al., 2024; Yu et al., 2025），其中 GRPO 用组级奖励统计归一化 outcome advantage。这类方法擅长利用最终答案奖励，但仍是轨迹级更新；PaRe 的出发点正是把“在哪里分配 rollout 计算”叠加到这类 group-relative RL 之上。

3. Agent-specific turn-level optimization 与 tool-integrated training
论文提到 agent 特定方法探索 turn-level optimization 和工具集成训练。与只优化最终答案的 RL 相比，这条线更关注中间轮次的训练信号；PaRe 可以看作在 turn-level 方向上进一步引入“快照选择 + 后缀重采样”的计算分配机制，但可见片段没有给出这一子方向的完整文献列表。

4. Tree-based rollout、prefix sharing 与结构化采样
论文明确把 He et al., 2026、Ji et al., 2026、Zhang et al., 2026、Zou et al., 2026、Li et al., 2026 归为 tree-based rollout / prefix sharing 一类。它们通过结构化采样和前缀共享，把计算分配到中间状态；PaRe 与它们的区别在于用准则熵加权残差选出单个 frontier snapshot，并把重采样后缀直接用于 RL 更新，而不是做全树展开或仅做推理时搜索。

5. 推理时协作
AgentCollab（Gao et al., 2026）关注推理时协作，通过不同推理能力模型之间的熵加权自评来分配计算。PaRe 则把计算分配放在训练阶段：先识别模型能力边界附近的状态，再从该状态继续探索。两者都利用熵/不确定性信号，但作用对象分别是推理时模型选择与训练时 rollout 分支。

6. 相邻方向：过程监督、credit assignment 与多目标选择
从概念上看，PaRe 与 process reward、turn-level credit assignment、branching/MCTS、snapshot-based RL 以及多目标 Pareto 选择都有相邻关系；但可见片段没有展开这些文献。标题中的 Pareto frontier 在正文中没有被完整定义，摘要更常使用 criterion-entropy-weighted residual 和 frontier snapshot，因此它与标准多目标 RL 的 Pareto 非支配集之间的关系需要回原文核对。

7. 研究缺口
现有工作要么在轨迹级做 outcome RL，要么在推理时做树搜索/协作，要么做 turn-level 优化；PaRe 试图补的是“在 RL 训练中，用可计算的准则信号选择中间快照，并把后续 suffix 作为新的训练样本”这一环。其新颖性主要在于选点准则与训练调度的组合，而不是提出全新的 RL 目标函数。

Q3: 论文如何解决这个问题？

1. 总体流程
PaRe 对每个任务组先执行完整 rollout，得到多条轨迹；每条轨迹在每个 turn 记录 workspace snapshot st 和 K 个评价准则的进展分数。随后在组内比较这些中间状态，选出一个 frontier snapshot s*；恢复 s* 对应的工作区，以原前缀为上下文启动新的 agent session，只生成后续 suffix；最后只对新生成的 suffix 计算损失并更新策略。

2. 准则分数与熵加权残差
片段显示任务有 K 个评价准则。对准则 k，把组内轨迹的分数分箱，p_kb 表示分数落入 bin b 的轨迹比例，并计算 normalized empirical entropy。熵高的准则表示组内表现分散、仍有区分度，因而在残差聚合时权重更高。片段还提到中间准则分数与对应 terminal scores 一起使用，并出现 maximum weighted residual 的选择描述；但完整公式没有出现在可见文本中，残差究竟是中间分数与终端分数的差、某种拟合残差还是其他形式，需要回原文确认。

3. 前沿快照选择
PaRe 从整个任务组的候选快照中选一个 s*，而不是给每条轨迹各选一个点。这样做提高了组内可比性，但也降低了分支多样性。标题称其为 Pareto frontier snapshot，摘要称其为 frontier state near the model's capability boundary；从可见证据看，选择规则更像“最大熵加权残差”的单一标量选择，而非显式维护 Pareto 非支配集。若正文没有额外的多目标筛选步骤，Pareto 一词更可能是对“多准则能力前沿”的概念隐喻，这是阅读时需要重点核对的地方。

4. Suffix resampling 与 loss masking
恢复快照后，PaRe 不重放前缀工具调用，而是保留原前缀作为上下文，让新 session 从恢复后的 workspace 继续生成后缀。训练时只优化新生成的 suffix，并对前缀/旧轨迹部分做 loss masking。这样可以避免对已经执行过的前缀重复计算，同时把梯度集中在被选中的前沿状态之后的决策上。具体掩码边界、是否对旧 suffix token 也做掩码，以及是否使用重要性校正，在缺失的 Method 小节中无法确认。

5. 训练调度
实验采用 paired schedule：同一批八个任务上，交替执行一个 full-rollout step 和一个 snapshot-resampling step；50 对这样的步骤覆盖 400 个任务实例和 6,400 条轨迹。若选中的快照不可用，或该快照所有记录的中途准则进展分数都为零，则回退到初始 workspace。这个 fallback 保证训练不中断，但也意味着部分样本退化为普通 full rollout，实际计算节省会低于理论值。

6. 与 GRPO 的结合
PaRe 没有替换 GRPO 的 group-relative 目标，而是改变 rollout 数据的来源：新采样 suffix 的 outcome 用于构造组内相对 advantage。Full-rollout step 提供快照和准则评分，snapshot-resampling step 提供从 frontier 状态出发的后缀样本。这样可以在相同总 rollout 数量下，把更多更新集中在潜在信息量更高的轨迹段上。

7. 设计权衡
方法的主要收益来自避免重放前缀和把计算集中到 frontier；主要风险是单快照导致的样本相关性、准则分数不可靠、快照恢复不一致，以及 suffix-only 更新对前缀决策的 credit 缺失。论文的可见证据支持“能跑通并取得小幅提升”，但还不足以判断这些权衡在不同环境中的稳健性。

Q4: 论文做了哪些实验？

1. 评测环境与初始化
实验在 ClawGym 上进行，使用 Qwen3-4B-Instruct-2507，并以轻量 ClawGym-Light-4B SFT checkpoint 初始化。训练运行 100 个优化步；每步处理八个任务组，每组八条轨迹；paired schedule 交替 full-rollout 与 snapshot-resampling，50 对覆盖 400 个任务实例和 6,400 条轨迹。GRPO baseline 使用 full rollouts 训练 2 个 epoch，以达到相同的总体 rollout 数量。

2. 评测协议
在 200 个 ClawGym-Bench 任务上评测；每个 checkpoint 对每个任务做三次独立 rollout，温度 0.7；单次 rollout 超过 900 秒记奖励为零；其他基础设施失败最多重试若干次（片段在此处截断）。报告指标为 Average@3 与 Best-of-3。

3. 主结果
方法 | Average@3 | Best-of-3
ClawGym-Light-4B SFT | 0.285 | 0.416
GRPO-100 | 0.302 | 0.418
PaRe-100 | 0.313 | 0.427
PaRe 相对 GRPO 分别提升 0.011 和 0.009；相对 SFT 分别提升 0.028 和 0.011。主表支持“PaRe 在两项指标上都优于 GRPO”的方向性结论。

4. 成本实验
论文专门比较 full-rollout 与 snapshot-resampling 的成本。可见片段出现 TokEnt、PaRe Frontier、Full 等行名，以及 -16.7%、-18.8% 和“PaRe Frontier 执行时间中位下降 20.9%”等文字；但表头与行列在 PDF 抽取中明显错位，无法可靠判断每个数字对应 token 数、执行时间还是其他成本。摘要中“Relative to GRPO, PaRe reduces…”也在关键处截断。因此，主结果可以复核，成本下降的具体幅度和口径需要回原文表格确认。

5. 消融与对比
可见片段暗示存在不同前沿选择/熵信号策略的比较（例如 TokEnt 与 PaRe Frontier 之类行名），但无法从错位表格还原完整消融设计。尚不清楚论文是否分别验证了准则熵权重、残差选择、单快照 vs 多快照、loss masking、fallback 策略各自的贡献。

6. 证据缺口
提供的文本缺少 Method、Discussion 和 Conclusion；没有看到随机种子、置信区间、显著性检验、完整超参数、模型规模扩展、其他工具环境或真实生产环境实验。因而当前证据足以支持“在 ClawGym/Qwen3-4B/100 步设定下有效”，但不足以支持更广泛的 SOTA 或普适效率结论。

Q5: 发现了什么实验现象？

1. 主结果方向一致，但幅度有限
PaRe-100 在 Average@3 和 Best-of-3 上都高于 GRPO-100，说明 snapshot resampling 没有牺牲最终任务表现，反而略有提升。但绝对提升只有 0.011 和 0.009：相对 GRPO 约 3.6% 和 2.2%，相对 SFT 的 Average@3 提升约 9.8%，Best-of-3 仅约 2.6%。在没有置信区间的情况下，这更像是“有希望的正向信号”，而不是可以宣称大幅领先的证据。

2. Average@3 与 Best-of-3 的差距
Best-of-3 明显高于 Average@3（PaRe 为 0.427 vs 0.313），说明三次采样中存在不少“有一次成功但平均不稳定”的任务。PaRe 同时提升两项指标，方向上是好的；但 Average@3 提升有限，暗示它可能改善了探索命中率，却没有把这种命中率充分转化为稳定平均性能。这一解释是合理推断，需要按任务类型和失败模式分解验证。

3. 成本-质量 tradeoff 是主要看点
论文的动机是 rollout 成本，而不是单纯刷准确率。若 snapshot resampling 能在保持或略升准确率的同时减少前缀重放、工具调用或执行时间，那么它的价值主要体现在单位成本性能上。可见文字支持执行时间下降的方向，但具体百分比与口径因表格错位而不可靠；不能把 20.9% 直接当作所有设定下的平均节省。

4. 单快照选择可能带来多样性损失
PaRe 从整个任务组只选一个 snapshot，然后从该状态重采样后缀。这会让同一组内的后缀样本共享同一个前缀和工作区，样本相关性上升；如果选点偏差，整组更新都会围绕一个不一定最优的状态。片段没有报告被选快照的分布、覆盖率或与最终成功的相关性，因此“前沿选择确实选对了”仍缺少直接证据。

5. Fallback 与零进展分数的影响未被量化
当快照不可用或所有中间准则进展分数为零时，方法回退到初始 workspace。这个机制在工程上合理，但会让部分本应节省成本的样本退化为 full rollout；如果零进展分数很常见，实际加速会明显低于理论值。可见实验没有展示 fallback 触发率及其对结果的影响。

6. 小样本熵估计可能不稳定
每个任务组只有八条轨迹，却要估计 K 个准则的分数分布和归一化熵。小组条件下熵估计方差较大，可能出现某些准则因偶然分布而被高权重、或真正重要但组内表现一致的准则被低权重的情况。论文是否对熵做平滑、分箱或最小样本校正，在可见文本中无法确认。

7. Suffix-only 更新的 credit 风险
只对新 suffix 计算损失可以避免重放前缀，但也意味着前缀中导致 frontier 的决策不再直接获得梯度。若某个前缀动作既可能通向成功也可能通向失败，suffix-only 更新会把结果归因于后缀，可能低估前缀动作的贡献。片段没有显示 off-policy correction、turn-level advantage 或前缀 credit 的额外处理；这是机制层面的潜在偏差。

8. 未见明确负结果或失败案例
检索片段没有展示 PaRe 在哪些任务上退化、快照恢复失败、工具副作用不一致或选择到“伪前沿”的案例。对于这类依赖环境状态的方法，失败模式分析比平均分更重要；当前可见证据不足以判断方法在真实工具链中的鲁棒性。

Q6: 有什么可以进一步探索的点？

1. 把 Pareto 选择做实
当前可见的选择规则是最大熵加权残差的单快照选择。后续可以显式维护多准则的 Pareto 非支配集，按不同准则权衡选多个前沿点，并比较标量化选择与真正的多目标选择在稳定性、多样性和最终性能上的差异。

2. 改进 frontier 估计器
可以研究更稳健的残差定义：中间准则分数与终端分数的校准残差、学习到的 value/process model 残差、贝叶斯不确定性、ensemble disagreement 等。重点验证“被选状态是否真的具有更高学习潜力”，而不仅是熵高或分数分散。

3. 多快照与树状分支
从每组一个快照扩展到多个快照、按预算分配分支数，并与 tree-based rollout、MCTS、prefix sharing 做直接比较。需要回答：单快照的样本相关性损失有多大？多快照能否在相同工具调用预算下提升 Average@3？

4. Turn-level credit assignment 与 off-policy 修正
Suffix-only loss 可能低估前缀动作贡献。后续可以结合 turn-level advantage、process reward、GAE/λ-return、重要性采样或前缀信用重分配，检验前缀梯度与后缀梯度的最优混合比例。

5. 成本感知的训练调度
把工具延迟、token 成本、快照存储/恢复成本纳入调度，研究动态 branching budget：在便宜且高不确定性的状态多分支，在昂贵或已确定的状态少分支。可进一步做 cost-quality Pareto 曲线，而不是只报告单一配置。

6. 快照基础设施与安全
真实工具环境需要可回滚的文件系统、数据库、外部 API 副作用隔离、权限控制和幂等性保证。后续应研究快照一致性校验、副作用审计、快照去重与压缩、失败恢复，以及回滚带来的安全风险。

7. 跨环境与跨模型泛化
需要在更多 agent benchmark、更多模型规模、更多工具套件上验证；尤其要测试长尾任务、稀疏准则、工具随机性和多 agent 协作场景。当前只在 ClawGym/Qwen3-4B/100 步上验证，外推能力有限。

8. 准则设计与熵权重稳健性
研究准则数量 K、分箱方式、组大小、零进展比例对熵权重的影响；探索自动准则生成、稀疏过程奖励、准则间相关性去冗余，以及小样本熵的平滑/收缩估计。

9. 理论分析
可以分析 snapshot selection 带来的分布偏移、suffix-only 更新的偏差-方差、frontier 选择对探索多样性的影响，以及 paired schedule 下 full rollout 与 resampled suffix 的最优混合比例。

10. 评测协议
后续工作应报告多种子置信区间、计算量匹配、wall-clock、工具调用数、快照开销、失败案例分类和按任务难度的分层结果；否则小幅平均提升很难判断是否具有实际意义。

11. 跨领域迁移
snapshot resampling 的思路可迁移到科学实验智能体、代码修复、Web 导航、机器人长程任务和多阶段生成；在这些场景中，中间状态可快照性与准则可观测性不同，方法的形态也需要调整。

Q7: 总结一下论文的主要内容

一、论文定位
这篇论文的论证主线可以概括为：长时程工具智能体的 RL 成本主要不是单次前向，而是多轮工具调用和重复前缀执行；轨迹级 advantage 又把不同轮次的学习信号平均化；因此应在轨迹中间状态层面分配计算，优先从接近能力边界的前沿快照继续探索。PaRe 的具体做法是：先完整 rollout 并记录工作区快照和准则级进展；用组内准则熵加权残差选出 frontier snapshot；恢复快照，保留原前缀上下文，只重采样后缀并只对新后缀计算损失；用 full-rollout step 与 snapshot-resampling step 交替的 paired schedule 训练；与 GRPO 在相同总 rollout 量下比较。

二、问题链条
论文先指出长时程、多轮工具使用智能体的推理与工具执行成本很高；随后指出现有轨迹级 RL 把同一个 advantage 分配给轨迹内所有 token，忽略各轮在信息获取和任务推进上的差异；再指出均匀分配 rollout 计算会把资源花在常规、低信息量步骤上。与 tree-based rollout 的 prefix sharing 和 AgentCollab 的推理时协作相比，PaRe 选择在 RL 训练中识别“值得重新开始”的中间状态，并在轨迹大幅分叉前重采样。这个动机链条清晰，但“并非所有步骤同等重要”在可见文本中主要是设计假设，缺少逐轮信息增益的直接测量。

三、方法主线
PaRe 的方法可以拆成四步。第一，完整 rollout 时在每个 turn 记录 workspace snapshot 和 K 个准则的进展分数。第二，对每个准则把组内分数分箱，计算归一化经验熵，用熵给准则残差加权，并从整个任务组的快照中选出最大加权残差的 frontier snapshot。第三，恢复该快照的 workspace，以原前缀为上下文启动新 session，只生成 suffix；训练时对旧前缀做 loss masking，只优化新 suffix。第四，采用 paired schedule，在同一批任务上交替执行 full rollout 和 snapshot resampling；若快照不可用或所有中间准则进展为零，则回退到初始 workspace。方法没有替换 GRPO 的 group-relative 目标，而是改变 rollout 数据的来源，让更新集中在潜在信息量更高的轨迹段。

四、实验主线
实验在 ClawGym 上进行，以 Qwen3-4B-Instruct-2507 和 ClawGym-Light-4B SFT checkpoint 初始化，训练 100 个优化步。每步八个任务组、每组八条轨迹；50 对 full-rollout/resampling step 覆盖 400 个任务实例和 6,400 条轨迹。评测使用 200 个 ClawGym-Bench 任务，每个 checkpoint 三次独立 rollout，温度 0.7，超过 900 秒记零奖励。主结果：SFT 为 0.285/0.416，GRPO-100 为 0.302/0.418，PaRe-100 为 0.313/0.427（Average@3/Best-of-3）。PaRe 相对 GRPO 提升 0.011 和 0.009。论文还报告了 rollout 成本或执行时间的下降，但可见成本表存在抽取错位，具体数值与口径无法完整复核。

五、结果解释与证据强度
主结果支持 PaRe 在两项指标上都优于 GRPO，且没有出现“省成本但掉点”的明显迹象。但提升幅度较小，缺少置信区间和多随机种子；Best-of-3 与 Average@3 之间仍有明显差距，说明探索命中率与稳定平均性能之间还有张力。成本方面，可见片段出现 -16.7%、-18.8% 和“中位执行时间下降 20.9%”等文字，但表头错位，不能把这些数字直接当作 PaRe 的平均节省。消融方面，片段暗示存在 TokEnt、PaRe Frontier 等比较，但无法还原完整实验设计。

六、贡献、边界与阅读判断
论文的主要贡献是把长时程 agent RL 的 rollout 计算分配问题形式化为中间快照选择问题，提出准则熵加权残差选点、快照恢复后缀重采样和 paired training schedule，并在 ClawGym 上给出正向但幅度有限的实证。边界也很明显：依赖准则分数和可恢复快照；每组只选一个快照可能降低多样性；suffix-only 更新可能带来 credit bias；只在单一环境、单一模型规模和 100 步训练上验证；成本收益的具体口径不清。标题中的 Pareto frontier 与正文可见的单一加权残差选择之间的关系，是需要重点核对的概念点。若读者关注 agent RL 的效率与训练调度，这篇论文的问题设定和 paired schedule 值得细读；若读者寻找大幅 SOTA 或强泛化证据，当前可见材料还不够。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与你的 agent 方向直接重合：论文讨论长时程多轮工具智能体的 RL 训练效率、rollout 计算分配和 GRPO 改进，属于 agent RL 的基础设施型工作。

## 基本信息

- 作者：Xi Chen, Shuai Yang, Renxi Liu, Chen Tang, Zhaomou Song, Xian Wang, Xing Li, Xiaoguang Li, Weizhe Lin, Yaoyuan Wang
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.AI
- 日期：2026-12-07
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.07066`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 PDF 语义检索命中的 Abstract、Introduction 与 Results 片段，并按 field_evidence_map 分配证据；由于 Method/Conclusion 缺失、摘要与表格存在明显断行串行，涉及公式、Pareto 选择和成本数字的判断已标注为待核。
