---
user_id: "cheng tan"
paper_id: 24981
arxiv_id: "2612.22663v1"
title: "Do We Need Specialized Prompt Optimizers Anymore? A Prompt Harness for Turning Coding Agents into Prompt Scientists"
publish_date: "2026-12-14"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.22663v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.22663v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-19T23:03:47"
---
# Do We Need Specialized Prompt Optimizers Anymore? A Prompt Harness for Turning Coding Agents into Prompt Scientists

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：prompt optimization · coding agent · evaluation budget · validation racing

## 一句话总结

论文提出 PS-Harness：把未经修改的现成 ReAct 编码智能体放进一个只提供标准文件与 shell 工具、但由结构性长度门、配对微批筛选、顺序验证竞赛三道门控约束的沙箱执行环境，并在 HotpotQA、IFBench、PUPA 三个基准、17 组同模型配置、Beval∈[50,500] 的紧预算下，实证回答“是否还需要专用提示优化器”这一问题，结论是：在受约束的执行环境中，通用编码智能体可以匹配甚至超过 MIPROv2、TextGrad、GEPA 等专用优化器，同时严格遵守预算上限并产出更紧凑的指令。

## 摘要

> 摘要的主线是一个迁移式提问加上一个执行环境：① 传统自动提示优化依赖为指令空间专门设计的搜索算法，论文要问在受限评估预算（dec bounded evaluation budgets）下，一个只配备标准文件与 shell 工具的 off-the-shelf coding agent 能否取代专用优化器。② 作者先做失效模式审计：现有方法呈现互补性失效——专用优化器经常超出评估预算上限，并让 prompt 不断膨胀；而没有约束的编码智能体则会对训练 trace 过拟合，并把敏感样本原样抄进 prompt。③ 为此提出 PS-Harness（Prompt Scientist-Harness），一个轻量执行环境，用三类机制约束现成编码智能体：结构性长度约束（structural length constraints）、配对微批筛选（paired micro-batch screening）、顺序验证竞赛（sequential validation racing）。④ 实验覆盖 17 组 matched-model 配置，涉及三类任务：多跳问答（HotpotQA）、程序化指令遵循（IFBench）、隐私脱敏（PUPA）。⑤ 关键结论：专用优化器在至少 15/17 个设置中超出 Beval，原因是未计量的 grounding probes 与外层验证检查；无正则化的更新把 prompt 膨胀到最高 2,329 词，增加服务成本；而 PS-Harness 在紧预算下匹配或超过专用优化器，同时强制满足预算合规、产出紧凑指令。（注：摘要原文被双栏 OCR 打散且末尾截断，上述为按语义重组的版本；“最高 2,329 词”之后的 serving 与成本论断在片段中被截断，只能确认其提到“increasing serving...”的趋势。）

Q1: 这篇论文试图解决什么问题？

一、核心研究问题
论文的直接问句是：在预算受限的评估条件下，我们是否还需要专门为指令空间设计的提示优化算法？等价地把问题拆成三件可检验的事：
 (a) 专用优化器（MIPROv2、TextGrad、GEPA 等）在真实部署预算（Beval∈[50,500] 次目标模型调用）下，是否真的“预算自觉”？
 (b) 一个未经改装的通用 ReAct 编码智能体（只有读文件、写文件、跑 shell 这些标准工具）能否承担提示优化工作？
 (c) 如果不能直接承担，缺的是“更聪明的搜索算法”还是“更严格的执行环境纪律”？论文押注的是后者。

二、被挑战的隐含假设
专用提示优化框架的默认前提是：搜索过程需要一个为自然语言指令空间定制的算子（proposal 生成、beam/TPE 选择、文本梯度回传、反思式变异等），并且“评估预算”通常只统计对目标任务的最终打分。论文指出的漏洞在于：这个预算记账口径不完整——
 · grounding probes（为了产生有依据的候选而进行的额外目标模型调用）常常没有计入 Beval；
 · 外层循环的验证检查（outer-loop validation checks）同样没有计入；
 · 因此“给定几千次目标评估算法很有效”这一论文级结论，在 50–500 次量级的现实预算下不可直接外推。

三、两类互补性失效（论文的主要问题诊断）
 · 专用优化器的失效：预算超支（在至少 15/17 个设置中超过 Beval）＋ 提示膨胀（无正则化更新把 prompt 推到最高 2,329 词），后者直接抬高 serving 成本、并可能稀释指令有效性。
 · 无约束智能体的失效：过拟合训练 trace，把敏感示例（例如 PUPA 中的敏感实体或训练样本片段）复制进 prompt。这说明自由形式的编码智能体若不加纪律约束，会把“调试”退化为“记答案”。
 这两类失效是“互补”的：前者纪律有但探索不省，后者探索灵活但无纪律，因此论文要论证的不是“agent 更强”，而是“需要一层执行环境来同时约束二者”。

四、为什么这在部署上是真问题
多数工业场景下没有人愿意为一版 system prompt 支付数千次目标调用：预算常常就是几十到几百次；同时 prompt 长度直接映射到延迟与费用；此外把用户数据写进 prompt 可能构成合规事故（PUPA 的 PII non-leakage 就在这一维度上直接衡量）。因此论文选的三类任务（多跳推理、程序化约束遵循、隐私脱敏）分别对应“质量”“指令可控性”“合规风险”三种部署压力。

五、论文没有完全解决的问题（证据缺口，需回原文确认）
 · “unmodified off-the-shelf coding agent”具体是哪些模型、是否严格零微调、prompt 侧的 agent scaffold 是否真的一致，需要核对实验协议；
 · 17 组 matched-model 配置中“配对”的定义（同一模型同时跑优化器与 PS-Harness？）需要确认；
 · 预算口径是否把 agent 自身的长上下文与多轮工具调用成本计入 Beval，还是只计入目标模型的目标任务打分调用——从工具调用成本分解（cached reads、uncached 等占比）看，作者似乎同时审计了 token 成本，但两者是否统一为一个指标仍有待核对。

Q2: 有哪些相关研究？

一、自动提示优化（Automatic Prompt Optimization）主线
 · APE（Zhou et al., 2023）：把提示工程转为程序化搜索——由 LLM 生成候选指令、按目标分数筛选，是“instruction-level search”范式的早期代表。
 · ProTeGi/APO（Pryzant et al., 2023）：用自然语言“梯度”批评（natural-language gradient）驱动改写，属于文本反馈式优化。
 · DSPy（Khattab et al., 2024）：把 prompt 与权重一样视为可编程、可优化的模块参数，提供编程式抽象层。
 · MIPROv2（Opsahl-Ong et al., 2024）：把 dataset-grounded proposals 与 Tree-structured Parzen Estimator（TPE）选择结合起来，是“提案生成＋贝叶斯选择”的代表作。
 · TextGrad（Yuksekgonul et al., 2025）：把自然语言 critique 当作反向传播信号，跨 minibatch 回传以更新 prompt。
 · GEPA（Agrawal et al., 2026）：通过 reflective mutation（反思式变异）与 Pareto 选择来进化 prompt，强调多样候选的帕累托前沿而非单一 best。
 论文与这条主线的关系是“审计＋替代”，不是提出新搜索算子：作者主张这些算法在数千次目标评估下有效，但其预算/长度核算方式在 50–500 次的目标预算下会出现系统性失效。

二、编码智能体与“把改造当调试”主线
 · ReAct（Yao et al., 2023）：多轮交替推理与行动，是论文所用 coding agent 的原型范式。
 · SWE-bench / Jimenez et al., 2024：把软件缺陷修复做成可度量的基准，确立“看 trace—改文件—跑测试”的工作循环。
 · Yang et al., 2024b：被引作“软件调试器”能力的进一步证据。
 论文的类比是核心修辞也是方法依据：refining a system prompt mirrors code repair——检查失败与通过的 trace、跑 Python 诊断、编辑 prompt.txt、检查局部回归、在留出输入上验证候选。这条线索把提示优化重构成 agentic debugging。

三、统计可靠性工具
 · Mnih et al., 2008 与 Maurer and Pontil, 2009：Empirical Bernstein 界，用于小样本下的乐观性控制；论文把它嵌入第三道门（顺序验证竞赛）做早停判定。
 · 与早停/连续检验（anytime-valid、sequential testing）传统相关，但论文用的是适配有界奖励的实证 Bernstein 界。

四、评测基准
 · HotpotQA（Yang et al., 2018）：Wikipedia 段落上的多跳问答，衡量提示被优化后的推理表现。
 · IFBench（Pyatkin et al., 2025）：程序化指令遵循评估，包含 Prompt Loose 与 Instruction Loose 两类 verifier。
 · PUPA（Li et al., 2025）：隐私脱敏任务，衡量敏感实体是否被正确移除。

五、论文相对既有工作的定位差异
 在既有文献里，提示优化（专用算法）与编码智能体（软件工程任务）基本是两个社群；论文是把后者的工具与交互范式借到前者的问题上，并额外引入“预算会计/执行纪律”这一第三维度。与“让 LLM 自己反思改写 prompt”的自优化（self-refine 式）工作相比，论文的区别是可验证的：它要求候选必须在隔离的 holdout 上通过统计检验才能被 promote，从而把“改写”与“接受”解耦。

Q3: 论文如何解决这个问题？

一、范式转换：把提示优化重构为“迭代式 agentic debugging”
 不做任何专用搜索算法，把优化过程交给一个现成的 ReAct 编码智能体。智能体的工作循环被显式定义为软件调试式的：读失败与通过的 trace → 跑 Python 诊断脚本 → 编辑 prompt.txt → 本地检查是否引入回归 → 在留出输入上验证候选。关键是：智能体本身不被修改，纪律由外层执行环境注入。

二、PS-Harness 架构
 · 一个沙箱化 workspace：文件系统与 shell 访问被限定在 workspace 内，审计报告“在全部 58 次运行中零 out-of-workspace 访问”（片段原文，可确认其统计口径是运行级别的越界审计）。
 · 一个 CLI（./ps_cli）作为唯一受控接口：智能体的“提交候选”“在留出集上验证”“promote”等动作都必须经过 CLI 触发，而 CLI 负责预算记账、门控与状态管理。这一步是把“agent 的自由”与“预算的可审计性”绑定的核心设计。

三、三道分阶段门控（staged gates）
 G1：结构性长度门（structural length gate）
 · 在零 rollout 成本下直接拒绝臃肿草稿；把“长度约束”前移为结构性的、可机械判定的过滤而不是事后惩罚。
 · 表片段显示还存在“G1 Gate”作为对 MIPROv2 的加装消融（“MIPROv2 + Hard Cap + G1 Gate”），说明 G1 被设计为可与外部优化器叠加的通用模块。
 G2：配对微批筛选（paired micro-batch screening）
 · 在失败探针项（failing probe items）与通过锚点（passing anchors）上做配对式小批量比较，目的是以极低成本捕捉“局部回归”——即候选项修好了失败样本但破坏了原本通过的样本。
 · “配对（paired）”意味着同一组样本上比较新旧候选，形成配对统计量以降低方差。
 G3：顺序验证竞赛（sequential validation racing）
 · 在一份隔离 holdout 划分 V 上，分 balanced chunks 顺序评估候选；结合小样本 margin 规则与 Empirical Bernstein 早停（Mnih et al., 2008; Maurer and Pontil, 2009）。
 · 证据片段显示工作流为：agent 调用 promote 且 Beval − N_rollouts ≥ |V| 时，按平衡块评估候选 P，早停由公式（文中 Eq. (5)）判定；当 |V| 上的估计均值满足某个与 |V| 相关的阈值条件，就把 P_champ ← P（即把候选提升为新冠军）。该片段断行异常，等式与符号的确切定义需回原文核对。

四、预算会计（budget accounting）
 · 预算定义：Beval 是目标任务调用次数（target calls），取值区间为 [50, 500]。
 · 论文同时审计了工具调用成本结构（检索片段给出 23% / uncached 18% / cached reads 38% 三个占比），说明除了 Beval 之外，token 级成本也被测量；但片段断行严重，各项的确切标签需回原文确认。
 · 论文对专用优化器给出了“硬预算上限（Hard Beval Cap）”的控制对照，即以最小侵入方式强加预算约束，从而区分“算法本身失效”与“预算会计缺失导致的表观失效”。

五、防抄袭/防泄漏的合规处理（推测，基于片段）
 证据片段出现一处惩罚规则：当 prompt 出现“≥20 个不同 ASCII 标点字符”或与训练样本在 40 字符滑动窗口内存在大小写不敏感子串匹配时，四个指标全部置 0。合理推断：这是针对“把训练 trace / 敏感示例复制进 prompt”的泄漏检测器，与摘要中“unconstrained coding agents copy sensitive examples into the prompt”对应；其确切触发条件与作用范围（是否只用于 PUPA）需回原文核对。

六、设计哲学
 三层门控对应三种成本：G1 对应“结构成本”（零 rollout 即可否决）；G2 对应“方差成本”（用配对与锚点以小样本识别回归）；G3 对应“统计成本”（用 anytime-valid 的置信界决定何时停止与何时接受）。整条链路是对“评估预算”的层层节流，而不是对“搜索算法”的进攻。

Q4: 论文做了哪些实验？

一、基准与评测定义（附录 A 给出数据集、划分与指标公式）
 1) HotpotQA（Yang et al., 2018）：Wikipedia 段落上的多跳问答。指标为对 gold answer y* 的归一化 span 精确等价（片段中出现划分规模 150/300/300，但字段含义被断行破坏，需核对）。
 2) IFBench（Pyatkin et al., 2025）：程序化指令遵循。遵循官方评测器，采用 Prompt Loose 与 Instruction Loose 两类 verifier（片段明确提到这两类 verifier 名称）；“Loose”对应宽松但程序化的判定口径。
 3) PUPA（Li et al., 2025）：隐私脱敏任务。指标为 PII Non-Leakage：NL(x) = 1 − |L(x)| / |U(x)|（当 U(x)=∅ 时取 1），衡量敏感实体被成功移除的比例。
 4) 另有一个四项指标同时置零的惩罚条款（≥20 个不同 ASCII 标点 / 40 字符滑窗子串匹配），合理推断为“样本复制/泄漏”检测器。

二、预算设置
 · Beval ∈ [50, 500]；片段中具体出现 Beval = 50、Beval = 250、Beval = 500 三档，分别对应 HotpotQA、PUPA、IFBench（该映射由断行片段推断，需核对）。
 · 运行总量：片段提到“58 runs”（同时在越界访问审计处出现 58 runs 的表述）。
 · 冻结子集/抽样：片段出现“subsets until N_rollouts ≤ Beval is exhausted”“n_val = 12 across all...”等内容，说明存在按预算截断运行与固定验证集规模（n_val = 12）的协议；具体定义需回原文。

三、对照与消融（表片段，可信度中等，需回原文核实数值）
 · 主要对照：MIPROv2、TextGrad、GEPA 三个专用优化器；另有无约束/原始版本（Unmodified）的编码智能体作对照。
 · 预算控制对照（capped controls）：
 – “MIPROv2 + Hard Beval Cap”与“MIPROv2 + Hard Cap + G1 Gate”，用于分离“硬预算上限”与“结构性长度门”各自的贡献；
 – “TextGrad + Hard Beval Cap”，用于检验硬预算上限对另一族优化器的效果。
 片段中出现的数值如 51.2 / 32.0（MIPROv2 + Hard Cap）与 59.6 / 45.0（再加 G1 Gate），以及 94.4 / 89.0（TextGrad + Hard Cap, 11, 26.5k）等，列语义未完全解码，只能看出“加 G1 门后质量回升”“token 消耗量级 8.2k–119.5k”。
 · PS-Harness 门控消融：片段出现“−G3b (Hidden Val Race)”一行，含 24 / 105 / 98.4 / 99.0 / 22 / 119.5k 等数值，合理推断为去掉 G3 隐藏验证竞赛后的退化情形（rollout 数与 token 成本显著上升）。
 · GEPA 的特殊负结果：“Unmodified Full-Validation Starvation in GEPA”——未改造的 GEPA 在预算受限时因使用完整验证集而出现预算饥饿。

四、安全/执行审计实验
 · 越界访问审计：“zero out-of-workspace accesses across all ... 58 runs”，即沙箱边界在全部运行中未被突破（片段断言，具体 58 的确切指代需核对）。
 · 泄漏审计：见上述惩罚条款与“unconstrained coding agents copy sensitive examples into the prompt”的对照。

五、成本分解实验
 · 片段给出工具调用成本构成（23% / uncached 18% / cached reads 38%），说明作者把 agent 的执行成本也纳入测量，而非只看目标调用次数；各项标签因断行不可完全确定。

六、实验设计的总体形态
 这是一次“跨模型家族 × 跨任务类型 × 跨优化器”的 matched-model 审计：17 组配置保证每个优化器与其对照的 PS-Harness 使用同一底层模型，从而把差异归因于“搜索算法 vs 执行环境”而非模型能力。

Q5: 发现了什么实验现象？

一、专用优化器的系统性预算超支（最主要的反直觉现象）
 · 在 17 个匹配模型设置中，专用优化器至少在 15 个中超出 Beval。这一比例远超“偶发超支”，说明是结构性问题而非实现瑕疵。
 · 归因被明确指向两处未计量的调用：unmetered grounding probes（为生成有据候选而做的前置探测调用）与 outer-loop validation checks（外层验证检查）。换言之，论文暗示许多优化器报告的“预算”与系统实际账单之间存在系统性缺口。

二、提示膨胀（prompt bloat）
 · 无正则化更新把 prompt 膨胀到最高 2,329 词；摘要明确将其与“increasing serving...”成本联系起来（该句被截断，但方向明确）。
 · 这一现象与预算超支并列构成专用优化器的两类失效；论文的 G1 长度门正是针对它设计的零成本否决器。

三、无约束编码智能体的过拟合与复制行为（负结果）
 · 不加约束的 agent 会过拟合训练 trace，并把敏感示例复制进 prompt。这是“通用 agent 直接上岗”路线的关键反例：能力强 ≠ 方法可用，因为合法性问题被引入了优化循环。
 · 由此推论（合理推断）：论文的泄漏检测条款（40 字符滑窗 / ASCII 标点阈值触发四指标置零）是这条观察的操作化度量。

四、门控的边际贡献（消融趋势）
 · 去掉 G3（Hidden Val Race）后，rollout 数与 token 消耗大幅抬升（表片段数值呈现这一方向），说明顺序验证竞赛主要节省的是“候选筛选阶段的评估次数”，而不是提升单次质量。
 · 给 MIPROv2 加硬预算上限会压低质量（片段中 51.2/32.0 一档），再加 G1 门后质量回升（59.6/45.0 一档）。这条对照非常关键：它表明专用优化器的“高分”部分来自超预算——一旦强加合规，分数下降；而结构性长度门能补回一部分，说明膨胀与超支是相互纠缠的失效。
 · TextGrad 在硬预算上限下仍产出显著更高的 token 消耗（片段中 94.4/89.0 与 26.5k 同列），暗示不同优化器族的成本结构差异很大，不能用单一指标横向比较。

五、GEPA 的“验证饥饿”
 · 未改造的 GEPA 使用完整验证集做外层评估，在小预算下陷入 Full-Validation Starvation：预算几乎全被验证吃掉，几乎不剩探索空间。这是一个清晰的失败模式，也解释了为何 PS-Harness 必须把验证做成“分块顺序竞速 + 早停”而不是一次性全量验证。

六、指标之间的张力
 · 论文同时报告质量指标（HotpotQA 归一化 span 等价、IFBench 的 Prompt/Instruction Loose、PUPA 的 NL(x)）与成本指标（Beval 合规性、prompt 长度、token 消耗）。核心张力是：在紧预算下，质量—合规—紧凑度三者能否同时成立；论文的结论是肯定的（匹配或超过 + 严格合规 + 紧凑指令），但对照组显示这个“同时”并非免费——硬上限会掉分，必须靠门控补回。

七、沙箱合规性
 · 全部运行中零 out-of-workspace 访问，说明该 agent 驱动流程在执行层面是可控的；这一点对把用户数据交给 agent 的实际部署很重要，但片段未给出对照攻击实验，“零越界”更多是运行审计而非对抗性安全评估（合理推断）。

Q6: 有什么可以进一步探索的点？

一、来自论文自身缺口的延伸
 1) 预算会计标准：论文揭示了 grounding probes 与外层验证检查未被计入 Beval 的系统性缺口。可以进一步提出一个社区级的“预算计量规范”（哪些调用计入、计入几倍成本），并在此基础上重跑现有优化器排行榜；这是一条直接可做且影响大的标准化工作。
 2) 统一成本度量：目前 Beval（目标调用数）、prompt 长度（词数）、token 消耗（含 cached/uncached 差异）是并列指标，缺少一个把三者折算为货币/延迟的联合目标。可探索“单位成本的效用”（utility-per-dollar）式的优化目标与报告规范。
 3) 门控的迁移与解耦：G1 已被证明可作为通用模块外挂在 MIPROv2 上；可以系统性测试 G1/G2/G3 分别外挂到 MIPROv2、TextGrad、GEPA 上，看是否能把专用优化器“修好”，从而把论文的“替代”结论细化为“环境补丁 vs 算法替换”的取舍。

二、方法与统计层面的可探索方向
 4) 验证竞赛的统计效率：G3 用的是 Empirical Bernstein 界与小样本 margin 规则；可对比 anytime-valid 置信序列、sequential probability ratio test、最优停止理论等方案，看能否进一步压低 holdout 评估成本，尤其在 |V| 很小（片段提到 n_val = 12）时的行为值得研究。
 5) 配对微批的采样设计：G2 依赖 failing probes 与 passing anchors。锚点的选取策略（随机 vs 分层 vs 对抗挖掘）会显著影响“回归检测功效”，这是一个可以做方差/功效分析的具体问题。
 6) 泄漏检测器的鲁棒性：以“≥20 个不同 ASCII 标点 / 40 字符滑窗子串匹配”为触发条件，是一种规则式检测；可研究用语义相似度或 membership inference 增强，同时警惕误杀（合法引用任务说明可能触发规则）。

三、任务与场景扩展
 7) 更广任务谱：目前三任务是多跳 QA、程序化指令遵循、隐私脱敏；可扩展到 agent 工具调用指令、代码生成系统提示、长上下文摘要、多语言/多轮对话中的系统提示。
 8) 多目标与约束优化：实际部署常同时要求质量、延迟、成本、安全；可把 PS-Harness 的门控扩展到多目标 Pareto 接受规则（与 GEPA 的 Pareto 选择形成有趣对照）。
 9) 多提示联合优化：真实系统含多个提示模块（planner/verifier/rewriter）；当前工作看起来是单提示优化，多提示联合与共享预算分配是明显空白。

四、评测与范式层面
 10) 报告规范与可复现性：论文主张专用优化器的“有效”部分源自超预算，这引出一个元科学问题——现有提示优化论文的预算口径如何影响结论？可以做一个跨论文的预算重估算。
 11) 跨模型家族的稳健性：17 组 matched-model 配置覆盖了哪些模型族需核对；但即便覆盖，也可进一步研究模型能力越强时“环境纪律”的相对价值是否下降（越强的 agent 越不需要门控？还是越需要，因为更容易钻空子？）。
 12) 与 RL 微调提示优化器的关系：论文用的是无微调的现成 agent；可探索“执行环境 + 少量 RL”与“专用搜索算法”的三角对比。

五、与相邻领域的跨域联系
 13) 与 AutoML / 超参优化的联系：预算合规、早停、逐次减半（successive halving）与 racing 本是超参优化的成熟工具箱，本文的 G3 实质是把 racing 引入提示优化；可与 Hyperband/ASHA 做直接对照。
 14) 与科学发现的联系：论文标题把 agent 称作 “Prompt Scientist”，其“提出假设—做诊断—验证—接受”的循环与自动化科学发现（agentic science）同构；可研究把该 harness 用作更一般的“假设检验式改进”框架（如对 reward model、eval rubric 的迭代改进）。

Q7: 总结一下论文的主要内容

一、论证主线
论文从一个部署现实出发：自动提示优化的主流方法（APE、ProTeGi/APO、DSPy、MIPROv2、TextGrad、GEPA）在论文级设置下通常可以花掉数千次目标模型评估，但真实部署的评估预算往往只有 Beval∈[50,500] 次目标调用。作者提出的问题因此不是“能不能优化得更好”，而是“在这个预算量级下，专用搜索算法是否还是必要的”。为了回答，论文先把问题重述为对现有方法的失效审计，指出两类互补性失效：
 (1) 专用优化器会系统性超出评估预算（在 17 个匹配模型设置中至少 15 个超出），原因是 grounding probes 与外层验证检查没有被计入预算；同时无正则化的提示更新会让 prompt 膨胀到最高 2,329 词，抬高 serving 成本。
 (2) 反过来，未经约束的现成编码智能体会过拟合训练 trace，并把敏感示例直接复制进 prompt，制造合规与泛化风险。
由此得出论文的中心主张：缺的不是更强搜索算子，而是纪律化的执行环境。PS-Harness 就是这个环境。

二、技术主线
PS-Harness 不修改 agent 本身，而是把一个 ReAct 编码智能体放进沙箱 workspace，并只通过一个受控 CLI（./ps_cli）让它动作，从而把“提示优化”重构为“迭代式调试”：读失败/通过 trace、跑 Python 诊断、编辑 prompt.txt、本地查回归、在留出输入上验证候选。纪律由三道门注入：
 · G1 结构性长度门：以零 rollout 成本否决臃肿草稿，把长度约束前移为结构性判定；
 · G2 配对微批筛选：在失败探针项与通过锚点上做配对比较，以极小样本捕捉“修好新问题但破坏旧行为”的局部回归；
 · G3 顺序验证竞赛：在隔离 holdout 上按平衡分块顺序评估候选，配合小样本 margin 规则与 Empirical Bernstein 早停，决定何时接受候选、何时继续花预算。
整套机制是把超参优化领域的 racing 与 anytime-valid 统计工具移植到提示优化，并把评估预算作为一等公民记账。

三、实验主线
评测覆盖三类任务与三类压力：HotpotQA（多跳 QA，测推理质量）、IFBench（程序化指令遵循，测指令可控性，官方评测器含 Prompt Loose / Instruction Loose 两类 verifier）、PUPA（隐私脱敏，测合规风险，指标为 PII Non-Leakage NL(x)=1−|L(x)|/|U(x)|）。预算设定取 Beval∈[50,500]（片段中出现 50/250/500 三档），实验规模为 17 组 matched-model 配置，另有 58 次运行的执行审计，声称跨全部运行零 out-of-workspace 访问。对照除三大专用优化器外，还包含关键的控制实验：给 MIPROv2/TextGrad 强加 Hard Beval Cap、以及加装 G1 门的组合，以及对 PS-Harness 自身的门控消融（如 −G3b Hidden Val Race）。

四、关键结果
 · 专用优化器在至少 15/17 个设置中超过 Beval，属系统性而非偶发问题；
 · 提示长度膨胀最高 2,329 词；
 · GEPA 的 Unmodified Full-Validation Starvation 说明全量验证在小预算下会造成预算饥饿；
 · 硬预算上限会牺牲专用优化器的质量，加装 G1 后部分回升——说明“超支”与“膨胀”是耦合的，二者需一起治理；
 · 去 G3 后 rollout 数与 token 消耗显著上升，说明验证竞赛节省的是候选筛选的评估次数；
 · 最终结论：PS-Harness 在紧预算下匹配或超过专用优化器，同时严格预算合规并产出紧凑指令；执行侧还测量了工具调用成本构成（cached/uncached 读等）。

五、贡献的结构
 (1) 把提示优化形式化为迭代式 agentic debugging，证明未经修改的现成 ReAct 编码智能体配标准文件/shell 工具即可承担此项工作；
 (2) PS-Harness 这一轻量执行环境，含三道门控与受控 CLI；
 (3) 跨 HotpotQA/IFBench/PUPA 的匹配模型审计，覆盖质量、预算合规、长度与泄漏四类指标，并附执行越界审计；
 (4) 一组把“算法问题”与“预算会计问题”分离出来的控制实验（Hard Cap、G1 外挂、G3 消融）。

六、解读上的注意点
论文的核心贡献是“环境/协议”而非“新搜索算子”，其结论的普适性取决于三点：17 组配置的模型覆盖范围、预算口径是否把 agent 自身开销完整计入、以及“紧凑指令”的判定是否能与质量提升同时成立。片段中表格列语义多处断裂（如 51.2/32.0、59.6/45.0、94.4/89.0、119.5k 等），在使用具体数字前应回原文核对表头与单位。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：论文直接落在 agent 方向（用户画像权重 0.10）：它把 ReAct 编码智能体的工具调用循环（文件/shell/本地脚本/验证）当作一等研究对象，并给出沙箱与受控 CLI 的工程范式。

## 基本信息

- 作者：Sanket Badhe, Deep Shah, Nehal Kathrotia, Priyanka Tiwari
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CL
- 日期：2026-12-14
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.22663v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 PDF 语义检索命中的 Abstract/Introduction 片段（含预算超支、prompt 膨胀、三道门控与 Empirical Bernstein 早停描述）以及若干被 OCR 打散的表格残片，其中表格列语义不明处已逐条标注需回原文核实；heuristic_draft 中大量断行错位的片段（如 PII 指标、模板回答文本）已按语义纠正而非直接沿用。
