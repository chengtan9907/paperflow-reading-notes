---
user_id: "cheng tan"
paper_id: 25124
arxiv_id: "2612.23244v1"
title: "VideoGeneralist: Coding Agents Are Strong Video Reasoners"
publish_date: "2026-12-14"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.23244v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.23244v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-19T23:08:28"
---
# VideoGeneralist: Coding Agents Are Strong Video Reasoners

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：coding agents · video reasoning · agentic video understanding · long video understanding

## 一句话总结

论文提出 VideoGeneralist：把最小配置的终端 coding agent 通过单一 VLM 查询接口（如 `cva perceive`）直接用于视频理解，无需手工设计视频工具、记忆或搜索模块；在跨视频推理、长视频理解和时序动作定位上与专用 agentic 框架持平或更优，并通过独立 proposer agent 从执行轨迹中演化可复用技能，在 CrossVid 达到 65.6% 准确率、比此前最佳高 2.7 个百分点，且技能可跨数据集迁移。

## 摘要

> Answering questions about long recordings or multiple related videos requires finding and relating a small fraction of their visual content. Which moments matter can depend on earlier observations, making visual inspection an iterative part of reasoning. Agentic video methods support this process, but rely on specialized tools, memory structures, and search procedures designed for the settings they target. We demonstrate that coding agents, designed for open-ended, multi-step problem solving in a terminal, are strong video reasoners without specialized design. We present VideoGeneralist, which adapts a minimally configured coding agent to video understanding, allowing it to compose visual reasoning procedures through a vision--language model (VLM) query interface rather than a hand-designed visual toolset. For each query, the agent selects the videos, temporal windows, and frame rate, then uses the response to decide what to inspect next. Its initial instructions describe only this interface, without prescribing reasoning strategies. Across cross-video reasoning, long-video understanding, and temporal action localization, \method matches or exceeds hand-designed agentic frameworks that use the same backbones. VideoGeneralist can also improve from experience: a separate proposer agent refines reusable instructions, or skills, from execution traces and task feedback while all model parameters remain frozen. With learned skills, VideoGeneralist achieves 65.6% accuracy on CrossVid, surpassing the prior best method by 2.7 percentage points. We also demonstrate cross-dataset skill transfer, with skills evolved on one dataset improving performance on other benchmarks. Project page: https://joefioresi718.github.io/VideoGeneralist_webpage/

Q1: 这篇论文试图解决什么问题？

一、任务层问题
1. 长视频与多视频问答的证据是稀疏且条件依赖的：回答一个问题通常只需要少量帧或片段，但哪些片段重要取决于前面的观察，无法在单次固定采样中预先确定。
2. 跨视频推理要求在不同视频、不同时间窗之间建立对应关系，例如同一事件或对象在不同视角、不同时间出现；agent 需要反复决定“看哪个视频、看哪一段、看多密”。
3. 时序动作定位要求精确边界和细粒度动作判断；固定帧率或均匀采样容易漏掉关键瞬间。
二、现有方法的问题
1. 现有 agentic video 方法通常为特定场景设计专用视觉工具、记忆结构、搜索流程和历史压缩方式；这些设计有效，但难以通用，且引入大量人工工程。
2. Single-pass VLM 受上下文窗口、采样帧数和时序分辨率限制，且没有“看到结果后再决定下一步”的闭环；在需要多跳检索的任务上容易过早下结论。
3. 在同一 backbone 下，手工 agent 框架与通用 coding agent 的能力边界尚未被系统比较。
三、论文的核心研究问题
1. 一个为终端开放式多步问题求解而设计的 coding agent，是否可以在不加入专用视频工具、记忆模块或搜索算法的前提下，仅通过 VLM 查询接口完成迭代式视频推理？
2. 如果能，哪些能力是必要的？论文的答案是：shell/代码执行、文件系统、上下文记忆、选择时间窗与帧率的自由，以及一个最小的 VLM 查询接口。
3. 经验能否在不更新模型参数的情况下被沉淀和复用？论文让独立 proposer agent 从执行轨迹和任务反馈中演化 skills（可复用指令包），并测试跨数据集迁移。
四、隐含假设与边界
1. 假设 VLM 的文本返回足以支撑推理；agent 不能直接看像素，细粒度视觉信息会经过有损的文本瓶颈。
2. 假设 coding agent 的通用规划与代码能力可以替代领域专用工具；这要求底层 reasoning model 足够强。
3. 假设“少即是多”：初始只给接口说明和一个基础 skill，不规定推理策略；但仍保留技能库、执行轨迹反馈和超时控制等最小脚手架。
4. 代价是迭代调用 VLM 的运行时和超时风险；对小模型尤其明显，检索片段中的 timeout 分析支持这一点。
五、论文切入点的价值
1. 把 agentic video 从“专用工具设计问题”转化为“通用 coding agent + 最小接口 + 经验技能”的问题。
2. 用同 backbone 比较、三任务评测和 skill 演化消融，检验这一主张的边界。

Q2: 有哪些相关研究？

一、Agentic video understanding：直接对话对象
1. 检索片段中明确出现 VideoARM 与 LensWalk，二者是论文在 CrossVid 上的主要对比方法，代表“为视频推理设计专用工具、搜索和记忆”的路线；论文声称在相同 backbone 下与其持平或更优。
2. 这类方法通常把长视频切分、检索、记忆写入、跨片段比较等流程固化在框架里；VideoGeneralist 的差异是不预置这些流程，而由 coding agent 自行编写和组合检查步骤。
二、长视频与多视频 VLM 推理
1. Single-pass VLM 路线依赖固定采样帧数、帧率、视觉 token 压缩或检索增强；优点是延迟低，缺点是无法根据中间观察自适应决定下一步看哪里。
2. 长视频理解 benchmark（检索片段出现 MLVU）和跨视频推理 benchmark（CrossVid）是论文检验迭代检查价值的场景；时序动作定位（PerceptionTest，Action mAP）检验细粒度时间边界。
三、Coding agents 与终端 agent
1. 与 ReAct、代码即策略、SWE/终端 agent 等“LLM 通过 shell、文件系统和代码执行进行多步求解”的研究相邻；本文把这种范式直接迁移到视频理解。
2. 关键区别是：agent 不直接消费图像，而是通过 `cva perceive` 这类 VLM 查询命令获取文本观察；这也使“写代码处理视频、组织证据”成为自然能力。
四、技能库、经验反思与提示演化
1. 与 Voyager 式可复用技能库、Reflexion 式执行反馈、prompt optimization 或 agent self-improvement 等工作相邻；具体引用需回原文核对，摘要与片段未给出完整 Related Work。
2. 本文的差异在于：skill 是自然语言指令包，可带脚本、模板和测试，不是模型参数；由独立 proposer agent 修改，solver 冻结；并用跨数据集迁移检验技能是否只是记住 benchmark。
五、时序动作定位
1. 传统方法依赖滑动窗口、动作提议或帧级分类；视频 agent 方法则需要决定在哪些时间点调用 VLM、如何把粗定位细化。
2. 检索片段中的 evolved skill 展示了“先抽若干时间点帧、再看另一视角、再判断动作是否发生”的分层策略，并用开放式描述避免 leading yes/no 提问。
六、可定位的空白
1. 现有 agentic video 工作大多自带专用工具、记忆和搜索；本文问的是：如果把这些都拿掉，只留 coding agent 与单一 VLM 接口，是否仍然成立。
2. 现有技能学习工作多用于游戏、网页或代码任务；本文将其用于视频推理，并报告跨数据集迁移。
3. 需要回原文核对的点：Related Work 对上述脉络的准确分类、引用和与本文的差异陈述。

Q3: 论文如何解决这个问题？

一、总体架构
1. Solver：一个最小配置的终端 coding agent，拥有 shell、文件系统、代码执行和上下文；不预置专用视频工具、记忆模块或搜索算法。
2. 视觉接口：所有视觉信息通过一个同步 CLI 查询接口获取；检索片段中为 `cva perceive`，示例调用如 `cva perceive --media Vk.mp4 --fps 2 --prompt ...`。调用返回 VLM 对指定视频、时间窗和帧率的文本观察。
3. 输入：问题、候选答案或选项表、媒体标签与路径；solver 看到技能目录，按需读取 skill 的完整说明和辅助文件。
4. 初始技能库：检索片段显示只有一个基础 skill，主要解释如何调用 perception 以及答案选项表；初始指令只描述接口，不规定推理策略。
二、单次任务的迭代闭环
1. Solver 读取问题和媒体列表，决定先看哪个视频、哪个时间窗、什么帧率。
2. 构造 prompt 并调用 `cva perceive`；片段强调 perception 是同步的，一次调用立即返回，按需顺序调用多次。
3. 根据返回文本更新假设：如果证据不足，就换时间窗、提高或降低帧率、看另一视频或视角，或先用代码抽取、拼接帧再查询。
4. 代码执行能力使其可以写脚本做时间戳换算、抽帧、切窗、拼接、解析 VLM 返回；这是“compose visual reasoning procedures”而非调用固定工具集的含义。合理推断：片段直接展示的是 perceive 调用和技能说明，完整脚本示例需回原文。
5. 最终汇聚证据，输出答案或选项。
三、技能包结构
1. 一个 skill 是目录：核心 instructions，可选 supporting scripts、prompt templates、tests；solver 先看名称和描述，判断相关后读取全文，必要时调用辅助文件。
2. 作者规范强调：写清楚何时使用该 skill、应发起多少次 perceive 调用、如何合并多次回答；偏好 worked patterns（可模仿的具体示例），少写抽象建议。
3. 检索片段中的 evolved skill 示例（时序动作定位）：抽取 0、1、2、3、4、5、6、8 秒帧；检查另一视角；用 0 秒红框识别 A1；跟随被镜头带出画面的停放车辆；先让 VLM 描述这个人在该时间窗做什么，再由 agent 判断动作是否发生，明确警告不要用点名目标动作的 leading yes/no 问题。
4. 技能还包含运行时约束：不要在 `cva perceive` 外再套 shell timeout，外层 runner 已有总时限。
四、技能演化（无参数更新）
1. 独立 proposer agent 读取 solver 的执行轨迹和任务反馈，提出可复用指令或技能包的修改；所有模型参数冻结。
2. 片段显示 proposer 侧有 self-reflection notebook，以及结构化失败记录字段：actual_failure、expected_behavior、components、axis（explore 新机制或 exploit 精炼已有机制）。
3. 演化后的技能库由 solver 在后续任务中按需加载；摘要报告在 CrossVid 上达到 65.6%，并显示跨数据集迁移。
4. 检索片段未完整给出 proposer 的接受准则、迭代次数、技能筛选与回滚机制；这些是阅读原文时应重点核对的方法细节。
五、设计取舍
1. 极简接口保留了通用性，但把规划、工具编排和错误恢复都压给 reasoning model；强模型受益明显，小模型可能超时或循环。
2. 同步顺序 VLM 调用便于控制，但牺牲并行度和延迟；CrossVid 每问约 108.8 秒。
3. 技能是外部程序性知识，可解释、可编辑、可迁移，但会引入技能库膨胀、选择错误和 benchmark 过拟合风险。

Q4: 论文做了哪些实验？

一、任务与基准
1. 跨视频推理：CrossVid，指标 Accuracy；要求在多段相关视频间选择、对齐和比较证据。
2. 长视频理解：MLVU，指标 M-Avg 与 G-Avg；检索片段中的表注说明小模型表里 G-Avg 采用 0–10 量表，M-Avg 为 0–100。
3. 时序动作定位：检索片段显示在 PerceptionTest 上报告 Action mAP；需要定位动作发生的时间段。
二、对比方法与配置
1. Single-pass VLM：直接让 VLM 看视频或采样帧回答，作为无迭代基线。
2. 手工 agentic 框架：检索片段明确出现 VideoARM 与 LensWalk；摘要称与使用相同 backbone 的手工 agentic 框架比较。
3. 主实验 backbone：检索片段标注所有 agentic 方法使用 Opus 4.8 作为 reasoning model、Gemini 3.6 Flash 作为 VLM；该信息来自附录或表注片段，需回原文核对。
4. 小模型设置：Qwen 3.5-9B 同时用于 single-pass、solver 和 perception；另有单独的超时率统计。
三、指标与运行协议
1. Accuracy、MLVU M-Avg 与 G-Avg、Action mAP；Timeout rate（评测问题的百分比）；Runtime（每题平均 wall-clock 秒数）。
2. 片段说明所有方法在同一 API 设置和并发下运行；外层 runner 对 perceive 有总时限，禁止在 perceive 外再套 shell timeout。
3. 需要核对：timeout 如何判定（整题超时还是单次 perceive 超时）、超时是否计 0 分、重试次数、并发数。
四、主要结果
1. CrossVid：Single-pass VLM 54.3%，VideoARM 59.0%，LensWalk 62.9%，VideoGeneralist 65.6%；比此前最佳 LensWalk 高 2.7 个百分点。
2. 运行时（CrossVid，秒/题）：Single-pass 33.1，LensWalk 56.5，VideoARM 110.6，VideoGeneralist 108.8；VideoGeneralist 与 VideoARM 接近，但高于 LensWalk 和 single-pass。
3. 摘要报告在跨视频推理、长视频理解、时序动作定位三类任务上 matches or exceeds 同 backbone 的手工 agentic 框架；检索片段未给出主模型在 MLVU 与 PerceptionTest 上的具体数值，需回原文。
4. 小模型消融（检索片段 Table S10 一组数值）：Single-pass → Solver+perception → +evolved skills：CrossVid Accuracy 44.1→50.4→54.4；MLVU M-Avg 72.7→78.3→80.2；MLVU G-Avg 5.17→5.71→6.12（0–10）；Action mAP 14.2→17.4→20.6。
5. 超时片段（同一检索片段中的另一组表格数值）：Single-pass VLM 在 CrossVid、MLVU、PerceptionTest 的 timeout 均为 0；Solver+perception 的 timeout 分别约 27.7%、7.3%、41.9%。同时该片段中 solver+perception 的 MLVU G-Avg 4.77、PerceptionTest Action mAP 4.0，低于 single-pass 的 5.00 和 11.8。
6. 关于第 4、5 条的重要说明：PDF 抽取片段中 Table S10、S11 的表头、表注和数值发生错位，44.1 等数值与 26.6、27.7 等数值可能来自不同表或不同设置，不能仅凭片段确认对应关系；但“小模型下 agent 超时率是重要风险”和“evolved skills 带来一致提升”的趋势在片段中较明显。
五、消融与迁移
1. 消融轴：single-pass → solver+perception → +evolved skills；片段显示 skills 在小模型上对四个指标均有增益，运行时略增。
2. 摘要报告跨数据集技能迁移：一个数据集上演化的 skills 能提升其他 benchmarks；具体迁移矩阵和增益数值未在片段中出现。
3. 主模型 base solver 与 +skills 的完整对照、技能数量与迭代次数的消融未在片段中出现。
六、实验设计评价
1. 优点：同 backbone 比较、跨三类任务、同时报告 accuracy、runtime 和 timeout，避免只看精度。
2. 不足或待核对：统计显著性、随机种子、API 成本、调用次数、超时处理、不同 baseline 的推理预算未在片段中完整呈现。

Q5: 发现了什么实验现象？

一、最小化设计已经很强
1. 摘要的核心观察是：仅给 coding agent 一个 VLM 查询接口和极少的初始说明，它就能在跨视频推理、长视频理解、时序动作定位上追平或超过手工设计工具、记忆和搜索的 agentic 框架（相同 backbone）。这提示“迭代式视觉检查 + 通用代码与终端能力”可能比领域专用工具更重要。
2. 这一结论有边界：所谓“无专用设计”仍保留了 VLM 查询 CLI、技能目录、外层超时和选项表，不是零脚手架。
二、技能演化带来的行为变化
1. CrossVid 从 single-pass 54.3% 提升到 65.6%；相对 single-pass 提升 11.3 个百分点，相对此前最佳 LensWalk 提升 2.7 个百分点。
2. 小模型上，single-pass → solver+perception → +evolved skills 在 CrossVid、MLVU、Action mAP 上单调提升；说明技能能把部分“如何看”的知识从模型参数外置。
3. Evolved skill 的具体行为线索：在时序定位中，先抽取若干时间点帧，再让 VLM 开放式描述人在做什么，最后由 agent 判断动作是否发生；明确警告不要用点名目标动作的 leading yes/no 问题。片段暗示开放式提问比 leading question 更可靠，代价是略增运行时；这条需要回原文核对具体对照数值。
三、运行时与精度的张力
1. CrossVid 上 VideoGeneralist 65.6%、108.8 秒，LensWalk 62.9%、56.5 秒，Single-pass 54.3%、33.1 秒，VideoARM 59.0%、110.6 秒。相对 LensWalk，VideoGeneralist 用约 1.9 倍运行时换 2.7 个百分点；相对 single-pass 用约 3.3 倍运行时换 11.3 个百分点。
2. 摘要称与 VideoARM 运行时接近但精度更高；这说明通用 coding agent 并没有比手工 agent 更慢到不可用，但仍远非实时。
四、小模型与超时风险
1. 检索片段中的 timeout 统计显示：single-pass 在 CrossVid、MLVU、PerceptionTest 上 0 超时；solver+perception 分别约 27.7%、7.3%、41.9% 超时，需核对表头。
2. 同一片段中 solver+perception 在 MLVU G-Avg（4.77 对 5.00）和 PerceptionTest Action mAP（4.0 对 11.8）上低于 single-pass，说明弱模型下多步 agent 可能因规划失败、循环或超时而伤害性能；这不是普适增益。
3. 但另一组 Table S10 数值显示 Qwen 3.5-9B 下 solver+perception 和 evolved skills 均提升各指标；两组数字的差异可能来自不同子集、设置或表头错位，不能简单合并。可确认的是：小模型是该方法的关键失败模式，论文专门报告 timeout。
五、技能迁移与泛化
1. 摘要报告跨数据集技能迁移成功：技能不是只记住某个 benchmark 的答案，而包含可迁移的程序性知识，如检查顺序、提问方式和时间窗选择。
2. 但片段未给出迁移矩阵；无法判断迁移增益大小、哪些技能迁移、是否对目标数据集有负迁移。
六、指标间张力
1. Accuracy 或 mAP 与 runtime、timeout 并非同向：更复杂的 agent 往往更准但更慢、易超时；单次 VLM 更快但精度低。
2. 技能演化可能提升精度但增加调用次数和运行时；部署时需按预算选择是否加载 skills。
3. 评价中应同时看成功率、超时率、平均运行时和 API 成本，否则 agent 的收益可能被超时与成本抵消。

Q6: 有什么可以进一步探索的点？

一、接口与工具边界
1. 系统研究最小必要接口：仅 VLM 文本查询是否足够？加入音频、ASR、OCR、物体跟踪、镜头边界、元数据、视频摘要等通用接口后，精度与时延如何变化？
2. 探索代码执行与 VLM 调用的更优分工：哪些步骤用确定性 CV 代码完成抽帧、切镜、拼接和计时，哪些交给 VLM 判断。
二、技能演化机制
1. 更好的 credit assignment：从长执行轨迹中定位是哪一步导致失败，把反馈归因到具体 skill 段落或脚本，而非整包重写。
2. 技能选择、组合、剪枝与版本管理：避免技能库膨胀、冲突和错误触发；研究 cross-model skill transfer，即强模型演化、弱模型使用。
3. 技能验证与防过拟合：自动测试、留出集、对抗性反馈、跨数据集与跨任务迁移矩阵；避免技能记住 benchmark 的答案分布或提示格式。
4. 将技能演化与模型训练结合：技能蒸馏到权重、RL 或微调与外部技能库的互补；比较冻结参数加技能与参数更新的性价比。
三、效率与鲁棒性
1. 降低运行时：并行或批量 perceive、缓存、自适应帧率、由粗到细搜索、早期停止、预算感知规划；在给定 token 或时间预算下优化 accuracy。
2. 小模型鲁棒性：研究为什么 solver+perception 会超时或循环，设计终止判据、最大调用次数、失败恢复和回退到 single-pass 的机制。
3. 校准与不确定性：让 agent 估计当前证据是否足够，避免过度检查或过早回答。
四、评测与科学应用
1. 扩展 benchmark：更多长视频与多视频、真实世界噪声、跨摄像头、流式视频；报告统计显著性、成本与失败分类。
2. AI-for-science：实验记录、动物行为、手术或操作视频、显微镜时序、多视角观测等场景需要领域技能和隐私、伦理约束；可研究领域技能迁移与可审计性。
3. 生成与编辑：把迭代视觉检查和技能演化用于视频生成中的自动评估、长视频一致性检查、编辑 agent 和失败回退。
五、机制与安全
1. 理论上解释为什么 terminal coding agent 在视觉推理上有效：外部记忆、代码执行、工具编排、上下文管理各自的贡献。
2. 安全：shell 级 agent 的沙箱、权限、文件隔离、API 成本上限；视频内容中的 prompt injection 或误导性文本对 agent 的影响。
3. 可解释性：技能文本和 trace 是可审计的程序性知识，可研究其可解释性与失败模式。

Q7: 总结一下论文的主要内容

一、论文要解决的问题
论文研究长视频与多视频问答。此类任务的答案通常只依赖视频中的一小部分内容，而且哪些时刻重要会随先前观察而改变：先看到某个线索，才知道下一步该看哪个视频、哪段时间。因此视觉检查不是一次性前向计算，而是迭代的推理过程。现有 agentic video 方法，如检索片段中的 VideoARM、LensWalk，为这一过程设计了专用视觉工具、记忆结构、搜索流程和提示模板，效果不错但依赖大量手工设计，且不同任务和数据集之间难以复用。Single-pass VLM 则缺少闭环：它必须在回答前决定采样哪些帧，受上下文长度和时序分辨率限制，容易漏证据。
二、核心主张
论文的主张是：为终端开放式多步问题求解而设计的 coding agent，本身就是强视频推理器；不需要为视频专门设计视觉工具集、记忆模块或搜索算法。只要给它一个最小的 VLM 查询接口，它就能用 shell、代码执行、文件系统和上下文来组织证据，决定下一次看哪里。
三、方法
1. VideoGeneralist 把最小配置 coding agent 作为 solver。所有视觉信息通过同步 CLI 查询接口 `cva perceive` 获得；solver 选择视频、时间窗、帧率并构造 prompt，VLM 返回文本观察，solver 根据观察决定下一步。片段中的示例调用如 `cva perceive --media Vk.mp4 --fps 2 --prompt ...`。
2. 初始指令只描述接口，不规定推理策略。初始技能库只有一个基础 skill，解释如何调用 perception 以及答案选项表；solver 可自行写代码抽帧、切窗、拼接、解析返回。检索片段强调 perception 是同步的，应按需顺序调用；不要在 perceive 外再套 shell timeout，外层 runner 有总时限。
3. 技能是目录形式的可复用指令包：包含 instructions，可选 supporting scripts、prompt templates 和 tests。solver 先看名称与描述，再按需读取全文。写作规范要求说明何时使用、需要多少次 perceive、如何合并答案，偏好 worked patterns 而非抽象建议。
4. 经验学习：独立 proposer agent 读取 solver 的执行轨迹和任务反馈，修改或演化 skills；所有模型参数冻结。片段显示 proposer 有 self-reflection notebook 和结构化失败记录，字段包括 actual_failure、expected_behavior、components、axis 等于 explore 或 exploit。演化出的技能可包含具体策略，例如时序定位时先抽若干秒帧、看另一视角、先让 VLM 开放式描述人在做什么再判断，避免用点名动作的 leading yes/no 问题。
四、实验
1. 任务：CrossVid 跨视频推理 Accuracy、MLVU 长视频理解 M-Avg 与 G-Avg、PerceptionTest 时序动作定位 Action mAP。
2. 对比：Single-pass VLM、VideoARM、LensWalk，以及同 backbone 的手工 agentic 框架。主实验片段标注 Opus 4.8 作为 reasoning model、Gemini 3.6 Flash 作为 VLM；小模型实验用 Qwen 3.5-9B。
3. 指标：Accuracy、M-Avg、G-Avg、Action mAP、Timeout rate、Runtime（每题平均 wall-clock 秒数）。
4. 主要结果：CrossVid 上 VideoGeneralist 65.6%，超过此前最佳 LensWalk 62.9% 约 2.7 个百分点；VideoARM 59.0%，Single-pass 54.3%。运行时 108.8 秒每题，与 VideoARM 110.6 秒接近，但高于 LensWalk 56.5 秒和 single-pass 33.1 秒。摘要称在三个任务上匹配或超过同 backbone 的手工 agentic 框架。
5. 小模型消融（Table S10 片段）：single-pass → solver+perception → +evolved skills 在 CrossVid 44.1→50.4→54.4，MLVU M-Avg 72.7→78.3→80.2，G-Avg 5.17→5.71→6.12（0–10），Action mAP 14.2→17.4→20.6。
6. Timeout 片段：single-pass 为 0；solver+perception 在 CrossVid、MLVU、PerceptionTest 上约 27.7%、7.3%、41.9%。同一片段还显示 solver+perception 在 MLVU G-Avg 和 PerceptionTest Action mAP 上低于 single-pass，提示弱模型下 agent 失败风险。需注意 PDF 片段中表头与表注错位，部分数字对应关系待核对。
7. 跨数据集迁移：摘要报告在一个数据集上演化出的 skills 能提升其他 benchmarks；具体迁移矩阵未在片段中出现。
五、贡献与意义
1. 把 agentic video 的讨论从“如何设计专用视频工具、记忆和搜索”转向“通用 coding agent + 最小 VLM 接口 + 可演化技能”。
2. 证明在论文设定下，通用 coding agent 在三类视频任务上可竞争或超过手工 agentic 框架，且不更新模型参数就能从经验中改进。
3. 提供了技能包写作规范、失败记录格式、同 backbone 比较、runtime 与 timeout 评测等可复用工程经验。
4. 对 agent 系统设计的启示：通用代码与终端能力、外部技能库和迭代感知可能比领域专用工具更重要；但强模型依赖、运行时和小模型超时仍是边界。
六、边界与阅读提醒
1. 这不是“任意模型都能用”的结论：主实验依赖强闭源模型；Qwen 9B 小模型下 timeout 明显。
2. Agent 不能直接看像素，VLM 文本返回是信息瓶颈；提示敏感性和幻觉会传导。
3. 技能演化可能过拟合 benchmark；跨数据集迁移是有希望的证据，但开放域泛化仍待验证。
4. PDF 检索片段存在表格错位、断行和 OCR 噪声；本报告中的小模型与 timeout 数值尤其需要回原文核对，不能直接作为定论。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与 agent 方向直接相关：把 coding agent 或 terminal agent 用于视觉推理，涉及工具接口、技能库、执行轨迹、自反思与无权重更新学习，可作为 agent 系统设计案例。

## 基本信息

- 作者：Joseph Fioresi, Fabian Caba Heilbron, Shwetha Ram, Mubarak Shah, Pankaj Nathani
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CV, cs.MA
- 日期：2026-12-14
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.23244v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了摘要与 33 个 PDF 语义检索片段，重点采用 Method 片段中的接口、技能格式和实验表信息；片段存在表格错位、断行与 OCR 噪声，具体数值和模型配置建议回原文核对，heuristic_draft 中若干明显噪声片段未被直接采用。
