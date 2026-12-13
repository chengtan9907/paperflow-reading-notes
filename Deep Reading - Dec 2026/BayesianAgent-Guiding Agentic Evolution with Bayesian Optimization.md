---
user_id: "cheng tan"
paper_id: 24487
arxiv_id: "2612.12718v1"
title: "BayesianAgent: Guiding Agentic Evolution with Bayesian Optimization"
publish_date: "2026-12-08"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.12718v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.12718v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-14T00:16:29"
---
# BayesianAgent: Guiding Agentic Evolution with Bayesian Optimization

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：bayesian optimization · agentic evolution · gaussian process · thompson sampling

## 一句话总结

BayesianAgent 把智能体演化中的“下一步扩展哪个候选”建模为对扩展增益的贝叶斯优化问题：用共享高斯过程从稀疏实验反馈中预测增益及其不确定性，再用联合 Thompson 采样在有限预算下选择父代与操作，并在 AlphaEvolve 与 MLE-bench Lite 上取得更优的平均排名、金牌率和奖牌率。

## 摘要

> Agents that iteratively improve executable solutions must allocate a limited experimental budget across a growing set of candidates. Most existing systems use rule-based selection informed by observed performance and experimental history. However, these rules do not explicitly learn to predict the gain from the next expansion and quantify uncertainty in that prediction. We introduce BayesianAgent, a Bayesian optimization approach that learns where to invest further experiments from completed outcomes. Its central intuition is that an experiment can inform the improvement potential of related candidates, including those with little direct evidence. A Gaussian process learns expansion gains and their uncertainty, sharing evidence across candidates. Joint Thompson sampling then selects the next candidate to expand, balancing promising refinements with opportunities whose value remains uncertain. We compare all methods under matched experimental budgets. Across 15 AlphaEvolve mathematical optimization tasks and 22 MLE-bench Lite tasks, we evaluate BayesianAgent against the MLEvolve baseline. It achieves the best AlphaEvolve average rank (1.96) over three seeds and the highest mean gold and medal rates on MLE-bench Lite (43.94% and 69.70%) among evaluated methods. On AlphaEvolve's fixed decision menus, it achieves a normalized policy value of 61.19%, compared with 53.22% for greedy parent selection. These results support learning from experimental outcomes to guide subsequent allocation in agentic evolution.

Q1: 这篇论文试图解决什么问题？

1. 问题场景：LLM 智能体通过反复生成、执行、评分和修改代码来发现更好的算法或机器学习流程。AlphaEvolve、MLEvolve 这类系统维护一个不断增长的候选解图：节点是已评估方案，边是派生关系；每次“扩展”从某个父代出发，生成一个修改后的子代并执行评估，消耗预算。预算有限时，核心决策不是“如何生成”，而是“把下一次实验花在哪个父代/哪个提议操作上”。这个选择决定后续搜索轨迹。

2. 现有方法的缺口：规则式分配通常看父代当前分数、历史成功率、UCT 访问计数或精英偏好。它们能利用已观测性能，但没有显式学习“该父代下一次扩展的期望增益”，也没有把增益预测的不确定性纳入选择。结果是：高分父代可能已经饱和，继续扩展收益很小；低分父代可能因为某次关键修改产生更大跳跃。只按当前分数贪心会低估后者，只按不确定性与访问次数探索又可能浪费预算。

3. 稀疏反馈与冷启动：每个实验只揭示一个被选扩展的结果，绝大多数候选没有直接扩展历史；新生成的候选尤其如此。若对每个候选独立估计增益，样本效率很低。论文的关键假设是：共享祖先、相似修改历史或相似语义潜力的候选，其扩展增益具有相关性，因此可以把已完成的实验作为相关候选的证据。这也带来模型设定问题：相关性由什么特征刻画、核函数是否合适、跨任务分数是否可比。

4. 形式化视角：在时刻 t 有解图 G_t=(V_t,E_t)，评分函数 s(·) 越高越好（最小化任务取负），可选父代集合 P_t 中每个父代带一个提议操作。选择某个扩展后得到子代并观测其分数。目标是有限预算下最大化最终/过程中最优解的质量。片段没有给出显式 regret 或最优预算分配目标，因此这里是从方法描述反推的目标，严格形式需回原文确认。

5. 隐含假设与边界：GP 平滑性、增益可归一化、父代分数与增益可组合、LLM 潜力评分有信息量、实验间相对平稳。若奖励噪声异方差、候选分布随搜索非平稳变化、或 LLM 评分与真实增益脱钩，共享证据可能产生负迁移。论文在结论中明确把不确定性校准、模型失败和长期结果列为未来工作，说明这些边界尚未被充分回答。

Q2: 有哪些相关研究？

1. LLM 驱动的演化式算法发现：论文把 AlphaEvolve（Novikov et al., 2025）和 MLEvolve（Du et al., 2026）作为直接背景。这类系统维护候选解、执行评估，并用结果指导后续修改；每次扩展生成并评估一个子代，消耗本可分配给其他候选的资源。与只关注“生成器能力”的工作不同，本文把瓶颈定位在“预算分配策略”。

2. 演化搜索中的父代选择策略：现有系统多用规则式选择，包括基于观测性能与实验历史的启发式、MLEvolve 的渐进 Monte Carlo 图搜索（MCGS，结合 UCT 遍历与对精英解的递增偏好）、按父代指标贪心选择（Greedy），以及只按 LLM 记录的剩余改进潜力评分选择（Agent-rating-only）。论文的对比正是要说明：这些规则没有显式学习扩展增益，也没有量化增益预测的不确定性。

3. 贝叶斯优化与高斯过程：方法借用经典 BO 的工具——高斯过程代理模型、Matérn-3/2 相似度、后验均值/协方差与 Thompson 采样。但本文的“臂”不是低维超参数，而是图上的结构化扩展动作；候选集合持续增长，反馈稀疏，且动作之间通过祖先、修改历史和语义评估相关。这使它与标准 GP-BO 的独立同分布臂假设明显不同。

4. LLM 作为潜力评估器：论文把 LLM 对“剩余改进潜力”的评分作为特征之一：低/中/高分别编码为 -1/0/1，缺失评估记为 0。Agent-rating-only 基线则直接按该评分选父代。相关研究线索包括 LLM-as-judge、智能体自评估和语义先验注入，但本文关心的是把它作为贝叶斯代理的一个有噪特征，而非最终决策规则。

5. 基准与评测：AlphaEvolve 的 15 个数学优化任务覆盖几何装填、加性组合、自相关不等式、距离比与重叠问题；MLE-bench Lite 是 MLE-bench 的低复杂度切分，含 22 个图像、文本、音频和表格预测竞赛；附录 G 还报告 AutoLab 补充实验。评测使用官方 held-out 分数、金牌/奖牌率、平均排名、归一化策略价值和 incumbent-improvement AUC 等指标。

6. 证据缺口：提供的片段没有完整 Related Work 章节，因此以上是按 Introduction、Method 与 Results 中出现的引用关系归纳的。若需精确说明本文与 FunSearch 类工作、传统 BO、或 LLM 自评估文献的差异，应回原文 Related Work 与引用列表核对。

Q3: 论文如何解决这个问题？

1. 定位：BayesianAgent 是一个“分配层”，不替代候选生成器或执行评估器。它接入 MLEvolve 框架，在每一轮从可选父代/提议操作中选择一个扩展；生成与评估仍由原有智能体完成。这样可以把贡献集中在“实验预算如何分配”上。

2. 状态与动作：在时刻 t，解图为 G_t=(V_t,E_t)，节点是已评估解，边记录派生关系；评分函数 s(·) 越高越好，最小化任务取负。可选集合 P_t 中的每个父代带一个提议操作，选择某个扩展后生成子代、执行并观测分数。

3. 学习目标：不是直接预测子代绝对分数，而是学习“扩展增益”。方法片段提到后验覆盖候选的期望归一化增益 f(x_t(p))，并把它与父代已测分数结合，形成对子代质量的联合后验。这样既能利用父代当前质量，又能利用“再改一步能提升多少”的历史规律；归一化则有助于跨候选/跨任务共享证据。具体归一化公式需回 Section 3.1 核对。

4. 特征设计：从方法片段可归纳出至少几类特征——父代当前性能、该父代相对其自身父代的增益、同一父代-操作对的历史平均扩展增益、尝试次数；结果部分还明确消融了 root covariance 与 LLM potential assessments，说明特征/核中还包含祖先或共享根信息，以及 LLM 对剩余改进潜力的序数评分。尝试次数刻画重复扩展的边际收益递减；历史平均增益刻画特定父代-操作对的生产率；祖先/根协方差刻画共享初始解带来的相关性。

5. 高斯过程代理：使用 Matérn-3/2 相似度构建 GP，对已完成实验的扩展增益做后验推断。GP 的均值给出预测增益，协方差给出不确定性，并通过核函数把一次实验的证据传播到相似候选。对没有直接扩展历史的新候选，这是缓解冷启动的关键机制。

6. 联合后验与联合 Thompson 采样：方法先得到候选期望归一化增益的联合高斯后验（均值向量与协方差矩阵），再结合父代分数形成对期望子代质量的判断。选择时使用联合 Thompson 采样：从联合后验中抽取一组相互关联的候选价值，再选当前采样下最好的扩展。相比独立采样或贪心，联合采样能尊重候选间的相关性，并在“高均值”与“高不确定性”之间做权衡。

7. 反馈闭环：执行被选扩展，得到子代分数，把新节点/边写入解图，更新 GP 后验，再进入下一轮。整个过程是顺序决策：每次实验既改进当前最优解，也为后续候选的增益预测提供信息。

8. 设计权衡：GP 提供显式不确定性和样本共享，但代价是模型假设与计算开销；LLM 评分提供语义先验，但可能偏差或校准不良；root covariance 能共享祖先证据，但也可能把不相关候选错误地绑在一起。论文通过消融 root covariance、LLM 评估和 posterior sampling 来检查这些组件的角色，但当前片段未给出消融的具体数值趋势，需查结果表。

Q4: 论文做了哪些实验？

1. 基准与预算：论文在 15 个 AlphaEvolve 数学优化任务和 22 个 MLE-bench Lite 竞赛上评估，所有方法在匹配的实验预算下比较。AlphaEvolve 任务覆盖几何装填、加性组合、自相关不等式、距离比与重叠问题，每个任务提供可执行验证器和任务特定目标；MLE-bench Lite 覆盖图像、文本、音频与表格预测，使用官方 held-out 分数与金牌/奖牌判定。具体预算数值未在当前片段中给出，需查 Section 4.1 与附录 B。

2. 对比方法：Ours 为 BayesianAgent；MLEvolve 使用其原始渐进 Monte Carlo 图搜索（MCGS）策略，结合 UCT 遍历与对精英解的递增偏好；Greedy 按父代已观测任务效用选择最佳父代；Agent-rating-only 按 LLM 记录的剩余改进潜力评分选择父代。所有方法都在 MLEvolve 框架内运行，以尽量把差异归因于分配策略。

3. 指标：AlphaEvolve 报告任务级结果与平均排名（越低越好）；MLE-bench Lite 报告三个种子的官方 held-out 分数均值、金牌率与奖牌率；此外还有 AlphaEvolve 固定决策菜单上的归一化策略价值，以及离线重放中的 incumbent-improvement AUC。表 1 与表 2 分别给出两个基准的完整任务级结果，表 2 为三个种子的 MLE-bench Lite 结果，括号中为样本标准差（片段截断为 sample standard...）。

4. 主要结果：AlphaEvolve 上 BayesianAgent 取得最佳平均排名 1.96；片段同时显示另外三种策略的平均排名为 2.33、2.66、3.06，但未显示它们与名称的逐列对应关系。MLE-bench Lite 上 BayesianAgent 取得最高的平均金牌率 43.94% 与奖牌率 69.70%。在 AlphaEvolve 固定决策菜单上，归一化策略价值为 61.19%，高于 Greedy 父代选择的 53.22%，约高 8 个百分点；离线重放中也在 incumbent-improvement AUC 上优于 Greedy。

5. 消融与补充：论文明确检查 root covariance、LLM potential assessments 与 posterior sampling 的作用；附录 G 报告 AutoLab 补充实验的设置与结果。当前片段没有给出这些消融的具体数值或趋势，因此不能编造“去掉某组件下降多少”的结论，只能确认作者把它们作为关键设计变量进行了实验。

6. 评估设计：除完整智能体运行外，论文还用 AlphaEvolve 的离线重放与固定决策菜单评估分配策略。这种设计的价值在于把“生成器能力”与“分配策略”分离，用固定候选集/日志决策比较策略价值；但它也可能受离线数据分布与闭环分布偏移影响，不能完全替代在线端到端评估。

7. 证据缺口：片段只展示了部分表格行，未给出全部 baseline 数值、显著性检验、预算规模和计算资源。尤其需要核对：三个种子是否足以稳定估计金牌率/奖牌率；匹配“实验预算”是否也匹配 wall-clock、token 成本与 GP 开销；以及 AlphaEvolve 平均排名与 MLE-bench 金牌率是否由同一批超参数取得。

Q5: 发现了什么实验现象？

1. 平均排名优势是“跨任务一致性”而非“每个任务都碾压”。BayesianAgent 的 AlphaEvolve 平均排名为 1.96，接近第 2 名，说明它在 15 个任务上整体靠前，但并非每个任务都第一；另外三种策略的平均排名为 2.33、2.66、3.06。排名指标把所有任务等权，因而对少数任务的大幅领先或落后不完全敏感，需结合任务级分数看。

2. 金牌率与奖牌率揭示“仍有明显失败面”。MLE-bench Lite 上平均金牌率 43.94%、奖牌率 69.70%，是 evaluated methods 中最高的；但按 22 个任务粗算，约三成任务未达到奖牌线。这说明分配策略的改进并没有消除失败案例，尤其在低复杂度切分上仍有相当比例任务无法稳定获得奖牌。

3. 固定决策菜单上的策略价值差距较大。61.19% 对 53.22% 的归一化策略价值，约 8 个百分点，说明在相同候选菜单下，BayesianAgent 的选择策略比贪心父代选择更接近理想决策。这是比最终奖牌率更“干净”的分配策略证据，因为它减少了生成器随机性与长程闭环的影响；但它仍是离线/固定菜单设定，外推到在线搜索需谨慎。

4. 任务间异质性可能很大。片段中 Minimum overlap 一行四组均值约 0.3816–0.3829，括号内标准差约 0.0007–0.0020；至少在该行，差异很小且与噪声同量级。这提示平均排名优势可能来自多任务上“少犯错、较稳定”，而不是每个指标都大幅领先。论文的完整表 1/表 2 应重点看哪些任务贡献了主要排名收益、哪些任务出现回退。

5. 单独使用 LLM 潜力评分不够。论文把 Agent-rating-only 设为独立基线，按 LLM 记录的剩余改进潜力选父代。这个基线的存在说明作者要排除“只要 LLM 说谁有潜力就选谁”的解释；但当前片段没有给出该基线的逐项数值，无法判断差距有多大。合理推断是：LLM 评分有信息量，但需要与实测增益、父代分数和不确定性结合。

6. 消融的机制方向可预期但数值未知。论文明确消融 root covariance、LLM potential assessments 与 posterior sampling：去掉 root covariance 可能削弱共享祖先带来的冷启动共享；去掉 LLM 评分可能失去语义先验；把联合 Thompson 采样换成更贪心的规则可能减少对不确定候选的探索。这些是机制层面的合理推断，不是当前片段已报告的实验数值；具体下降幅度与交互效应需回原文消融表。

7. 指标之间存在张力。平均排名奖励“相对名次”，金牌/奖牌率是阈值型离散指标，归一化策略价值是离线决策指标，incumbent-improvement AUC 关注改进速度而非最终分数。论文同时报告这些指标，说明作者试图交叉验证；但也意味着不能用一个指标概括全部优势。尤其金牌率受阈值与种子方差影响，三个种子的均值可能仍不稳定。

8. 负结果与失败模式尚未充分展开。片段没有给出 BayesianAgent 在哪些任务上失败、失败原因是模型预测错误还是生成器本身无法产生好子代、以及 GP 不确定性是否校准。结论明确把“不确定性校准、模型失败和长期结果”列为未来工作，说明这些现象在论文中尚未被系统回答。

Q6: 有什么可以进一步探索的点？

1. 不确定性校准与失败检测（论文明确）：当前 GP 给出后验方差，但方差是否反映真实误差、何时会过度自信/过度保守，尚未系统评估。可探索：校准曲线、负对数似然、conformal prediction、对高不确定性扩展的主动验证，以及把“模型失败”作为显式信号反馈给分配策略。

2. 长期结果与闭环效应（论文明确）：离线重放与固定菜单只能评估单步/短程策略价值，长期演化会改变候选分布，形成分布偏移。可探索：更多轮次的在线实验、长程 incumbent 轨迹、策略价值随预算的 scaling trend，以及短期增益与最终最优解之间的相关性。

3. 代理模型扩展：标准 GP 在大候选集上推断成本高，且假设同方差/平稳性。可探索：异方差 GP、深度核、图神经网络核、稀疏/变分 GP、增量更新、层次贝叶斯模型；把候选的代码结构、执行轨迹、失败日志纳入核或特征，而不仅是父代分数、历史增益、尝试次数和 LLM 评分。

4. 批量、异步与多保真分配：真实智能体实验可能并行、异步完成，且不同评估成本不同。可探索：batch Thompson sampling、异步 GP 更新、多保真评估（低成本代理验证器到高成本官方评估）、预算感知的 acquisition，以及在“实验预算”之外显式建模 wall-clock、token 与 GP 计算开销。

5. 多目标与约束：当前目标主要是任务分数/奖牌，但实际算法发现还要考虑运行时间、内存、代码复杂度、可维护性与安全性。可探索：多目标贝叶斯优化、约束 BO、风险敏感选择、把“失败概率”或“验证器不通过”作为约束；以及在不同任务间分配总预算的元层策略。

6. 理论分析：论文的方法把 GP 后验与 Thompson 采样用于图结构化的扩展动作，但片段没有给出 regret 或样本复杂度保证。可探索：在候选相关、反馈稀疏、动作非独立同分布的条件下建立 regret 界；分析 root covariance 误设、LLM 评分偏差、归一化误差对探索的影响；给出冷启动共享的充分条件。

7. 评估协议与统计功效：三个种子、阈值型金牌率、任务级排名都可能受方差影响。可探索：更多种子、置信区间与显著性检验、分层 bootstrap、预注册指标、在线 A/B 测试；区分“分配策略更好”与“生成器采样更幸运”；报告失败任务与负结果。

8. LLM 评估的主动获取与去偏：LLM potential assessment 是一个廉价但可能有偏的先验。可探索：主动选择哪些候选让 LLM 评估、校准低/中/高评分、用多模型集成降偏、把评估不确定性作为特征、避免自评估循环；以及研究 LLM 评分与真实扩展增益之间的相关性是否随任务/模型变化。

9. 跨任务迁移与元学习：当前方法在每个任务内学习扩展增益。可探索：跨任务共享 GP 先验、元学习核/特征、把 AlphaEvolve 数学任务学到的分配策略迁移到 MLE-bench、AutoLab 或科学发现任务；研究负迁移与任务相似度度量。

10. 安全与奖励黑客：智能体演化可能利用验证器漏洞或过拟合公开榜单。可探索：对验证器进行对抗审计、引入留出验证器、惩罚可疑的代码行为、把安全性/可解释性纳入分配目标；以及研究 BayesianAgent 在对抗性反馈下的鲁棒性。

Q7: 总结一下论文的主要内容

一、论文定位
BayesianAgent 是一篇面向“智能体演化”的分配策略论文。它不提出新的代码生成器或新的执行器，而是研究：在候选解不断增长、实验预算有限的情况下，如何决定下一步扩展哪个父代/哪个操作。作者把该问题放在 AlphaEvolve、MLEvolve 这类“生成—评估—修改”的闭环中，主张把父代选择从规则式启发式提升为可学习的贝叶斯决策。

二、问题与动机
每次扩展都会生成并评估一个子代，消耗本可分配给其他候选的资源。现有系统多按父代当前分数、历史成功率、UCT 访问计数或精英偏好选择；这些规则利用了已观测性能，但没有显式预测“下一次扩展的增益”，也没有量化预测不确定性。作者给出一个关键直觉：高分父代可能已经饱和，低分父代反而可能通过一次关键修改产生更大提升；同时，新候选往往没有直接扩展历史，但与其共享祖先或相似修改历史的候选可以提供证据。因此，问题被表述为：从稀疏、不断增长的实验反馈中学习扩展增益，并把增益预测与父代性能结合，指导下一次实验分配。

三、方法主线
方法把解空间表示为图 G_t=(V_t,E_t)，节点是已评估解，边是派生关系；评分函数 s(·) 越高越好，最小化任务取负。每个可选父代带一个提议操作，选择一个扩展后生成子代并评估。BayesianAgent 用高斯过程对扩展增益建模：特征包括父代当前性能、该父代相对其自身父代的增益、同一父代-操作对的历史平均扩展增益、尝试次数，以及祖先/root 相关信息与 LLM 对剩余改进潜力的序数评分（低/中/高编码为 -1/0/1，缺失记 0）。GP 使用 Matérn-3/2 相似度，输出候选期望归一化增益的联合后验均值与协方差，从而把一次实验的证据传播到相关候选。随后，方法把预测增益与父代分数结合，形成对期望子代质量的联合后验，并用联合 Thompson 采样选择下一个扩展：既偏向高均值候选，也探索高不确定性候选，同时尊重候选间的相关性。执行后，新子代与分数写回图，更新 GP，进入下一轮。

四、实验主线
论文在匹配实验预算下比较 BayesianAgent 与三种分配基线：MLEvolve 原始 MCGS（UCT 遍历加精英偏好）、Greedy 父代指标贪心、Agent-rating-only（按 LLM 潜力评分选父代）。基准包括 15 个 AlphaEvolve 数学优化任务（几何装填、加性组合、自相关不等式、距离比与重叠问题等，均有可执行验证器）与 22 个 MLE-bench Lite 竞赛（图像、文本、音频、表格预测，使用官方 held-out 分数与金牌/奖牌判定）。每个设置跑三个种子；表 1/表 2 给出完整任务级结果，表 2 为三个种子的 MLE-bench Lite 均值与样本标准差。论文还报告 AlphaEvolve 固定决策菜单上的归一化策略价值与离线重放中的 incumbent-improvement AUC，并消融 root covariance、LLM potential assessments 与 posterior sampling；附录 G 补充 AutoLab 实验。

五、关键发现
AlphaEvolve 上 BayesianAgent 取得最佳平均排名 1.96，另外三种策略的平均排名为 2.33、2.66、3.06；MLE-bench Lite 上取得最高的平均金牌率 43.94% 与奖牌率 69.70%。在固定决策菜单上，归一化策略价值为 61.19%，高于 Greedy 的 53.22%，约高 8 个百分点；离线重放中 incumbent-improvement AUC 也优于 Greedy。这些结果支持“从已完成实验中学习扩展增益”能改善分配。但结果并非全面碾压：平均排名接近 2 意味着部分任务仍被其他策略击败；金牌率不足一半、奖牌率约七成，说明约三成任务未达奖牌线；片段中某些任务指标（如 Minimum overlap 行）四组差异很小，提示优势可能更多来自多任务稳定性而非单任务大幅领先。

六、局限与边界
论文的结论受限于三个种子、两个主要基准和离线/固定菜单评估。GP 的平滑性、增益可归一化、父代分数与增益可组合、LLM 评分有信息量等假设，在非平稳、异方差或语义评分失真的场景下可能失效；标准 GP 的扩展性也会随候选图增长而成为瓶颈。匹配“实验预算”不一定匹配 wall-clock、token 成本与 GP 开销；离线重放可能受分布偏移影响；片段没有给出 regret/样本复杂度保证。作者在结论中明确把不确定性校准、模型失败与长期结果列为未来工作，说明这些边界尚未被充分回答。

七、阅读建议
若关注智能体搜索/演化，重点读 Section 3.1 的 GP 特征与核、联合后验如何结合父代分数、联合 Thompson 采样的精确形式；若关注实验严谨性，重点核对预算定义、三个种子的方差、baseline 调参、离线菜单构造与消融表；若关注落地，重点看失败任务、LLM 评分成本与 GP 开销，以及该方法在科学发现或实际工程任务上的可迁移性。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与“agent”方向直接相关：论文研究智能体演化中的预算分配与父代选择，属于智能体搜索/自我改进闭环中的核心决策问题，而不是外围应用。

## 基本信息

- 作者：Xixian Liu, Jianan Zhao, Ya Shi Zhang, Zhiyu Wang, Wenhao Huang, Hongyu Guo, Jian Tang
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.LG
- 日期：2026-12-08
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.12718v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 PDF 语义检索命中的 Introduction、Method、Results 与 Conclusion 片段，并修正了 heuristic_draft 中明显的断句与字段错位；未在片段中出现的具体数值、消融趋势和机构信息均按证据缺口处理，未作编造。
