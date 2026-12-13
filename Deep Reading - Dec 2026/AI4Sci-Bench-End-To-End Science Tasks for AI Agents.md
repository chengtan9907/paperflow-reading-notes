---
user_id: "cheng tan"
paper_id: 24664
arxiv_id: "2612.13502v1"
title: "AI4Sci-Bench: End-To-End Science Tasks for AI Agents"
institution: "Scale AI（据 PDF 页眉 Scale AI Research 推断；合作方包括 10 余所高校、研究所与国家实验室，完整单位列表需查原文作者 affiliations）"
publish_date: "2026-12-08"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.13502v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.13502v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-14T00:24:28"
---
# AI4Sci-Bench: End-To-End Science Tasks for AI Agents

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：agentic benchmark · ai for science · scientific reasoning · end-to-end evaluation

## 一句话总结

AI4Sci-Bench 是由 10 余所高校、研究所与国家实验室的科学家共建的 100 项端到端科学分析任务基准：智能体拿到研究组原始输入、领域软件与时限后自主选择方法，verifier 重跑其代码并与密封参考答案比对；七个前沿模型中最好者单次尝试通过率 24.3%，31 项任务无人通过，失败主要发生在科学推理而非数据处理或软件执行。

## 摘要

> We introduce AI4Sci-Bench, a benchmark of 100 end-to-end analysis tasks built with scientists and principal investigators from more than 10 universities, institutes, and national laboratories. Each task is an analysis the contributing group performs in its own research. The tasks span domains in life sciences, chemistry and materials, clinical and population health, physics, mathematics, and neuroscience. We chose fields with a large volume of computational research whose results can be verified against ground truth. The agent receives the group's inputs (raw instrument files, public data or a simulator), domain-specific software and a time limit, and chooses its own method. A verifier reruns the agent's code and compares the outputs with sealed references, using expert-validated outcome checks. Every task with a known answer has a reference solution that reaches it from the same inputs and tools. Of seven frontier models, the best passes 24.3% of single attempts, and 31 tasks are passed by none. The models mostly process the raw data and run the scientific software correctly. They fail at scientific reasoning, the chain of decisions that turns processed data into a correct result, which is the core skill the benchmark measures. In two cases agents produced results the contributing experts did not have. One corrected the experts' own reference. It found a magnetic ground state for a uranium nitride lower in energy than the one the reference used, and we replaced the reference after reproducing it. Another reproduced 4 of 6 target patterns in a human heart-cell model, in one unattended 8-hour run, on a problem that the lab which posed it has not solved. We release the tasks, verifier outputs and review records, and invite the scientific community to contribute tasks from their own fields.

Q1: 这篇论文试图解决什么问题？

**1. 领域背景与基准饱和**
AI for science 系统近期出现一批标志性进展：AI 辅助的 Riemann 猜想证明提案（Alpöge, 2026）、晶体结构与拉曼光谱双向预测的 RamanGPT（Abel et al., 2026）、在单细胞类型/状态分辨率上预测 DNA 变体调控效应的 AlphaGenome 2（Gayoso et al., 2026）。与此同时，评测侧正在饱和：前沿模型在 HLE-Diamond 上达到 80.2%、在 Terminal-Bench-Science 上达到 78.1%（原文 Introduction 明确引用）。饱和本身不是核心问题，核心问题是这些分数能否代表持续的科学进展。

**2. 两个未被现有框架回答的问题（原文明确）**
(i) 单项能力能否转化为持续的科学进展，还是只是对日常研究影响有限的孤立演示？
(ii) 被报告的成功是否有他人可独立检查、验证、复现的证据与过程支撑，还是仅凭最终输出判定？

**3. 现有 agentic science benchmark 的结构性缺口**
结合 Introduction 对 Table 1 的讨论（原文该句在检索证据中被截断，完整分类需回原文确认），可归纳为：任务粒度偏短，多为单步问答、脚本级分析或合成环境中的科学发现，缺少从原始仪器文件到可接受结论的完整链路；环境不真实，缺少领域专用软件、真实噪声与真实时间预算；评判只看最终输出，不重跑过程、不检查可复现性、缺少专家验证的结果判据；难度与能力定位不清，难以回答模型到底缺哪一环能力。

**4. 因此要解决的问题**
构建一个端到端基准：任务来自真实研究组的真实分析，输入是原始文件，工具是领域软件，agent 自主选方法，verifier 重跑代码并与密封参考比对，评分经专家验证；并用分层 tier（已知答案/专家工作流/开放问题）与失败归因，把通过率拆解成可解释的能力缺口。

**5. 隐含假设与风险**
作者明确只选结果可与 ground truth 核对的领域，这使基准系统性偏向计算型科学，湿实验、长周期实验、主观判读类科学被排除；端到端仍是小时级/单次运行级，与真实研究数月的时间尺度有差距（合理推断）；专家判据（tolerances、thresholds）虽被隐藏以防泄题，但其主观性与跨专家一致性是未完全展开的问题（需回原文确认）。

Q2: 有哪些相关研究？

**1. Agentic science benchmarks（原文 Table 1 与 Appendix C 的系统对比）**
证据中可直接确认的被引工作包括：DiscoveryWorld（Jansen et al., NeurIPS 2024 D&B），在虚拟环境中开发与评估自动科学发现 agent；SWE-bench（Jimenez et al.）及其后续 SWE-Bench Pro（Deng et al.）与 SWE-Bench Pro V2（Dan et al., Scale Labs blog, 2026），把长程任务、可执行验证与防刷榜设计结合起来；Terminal-Bench-Science 与 HLE-Diamond 被引用来论证基准饱和。原文 Introduction 用一句话概括这些 benchmark「要么…」（证据截断）；从上下文推断，其批评集中在任务不覆盖真实实验室输入与工具、只判最终输出、缺少过程可验证性（合理推断，需回原文 Table 1 核对具体维度）。

**2. 与软件工程 agent 基准的关系**
SWE-bench 系列建立了容器化环境 + 隐藏测试 + 重跑验证的范式，AI4Sci-Bench 在方法论上继承了重跑 agent 产物的思路，但把测试从单元测试换成专家验证的科学结果检查，把代码仓库换成原始仪器数据与领域软件。二者共同点是任务长程、环境真实、评分可自动复现；差异是科学任务的正确性判据更依赖领域专家与容差设定。

**3. 与虚拟/合成科学环境的关系**
DiscoveryWorld 类工作强调可控、可重复的科学发现过程，但环境是模拟的；AI4Sci-Bench 明确要求使用该组自己的输入（raw instrument files、public data 或 simulator），把外部效度放在首位，代价是任务构建成本高、可扩展性受限。

**4. AI4Science 单点系统**
RamanGPT 与 AlphaGenome 2 代表一个模型解决一个科学预测问题的路线；AI 辅助 Riemann 猜想证明代表 AI 参与数学发现。这类工作证明了能力上限，但不回答能否端到端完成一个研究组的日常分析，这正是本文的定位差异。

**5. 可复现性与过程审计传统**
论文的两个出发点（可检查、可复现）与开放科学/可复现性运动一脉相承；其 verifier 重跑 + 密封参考 + 专家验证 + 公开评审记录的组合，比只发布最终答案的 benchmark 更接近过程可审计的目标。原文还提到测试 verifier 本身（在 agent 运行前跑固定 control 集合），这是对评测的评测，在同类 benchmark 中不常见。

**6. 证据缺口**
Table 1 的完整 benchmark 清单、每个对比维度（任务长度、是否有 reference solution、是否专家验证、是否重跑）以及 Appendix C 的细节未在检索证据中展开，若要写完整的 related work 对照表需回原文。

Q3: 论文如何解决这个问题？

**1. 任务来源：与科学家共建的真实分析**
作者与 10 余所高校、研究所与国家实验室的科学家和 PI 合作，每项任务都是贡献组在自己研究中实际执行的分析（原文明确）。领域选择标准是计算研究体量大、结果可与 ground truth 核对，最终覆盖生命科学、化学与材料、临床与人群健康、物理、数学、神经科学六个领域。

**2. 任务接口：真实输入 + 领域软件 + 时限 + 自主方法**
agent 收到该组的原始输入（raw instrument files、公开数据或 simulator）、领域专用软件与时间限制，自行决定分析方法（原文明确）。任务指令列出 verifier 会打分的每一项 measure，但只隐藏 tolerances、thresholds 与 margins，且不给出方法——这是一个刻意的信息设计：让 agent 知道被考什么，但不知道如何算对（原文明确）。

**3. 三层任务分层（Table 3）**
T1 已知答案：有 ground truth；每个 T1 任务都配有 reference solution，可从同样的输入与工具到达答案（原文明确）。T2 专家工作流：从实验室原始数据出发，复现该组实际执行的分析流程（原文表述为 start from a lab's raw…，完整定义需回原文）。T3 开放问题：没有已知答案，按 milestone 评分；pass 的定义是每个 milestone 都达成，即按提出的方式解决了问题（原文明确）。

**4. 验证器：重跑 + 密封参考 + 专家验证**
verifier 重跑 agent 的代码，将输出与 sealed references 比较，使用 expert-validated outcome checks；pass 的定义是每个 graded output 都落在专家设定的限内（原文明确）。这一设计同时检查结果正确性与可复现性：不能重跑通过的输出不算通过。

**5. 对 verifier 本身的测试**
原文提到 A tested verifier. Before any agent runs, we put a fixed set of control…（证据截断）：在 agent 运行前用固定 control 集合检验 verifier 能否正确接受/拒绝。这是保证评分器不被看起来合理但错误的输出欺骗的关键步骤（合理推断其 control 包含正确参考解与已知错误解）。

**6. 失败归因：四种能力**
作者把每次失败尝试的第一个未通过 verifier check 归因到四种能力之一（Section 5.4），由两名标注者独立完成，分歧以 verifier 代码为准裁决（原文明确）。结合摘要，这四种能力大致对应读取/理解任务输入、数据处理、科学软件执行、科学推理（合理推断，完整定义需回原文 Section 2 与 5.4）。

**7. 评分与统计**
每个任务每个模型三次尝试；报告单次尝试通过率，并用配对比较给出 95% 区间；同时报告三次尝试层面的是否有模型三次全过（原文明确）。

**8. 发布物**
任务、verifier 输出与评审记录一并公开，并邀请社区贡献自己领域的任务（原文明确）。这使基准具备可扩展性与外部审计能力。

Q4: 论文做了哪些实验？

**1. 模型与配置**
七个前沿模型：GPT-6.2 Astra、Fable-5.2、Fable-5.1、Gemini-4 Neon、Gemini-4 Carbon、Opus-5.5、GPT-6 Astra；部分模型有 high/max 或 high/xhigh 两档推理努力设置（原文 Results 5.1 与 Figure 4 明确）。每个模型在每个任务上跑三次尝试。

**2. 主实验：通过率与配对比较**
报告单次尝试通过率，并以配对方式比较模型间差异及 95% 区间（原文明确）。同时比较同一模型不同推理努力档位的差异。

**3. 分层实验**
按 T1/T2/T3 统计通过情况，Figure 4b 给出 GPT-6.2 Astra high 在至少一次通过意义上的分层结果（原文明确）。

**4. 失败分析实验**
对全部失败尝试（2,580 次）做首次失败检查归因，两名标注者独立标注并裁决分歧，统计各能力的首次失败分布（原文明确；片段给出 368 次首次失败在 reading 这一数字）。

**5. 案例研究**
材料：α-U2N3 磁性基态，agent 找到比参考更低能量的状态，作者复现后替换参考（原文明确）。心脏细胞建模：O'Hara–Rudy 模型与 T-World 模型上的模式复现任务，一次 8 小时无人值守运行复现 6 个目标模式中的 4 个（原文明确）；同一 T-World 重建任务上较早的 GPT-6 Astra 最接近，达到 5/6 recordings（检索证据明确）。蛋白质组学：贡献科学家认可 agent 关于 binary cis-pQTL 对 assay accuracy 预测力弱、Olink 与 SomaScan 对跨平台信息依赖不对称、蛋白丰度影响质谱验证等发现（原文 Conclusion 明确）。

**6. 验证器可靠性观察**
部分 pattern check 使用 model judge，其投票在重跑时可能变化；证据提到某次 GPT-6.2 Astra 在 O'Hara–Rudy 任务上的运行处于 under…（截断），说明存在边界判定与重跑不稳定问题（原文明确，具体数值需回原文）。

**7. 证据缺口**
时间限制的具体数值、每个任务的算力预算、模型调用的温度/工具配置、三次尝试的聚合方式（pass@1 的定义细节）、verifier control 集合的构成与通过标准，未在检索证据中出现，需回原文 Methods/Appendix 确认。

Q5: 发现了什么实验现象？

**1. 通过率低且呈双峰分布**
最好模型单次尝试 24.3%，31/100 任务无任何模型通过，同时 27/100 任务被至少一个模型三次全过（原文明确）。这说明任务难度不是均匀分布，而是一批可稳定解决 + 一批完全无解的两端，中间地带较薄；对基准设计而言，这意味着区分度可能集中在少数任务上（合理推断）。

**2. 分层梯度：T1 > T2 > T3**
GPT-6.2 Astra high 在 T1 至少一次通过 15/20，T2 为 12/41，T3 为 8/39；多数模型通过率随 tier 下降（原文明确）。这符合开放问题比已知答案难的直觉，但也提示：即便是 T1（有参考解、答案已知），最强模型也只有 75% 的至少一次通过率——真实原始输入 + 领域软件的组合本身就有相当门槛（合理推断）。

**3. 模型间差距小且统计上不稳健**
第一名与第二名差 7.7 个百分点，但 95% 区间为 0.3–15.3，刚排除零；提高推理努力并不稳定带来增益：GPT-6.2 Astra high→max 差 0.0（−4.3 到 4.3），Fable-5.2 +3.7（−1.0 到 8.7，含零），Gemini-4 Neon +2.7（区间被截断，需回原文）（原文明确）。这是一个重要的弱/负信号：在当前基准上，更多推理 token 不是可靠的提升手段，模型排序在统计上难以分辨。

**4. 失败瓶颈在科学推理，而非数据处理或软件执行**
2,580 次失败尝试中，368 次首次失败在 reading 环节（原文提及 reading，完整能力名需回原文确认）；摘要明确指出模型大多能正确处理原始数据并正确运行科学软件，失败集中在把处理后的数据转化为正确结果的决策链（原文明确）。这一发现与 agent 的瓶颈是工具使用/代码能力的常见假设相反，是本基准最有信息量的结论之一。

**5. 验证器噪声与重跑不稳定性**
部分 pattern check 由 model judge 投票，重跑可能改变结论；除个别运行外，没有任何模型在任何努力档位下复现超过 1 个 T-World 或 O'Hara–Rudy 模式（检索证据明确）。这说明模式复现任务极难，且评分本身存在边界不确定性，pass/fail 在临界点附近可能翻转（合理推断）。

**6. agent 可以产出专家没有的结果**
α-U2N3 案例中，agent 找到比专家参考解能量更低的磁性基态，作者复现后替换了参考——这是基准反过来修正科学结论的罕见案例（原文明确）。心脏建模案例中，agent 在 8 小时无人值守运行中复现 4/6 模式，而提出该问题的实验室尚未解决；但原文同时说明 owning lab 尚未确认这些运行，且部分模式检查依赖 model judge，因此该结果应视为待专家确认的候选发现（原文明确 + 合理推断）。

**7. 专家对部分分析结论的认可**
蛋白质组学中，贡献科学家认可了 agent 关于 cis-pQTL 二值化预测力弱、Olink/SomaScan 跨平台依赖不对称、蛋白丰度影响质谱验证的三点发现（原文 Conclusion 明确）。这提示 agent 的价值可能不在全流程通过，而在提供可被专家检验的分析线索。

**8. 评分严格性的副作用**
pass 要求每个 graded output 都在限内，错误会累积；这提高了信号纯度，但也可能掩盖部分正确进展，使通过率对最后一公里错误特别敏感（合理推断，原文未直接讨论 partial credit）。

Q6: 有什么可以进一步探索的点？

**1. 扩展任务库与领域覆盖**
当前 100 项任务覆盖 6 个领域，作者明确邀请社区贡献自己领域的任务。可探索更多学科（工程、地球科学、天文观测）、更多模态（图像、时序仪器信号）、更多不可完全自动验证领域的方法论（如专家盲评 + 多评审一致性）。

**2. 科学推理能力的针对性训练与评测**
既然瓶颈在决策链而非工具使用，可构建以方法选择、误差传播、对照设计、不确定性量化为核心的训练数据与评测子集；也可把失败归因结果转化为细粒度能力标签，做能力画像而非单一通过率。

**3. 验证器鲁棒性**
去 model judge 化、确定性检查、多次重跑一致性、judge 校准与 inter-rater agreement 报告；对抗性 reward hacking 测试（agent 是否学会迎合 verifier 而非真做对）；对 tolerances/thresholds 的敏感性分析。

**4. 长程自主与资源管理**
从 8 小时无人值守扩展到数天/数周；研究 agent 的 checkpoint、失败恢复、算力/时间预算分配、主动求助与不确定性上报。

**5. 过程级评估**
不仅评最终输出，还评 provenance、审计日志、实验记录完整性、可复现性评分；把过程可检查从口号变成可打分的维度。

**6. 开放问题（T3）的评分科学化**
milestone 如何设计、专家验收协议如何标准化、如何判定新发现的 novelty 与 correctness；是否需要多专家盲评与争议仲裁。

**7. 污染与泄漏控制**
T1 任务可能源自已发表工作（原文提到 T1 可以 start from published work），存在训练数据污染风险；可探索时间切分、私有 holdout、动态任务生成、污染检测探针。

**8. 难度标定与心理测量学**
用 IRT 等项目反应理论方法估计任务难度与区分度；报告 pass@k 的统计功效；避免因 100 项任务与三次尝试导致的宽置信区间。

**9. 人机协作工作流**
α-U2N3 与心脏建模案例说明 agent 可能产出专家未有的结果；可研究如何把 agent 嵌入实验室日常（提出假设—执行—验证—署名），以及专家确认协议。

**10. 与相邻基准的对照**
与 HLE-Diamond、Terminal-Bench-Science、SWE-Bench Pro V2 做相关性分析，判断它们测的是否是同一潜变量；也可做跨基准的失败模式迁移研究。

**11. 训练侧启示**
基于失败归因构造科学推理轨迹数据；工具使用之外的推理监督；自我验证与批判机制；用 verifier 作为 reward model 的 RL 环境（需防 reward hacking）。

Q7: 总结一下论文的主要内容

**一、动机与定位**
论文的出发点是：AI for science 已出现一批标志性系统（AI 辅助 Riemann 猜想证明、RamanGPT 的晶体结构—拉曼光谱双向预测、AlphaGenome 2 的 DNA 变体调控效应预测），但评测正在饱和——前沿模型在 HLE-Diamond 上已达 80.2%、Terminal-Bench-Science 上达 78.1%。作者认为，真正未被回答的是两个问题：这些单项能力能否转化为持续的科学进展？被报告的成功是否有他人可独立检查、验证、复现的过程证据？现有 agentic science benchmark 要么任务粒度短、要么环境合成、要么只判最终输出，无法回答这两个问题。AI4Sci-Bench 因此被设计为端到端：任务来自真实研究组的真实分析，输入是原始仪器文件/公开数据/模拟器，工具是领域专用软件，agent 在时限内自主选择方法。

**二、基准设计**
100 项任务由 10 余所高校、研究所与国家实验室的科学家和 PI 共建，覆盖生命科学、化学与材料、临床与人群健康、物理、数学、神经科学六个领域；领域选择标准是计算研究体量大、结果可与 ground truth 核对。任务分三层：T1 已知答案（有 ground truth，且每个任务都有能从同样输入与工具到达答案的 reference solution）；T2 专家工作流（从实验室原始数据出发复现该组实际分析流程）；T3 开放问题（无已知答案，按 milestone 评分，全部达成即视为解决）。任务指令列出 verifier 打分的每一项 measure，只隐藏 tolerances、thresholds 与 margins，且不给出方法。verifier 重跑 agent 代码，与 sealed references 比对，使用 expert-validated outcome checks；pass 要求每个 graded output 都落在专家限内。作者还在 agent 运行前用固定 control 集合测试 verifier 本身，并公开任务、verifier 输出与评审记录。

**三、实验与结果**
七个前沿模型（GPT-6.2 Astra、Fable-5.2、Fable-5.1、Gemini-4 Neon、Gemini-4 Carbon、Opus-5.5、GPT-6 Astra）在 100 项任务上各跑三次。GPT-6.2 Astra 单次尝试通过率 24.3%，Fable-5.2 为 16.7%，二者差 7.7 个百分点（95% 区间 0.3–15.3）；Gemini-4 Carbon 11.7%，Opus-5.5 7.3%，GPT-6 Astra 5.7%，Fable-5.1 3.7%。提高推理努力没有稳定收益：GPT-6.2 Astra high→max 差 0.0（−4.3 到 4.3），Fable-5.2 +3.7（−1.0 到 8.7），Gemini-4 Neon +2.7。31 项任务无任何模型通过，27 项任务被至少一个模型三次全过。分层看，GPT-6.2 Astra high 在 T1 至少一次通过 15/20，T2 为 12/41，T3 为 8/39，多数模型通过率随 tier 下降。

**四、失败分析与关键发现**
作者对 2,580 次失败尝试做首次失败检查归因，由两名标注者独立标注、以 verifier 代码裁决分歧，把失败映射到四种能力（读取输入、数据处理、软件执行、科学推理）。结论是：模型大多能正确处理原始数据并运行科学软件，失败集中在把处理后的数据转化为正确结果的决策链，即科学推理。这与 agent 瓶颈在工具使用的常见假设相反，是本文最有信息量的负面结果。

**五、超出基准的发现**
两例 agent 产出专家没有的结果：材料科学中，agent 为 α-U2N3 找到比参考解能量更低的磁性基态，作者复现后替换了参考；心脏建模中，一次 8 小时无人值守运行复现 O'Hara–Rudy 模型 6 个目标模式中的 4 个，而提出该问题的实验室尚未解决（owning lab 尚未确认，且部分模式检查依赖 model judge，因此应视为待确认候选）。蛋白质组学中，贡献科学家认可 agent 关于 binary cis-pQTL 预测力弱、Olink/SomaScan 跨平台依赖不对称、蛋白丰度影响质谱验证的发现。

**六、结论与定位**
作者总结：AI4Sci-Bench 评估的是 agent 能否从研究组原始输入出发、独立完成可复现且被专家接受的分析；100 项任务跨 6 个领域、遵循统一质量标准；最好模型单次通过 24.3%，31 项无人通过；瓶颈是科学推理而非数据处理或软件执行；少数研究产生了有科学价值的成果。论文公开任务、verifier 输出与评审记录，并邀请社区贡献任务。其方法论价值在于把真实输入 + 领域软件 + 自主方法 + 重跑验证 + 专家验收 + 分层难度 + 失败归因组合成一个可审计的评测框架。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与你的 agent 方向直接相关：它把 agent 评测从工具调用/代码能力推进到真实科研决策链，可作为 agent benchmark 设计的参考。

## 基本信息

- 作者：Guangze Luo, Weijun Luo, Ying Wang, Rui Duan, Zhi Yu, Liangbo Liang, Jikai Liu, Chen Yang, Xiaodong An, Almir Aljović, Benyuan Liu, Yilin Zhao, Zeru Zhu, Yidong Zhou, Xingjian Hu, Linke Li, Qiayi Zha, Xinyu Wang, Haodong Tian, Mikael Toye, Bethany Barnwell, Yung-Ying Chen, Jingyun Yang, Nicholas Zahn, Xiaokai Zhu, Hang Ren, Darius Peteleaza, Arpad Gellert, Tyler Williams, Grant McNamara, Jing Tang, Haozhe Wang, Xi Ling, Xiuquan Zhou, Ji Liu, Lav Varshney, Min Yun, Audrey Sederberg, Elizabeth Cherry, Flavio Fenton, Bo Yuan, Na Li, Huan Zhao, Ying Liu, Tu Trinh, Razvan Dumitru, Jimmy Feng, Corey Hu, Minglai Yang, Renxiong Wang, Yuan, Xue, Mohamed Elfeki
- 机构：Scale AI（据 PDF 页眉 Scale AI Research 推断；合作方包括 10 余所高校、研究所与国家实验室，完整单位列表需查原文作者 affiliations）
- 来源：arxiv
- 主题/分类：cs.AI
- 日期：2026-12-08
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.13502v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先使用了 PDF 语义检索命中的 Introduction/Results/Conclusion 片段与摘要，heuristic_draft 中混入的参考文献碎片（如 d Using Scientific Software. arXiv preprint）未被采用；部分字段（Table 1 完整对比、verifier control 细节、时间限制与统计配置）证据不足，已在对应位置标注需回原文确认。
