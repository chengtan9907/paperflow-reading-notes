---
user_id: "cheng tan"
paper_id: 24482
arxiv_id: "2612.13258v1"
title: "WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis"
publish_date: "2026-12-08"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.13258v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.13258v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-14T00:15:53"
---
# WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：world model evaluation · cross-paradigm benchmarking · embodied ai · video generation

## 一句话总结

WorldAA 提出一个跨五类模型范式的统一世界模型评测框架，用四类任务、八个能力维度和覆盖感知的 WorldAA Index，在 20 个模型与 24 个 benchmark 上系统比较世界理解、生成、交互与具身执行能力，并揭示“基准分数高”不等于“物理执行可靠”。

## 摘要

> World modeling is increasingly pursued across diverse model paradigms, including general world models, world action models, vision-language-action policies, video generation models, and foundation models. However, heterogeneity in evaluation protocols, model interfaces, and execution environments hinders systematic comparison across these paradigms. To address this challenge, we introduce World Artificial Analysis (WorldAA), a unified evaluation framework that characterizes world modeling capabilities across four task categories and eight capability dimensions. WorldAA is implemented through WorldAAKit, a modular and extensible toolkit that automates model-benchmark matching while preserving native evaluation protocols and result traceability. We evaluate 20 models across 24 benchmarks and propose the WorldAA Index to disentangle performance on supported tasks from coverage-aware overall performance. Our results reveal growing overlap in task capabilities across model paradigms, yet their relative strengths remain task-dependent. Foundation models rival specialized policies on selected manipulation tasks, while strong world understanding and planning do not necessarily translate into reliable physical execution. Similarly, high visual generation quality and strong single-task performance do not imply accurate physical dynamics or robust long-horizon execution. These findings highlight the importance of evaluating both world modeling capabilities and their utility for interaction and downstream task execution.

Q1: 这篇论文试图解决什么问题？

这篇论文试图解决的不是“如何训练一个更强的世界模型”，而是“如何在一个范式分裂、协议分裂、执行环境分裂的研究生态中，判断不同模型到底具备什么世界建模能力、这些能力能否转化为交互与下游任务效用”。可以拆成五层：
1. 对象异质：通用世界模型、世界动作模型、VLA 策略、视频生成模型、基础模型都在声称具备世界建模能力，但它们的输入输出、动作接口、观测模态、时间粒度和任务目标不同，直接横向比较容易把“范式差异”误读为“能力差异”。
2. 协议异质：不同 benchmark 的 prompt、指标、数据划分、仿真器、成功判定和 episode 长度不同。把各 benchmark 的原始分数简单拼在一起，既可能破坏原生评测的有效性，也可能产生不可比的聚合排名。
3. 接口与执行异质：模型—benchmark 匹配、环境启动、依赖隔离、失败重试和结果归档缺少统一基础设施，导致复现成本高、结果不可追溯，跨实验室比较尤其困难。
4. 能力与覆盖率混淆：一个模型只在少数 benchmark 上得分，另一个模型覆盖全部 benchmark；如果只做简单平均，前者可能因“只考擅长的科目”而占优，后者可能因“什么都要考”而被拉低。论文因此提出 coverage-aware 的总体表现，试图把“能力”与“覆盖”拆开。
5. 能力—效用断裂：世界理解、未来状态预测、视觉生成质量、单任务成功率，未必能推出物理动力学正确、闭环交互可靠、长程执行稳健。论文要做的正是把“世界建模能力”与“对交互和下游任务执行的效用”同时纳入评测。
此外还有一个评价设计层面的张力：为了跨范式可比，需要一定标准化；为了不破坏 benchmark 的原生有效性，又要保留原生协议。WorldAA 的立场不是用一个全新协议取代所有 benchmark，而是做协议匹配、隔离执行和可追溯聚合。这一问题的紧迫性来自三个趋势：模型范式正在重叠，单一 benchmark 越来越难区分能力来源；具身智能和 agent 训练需要可执行的 world model，而不只是好看的视频；模型规模与视觉质量快速提升，但物理正确性和长程稳定性没有同步提升。

Q2: 有哪些相关研究？

提供的节选没有完整 Related Work 小节，因此以下不是对原文综述的逐段复述，而是根据摘要、引言、结果表与结论中的引用线索归纳出的研究脉络；具体引用覆盖需回原文核对。
1. 世界模型主线：论文把世界模型描述为“理解环境、预测未来状态、模拟动作后果、规划目标”的能力集合，并引用 Genie 代表交互式环境生成、V-JEPA 2 代表潜空间预测表征与动作规划、Cosmos 代表通用世界基础模型平台、DreamZero 代表联合预测未来观测与动作的世界动作模型。这条主线强调从“预测”走向“可交互、可规划、可执行”。
2. 五类模型范式：通用世界模型、世界动作模型、VLA 策略、视频生成模型、基础模型。论文的核心判断是这些范式在任务能力上正在重叠，但相对优势仍任务依赖，因此不能用单一范式的 benchmark 代表整个“世界模型”领域。
3. 具身与机器人 benchmark：结果表中出现 World-in-World（闭环主动具身感知/机器人操作仿真、image-goal navigation）、PIO（goal-conditioned image-language grounding）、VLABench（offline planning、scene-to-plan）、VSI-Bench（scan-video QA、route-planning）、CALVIN（SR_k 连续任务成功率）、RoboTwin 2.0（SFT on demo_clean）等。这些 benchmark 覆盖感知、规划、操作与长程执行，但协议和动作接口差异很大。
4. 生成与多模态理解 benchmark：EWMBench（manipulation video generation）、RBench（conditioned robot video generation）、VBench-2.0 T2V（text-to-video generation）、Video-MME-v2（video QA）、CLEVRER（video-event QA）、MMSI-Bench（multi-view QA、multi-step spatial reasoning）、PhysBench（image/video QA、physics-related attributes）等。它们分别测量视觉质量、条件遵循、物理理解、空间推理和视频问答，不能互相替代。
5. 评测框架与 leaderboard 传统：论文的差异化定位不是提出新模型，而是做跨范式、协议保真、覆盖感知、结果可追溯的评测基础设施。与只报告单一 benchmark 分数的工作相比，它更关心“模型能否跑完”“缺失 benchmark 如何影响排名”“原生协议是否被保留”。
6. 相邻研究：片段还提到推理模型中的 recursive self-improvement（RSI）与可验证反馈，作为“类似循环能否加速世界建模”的开放问题；这与世界模型自我改进、agent 训练和 sim-to-real 相关，但不是 WorldAA 的核心方法。

Q3: 论文如何解决这个问题？

论文的解决路线可以概括为“分类法 + 工具链 + 指数 + 大规模评测矩阵”，而不是训练一个新模型。
1. 统一分类法：用四类任务（T1–T4）组织评测。结论把四类任务概括为 understanding、generation、interaction、embodied execution；图注进一步描述为从世界理解与未来状态预测，到交互响应，再到目标导向动作、规划与效用。精确的 T1–T4 命名与边界需回原文 taxonomy 表核对。每一类任务在总分中占 25%，类别内 benchmark 份额以 5% 为步长设置。
2. 八个能力维度（C1–C8）：论文用能力维度而不是只按任务类别打分。检索片段明确列出的维度包括视觉质量、控制遵循、状态动力学、物理与因果推理、一致性、下游效用；完整 C1–C8 的名称与操作化定义需回 Section 2.2 核对，片段没有列全，不能自行补名。一个重要设计是：一个 benchmark 可以测多个能力，同一能力也可以跨任务类别出现，因此能力分数不是任务分数的简单镜像。
3. WorldAAKit：模块化、可扩展工具包，连接五类异构模型与 benchmark 插件。关键机制包括 protocol matching（模型—benchmark 协议匹配）、isolated execution（隔离执行）、traceable artifact bundles（可追溯产物包），并自动完成模型—benchmark 匹配，同时保留各 benchmark 的原生评测协议与结果可追溯性。这解决的是“能跑、可比、可复现”的基础设施问题。
4. WorldAA Index：摘要明确说该指数把“模型在其可支持任务上的表现”与“覆盖感知的总体表现”拆开。合理推断其目的是避免“只跑少量简单 benchmark 的模型”在简单平均下占优；覆盖率惩罚或覆盖权重如何具体实现，证据中没有给出公式，不能复原。结果片段显示覆盖率差异会造成较大排名位移，说明这一拆分不是装饰性指标。
5. Benchmark 选择与加权：24 个 benchmark 覆盖理解、生成、交互、具身执行。权重依据引用量与发布时间，兼顾学术影响力和时效性；四类任务各占 25%，类别内份额按 5% 步长分配，附录 Table E.1 给出当前权重。这个设计本身包含价值判断：引用量偏向成熟 benchmark，发布时间偏向新 benchmark，二者并不总是与“评测有效性”一致。
6. 协议控制：对生成类模型默认使用官方 base prompt；对部分模型使用 10-episode-per-task 子集（如 400 episodes across 40 tasks）；RoboTwin 2.0 的 SFT 模型在 demo_clean 的 2,500 条轨迹上训练；CALVIN 使用 SR_k 表示连续 k 个任务的成功率。片段还出现以模拟器真值深度查询做校验的 A/A1 类检查，说明工具链强调协议保真，但具体归属需回原文。
7. 需要纠正的一点：heuristic_draft 把“recursive self-improvement（RSI）”段落当成 WorldAA 的核心方法，这是误读。该段更像论文提出的开放问题或类比：推理模型可以通过可验证反馈自我改进，世界模型是否也能形成类似循环？它不是 WorldAAKit 的机制，也不是 WorldAA Index 的算法。

Q4: 论文做了哪些实验？

论文的实验不是传统意义上的“提出模型 + 消融”，而是一个大规模、跨范式、跨 benchmark 的评测矩阵。
1. 评测对象：20 个模型，覆盖五类模型范式（通用世界模型、世界动作模型、VLA 策略、视频生成模型、基础模型）。片段中出现的模型包括 Cosmos 3 的 4B/16B/64B 变体、Cosmos 3 Nano 16B、GPT-6 Astra、Claude-fable-5.2、Kimi K3.1 pro、MiniMax H3、Wan2.2 A14B、LingBot-World 2.0、Seedance 2.5、VPP2、MUSEVideo 等。这里只应把这些名字当作“片段中出现的评测对象”，不能推断它们覆盖了全部 24 个 benchmark。
2. Benchmark 矩阵：24 个 benchmark，覆盖四类任务。结果表中可见的例子包括：World-in-World（闭环主动具身感知/机器人操作仿真、image-goal navigation）、PIO（goal-conditioned image-language grounding）、VLABench（offline planning、scene-to-plan）、VSI-Bench（scan-video QA、route-planning）、CALVIN（SR_k）、RoboTwin 2.0（SFT on demo_clean）、CLEVRER（video-event QA）、EWMBench（manipulation video generation）、MMSI-Bench（multi-view QA）、PhysBench（image/video QA）、RBench（conditioned robot video generation）、VBench-2.0 T2V（text-to-video generation）、Video-MME-v2（video QA）等。
3. Benchmark 状态：片段中部分条目被标为 Pending、Supplementary 或 Reference，说明并非所有 benchmark 都进入主排名或完成执行。Reference 可能表示仅作参考、不参与主聚合；Supplementary 可能表示补充评测；Pending 可能表示待执行或待补结果。具体纳入/排除规则需回原文表格核对，不能把 24 个 benchmark 简单视为等权全集。
4. 协议控制与适配：生成类模型默认使用官方 base prompt；GPT-6 Astra 与 Claude-fable-5.2 在 10-episode-per-task 子集上评测（400 episodes across 40 tasks）；RoboTwin 2.0 的 SFT 模型在 demo_clean 的 2,500 条轨迹上训练；CALVIN 报告 SR_k；片段还出现 simulator ground-truth depth queries 的 A/A1 类校验。这些细节说明作者在“保留原生协议”和“控制跨模型可比性”之间做了适配，但也意味着不同模型的评测预算、数据暴露和协议版本并不完全一致。
5. 指标与聚合：理解/规划类 benchmark 报告分数差，执行类报告 percentage-point 差异；CALVIN 用连续任务成功率。WorldAA Index 区分 supported-task performance 与 coverage-aware overall performance。权重按引用量与发布时间设定，四类任务各 25%，类别内以 5% 步长分配。
6. 分析维度：从可得证据看，实验重点包括跨范式能力比较、任务依赖的相对优势、基础模型与专用策略的对比、理解/规划与物理执行的落差、视觉生成质量与物理动力学的落差、单任务表现与长程执行的落差，以及覆盖率差异导致的排名变化。是否存在权重敏感性、prompt 敏感性、模型规模消融或统计显著性检验，片段不足以确认；这些应作为阅读原文时的核查点。

Q5: 发现了什么实验现象？

1. 范式能力出现重叠，但没有“全能赢家”。论文的总结论是不同技术范式各有优势，没有任何单一范式在所有任务上领先；同时，任务能力正在跨范式的模型之间重叠。这意味着“世界模型 vs 视频生成模型 vs VLA”这种标签化比较越来越不够，必须落到具体任务和能力维度。
2. 基础模型在部分操作任务上可媲美专用策略。摘要明确说 foundation models rival specialized policies on selected manipulation tasks。这是一个反直觉且重要的现象：通用基础模型未必只擅长语言/视觉问答，在特定具身操作任务上也可能接近专用策略。但“selected tasks”说明不能外推为全面超越，任务选择、动作接口和评测协议可能是关键边界条件。
3. 强世界理解与规划不等于可靠物理执行。论文明确报告：strong world understanding and planning do not necessarily translate into reliable physical execution。这是典型的“认知—执行鸿沟”：模型能答对世界状态问题、能生成计划，不等于能在闭环中稳定执行动作。可能原因包括动作接口误差、物理动力学错误、反馈延迟、长程误差累积，但具体归因需回原文实验分析。
4. 高视觉生成质量不等于准确物理动力学。摘要指出 high visual generation quality and strong single-task performance do not imply accurate physical dynamics or robust long-horizon execution。视频生成模型可能生成视觉上逼真、时间上连贯的片段，却在接触、碰撞、物体永久性、因果后果等物理约束上出错；视觉真实感与物理正确性是不同构念。
5. 单任务强表现不等于长程稳健。单任务成功率或单 benchmark 高分可能掩盖长程执行中的误差累积、状态漂移和恢复能力不足。论文把 long-horizon execution 作为独立关注点，说明“会做一步”与“能连续做很多步”之间存在明显落差。
6. 覆盖率差异会驱动排名大幅变化。检索片段指出，只有 Cosmos 3 的 4B、16B、64B 变体目前能完成全部 24 个 benchmark（T1–T4）；这种 coverage gap 会导致较大的排名位移。这是元评测层面最重要的发现之一：排行榜不仅反映模型能力，也反映“模型能跑哪些 benchmark”。WorldAA Index 把 supported-task 表现与 coverage-aware 总体表现拆开，正是为了暴露这一点。
7. 规模收益不是自动转移。结论说视觉质量、上游理解或规模的增益，不会自动转化为物理准确性、交互控制或长程任务效用。片段中 Cosmos 3 同时出现 4B/16B/64B 变体，但证据不足以判断规模趋势是单调、饱和还是任务依赖；只能确认作者明确反对“规模上去，世界模型效用自然上去”的线性假设。
8. 协议与提示词仍是潜在混杂因素。生成类模型默认使用官方 base prompt，部分模型使用子集评测，RoboTwin 使用特定 SFT 数据；片段还提到 NVIDIA 对 Cosmos 3 的公开参考结果，但文本被截断。可以合理推断：prompt 版本、参考实现、子集选择、训练数据暴露都会影响跨模型比较；论文通过协议匹配和结果追溯缓解，但不能从现有片段判断所有混杂都被消除。
9. 权重设计会影响榜单。权重按引用量与发布时间设定，四类任务等权、类别内 5% 步长分配。这是显式的价值判断；如果换成等权 benchmark、按难度加权或按下游效用加权，排名可能变化。片段没有给出权重敏感性分析，因此“WorldAA Index 排名”的稳健性需要回原文确认。
10. 负结果和失败模式本身就是贡献。论文没有只报告“谁第一”，而是把“理解强但执行弱”“生成好看但物理错”“单任务强但长程崩”“覆盖不全导致排名虚高”作为核心观察。这些负结果对世界模型社区比单纯刷分更有信息量。

Q6: 有什么可以进一步探索的点？

1. 物理动力学与因果推理 benchmark。论文结论明确把 physical dynamics、causal reasoning 列为未来重点。需要设计能区分“视觉上合理”与“物理上正确”的任务，例如接触丰富操作、碰撞、遮挡、物体永久性、反事实干预、工具使用和多物体交互。
2. 闭环交互与下游效用评测。当前很多 benchmark 仍是离线问答、离线规划或单步生成；未来需要更多 closed-loop、active perception、goal-conditioned interaction 和 downstream task success 的评测，把“世界模型”与 agent 的真实收益绑定。
3. 长程一致性与误差恢复。long-horizon consistency 已被点名。可以研究误差如何随时间累积、模型能否检测并恢复失败、记忆机制如何影响长程状态保持，以及长程评测如何避免 episode 过短导致的乐观偏差。
4. 覆盖感知评测的理论化。WorldAA Index 把 supported-task performance 与 coverage-aware overall performance 拆开，但覆盖惩罚函数、缺失机制、置信区间和排名稳定性仍可进一步研究。不同模型缺失 benchmark 的原因可能不同（接口不支持、算力不足、协议失败），不能一律视为随机缺失。
5. 协议标准化与可复现基础设施。WorldAAKit 的 protocol matching、isolated execution、traceable artifact bundles 是一个方向；未来可以进一步标准化模型适配器、环境容器、随机种子、prompt 版本、失败重试和结果血缘，降低跨实验室复现成本。
6. RSI/自我改进循环能否加速世界建模。片段把推理模型中的 recursive self-improvement 与可验证反馈作为类比，提出“类似循环能否加速世界建模”的开放问题。这是一个推测性方向：世界模型能否利用仿真器反馈、执行成功信号或物理约束自动改进？需要警惕 reward hacking 和仿真器偏差。
7. 基础模型与专用策略的混合。既然基础模型在部分操作任务上可媲美专用策略，未来可以研究路由、蒸馏、工具调用和混合架构：让基础模型负责语义理解与规划，专用策略负责低层控制，世界模型负责预测与评估。
8. 仿真到真实的迁移。论文的具身评测大量依赖仿真环境和 benchmark 协议；sim-to-real gap、真实机器人安全性、延迟、传感器噪声和人类干预都是下一步需要覆盖的边界条件。
9. 效率与成本感知评测。结论提到 inference efficiency。世界模型如果推理成本过高，即使分数高也难以进入闭环控制；未来评测应报告延迟、吞吐、显存/算力和单位任务成本，而不只是离线分数。
10. Benchmark 治理与污染控制。随着模型在互联网规模数据上训练，benchmark 泄漏、过拟合和排行榜博弈风险上升；需要 held-out 评测、动态更新、 contamination 检测和权重治理。
11. 跨领域迁移。论文主要覆盖机器人、视频生成和多模态理解；同一套“任务 × 能力 × 覆盖”框架是否可以迁移到自动驾驶、虚拟环境生成、科学模拟和 agent 训练，是一个值得探索的相邻问题。尤其是科学领域，物理约束更强、数据更稀缺，世界模型的“效用”定义可能完全不同。

Q7: 总结一下论文的主要内容

【一、论文定位】WorldAA 是一篇评测框架/基础设施论文，而不是新模型论文。它的核心主张是：世界模型研究已经横跨通用世界模型、世界动作模型、VLA 策略、视频生成模型和基础模型五类范式，但这些范式的评测协议、模型接口和执行环境高度异质，导致“跨范式比较”本身成为一个未解决问题。作者因此提出 World Artificial Analysis（WorldAA），用统一分类法、工具链和指数来组织评测，而不是用一个新 benchmark 取代所有旧 benchmark。

【二、问题与动机】论文的论证主线从世界模型的能力愿景开始：理解环境、预测未来状态、模拟动作后果、规划目标，并应用于机器人、自动驾驶、虚拟环境生成和 agent 训练。随后指出，Genie 代表交互式环境生成，V-JEPA 2 代表潜空间预测表征与动作规划，Cosmos 代表通用世界基础模型平台，DreamZero 代表联合预测观测与动作的世界动作模型；这些进展说明世界模型正在从“预测”走向“交互与执行”。但这也带来评测难题：不同模型的输入输出、动作空间、观测模态和时间粒度不同；不同 benchmark 的 prompt、指标、仿真器和成功判定不同；模型—benchmark 匹配、环境隔离和结果追溯缺少统一基础设施。更关键的是，简单平均会把“能力”与“覆盖率”混在一起：只跑少数擅长 benchmark 的模型可能排名虚高，覆盖全部 benchmark 的模型反而被拉低。

【三、技术主线】WorldAA 的第一层是分类法：四类任务（T1–T4）和八个能力维度（C1–C8）。结论把四类任务概括为 understanding、generation、interaction、embodied execution；图注则描述为从世界理解与未来状态预测，到交互响应，再到目标导向动作、规划与效用。八个能力维度中，片段明确列出视觉质量、控制遵循、状态动力学、物理与因果推理、一致性、下游效用等；完整定义需回 Section 2.2。分类法的关键设计是任务与能力交叉：一个 benchmark 可以测多个能力，同一能力也可以跨任务出现，因此不能把任务分数直接当成能力分数。

【四、工具链】第二层是 WorldAAKit：模块化、可扩展工具包，连接五类异构模型与 benchmark 插件。它通过 protocol matching 做模型—benchmark 协议匹配，通过 isolated execution 做隔离执行，通过 traceable artifact bundles 做结果追溯，并自动完成模型—benchmark 匹配，同时保留各 benchmark 的原生评测协议。这个设计的核心权衡是：跨范式比较需要一定标准化，但不能为了统一而破坏 benchmark 的原生有效性；因此工具链选择“适配 + 隔离 + 追溯”，而不是“重写所有协议”。

【五、指数与加权】第三层是 WorldAA Index。摘要明确说它把“模型在其可支持任务上的表现”与“覆盖感知的总体表现”拆开。合理推断，前者回答“模型会做的题做得多好”，后者回答“模型覆盖了多少题、缺失如何影响总体表现”。具体归一化和缺失惩罚公式在现有证据中没有给出，不能复原。Benchmark 权重依据引用量与发布时间设定，兼顾学术影响力和时效性；四类任务各占 25%，类别内份额以 5% 为步长，附录 Table E.1 给出当前权重。这意味着指数不是纯技术指标，也包含社区价值判断。

【六、实验主线】作者在 24 个 benchmark 上评测 20 个模型，覆盖五类模型范式。结果表中可见的 benchmark 包括 World-in-World、PIO、VLABench、VSI-Bench、CALVIN、RoboTwin 2.0、CLEVRER、EWMBench、MMSI-Bench、PhysBench、RBench、VBench-2.0 T2V、Video-MME-v2 等；部分条目被标为 Pending、Supplementary 或 Reference，说明并非所有 benchmark 都等权进入主排名。协议控制包括官方 base prompt、10-episode-per-task 子集（400 episodes across 40 tasks）、RoboTwin demo_clean 2,500 条轨迹 SFT、CALVIN SR_k 等。片段还出现 simulator ground-truth depth queries 的 A/A1 类校验，体现协议保真和可复现的考虑。

【七、关键发现】论文的报告可以归纳为五句话：第一，跨范式的任务能力出现重叠，但相对优势仍任务依赖，没有单一范式在所有任务上领先。第二，基础模型在部分操作任务上可媲美专用策略，说明通用模型与专用策略的边界正在模糊。第三，强世界理解与规划不等于可靠物理执行，认知层面的正确性不能自动转化为闭环控制。第四，高视觉生成质量和强单任务表现不等于准确物理动力学或稳健长程执行，视觉真实感与物理正确性是不同构念。第五，覆盖率差异会驱动排名大幅变化：片段指出只有 Cosmos 3 的 4B/16B/64B 变体目前能完成全部 24 个 benchmark，这使 supported-task 表现与 coverage-aware 总体表现必须分开看。

【八、结论与边界】论文的结论是：世界模型评测必须同时覆盖“建模能力”和“对交互/下游任务的效用”；未来需要推进物理动力学、因果推理、长程一致性、推理效率和复杂下游执行，并让评测更贴近实际效用。它的主要贡献不是证明某个模型最强，而是提供了一个可扩展的评测骨架，并把“覆盖率偏差”“能力—效用断裂”“视觉质量—物理正确性断裂”这些元问题显式化。其局限也很明显：覆盖率仍不完整，权重含主观判断，协议适配可能引入混杂，部分 benchmark 状态未明，仿真到真实的 gap 尚未解决，指数公式和统计不确定性在现有片段中不可见。阅读时应把 WorldAA 当作“评测基础设施与诊断工具”，而不是“世界模型能力排行榜的终局答案”。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与 agent/具身智能方向直接相关：论文比较 VLA 策略、世界动作模型和基础模型在操作、导航、规划任务上的表现，并讨论“理解—执行断裂”，适合关注 embodied agent 的读者。

## 基本信息

- 作者：Junshu Pan, Zhixiang Zhou, Xingyu Hu, Wenhan Wang, Kejia Bian, Xiaoyang Yuan, Ji Zhao, Yuanshi Wang, Zongkai Liu, Ningxin Hu, Tiancheng Yu, Tiancheng Han, Jiayin Chen, Kaipeng Zhang, Bin Fu, Tianxing Chen, Yu Qiao, Qiaosheng Zhang, Wenqi Shao
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CV, cs.AI, cs.RO
- 日期：2026-12-08
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.13258v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先使用了 PDF 语义检索命中的 Introduction/Results/Conclusion 片段，并纠正了 heuristic_draft 把 RSI 误作核心方法、把权重方案误作关键结果等断裂片段；未在证据中出现的公式、机构信息和具体数值未编造。
