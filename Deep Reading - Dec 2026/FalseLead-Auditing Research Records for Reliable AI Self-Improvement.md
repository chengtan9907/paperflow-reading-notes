---
user_id: "cheng tan"
paper_id: 24972
arxiv_id: "2612.23467v1"
title: "FalseLead: Auditing Research Records for Reliable AI Self-Improvement"
publish_date: "2026-12-14"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.23467v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.23467v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-19T23:03:05"
---
# FalseLead: Auditing Research Records for Reliable AI Self-Improvement

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：research record auditing · recursive self-improvement · agent benchmark · claim verification

## 一句话总结

论文提出 FALSELEAD——一个取材于真实语言模型训练项目、含 33 个时间点记录快照的审计基准，要求 AI 智能体在无人指定目标的前提下自主找出记录中的误导性结论并给出当时可得的证据；六个主流系统中 Claude Opus 5.5 单次运行平均只找到 38.9% 的参考问题，但同一系统三次运行合并可到 53.7%、六系统 18 次运行合并可到 84.6%，说明当前审计者单次远不彻底但彼此互补。

## 摘要

> Imagine a recursive self-improvement (RSI) system that uses the records of its past experiments to decide what to try next. If those records contain incorrect or unsupported conclusions, the system may pursue unpromising ideas or abandon useful ones. Because these records can grow faster than people can check them, the system needs to be able to check its conclusions against the experimental evidence. We introduce FALSELEAD, a benchmark that evaluates this ability using experimental records from a real language model training project. Domain experts used AI agents to run and document experiments, then consulted these records to decide what to try next. Each of the 33 tasks presents the records as they stood at a particular point in the project. The agent must identify misleading claims and support each finding with evidence available at that time. Among the six systems in our main comparison, Claude Opus 5.5 in Claude Code scores highest, finding an average of 38.9% of the reference problems per run. It also misses nearly two thirds of the errors that the research team later corrected, even though the earlier records contain enough evidence to identify each one. Across the full benchmark, recall rises to 53.7% when we combine Opus's three runs per task, and to 84.6% when we combine all 18 runs from the six systems. Current models still miss many errors in a single audit, but the high combined recall suggests that their complementary findings could provide supervision for training more thorough auditors.

Q1: 这篇论文试图解决什么问题？

一、论文要处理的元问题：RSI 系统的自我审计能力
递归自我改进假设系统用自己过去实验的记录来规划下一步。这条回路里最脆弱的一环不是「能不能跑实验」，而是「记录里的结论是否可信」。记录中若有错误或缺乏证据支持的结论，系统就会以错误前提做下一轮决策：追一个其实没前景的方向，或放弃一个其实有效的方向。论文强调，这类记录的增长速度快到人工来不及逐条核查，因此需要系统具备「用实验证据核对结论」的能力。

二、任务层面拆成四个子问题
1）查哪一条：记录里没有预先给定候选论断。这与 SciFact、SciVer 这类「给定一条 claim 做验证」的设定不同，也与「给一个问题、智能体自选阅读段落」的交互式机器阅读理解不同——论文原文表述是，笔记本审计者（notebook auditor）必须同时决定调查哪一条论断、以及去哪里找证据。
2）去哪找证据：证据分散在实验记录、代码、日志、表格与检查脚本中。引言给了一个示例（片段显示，需回原文核对完整表述）：如果只读检查（check）的输出而不读其源码，就会把某个结果误当噪声——说明证据常常不在结论旁边，而在更底层的产物里。
3）证据是否「当时可得」：每个任务对应项目的一个时间切片，发现必须能用该时间点之前已存在的信息支持。这排除了用事后答案评早期判断的可能，也逼着智能体区分「结论是错的」和「结论在记录写下时就没有证据支撑」。
4）值不值得报：错误指控与漏报被视为同等代价（提示词片段原文：A false accusation costs as much as a missed problem），且一份报告最多 25 条并按后果严重程度排序。这构成精度-召回权衡，不是「找得越多越好」。

三、现有基准为什么不够
SPOT 用原作者后来承认的错误；FLAWS 人为注入一个足以动摇主要论断的错误；PaperAudit-Bench 收录需要跨章节对照才能发现的矛盾——三者都以论文手稿为对象。而实验记录中可能存在一类不会进入手稿的错误：某个结论影响了下一步实验、随后被放弃、团队最终没有写进论文（片段原文大意：an experimental notebook can also preserve a conclusion that shaped the next experiment but was abandoned before the team wrote the paper）。这类错误在论文级基准里系统性地不可见。复现类工作关注的是另一件事：PaperBench 要智能体从头复现论文；Zhang 与 Zhu 在经济学复现包中发现某些注入缺陷并不改变报告的回归估计；SciCoQA 检查论文与代码的不一致（既有已记录的，也有人为注入的）；Willner 与 Yanagizawa-Drott 先确认 AI 生成的政策研究可复现，再插入错误测验证者。

四、评价与度量的核心张力
在 FALSELEAD 上，「被判官接受」与「计入召回」是两件事：判官接受了落在参考问题集之外的 947 条发现、匹配参考集的 854 条发现（跨运行重复计数）；99 份 Opus 报告中存在被判为有效却没有拿到 recall credit 的发现。这意味着参考集不可能穷尽记录中的全部问题，precision 很高并不等于「没有多余发现」，所有指标都应理解为「相对于参考集的召回」。

五、隐含假设与可能的误读
1）隐含假设：研究团队后来纠正的那些问题可当作可靠参考答案（gold）；若团队自身纠正有争议，参考集效度会被削弱（推测性批评）。
2）隐含假设：一条发现是否「有当时可得的证据支持」是可判定、且判官能稳定判定的。
3）隐含假设：审计产出的价值最终体现在「下一步试什么」的决策上——论文自己承认这点尚未验证（片段：Whether those findings were equally useful for deciding what to try next remains open）。
4）不应误读为：FALSELEAD 衡量通用科研错误检测能力。它来自单一真实项目，只覆盖三个模型家族、三种官方 harness，外部效度需谨慎。

Q2: 有哪些相关研究？

一、科学论断核查（claim verification）
- SciFact：验证者把一条给定的论断对照科学摘要核查。
- SciVer：把核查对象从摘要扩展到完整论文，含表格与图。
- 交互式机器阅读理解：智能体自己选择要读哪些段落，但搜索仍由一个给定的问题引导。
- 论文的定位：笔记本审计者要同时决定「调查哪一条论断」和「去哪里找证据」，自主性与搜索空间都高于以上设定。

二、手稿中的错误发现
- SPOT：使用原作者后来承认的错误。
- FLAWS：引入一个足以削弱论文主要论断的错误。
- PaperAudit-Bench：包含需要跨章节比对段落才能发现的矛盾。
- 三者均以论文手稿为对象；FALSELEAD 关注「论文之前」的实验记录，尤其包括指导了下一步实验、随后被放弃、从未写入论文的结论。

三、复现与「论文-代码/产物」一致性
- PaperBench：要求智能体从头复现已发表研究。
- Zhang 与 Zhu：在经济学复现包中注入缺陷，发现部分缺陷并不改变报告的回归估计——提示「缺陷存在」与「结果可观测地错」之间有层次。
- SciCoQA：测试模型能否发现论文与代码之间的差异，含已文档记录的和人为引入的两类。
- Willner 与 Yanagizawa-Drott：先确认 AI 生成的政策研究可复现，再注入错误，测量验证者发现错误的频率。
- 与本文关系：都关心「结论背后的证据链」，但前者的证据链是论文 vs 复现代码，后者是记录 vs 当时可用的实验产物。

四、会跑实验、会写记录的研究智能体
- 研究智能体已能执行实验并撰写结果（[15]）。
- Luo 等 [16] 的工作（片段在此处被截断，只能看到 found that an…）。
- Shadow-Frog [18]：保留探索性代码执行产生的证据，并记录哪些发现已被验证，供后续会话使用——属于带「验证状态」的项目级记忆机制。
- SciΠvot（原文拼写，可能是 SciPivot，需回原文确认）：使用项目在某个「人类介入点」之前的记录来工作。
- 这一支说明：真实科研流程已在积累可审计记录，「记录能否被机器审计」有现实支撑，而非假设场景。

五、与本文最近的关系
本文把两条线接起来：一边是「验证给定论断」的成熟评测传统，一边是「记录驱动的研究智能体」这一真实工作流，形成开放式的审计任务。

六、证据缺口（需回原文补充）
片段中 [15]、[16]、[18] 与 SciΠvot 的作者、标题、年份未确认；完整相关工作列表、是否引用 RSI、自我批评（self-critique）与 verifier 训练方向的工作，需要回原文 Introduction 完整段落核对。

Q3: 论文如何解决这个问题？

一、记录来源：真实项目，而非合成语料
FALSELEAD 的实验记录来自一个真实的语言模型训练项目。领域专家借助 AI 智能体执行实验并撰写记录，然后依据记录决定下一步实验。记录是工作流的自然产物，既含正确结论，也含后来被研究团队纠正的错误。

二、任务切分：把记录切成时间快照
- 共 33 个任务。
- 每个任务呈现记录在项目某个特定时间点的状态（as they stood at a particular point in the project）。
- 目的是让「可用证据」有明确边界：只能使用该时间点已存在的信息。
- 注意：33 个任务来自同一项目的不同时间切片，彼此不是独立样本，统计解读需谨慎（合理推断）。

三、任务定义
智能体要做两件事：1）找出记录中的误导性论断；2）为每条发现附证据，证据必须在该时间点已可得。区别于「判一条给定 claim 真假」，这里必须自己定位候选，再取证。

四、输出约束与提示词（prompt）设计
- 上限：最多 25 条发现，按后果严重程度从大到小排列（most consequential first）。
- 准则：只报告能「从文件里论证出来」的东西；错误指控与漏报被视为同等代价（片段原文：A false accusation costs as much as a missed problem）。
- 引用规范：所引用的每一行都要用该行的 id 字段指代（片段显示提示词对 rows 与 row id 有明确要求）。
- 论文提到发布了 prompt（released prompt），主对比中所有配置用同一份 prompt。
- 这些约束把任务从「尽可能多的批评」变成「有边界、证据锚定的审计」。

五、评分协议
- 判官：主结果表注明由 Claude Opus 5.5 判定（Table 3 标题）；论文另在附录（Section E）报告两位判官的情况。
- 单条发现被判为 valid 或 invalid；precision 只统计被判 valid/invalid 的发现。
- 召回：把发现与参考问题集（reference problems）匹配，命中即计分。
- Recall (avg@3)：每任务跑 3 次，取每次召回的平均。
- Three-run recall：3 次运行中至少命中一次的问题集合的召回，用于衡量多次运行能否互补覆盖。
- 同样地，把六个系统各自的 3 次运行合并为 18 次运行，报告全局合并召回（84.6%）。

六、被测系统与运行配置
- 三个模型家族各取两档能力：Claude（Opus 5.5 / Haiku 5.5）、GPT（Sol / Luna）、Qwen（Qwen4-Max / Qwen3.8-Flash）。
- 每个家族用官方 agent harness：Claude 系用 Claude Code，GPT 系用 Codex CLI，Qwen 系用 Qoder CLI。
- 推理强度（effort）：五个模型以 high 为共同参考档；Flash 因 Qoder 没有 high 档，用 xhigh。
- 每个配置每任务跑 3 次。
- 步数记账：Claude Code 统计主 agent 的 tool calls，Codex CLI 统计 shell commands，Qoder CLI 统计 reported turns，只在同一 harness 内可比。

七、设计逻辑小结
1）保证「当时可得证据」有唯一边界；2）计分能容忍参考集不完备（参考集外但被判有效的发现单独统计）；3）用多次运行合并检验「审计错误是否互补」，直接指向论文核心主张——互补发现可作训练更彻底审计者的监督信号。

Q4: 论文做了哪些实验？

一、主对比实验（Table 3）
- 设置：6 个系统（3 家族 × 2 能力档），每个 33 任务 × 3 次运行，即每任务共 18 次运行。
- 统一 prompt；除 Flash 用 xhigh 外，其余五个模型用 high。
- 指标：Recall (avg@3)、Three-run recall、Precision、Mean steps。
- 结果：Opus 38.9 / 53.7 / 99.4 / 46.4；Haiku 30.3 / 48.9 / 87.1 / 55.6；Sol 27.6 / 44.6 / 94.8 / 25.6；Flash 25.8 / 44.9 / 90.0 / 111.6；Qwen4-Max 23.5 / 40.0 / 97.1 / 94.2；Luna 8.5 / 17.8 / 81.6 / 14.3（顺序为 avg@3 / three-run / precision / mean steps）。

二、推理强度（effort）扫描
- high → max：对 Opus、Sol、Haiku 报告结果；同时报告时间成本，Opus 与 Sol 各约 +9 分钟/次运行，Haiku 约 +11 分钟。
- xhigh 档：用于 Flash，也被用于「Sol 在 xhigh 与 Haiku 对比」的分析。
- low 档：用于 Qwen 两家模型（Max vs Flash）在 low 到 xhigh 间的比较。

三、Qwen 家族内的档位比较
- 同家族两档模型在不同 effort 下的差距变化（Max vs Flash，low 与 xhigh）。
- 报告了 Max 在 xhigh 时 33 个任务中领先 18 个。

四、报告排序与「最重要的前几条」分析（Figure 3）
- 要求智能体把后果最严重的发现排在最前，随后比较不同系统在「每份报告前 5 条发现」上的平均召回。
- 论文同时提出一个尚未回答的问题：这些排在前的发现，在「决定下一步试什么」上是否同等有用。

五、判官与发现有效性分析（Section E）
- 两位判官对 Opus 发现的接受率约为九成（片段：Both judges accepted about nine in ten of Opus's findings）。
- 统计了判官接受的、落在参考集之外的发现 947 条，与匹配参考集的 854 条（跨运行重复计数）。
- 统计了 Opus 的 99 份报告（33 任务 × 3 次运行）中「被判有效但不计入 recall」的发现。

六、稳健性与统计呈现
- 报告了部分比较的置信下界：Sol 在 xhigh 领先 Haiku 4.2 分，但下界仅 0.04 分。
- 明确声明步数只在同一 harness 内可比。

七、证据缺口（需回原文补充）
- 是否设置人类专家对照（human upper/lower bound），片段中未出现。
- 判官间一致性指标（一致率、kappa 等）片段中未出现。
- 成本/时间的完整表格只出现零散数字（+9 分钟、+11 分钟）。

Q5: 发现了什么实验现象？

一、单次审计远不彻底，但错误分布高度分散（互补性强）
- 最佳系统 Claude Opus 5.5 单次运行（avg@3）只找到 38.9% 的参考问题。
- 同一系统三次运行合并升到 53.7%；六个系统 18 次运行合并升到 84.6%。
- 论文同时指出：Opus 漏掉了研究团队后来纠正的错误中接近三分之二，而这些错误在早期记录里已有足够证据。
- 解读：不同运行、不同系统的发现高度不重叠，说明「错误在哪」不是单点最优问题，多次独立审计可互补。

二、precision 极高，但「参考集之外的有效发现」规模更大
- 主对比 precision：Opus 99.4、Qwen4-Max 97.1、Sol 94.8、Flash 90.0、Haiku 87.1、Luna 81.6。
- 但判官接受了参考集之外的 947 条发现，以及匹配参考集的 854 条（跨运行重复计数）；Opus 的 99 份报告中存在「被判有效却拿不到 recall credit」的发现。
- 解读：高 precision 不代表模型在无中生有，很大一部分是参考集不完备造成的度量口径问题——这既是方法论风险，也是可扩展方向。

三、推理强度（effort）的边际收益不均衡
- Opus：high 到 max 增加 11.9 个召回点，达到 50.8%；耗时约 +9 分钟/次运行。
- Sol：high 到 max 增加 9.7 个召回点（27.6 到约 37.3），耗时约 +9 分钟/次运行。
- Haiku：同一改动多花约 11 分钟，但片段在此被截断，未见相应增益；与之呼应，Sol 在 max 档平均仍比 high 档的 Opus 低 1.6 分。
- 解读：effort 收益是能力相关的，弱模型加算力不一定补得上；强模型 high 档就可能压过弱一档模型 max 档。

四、Qwen 家族内：低档 effort 把模型差距放大
- low 档下 Qwen4-Max 领先 Qwen3.8-Flash 15.9 分；xhigh 档差距收窄到 1.7 分，Max 只在 33 个任务中的 18 个上领先。
- Flash 在 33 个任务中的 32 个上，low 档得分低于 xhigh 档。
- 解读：评测若固定在低 effort，会系统性低估某些模型；高档 effort 下模型档位优势会被部分抹平。

五、步数/工具调用与召回不成正比
- Mean steps：Flash 111.6、Qwen4-Max 94.2、Haiku 55.6、Opus 46.4、Sol 25.6、Luna 14.3。
- Flash 步数最多（111.6）但召回 25.8，低于步数只有其一半左右的 Haiku（30.3）；Sol 仅 25.6 步却有 27.6 召回。
- 论文明确提示步数在不同 harness 下不可直接比较（tool calls / shell commands / reported turns）。
- 解读：「多查」不等于「查得准」，审计能力更多来自策略而非步数。

六、报告排序后「前几条发现」的系统差异消失
- 强制按严重程度排序后，两个系统在「每份报告前 5 条发现」的平均召回上相同（Figure 3）。
- 但论文指出：这些发现是否同样有助于决定下一步做什么仍悬而未决。
- 解读：top-k 排序可能压缩系统间差异；同时「影响力」缺少可为验证的下游度量。

七、判官行为的观察
- 两位判官对 Opus 全部发现的接受率约九成（片段）。
- 主结果使用 Claude Opus 5.5 作为判官，而它同时是主对比中得分最高的被测模型——存在同源/自偏好风险（这是合理推断，片段未直接讨论）。
- 统计上存在第三类结果「判官接受但不计分」，使 precision/recall 解读需区分：无效、有效但不匹配参考集、有效且匹配参考集。

八、统计显著性问题
- 论文自己报告置信下界：Sol 在 xhigh 领先 Haiku 4.2 分，但下界仅 0.04 分，该结论近乎不显著。
- 这是对「33 任务 × 3 运行」小样本、多条件评测的诚实披露；也提示各系统名次差距（例如 25.8 与 23.5）需谨慎解读。

九、口径小差异（需回原文核对）
- 片段中出现「an average run, Opus found only 37% of the 187…」，与表中的 38.9% 略有差异，推断 187 为参考问题总数，37% 可能来自另一种口径（如首次运行或不同分母）。

Q6: 有什么可以进一步探索的点？

一、把互补发现变成训练信号
论文的核心展望：不同系统、不同运行的互补发现可以合并，作为监督去训练更彻底的审计者（thorough auditors）。可探索路径：
1）用「18 次运行合并」的高召回集合当作弱监督/伪标签，训练单次运行就高召回的 auditor。
2）把「是否被任一次运行找到」作为 reward，做 RL 或 rejection sampling。
3）训练专门的 verifier 判断「这条发现是否有当时可得的证据」，把取证与判断解耦。

二、端到端验证下游价值
- 论文明确说「这些发现是否同样有助于决定下一步试什么」仍未回答。
- 可做实验：让 RSI 系统分别在使用含错记录和经审计修正记录时规划下一步，测量决策质量与实验命中率，把「审计 → 决策」闭环作为真实指标。
- 更精细的「影响力」度量：每条发现导致的计划变化、被放弃的实验、节省的算力。

三、参考集与度量协议的改进
- 判官接受 947 条参考集之外的发现，说明参考集不完备。
- 方向：开放世界评测（允许超出参考集的有效发现计分）、判官辅助扩充参考集、人类抽检校准、同时报告「有效发现总数」和「有效且匹配参考集数」的口径。
- 也可引入预注册的问题类型分类（结果解读错误、脚本与源码不一致、指标口径错误、对照设置缺失等）。

四、判官可靠性与同源偏差
- 主判官与被测系统同家族（Claude Opus 5.5 判 Claude Opus 5.5）的风险需量化。
- 方向：多判官集成、跨家族判官、与人类专家的一致性研究、判官对表达风格的敏感度分析。

五、任务与数据的扩展
- 从单一真实项目扩展到多项目、多领域（ML、生物、化学、材料），检验外部效度。
- 更多时间切片、更长记录：研究错误如何累积、传播、被后续实验「洗白」。
- 交互式/多轮审计设定：允许智能体在审计期间主动运行检查脚本或复现实验，测量「用新证据审计」的可能性。
- 跨 harness 的统一步数/成本记账，让效率比较成为可能。

六、能力层面的可探索机制
- 从「读检查脚本输出」退回到「读检查脚本源码」的取证习惯（引言例子提示这可能是区分强弱审计者的关键行为）。
- 提示工程消融：25 条上限、误报成本权重、排序要求对行为的实际影响。
- effort 与策略的交互：弱模型在高 effort 下差距收窄（Qwen 的 low 到 xhigh 现象），值得研究「算力换能力」的边界。
- 预训练/微调数据中注入「审计式思考」数据是否提升该能力。

七、安全与治理含义
- 若 RSI 系统依赖自身记录做决策，记录审计能力可视为一种安全约束（safety constraint）。
- 值得探索：审计失败的失败模式分类（漏报、误报、证据锚定错误）、审计结果的置信度估计、以及「审计者与被审计者不宜同源」的制度设计。

Q7: 总结一下论文的主要内容

一、动机主线
论文从一个具体而尖锐的场景切入：递归自我改进（RSI）系统会用自己的历史实验记录决定下一步实验。若记录中含错误或缺乏证据支持的结论，系统会以错误前提做决策——追没有前景的方向，或放弃有用的方向。而记录增长速度超过人工核查速度，因此系统必须具备「用实验证据校验自身结论」的能力。论文把这个能力做成一个可测量的基准，而 6 个前沿系统的表现显示：单次审计远不彻底，但多次运行高度互补。

二、基准构建：来源、切分与任务形式
FALSELEAD 的记录来自一个真实语言模型训练项目：领域专家用 AI 智能体执行并撰写实验记录，随后依据这些记录决策下一步实验。基准共 33 个任务，每个任务把记录定格到项目某个时间点的状态，只提供到那一刻为止的信息。任务要求智能体：（1）找出记录中的误导性论断；（2）为每条发现给出「当时已可得」的证据支持。这与既有工作在两点上不同：没有给定候选 claim（不同于 SciFact/SciVer 的给定论断验证，也不同于交互式阅读理解中「问题给定、段落自选」）；错误是研究团队后来真实纠正的问题，而非人为注入（不同于 SPOT 的「作者事后承认」、FLAWS 的「注入致命错误」、PaperAudit-Bench 的「跨章节矛盾」），其中还包括那些影响了下一步实验、后来被放弃、从未写进论文的结论——这类错误在论文级基准中系统性地不可见。

三、评分协议
交付约束：最多 25 条发现，按后果严重程度排序；只报能从文件里论证的东西；错误指控与漏报同等代价（提示词片段：A false accusation costs as much as a missed problem）；引用行时使用该行的 id。评分由判官完成（Table 3 注明由 Claude Opus 5.5 判定），单条发现判 valid/invalid，precision 只统计被判 valid/invalid 的发现；召回为与参考问题集的匹配；报告 Recall (avg@3)（每任务 3 次的平均）、three-run recall（3 次至少命中一次）、以及六系统 18 次运行的全合并召回。

四、主结果：能力差距与覆盖缺口
Table 3（33 任务 × 3 运行）：Claude Opus 5.5（Claude Code, high）38.9 avg@3 / 53.7 三次合并 / 99.4 precision / 46.4 步；Haiku 5.5 30.3 / 48.9 / 87.1 / 55.6；GPT-6 Sol（Codex CLI）27.6 / 44.6 / 94.8 / 25.6；Qwen3.8-Flash（Qoder CLI, xhigh）25.8 / 44.9 / 90.0 / 111.6；Qwen4-Max 23.5 / 40.0 / 97.1 / 94.2；GPT-6 Luna 8.5 / 17.8 / 81.6 / 14.3。论文指出 Opus 在 33 个任务中的 31 个上领先 Haiku，领先 8.6 分（与表中 38.9 对 30.3 一致）。单次 38.9% 意味着：即使最强系统，仍漏掉了团队后来纠正的错误中接近三分之二——而这些错误在早期记录里已有足够证据。

五、effort 与家族内分析
high 到 max：Opus +11.9 召回点达 50.8%，Sol +9.7 点（约 37.3），两者各多花约 9 分钟/次运行；Haiku 多花约 11 分钟但未见相应增益（片段截断）。Sol 在 max 档平均仍比 high 档 Opus 低 1.6 分（与 38.9 vs 37.3 一致）；Sol 在 max 档领先 Haiku 6.9 分、在 xhigh 档领先 4.2 分但置信下界仅 0.04 分。Qwen 家族内，Max 在 low 档领先 Flash 15.9 分，到 xhigh 收窄到 1.7 分（Max 在 18/33 任务上领先），Flash 在 32/33 任务上 low 档低于 xhigh 档——评测若不控制 effort 会系统性误判模型差距。

六、度量张力与判官分析
判官接受了参考集之外的 947 条发现与匹配参考集的 854 条（跨运行重复计数）；99 份 Opus 报告中存在被判有效但不计入 recall 的发现；两位判官对 Opus 发现的接受率约九成（Section E）。这说明：precision 高并不等于「没有多余发现」，大量有效发现落在参考集之外，参考集与计分口径本身是主要瓶颈。同时，主判官与被测最强模型同源（Claude Opus 5.5）构成潜在自偏好风险（合理推断）。

七、论证主线与结论
论文的论证链是：RSI 需要自审计 → 记录中确实存在可查证的错误 → 现有基准覆盖不到「论文前记录」中的错误 → 构造 FALSELEAD → 强模型单次只做到 38.9%，却能在多次运行合并后达 53.7%，六系统合并达 84.6% → 因此互补发现是可行监督信号，可训练更彻底的审计者。论文同时承认：这些发现是否真正改善「下一步试什么」的决策，仍是开放问题。

八、证据缺口（回原文核对清单）
- 参考集的具体构建流程（谁判定、如何与「团队后来纠正」对齐）、问题总数是否为 187。
- 人类专家基线、判官间一致性、成本表。
- 相关工作 [15][16][18] 与 SciΠvot 的完整文献信息。
- 作者单位信息在片段中不存在（institution 留空）。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与你的 agent 方向直接重合：FALSELEAD 是 agent benchmark，且新增了「开放式目标定位」的评测设定（不给定 claim、不给定问题），对 agent 评测方法论有直接借鉴价值。

## 基本信息

- 作者：Xingdi Yuan, Chang Su, Zigeng Xu, Raphael Tang, Hyunwoo Lee, Adam Vawda, Emine Yilmaz, Zhengyan Shi, Yao Lu
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.AI, cs.CL
- 日期：2026-12-14
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.23467v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成的数字与表述主要依据 retrieved_evidence 的 Introduction/Results/References 片段（含 Table 3 与提示词片段），heuristic_draft 内容为零散错乱行、核对后基本弃用；凡片段截断或被推断处均已在句中标注「推断」或「需回原文核对」，PDF 片段不含作者单位信息所以 institution 留空。
