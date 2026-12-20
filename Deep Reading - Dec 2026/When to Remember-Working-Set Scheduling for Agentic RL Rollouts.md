---
user_id: "cheng tan"
paper_id: 25255
arxiv_id: "2612.22039v1"
title: "When to Remember: Working-Set Scheduling for Agentic RL Rollouts"
institution: "推测为 Qwen 团队（阿里巴巴通义千问）——依据是论文使用 Qwen3.5-397B-A17B-FP8 与自研内部基准 Qwen-DeskWork-Bench，且作者群体与 Qwen 团队一致；但给定元数据 institution 字段为 null，PDF 首页机构行未出现在提供的材料中，正式引用前需回原文首页核对。"
publish_date: "2026-12-14"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.22039v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.22039v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-19T23:11:54"
---
# When to Remember: Working-Set Scheduling for Agentic RL Rollouts

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：agentic reinforcement learning · rollout scheduling · kv cache management · hybrid attention model

## 一句话总结

QwenKeep 是一个面向同步 agentic RL rollout 的两阶段 working-set 调度器：前段优先维持 decode 并发，当估计的 prefill 节省超过并发下降带来的 decode 代价后切换为 cache-first 准入，并在 KV cache 与 recurrent state 双预算及增长预留约束下保护跨轮状态复用，使 Qwen3.5-397B 相对 SGLang Model Gateway 在 Qwen-DeskWork-Bench、SWE-bench、Terminal-Bench、τ²-bench 上分别加速 1.76×、3.71×、2.02×、1.08×。（注：heuristic_draft 中的 one_sentence_summary 直接照抄了英文摘要句，且其 core_method/main_contributions 混入了参考文献条目 CHALICE，属明显的噪声，已在本报告中舍弃并重建。）

## 摘要

> Agentic reinforcement learning (RL) requires efficient rollout generation across multi-turn model and tool interactions. Synchronous rollouts advance a fixed batch of trajectories whose mean context length generally grows as execution progresses. Early in a rollout, admitting more trajectories can sustain efficient decode batches while others execute tools. As contexts grow, the marginal benefit of additional decode concurrency falls, while rebuilding evicted state becomes more expensive. Hybrid LLMs further constrain state retention through two capacities: context-dependent KV cache and fixed-size recurrent state per trajectory. We introduce QwenKeep, a two-phase working-set scheduler that decides when to favor state reuse over additional concurrency and how much work to admit while preserving that reuse. It initially favors decode concurrency, then switches to cache-first admission when estimated prefill savings outweigh the decode cost of reduced concurrency. KV-cache and recurrent-state budgets jointly bound the protected working set, with reservations for subsequent context growth. We implement QwenKeep on SGLang and evaluate it on four benchmarks with the hybrid Qwen3.5-397B and full-attention Qwen3-235B models. On Qwen3.5-397B, QwenKeep achieves speedups of 1.76$\times$, 3.71$\times$, 2.02$\times$, and 1.08$\times$ over SGLang Model Gateway on Qwen-DeskWork-Bench, SWE-bench, Terminal-Bench, and $τ^2$-bench, respectively.

Q1: 这篇论文试图解决什么问题？

1) 任务设定：同步（synchronous）agentic RL rollout 在一个固定批次上推进多条轨迹，每条轨迹在「模型执行（decode/prefill）」与「工具执行（外部等待）」之间交替。由于批次固定、没有新轨迹持续进入，批内平均上下文长度随执行进度单调增长（论文明确给出 §3、Figure 2(a) 的趋势）。这意味着调度问题的参数是随 rollout 进度变化的：在线 serving 中长度分布近似稳态、请求不断进出，而同步 rollout 中「什么是最优调度」本身就是时间的函数。
2) 核心张力（论文明确）：调度器每一步要决定 (a) 推进多少条轨迹、(b) 保留谁的状态。
- 早期：上下文短，被驱逐状态重建成本低；此时有一部分轨迹正在等工具，不占用 decode，多准入轨迹可以把 decode batch 撑大，批处理收益超过重算代价。
- 后期：前缀重算（prefill）越来越贵，而额外 decode 并发的边际收益递减（decode 受显存带宽约束，batch 增大后吞吐增益饱和），继续维持高并发等于用越来越贵的跨轮复用去换越来越便宜的并发增益。
- 典型失败模式是 KV-cache thrashing（论文引用 Kang et al. 2026、Li et al. 2025、Chen et al. 2026c）：等待工具的轨迹状态被驱逐，恢复时被迫重复 prefill，形成「反复重算」的循环。
3) 混合模型带来的新约束（论文明确）：Qwen3.5-397B 这类 hybrid 模型同时有两类状态容量——随上下文长度增长的 KV cache，以及每条轨迹固定大小的 recurrent state。实验配置为每 worker 640 个 recurrent-state slot、KV cache 约 2.37M tokens 容量。两者语义不同：KV 消耗随 token 数线性增长，recurrent 消耗随「被保留状态的轨迹条数」线性增长，因此「保存一条轨迹」是一个二维约束满足问题，且不同工作负载下瓶颈可能不同（合理推断：长上下文轨迹受 KV 约束，高并发轨迹数受 recurrent slot 约束）。这让「保留谁」从单维缓存替换问题变成双资源联合受保护集（working set）的划定问题。
4) 因此论文要解决的具体问题可归纳为三个层级：
- 阶段层：何时从「并发优先」切换到「复用优先」（两阶段切换的判据）；
- 容量层：在 KV 与 recurrent state 双预算下，如何界定受保护 working set，并为后续上下文增长预留（reservation）以避免新增长挤掉已保护状态；
- 准入层：在不破坏状态复用的前提下，如何决定准入多少工作（admission control），才能既维持足够 decode 批量、又不引发驱逐。
5) 隐含假设与薄弱处（合理推断/信息缺口）：两阶段判据依赖「估计的 prefill 节省」与「并发下降的 decode 代价」，这要求对 prefill 单位成本、decode 批量边际收益、以及轨迹剩余输出长度（用于预留）有可用的预测器；这些预测的标定方式与误差敏感性决定了调度器在真实（非 replay）环境中的鲁棒性。给定材料中 method 与 discussion 章节为空，公式级判据、阈值选择与预留公式无法逐条核实，需要回原文核对。另需注意，论文的收益度量（makespan、P90）是在 replay 协议下取得的，真实的工具延迟抖动、失败重试与输出长度不确定性未被覆盖。

Q2: 有哪些相关研究？

检索片段显示论文的 Introduction 与参考文献列表覆盖了以下几条线（片段不完整处标注为合理推断）：
1) Agentic RL 与 rollout 生成框架：Jin et al. 2025、Qian et al. 2025、Wang et al. 2025（RL 训练与奖励反馈视角）；Sheng et al. 2025（被用来界定「同步 rollout 固定批次」这一设定，与不断有新任务到达的在线 serving 相对）。论文把自身定位在 rollout 生成效率（系统侧）而非 RL 算法改进，这属于合理推断，因为摘要与结论通篇讨论调度、缓存与预算。
2) Agent / tool-use 任务范式：Yao et al. 2023（ReAct 风格的工具交互）、Schick et al. 2023（Toolformer）、Wang et al. 2024、Yang et al. 2024，为「多轮模型—工具交替」这一执行模型提供背景。
3) 评测基准侧：SWE-bench Verified（Jimenez et al. 2024；Chowdhury et al. 2024）、Terminal-Bench 2.0（Merrill et al. 2026）、τ²-bench（Barres et al. 2025），加上作者内部的 Qwen-DeskWork-Bench。
4) 推理系统的缓存复用与 KV-cache thrashing 处理：SGLang（Zheng et al. 2024）既是实现平台也是基线之一（SGLang Model Gateway）；ThunderAgent（Kang et al. 2026）、Continuum（Li et al. 2025）、Chen et al. 2026c 被论文在「thrashing」语境中引用；Abhyankar et al. 2024、Gao et al. 2024、Li et al. 2025 被引在「跨外部交互保持状态」这条线上。检索片段中一句关键定位是：这些方向各有侧重，而「Building on these directions, QwenKeep treats rollout…」，说明论文自我定位为在已有状态保留/前缀复用工作之上，把 rollout 进度作为一个显式调度变量。这些系统的具体机制（抢占、offload、按轮次重排等）在给定材料中未展开，需回 Related Work 核对。
5) 混合架构与推理侧状态管理：Qwen3.5-397B-A17B 为 full-attention + recurrent 层的混合模型（Qwen Team 2026），推理侧需要同时管理 KV cache 与 per-trajectory recurrent state；实验统一使用 Qwen3.5 原生 MTP（multi-token prediction）做投机解码（3 speculative steps、4-token verification budget）。给定片段中未见对混合/线性注意力状态复用工作的具体引用，属信息缺口。
6) 术语与思想渊源：QwenKeep 的「protected working set + growth reservation + admission control」结构，与操作系统中的 working set / 准入控制范式高度同构（推测：可见片段未明说这一渊源，属命名与结构的合理类比）。
7) 噪声提示：参考文献中出现的 CHALICE（FP4 量化，2026）等条目与本文主线无关；heuristic_draft 把该参考文献条目误当成 core_method/main_contributions，属检索噪声，应忽略。

Q3: 论文如何解决这个问题？

以下内容综合摘要、结论、Introduction 片段与检索到的伪代码片段；由于给定材料中「method」章节为空，公式级细节均为片段推断，需回原文核对。
1) 总体形态：QwenKeep 是一个两阶段（two-phase）working-set 调度器，管三件事——阶段判定、受保护 working set 的划定（含增长预留）、以及准入量控制。
2) 阶段一（并发优先）：在 rollout 早期主动准入更多轨迹，使「等待工具的轨迹」不占用 decode 的同时仍维持足够大的 decode batch。此时上下文短，即使发生驱逐、后续重算也便宜，因此接受「用状态复用换并发」的取舍。
3) 阶段切换判据：当估计的 prefill 节省（estimated prefill savings，即避免的重算量折算成的时间）超过「并发下降带来的 decode 代价」（decode cost of reduced concurrency）时，切换为 cache-first 准入。这是一个经济性判据：比较两侧边际收益，而不是固定阈值以外的启发式（阈值本身如何设定、是否含滞回以避免抖动，属信息缺口）。
4) 阶段二（cache-first 准入）：以受保护 working set 为核心，只在不破坏已保护状态复用的前提下准入新工作，从而避免 KV-cache thrashing。
5) 双预算与增长预留：受保护 working set 由 KV-cache 预算与 recurrent-state 预算联合界定（jointly bound）；同时为后续上下文增长设置 reservation，避免下一轮新增的 KV 把当前受保护轨迹挤出。这条设计直接回应混合模型的两种容量语义：KV 按 token 增长、recurrent 按轨迹数占用固定 slot（每 worker 640 slots、KV 约 2.37M tokens，见实验配置）。
6) 状态机与空间预留：检索片段显示，working set 内每条轨迹处于两种状态之一——model execution 或 tool execution；在模型执行期间，调度器按估计的剩余输出为其预留空间（「we reserve space for the estimated remaining output」）。伪代码片段还展示了在遍历候选集 C 时，若某条件成立则「pause other trajectories」并返回 C，然后进入下一轮循环——即存在显式的暂停/恢复机制与候选集选择过程。片段断行严重，具体条件表达式与排序准则无法还原（信息缺口）。
7) 与投机解码的耦合：全部主实验使用 Qwen3.5 原生 MTP（3 speculative steps、4-token verify budget），说明 decode 成本模型在投机解码下标定（论文明确配置；代价模型是否显式建模 MTP 接受率属合理推断）。
8) 实现：基于 SGLang，四个 worker、每 worker TP=2，共 8 GPU；对照基线为 ThunderAgent、Continuum、SGLang Model Gateway。
9) 可判定的设计取舍：QwenKeep 不试图学一个最优调度策略，而是用可解释的代价比较 + 预算约束来做在线决策；代价是依赖代价模型的准确性，收益是无需训练、易部署（合理推断）。

Q4: 论文做了哪些实验？

1) 硬件与模型（论文明确）：8 张高性能 GPU；模型为 Qwen3.5-397B-A17B-FP8（full-attention 与 recurrent 层混合）；由 4 个 SGLang worker 承载，每 worker tensor parallelism = 2。对照模型为全注意力 Qwen3-235B。
2) 推理配置（论文明确）：所有方法统一启用 Qwen3.5 原生 MTP 做投机解码，3 个 speculative steps、4 个 token 的 verification budget；每 worker 640 个 recurrent-state slot；KV cache 容量约 2.37M tokens（附录 C.1 的另一口径给出每 worker 2,873,088 个 KV token slots、KV page size 64 tokens、chunked prefill size 16,384 tokens、KV-cache precision FP8 E4M3、engine dtype BF16——两处口径差异需回原文核对）。
3) 工作负载（论文明确）：四个基准——内部 Qwen-DeskWork-Bench（电子表格操作、文档处理、报告生成；平均回复最长、模型调用之间的间隔最长，因此「等工具时保留谁」最吃紧）、SWE-bench Verified（每条轨迹轮数最多、长 prompt + 短回复，使 prefill 特别重要）、Terminal-Bench 2.0（每次调用生成 token 数约为 SWE-bench 的两倍）、τ²-bench（平均 prompt 与回复都最短）。附录 A.2 给出四个 replay 的统计量。
4) 评估协议（论文明确）：replay protocol——同一工作负载下，所有调度器回放相同的 per-turn 输入与录制的输出 token 序列，保证比较公平、可复现；指标包括 makespan（总完成时间）、P90 completion time、cache hit rate。
5) 基线：ThunderAgent（Kang et al. 2026）、Continuum（Li et al. 2025）、SGLang Model Gateway（Zheng et al. 2024）。
6) 受控实验（论文明确，结论段陈述）：分别检验每一项容量约束（KV cache 预算、recurrent-state 预算）与每一项调度选择（阶段切换、准入量）的贡献；Figure 6 在 Qwen3.5-397B + Qwen-DeskWork-Bench 上做 phase transition 分析，比较两端点策略（激进并发 vs 只用缓存）与中间策略。
7) 额外分析：附录 C.2 做了短时（short-term）轨迹复用分析（基于 DeskWork-Bench），用于刻画「等工具期间状态被复用/驱逐」的行为。
8) 变体覆盖：摘要明确还评估了全注意力 Qwen3-235B，用于区分「混合模型特有约束」与「通用 KV 约束」（合理推断：该对照的目的在于说明双预算约束是 hybrid 特有）。

Q5: 发现了什么实验现象？

1) 端到端性能（论文明确）：在 Qwen3.5-397B 上，QwenKeep 相对 SGLang Model Gateway 的加速为 Qwen-DeskWork-Bench 1.76×、SWE-bench 3.71×、Terminal-Bench 2.02×、τ²-bench 1.08×；并在四个系统中取得最短 makespan、最低 P90 completion time 与最高 cache hit rate。
2) 检索片段中的原始数值（可作为量级校验，注意方向）：Terminal-Bench 面板里 SGLang 一行显示 makespan 4378.8s（+102.2%）、P90 2745.8s（+118.2%）、hit rate 标注 −38.41；τ²-bench 面板里 SGLang 为 606.6s（+8.3%）、P90 485.9s（+14.4%）、hit rate 标注 −8.25。这些百分比与摘要的 2.02×、1.08× 加速自洽，说明表中百分比是以 QwenKeep 为基线的相对增量（合理推断）；hit rate 列的正负号基准方向在片段中断行，需回原文表格核对。
3) 收益与工作负载形态强相关（核心现象）：增益排序与「长 prompt、多轮、长工具间隙」这三个特征一致——SWE-bench 轮数最多、长 prompt 短回复，prefill 占比高，加速最大（3.71×）；Terminal-Bench 每次调用生成 token 翻倍，加速次之（2.02×）；DeskWork 工具间隙最长，状态保留收益显著（1.76×）；τ²-bench prompt 与回复都最短，几乎无重算压力，加速仅 1.08×。这构成一个清晰的「适用边界」证据：QwenKeep 的价值来自避免重算，工作负载本身重算代价低时收益自然趋零（合理推断）。
4) 阶段切换的中间策略优于两端点：检索片段指出中间策略相对两个端点策略都能降低 makespan，同时 cache hit rate 接近「Cache only」端点（Figure 6，Qwen3.5-397B + DeskWork）。这是一个反直觉但关键的现象——说明「始终高并发」和「始终缓存优先」都不是最优，rollout 内的非稳态性真实存在且可利用；同时也说明 hit rate 与 makespan 并非单调同向（Cache only 命中率最高但并不最快），指标之间存在张力。
5) 双约束的独立作用：结论段称受控实验逐一考察了每个容量约束（KV 预算、recurrent-state 预算）与每个调度选择，说明作者认为两者都可独立成为瓶颈；具体消融数值未在给定片段中出现（信息缺口）。
6) 负向/弱收益案例：τ²-bench 的 1.08× 是唯一接近无增益的场景，且 Makespan 与 P90 的改善幅度差别不大，提示调度开销（决策、暂停/恢复）在短上下文场景近乎抵消收益（推测，需回原文的 overhead 分析核对）。
7) 方法侧的观察：初始阶段「多准入以填补工具执行空档」在 DeskWork 这种工具间隙长的工作负载上应最有价值（论文明确描述该类负载特征），但给定材料未给出「仅用第一阶段」与「仅用第二阶段」的逐项数字，无法量化各自贡献（信息缺口）。

Q6: 有什么可以进一步探索的点？

1) 从两阶段到连续控制：当前是「何时切一次」的离散决策；可探索按轨迹计算边际收益（增量 prefill 节省 vs 增量 decode 代价）并做在线排序/定价式准入，把两阶段推广为连续或分档控制，并研究是否需要滞回以避免阶段抖动（合理推断）。
2) 代价模型的自适应标定：用运行时观测（实际命中率、被驱逐状态的重建量、队列等待、工具延迟分布、MTP 接受率）在线更新「prefill 单位代价」与「decode 并发边际收益」的估计，替代固定或离线标定的常数；同时给出估计误差对 makespan 影响的敏感性分析（信息缺口，论文未在可见片段中讨论）。
3) 细粒度的部分保留策略：在 recurrent state 快照、KV 部分 offload/recompute、按层或按轮次重要性分层保留之间做组合优化，而非「整条轨迹状态保留/丢弃」的二元选择。
4) 架构泛化：不同 KV:recurrent 比例、纯线性注意力/SSM 模型、MoE 路由结构、不同 TP 与 worker 拓扑下，working set 上限与最优阶段切换点如何变化；论文仅在 Qwen3.5-397B 与全注意力 Qwen3-235B 两种配置上验证（合理推断的边界）。
5) 跨 worker 的全局调度：当前配置为 4 个 worker、每 worker TP=2；是否可以做全局 working set 与准入决策、支持状态迁移或跨 worker 的负载均衡，以及全局决策带来的通信/状态迁移开销。
6) 与异步/流式 rollout 的衔接：论文限定同步固定批次；当批次不为固定（有持续到达或部分轨迹提前结束）时，平均长度增长的单调性被打破，两阶段假设需重新推导。
7) 与 RL 训练侧的耦合：调度改变轨迹完成顺序，进而影响 off-policy 程度、advantage/批次组成与 training-inference 一致性；是否可以反过来用调度器显式控制 staleness 或长度分布，将成为 rollout 系统与训练算法联合设计的问题（合理推断，论文未讨论）。
8) 数值等价性问题：在真实（非 replay）rollout 中，状态被驱逐后从零重算与前向增量计算是否严格等价，尤其在 FP8 KV、recurrent state 与投机解码下，可能引入数值差异并污染训练信号——这是一个尚未被评估的风险点（推测，需实验验证）。
9) 工具延迟建模与预测：DeskWork-Bench 这类长工具间隙负载下，若能用历史或语义线索预测工具返回时间，可做更激进的准入/暂停决策。
10) 理论刻画与可复现性：给出 working-set 调度的离线最优（oracle）上界或竞争比分析；公开 replay trace 与内部基准的替代品，并补充吞吐（tokens/s）、prefill 占比、驱逐率、GPU 利用率等诊断指标。

Q7: 总结一下论文的主要内容

1) 论证主线：agentic RL 的同步 rollout 在一个固定批次上推进多条交替进行「模型执行」与「工具执行」的轨迹。因为批次固定、没有新轨迹进入，批内平均上下文长度随执行进度单调增长（论文 §3、Figure 2(a)）。于是调度问题不是稳态的：早期上下文短、被驱逐状态重算便宜，多准入轨迹可以填补其他轨迹执行工具时的 decode 空档以撑大批量；后期前缀重算变贵、额外 decode 并发的边际收益递减，维持高并发反而会导致 KV-cache thrashing——等待工具的轨迹状态被驱逐，恢复时被迫重复 prefill。作者据此主张：调度器应随 rollout 进度在「并发优先」与「状态复用优先」之间切换。
2) 技术主线：混合模型 Qwen3.5-397B 让这个取舍变成二维约束问题——KV cache 随上下文长度增长（每 worker 约 2.37M tokens 口径，附录另一处给出 2,873,088 KV token slots），recurrent state 是每条轨迹固定大小的状态（每 worker 640 slots）。保存一条轨迹的可复用状态必须同时通过两个预算。QwenKeep 因此设计为两阶段 working-set 调度器：阶段一偏向 decode 并发、多准入；当估计的 prefill 节省超过并发下降的 decode 代价时切换到阶段二 cache-first 准入；受保护 working set 由 KV 与 recurrent 预算联合界定，并为后续上下文增长预留空间。working set 内轨迹处于 model execution / tool execution 两种状态，模型执行时按估计剩余输出预留空间（检索片段）。
3) 系统与实验主线：QwenKeep 实现在 SGLang 上，8 GPU、4 个 SGLang worker、每 worker TP=2，模型为 Qwen3.5-397B-A17B-FP8，统一启用原生 MTP（3 speculative steps、4-token verify budget）；四个基准覆盖不同负载形态：Qwen-DeskWork-Bench（长回复、长工具间隙）、SWE-bench Verified（轮数最多、长 prompt 短回复）、Terminal-Bench 2.0（每次调用生成量约两倍）、τ²-bench（prompt 与回复最短）；基线为 ThunderAgent、Continuum、SGLang Model Gateway；评估采用 replay protocol（所有调度器回放相同 per-turn 输入与录制输出），指标为 makespan、P90、cache hit rate；另有全注意力 Qwen3-235B 对照与逐项受控实验、phase transition 分析（Figure 6）、短时轨迹复用分析（附录 C.2）。
4) 结果主线：在 Qwen3.5-397B 上相对 SGLang Model Gateway，QwenKeep 在 DeskWork / SWE-bench / Terminal-Bench / τ²-bench 分别取得 1.76× / 3.71× / 2.02× / 1.08× 加速，并在四个系统中同时取得最短 makespan、最低 P90、最高 cache hit rate。增益排序与「长 prompt、多轮、长工具间隙」一致，τ²-bench 的接近无增益正好标出方法边界。Figure 6 显示中间（两阶段）策略在 makespan 上优于两个端点策略，同时 hit rate 接近 Cache-only 端点，说明阶段切换确实捕捉到了 rollout 的非稳态性，且命中率与延迟并非单调同向。
5) 结论与边界：作者结论是——在混合模型上，并发控制与状态保留必须按 rollout 进度并针对两类不同容量约束分别设计。给定材料中 method 与 discussion 章节为空，公式级判据、代价模型标定、阈值鲁棒性、跨架构泛化与与 RL 训练侧 staleness 的交互均未在可见证据中展开，属于需要回原文确认的缺口。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与用户画像方向直接重合：agent（权重 0.10）与 generation（权重 0.10）。这篇论文属于 agentic rollout 的推理系统侧效率工作，若用户关注 agent 训练/推理基础设施，属于核心相关；若只关注 agent 的算法或应用层，相关性会明显下降。

## 基本信息

- 作者：Tianqi Xu, Yi Cao, Lu Lv, Wenjie Huang, Ye Bai, Xinyi Hu, Jun Dai, Jun Zhang, Lei Chen, Yue Li, Mingcheng Wan
- 机构：推测为 Qwen 团队（阿里巴巴通义千问）——依据是论文使用 Qwen3.5-397B-A17B-FP8 与自研内部基准 Qwen-DeskWork-Bench，且作者群体与 Qwen 团队一致；但给定元数据 institution 字段为 null，PDF 首页机构行未出现在提供的材料中，正式引用前需回原文首页核对。
- 来源：arxiv
- 主题/分类：cs.AI
- 日期：2026-12-14
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.22039v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了 PDF 语义检索证据（Introduction、Results、Conclusion 及附录配置片段），并按其索引优先采用；同时指出 heuristic_draft 中 core_method 与 main_contributions 字段实为参考文献条目 CHALICE 等噪声、experimental_observations 与 main_contributions 出现空值与截断，已弃用并重建；由于提供的 method 与 discussion 章节为空，方法公式级细节均标注为待回原文核对的缺口。
