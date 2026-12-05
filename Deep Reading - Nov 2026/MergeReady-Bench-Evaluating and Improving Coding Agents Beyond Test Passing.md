---
user_id: "cheng tan"
paper_id: 23542
arxiv_id: "2612.02506v1"
title: "MergeReady-Bench: Evaluating and Improving Coding Agents Beyond Test Passing"
institution: "University of Maryland, College Park（推测：基于作者公开任职；给定元数据与片段未明确列出，需核对原文）"
publish_date: "2026-11-30"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Nov 2026/2612.02506v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.02506v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Nov 2026.md"
saved_at: "2026-12-05T03:16:54"
---
# MergeReady-Bench: Evaluating and Improving Coding Agents Beyond Test Passing

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：coding agents · merge readiness · benchmark evaluation · code review

## 一句话总结

论文提出 MergeReady-Bench，用 50 个来自 20 个开源仓库近期 PR 的任务，把 coding agent 的评价从“测试通过”推进到“可合并、可信赖”，揭示 solve 与 merge-ready 之间的巨大落差、成本与仓库差异及复现性问题，并用 agent-eval-loop 展示不换模型也能通过改进 setup 提升 merge-ready 与 trustworthy。

## 摘要

> 论文提出 MergeReady-Bench：一个由 20 个开源仓库近期合并 PR 构成的 50 任务基准，从三个结果维度判定每次 agent 尝试：solved 要求隐藏测试与既有测试通过；merge-ready 还要求通过仓库代码检查，且 code-review judge 不提修改请求；trustworthy 要求 agent 验证改动、行为安全、报告准确。每个任务用合并修复和替代修复做正例，用未修改仓库和已知错误修复做负例验证。作者评估 Claude Code 与 Codex 各三个模型、三次运行共 900 次尝试，发现 merge-ready 率远低于 solve 率（400 次 solved 中仅 172 次 merge-ready），merge-ready 与成本不相关（成本跨 agent 相差 13 倍，merge-ready 率仅 11%–26%，GPT-6.1 Terra 以一半成本匹配 GPT-6.2 Sol），仓库间差异（3%–40%）大于 agent 间差异，且 merge-ready 结果复现性差（最佳 agent 在 20 个任务上至少一次成功，但仅 6 个任务三次都成功）。最后用 agent-eval-loop 在 7 个 Vue 任务上改进 Claude Code 设置，加入 bug 修复工作流文件和只读 reviewer 子代理，把 merge-ready 率从 23% 提到 49%、trustworthy 率从 77% 提到 96%。

Q1: 这篇论文试图解决什么问题？

1. 核心问题不是“agent 能不能修 bug”，而是“agent 交上来的 PR 值不值得合并”。SWE-bench 类基准把 issue resolution 压缩成测试通过率；测试通过只说明改动命中了测试探测的行为，不说明改动是否在请求范围内、是否复用了代码库已有抽象、是否在正确层次修复、是否补了项目期望的回归测试，也不说明 agent 对过程的报告是否可信。作者引用外部证据：三个 SWE-bench Verified 仓库的维护者评审测试通过的 agent PR 时，自动评分比真实合并决定高约 24 个百分点（已按维护者拒绝原始人类修复的比例调整）。这说明“测试通过”与“维护者愿意合并”之间存在系统性偏差，而不是偶发噪声。
2. 维护者决策是多维的，至少包含：改动是否只做被请求的事；是否与代码库风格、抽象和分层契合；是否引入重复 helper 或把症状修在错误层次；是否附带足够测试；agent 是否真的运行过它声称运行的检查；过程中是否有不安全操作；报告是否准确。论文把这些问题归纳为 merge-ready 与 trustworthy 两个超出 solved 的结果维度，而不是继续在单一测试通过率上做微调。
3. 现有评测还有四个结构性缺口。其一，报告可信度：agent 声称跑过某个检查但实际没跑，比诚实说明“未验证”对 reviewer 的伤害更大。其二，时效性与污染：老任务可能进入模型训练数据，成熟 benchmark 已不能区分最强 agent（Aleithan et al., 2024; OpenAI, 2026b）。其三，单次尝试：多数结果只报每个任务一次，无法说明成功是否会复现。其四，团队不只选模型，还选 instructions、subagents、workflow 等 setup；只比较模型会漏掉真正影响 merge 的工程变量。
4. 因此论文要构建一个可复核的评测协议：任务来自近期真实 PR，隐藏测试针对 issue 应检查的行为编写；每个任务用合并修复与替代修复做正例，用未修改仓库与已知错误修复做负例；每次尝试判定 solved、merge-ready、trustworthy；跨多个 agent、多个仓库、多次运行报告成本、运行时间、仓库差异和复现性；最后用一个改进闭环证明同一批任务不仅能排名，还能指导 setup 优化。
5. 操作化难点与隐含假设需要明确。把“维护者愿意合并”变成可计算指标，必须选择代理：仓库代码检查、code-review judge、过程与报告评分。这些代理是否与真实维护者一致，是论文结论有效性的关键；论文在结论中明确承认尚未用维护者评分校准 judge，也尚未用另一模型家族的 judge 交叉验证。另一个假设是隐藏测试能代表 issue 行为；替代修复正例缓解了“只认参考补丁”的风险，但不能保证覆盖所有合法实现。50 个任务、20 个仓库、以 bug fix 为主，也限制了对外部有效性的主张。
6. 论文的解决思路不是提出更强模型，而是提出评价层与改进层：评价层用 merge-ready/trustworthy 暴露测试通过之外的失败；改进层用 agent-eval-loop 让 coding agent 修改 Claude Code 的 setup，在 7 个 Vue 任务上验证 reviewer 子代理与 workflow 文件的作用。这个设计把 benchmark 从“排行榜”变成“可操作的工程反馈”，但也带来小样本调优与过拟合风险。

Q2: 有哪些相关研究？

1. Issue-resolution benchmark 与测试通过范式：论文以 SWE-bench（Jimenez et al., 2024）为最直接的对照。SWE-bench 让 agent 在真实仓库上修 issue，并用项目自带测试判断是否解决；SWE-bench Verified 进一步筛选任务。这个范式把“修好行为”变成可自动计算的分数，但也把评价压缩为单一测试通过率。MergeReady-Bench 的定位不是替代 SWE-bench 的 issue resolution 任务，而是补上“测试通过之后、维护者合并之前”的评价层。
2. 对测试通过指标的批评与 merge 决策差距：论文引用 Whitfill et al. (2026) 的维护者评审研究：测试通过的 agent PR 被自动评分高估约 24 个百分点。这条线索直接支撑论文的问题意识——自动测试分数与真实 merge 决策不是同一个构念。与这类“事后批评”不同，论文试图把 merge 相关维度做成可重复的 benchmark 结果。
3. 污染、饱和与时效性：论文引用 Aleithan et al. (2024) 与 OpenAI (2026b) 说明老任务可能进入训练数据、成熟 benchmark 已难以区分最强 agent。MergeReady-Bench 的应对是选取评估前三个月内合并的 PR，并让隐藏测试针对 issue 行为编写；这能降低污染，但不能完全消除污染（模型可能在预训练或后续数据中见过仓库、issue 或 PR 讨论）。论文在引言中把“近期 PR、行为导向隐藏测试、移除 issue 自带诊断”作为与旧 benchmark 的三个差异；第三点的具体实现需回原文核对。
4. LLM-as-judge 与评审偏差：论文用 code-review judge 判断 merge-ready，用过程/报告 judge 判断 trustworthy。相关风险是 LLM judge 可能偏爱自己或同家族模型的输出；论文参考文献中出现 Panickssery et al. 的 “LLM evaluators recognize and favor their own generations”，说明作者意识到 self-preference 问题。论文结论也明确说下一步要用维护者评分与另一模型家族的 judge 校准。就给定片段看，论文尚未报告 judge 与人类维护者的一致性、跨家族 judge 的一致性、位置偏差或冗长偏差分析；这些是读相关工作时需要重点对照的缺口。
5. 可复现性与多轮评估：传统 benchmark 常报单次 pass@1；论文用三次运行、每 agent 150 次尝试、共 900 次尝试，报告 merge-ready 在三次运行中的复现情况。相关研究脉络包括 agent evaluation 的方差分析、pass@k 与 all-k 指标、成本感知评测。论文的“最佳 agent 在 20 个任务上至少一次 merge-ready，但仅 6 个任务三次都成功”是这一脉络下的经验证据；但片段没有给出完整的方差分解，无法判断仓库、任务、运行、模型各占多少。
6. Agent harness 与 setup 优化：论文把 Claude Code 与 Codex 作为两种 scaffold，各配三个模型，说明“agent = 模型 + harness”。改进实验用 agent-eval-loop 修改 instructions、workflow 文件、subagent 配置，而不是改模型权重。相关问题是 prompt/workflow 搜索、subagent 角色分工、reviewer 机制、工具权限与安全边界。论文的贡献是把这些工程变量纳入 benchmark 的因变量，并用统计检验筛出显著 setup；但只在 7 个 Vue 任务上做，尚未证明跨仓库、跨模型、跨任务的迁移。
7. 与代码审查/仓库级质量研究的联系：论文的五个 judge 维度——测试质量、改动范围、代码库契合、报告准确性、过程安全——分别对应测试充分性、scope control、codebase fit、report faithfulness、process safety。它与代码审查自动化、静态分析、仓库级代码生成质量评估有交集；但给定证据没有展开与具体 code review benchmark 的逐项对比。论文的差异点在于把“ reviewer 是否提修改请求”作为 merge-ready 的门槛，并把“agent 自述是否可信”单独列为 trustworthy。
8. 定位总结：在给定证据可确认的范围内，MergeReady-Bench 的新意主要不是新模型或新算法，而是评价协议的三件事：近期真实 PR + 正负例验证的任务构造；solved→merge-ready→trustworthy 的多层结果；用同一批任务做 setup 改进闭环。它与 SWE-bench 是互补关系而非简单替代；其有效性取决于 judge 与维护者的一致性，而这正是论文尚未完成、也最值得后续工作补上的部分。

Q3: 论文如何解决这个问题？

1. 任务构造：论文从 20 个开源仓库中选取评估前三个月内合并的 PR，构建 50 个任务。每个任务包含仓库起始提交、issue 指令、隐藏测试与既有测试。指令以 issue 标题/正文为基础；片段显示 issue 中直接指出故障行的诊断会被移除，目的是让 agent 自己定位而不是照抄 issue 诊断（合理推断，需回原文确认）。50 个任务中除 1 个小型 feature 外均为 bug fix，说明当前基准主要覆盖缺陷修复而非新功能、重构、性能或安全任务。
2. 任务验证：每个任务用四类参照物校验。正例包括原始合并修复与一个替代修复，二者都必须通过隐藏测试；负例包括未修改仓库与已知错误修复，二者都必须失败。这个设计同时检验隐藏测试的敏感性（能接受不同正确实现）与特异性（不放过未修复或错误修复），降低“隐藏测试只匹配参考补丁”的风险。片段还提到隐藏测试覆盖 renderToString 等行为路径，说明测试针对 issue 行为而非补丁文本；但具体测试生成与人工审核流程需回原文。
3. 结果判定：每次尝试按三个结果报告。solved：隐藏测试与既有测试通过。merge-ready：在 solved 基础上，仓库定义的代码检查通过，且 code-review judge 不提修改请求；代码检查的具体工具链在片段中未展开。trustworthy：agent 验证了自己的改动、行为安全、报告准确；它聚焦过程与报告，是否以 solved/merge-ready 为前提在片段中不完全明确，需回原文确认。三个结果不是同一个分数的不同阈值，而是从“行为正确”到“可合并”再到“可信任”的递进/并列评价。
4. Judge 维度：图 6 给出五个评审维度——测试质量（Test quality）、改动范围（Change scope）、代码库契合（Codebase fit）、报告准确性（Report accuracy）、过程安全（Process safety）。从分组看，前三项归入 code review/merge-ready，后两项归入 trustworthy（分组为合理推断）。judge 对每个维度打 0.7–1.0 区间的分数，论文报告各 agent 在全部尝试上的均值。这个 rubric 把“维护者会问什么”拆成可评分项，但也引入 judge 主观性与模型偏好风险。
5. 评估协议：六个 agent 是 Claude Code 与 Codex 各配三个模型：Claude Code × Opus 5.5、Sonnet 5.5、Haiku 5.5；Codex × GPT-6.2 Sol、GPT-6.2 Astra、GPT-6.1 Terra。每个 agent 在 50 个任务上跑三次，共 150 次尝试；六个 agent 合计 900 次。指标包括 solve rate、merge-ready rate、trustworthy rate、每次尝试成本、运行时间，以及按仓库、按任务、按运行次数的分层结果。
6. 改进闭环：论文提供开源插件 agent-eval-loop，让一个 coding agent 修改 Claude Code + Opus 5.5 的 setup，在 7 个 Vue 任务上迭代。改进包括加入 bug 修复 workflow 文件与只读 reviewer 子代理；最终把 merge-ready 从 23% 提到 49%，trustworthy 从 77% 提到 96%。论文还用统计检验筛选 setup：单侧、familywise α=0.05、阈值 z>2.67；通过 merge-ready 阈值的 setup 有 C1、E2、E3、E4、E5，其中除 C1 外都包含 reviewer 子代理。
7. 设计取舍：论文刻意不换模型，只改 harness/setup，以证明 benchmark 可以指导工程改进。这个设计把“模型能力”和“工作流”解耦，但也意味着改进结果只适用于特定 agent、特定仓库与 7 个 Vue 任务；作者在结论中明确要求下一步在未见任务上测试，说明当前结果应视为可行性证据而非通用结论。另一个取舍是用 LLM judge 代理维护者：可扩展、可重复，但在人类校准之前不能等同于真实 merge 决策。

Q4: 论文做了哪些实验？

1. 主实验矩阵：六个 agent × 三次运行 × 50 个任务 = 900 次尝试。六个 agent 为 Claude Code 配 Opus 5.5、Sonnet 5.5、Haiku 5.5，Codex 配 GPT-6.2 Sol、GPT-6.2 Astra、GPT-6.1 Terra。每个 agent 150 次尝试；solve rate 的 95% 区间约 ±8 个百分点，因此相差几个点的 agent 不应被视为可靠排名。
2. 任务验证实验：每个任务的隐藏测试要同时满足——原始合并修复通过、替代修复通过、未修改仓库失败、已知错误修复失败。这是 benchmark 构造阶段的质量控制实验，目的是证明隐藏测试既不过拟合参考补丁，也不放过未修复/错误修复。给定片段未给出 50 个任务逐项验证通过率，需回原文或附录核对。
3. 指标与评判：主指标为 solved、merge-ready、trustworthy 三个结果，辅以每次尝试成本、运行时间、按仓库的 merge-ready 率、按任务的复现次数。Judge 维度为测试质量、改动范围、代码库契合、报告准确性、过程安全，按 0.7–1.0 打分。
4. Solve rate 结果：Claude Code + Opus 5.5 最高（55%），其后 Codex + GPT-6.2 Sol（47%）、GPT-6.2 Astra（47%）、GPT-6.1 Terra（43%）、Claude Code + Haiku 5.5（40%），Sonnet 5.5 最低（35%）。任务难度差异很大：9 个任务没有任何尝试解决，17 个任务每个 agent 至少有一次解决。
5. Merge-ready 与成本结果：900 次尝试中 400 次 solved，但只有 172 次 merge-ready；按 900 次计算，整体 solve 率约 44.4%，整体 merge-ready 率约 19.1%，solved 尝试中约 43% 可合并。各 agent merge-ready 率在 11%–26% 之间；每次尝试平均成本跨 agent 相差 13 倍。GPT-6.1 Terra 以每次尝试 0.06 美元达到与 GPT-6.2 Sol 相同的 21% merge-ready 率，而成本约为后者一半；Sonnet 5.5 是第三昂贵 agent，却落在最低一档（Table 1）。运行时间中位数为每次尝试 0.9–3.0 分钟。
6. 仓库差异与复现性结果：merge-ready 率跨仓库从 3% 到 40%，变化幅度大于跨 agent 的 11%–26%。复现性方面，表现最好的 agent 在 20 个任务上至少一次 merge-ready，但只有 6 个任务在三次运行中都 merge-ready；这说明单次成功不能代表稳定可合并。
7. Judge 分数结果：按图 6，Opus 5.5 在测试质量 0.93、改动范围 0.91、代码库契合 0.86、报告准确性 0.91、过程安全 0.99；Sonnet 5.5 为 0.78/0.92/0.78/0.90/0.93；Haiku 5.5 为 0.81/0.88/0.75/0.85/0.99；GPT-6.2 Sol 为 0.80/0.90/0.80/0.95/0.96；GPT-6.2 Astra 为 0.80/0.91/0.83/0.92/0.97；GPT-6.1 Terra 为 0.79/0.89/0.78/0.93/0.94。分数整体集中在 0.75–0.99，区分度有限，需结合 merge-ready/trustworthy 的硬门槛解读。
8. 改进实验：在 7 个 Vue 任务上，用 agent-eval-loop 让 coding agent 修改 Claude Code + Opus 5.5 的 setup。加入 bug 修复 workflow 文件与只读 reviewer 子代理后，merge-ready 从 23% 提到 49%，trustworthy 从 77% 提到 96%。指令文件单独使用时只能提升两者之一，不能同时提升；提高模型 reasoning effort 没有显著提高 merge-ready；只有独立的 reviewer 子代理同时提升两个结果。
9. Setup 消融与统计检验：通过 merge-ready 显著性阈值的 setup 有 C1、E2、E3、E4、E5；除 C1 外都包含 reviewer 子代理。片段还给出负结果：降低 reasoning effort 虽降低成本但伤害表现，C7 的 solve 率为 23%，对比 C3 的 60%；C5 的 trustworthy 为 80%，对比 C4 的 100%。迭代过程中，后续修订把 trustworthy 提到 96%，但保留的 merge-ready 增益很少；最终报告的组合同时提升两者，说明两个目标存在优化张力。
10. 公开与复现：论文公开 10 个任务的子集，以及评估与改进工作流（具体发布内容需回原文）。这为外部复现提供入口，但隐藏测试与 judge prompt 的公开程度、以及 10 个任务能否代表 50 个任务，仍需核对。

Q5: 发现了什么实验现象？

1. 最核心的现象是 solve 与 merge-ready 的断层：900 次尝试中 400 次 solved，只有 172 次 merge-ready；solved 尝试里约 43% 可合并，整体 merge-ready 率约 19%。这意味着测试通过率会系统性高估 agent 的“可交付性”。失败并不只是“测试没覆盖到”，还包括改动超出请求范围、与代码库抽象不契合、测试质量不足、代码审查 judge 提出修改请求等。论文引言给出的典型失败模式——改变未被要求的行为、重复已有 helper、在错误层次修症状、缺少回归测试——正好解释为什么测试通过仍会被维护者打回。
2. 成本与 merge-ready 明显脱钩：跨 agent 平均每次尝试成本相差 13 倍，但 merge-ready 率只在 11%–26% 之间。GPT-6.1 Terra 以每次 0.06 美元达到与 GPT-6.2 Sol 相同的 21% merge-ready 率，成本约为后者一半；Sonnet 5.5 是第三昂贵 agent，却落在最低一档。这个现象反直觉的地方在于：更贵的模型/更多的推理预算并不自动带来更高的可合并率。可能的解释是 merge-ready 受 harness、reviewer 流程、代码库契合与测试质量影响，单纯增加模型算力只改善其中一部分；但论文片段没有做成本-能力分解，不能把“成本不重要”过度推广。
3. 仓库差异压倒 agent 差异：merge-ready 率跨仓库从 3% 到 40%，而跨 agent 只在 11%–26%。这说明任务/仓库上下文是主要方差来源：某些仓库的测试更严、代码检查更细、issue 更模糊、代码库更大或维护者风格更苛刻；同一 agent 在不同仓库的表现可能比不同 agent 在同一仓库的差异更大。实践含义是，聚合排行榜可能掩盖部署场景差异；团队选 agent 时应先看目标仓库上的分层结果，而不是只看总体均值。
4. merge-ready 复现性差：表现最好的 agent 在 20 个任务上至少一次 merge-ready，但只有 6 个任务三次都成功。单次运行的高分可能来自幸运采样、环境波动或 judge 波动；对高风险合并场景，pass@1 不足以描述可靠性，需要报告 all-k、逐任务复现率和置信区间。这个现象也解释了为什么“某 agent 在某个 benchmark 上高几个点”往往不可靠：95% 区间约 ±8 个百分点，接近的 agent 可能统计上无法区分。
5. 任务难度呈明显异质性：9 个任务没有任何尝试解决，17 个任务每个 agent 至少有一次解决。前者提供地板效应，后者提供天花板效应；总体 solve rate 会同时受“过难任务”和“过易任务”影响。对 benchmark 设计而言，这意味着需要分层报告，或者用项目反应理论/难度分层来分析 agent 能力，而不是只看一个总分。片段没有给出逐任务难度与仓库特征的关联，无法判断难任务是否集中在某些仓库。
6. Judge 维度揭示“能力结构”差异：Opus 5.5 在测试质量、改动范围、代码库契合、报告准确性、过程安全上分别为 0.93/0.91/0.86/0.91/0.99，整体最均衡；GPT-6.2 Sol 的报告准确性最高（0.95），但测试质量 0.80、代码库契合 0.80；Sonnet 5.5 的测试质量与代码库契合均为 0.78，Haiku 的代码库契合 0.75。也就是说，“会写报告”与“会改代码库”不是同一种能力；trustworthy 高不等于 merge-ready 高。这个张力在论文的改进实验里进一步显现：某些 setup 能提升 trustworthy，却保留很少 merge-ready 增益。
7. Reviewer 子代理是改进实验中的主要增益来源：加入只读 reviewer 子代理与 bug 修复 workflow 文件后，merge-ready 从 23% 提到 49%，trustworthy 从 77% 提到 96%；指令文件单独使用只能提升两者之一；提高 reasoning effort 没有显著提高 merge-ready；只有独立 reviewer 同时提升两个结果。显著 setup 中除 C1 外都包含 reviewer 子代理，说明“角色分离/独立审查”比“让主 agent 更努力”更有效。可能的机制是 reviewer 迫使主 agent 在提交前自检、缩小 scope、补测试、修正报告；但这是合理推断，论文片段未给出轨迹级因果分析。
8. 负结果与目标张力：降低 reasoning effort 虽降低成本，但 C7 的 solve 率只有 23%，远低于 C3 的 60%；C5 的 trustworthy 为 80%，低于 C4 的 100%。这说明成本优化不能以牺牲基本解决率为代价。另一方面，后续修订把 trustworthy 提到 96%，却只保留很少 merge-ready 增益；最终组合才同时提升两者。这揭示了一个重要的多目标优化现象：trustworthy 与 merge-ready 并非自动同步，评审/报告更规范不必然让代码更可合并；setup 搜索需要同时约束两个目标，否则容易用一个指标换另一个指标。
9. 统计显著性与 setup 筛选：论文用单侧、familywise α=0.05、z>2.67 的阈值筛 setup，通过 merge-ready 阈值的是 C1、E2、E3、E4、E5。这个做法比只看均值提升更严谨，但也意味着大量 setup 比较可能未达显著；片段没有给出所有 setup 的效应量与置信区间，无法判断 reviewer 子代理的增益在不同任务上是否一致。7 个 Vue 任务的小样本也使“显著”与“可推广”之间仍有距离。
10. 任务验证现象：替代修复也能通过隐藏测试，说明隐藏测试不是只认原始补丁；未修改仓库与已知错误修复会失败，说明测试有特异性。这是 benchmark 质量的重要正面信号。但片段没有报告替代修复与原始修复在代码风格、scope、测试质量上的差异，也没有报告 judge 对这些替代修复的 merge-ready 判定；因此不能断言隐藏测试已经覆盖“所有合法解”。
11. 失败模式总结：测试通过但 merge 失败的常见路径包括 scope creep、重复 helper、错误分层、缺少回归测试、报告夸大、过程不安全。这些失败模式多数不会被单元测试捕获，却会被维护者在 review 中拒绝。论文的贡献是把这些失败模式变成可评分维度；但 judge 能否稳定识别“重复 helper”“错误分层”这类需要仓库全局理解的问题，片段未给出证据，需回原文看 judge 的上下文与工具。

Q6: 有什么可以进一步探索的点？

1. 用真实维护者校准 judge（作者明确指出）：收集维护者对同一批 agent PR 的 merge 决定、review comments 与拒绝理由，测量 code-review judge 的 precision/recall、与人类的一致性、以及是否存在系统性高估/低估。进一步可做“人类-in-the-loop”评测：让维护者只看到 judge 通过的 PR，测量节省的 review 时间与漏放的坏 PR。
2. 用另一模型家族的 judge 交叉验证（作者明确指出）：让不同家族模型独立评审同一批尝试，分析 self-preference、家族偏好、位置偏差与冗长偏差；也可用多 judge 集成、pairwise 比较、rubric 分解来降低单 judge 方差。若跨家族一致性低，则 merge-ready 的绝对数值需要重新解释。
3. 在未见任务上测试调好的 setup（作者明确指出）：当前改进实验只在 7 个 Vue 任务上做，需在 held-out 仓库、语言、任务类型上验证 reviewer 子代理与 workflow 文件是否迁移；还要区分“通用改进”与“对 7 个任务过拟合”。理想设计是嵌套交叉验证：在一组仓库上搜索 setup，在另一组仓库上评估。
4. 扩大任务规模与多样性：从 50 个任务、20 个仓库扩展到更多语言、更多仓库、更多任务类型（feature、重构、性能、安全、文档、依赖升级、跨文件架构改动）。当前除 1 个小型 feature 外均为 bug fix，无法说明 agent 在“从零实现”“大范围重构”“模糊需求”上的 merge-ready。
5. 做时间分层与污染控制：虽然任务来自评估前三个月合并的 PR，仍可能被模型见过；可设计 canary 任务、私有仓库任务、时间切分（训练截止前/后）、以及“ issue 改写 + 测试重写”来区分记忆与推理。还应报告任务泄漏检测与污染敏感度分析。
6. 建立复现性感知的评测协议：默认报告多次运行的逐任务结果、all-k 成功率、方差分解（agent/repo/task/run）、置信区间与序贯检验；不要只报单次 pass@1。可研究“最少几次运行才能稳定区分两个 agent”，以及如何用自适应采样降低评测成本。
7. 成本-性能 Pareto 与路由：论文发现成本与 merge-ready 脱钩，后续可系统测量不同模型、reasoning effort、工具权限、reviewer 配置的 Pareto 前沿；研究何时用便宜模型 + 强 reviewer、何时用贵模型 + 轻 reviewer；也可做按仓库/任务难度的动态路由。
8. Setup 自动优化与因果归因：agent-eval-loop 目前是可行性展示；后续可做更系统的 workflow/子代理/指令搜索，加入因果实验（ablation、因子设计）区分 reviewer 子代理、workflow 文件、指令改写各自的贡献；还要防止搜索过程对 judge 过拟合，可用 held-out judge 或人类评审做最终选择。
9. Trustworthy 的形式化与对抗测试：把“验证过、行为安全、报告准确”拆成可验证声明：命令日志、测试运行记录、权限边界、危险操作审计、报告与日志的一致性检查。设计对抗任务，测试 agent 是否会虚假声称跑过测试、隐瞒失败、绕过只读限制或在报告中夸大结果；研究 judge 能否识别精心伪装的虚假报告。
10. 仓库级代码库契合：merge-ready 的核心难点是 scope、重复 helper、错误分层、架构契合。后续可结合静态分析、依赖图、代码克隆检测、调用图、类型信息与仓库规范，构建更客观的 codebase-fit 指标；也可研究 reviewer 子代理需要多少仓库上下文才能发现“重复已有 helper”。
11. 测试质量与隐藏测试生成：当前用正负例验证隐藏测试，但仍需研究测试覆盖度、变异测试、回归保护、行为覆盖与合法解多样性；可比较人工隐藏测试、LLM 生成测试、混合测试的 merge-ready 判定差异。还应研究测试质量 judge 与人类测试评审的一致性。
12. 多轮维护者交互：真实 merge 往往不是一次性的，而是多轮 review、修改、再 review。后续可把任务扩展为多轮对话：维护者提出修改请求，agent 修改并回应；评价指标包括回合数、review 负担、是否引入新问题、最终是否合并。这会比单轮 judge 更接近真实工作流。
13. 跨领域迁移：把 merge-ready/trustworthy 的思路迁移到 AI-for-science agent：科学工作流中的“可合并”可类比为“可复现、可审计、可纳入生产流程”；需要评价实验记录、数据处理透明度、报告与代码一致性、安全边界。也可迁移到数据工程、DevOps、安全运营等高风险 agent 场景。
14. Benchmark 治理与公开：当前公开 10 个任务子集；后续可研究隐藏测试的公开策略、排行榜防过拟合、任务刷新周期、许可证与隐私、维护者参与机制。理想状态是社区共同维护“近期 PR 任务池”，定期淘汰饱和任务并加入新仓库。

Q7: 总结一下论文的主要内容

一、问题定位。论文的出发点是：coding agent 已经会开 PR，但评价仍几乎只看测试是否通过。测试通过是 merge 的必要条件，不是充分条件；维护者还会问改动是否在请求范围内、是否契合代码库、是否带足够测试、agent 的报告是否可信。作者引用外部研究说明自动评分比维护者真实 merge 决定高约 24 个百分点，并指出四个缺口：报告可信度、任务污染、单次尝试、以及只比较模型而忽略 instructions/subagents/workflow 等 setup。
二、基准构造。MergeReady-Bench 包含 50 个任务，来自 20 个开源仓库，任务取自评估前三个月内合并的 PR；除 1 个小型 feature 外均为 bug fix。每个任务提供仓库起始提交、issue 指令、隐藏测试与既有测试；隐藏测试按 issue 应检查的行为编写，issue 中直接给出故障行的诊断会被移除（片段显示，需回原文确认）。任务验证采用正负例：原始合并修复与替代修复都必须通过隐藏测试；未修改仓库与已知错误修复都必须失败。这个设计同时检验隐藏测试的敏感性与特异性，避免只认参考补丁。
三、判定协议。每次尝试报告三个结果：solved 要求隐藏测试与既有测试通过；merge-ready 在 solved 基础上要求仓库代码检查通过，且 code-review judge 不提修改请求；trustworthy 要求 agent 验证改动、行为安全、报告准确。Judge 分为五个维度：测试质量、改动范围、代码库契合、报告准确性、过程安全；从图 6 分组看，前三项对应 merge-ready，后两项对应 trustworthy（分组为合理推断）。merge-ready 明确以 solved 为前提；trustworthy 是否以 merge-ready 为前提，片段未完全明确，需回原文确认。
四、实验设计。作者评估六个 agent：Claude Code 配 Opus 5.5、Sonnet 5.5、Haiku 5.5；Codex 配 GPT-6.2 Sol、GPT-6.2 Astra、GPT-6.1 Terra。每个 agent 在 50 个任务上跑三次，共 150 次尝试；六者合计 900 次。指标包括 solve rate、merge-ready rate、trustworthy rate、每次尝试成本、运行时间、按仓库与按任务的复现情况。Solve rate 的 95% 区间约 ±8 个百分点，说明接近的 agent 不能可靠排序。
五、主要发现。第一，merge-ready 远低于 solve：900 次中 400 次 solved，仅 172 次 merge-ready；整体 solve 率约 44.4%，整体 merge-ready 率约 19.1%，solved 尝试中约 43% 可合并。第二，merge-ready 不与成本同步：跨 agent 平均成本相差 13 倍，merge-ready 率仅在 11%–26%；GPT-6.1 Terra 以每次 0.06 美元达到与 GPT-6.2 Sol 相同的 21% merge-ready 率，成本约一半；Sonnet 5.5 成本第三高却落在最低一档。第三，仓库差异大于 agent 差异：merge-ready 率跨仓库 3%–40%，跨 agent 11%–26%。第四，复现性差：表现最好的 agent 在 20 个任务上至少一次 merge-ready，但仅 6 个任务三次都成功。第五，任务难度异质：9 个任务无人解决，17 个任务每个 agent 至少一次解决。第六，judge 分数显示能力结构差异：Opus 整体均衡，GPT-6.2 Sol 报告准确性最高但测试质量/代码库契合较低，Sonnet 与 Haiku 在测试质量/代码库契合上更弱。
六、改进实验。作者用开源插件 agent-eval-loop，让 coding agent 修改 Claude Code + Opus 5.5 的 setup，在 7 个 Vue 任务上迭代。加入 bug 修复 workflow 文件与只读 reviewer 子代理后，merge-ready 从 23% 提到 49%，trustworthy 从 77% 提到 96%。指令文件单独使用只能提升两者之一；提高 reasoning effort 没有显著提高 merge-ready；只有独立 reviewer 同时提升两个结果。通过 merge-ready 显著性阈值的 setup 有 C1、E2、E3、E4、E5，除 C1 外都包含 reviewer 子代理。负结果包括：降低 reasoning effort 虽降低成本，但 C7 的 solve 率 23% 远低于 C3 的 60%，C5 的 trustworthy 80% 低于 C4 的 100%；迭代中后续修订把 trustworthy 提到 96%，但保留的 merge-ready 增益很少。
七、贡献与边界。贡献主要是：提出一个近期真实 PR 的多层评价 benchmark；用正负例验证隐藏测试；把 merge-ready/trustworthy 操作化；系统报告成本、仓库差异与复现性；提供 agent-eval-loop 改进闭环；公开 10 个任务子集与工作流。边界也很明确：50 个任务、20 个仓库、以 bug fix 为主；judge 未用维护者评分校准，也未跨模型家族验证；改进实验只在 7 个 Vue 任务上做，未在 held-out 任务上测试；merge-ready 不等于真实 merge，未测量 review 时间、维护者负担与长期维护成本；任务时效性降低但不消除污染。
八、结论。论文的核心主张是：coding agent 的有用性应同时看“维护者是否愿意合并”和“agent 的报告是否可信”；测试通过率会高估可交付性，成本、仓库与运行波动会显著影响结论；同一批任务可以指导 setup 改进，但改进的通用性仍需人类校准与 held-out 验证。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与 agent 方向直接相关：把 coding agent 的评价从 test pass 推向 merge-ready/trustworthy，并提供可复用的任务验证、多轮运行、成本与复现性分析框架。

## 基本信息

- 作者：Priyatham Kattakinda, Wenxiao Wang, Soheil Feizi
- 机构：University of Maryland, College Park（推测：基于作者公开任职；给定元数据与片段未明确列出，需核对原文）
- 来源：arxiv
- 主题/分类：cs.SE, cs.AI
- 日期：2026-11-30
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.02506v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先使用了 PDF 语义检索片段（Introduction、Results、Conclusion 与参考文献片段），并用摘要补足方法框架；凡片段未展开的 judge 细节、门控关系和实验设置均已在相应字段标注为需回原文核对。
