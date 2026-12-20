---
user_id: "cheng tan"
paper_id: 25117
arxiv_id: "2612.22564v1"
title: "4DCodeArena: Benchmarking Coding Agents for Executable 4D World Modeling"
publish_date: "2026-12-14"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.22564v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.22564v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-19T23:07:51"
---
# 4DCodeArena: Benchmarking Coding Agents for Executable 4D World Modeling

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：coding agents · d world modeling · benchmark · executable blender scenes

## 一句话总结

4DCodeArena 通过 158 个图像条件/视频前缀任务和 4,233 项原子检查，在隔离容器中评测 coding agents 能否生成可编辑的 Blender 4D 世界并完成目标导向演化，从而把 World Construction 与 World Transition 分开诊断，并暴露当前系统在 3D 空间布局与接触丰富物理因果上的能力缺口。

## 摘要

> Coding agents can now write executable programs that synthesize three-dimensional scenes and animations. Visually grounded 4D world modeling, however, demands more than matching a single view or scripting a detached motion: an agent must reconstruct an observed 3D scene and then evolve that same world toward a new goal. A scene that looks right from the opening camera can fall apart once motion begins, and an animation that reaches its target can still contradict the observed structure or its own history. Existing benchmarks largely test static procedural modeling, replay of motion already present in the input, or text-only simulation without visual grounding. We introduce 4DCodeArena, a benchmark of 158 tasks (79 image-conditioned and 79 video-prefix tasks) spanning seven scene domains and six task families. Given a visual reference and a goal-focused English specification, an agent works in an isolated container for up to four hours to build an editable Blender scene and render its evolution. Video tasks additionally require reconstructing the full observed prefix in 3D and continuing across the observation boundary while preserving identities, motion phases, and prior state changes. A sealed verifier scores each submission on 4,233 graded atomic checks that separate World Construction from World Transition, combining deterministic Blender program checks with a fixed multi-view visual judge. Evaluating frontier model-harness systems reveals a wide capability gap between the strongest and weakest agents. Weaker systems often produce animations that run but rest on collapsed 3D layouts, while contact-rich physical causality remains the hardest dimension for every system. Even the strongest agents rarely deliver fully defect-free worlds, leaving substantial headroom for future work.

Q1: 这篇论文试图解决什么问题？

① 核心问题：论文要解决的是如何系统评测 coding agents 在“视觉 grounding + 可执行 4D 世界建模”上的能力，而不是只评静态 3D 生成、视频重建或文本仿真。任务要求 agent 从一张图或一段视频前缀出发，恢复一个可编辑的 3D 场景，再在同一世界上执行目标导向的时间演化，并渲染可检验的结果。
② 为什么困难：单张图或视频片段对未见表面、遮挡几何和物理参数是欠定的；后续交互会反过来约束这些歧义——推断出的几何必须支撑接触，机械关节必须在运动中保持连接，早期状态变化必须在后续事件依赖它时持续存在。视频前缀还固定了物体身份、运动相位和正在进行的因果过程，后续续写不能随意改写历史。
③ 失败模式：一个场景可以从开场相机看“像”，但一运动就散架；一段动画可以到达目标，却违反观察到的结构或自身历史。论文把这种问题概括为“看起来对”与“演化得对”之间的张力。
④ 基准缺口：作者指出已有基准大多只测静态程序化建模、对输入中已有运动的回放，或无视觉 grounding 的文本仿真；它们覆盖的是问题的孤立切片，没有同时要求视觉重建、目标导向干预、跨观测边界续写和历史约束。
⑤ 评测设计挑战：单一 holistic 分数会把 World Construction 与 World Transition 的错误混在一起，也无法解释错误来源；需要用原子检查分解维度，在同一容器、同一 verifier 和同一 judge 下比较不同 model–harness 组合，并区分部分给分与零缺陷严格评分。
⑥ 论文的隐含假设（合理推断）：用 Blender 程序显式表示几何、部件连接和时间行为，是评估 4D 世界建模的可检验代理；其边界是 Blender 的渲染/物理近似与真实世界物理仍有差距，且“plan-free”任务说明可能在减少解法泄露的同时增加目标歧义。
⑦ 需要回答的问题：当前系统能走多远？Construction 与 Transition 如何随能力层级变化？优势是否跨场景域、输入模态、任务族和物理机制保持？在零缺陷评分、token/时间/成本约束和检查级失败下结论是否稳定？

Q2: 有哪些相关研究？

① 代码智能体：论文把工作放在 general-purpose agents that reason and act through code 的脉络中，强调 agent 通过程序而不是像素或文本描述来行动。
② 可执行 3D/4D 场景生成：程序化建模和动态仿真可以用代码显式表达几何、部件连接与时间行为，优点是可检查、可编辑，与学习式视频世界模型互补。
③ 学习式视频世界模型：论文提到 learned video world models [8]，把它们作为互补范式：视频模型直接生成像素演化，4DCodeArena 则要求可执行的 3D 程序世界。
④ 静态程序化 3D 基准：已有 procedural 3D benchmarks 测静态几何，不测时间演化；这无法覆盖“建好后再演化”的问题。
⑤ 逆图形与视频重建基准：inverse-graphics video benchmarks 要求 agent 回放输入片段中已经存在的运动，而不是在观测之外执行新的干预；因此它们测的是重建/重放，不是目标导向的世界演化。
⑥ 纯文本仿真：另有 text-only simulation without visual grounding，缺少视觉约束，无法检验 3D 布局、接触和外观一致性。
⑦ Agent 评测方法：4DCodeArena 借鉴在隔离环境中评估 artifact 的 agent benchmarks，并用 rubric-based model judging 结合 Blender inspection；这与只看最终文本或单张图的评测不同。
⑧ 本文差异：作者在 Table 1 中把上述工作按“是否视觉 grounding、是否要求目标导向演化、是否跨观测边界、是否分离 construction/transition”等维度对比；本文的增量是把这些切片组合成一个端到端、可执行、可原子检查的 4D 评测。

Q3: 论文如何解决这个问题？

① 任务与规模：4DCodeArena 包含 158 个任务，其中 79 个 image-conditioned、79 个 video-prefix；覆盖 7 个场景域和 6 个任务族。每个任务给 agent 一个视觉参考（图像或视频前缀）和一个 goal-focused English specification。
② 任务说明设计：论文强调 plan-free / plan-invariant brief：任务说明把 visible 3D facts、stipulated goals 和 excluded unobserved geometry 分开，避免把解法步骤、内部计划或不可见几何的答案直接泄露给 agent。图示中还有“plan-invariant brief & input”的表述，说明 brief 与输入一起构成任务接口。
③ 执行环境：agent 在隔离的 Harbor 容器中工作，最多 4 小时；容器配置为 8 vCPUs、24 GiB RAM、20 GiB 本地磁盘，并固定 headless Blender 4.0.2。Agent 需要构建 editable Blender scene 并渲染其演化结果，而不是只输出一段描述或视频。
④ 图像条件 vs 视频前缀：图像任务要求从单图恢复 3D 世界并向目标演化；视频任务还要求把完整观测前缀重建为 3D，并在观测边界之后继续演化，保持物体身份、运动相位和先前状态变化。
⑤ 验证器：密封 verifier 对每个提交运行 4,233 项 graded atomic checks，分为 World Construction 和 World Transition。Construction 覆盖 entity form、spatial layout、physical support；Transition 覆盖 goal completion、motion quality、physical causality、dependent state continuity。检查由确定性的 Blender program checks 与固定的 multi-view visual judge 组合完成，论文强调 separate scores for construction and transition，避免一个总分掩盖两类错误。
⑥ 评分与质控：除了 partial credit，还设置 Strict Binary / zero-defect grading 来检验“近似但有严重缺陷”的尝试能拿多少分。基准构建图示里出现 sealed checks、gate、SENT BACK、replace source、revise brief、fix rubric/verifier 等字样，表明任务/评分器有多道门控与退回修订流程；同时提到 3D structural affordances 与 documented rights。
⑦ 评测协议：固定 task containers、verifiers 和 judge，只改变被评测的 model–harness 系统；报告完整 pairing 而非裸模型，因为 harness 决定长程规划、headless Blender 调用、视觉自检和上下文压缩。

Q4: 论文做了哪些实验？

① 被测系统：论文在 Table 2 中列出 8 个完整 model–harness 配置，并统一使用各模型最高支持的 reasoning effort：Codex 中的 GPT-6.2-Astra (max) 与 GPT-6.2-sol (max)；Claude Code 中的 Kimi K3.1 Pro (max)、GLM-5.4 (max)、Qwen4-Max (xhigh)、Doubao-Seed-Evolving (max)、Qwen4-35B-A3B (xhigh)、DeepSeek V4.1 Flash (max)。
② 控制条件：所有 rollout 在全新、网络隔离的 Harbor 容器中运行，8 vCPUs、24 GiB RAM、20 GiB 本地磁盘，pinned headless Blender 4.0.2，4 小时生成上限；task containers、verifiers 和 judge 固定。
③ 任务与评分：158 个任务（79 图像、79 视频前缀），7 个场景域，6 个任务族；4,233 项原子检查，组合 Blender 程序检查与固定多视角视觉 judge。
④ 五个分析问题（Results 开头）：1）当前系统总体能走多远，Construction 与 Transition 如何随能力层级变化（4.2）；2）优势是否跨场景域、输入模态、任务族和物理机制成立（4.3）；3）把 partial credit 收紧为 zero-defect grading 后分数如何变化（4.4）；4）token 使用、运行时间、金钱成本与建模质量的关系（4.5）；5）哪些 check-level failures 和 scene-level defects 解释分差（4.6、4.7）。
⑤ 严格评分：论文报告 Strict Binary grading，并分析较低层级系统在更严格评分下的分数下降；这部分是判断“部分给分是否奖励近似解”的关键实验。
⑥ 案例与定性分析：论文用具体场景解释失败，例如拾书任务中手指让装订页沿书脊沟弯曲，但 Transition 扣分来自短暂肘部翻转和前臂自相交；另有液体倾倒任务要求倾斜容器、液面升至降低的杯口、沿外壁溢出并在桌面形成扩散液洼，同时内部体积下降，最后恢复直立。
⑦ 证据缺口：提供的片段没有给出完整 Table 1/2、7 个域与 6 个族的具体名称、所有系统总分、Strict Binary 的完整均值和显著性检验，需回原文核对。

Q5: 发现了什么实验现象？

① 总体能力差距：论文报告最强与最弱 system 之间存在 wide capability gap；弱系统常能产出“能运行”的动画，但底层 3D 布局是坍塌的，说明可执行性不等于世界建模正确。
② Construction 与 Transition 的层级交叉：顶部系统在 World Construction 上略高于 World Transition（GPT-6.2-Astra 88.70 vs 87.90；GPT-6.2-sol 84.97 vs 84.19）。论文把跨能力层级的现象称为 crossover；但片段在此处截断，无法确认较低层级系统是否在 Transition 上相对更高，也无法还原完整差值，应回原文 4.2 核对。
③ 严格评分下的分数塌缩：把部分给分收紧后，较低层级系统下降 7.1 至 12.4 分（GLM-5.4 −10.45；Qwen4-35B-A3B −12.37），说明其不少得分来自近似且严重有缺陷的尝试；“运行成功/局部看起来对”会高估真实 4D 建模质量。
④ 3D 空间布局 cliff：弱系统在 Construction 上存在明显的 spatial-layout cliff；动画可以播放，但物体布局、支撑关系或部件连接在运动开始后崩坏。
⑤ 接触丰富物理因果是共性瓶颈：无论模型层级，contact-rich physical causality 都是最难维度；液体、手部/前臂、关节和工具接触等需要“几何—接触—状态变化—时间连续性”联合正确，单靠视觉相似或脚本关键帧很难通过。
⑥ 零缺陷差距：即使最强系统也很少交付 fully defect-free worlds；大量样本可能接近目标但在少数原子检查或场景级缺陷上失败。
⑦ 成本—质量关系：结论指出最强系统同时也是 token 和运行时间上最经济的系统；这与“更大预算必然带来更高质量”的直觉相反，提示能力/策略和 harness 效率比单纯增加预算更重要（论文结论明确提到 rather than larger budgets alone）。
⑧ 场景级失败案例：拾书案例中，指尖对书页的局部形变可能平滑，但肘部短暂翻转和前臂自相交导致 Transition 扣分；液体倾倒案例要求液面、溢出、液洼扩散、内部体积下降和最终直立同时成立，任何状态连续性或体积变化不一致都会暴露。
⑨ 其他数据点：片段给出 Kimi K3.1 Pro 总体 57.1，但上下文被截断；Strict Binary 下八系统均值也未完整给出，不能据此推断完整排名。

Q6: 有什么可以进一步探索的点？

① 更强的 3D 空间 grounding：论文结论直接呼吁 stronger 3D spatial grounding。可探索更准确的多物体布局、遮挡面补全、部件连接与支撑关系推断，以及把 2D 视觉证据转成可检查 3D 约束的方法。
② 闭环多视角验证：结论提出 closed-loop multi-view verification。Agent 不应只检查开场相机，而应在生成过程中主动渲染多个视角、检测坍塌/自相交/悬浮/穿插，并把发现反馈到代码修改。
③ 物理耦合代码合成：结论呼吁 physically coupled code synthesis。可研究方向包括接触丰富操作、铰接关节、液体/可变形体、工具使用、状态持续性和跨观测边界的历史约束；这些正是当前共性瓶颈。
④ Harness 与长程 agent 设计：由于 benchmark 报告完整 model–harness pairing，可进一步拆解规划、视觉自检、上下文压缩、工具调用和错误恢复对分数的贡献；也可研究为什么最强系统更省 token/时间。
⑤ 评测科学：需要校准固定多视角视觉 judge，报告 judge 方差/一致性、check 权重敏感性、Strict Binary 与 partial credit 的关系；增加人类专家基线、显著性检验和失败类型统计。
⑥ 任务与领域扩展：在 7 域 6 族之外增加更长时域、多对象交互、反事实干预、跨域迁移和开放词汇目标；也可测试从 Blender 到其他物理引擎/机器人仿真器的迁移（合理推断）。
⑦ 防污染与可复核性：sealed verifier 有利于防作弊，但需要研究公开/隐藏 split、任务泄露检测、verifier 外部审计和可复现评分协议。
⑧ 应用外推：可执行 4D 世界模型可能服务具身智能、机器人和科学仿真，但论文未提供这些应用实验；这属于推测性方向。

Q7: 总结一下论文的主要内容

① 研究问题与动机：论文关注 coding agents 在 visually grounded、executable 4D world modeling 上的能力评测。这里的 4D 不是生成一段好看视频，而是让 agent 从图像或视频前缀恢复可编辑 3D 场景，并在同一世界上向新目标演化。作者指出，单图/视频片段对未见表面和物理参数欠定，后续交互会约束这些歧义；视频前缀还固定物体身份、运动相位和先前状态变化。一个场景可能从开场相机看正确，但一运动就散架；动画可能到达目标，却违反观察到的结构或自身历史。已有基准只覆盖静态程序建模、输入运动回放或纯文本仿真等孤立切片，缺少端到端评测。
② 方法与基准设计：4DCodeArena 包含 158 个任务（79 image-conditioned、79 video-prefix），覆盖 7 个场景域和 6 个任务族。每个任务提供视觉参考和 goal-focused English specification；任务说明采用 plan-free/plan-invariant brief，把可见 3D 事实、规定目标和排除的未观测几何分开，避免泄露解法。Agent 在隔离 Harbor 容器中最多运行 4 小时（8 vCPUs、24 GiB RAM、20 GiB 磁盘、headless Blender 4.0.2），需要构建 editable Blender scene 并渲染演化。视频任务还要重建完整观测前缀，并在观测边界后继续，保持身份、运动相位和先前状态变化。
③ 验证与评分：sealed verifier 使用 4,233 项 graded atomic checks，分为 World Construction 和 World Transition。Construction 检查 entity form、spatial layout、physical support；Transition 检查 goal completion、motion quality、physical causality、dependent state continuity。验证结合 deterministic Blender program checks 与 fixed multi-view visual judge，并分别报告 C/T 分数，避免总分掩盖结构错误与演化错误。论文还使用 Strict Binary/zero-defect grading 检验部分给分是否高估近似解。
④ 实验与发现：论文固定 task containers、verifiers 和 judge，比较 8 个 model–harness 配置：Codex 中的 GPT-6.2-Astra (max)、GPT-6.2-sol (max)，以及 Claude Code 中的 Kimi K3.1 Pro (max)、GLM-5.4 (max)、Qwen4-Max (xhigh)、Doubao-Seed-Evolving (max)、Qwen4-35B-A3B (xhigh)、DeepSeek V4.1 Flash (max)。结果显示：强弱系统差距明显；顶部系统 C 略高于 T（88.70 vs 87.90；84.97 vs 84.19）；论文称存在跨层级的 C/T crossover，但片段截断，低层级方向需回原文核对；严格评分下较低层级系统下降 7.1–12.4 分（GLM-5.4 −10.45；Qwen4-35B-A3B −12.37），说明部分给分奖励了近似但有严重缺陷的尝试；弱系统常出现 3D spatial-layout cliff；contact-rich physical causality 是所有系统的共同瓶颈；即使最强系统也很少零缺陷；最强系统反而在 token 和运行时间上更经济。
⑤ 结论与边界：作者认为推进 executable 4D world modeling 需要更强的 3D spatial grounding、closed-loop multi-view verification 和 physically coupled code synthesis，而不是单纯扩大预算。论文的边界包括：以 Blender 4.0.2 和程序检查为中心，结论对其他物理引擎/学习式视频世界模型的迁移未在片段中验证；固定 4 小时和容器资源、固定视觉 judge、sealed checks 的可复核性、缺少人类基线和统计检验等，都是需要回原文或后续工作确认的限制。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与“智能体”方向直接相关：论文评测 coding agents 在隔离容器中的长程规划、Blender 工具调用、视觉自检和上下文压缩，并强调完整 model–harness pairing。

## 基本信息

- 作者：Zheng Jiang, Dongyu Chen, Rui Zhu, Yiming Chen, Houde Qian, Chaoyang Li, He Wang, Ling Li, Bo Peng, Yuxuan Liu, Lifeng Sun
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CL, cs.CV
- 日期：2026-12-14
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.22564v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了 61 个 PDF 语义检索命中片段，并按 field_evidence_map 优先使用 Introduction、Results、Conclusion 对应证据；对截断片段、未给出的数值和推断性判断已在字段内标注。
