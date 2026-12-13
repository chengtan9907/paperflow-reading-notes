---
user_id: "cheng tan"
paper_id: 24492
arxiv_id: "2612.13801v1"
title: "MiniMax Code: Harness Engineering for Agent Efficiency"
publish_date: "2026-12-08"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.13801v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.13801v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-14T00:17:37"
---
# MiniMax Code: Harness Engineering for Agent Efficiency

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：agent harness · token efficiency · attention efficiency · context caching

## 一句话总结

本文以系统论视角重新定义 coding agent 的效率问题：在 230 个任务上，用同一个 M4 checkpoint 驱动八个主流 harness 时，排名前六的 harness 得分差异只有 1.31 个百分点，但每个任务的 token 成本最高可相差 2.3–2.8 倍；因此作者提出覆盖 Token、Attention、Leverage 三层的 whole-system efficiency 框架，并工程化实现 MiniMax Code，在质量不输于 Claude Code 的前提下少用 57% 的 token、以 MIT 协议开源。

## 摘要

> Agent harnesses are often dismissed as thin wrappers around a model, yet running the same M4 checkpoint across eight mainstream coding harnesses on 230 tasks shows that while top-tier scores converge, per-task token cost varies nearly threefold. Because an agent that saves compute by exhausting its user merely shifts the bill into a human attention tax, we formulate whole-system efficiency -- accepted work per unit of scarce resource under a non-inferiority quality gate -- across three human-centered layers: Token Efficiency (eliminating quadratic context re-reading), Attention Efficiency (freeing developers from multi-window supervision via asymmetric model coordination), and Leverage Efficiency (packaging proven workflows into reusable skills, plugins, and Mini Apps that compound across tasks). Engineered across all three layers, MiniMax Code stands on the Pareto frontier -- matching Claude Code's frontier quality using 57% fewer tokens (less than half the token cost per task), with no harness scoring higher on fewer tokens -- and is open-sourced under the MIT license.

Q1: 这篇论文试图解决什么问题？

论文要解决的问题可以分成一个元问题和三个派生问题。

1）元问题：agent 研究长期只奖励 capability ceiling，忽略 unit economics。作者引用 Kwa et al. (2025) 的 horizon 曲线：自 2019 年起，前沿 agent 在 50% 可靠性下能完成的任务时长大约每七个月翻一倍；但“能不能做完”与“做完一个被接受的任务要花多少机器 token、多少人的注意力”是两个独立变量。当日常工作的能力逐渐趋同时（作者在 Introduction 中用 “capability parity on everyday work…” 起句，随后被截断，但后文八个 harness 的分数收敛可作为该判断的实证支撑），效率成为主要区分维度。

2）派生问题一：harness 的贡献被系统性低估。工业界普遍把 harness 视为“调 prompt、加工具”的工程手艺，科学价值归模型训练。论文用同一 checkpoint 跨八个 harness 的受控比较反驳这一点：分数几乎相同，成本却相差 2.3 倍（单个任务 20.68M vs 48.23M token）甚至 2.8 倍（八个 harness 全样本）。这意味着在能力不变的前提下，存在一个巨大的、可工程化的成本空间。

3）派生问题二：只优化机器 token 会把成本转嫁给人。作者提出“human attention tax”概念：一个通过减少往返、压制提问来省 token 的 agent，会让开发者不得不开多个窗口监督、反复重述意图、在会话之间做 recap，最终把机器成本换成人力成本。因此在目标函数中必须同时计入人的注意力，否则优化目标本身是错的（这是论文的价值判断，不是纯技术结论）。

4）派生问题三：一次性节省无法复利。多数 harness 优化是 per-task 的，任务结束后归零；作者主张把已经验证有效的工作流沉淀为 skills、plugins、Mini Apps，使效率跨任务累积（Leverage Efficiency），并指出这类资产如果不维护会“腐坏”（Lopopolo, 2026），即 Λ_c < 1 会反向拉低整体效率。

5）评价设计上的难点（论文明确指出）：如何在“质量不下降”的约束下比较效率。作者采用 non-inferiority quality gate，而非单纯追求分数更高，因为若允许质量换成本，任何 harness 都可以通过少做事来“变便宜”。这一设计选择本身是论文方法论的核心，也带来后文 limitation 中讨论的 verifier 代理问题：W 只计 verifier 接受的任务（w≡1），不等价于经济价值，也不等价于基线人类完成时间（作者引用跨维护者与承包商的 5–18 倍方差）。

6）需要指出的证据缺口：Introduction 中“capability parity on everyday work”一句在提供的片段里被截断，具体论据未能核实；三层效率的形式化（Eq. 7、Eq. 11、Eq. 13、Eq. 18）在证据中只出现零散片段（如 G_att(h1|h0;m) 被分解为 amplification × retention，并受 Amdahl 式上界 1/γ0 约束），完整推导需回原文 Section 2 核对。

Q2: 有哪些相关研究？

注：提供的证据中 Related Work 正文缺失，以下依据 Introduction、Discussion 的行内引用与参考文献锚点归纳，未直接读到的条目会标注推断程度。

1）Agent 能力与 horizon 评测线：Kwa et al. (2025) 是论文反复引用的能力曲线来源（50% 可靠性任务时长每约七个月翻倍），也是“人类完成时间方差 5–18 倍”这一经验数字的来源；论文用它同时支撑“能力在进步”和“价值代理不可靠”两个相反方向的论点，用法值得注意。

2）Coding agent 与 web/交互式 agent 环境：参考文献中出现 Shuyan Zhou et al., “WebArena: A realistic web environment for building autonomous agents”（ICLR 2024），属于真实环境 agent 评测的经典工作；它与本文的 230 任务 suite 在评测哲学上同源（真实任务、可验证成功），但 WebArena 关注能力，本文关注单位成本。

3）Agent harness / CLI agent 生态：论文横向比较的八个 harness 至少包括 Claude Code 与 MiniMax Code 自身，另引用 “Nous Research, 2026” 作为其中一个 harness 的来源（推断为开源 harness 实现）；具体八个名字在提供的证据中未完整列出，需回 Section 6.5 / Appendix D.2 / Table 15 核对。

4）模型协同与多 agent 编排：Attention Efficiency 一节引用 coordinator–worker 架构相关工作，形式化中使用 G_att(h1|h0;m) = (E1/E0)·(γ1/γ0)·(Y1/Y0)，并声明在 Y 不变时有 1/γ0 的 Amdahl 式上界（Amdahl, 1967），把多 agent 加速讨论接到经典并行计算理论上。

5）Prompt caching / 上下文工程：Token Efficiency 的核心论点是“quadratic context re-reading”，即每轮把完整上下文重读一遍会造成二次方级 token 开销；对应工程手段是 prefix-window freezing（工具更新后前缀仍 100% 字节一致），这与工业界 prefix caching 路线同源，但论文把它上升为效率模型中的结构性项而非实现细节。

6）可复用能力资产：skills、plugins、Mini Apps 的讨论引用 Lopopolo (2026) 关于指令文件与插件会“rot”（腐坏）的观察，属于对“能力资产需要维护成本”的少见显式建模；这一支与 prompt library、tool library、AgentOps 实践相邻。

7）效率度量与统计方法：论文使用交叉验证与 kernel regression（Section 6.3）分析效率随任务规模/难度的趋势，并用 Eq. 18 定义 Q、RPS（requests per solved）、RtPS（retries per solved）等指标，属于把系统性能评测（吞吐/重试率）引入 agent 评测的做法，与 LLM serving 领域的 efficiency benchmarking 相邻。

8）缺口提示：作者与 WebArena、Amdahl、Kwa et al. 的关系在证据中只是引用级出现，没有对比性论述；若需要判断本文相对既有 harness 研究（如 SWE-bench 系 harness 消融、agent scaffold 对比研究）的新颖度，需回原文 Related Work 与 Section 6.5 补齐。

Q3: 论文如何解决这个问题？

论文的解决方案是“先建模、再分层工程化、最后用受控实验验证”的三段式。

一、建模层：把 whole-system efficiency 定义为在非劣质量门约束下，被接受工作量 A_task 除以消耗的稀缺资源；资源被拆成机器 token、人类注意力、可复用能力三类。关键形式化片段（来自证据）：
- 注意力增益分解：G_att(h1|h0;m) = (E1/E0)·(γ1/γ0)·(Y1/Y0)，并写作 amplification × retention 两项乘积，且在 Y 不变时上界为 1/γ0，作者明确类比 Amdahl 定律（Amdahl, 1967）。这意味着：靠减少人工干预（γ 提升）获取的加速有理论上限，不能无限外推。
- 评测指标：对每个 harness h 与任务 i 记录得分 q_i(h)∈[0,1]、二值接受 z_i(h)=1[q_i=1]（部分分 suite 上亦然）、原始 token τ_raw,i(h)、请求数 N_i(h)、重试数 r_i(h)，由此定义 Q(h)、RPS(h)=Στ_raw/ΣN、RtPS(h)=Σr/ΣN（Eq. 18）。即：不仅看总分，还看每解决一个任务要发多少次请求、重试多少次。
- 组合效率：Eq. (11) 把多层能力以乘积形式组合，其中 Λ_c<1 的资产（会腐坏的能力）会拉低整体效率；Discussion 明确要求“两个因子必须一起读”（Eq. 7 中提高 γ 与降低 Y 的风险并存）。
- 每层变更映射：Table 11 汇总 harness 在每个项上改了什么、什么仍未测量；作者明确拒绝报告经验 Λ_c 值，给出三条方法论理由（第一条为 Δ_c 是反事实量，naive before-and-after 不可用，后两条在证据中被截断，需回原文 Section 3.2 核对）。

二、工程层（三层各自的机制）：
1）Token Efficiency：针对“quadratic context re-reading”，核心手段是 prefix-window freezing——保证工具输出更新后上下文前缀仍 100% 字节一致，从而命中前缀缓存、避免全量重读；这一点在 Conclusion 中被点名为“跨模型仍然成立的投资”，与“修补本地模型错误的 shim（如 lossless argument repair）会随模型变强而被吸收”形成对照。此外还有 pre-delivery verification 的取舍：只有在质量增益 ρ 超过 token 成本 τ 时才值得做预交付验证。
2）Attention Efficiency：采用非对称模型协同——一个 coordinator 线程 + 多个隔离的 task session。收益有两条：一是用单一协调线程替代 K 个并行会话，消除跨会话切换成本 A_recap 并提升 γ；二是把 worker 的静态前缀与首轮缓存缺失问题用 Flash 级模型承接（Section 4.4），使成本可控。代价被明确承认：K=1 时 coordinator 是纯开销（Table 9 给出 floor cost）；把任务下沉到隔离会话会限制协调者上下文，每个 worker 还要各自付静态前缀成本。
3）Leverage Efficiency：把验证过的工作流封装为 skills、plugins、Mini Apps，使能力跨任务复利；但作者同时给出“Holding-Cost Paradox”（持有成本悖论）：资产需要维护，Λ_c<1 会侵蚀组合效率，因此不是封装得越多越好。

三、验证层：用同一 M4 checkpoint、冻结 verifier、每个 harness 走原生默认配置，在 230 任务上做八 harness 横向对比（Section 6.5，Table 15、Figure 26）；再做跨代际、跨模型家族迁移（M3.1-Flash、DeepSeek-V4.1-Flash-1017、M4，Section 6.4）与交叉验证/kernel regression 趋势分析（Section 6.3），以区分“随模型进步会被吸收的 shim”和“结构性收益”。

四、可疑/需核对之处：Eq. (7)、Eq. (11)、Eq. (13)、Eq. (18) 在证据中只有碎片，完整定义（尤其 A_task、ρ、τ、γ、Y、Λ_c 的精确含义与约束）必须回 Section 2 与 Table 1/Table 2 确认；此外“非对称协同”的具体调度策略（何时派发 worker、如何路由到 Flash 档）在证据中只到 Section 4.4 的指涉层级，细节缺失。

Q4: 论文做了哪些实验？

根据证据可确认的实验设计如下（细节以 Section 编号指涉，未读到的部分明确标注为缺口）。

1）主实验：八 harness × 230 任务，单一 M4 checkpoint，冻结 verifier，每个 harness 使用其原生默认配置（Appendix D.2；Table 15；Figure 26）。这是本文的核心受控比较，目的不是比能力而是比“同等能力下的成本结构”。记录量包括 score、raw candidate tokens、weighted cost τ、requests N、retries r，据此计算 Q、RPS、RtPS（Eq. 18）。

2）跨代际、跨家族迁移实验（Section 6.4）：把 harness 收益在 M3.1-Flash、DeepSeek-V4.1-Flash-1017、M4 上复测，回答“哪些 harness 投资是结构性的、哪些会随模型变强被吸收”。这是本文方法论上最有价值的设计之一，因为它把 harness 优化从“对某个 checkpoint 过拟合”中区分出来。

3）趋势分析（Section 6.3）：交叉验证 + kernel regression，用于刻画效率随任务属性（难度/规模，具体自变量在证据中未明示，需核对）变化的曲线，而不是只报均值。

4）消融/对照机制：
- prefix-window freezing：度量工具更新后前缀的字节一致性（结论中给出 100% byte-identical prefixes after tool updates）；
- lossless argument repair 等本地模型纠错 shim：作为“会被模型进步吸收”的反例对照；
- coordinator–worker 协同：K=1 的 floor cost 对照（Table 9），以及 worker 路由到 Flash 档的成本效应（Section 4.4）；
- pre-delivery verification：验证带来的 ρ 增益 vs τ 成本的权衡（Table 16 汇总层间 trade-off）。

5）多层权衡分析（Section 8.1，Table 16）：显式列出三层之间的相互拉扯，属于分析性“实验”，不是新跑分。

6）指标与测量基建：Table 1（分层效率指标）与 Table 2 被 Discussion 列为“应接入每次客户端发布门禁”的对象，说明论文把指标本身当作可交付基础设施。

7）缺口：证据中没有给出 230 任务 suite 的构成、来源、难度分布、verifier 类型与部分分规则；没有给出八个 harness 的完整名单与版本；没有给出人工注意力成本的实际测量方式（Discussion 提到需要 “calibrating converted attention against instrumented…” 被截断，暗示当前注意力成本是折算而非直接仪表化测量）。这些都需要回原文 Appendix D.2、Table 15 与 Section 3.2 补齐。

Q5: 发现了什么实验现象？

以下按“现象—反直觉点—张力”组织，均为证据可支持或明确标注推断。

1）分数收敛而成本发散（核心现象）。同一 M4 checkpoint 下，前六名 harness 落在 56.87%–58.18%，极差仅 1.31 个百分点；但单任务原始候选 token 从 20.68M 到 48.23M（约 2.3 倍），八个 harness 全样本相差 2.8 倍。反直觉之处在于：能力榜上几乎并列的系统，经济性上差别巨大，说明“分数”这一单一维度几乎不携带成本信息。

2）Pareto 前沿的空位。论文断言“没有任何 harness 在更高分且更少 token 上优于 MiniMax Code”，即 MiniMax Code 位于质量–成本二维 Pareto 前沿；相对 Claude Code，raw token 减少 57.1%，加权成本 τ 减少 55.1%（注意两个数字不同：加权成本降幅略小于原始 token 降幅，暗示存在某些成本项未被 token 削减等比例覆盖，例如固定前缀或请求次数相关成本；此为合理推断，需核对加权定义）。

3）层级间的方向性张力（Section 8.1 明确列出）：
- 预交付验证：只有在质量增益 ρ > token 成本 τ 时才划算；跳过验证省下的机器 token 会以人类返工（A_task 上升、Y 下降）的形式回流。
- 委派与隔离：把任务下沉到隔离 session 能压缩 coordinator 上下文与人的切换成本 A_recap，但每个 worker 首轮都要付自己的静态前缀、吃不到 coordinator 的缓存，除非把 worker 流量路由到 Flash 档模型。这是一个“并行度换缓存命中率”的明确负向机制。
- 压制提问：提高 γ（减少打断）有意图漂移风险，压低 Y，因此 Eq. (7) 的两个因子必须联读，单看加速比会高估收益。
- 能力资产腐坏：插件与指令文件不维护会 rot，Λ_c<1 使 Eq. (11) 的组合效率下降，出现“持有成本悖论”——越多的可复用资产未必越高效。

4）Amdahl 式上限（形式化层面的现象）。G_att 以 amplification × retention 分解，且在 Y 不变时上界为 1/γ0，意味着减少人工干预带来的加速存在理论上限；这解释了为什么单纯“少问用户”无法持续放大效率，必须同时保住 Y。

5）跨模型迁移的定性结论（Section 6.4 + Conclusion）：修补本地模型错误的 shim（如 lossless argument repair）会随模型变强被吸收，属于一次性收益；而约束二次方上下文账单的机制（prefix-window freezing，工具更新后 100% 字节一致前缀）跨代际、跨家族仍然有效。这是“哪些 harness 投资可持续”的最重要经验结论。

6）架构的 floor cost（Table 9）。K=1 时 coordinator 是纯 token 与轮次开销；这说明协同架构的收益是规模依赖的，在小任务量下是净负。这一负结果对实际部署决策很关键。

7）模型路由的质量代价。证据片段提到 “dropping quality to 0.654, whereas M4 solo remains the complementary regime for tightly coupled single-thread frontier work”，表明把 worker 路由到较弱档模型会带来质量下降到 0.654 的代价，而紧耦合的单线程前沿工作仍应由 M4 solo 承担（推断：0.654 对应某个被降级配置的分数，具体口径需核对）。这是一个明确的能力–成本权衡负结果。

8）指标间的张力：Q 用部分分 q_i 与二值接受 z_i 双轨记录，RPS/RtPS 分列请求效率与重试效率；论文引入 RtPS 本身就承认“高分可能是靠大量重试换来的”，即分数与请求经济性之间存在潜在背离。证据未给出具体 RtPS 数值，缺口需补。

9）测量缺口：作者明确不报告经验 Λ_c 值，因为 Δ_c 是反事实量，naive before-and-after 不可用；这等于承认“可复用能力的复利效应”在本文中未被定量证实，只是建模与定性论证。这一点应被视为本文最重要的证据边界。

Q6: 有什么可以进一步探索的点？

论文在 Discussion 中给出五条具体扩展（片段仅完整保留第 1 条，其余被截断，需回原文 Section 8 补齐），并结合自身 limitation 可整理为以下方向。

1）把效率指标接入发布门禁（论文明确的第一条）：把 Table 1 的逐层效率指标与 Table 2 直接接入每次客户端发布门禁，使“效率回退”像测试失败一样阻断发布。这是把研究结论制度化的最关键一步。

2）注意力成本的仪表化标定（论文明确，片段截断）：需要 “calibrating converted attention against instrumented…”，即用可观测的开发者行为数据去校准当前的注意力折算系数，而不是依赖假设。这是本文“human attention tax”论点最薄弱的实证环节，也是最值得跟进的方向。

3）配对反事实的 Λ_c 测量（论文明确列为 open next step）：需要有配对反事实设计来测可复用能力资产的真实复利系数，解决“Δ_c 是反事实量、naive before-and-after 不可用”的方法论障碍。

4）三层权衡的联合优化：Section 8.1 指出 token、attention、leverage 三层会相互拉扯（验证成本 vs 返工、隔离 vs 缓存命中、少提问 vs 意图漂移、资产复利 vs 腐坏），因此需要把 Eq. (7)、Eq. (11)、Eq. (13) 合成一个可求解的调度/配置问题，而不是逐层局部优化。

5）模型路由与协同拓扑的细化：证据显示 worker 路由到 Flash 档会带来质量下降到 0.654 的代价，且 K=1 时 coordinator 是纯开销，因此“何时派发 worker、派给哪一档模型、如何共享前缀缓存”构成一个明确的组合优化空间；Section 4.4 只是初步答案。

6）跨模型家族的 harness 可移植性：Section 6.4 已做 M3.1-Flash、DeepSeek-V4.1-Flash-1017、M4 的迁移，但结论是定性的（shim 被吸收、上下文账单约束持久）。可进一步做成“harness 投资的可迁移性预测器”，在新模型发布前预判哪些机制仍有效。

7）verifier 与价值代理的改进（来自 Limitations）：W 只计 verifier 接受任务（w≡1），不等价经济价值，也不等价人类基线完成时间（跨维护者 5–18 倍方差），Eq. (13) 因此受限。可探索把经济价值或人类工时纳入目标函数，或至少报告敏感性分析。

8）可复用资产的维护成本建模：Lopopolo (2026) 的“rot”观察加上 Λ_c<1，提示需要给 skills/plugins 建立生命周期与折旧模型，回答“何时应删除一个技能”。这是一个几乎空白的方向。

9）跨领域推广（推测）：三层框架本身不依赖 coding 场景，可迁移到 research agent、data analysis agent、AI-for-science 流水线；但 230 任务 suite 与 verifier 都是 coding 导向，跨域迁移需要重新设计质量门。

Q7: 总结一下论文的主要内容

论文的论证主线是“重新定义 agent 的效率问题，并用一个受控实验证明 harness 是效率的主导变量，再以三层工程化实现达到 Pareto 前沿”。

第一步，作者挑战领域默认假设：harness 被视为模型的薄封装，真正的科学在训练侧。反驳方式是受控实证：固定同一个 M4 checkpoint，在 230 个任务上跑八个主流 coding harness，每个用原生默认配置、冻结 verifier。结果形成全文的核心张力——前六名分数落在 56.87%–58.18%（极差 1.31 个百分点），但单任务原始候选 token 从 20.68M 到 48.23M，八个 harness 全样本相差 2.8 倍。作者由此提出分工判断：模型决定能力上限（能不能做完），harness 决定效率（做完要花多少）。

第二步，作者指出仅优化机器成本是错误的，因为最终付费的是人。一个靠少问、少验证来省 token 的 agent，会把成本转成“human attention tax”：开发者要开多个窗口监督、反复重述意图、在会话间 recap。因此目标函数必须是 whole-system efficiency：在非劣质量门（non-inferiority gate）下，单位稀缺资源换取的被接受工作量，资源分三层——Token（机器 token）、Attention（人的注意力）、Leverage（可复用能力）。这个定义的方法论意义在于：不允许用降质换便宜，从而排除“少做事所以更便宜”的伪优化。

第三步是形式化。证据保留的关键片段包括：注意力增益 G_att(h1|h0;m) = (E1/E0)·(γ1/γ0)·(Y1/Y0)，即 amplification × retention，且在 Y 不变时以 1/γ0 为上界（Amdahl 1967 类比）；组合效率 Eq. (11) 以乘积形式处理多层能力，其中 Λ_c<1 的会腐坏资产会拉低整体；评测用 Eq. (18) 的 Q、RPS=Στ_raw/ΣN、RtPS=Σr/ΣN，同时记录部分分 q_i 与二值接受 z_i。作者明确拒绝报告经验 Λ_c，理由之一是 Δ_c 是反事实量，naive before-and-after 不可用。

第四步是技术主线。Token 层针对“quadratic context re-reading”：核心是 prefix-window freezing，使工具输出更新后上下文前缀仍 100% 字节一致从而命中缓存，避免每轮重读全量上下文；同时把 pre-delivery verification 当作成本–质量权衡（只有 ρ 增益大于 τ 成本才做）。Attention 层采用非对称模型协同：单 coordinator 线程 + 多个隔离 task session，用一条协调线程替代 K 个并行会话以消除跨会话切换 A_recap 并提升 γ，同时把 worker 流量路由到 Flash 档以缓解每个 worker 各自的静态前缀与首轮缓存缺失问题；代价被显式承认——K=1 时 coordinator 是纯开销（Table 9 的 floor cost），下沉任务会限制协调者上下文。Leverage 层把验证过的工作流封装成 skills、plugins、Mini Apps，使能力跨任务复利；但作者同时提出“Holding-Cost Paradox”：资产不维护会 rot（Lopopolo, 2026），Λ_c<1 会侵蚀组合效率，所以封装不是越多越好。

第五步是实验主线。主结果是 MiniMax Code 位于 Pareto 前沿：质量与 Claude Code 持平，raw token 减少 57.1%，加权成本 τ 减少 55.1%，且没有任何 harness 在“更高分 + 更少 token”上同时胜出；以 MIT 许可开源。支撑性实验包括：230 任务八 harness 对比（Section 6.5，Table 15，Figure 26）；跨代际、跨家族迁移（M3.1-Flash、DeepSeek-V4.1-Flash-1017、M4，Section 6.4）；交叉验证与 kernel regression 趋势分析（Section 6.3）；K=1 的协同 floor cost 对照（Table 9）；层间 trade-off 汇总（Section 8.1，Table 16）。

第六步是结论层面提炼的三条经验原则：其一，Harness Cost Gap——一旦多个系统都能解题，模型定能力上限、harness 决定 2–3 倍成本差，且跨模型依然存在；其二，投资可分两类——修补本地模型错误的 shim（如 lossless argument repair）会随模型进步被吸收，约束二次方上下文账单的机制（prefix-window freezing）跨代际跨家族持续有效；其三，可复用能力存在持有成本悖论——skills/plugins/Mini Apps 能复利，但不维护会腐坏，净效应符号取决于 Λ_c。

第七步是边界。Limitations 明确六条边界（证据仅完整保留前两条开头）：verifier 与价值代理问题（W 只计 verifier 接受任务，不等价经济价值，人类基线完成时间跨维护者与承包商有 5–18 倍方差，Eq. (13) 因此受限）；注意力成本目前是折算而非仪表化测量；Λ_c 未被经验测量；跨域（非 coding）未验证；230 任务 suite 的代表性未讨论；加权成本 τ 的权重来源需核对。Discussion 进一步给出五条扩展，第一条即把分层效率指标接入发布门禁。

整体上，这篇论文的贡献不在单个技巧，而在“把 harness 当作可测量、可建模、可制度化的效率工程对象”，并用跨模型迁移实验区分了哪些优化是结构性的、哪些是一次性的。其最大脆弱点是人类注意力成本与可复用能力复利这两层目前仍主要靠建模与定性论证，而非直接测量——作者自己也把 Λ_c 与注意力标定列为 open next steps。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与画像中的 agent 方向（权重 0.10）直接相关：本文是 agent harness 效率的系统性研究，提出可复用的度量框架（Q/RPS/RtPS、分层效率指标），可用于评估任何 agent 系统的 unit economics。

## 基本信息

- 作者：MiniMax Code, :, Bowen Mao, Canyu Cai, Chenhao Zhang, Chunfu Zhou, Dian Li, Dongyang Lian, Fanjing Luo, Guang Zheng, Hanyu Wang, Haotian Long, Hezijian Xiao, Honglin Wang, Hongyan Li, Jiachen Yu, Jiahao Zheng, Jue Dong, Junjie Yan, Kewei Li, Li Xiong, Lirui Wang, Minlong Zhou, Peng Yu, Qihua Han, Qiyue Sun, Shijie Xie, Shuangyuan Wang, Sijie Tong, Tao He, Wenhui Gu, Xiaojie Wu, Xiaoyu Que, Xihao Song, Yan Zhang, Yixuan Diao, Yonghong Duan, Yuan He, Yuan Li, Yuping Guo, Yuting Tao, Zhen Wang, Zhixuan Li, Zijie Han
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.SE, cs.AI
- 日期：2026-12-08
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.13801v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成主要依据 PDF 语义检索命中的 Introduction、Conclusion、Discussion、References 片段与 field_evidence_map 对应锚点，并核对了 heuristic_draft 中存在的断裂/错位内容（如把 WebArena 参考文献误作 core_method、把公式碎片误作 research_background），对证据不足处（Related Work 正文、八个 harness 名单、230 任务 suite 构成、Eq. 完整定义、0.654 指标口径）已在对应字段标注需回原文核对。
