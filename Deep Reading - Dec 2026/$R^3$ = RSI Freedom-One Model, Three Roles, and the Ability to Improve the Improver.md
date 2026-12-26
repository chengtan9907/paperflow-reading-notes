---
user_id: "cheng tan"
paper_id: 25923
arxiv_id: "2612.35479v2"
title: "$R^3$ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver"
publish_date: "2026-12-21"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.35479v2.pdf"
pdf_url: "https://arxiv.org/pdf/2612.35479v2"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-26T14:47:33"
---
# $R^3$ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：recursive self-improvement · weight-space programming · self-editing · weight editing

## 一句话总结

论文提出 R^3 框架，让同一模型依次扮演求解者、求解者改进者和改进者改进者，通过权重空间自我编辑和修复分数选择，把“改进模型的能力”变成显式进化目标，并在控制策略、数学和 27B 同模型闭环中检验递归自我改进。

## 摘要

> The Darwin Gödel Machine lets agents rewrite their own code. HyperAgents lets them rewrite how they improve themselves. Weight-space programming lets language models rewrite neural network weights. Can a model rewrite its own weights to become better at rewriting weights? We introduce $R^3$, a framework for recursive self-improvement (RSI) in which one model plays three nested roles -- it solves a task, improves the solver, and improves the improver. $R^3$ turns weight-space programming on itself, making the ability to improve models an explicit target of evolution. The editor that best repairs the solver rewrites its own weights to produce the next generation. We instantiate all three roles with Qwen3.8-27B. Over three generations, mean repair scores on MATH-Hard and BBH rise by 56.8% on the selection panel and by 8.3% with fresh sampling seeds, while the editor's own thinking-mode accuracy changes by at most 0.5 percentage points. An editor evolved solely on small control networks transfers to an unseen control environment and, more surprisingly, to mathematics. Its edit raises a 9B solver's accuracy on 490 held-out math problems by 2.24 percentage points, compared with 0.82 for a math specialist that scores higher when solving them directly. Given identical 27B weights to edit, a math-evolved model also produces a better editor than its ancestor does in a one-step test on the math development panel. These results point toward RSI freedom -- the possibility of turning any reliably scored task into an environment for recursive self-improvement. The task defines what counts as progress. The model evolves the ability to keep making it.

Q1: 这篇论文试图解决什么问题？

1）论文要解决的不是“能否做一次权重编辑”，而是“编辑器能否通过改写自己的权重，变成更好的编辑器”，并让编辑后的 checkpoint 接管下一代。这把 RSI 从代码、提示或 agent 工作流推进到权重空间，形成自指闭环。2）这里有三个关键子问题：第一是信用分配——候选编辑器的质量不能只看它自己直接解题的准确率，而要看它修复目标 solver 的因果效果；第二是角色耦合——当编辑器与 solver 是同一模型时，直接任务能力 L0 与编辑能力 L1 可能纠缠甚至排序反转；第三是稳定性——直接改权重可能破坏原有能力，需要约束编辑幅度并保留可评估性。3）论文用 repair score 将编辑器的改进效果变成可比较信号：候选编辑器修复故障 controller，分数奖励恢复失败与保留成功，惩罚丢失成功、编辑过大和额外试验次数；均值决定谁写下一代。这个设计把外层元目标与内层任务目标对齐，并用父代自己的失败记录构造元层输入。4）论文进一步提出 RSI freedom：只要一个任务有可靠 scorer，就可把它变成递归自我改进环境，任务本身定义什么算进步。原文使用“point toward”一类表述，这是愿景性论点而非形式化定理；它依赖 scorer 可靠、编辑效果可测、改进可累积等强假设。5）最需要警惕的前提是评估与选择偏差：选择面板上的大幅提升可能部分来自面板过拟合；摘要同时报告 fresh sampling seeds 的增益，56.8% 与 8.3% 的差距提示不能把选择面板结果直接当作普遍递归改进能力。6）实验范围也限制了结论：控制 MLP 四代、数学 2B 四代、同模型 27B 三代；任务域为控制策略、MATH-Hard、BBH 与 DAPO-Math，尚未证明跨任意任务的 RSI freedom。阅读时应把“少量任务上出现可复核的 L1 增益”和“已经证明普遍 RSI”严格分开。

Q2: 有哪些相关研究？

1）权重编辑：MEND 将单个修正样本的梯度转换为局部权重更新 [18]；ROME 对 feed-forward 层做 rank-one 修改以替换事实关联 [17]；IWIBench 测试编辑器能否改变较小语言模型的行为并保留其他能力 [25]；WeightBench 构造 faulty control policies，并在运行修复后的 policy 上评估编辑器 [16]。这一线多为外部编辑器对另一个模型的一次性编辑；本文把编辑器本身纳入递归演化，并用 WeightBench 的控制任务比较 successive editors 对同一批故障策略的修复。2）改进另一个模型（AI for AI）：知识蒸馏用 teacher 或 ensemble 的概率作为学生目标 [10]；Orca 用 GPT-4 的解释训练 13B 模型，并让 ChatGPT 作中间教师 [19]；Andrychowicz 等训练 LSTM 为另一网络计算参数更新 [1]；AI4AI-Bench 给 agent 一个训练仓库，重跑其提交算法并评分最终模型 [3]。这些工作说明“一个模型改进另一个模型”可行，但内外循环通常分离；本文的递归点在于编辑器改自己权重后由编辑后 checkpoint 接管。3）递归自我改进：Darwin Gödel Machine 让 agent 改写自己的代码；HyperAgents 进一步让 agent 改写“如何改进自己”；引言片段还提到代码编辑系统在如何评估 proposed change 上存在差异。Self-WSP 比较 frozen editor 与 evolving editor，并报告在打乱可编辑张量列表时平均 GSM8K 增益相似 [14]；这个结果提示权重空间自改进未必自动产生结构化编辑能力，也支撑本文把 L0 直接任务准确率与 L1 编辑能力分开评估。4）与本文最直接的区别：本文不满足于代码或提示层面的 RSI，而是让编辑器在权重空间改写自己；同时把“修复另一个网络的效果”作为选择信号，而不是把编辑器自身的解题准确率当作唯一指标。

Q3: 论文如何解决这个问题？

1）总体结构：R^3 把一次自我改进拆成三层嵌套。L0 是 solver 在具体任务上执行；L1 是 editor 读取任务目标、故障证据和可访问的激活，向 solver 提交权重补丁；L2 是 meta-editor 评估候选 editor 的 L1 修复效果，并改写 editor 自身权重，产生下一代。论文用同一 base model 的多个副本实现三个角色，因此“one model, three roles”不是三个独立模型。2）内层修复接口：对任务 i，给定目标 g_i 和证据 e_i（每个 fault 一条 trajectory）。编辑器 E（权重 θ）可以检查激活、运行 n_i(θ) 次 simulator trials，然后提交 sparse patch δ_i(θ)；将补丁施加到原始 controller 后计算 repair score R_i。图 2 说明分数奖励“恢复失败”与“保留原有成功”，惩罚“丢失成功”、更大的编辑和额外试验次数；因此它不是单纯的任务准确率。3）外层选择：在 generation t，父代 checkpoint θ_t 既生成所有候选提案，又有一个独立副本接收每个候选更新。对第 k 个提案，输入父代自己失败修复的集合 E_t^(k)，跨控制环境采样以暴露不同失败；每条记录包含任务、父代回复、Python 调用与输出、最终分数，父代可把失败追溯到某一步，例如保存 patch 前计算出错。候选 editor 随后在固定 panel 上修复目标 solver，按均值 R 排序；最佳候选的权重更新被接受为下一代，即“最会修 solver 的 editor 改写自己，产生下一个 improver”。4）权重更新参数化：控制实验暴露第 0 与第 63 个 block 的 MLP 输出矩阵，父代可编辑其一或两者；每次更新最多 64 个 factor columns，且每个矩阵满足 ‖BA‖_F ≤ 0.1‖W_parent‖_F（factor 先舍入到 bfloat16）。内层 controller 修复每次允许 50 次 simulator trials，最多改动 4% 参数。5）为什么这样设计：外层选择信号直接衡量“编辑器对 solver 的因果修复效果”，而不是编辑器自身解题分数，从而把元目标与任务目标对齐；同时用候选 editor 的副本接收更新，避免提案过程与评估过程互相污染。6）RSI freedom 的框架含义：任务提供可靠 scorer，scorer 决定进步方向；模型通过 L2 选择不断演化 L1 能力。该含义是论文的愿景性解释，不是已形式化的普适算法。

Q4: 论文做了哪些实验？

1）控制策略修复（4.1）：base editor 为 Qwen3.8-27B（E0），连续四代得到 Ectrl1–Ectrl4。任务来自 WeightBench 的 MountainCar、Pendulum、CartPole 两隐层 MLP controllers；开发 panel 共 120 个 controller（每环境 40 个）。编辑协议暴露第 0/63 block 的 MLP 输出矩阵；每次更新最多 64 个 factor columns，且 ‖BA‖_F ≤ 0.1‖W_parent‖_F；内层每次 50 次 simulator trials、最多改 4% 参数。第 1 轮获胜 proposer 看到来自 8 个独立 practice case 的 4 条失败记录，并可用 live forward checks；第 2–4 轮 proposer 读取 panel 的归档失败记录，无 live probes。所有代都要求后继在固定 panel 上超过父代。2）控制结果与迁移：四代平均 R 从 0.2877 升至 0.3699（+28.6%）；Pendulum +0.1157、MountainCar +0.1077、CartPole +0.0231；有效提交从 69/120 升至 77/120。迁移到未见 Acrobot（两连杆摆，6 输入，对比 MountainCar 的 2 输入）时，结论报告 Ectrl4 平均修复分 0.3892，E0 为 0.0689；片段提到构建了三个 faulty 6→96… 控制器，具体结构被截断。3）数学修复：Qwen3.5-2B 上四代平均修复分 0.1652→0.1978；24 个 paired fresh-seed sessions 上平均增益 +0.0038。另有 Qwen3.5-9B solver 的 490 道 held-out DAPO-Math 题：Ectrl4 编辑带来 +2.24pp，Emath4 +1.58pp，base editor E0 +0.66pp，gradient-trained math specialist MOracle +0.82pp；MOracle 直接 L0 更高。随机低秩基线在与真实提案相同的层、秩上限和范数约束内采样因子，并在原始 12 个数学样例上评分（片段在“original 12 math…”处截断）。4）同模型三闭环（4.3）：Qwen3.8-27B 在 Qwen3.8-27B 上同时扮演三角色；在 MATH-Hard 与 BBH 上三代 mean repair score 0.0628→0.0984，选择 panel 相对提升 56.8%，16 个 disjoint fresh pairs 上 +0.0053 / +8.3%；thinking-mode L0 为 91.5% 与 91.0%，变化至多 0.5pp。5）一步 proposer 比较：摘要报告给定相同 27B 待编辑权重时，数学演化模型产生的一步编辑器优于祖先；结论片段另出现“matched one-step proposer comparison on the 2B…”截断，需回原文核对口径。6）分析与消融：检索片段显示 G3 修复了 MountainCar 与 CartPole 各一个控制器；排除这两个案例后其平均增益从 +0.00479 变为 −0.01017（附录表 A2）。另有“38 个双方得分均大于零的控制器贡献 +0.01984 到全 panel 均值”的片段，但上下文不完整。

Q5: 发现了什么实验现象？

1）选择面板与 fresh seeds 的巨大差距是最重要的反直觉信号：同模型 27B 三代在选择 panel 上 +56.8%，在 fresh sampling seeds 上仅 +8.3%（绝对 +0.0053，16 个 disjoint fresh pairs）；虽然方向为正，但选择 panel 的增益不能直接外推为普遍改进，提示 panel 选择可能过拟合或存在乐观偏差（合理推断）。2）L0–L1 解耦：27B 同模型闭环中，编辑器自身 thinking-mode L0 为 91.5% 与 91.0%，变化 ≤0.5pp，而 L1 repair score 明显上升；说明优势不是“直接解题变强”的副产品。3）更尖锐的是 L0–L1 rank reversal：在 490 道 held-out DAPO-Math 上，MOracle 直接 L0 更高，但其编辑只给 9B solver +0.82pp，低于 Ectrl4 +2.24pp 和 Emath4 +1.58pp；编辑能力与直接任务能力出现排序反转。4）跨域迁移反直觉：只在小型控制网络上演化的 Ectrl4 迁移到未见 Acrobot（0.3892 vs 0.0689），还迁移到数学，并且 +2.24pp 高于数学演化 Emath4 的 +1.58pp；这提示控制任务可能演化出较通用的编辑策略，但“为什么控制优于数学”尚未由给定片段解释。5）平均结果高度集中：G3 在四个父代失败案例中修复了 MountainCar 与 CartPole 各一个；排除这两个案例后，其平均增益从 +0.00479 翻转为 −0.01017；38 个双方得分为正的控制器贡献 +0.01984 到全 panel 均值，抵消其他损失。这说明 panel 均值可能由少数案例驱动，需看分布和失败案例。6）环境间不均衡：四代控制提升中 CartPole 只有 +0.0231，远低于 Pendulum 的 +0.1157 和 MountainCar 的 +0.1077；有效提交虽从 69 升至 77，但并非所有环境同步改善。7）数学 2B 的四代 0.1652→0.1978（按数值约 +19.7% 相对）与 24 个 fresh sessions 的 +0.0038 都是较小但正向的增益；与 27B 选择 panel 大增益一样，存在“面板/种子口径”差异。8）随机低秩基线、排序敏感性重算（固定所有提交编辑后移除某个 controller 重算排名，片段提到 G2 在五个候选中领先）等分析说明作者意识到编辑幅度与选择稳定性问题；但给定片段没有给出完整数值，无法判断随机编辑能解释多少增益。

Q6: 有什么可以进一步探索的点？

1）更长递归与独立门控：作者指出“多轮持续性和独立 held-out selection gates”是关键下一步。应预注册评估集、锁定外部 scorer，把 fresh seeds 作为主指标，报告均值、方差、置信区间、最坏环境和多代趋势，检查是否饱和、漂移或崩溃。2）机制与可解释性：为什么控制网络演化的编辑器能迁移到数学并超过数学演化版本？需要分析编辑模式（层/block 偏好、低秩子空间、范数、稀疏度）、失败日志利用方式、激活检查行为，区分“通用编辑策略”与“任务特定修复”。3）任务泛化与 RSI freedom：在更多有可靠 scorer 的任务上测试，如代码修复、定理证明、规划、工具调用、科学性质预测；同时测试 scorer 被 gaming、分布偏移和噪声时的行为。RSI freedom 若成立，应有明确边界条件，而不是任意任务自动成立。4）安全与监控：直接权重更新可能改变未评估任务、其他推理模式、拒答与对齐行为；需要副作用审计、跨模式能力评估、回滚与 provenance、编辑权限和沙箱。论文提到的“单独监测编辑能力而非只监测直接准确率”应扩展为系统化监控。5）算法与参数化：更大的 rank、更多 block、稀疏或稠密编辑、连续多代累积、正则与范数约束；比较 learned optimizer、gradient specialist 与 LLM editor；研究小编辑器向大 solver 的迁移和计算效率。6）多编辑器与多智能体：多角色并行、辩论、自博弈、共同演化，避免单一路径锁定；研究角色同一性、编辑冲突和合并规则。7）评价科学：需要把 L0/L1 定义、rank reversal、随机/低秩基线、面板组成和排序敏感性标准化；补充统计显著性和预注册复制。8）理论：形式化“可靠评分→可递归改进”的条件，研究改进算子的固定点、稳定性、样本复杂度和收益递减；当前 RSI freedom 仍是愿景。

Q7: 总结一下论文的主要内容

1）论文从一个直接问题出发：既然语言模型可以在权重空间编辑别的网络，能否让模型改写自己的权重，从而变成更好的权重编辑器？作者认为既有 RSI 多发生在代码、提示或 agent 工作流层面，而权重空间自我编辑仍缺少“编辑器自身也作为进化对象”的闭环。R^3 的答案是三层嵌套：solver 在任务上执行；editor 通过低秩或稀疏权重补丁修复 solver；meta-editor 根据候选 editor 的修复效果选择并改写 editor 自身。所有角色可由同一 base model 的副本承担，因此是 one model, three roles。2）方法上，内层给编辑器任务目标、故障证据和激活访问权，允许它运行 simulator trials 后提交 sparse patch；repair score 奖励恢复失败与保留成功，惩罚丢失成功、编辑过大和额外试验次数。外层让父代 checkpoint 产生候选编辑并让独立副本接收更新，输入父代自己的失败修复记录，再按候选 editor 在固定 panel 上的平均 repair score 排序；最会修 solver 的 editor 改写自己，成为下一代。控制实验暴露第 0/63 block 的 MLP 输出矩阵，每次更新最多 64 个 factor columns，且 ‖BA‖_F ≤ 0.1‖W_parent‖_F；内层每次 50 次 simulator trials、最多改 4% 参数。3）控制策略实验用 Qwen3.8-27B 作为 E0，在 WeightBench 的 MountainCar、Pendulum、CartPole 120 个 controller panel 上连续四代。平均 R 从 0.2877 升至 0.3699（+28.6%）；Pendulum +0.1157、MountainCar +0.1077、CartPole +0.0231；有效提交 69→77/120。Ectrl4 迁移到未见 Acrobot 时达到 0.3892，而 E0 为 0.0689。4）数学修复中，Qwen3.5-2B 四代从 0.1652 升至 0.1978，24 个 paired fresh-seed sessions 上平均增益 +0.0038。对 Qwen3.5-9B 的 490 道 held-out DAPO-Math 题，Ectrl4 权重编辑提升 +2.24pp，Emath4 +1.58pp，高于 E0 的 +0.66pp 和 gradient-trained math specialist MOracle 的 +0.82pp；尽管 MOracle 直接解题分数更高，说明 L0 与 L1 出现 rank reversal。论文还报告随机低秩基线，用于控制层、秩和范数匹配下的编辑幅度。5）同模型三闭环用 Qwen3.8-27B 修复 Qwen3.8-27B 自身权重，在 MATH-Hard 与 BBH 上三代 mean repair score 从 0.0628 升至 0.0984；选择 panel 相对 +56.8%，16 个 disjoint fresh pairs 上 +0.0053 / +8.3%；编辑器自身 thinking-mode L0 为 91.5% 与 91.0%，变化至多 0.5pp。摘要还报告给定相同 27B 权重时，数学演化模型的一步编辑优于祖先，但结论片段出现“on the 2B…”截断，需核对口径。6）实验现象上，选择 panel 与 fresh seeds 的大幅落差、G3 排除两个修复案例后均值由正转负、38 个正收益控制器贡献 +0.01984 到全 panel 均值等现象，说明均值可能由少数案例驱动，不能只读总体平均。跨域迁移方面，控制任务演化的 Ectrl4 不仅迁移到未见 Acrobot，也迁移到数学并超过数学演化版本，提示存在较通用的编辑策略，但机制未明。7）论文的意义在于把“改进模型的能力”本身设为选择目标，并用权重空间自编辑做闭环；它给出的不是普适 RSI 定理，而是“可靠评分任务可成为 RSI 环境”的愿景和初步证据。限制包括递归代数和任务域有限、选择面板可能过拟合、缺少完整方差与显著性、直接权重编辑的副作用和安全评估不足。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与 agent 方向直接相关：论文把自修改智能体从代码/工作流层面推进到权重空间，并讨论选择、评估和迭代接管，适合关注 self-modifying agent 的读者。

## 基本信息

- 作者：Shenxi Wu, Zihe Ji, Xuansheng Wu, Yaojie Lu, Tao Gui, Dahua Lin, Qi Zhang, Yugang Jiang, Bowen Zhou, Zhecan Wang
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.AI
- 日期：2026-12-21
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.35479v2`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了 PDF 语义检索命中的 Introduction/Method/Results/Conclusion 片段，并优先采用检索证据；摘要与结论中 27B/2B 一步比较等口径冲突处已注明需回原文核对。
