---
user_id: "cheng tan"
paper_id: 24614
arxiv_id: "2612.14010v1"
title: "Improving the Improver: Does Recursive Harness Improvement Emerge in Web Search Agents?"
publish_date: "2026-12-08"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.14010v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.14010v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-14T00:21:48"
---
# Improving the Improver: Does Recursive Harness Improvement Emerge in Web Search Agents?

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：recursive harness improvement · web search agents · creator-executor co-evolution · automatic harness optimization

## 一句话总结

论文在三个网络搜索基准和三个基座模型上检验网络搜索 agent 是否会出现递归 harness 改进（RHI），发现演化后的 creator 能超过初始 creator，但改进逐代波动而非累积，严格意义上的 RHI 尚未可靠出现。

## 摘要

> Recent advances in automatic harness optimization have enabled agents to improve not only their task-solving harnesses but also the mechanisms that improve them. However, whether autonomous evolution can achieve Recursive Harness Improvement (RHI), where each generation becomes a better harness improver than its predecessor, remains unclear. We investigate this question in web search agents. We develop an autonomous creator-executor co-evolution framework in which both roles share a fixed base model, and introduce a generation-wise evaluation protocol that measures each creator's harness-improving capability under identical conditions. Experiments across three web search benchmarks and three base models show that evolved creators can surpass the initial creator, but their gains fluctuate across generations rather than accumulating, a difference that first-versus-last comparisons overlook. Co-evolution yields executors that retrieve evidence more precisely than fixed-creator optimization, yet whether continued creator evolution helps is task-dependent, and executor gains do not accelerate. Trajectory analysis further shows that effective creators build compact, measurement-centred harnesses but attribute edits only within individual rounds. These findings suggest that autonomous evolution of web search agents remains far from reliably achieving RHI.

Q1: 这篇论文试图解决什么问题？

1）【问题定位】论文要解决的核心是一个二阶优化问题，它不同于“再设计一个更强的搜索 agent harness”：它追问“改进 harness 的能力本身能否被改进并累积”。一阶问题是 executor 在给定 harness 下的任务表现，二阶问题是 creator 提出有效 harness 修改的能力。RHI 的严格定义要求每一代 creator 都比前一代更会改进，而不是最终某一代碰巧取得更高分。2）【现实动机】LLM agent 的表现不仅取决于基座模型，还取决于 harness，包括工具编排、执行流程、记忆和验证机制；网络搜索还需要 query planning、迭代检索、跨源证据综合和来源验证。手工设计 harness 成本高，自动 harness 优化因此兴起，creator–executor 框架让 creator 根据 executor 的 traces 和反馈提出修改。3）【关键缺口】已有自动优化工作主要报告任务性能提升，较少把“creator 的改进能力”作为随代际变化的因变量；常见的 first-vs-last 比较只能说明最终是否更好，无法区分一次性收益、逐代累积收益和中间代际的回退。论文据此提出 generation-wise evaluation protocol。4）【研究问题】RQ1：演化后的 creator 是否比初始 creator 更会改进 harness；RQ2：creator–executor 共演化是否让 executor 更好，且改进是否加速；RQ3：有效 creator 的行为和修改模式是什么。5）【隐含假设与难点】RHI 的测量需要把 creator 能力与 executor 当前状态解耦，因此要用同一参考 harness（参考 harness）、同一任务条件和同一评测预算来比较不同代 creator；否则 executor 的初始差异、任务难度和评分噪声会污染结论。另一个难点是“改进”的归因：单轮编辑的局部收益可能被跨轮副作用抵消，导致代际曲线非单调。6）【论文立场】作者给出偏负面的结论：演化 creator 能超过初始 creator，但增益不持续累积，因而严格意义上的 RHI 尚未可靠出现；代际数不是可靠的 scaling 轴，停止时机因任务而异。

Q2: 有哪些相关研究？

1）【LLM agent 的 harness 工程】论文把 harness 视为非参数化配置，涵盖 context、interface、orchestration、state management 四个子空间；相关研究关注工具编排、执行工作流、记忆、验证机制等对 agent 行为的影响。网络搜索 agent 是典型场景，因为其任务需要查询规划、迭代检索、跨源证据综合与来源验证，harness 设计对最终答案的证据覆盖和搜索成本影响很大。2）【自动 harness/工作流优化】论文明确提到，近期研究探索了更广的 harness 优化空间，包括 workflows 和 agent configurations，但这些方法主要聚焦于提升搜索 agent 的任务性能。本文与它们的区别在于因变量：重点在于“连续多代 creator 是否成为更好的 harness 改进者”，而不是只问“优化后 executor 是否更强”。合理推断，这一脉络与 prompt/program 自动优化、agent workflow search、self-refine 类方法有亲缘关系，但论文的评测对象是改进机制本身。3）【creator–executor 与自改进】creator–executor 框架把下游执行与上层修改分离；executor 产生 traces 和分数，creator 据此修改 harness。相关研究还包括 self-improving agents、meta-optimization、co-evolution 等。本文的 RHI 概念接近递归自我改进的受控版本：基座模型冻结，只允许 harness 演化，从而把“模型能力增长”与“改进机制增长”分开。4）【网络搜索基准】论文使用 BrowseComp-Plus、DeepSearchQA、WideSearch 三个基准，对应不同任务形态与指标：BrowseComp-Plus 看 Accuracy、Evidence Recall、Search Calls；DeepSearchQA 看 F1、Precision、Recall、All Answers Correct、Fully Incorrect、Correct with Excessive Answers；WideSearch 看 Item-level F1、Row-level F1、Success Rate。相关研究通常在这些基准上比较 agent 的答案质量与检索效率，本文额外关注代际改进曲线。5）【评测方法论】与“固定任务上比较最终分数”的常规做法不同，本文采用 generation-wise protocol，把每个 creator 放在同一参考 harness 和相同条件下评测，并关注重复的跨代增益与总体增益。相关文献中的首尾对比、单次优化报告、以及缺少 held-out 任务的设定，都是本文试图修正的评价缺口。

Q3: 论文如何解决这个问题？

1）【形式化】论文把 harness 定义为非参数化配置，harness space 为 H={H∈C×I×O×S | Valid(H)}，其中 C、I、O、S 分别是 context、interface、orchestration、state management 的配置空间；Valid(H) 表示满足系统约束。Harness 优化只搜索该空间，不修改基座模型参数。2）【creator–executor 系统】最小系统包含两个角色：executor 执行下游任务并产生 execution traces；creator 利用 traces 和任务反馈提出 harness 修改。二者共享同一个基座模型 M，且 M 的参数在整个演化过程中冻结。第 t 代表示为 C_t=(M,H_Ct)、E_t=(M,H_Et)；creator 可以修改 executor 的 harness，也可以修改自己的 harness，因此系统既能演化任务解决行为，也能演化“产生未来改进”的能力。3）【共演化循环】Algorithm 1 先执行并评估初始 executor E0，收集所有报告指标的 traces 与分数；每一代 creator C_t 先更新 executor harness，随后 executor 在新 harness 下执行任务并产生新的 traces 与分数，作为下一轮 creator 更新的反馈。由于 creator 也能改自身 harness，改进机制本身进入演化循环。可见片段没有完整展开更新顺序的每一步，但“creator 同时可改两个 harness”是其与固定 creator 优化的关键区别。4）【逐代评测协议】作者不让不同代 creator 在各自演化后的 executor 状态上比较，而是让它们面对同一个参考 harness（参考 harness），在相同任务与条件下评测，从而把差异归因于 creator 的 harness-improving capability。RQ1 用 Q_x(C_t;k) 在 meta-test split 上跨代测量该能力；k 是评测中允许的改进预算/轮数（具体定义需回原文确认）。分析重点是重复的跨代增益和总体增益，而不是只看 first vs last。5）【RQ2 与 RQ3】RQ2 比较不同优化设置下的逐代 executor 表现 r_bar_xt(k) 和改进加速度 a_xt(k)，并同时在演化任务与 held-out test tasks 上评估；RQ3 对共演化轨迹做定性分析，归纳 creator 的修改行为。这样设计把“能力是否提升”“提升是否加速”“为什么提升/不提升”分开。6）【设计权衡】冻结基座模型隔离了模型参数变化，使 harness 成为唯一自变量；共享同一模型避免 creator 与 executor 能力不一致带来的混淆；三个基准和三个模型用于外部效度。代价是 RHI 的结论被限制在非参数化 harness 空间和固定模型设定内，不能直接外推到模型参数也会更新的自我改进系统。

Q4: 论文做了哪些实验？

1）【实验对象】论文在三个网络搜索基准上评估：BrowseComp-Plus、DeepSearchQA、WideSearch；跨三个基座模型：DeepSeek-V4.1-Flash、GPT-6 Luna、Claude Haiku 5.5。每个共演化实验中 creator 与 executor 共享同一基座模型，符合自改进设定；所有实验使用 DeepSeek-V4.1-Flash 作为 LLM judge。所有 harness 优化实验运行 K=8 代。2）【任务级指标】BrowseComp-Plus 报告 Accuracy、Evidence Recall、Search Calls；DeepSearchQA 报告 F1、Precision、Recall、All Answers Correct、Fully Incorrect、Correct with Excessive Answers；WideSearch 报告 Item-level F1、Row-level F1、Success Rate。完整性/诚实性评估采用 LLM-as-a-judge，prompt 在 Appendix A。3）【研究问题级评测】RQ1 在 meta-test split 上测量各代 creator 的 harness-improving capability Q_x(C_t;k)；RQ2 在演化任务和 held-out test tasks 上比较逐代 executor 表现 r_bar_xt(k) 与改进加速度 a_xt(k)，并对比不同优化设置（至少包括固定 creator 优化与 creator–executor 共演化）；RQ3 对共演化轨迹做定性分析，识别有效 creator 的行为与修改模式。4）【比较与拆分】论文区分 evolution split、adaptation split 与 held-out test split，用于检查增益是否只是对演化任务的过拟合。结果片段显示，BrowseComp-Plus 上 adaptation-split 的增益能转移到 held-out 任务，C8 在两个 split 上准确率相同，证据召回和搜索调用下降在 test split 略大；DeepSearchQA 与 WideSearch 未显示同样的转移。该对比是论文“任务依赖”结论的关键证据。5）【效率与证据质量】除答案指标外，论文专门报告 Search Calls 和 Evidence Recall，以区分“搜得更少”与“搜得更准”。结果片段显示，两种 co-evolution 设置使用更少搜索调用，同时把 evidence recall 提到 92.2 和 92.0；作者据此论证 co-evolved executor 不是单纯减少检索，而是更精确地定位支持证据。6）【消融/分析维度】可见片段没有完整列出所有消融，但从实验组织看，至少有：固定 creator 与共演化 creator 的对比、不同代际、不同基准、不同基座模型、演化任务与 held-out 任务的对比、答案质量与证据召回/搜索成本的对比。轨迹分析是定性补充，用于解释代际曲线为何不累积。

Q5: 发现了什么实验现象？

1）【严格 RHI 未出现】演化后的 creator 能超过初始 creator，说明共演化确实能产生更强的改进者；但增益随代际波动，而不是逐代累积。也就是说，某些代 creator 更好，某些代回退，最终“某代更好”不等于“每代都更好”。2）【首尾对比会误导】论文反复强调 first-versus-last comparisons 会掩盖中间代际的回退与波动。若只看第 0 代与第 8 代，可能得出“演化有效”的结论，但逐代曲线显示改进能力没有稳定上升；这是对常见评估范式的直接方法论批评。3）【共演化 executor 的证据检索更精确】与固定 creator 优化相比，co-evolution 的 executor 使用更少 search calls，同时 evidence recall 达到 92.2 与 92.0。作者据此指出，共演化让检索更聚焦于支持证据，并非单纯让 agent 少搜索；这是“效率—证据质量”之间的正向协同，而非简单 trade-off。4）【继续演化 creator 的收益任务依赖】是否继续让 creator 演化，在不同任务上结论不同；executor 的增益没有加速。代际数不是可靠的 scaling axis，最佳停止点因任务而异，因此“能不能继续演化”与“该不该继续演化”是两个问题。5）【迁移不均衡】BrowseComp-Plus 上 adaptation-split 增益可转移到 held-out 任务，C8 在两个 split 上准确率相同，证据召回与搜索调用下降在 test split 略大；但 DeepSearchQA 与 WideSearch 没有同样的转移。这说明 RHI 的收益高度依赖任务结构、指标和评测分布，不能用单一基准外推。6）【有效 creator 的行为模式】轨迹分析显示，有效 creator 倾向于构建紧凑、measurement-centred 的 harness，而不是不断堆叠复杂模块；但它们的编辑归因只发生在单个 round 内，缺少对跨轮副作用的建模。这解释了为什么单轮看有效的修改，累积到多代后可能互相抵消。7）【指标间张力】答案准确率、证据召回、搜索调用、F1/Precision/Recall 等指标并不总是一起改善；某些设置可能提高证据覆盖但未必提高最终答案，或减少搜索但牺牲召回。论文用多指标设计暴露了这些张力，而不是只报告单一总分。8）【负结果的价值】论文没有宣称“RHI 不可能”，而是给出严格定义下的否定性证据：当前自主演化远未可靠实现 RHI。这个负结果把问题从“能否自动优化”推进到“改进能力能否可重复地自我提升”，并指出跨轮信用分配是核心瓶颈。

Q6: 有什么可以进一步探索的点？

1）【跨轮信用分配】论文把“creator 只在单轮内归因编辑”视为 RHI 失败的可能原因。后续可以给 creator 增加跨轮记忆：记录每次 harness 修改、对应任务分布、短期收益与长期副作用，用反事实重放或消融来估计某次编辑在多代后的净效应。2）【长程评测与停止准则】当前 K=8 可能不足以观察累积效应；未来应测试更长代际，并设计基于 held-out 任务的 early stopping、代际增益显著性检验、以及“继续演化的边际收益”估计。代际数不应默认作为 scaling axis。3）【RHI 指标本身】除了 Q_x(C_t;k) 和逐代曲线，可以引入单调性、改进加速度、area-under-generation-curve、regret to best creator、跨任务方差等指标；把“某代更好”与“改进能力更好”更严格地区分。4）【多 creator / 群体演化】单链共演化容易陷入局部循环；可以探索 creator 种群、并行分支、进化算法或 bandit 选择，让不同改进策略竞争，并显式保留“改进改进者”的元层级。5）【更好的归因机制】让 creator 对 harness 修改做因果标记：改的是 context、interface、orchestration 还是 state；预期影响哪些指标；如何验证副作用。把“编辑日志”变成可审计的版本化 harness。6）【评测鲁棒性】使用多 judge、人工一致性检查、隐藏测试集、动态 web 环境和 contamination 检测；尤其要避免 judge 与被测模型同族带来的偏差。论文使用 DeepSeek-V4.1-Flash 作为统一 judge，后续应做 judge 消融。7）【跨任务与跨领域迁移】把 RHI 检验扩展到 coding agents、science agents、computer-use agents 等；不同任务的反馈密度、验证成本和副作用结构不同，可能决定 RHI 是否出现。对 AI-for-science，长周期实验设计和工具编排可能更需要跨轮信用分配。8）【理论与安全】RHI 接近递归自我改进的受控实验；后续需要讨论固定点、收益递减、错误累积、以及自修改 harness 的沙箱与验证机制。若 creator 能改自身 harness，必须防止评测规避、奖励 hacking 和不可审计的修改。

Q7: 总结一下论文的主要内容

1）【研究问题】论文问的是：在自动 harness 优化中，改进 harness 的机制本身能否随代际变强，即 Recursive Harness Improvement（RHI）。严格定义下，每一代 creator 都应比上一代更会改进 harness，而不是最终某一代碰巧取得更高分。作者把这个问题放在网络搜索 agent 中，因为该场景的 harness 涉及查询规划、迭代检索、跨源证据综合和来源验证，手工设计成本高，自动优化空间大。2）【框架】论文把 harness 定义为非参数化配置，形式化为 H={H∈C×I×O×S | Valid(H)}，四个维度是 context、interface、orchestration、state management。系统由 creator 与 executor 两个角色组成，共享同一个冻结基座模型 M；第 t 代 C_t=(M,H_Ct)、E_t=(M,H_Et)。executor 执行搜索任务并产生 traces 与分数，creator 据此修改 executor harness；由于 creator 也能修改自身 harness，系统不仅优化任务行为，也优化“未来提出改进”的能力。这与固定 creator 优化形成对照：后者只能改进 executor，creator 的改进能力有上限。3）【评测协议】论文的核心方法论是 generation-wise evaluation：不让不同代 creator 在各自演化后的 executor 上比较，而是让它们面对同一参考 harness（参考 harness），在相同任务与条件下测量其 harness-improving capability Q_x(C_t;k)。这样可以把 creator 能力与 executor 状态解耦。作者强调看重复的跨代增益和总体增益，而不是 first-vs-last；后者会掩盖中间代际的回退。RQ2 进一步比较逐代 executor 表现 r_bar_xt(k) 与改进加速度 a_xt(k)，并在演化任务和 held-out 任务上检验迁移；RQ3 用轨迹分析归纳 creator 的行为模式。4）【实验】实验覆盖三个网络搜索基准——BrowseComp-Plus、DeepSearchQA、WideSearch——和三个基座模型——DeepSeek-V4.1-Flash、GPT-6 Luna、Claude Haiku 5.5；creator 与 executor 同模型，所有实验 K=8 代，统一用 DeepSeek-V4.1-Flash 做 LLM judge。任务指标包括 Accuracy、Evidence Recall、Search Calls、F1、Precision、Recall、All Answers Correct、Fully Incorrect、Correct with Excessive Answers、Item-level F1、Row-level F1、Success Rate 等；完整性评估用 LLM-as-a-judge。实验还区分 evolution、adaptation 与 held-out test split，以检查增益是否只是对演化任务的过拟合。5）【发现】第一，演化后的 creator 能超过初始 creator，说明共演化并非无效；但增益随代际波动，不呈现累积趋势。第二，首尾对比会误判：最终代更好可能来自某次偶然跃升，而非每代都更好。第三，co-evolution 的 executor 比固定 creator 优化更精确地检索证据：搜索调用更少，evidence recall 达到 92.2 与 92.0；作者强调这是“搜得更准”，并非单纯“少搜”。第四，继续演化 creator 是否有帮助取决于任务，executor 增益没有加速；代际数不是可靠 scaling axis，最佳停止点因任务而异。第五，迁移不均衡：BrowseComp-Plus 上 adaptation-split 增益可转移到 held-out 任务，C8 在两个 split 上准确率相同，证据召回与搜索调用下降在 test split 略大；DeepSearchQA 与 WideSearch 没有同样转移。第六，轨迹分析显示有效 creator 构建紧凑、以度量为中心的 harness，但只在单轮内归因编辑，忽视跨轮副作用。6）【解释与结论】作者把“单轮归因”视为 RHI 未出现的关键机制：creator 能看到某次修改在当前轮的收益，却看不到它在后续轮次中与其他修改的交互和副作用，因此多代累积后收益被抵消。结论是：在严格定义下，网络搜索 agent 的自主演化尚未可靠实现 RHI；演化 creator 可以更好，但“更好”不稳定、不累积、且任务依赖。实践含义是，启用 creator 演化与决定何时停止同样重要；研究含义是，需要让 creator 在更长的时间跨度上评估自己的历史编辑，才可能走向 RHI。7）【边界】论文的负结果限定在非参数化 harness、固定基座模型、三个搜索基准和 K=8 代；不能外推为“RHI 永不可能”。评测还依赖参考 harness、任务分布、LLM judge 和指标选择；模型版本与计算成本在可见片段中不完整，复现前需核对。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与 agent harness engineering、automatic agent optimization 直接相关：论文把“优化器本身能否被优化”作为因变量，而不是只报告任务分数。

## 基本信息

- 作者：Yi Lu, Jinglan Yang, Yuyi Ao
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CL, cs.AI, cs.IR
- 日期：2026-12-08
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.14010v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 PDF 语义检索命中的 Introduction、Method、Results 与 Conclusion 片段，并对表格残片、缺失的附录细节和模型版本信息做了显式保守处理。
