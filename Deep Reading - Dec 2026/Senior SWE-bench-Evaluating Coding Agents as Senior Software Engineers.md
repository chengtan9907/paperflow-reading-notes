---
user_id: "cheng tan"
paper_id: 25981
arxiv_id: "2612.35119v1"
title: "Senior SWE-bench: Evaluating Coding Agents as Senior Software Engineers"
institution: "Snorkel AI（合理推断，依据论文主页域名 senior-swe-bench.snorkel.ai；作者完整机构列表未在提供的元数据或正文片段中明示）"
publish_date: "2026-12-21"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.35119v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.35119v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-26T14:50:35"
---
# Senior SWE-bench: Evaluating Coding Agents as Senior Software Engineers

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：coding agents · software engineering benchmark · llm-as-a-judge · verification agent

## 一句话总结

论文提出 Senior SWE-bench，用 100 个来自真实资深工程工作、自然欠指定的任务（50 public、50 held-out）和按解动态编写测试的 verification agent 与 grounded taste judge 两套评分机制，评估 46 个前沿编码 agent 配置，发现最佳行为正确率 avg@3 为 60.7%，但计入代码品味后的最佳 overall avg@3 仅 34.6%，且 correctness 与 taste 排名常不一致。

## 摘要

> Coding agents are expected to perform like senior engineers: they are tasked with building features from underspecified requirements, investigating and fixing bugs from user-reported symptoms, and writing high-quality code that meets broader codebase standards. However, popular benchmarks evaluate agents like "junior" software engineers, with highly specified instructions and a focus on behavioral correctness alone. This gap is a consequence of standard grading approaches: pre-written verifiers require full interface specification while LLM-as-a-judge approaches give up the reliability of executing code. Neither can reliably grade senior-level work, which admits many valid solutions that differ in quality. We close the gap with two mechanisms: a verification agent that writes verifier tests adapted to each solution, and a taste judge that assesses code quality in a grounded manner. Using these techniques, we built Senior SWE-bench, a benchmark of 100 tasks (50 public and 50 held-out to resist contamination) drawn from real senior engineering work. Tasks are "design-and-build" (e.g., new features addressing user stories) or "investigate-and-fix" (e.g., diagnosing and solving complex bugs), and instructions are naturally underspecified (on average, 26% of the median length of those in SWE-Bench Pro). Evaluating 46 frontier agent configurations with these grading mechanisms, we find that the best behavioral-correctness avg@3 is 60.7%, while the best overall avg@3 (which also considers taste) is only 34.6%. More broadly, we show that for frontier agents, correctness and taste rankings often diverge, and that Senior SWE-bench tasks can reveal trends in model behavior.

Q1: 这篇论文试图解决什么问题？

论文试图解决的问题不是简单地让 coding benchmark 的题目更难或把指令写得更像用户说话，而是：如何可靠地评估编码 agent 是否具备 senior software engineer 的工作能力。论文把这一能力拆成三类表现：在欠指定需求下构建 feature；从用户报告的症状出发调查并修复 bug；写出符合更广泛代码库标准的高质量代码。真实使用中，agent 接收的往往是自然语言中的不完整目标，需要自行补齐隐含上下文、做系统设计、开展 runtime investigation；background agent 从 Slack 等界面接收指令并在 sandbox 中开始工作时，还可能需要额外环境设置。与此相反，主流 benchmark 的 bug 任务常直接给出根因线索，feature 任务常写明精确接口和行为，评估重点是 behavioral correctness，这更像在考 junior engineer。作者强调，这一差距的根源在于评分机制而非任务文案：预写 verifier 以代码测试执行候选解，可靠但要求完整接口规范，无法适配欠指定指令允许的多个有效解；LLM-as-a-judge 能处理开放性，却放弃代码执行带来的可靠性，难以稳定判断 senior-level 产出。更深一层的问题是，senior 工作允许多个都正确但质量不同的解，因此仅看行为正确性不足以区分能跑与值得合并。论文的隐含假设包括：真实 senior 任务可以被抽成 100 个可评分任务；verification agent 能针对候选解生成足够的测试；taste judge 能近似人类对代码质量的判断；correctness 与 taste 应作为两个可分离维度。需要说明的是，所给材料只有摘要、Introduction、Conclusion 与检索片段，任务构造细节、评分公式完整定义和 human validation 设计仍需回原文核对，以上对任务分层与评分瓶颈的表述主要由摘要和 Introduction 明确支持。

Q2: 有哪些相关研究？

从提供的 References 片段与 Introduction 可见，论文的相关工作至少覆盖四条线。第一是 SWE-bench 系列与多语言/多任务变体，例如 Multi-SWE-bench（多语言 issue 解决基准），以及作为指令长度参照的 SWE-Bench Pro；这些工作代表了以真实仓库 issue 和测试为中心的行为正确性评估传统。第二是评分范式：预写测试/可执行 verifier、LLM-as-a-judge（片段中出现 Judging LLM-as-a-judge with MT-Bench and Chatbot Arena）、rubric-based 质量评分（FrontierCode 用 maintainer-designed rubrics 评分）以及 instruction scoring 等路径；论文的定位是同时保留可执行验证的可靠性并处理欠指定指令的多样性。第三是代码质量与可维护补丁研究，片段中引用了 Qi et al.、Smith et al.、Mäntylä & Lassenius、Beller et al. 等关于 patch 质量/可维护性的工作，说明 taste 评分并非凭空提出，而是承接软件工程中对补丁质量的研究。第四是 contamination 与 benchmark 设计，Senior SWE-bench 通过 50 public + 50 held-out 和可刷新任务集来抵抗污染。与这些工作相比，论文的差异点在于：任务明确模拟 senior 工作的欠指定性，评分不依赖单一预写接口规范，而是让 verification agent 按解生成测试，同时用 taste judge 评估质量，并将 correctness 与 taste 分别报告。需要说明的是，提供的片段不足以完整重建 Related Work 的分类、引用范围和作者对既有基准的逐项比较，以上是基于可见引文与摘要的重构。

Q3: 论文如何解决这个问题？

论文的解决方案由 benchmark 设计、任务生成和评分机制三部分构成。1. Benchmark 设计：构建 100 个任务，50 个 public、50 个 held-out 以降低污染风险；任务来自真实 senior 工程工作，分为 design-and-build（围绕 user story 构建新功能）和 investigate-and-fix（诊断并修复复杂 bug）；指令自然欠指定，平均长度约为 SWE-Bench Pro 中位长度的 26%。2. 任务生成与审核：论文的 AI Use Statement 和 Section 3.2 片段说明，任务生成 pipeline 中 AI agents 与 expert software engineers 配对，共同构造和审核高质量任务；具体专家人数、背景、审核标准、任务来源仓库与筛选流程在提供片段中未完整给出。3. 评分机制：行为正确性分数为 C = (1/N) Σ_t c_t，其中 c_t 表示任务 t 上所有预写测试和 verification agent 编写的测试 case 是否全部通过；verification agent 会针对每个候选解编写 verifier tests，以适配欠指定指令允许多个有效解的特点。Taste 分数从片段可读为 T = (Σ_t c_t q_t) / (Σ_t c_t)，即按正确性 c_t 加权后的 judge 质量给分均值；q_t 的具体定义、judge 数量、prompt 与聚合方式需回原文核对。论文称 taste judge 以 grounded 方式评估代码质量，但 grounding 的具体形式在所给片段中未展开。Overall avg@3 同时考虑 taste，最佳 overall avg@3 为 34.6%。4. 验证：论文对 verification agent 和 taste judge 做了对齐人类标签与稳定性方面的严格验证。5. 设计权衡：动态 verifier 减少了对完整接口规范的依赖，但引入测试生成错误、方差与额外成本；taste judge 使代码质量评估可扩展，但不可避免带有主观性和 LLM judge 偏差。论文给出项目主页 senior-swe-bench.snorkel.ai（依据 Introduction 脚注）。

Q4: 论文做了哪些实验？

可确认的实验与评估包括以下五类。1. Benchmark 构建与任务设置：100 个任务，50 个 public、50 个 held-out；任务为 design-and-build 或 investigate-and-fix；指令自然欠指定，平均长度为 SWE-Bench Pro 中位长度的 26%；任务由 AI agents 与 expert software engineers 配对构造和审核（据 AI Use Statement 与 Section 3.2 片段）。2. 评分机制验证：论文对 verification agent 和 taste judge 进行与人类标签对齐和稳定性方面的验证。结论部分报告 verification agent 在欠指定指令任务上的评分错误明显少于替代方法（far fewer errors），taste judge 的表现与额外增加一名人类代码质量评审者相似。3. 主评测：使用上述评分机制评估 46 个 frontier agent configurations，报告 behavioral-correctness avg@3 与 overall avg@3 两类指标。摘要给出的关键数值是最佳 behavioral-correctness avg@3 为 60.7%，最佳 overall avg@3 为 34.6%。4. 排名与行为分析：论文报告对 frontier agents 而言 correctness 与 taste 排名经常分歧，Senior SWE-bench 任务可揭示模型行为趋势。5. 污染控制：通过 50 个 held-out 任务降低污染风险，并计划持续更新任务集与 leaderboard。需要明确的信息缺口：所给片段没有列出 46 个配置的具体模型/agent 名称、运行预算、采样参数、任务级置信区间、人类标注者数量与一致性指标、verification agent 的对照基线细节、taste judge 的 rubric 与 judge 数量、消融实验和失败案例分析；这些都需要回原文核对，不能从摘要外推。

Q5: 发现了什么实验现象？

实验现象可以归纳为五点。第一，行为正确性与整体质量之间存在显著落差：最佳 behavioral-correctness avg@3 为 60.7%，而计入 taste 后的最佳 overall avg@3 仅为 34.6%，相差约 26.1 个百分点。这是论文最醒目的结果，说明前沿 agent 在能通过行为测试与产出高质量代码之间仍有明显距离；仅按 correctness 评估会高估 senior-level 工作能力。第二，correctness 与 taste 的排名经常分歧：摘要明确说 frontier agents 的两类排名 often diverge，这意味着行为正确性排行榜不能直接替代代码质量排行榜，模型可能在测试通过率上领先但 taste 较低，反之亦然。第三，verification agent 在欠指定任务评分上错误更少：结论称其 far fewer errors than alternative methods，表明按解动态编写测试比固定预写测试或非执行式 judge 更能适配多种有效解；但该结论的对照方法、误差定义和样本量在片段中不可得。第四，taste judge 与额外人类评审者表现相似：这支持 LLM 质量评审的可扩展性，但相似不等于等价，缺少一致性系数、置信区间和偏差分析。第五，任务本身能揭示模型行为趋势：论文称 Senior SWE-bench 任务可以 reveal trends in model behavior，但具体趋势在摘要与片段中未展开。需要警惕的张力包括：verification agent 按候选解生成测试可能带来测试过拟合或循环验证风险；taste judge 可能受风格、长度、实现偏好等偏差影响；overall avg@3 的聚合公式和 avg@3 的采样方式若不明确，跨配置比较需要谨慎。所给片段没有提供明确的负结果或失败案例清单。

Q6: 有什么可以进一步探索的点？

作者明确提出的方向是：Senior SWE-bench 具有持续、可刷新的性质，计划更新任务集和 leaderboard，以反映 coding capabilities 的前沿变化。基于论文边界，可以进一步探索以下方向（以下部分为合理扩展，不是论文已完成的结论）：1. 提高 benchmark 规模与代表性：从 100 个任务扩展到更多仓库、语言、任务类型和代码库规模，并报告任务级方差与置信区间，检验排行榜稳定性。2. 深化评分机制验证：系统比较 verification agent 与预写测试、LLM-as-a-judge、rubric-based judge 的错误率、成本、延迟和方差；分析 verification agent 生成测试的假阳性、假阴性、过拟合候选解与测试覆盖不足等失败模式。3. 校准 taste judge：研究 judge 数量、模型家族、prompt、rubric 和聚合方式对 taste 分数的影响；做更细粒度的人类专家一致性研究，并检查风格、长度、作者身份等偏差。4. 研究 correctness 与 taste 的联合指标：探索不同聚合方式对排名的影响，区分“能跑”“可维护”“值得合并”等层次，避免单一 overall 分数掩盖权衡。5. 扩展任务形态：覆盖多文件修改、跨服务调试、运行时调查、环境搭建、background agent 从 Slack 接收指令并在 sandbox 中工作的场景，以及多轮交互和工具使用。6. 污染与治理：研究 held-out 任务的维护、版本可比性、污染检测和动态刷新机制；50 public + 50 held-out 的设计可作为起点，但长期治理仍需方法。7. 过程评估：除了最终 patch，评估 agent 的调查路径、测试编写、系统设计和代码审查过程，形成更接近 senior engineer 工作流的评分。8. 跨领域迁移：将欠指定任务与动态 verifier/taste judge 的组合迁移到科学软件、实验代码和 AI for science 工具链的 agent 评估中，但需重新验证领域专家一致性和任务可复现性。

Q7: 总结一下论文的主要内容

一、问题动机。论文指出，编码 agent 的实际使用方式与主流 benchmark 的评估方式存在结构性错位。真实 senior 工程工作通常由欠指定的自然语言目标驱动，要求 agent 理解隐含上下文、做系统设计、从用户症状出发调查并修复复杂 bug，并写出符合代码库整体标准的高质量代码；background agent 还可能从 Slack 等界面接收指令，在 sandbox 中自行补环境。相反，流行 benchmark 的 bug 任务常指向根因，feature 任务常写明接口和行为，重点考核 behavioral correctness，更像在评估 junior engineer。作者进一步论证，这一差距无法仅靠改写任务文案解决，因为预写 verifier 需要完整接口规范，难以适配多个有效解；LLM-as-a-judge 虽然灵活，却放弃执行代码的可靠性。二、方法主线。论文提出两个评分机制：verification agent 针对每个候选解编写 verifier tests，以动态检查行为正确性；taste judge 以 grounded 方式评估代码质量。行为正确性分数 C 为所有预写测试与 verification agent 编写测试全部通过的任务比例；taste 分数 T 从片段可读为按正确性加权的 judge 质量给分均值。任务生成 pipeline 中，AI agents 与专家软件工程师配对构造和审核任务。三、Benchmark。Senior SWE-bench 包含 100 个任务，50 个 public、50 个 held-out 以抵抗污染；任务分为 design-and-build 和 investigate-and-fix；指令自然欠指定，平均长度约为 SWE-Bench Pro 中位长度的 26%。四、实验与结果。论文评估 46 个 frontier agent 配置，报告最佳 behavioral-correctness avg@3 为 60.7%，最佳 overall avg@3 仅 34.6%；correctness 与 taste 排名经常分歧，任务还能揭示模型行为趋势。作者还验证了 verification agent 和 taste judge 与人类标签的对齐及稳定性：verification agent 在欠指定任务上的评分错误少于替代方法，taste judge 的表现与额外增加一名人类代码质量评审者相似。五、结论与边界。论文认为前沿 agent 在完成 senior-level 工作并达到足够质量方面仍有显著提升空间，并计划持续更新任务集与 leaderboard。所提供的材料以摘要、Introduction、Conclusion 和检索片段为主，方法节与结果节的完整实验设置、评分公式细节、人类验证设计和失败案例分析仍未完全呈现，相关判断需要回原文核对。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与 agent 方向直接相关：论文把 coding agent 的评测从 junior 式行为正确性推进到 senior 式欠指定任务、系统设计和代码质量，适合作为 agent benchmark 研究参考。

## 基本信息

- 作者：Henry R. Ehrenberg, Vincent Sunn Chen, Austin W. Hanjie, Gabriel Orlanski, Devjeet Raj Roy, Frederic Sala, Karthik R. Narasimhan
- 机构：Snorkel AI（合理推断，依据论文主页域名 senior-swe-bench.snorkel.ai；作者完整机构列表未在提供的元数据或正文片段中明示）
- 来源：arxiv
- 主题/分类：cs.SE, cs.AI, cs.CL
- 日期：2026-12-21
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.35119v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了提供的 PDF 语义检索命中片段（Introduction、Conclusion、References 等）与摘要，并在方法/结果细节缺口处以合理推断或需回原文核对的方式标注。
