---
user_id: "cheng tan"
paper_id: 25088
arxiv_id: "2612.22831v1"
title: "ConstructionBench: How Does Collaborative Visual Construction Scale?"
publish_date: "2026-12-14"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.22831v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.22831v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-19T23:06:42"
---
# ConstructionBench: How Does Collaborative Visual Construction Scale?

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：multi-agent systems · agent scaling · collaborative construction · benchmark

## 一句话总结

论文提出 ConstructionBench 这一共享视觉建造基准：多 AI 智能体在同一工作区协作拼拼图与搭 3D 积木（含必须合力抬举的 weighted 任务），系统测量团队规模从 1 扩到 32 时完成速度与正确性的缩放规律，发现规模收益显著递减（1→2 提速中位数 1.7×，16→32 仅 1.2×），任务越大越受益、团队过大反而变差

## 摘要

> Collaborating in the physical world requires agents to plan their work, keep track of progress, and coordinate their actions. How well do these abilities scale as AI agent teams grow? We introduce ConstructionBench, a benchmark where teams of AI agents work together to assemble jigsaw puzzles and 3D brick structures in a shared environment, where their actions can help or interfere with one another. Across frontier models, we find that larger teams generally build faster, but with diminishing returns. Doubling a jigsaw team from one to two agents yields a median 1.7$\times$ speedup, compared with 1.2$\times$ from 16 to 32 agents. Larger tasks benefit more from additional agents, but oversized teams can perform worse. Tasks requiring agents to move objects together take longer, but benefit more from additional agents than tasks without such constraints. ConstructionBench provides a foundation for studying how AI agents coordinate and build together in shared physical environments.

Q1: 这篇论文试图解决什么问题？

【核心问题】
在共享的视觉/物理工作区里，多智能体协作的收益会随团队规模如何缩放？具体是三问：(a) 当 AI agent 团队从 1 个扩到 32 个，协作建造（拼图、3D 积木）的完成速度与正确性如何变化；(b) 边际收益在何处开始递减、饱和，甚至反转为负；(c) 任务体量（9/36/144/324 件）与是否要求“合力搬抬”这类物理协作约束，如何调节缩放曲线。

【问题的三层结构】
1. 能力层：协作建造要求 agent 同时具备长程规划（先搭什么、怎么分工）、进度追踪（已完成/待完成/被他人占用的物件）、空间协调（避免抢件、重复放置、互相阻挡）、以及主动沟通（消息 + 共享白板）。这些能力在单人任务中基本不会出现，只有在共享环境里才会暴露。
2. 度量层：论文明确指出“个体生产力不总能反映 agent 对团队的贡献”。在 weighted 构建中，有些 agent 只负责帮队友抬举（help），从不直接放置砖块，但对团队成果是必要贡献；用“放了多少块”这种个体产出指标会系统性低估协作型 agent。这构成了多智能体评价体系上的开放难题，也直接影响信用分配与优化目标的设计。
3. 规模层：已有 agent scaling 工作多关注“agent 数量/协调结构 → 任务成功率”，但缺少一个可同时操纵 团队规模 × 任务尺寸 × 协作物理约束 三个轴的可控环境，因此无法回答“加人的边际收益在哪里消失、为什么消失”。

【为什么该任务非平凡（隐含假设与边界条件）】
- 并行动作既可能互助也可能互扰：件是互斥资源、每人有自己的工作区 spot、weighted 任务需要同时抬举，所以“加人”同时增加并行算力与冲突面，二者相互抵消形成非单调曲线。
- 时间预算受限：片段中的规则写明“Time passes while you think”，思考与行动都计时，因此“多推理一会儿”与“多派一个 agent”在总时间上是直接竞争关系（这一点由任务说明片段直接支持）。
- 正确性并不能由“我拼完了”这句话自动确定：评测中专门检测“声称完成但实际未完成”的情况（片段可见 “Claims that the build is finished when…”），因此速度与正确性必须同时度量，否则缩放曲线可能被“更快但更错”的团队污染（合理解读）。

【论文的立场】
论文认为规模扩展问题不能只看“有多少 agent 可用”，而要看“它们能否有效协同”（“requires understanding not only how many agents are available, but how effectively they can work together”）；协调本身也耗时，因此简单增加人数很容易落入收益递减区间。

Q2: 有哪些相关研究？

【依据论文 Related Work 段落（片段存在断行、参考文献混排，以下按主题重组）】

1. 单 agent 能力评测：已有评测覆盖软件工程、网页/浏览器、计算机操作与工具调用任务 [25,36,41,68,72,74]，以及需要跨长时程维持的任务 [4,11,30]。ConstructionBench 属于“环境内视觉-空间操作”一支，与纯文本或软件任务互补，而不是替代。

2. 多智能体协作机制：协作式工作流 [12,23,32,44,52,67] 与多 agent 辩论 [16,35] 是扩展单体能力的常见路径。本文关注点不同——不是“协作能否提升质量”，而是“协作规模如何影响共享物理任务的速度与正确性”。

3. Agent scaling 研究：已有工作考察性能如何依赖 agent 数量与协调结构 [27,34,43,53,76]。这是与本文最直接相关的研究，但多在对话、信息检索或软件任务上做，缺少并行动作带来的物理互扰、资源争用与合力依赖项。

4. 多智能体失败与合作能力：有工作专门分析多 agent 失败 [9]、对抗性影响/adversarial influence [66]，以及合作能力与“推理他人”（theory-of-mind 一类）的能力 [1,29,33,49,75]。这些为解读“oversized teams 变差”“虚假完成声明”等失效现象提供了参照。

5. Agent 社会仿真：模拟 agent 社会的社会行为与群体动力学 [2,48]。

6. 视觉谜题与 VLM 能力边界：片段提到拼图类任务 “remains challenging for vision-language models [10,18,54,60,70]”，说明空间拼装本身就是当前 VLM 的难度来源，这为 ConstructionBench 的任务难度提供了基线支撑。

7. 人类团队规模研究的跨领域参照：参考文献中包含 Mao, Suri & Watts 的 “An experimental study of team size and performance on a complex task”（PLOS ONE, 2016），以及一篇 2025 年的 “...of scaling agent systems” 预印本（题名在片段中被断行截断，需回原文核对）。前者确立的“团队规模增大带来协调成本、绩效递减”结论，为本文 AI agent 缩放曲线提供了人类基线对照（合理推断其被用作类比，具体引用方式需回原文确认）。

【研究空白】
现有工作要么在语言/软件协作场景测团队规模，要么把多 agent 当黑盒只看最终成功率；没有人提供一个可控的共享视觉建造环境，能同时操纵任务尺寸、团队规模与“是否必须合力搬抬”的物理约束，并同时度量速度与正确性。ConstructionBench 正是补这一块。

Q3: 论文如何解决这个问题？

【总体设计】
ConstructionBench 是一个“共享工作区的多 agent 视觉建造”基准，包含两条任务线：
- Jigsaw puzzle（2D）：拼图块放在公共堆里（shuffled），朝向被任意旋转（“turned every which way”），所有块都在桌面可见（“Everything on the table is in plain view”）。
- 3D 积木搭建：采用网格对齐（grid-aligned）的砖块，并配以简化的抬举约束（simplified lifting constraints）。

【agent 交互协议（依据片段还原）】
1. 观测：每个 agent 获得图像与文本观测（“Observations include images and text”），并可附带推理内容。
2. 动作：通过工具调用观察并操作工作区；每次行动可调用一个或多个工具，动作会真实改变世界状态。
3. 时间模型：思考与行动都消耗时间——“Time passes while you think: the longer you deliberate, the more time passes before you act”，因此推理预算与 agent 数量是竞争关系。
4. 通信与共享记忆：agent 之间可通信，并能通过工具调用维护一块共享白板（shared whiteboard / whiteboard notes）来记录分工与进度。
5. 所有权与转移：每个 agent 面前有自己的工作区 spot，只能把件 “take” 到自己 spot，别人不能从你的 spot 拿走；可以把件 “hand” 给队友。这条规则制造了显式的资源所有权与冲突面。
6. weighted 专属动作：工具表中包含 “help” 动作，且标注为 weighted only，即只有需要合力搬抬的场景才出现。

【难度轴与任务变体】
- 任务尺寸四档：9 / 36 / 144 / 324 pieces（片段中直接出现）。跨任务比较按 Sec. C 指定的 model × task size × team size 组合进行。
- plain vs weighted：weighted 任务中存在合力抬举依赖——某些砖块需要多个 agent 同时参与才能放置；plain 无此约束。摘要表述为 “tasks requiring agents to move objects together”。
- 团队规模：从 1 到 32。摘要明确给出 1→2 与 16→32 两端；中间档（4、8）为合理推断，完整网格需回原文确认。

【评价指标与完成判定】
1. 加速比指标：相对单 agent 的加速比 S(n) = T(1)/T(n)，翻倍团队的边际加速比 D(n) = T(n)/T(2n)；线性缩放对应 S(n)=n、D(n)=2。这两个量把“规模收益递减”变成可比较、可外推的曲线，而不是一句定性结论。
2. 时间归一：以时间上限的百分比作图（Time % of the limit，0/25/50/75/100），Table 4 为每种设置与团队规模设定停止上限（stopping limits）与时长。
3. 双 judge 完成判定：两个 LLM judge 独立给出标签并引用证据；仅在两位 judge 一致时才报告该标签，且把 judge 引用的证据与运行日志核对。judge 接收全部消息与白板笔记，因此通信内容本身也属于被判定的对象。
4. 聚合方式：先在每个 (模型, 任务尺寸, 团队规模) 组合内取平均，再跨组合平均，避免不均匀采样导致的加权偏差。

【设计意图与风险（合理推断）】
- 把白板与通信纳入环境，使协调有明确记录通道，可观察角色分工是否自发涌现。
- 物理是简化的（grid-aligned、simplified lifting），并非真实刚体仿真，因此结论外推到真实机器人存在边界。
- 部分 (尺寸, 团队) 组合采样次数很少（片段显示某些模型每组合最多 2 次 plain + 2 次 weighted），小样本方差需回原文核对。

Q4: 论文做了哪些实验？

【实验网格】
- 模型：四个前沿模型、中等推理强度（medium reasoning effort）。检索片段中名称被断行截断为 “...6.1 Sol”、“Claude Opus 5.5”、“Gemini 4 Argon” 与 “Kimi K3”，前三者的完整名称需回原文核对。
- 任务尺寸：9 / 36 / 144 / 324 pieces 四档。
- 任务类型：plain 与 weighted 两种（weighted 需要合力搬抬）。
- 团队规模：多档；明确出现 1、2、16、32，中间档（4、8）为合理推断。
- 采样预算：对 6.1 Sol / Claude Opus 5.5 / Gemini 4 Argon 按每个 (task size, team size) 组合采样；对 Kimi K3 每个组合最多采 2 次 plain + 2 次 weighted，合计 178 次运行（片段原文：“For Kimi K3, we sample up to two plain and two weighted runs per combination, giving 178 runs in total.”）。
- 停止条件：Table 4 列出各设置的停止上限；分析时把时间换算为时间上限的百分比。

【测量与判定流程】
1. 记录全部消息、工具调用、白板笔记与工作区状态。
2. 两个 LLM judge 各自给出完成标签并引用证据；双 judge 一致且引文能在日志中核对时，才计算该标签。judge 的输入包含全部消息与白板笔记，因此沟通质量本身会被间接评分（合理推断）。
3. 针对“提前宣称完成”的失败模式做专门检测：judge 检查当 agent 声称 “the build is finished” 时是否确实满足完成条件。
4. 指标计算：T(n) 为完成时间，S(n)=T(1)/T(n)，D(n)=T(n)/T(2n)，与线性基准 S(n)=n、D(n)=2 对比。
5. 跨任务比较：先在每个 (model, task size, team size) 组合内平均，再跨组合平均。

【对照结构（合理推断）】
- 单 agent（n=1）作为加速比基线；
- plain 与 weighted 构成“是否需要协同物理动作”的对照；
- 任务尺寸 9→324 构成工作量/协调难度的梯度；
- 多模型横向对照检验缩放曲线是否同形。

【检索片段中可见的图表】
“Plain / Weighted” 两条完成累积曲线，横轴 Time (% of the limit) 0–100，按 9/36/144/324 pieces 分面，纵轴为求解比例（Sol%），并标注了参与模型的名称（“Claude Opus 5.5, and Gemini 4 Argon; all sizes and teams”）。该图用于展示 weighted 团队起步更慢、在时间上限约一半处追平 plain 现象。完整数值需回原文图表读取。

Q5: 发现了什么实验现象？

【1. 团队规模收益显著递减（核心现象）】
- 拼图任务：1→2 agent 的中位数加速比 1.7×（线性基准 2.0×，效率损失约 15%）；16→32 agent 仅 1.2×（线性基准 2.0×，效率损失约 40%）。这两个端点的对比直接说明边际收益随 n 单调下降。
- 方向性结论是 “larger teams generally build faster, but with diminishing returns”：增益仍为正，但已远离线性。

【2. 任务尺度与团队规模的交互：出现非单调反转】
- “Larger tasks benefit more from additional agents”：工作量大时加人的边际收益更高，可解释为并行度更高、协调开销被更大的工作量分摊。
- “oversized teams can perform worse”：团队相对任务过大时出现负收益，而不是单纯饱和。可能的机制（合理推断，需回原文核对是否有诊断分析）：通信/动作通道争用、白板与消息噪声累积、抢件与所有权冲突、同一件被重复处理、以及“等队友抬举”的串行等待。

【3. Weighted（合力搬抬）任务：更慢，但也更依赖增加 agent 人数】
- 摘要明确指出：需要 agent 一起移动物体的任务“take longer, but benefit more from additional agents”。总耗时更长，因为抬举带来等待与串行依赖；但规模曲线更陡，因为抬举本身是天然的并行需求。
- 时间曲线细节：“Weighted teams start slower and catch up by half of the time limit”——weighted 团队早期完成率落后，但在时间上限约 50% 处追平 plain。这提示 weighted 的额外成本主要是启动与协调成本，而不是持续的吞吐劣势（合理推断）。

【4. 角色自发分化：个体产出 ≠ 团队贡献】
- 在 weighted 构建中 agent 自然分工：一些放砖，另一些只负责抬举辅助。论文强调一个 agent 可以在“不直接放置任何东西”的情况下做出贡献。这既否定了以“人均放置数”衡量协作效率的做法，也凸显了信用分配难题。

【5. 协调本身是真实的时间成本】
- 片段中的 “...additional agents, even though coordination itself takes time” 表明：加人带来的协调开销与动作并行收益直接对冲，因此“推理/通信预算”与“agent 数量”是可互换资源。这也解释了为何思考计时会让大团队优势被进一步削弱。

【6. 正确性是独立失效面，“虚假完成”需专门检测】
- 评测专门检测“声称已完成但日志不支持”的情况，且只有两个 judge 一致时才报告标签。这说明规模曲线必须与正确性联合解读，否则可能被“更快但更错”的团队污染。

【7. 证据缺口（需回原文核对）】
- 具体 Sol% 曲线数值、每档 (size × team × model) 的完成率与错误率、时间上限的具体取值、各尺寸的绝对完成时间，均在检索片段中被截断，本报告不对此做数值推测。

Q6: 有什么可以进一步探索的点？

1. 协调结构 × 团队规模的联合缩放：本文固定协作协议（消息 + 白板 + spot 所有权 + help），只扫 n。可探索层级式（manager-worker）、辩论式、市场/拍卖式任务分配、异步流水线、“单 leader 调度”，检验收益递减是协议瓶颈还是环境瓶颈。
2. 自适应团队规模与动态组队：既然 oversized teams 会变差，可研究由 agent 自己决定“是否加人/是否退出/是否合并 spot”的动态策略，或按任务尺寸（9/36/144/324）推导最优 n 的经验规律。
3. 角色分配与贡献归因：weighted 中的自发分工（抬举 vs 放置）值得做显式角色机制与 Shapley 式贡献归因，正面回答“如何度量帮手的贡献”这一评价难题。
4. 度量体系完善：把 wall-clock 加速比扩展为 token/成本归一化加速比、正确性加权加速比、速度-正确性帕累托前沿；同时报告方差与置信区间（部分组合仅 2 次采样）。
5. 失败模式分类与自动诊断：对死锁（互相等待抬举）、抢件冲突、重复放置、虚假完成声明建立可回归标签体系，并与已有多 agent 失败分析 [9] 对接。
6. 任务与物理扩展：引入重力与稳定性约束、不可逆步骤、部分可观测（遮挡）、工具制造、噪声感知；从简化 grid-aligned lifting 走向更真实物理，再走向真实机器人。
7. 与人队规模研究对照：把 Mao/Suri/Watts (2016) 等人类团队规模实验的协调成本模型迁移到 AI 团队，检验“协调成本随 n 超线性增长”是否为跨主体不变量。
8. 训练视角：ConstructionBench 可作为 RL/后训练的协作训练场，研究“先单 agent 学空间技能，再团队微调协作”的迁移效果，以及在通信带宽受限（白板限长、消息限条）下缩放曲线如何变化。
9. 推理预算与并行 agent 的替代率：由于思考也计时，可量化“给 1 个 agent 更多推理”与“给 n 个 agent 更少推理”在总时间相等时的等效点，从而给出实际系统设计的资源分配建议。
10. 泛化性与稳健性：跨模型（含开源与小模型）、跨任务族（拼图 vs 积木）的缩放曲线是否同形；停止上限（stopping limit）变化时结论是否稳健；人工团队与 AI 团队混合协作的可能性。

Q7: 总结一下论文的主要内容

【动机与问题】
多智能体系统被广泛当作扩展单 agent 能力的路径，但“加人是否真的更快”缺少可控证据。以往 agent scaling 研究多在对话或软件任务上看成功率，无法刻画共享物理环境中并发动作既可能互助也可能互扰的情形。论文追问：在需要共享工作区、共享物件、需要互相让路甚至合力搬抬的视觉建造任务里，团队规模扩大后速度与正确性如何缩放？何时收益递减、何时反转？

【环境与协议】
ConstructionBench 设置两条任务线：(1) 2D 拼图，拼图块放在公共堆里、朝向任意旋转，全部可见；(2) 3D 网格对齐积木搭建，带简化抬举约束。agent 通过工具调用观察并操作工作区，观测为图像 + 文本；agent 之间可通信，并通过工具调用维护共享白板记录分工与进度。规则上每人有一块自己的工作区 spot，只能把件 take 到自己这里，别人不能拿走；可以把件 hand 给队友。weighted 任务额外提供 help 动作，某些砖块必须多人同时抬举才能放置。时间模型是关键设计：思考也计时（“the longer you deliberate, the more time passes before you act”），因此推理与并行 agent 在时间预算上直接竞争。任务尺寸分 9/36/144/324 四档，团队规模从 1 扫到 32，并分 plain / weighted 两种物理约束。

【指标与判定】
论文定义相对单 agent 加速比 S(n)=T(1)/T(n) 与团队翻倍加速比 D(n)=T(n)/T(2n)，以线性缩放 S(n)=n、D(n)=2 作为理想基准，把“规模收益递减”量化为可比较曲线。完成判定采用两个 LLM judge：两人一致且引用的证据能在运行日志中核对，才报告对应标签；judge 接收全部消息与白板笔记，因此沟通行为也在被审视之列。评测流程还专门检测“声称完成但实际未完成”的虚假完成。跨任务比较先在每个 (模型, 任务尺寸, 团队规模) 组合内平均，再跨组合平均。评测覆盖四个前沿模型、中等推理强度；检索片段可见的模型名有 “...6.1 Sol”、“Claude Opus 5.5”、“Gemini 4 Argon” 与 “Kimi K3”（前三者完整名称因断行被截断，需回原文核对）；对 Kimi K3 每个组合最多采 2 次 plain + 2 次 weighted，共 178 次运行。

【主要发现】
第一，规模收益显著递减：拼图任务中 1→2 agent 的中位数加速比 1.7×，16→32 仅 1.2×，两者都远低于线性基准 2.0×。第二，任务尺度调节收益：大任务从增加 agent 中受益更多，但相对任务而言过大的团队可能表现更差，呈现非单调反转。第三，物理协同约束调节曲线：需要合力搬抬的 weighted 任务总耗时更长，但从增加 agent 中获益更多；时间曲线显示 weighted 团队起步更慢，约在时间上限一半处追平 plain。第四，角色分工自发出现：weighted 构建中有些 agent 只做抬举辅助而不直接放置砖块，说明个体产出指标无法代表团队贡献，也凸显了信用分配与评价设计的开放问题。第五，协调本身消耗时间，因此规模扩展必须与推理预算、通信协议等一起考虑。

【贡献与边界】
论文的贡献是提供了一个可控的共享视觉建造测试台，同时操纵任务尺寸、团队规模与“是否必须合力搬抬”三类变量，并配以可解释的加速比指标与较严格的完成核验流程，为后续研究协调协议、动态组队、失败模式与多体评价提供了基础设施。边界在于：物理为简化设定（网格对齐、简化抬举），并非真实仿真；部分组合采样次数很少，统计稳健性需核对；度量以 wall-clock 加速比为主，未纳入成本归一化；任务目标是明确的（拼图/积木），向开放式协作任务的外推尚待检验。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与你的 agent 方向（权重 0.10）直接重合：这是关于多智能体协作规模缩放的系统性实证工作，且给出了可复用的 benchmark 与指标定义。

## 基本信息

- 作者：Jasin Cekinmez, Addison J. Wu, Thomas L. Griffiths, Zhuang Liu, Karthik Narasimhan
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.AI, cs.CV
- 日期：2026-12-14
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.22831v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 PDF 语义检索命中的 Introduction 片段（动作/白板协议、任务与所有权规则、S(n)/D(n) 指标、双 judge 判定、实验规模与时间曲线）并对断行与模型名残缺做了显式标注；元数据与片段均未给出作者机构信息，故 institution 留空。
