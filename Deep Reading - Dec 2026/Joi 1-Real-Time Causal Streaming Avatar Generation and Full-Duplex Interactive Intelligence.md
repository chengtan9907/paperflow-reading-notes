---
user_id: "cheng tan"
paper_id: 25472
arxiv_id: "2612.35768v1"
title: "Joi 1: Real-Time Causal Streaming Avatar Generation and Full-Duplex Interactive Intelligence"
publish_date: "2026-12-21"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.35768v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.35768v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-26T14:22:31"
---
# Joi 1: Real-Time Causal Streaming Avatar Generation and Full-Duplex Interactive Intelligence

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：streaming avatar generation · audio-to-video generation · full-duplex dialogue · causal video generation

## 一句话总结

Joi 1 是一个实时音视频交互数字人系统：它将双向 text-and-audio-to-video（TA2V）视频生成器改造为分块因果流式模型 Joi-Avatar-1.0（用 Rolling Prompt Anchoring 处理指令切换下的时序跟随、用 Audio Lookahead Attention 处理语音起始的口型同步，并经三阶段蒸馏、剪枝、W4A8 量化与一步语义超分后在单张 RTX 4090 上可部署、单张 H800 上 720p 达 35.13 FPS），再与负责全双工听说切换和说话/动作协调的对话模型 Joi-interaction 组合，实现可响应、可控、可长时间运行的实时数字人交互。

## 摘要

> 2026
> Interactive avatars must generate video continuously while accepting speech and action instructions
> during an ongoing session. Joi 1 is a real-time audiovisual interaction system built around Joi-Avatar-Dec 1.0 and Joi-interaction. Joi-Avatar-1.0 converts a bidirectional video generator into a causal streaming
> model that responds to newly arrived instructions. It combines Rolling Prompt Anchoring (RPA) for
> improved temporal instruction following with Audio Lookahead Attention (ALA) for speech synchro-21
> nization. Its optimized distillation, super-resolution, and quantization pipeline supports single-GPU
> deployment on an RTX 4090 and reaches 35.13 FPS at 720p on one H800. Joi-interaction continu-
> ously listens, manages full-duplex turn-taking, and coordinates spoken responses with visual actions
> as a conversation unfolds. Together, the two components enable responsive, controllable, and long-
> running avatar interaction under practical latency and compute constraints.[cs.CV]
> LIVE Prompt-Driven Avatar Streaming Quality × Compute
> 0s 20s 40s 60s Avatar Performance
> Joi-Avatar-1.0

Q1: 这篇论文试图解决什么问题？

这篇论文针对的是“交互式数字人”在实时会话中同时做三件事的工程与建模难题：持续不断地输出视频帧、随时接收并执行新的动作指令、以及在全双工（full-duplex）语境下边听边说。它的核心问题是：一个原本为离线、双向（bidirectional）生成设计的 text-and-audio-to-video（TA2V）视频生成器，如何被改造成逐块（chunkwise）因果自回归、能在会话中途响应新指令、且能在单卡预算内达到 720p 实时吞吐的流式模型；同时，一个对话系统如何在这种流式视频之上完成 turn-taking、重叠语音处理与“语言回复—视觉动作”的时间轴协调。

具体拆解：
1）控制信号解耦问题。论文明确区分两类控制：语音轨决定“何时开口、口型与时序”，文本/动作 prompt 决定“做什么动作、怎么互动”。它把现有范式分为 T2VA 与 TA2V：T2VA（以 MiniMax H3 为代表）从文本联合生成语音与视频，问题是语音不能由外部 TTS 独立接管、难以和对话系统解耦；StreamChar 进一步指出分块流式生成语音会偏离原始脚本、漏音节或漏词。TA2V 用外部音频确定发音时间、用文本指定动作，天然支持独立控制，论文因此选择 TA2V 路线。论文的推论是：开放、可替换 TTS 的交互系统更合适采用 TA2V，而非联合生成语音。
2）从双向到因果的因果化问题。双向生成器可见整段未来，改成因果后只可见过去和当前块，随之产生三类问题：训练与推理不一致带来的长时漂移（exposure bias）；指令切换时“动作进行到哪儿了”的进度信息丢失，导致时序指令跟随变差；语音起始（speech onset）处因果模型看不到未来音频，口型不同步或静默期误动。这三类问题分别对应本文 KV cache 对齐、RPA、ALA 三个设计。
3）长时运行与长静默问题。片段中出现 14.38 s（24 fps）的完全静默段（4.5–14.3 s），说明系统必须能在长时无语音时保持嘴唇自然闭合、不产生伪动作，否则在讲课、直播等真实场景中立刻暴露。
4）部署与算力约束。系统需要在单张 RTX 4090 上可部署，并在单张 H800 上以 720p 达到实时（论文报 35.13 FPS）。这意味着必须把去噪步数压到 3 步/块级别，并叠加剪枝、W4A8 量化与一步超分；这些并非“锦上添花”，而是让模型能在消费级/单卡上达到实时吞吐的前提条件。
5）对话侧问题。Joi-interaction 要持续监听并在说话时继续接收用户输入（全双工），需要管理 turn-taking、处理与已有语音段重叠的新语音段（片段显示当新段与进行中的段重叠时，会显式忽略早于重叠开始的进行中段，若无新段开始则标为 C_UNKNOWN），还需要把“说什么”（LLM 生成的回复）与“做什么动作”（动作时间轴）对齐到同一时间线（pipeline 中 Stage 8 做行为专属时间轴，可选插入 behavior 通道如 //midbc//，并把后续时间戳按插入静默时长平移）。
6）数据侧问题。直播/互动数据存在长尾动作塌缩（long-tail action collapse），论文为此建立了 83 个规范动作、9 个大类的动作库与相应筛选流水线；筛选会剔除道具无故出现或消失、动作未完成的片段，并用受 CAMBI 启发的多尺度分析过滤 banding 伪影，再由审核员抽查。这说明作者把数据质量当作“长时可控性”的一部分来解题。
7）评测体系缺口（推测/待回原文确认）。片段中看不到面向“长时流式 + 交互”的公开 benchmark，也不见口型同步类指标（如 sync 分数）与主观 MOS 的完整报告，这使得论文的“响应性、可控性”主张目前缺少可横向比较的数值支撑，这是该问题设定下普遍存在的评价困难，论文是否自建评测协议需要回原文核对。

Q2: 有哪些相关研究？

提供的检索片段中 Related Work 章节几乎为空，以下主要依据 Introduction 的引用链与 Conclusion 中的方法名重建，标注了推断成分，需回原文核对：
1）T2VA（text-to-audio-video）联合生成：MiniMax H3 [2] 从文本联合生成语音与视频。论文将其作为对照范式，指出其语音与视频绑定，不利于接入外部 TTS 与对话系统。
2）流式生成：StreamChar [3] 将任务扩展到流式设定，并指出分块生成的语音会偏离原始脚本（漏音节/漏词）。这是本文选择 TA2V 而非 T2VA 作为流式底座的关键论据。
3）TA2V（text-and-audio-to-video）：语音决定发音时序，文本指定动作。AptAvatar [4] 用动作 prompt 控制手势与交互；Vidu S3-Avatar [5] 把对话模型产出的段级（segment-level）动作 prompt 与语音一起送入视频生成器。本文的差异点在于“流式/因果化 + 在线响应新指令 + 实时吞吐”。
4）全双工对话与流式语音合成（Introduction 引用 [1]）：支撑“系统在输出回复的同时仍持续接收输入”的任务设定；LLM + TTS 播放缓冲的异步流水线是这一路线的常用工程形态。
5）蒸馏与少步生成：Conclusion 明确提到 Clean-Audio DMD，说明工作建立在 DMD（Distribution Matching Distillation）类少步蒸馏上，并针对音频条件做了改造；这一步把 4 步因果 student 压到每块 3 步去噪。
6）因果/自回归视频生成的 KV cache 与位置编码技巧：片段显示本文采用“3-segment KV cache + prefix RoPE rollback anchoring”，并在训练 rollout 与在线推理中复用同一布局。这说明它继承自把双向视频扩散改自回归/流式的一类工作（合理推断）。
7）模型压缩：剪枝、W4A8 量化（weight 4-bit、activation 8-bit），指向 LLM/扩散模型量化部署的通用技术脉络。
8）超分辨率：一步双向语义超分（one-step bidirectional semantic super-resolution），对应“低分辨率因果生成 + 单向/一步超分提清晰度”的常见效率范式。
9）视频质量度量与数据清洗：受 CAMBI [66] 启发的多尺度分析用于过滤 banding 伪影，属于图像/视频质量评价与伪影检测一脉。
10）数据资源与动作体系：83 个规范动作、9 个大类的动作库面向直播/互动场景，属于动作可控数字人与动作标注体系的工作（与文本到动作、gesture generation 相关，但片段未给出具体引用，需回原文核对其对比对象）。

Q3: 论文如何解决这个问题？

系统由两条主线构成，视频侧解决“因果流式 + 时序可控 + 口型同步 + 实时吞吐”，对话侧解决“全双工监听/说话 + 语音与动作的联合编排”。

一、Joi-Avatar-1.0：把双向 TA2V 生成器改造成分块因果流式模型
1）分块自回归生成与 3 段 KV cache。每个视频块生成时，模型读取上一批帧的姿态，并在共享时间轴上定位“当前活跃的指令”和“即将到来的语音”。论文采用“训练–推理对齐的 3-segment KV cache 布局 + prefix RoPE rollback anchoring”，训练 rollout 与在线流式推理使用同一 cache 布局（片段出现 Segment 0 = Condition Prefix，后续段被截断，需回原文补全）。设计意图是把训练时看到的缓存结构与推理时保持一致，抑制长时推理中的 KV/RoPE 位置漂移（合理推断）。
2）Rolling Prompt Anchoring（RPA）。针对“指令随时被替换、上一个动作可能未完成”的场景，RPA 把动作 prompt 锚定到共享时间轴上，并显式编码“距当前指令开始已过去多久”这类进度信息，使模型在指令切换时能延续或重置动作进度，从而改善时序指令跟随。论文把 RPA 描述为解决“跨指令切换的动作进度跟踪”，与只在段级注入 prompt 的 Vidu S3-Avatar 形成对照（合理推断）。
3）Audio Lookahead Attention（ALA）。因果模型在语音起始处只能看到当前块音频，容易在起音时口型滞后或在静默段误动。ALA 让注意力可以访问“即将到来的语音”若干块：由于 LLM 生成回复、TTS 流式写入播放缓冲，且 TTS 通常跑在视频生成之前，所以缓冲里已有未来音频可供查询。片段给出的实例是 2 个 lookahead chunk：在 4.5–14.3 s 的完全静默段，2-chunk lookahead 时嘴唇保持自然闭合，而在 2.0–4.5 s 有语音段，两种设置的嘴唇都能自然开合，二者在约 9.8 s 静默段才出现分歧。这是一种“用系统级异步提前量换取因果模型可见未来”的权衡。
4）三阶段训练。Conclusion 给出的路径：先蒸馏出一个 4 步的因果 student；再用 Clean-Audio DMD 把每视频块的去噪步数降到 3 步，并让训练目标与长时流式推理对齐；最后在推理链路上叠加剪枝、W4A8 量化与一步双向语义超分，进一步压缩部署成本。三阶段的顺序本身表明作者把“步数—长时一致性—分辨率和量化”当成逐层收紧的约束。
5）部署规格。单张 RTX 4090 可部署，单张 H800 上 720p 端到端吞吐 35.13 FPS。

二、Joi-interaction：全双工对话与行为编排
1）持续监听 + turn-taking。片段显示其输出空间是“三支”的：ASR 分支输出当前语音段的转写加类别标签（ASR + class）；Control 分支仅输出类别标签，不带 ASR 转写（class only）；并配合双模式监督。这说明模型不是纯 ASR，而是把“听到什么”和“该不该打断/该做什么”编码在同一输出里（合理推断）。
2）重叠语音处理规则。当新语音段与进行中的段重叠时，系统显式忽略“开始于重叠之前”的进行中段；“若无新段开始则标为 C_UNKNOWN”，从而在标注层面对不确定性做出显式表达，而不强行编造转写。
3）对话与音频流水线。LLM（使用“You are a dialogue writer…输出单个 JSON 对象、事件列表”这类 system prompt）生成回复事件，TTS 将合成语音流式写入播放缓冲，二者与视频生成异步运行；TTS 通常提前于视频，从而为 ALA 提供未来音频。
4）行为时间轴与时间戳管理。pipeline 的 Stage 8 负责“行为专属时间轴”；在通用对话流水线中可选地在对齐之后插入行为（如 //midbc// 类通道），并把后续时间戳整体按插入静默的时长平移。这一机制解决“动作/静默插入后原有语音时间轴错位”的问题。

三、数据与动作体系
建立 83 个规范动作、9 个大类的动作库以缓解长尾动作塌缩；构建筛选流水线，剔除道具无故出现或消失、动作未完成的片段，用 CAMBI 启发的多尺度分析过滤 banding 伪影，并辅以审核员抽查；Table 1 按来源汇总保留片段。

Q4: 论文做了哪些实验？

证据缺口说明：本次检索到的片段中 Method 与 Experiments 章节基本为空，results 字段下的命中片段实际上来自 Introduction 与附录，因此下列实验清单区分“片段直接支持”与“需回原文核对”两类。

A. 片段直接支持的实验与测量
1）静默段口型对照实验（定性/案例级）。案例设定为 24 fps、共 14.38 s 的片段，其中 2.0–4.5 s 有语音，4.5–14.3 s 完全静默；对比不同 lookahead chunk 数（片段明确提到“2 lookahead chunks”条件下嘴唇保持自然闭合）。这是对 ALA 的直接功能验证。
2）吞吐与部署测量。单张 H800 上 720p 端到端 35.13 FPS；单张 RTX 4090 可部署（片段未给出 4090 上的具体 FPS，需回原文补全）。
3）去噪步数报告。三阶段训练把每视频块去噪从 4 步（因果 student）压到 3 步（Clean-Audio DMD）。
4）数据统计。Table 1 按来源汇总经过质量筛选后保留的片段数量；筛选规则包括道具异常、动作未完成、banding 伪影（CAMBI 启发的多尺度分析）与人工抽查。
5）Joi-interaction 的输出分支与标注协议实验（属方法/数据侧）：三支输出空间（ASR+class、class only 等）与双模式监督；重叠语音的 C_UNKNOWN 标注协议。

B. 极可能执行但片段未提供、需回原文核对的实验（合理推断）
6）RPA 消融：有无 RPA、是否编码“距指令开始时间”、指令切换频率变化下的时序跟随指标。
7）ALA 消融：lookahead chunk 数（0/1/2/更多）对口型同步、静默期误动与延迟的影响。
8）KV cache/RoPE 对齐消融：训练 rollout 与在线推理布局不一致时的长时漂移。
9）蒸馏对比：Clean-Audio DMD vs 标准 DMD/少步蒸馏基线的画面质量与时长一致性。
10）压缩对比：剪枝、W4A8 量化、一步超分逐项开关对画质（含带宽/伪影指标）与 FPS 的影响。
11）与 TA2V 基线（AptAvatar、Vidu S3-Avatar）以及 T2VA 路线（MiniMax H3 类）的对比。
12）Joi-interaction 评测：ASR 准确率、类别分支的精确率/召回、turn-taking 延迟、重叠场景的错误率。

C. 片段中未见、属于明确缺口的实验类型
13）标准口型同步指标（如 sync 分数类指标）、视频质量指标（FVD 类）、主观 MOS 或用户研究，在提供片段中均未出现；若原文也未报告，则“响应性/可控性/同步性”的主张缺少可横向比较的数值支撑，这一点需要在阅读原文时重点确认。

Q5: 发现了什么实验现象？

1）静默段是因果口型模型的“显影剂”。在同一段 24 fps、14.38 s 的视频里，2.0–4.5 s 有语音时，两种配置的嘴唇都能自然开合；真正的差异出现在约 9.8 s 的静默区间（4.5–14.3 s）。这说明在稀疏语音场景下，模型“不做什么”比“做什么”更难，也解释了为什么用 lookahead 而不是单纯加大音频条件权重来解决（合理推断）。启用 2 个 lookahead chunk 后嘴唇保持自然闭合，属于反直觉程度不高的正结果，但它把“未来的静默”变成了模型可见信息，代价是引入额外缓冲延迟。
2）TTS 提前量是系统级先决条件。片段明确 TTS 与视频生成异步且“通常跑在前面”，ALA 才能读到缓冲中的未来音频。这意味着 ALA 的有效性不只取决于模型，还取决于对话流水线的领先时间；如果 TTS 落后或回复生成慢，ALA 的收益会退化，这是隐含假设，需要回原文确认其延迟测量方式。
3）训练–推理缓存布局不一致被当作一个首先要避免的失败模式。片段专门强调“train–inference aligned 3-segment KV cache 与 prefix RoPE rollback anchoring，训练 rollout 与在线推理用同一布局”，说明作者观察到过 KV/RoPE 错配导致的长时漂移，并用工程方式对齐消除它，而非只在推理侧打补丁（合理推断）。
4）长尾动作塌缩是数据侧的核心现象。83 类动作库的存在以及“为消除直播与交互数字人中的 long-tail action collapse”的表述，暗示在不平衡的真实数据上，稀有动作会学不动甚至消失。
5）数据清洗揭示了真实失败案例类型：道具无故出现/消失、动作未完成、banding 伪影。这三类现象分别对应时序一致性问题、动作完整性问题与压缩/生成伪影问题，说明“长时可看性”的瓶颈很大程度上在数据而非模型结构。
6）全双工标注选择“保守忽略”。重叠语音中忽略开始于重叠前的进行中段，并在无新段开始时给 C_UNKNOWN，这个设计把不确定性显式暴露给下游，而不是强行输出转写。代价是 control 分支的类别标签空间需要容纳“未知”，评价时若把 C_UNKNOWN 当错误会低估系统（合理推断）。
7）指标之间的张力：lookahead 长度影响同步与静默期自然度，但增加系统延迟；去噪步数从 4 降到 3、加上 W4A8 量化与一步超分提高吞吐，但压缩与量化可能带来细节/伪影代价。片段未给出这些权衡的定量曲线，属于证据缺口。
8）负结果/失败案例：提供的片段未见显式负结果报告（例如某消融变差多少），这类信息需回原文核对；若原文确实缺少负结果，会是该论文在可信度上的一个弱点。

Q6: 有什么可以进一步探索的点？

1）自适应 lookahead。固定 2 个 lookahead chunk 是把延迟与同步做静态折中；可探索按语音活动（VAD）/静默可预测性动态调整 lookahead 长度，在沉默期多取前瞻、在连续语流时少取前瞻，以压低端到端延迟。
2）长时会话的一致性与身份保持。论文只在 38 s 量级？——提供片段未见明确时长上限（需回原文确认）内做展示，长时会话中的姿态漂移、服装/背景跳变、说话人一致性都是可深入的方向，包括对应的评测协议与指标。
3）更激进的少步蒸馏。从 3 步继续压到 1–2 步；探索把 Clean-Audio DMD 与因果 rollout、长时轨迹对齐更紧耦合，避免少步化在长时推理上的误差累积。
4）语音与动作的联合规划。目前 LLM 生成回复与动作时间轴在流水线中分阶段协调（Stage 8 行为归属时间轴、插入行为后平移时间戳）；可以让 dialogue LLM 在同一次规划里联合输出“说什么 + 何时做什么动作 + 何时插入 backchannel/静默”，把两套时间轴合并。
5）从 TA2V 走向可切换范式。在保留 TA2V 外部音频控制的同时，支持模型自生成语音（T2VA 模式）并可在运行时切换，以覆盖无外部 TTS 的场景；这也能直接与 StreamChar 的分块语音脚本漂移问题做对比。
6）全双工交互的细粒度行为。backchannel（点头、嗯声）、凝视/表情反馈、打断策略（barge-in）在片段中只以行为通道与时间戳平移的形式出现，可进一步研究其自动触发策略与评估方法。
7）多用户与群体场景。当前设定是“单一用户—单一数字人”；课堂、会议等场景需要处理多人重叠、注意力分配与视觉动作的对象指向。
8）数据与动作体系扩张。83 类动作的覆盖扩展、长尾动作的合成/增广、自动化质检（把 CAMBI 类信号从 banding 扩展到更一般的时序一致性检测），以及跨语言/跨文化的 viseme 与手势覆盖。
9）评测体系建设。面向流式交互数字人的公开 benchmark 是明显空白：需要能同时测口型同步、时序指令跟随、长时稳定性、交互响应延迟与全双工正确率的协议（论文是否已给出自建评测需回原文确认）。
10）安全与合规边界。直播/教学场景的实时数字人涉及身份滥用、无标识合成内容与 deepfake 风险，水印、审计日志与人格授权机制是可探索的工程—治理方向（推测：论文是否讨论需回原文确认）。
11）与 agent 结合。Joi-interaction 本身就是“感知—决策—输出”的闭环控制层，可以接入外部工具与检索，使数字人的动作与语音由更上层的任务规划驱动；这是与 agent 方向最直接的连接点。

Q7: 总结一下论文的主要内容

Joi 1 是一篇系统型论文，目标是做出“能在真实会话里边说边听、边被指令控制、边持续生成视频”的实时数字人。作者的论证主线分三段：先是问题设定上的范式选择，再是视频生成侧的因果流式化与压缩，最后是对话侧的交互编排。

第一段（范式选择）：Introduction 指出，进入在线辅导、直播这类实时会话后，数字人必须在持续生成视频的同时接受新的语音与动作指令；在全双工对话中，用户可以在解释尚未结束时就追问，而系统需要一边接收输入一边输出响应。论文区分两类控制信号：语音轨决定发音时序与口型，文本/动作 prompt 决定手势与行为。它把 T2VA（以 MiniMax H3 为代表，从文本联合生成语音与视频）与 TA2V（外部语音定口型、文本定动作）对立起来：T2VA 的语音与视频耦合，难以与外部 TTS/对话系统解耦；StreamChar 又指出分块流式生成语音会偏离脚本、漏音节漏词。相反，TA2V 天然支持对给定音轨与动作 prompt 的独立控制，Vidu S3-Avatar 已用段级动作 prompt + 对话模型语音这一形态工作。因此本文选择 TA2V 作为底座，构建一个“在语音持续播放的同时还能响应新动作指令”的流式模型 Joi-Avatar-1.0。

第二段（视频侧方法）：Joi-Avatar-1.0 把一个双向视频生成器改成分块自回归的因果流式模型。它按块读取上一批帧的姿态，并在共享时间轴上定位当前活跃指令与即将到来的语音。为抑制长时推理中的缓存/位置漂移，训练 rollout 与在线推理共用同一套 3 段 KV cache 布局，并配合 prefix RoPE rollback anchoring。为解决“指令被中途替换、上一动作未做完”的时序跟随问题，提出 Rolling Prompt Anchoring（RPA），把动作 prompt 锚定到时间轴并编码指令进度。为解决因果模型在语音起始处看不到未来音频的问题，提出 Audio Lookahead Attention（ALA），利用 LLM 与 TTS 先行写入播放缓冲的语音做前瞻注意力；片段给出的实例是 2 个 lookahead chunk 可以让模型在 4.5–14.3 s 的长静默段保持嘴唇自然闭合。训练上采用三阶段流程：先蒸馏出 4 步因果 student，再用 Clean-Audio DMD 压到每块 3 步去噪并把训练目标与长时流式推理对齐；部署上再叠加模型剪枝、W4A8 量化与一步双向语义超分。结果是单卡 RTX 4090 可部署，单张 H800 上 720p 端到端 35.13 FPS。数据侧，为消除直播场景下的长尾动作塌缩，构建 83 个规范动作、9 个大类的动作库，并做多道筛选（剔除道具异常、动作未完成片段，用受 CAMBI 启发的多尺度分析过滤 banding，再人工抽查）。

第三段（对话侧）：Joi-interaction 持续监听、管理全双工 turn-taking，并把语音回复与视觉动作协调到同一时间线上。它采用分支出力空间（输出 ASR 转写 + 类别标签的 ASR 分支、只输出类别标签的 Control 分支等）与双模式监督；在重叠语音场景下，会显式忽略开始于重叠之前的进行中语音段，若无新段开始则标为 C_UNKNOWN。流水线上，LLM 以固定 system prompt 生成结构化的对话事件 JSON，TTS 把合成语音流式送入播放缓冲，两者与视频生成异步；TTS 通常领先，这也正是 ALA 能读到未来音频的前提。pipeline 的 Stage 8 负责行为专属时间轴，通用对话流水线中可选地插入行为通道（如 //midbc//）并据此平移后续时间戳。

实验与结论：片段明确支持的量化结果是 H800 单卡 720p 的 35.13 FPS 与 RTX 4090 单卡可部署；定性证据是长静默段的口型闭合对照（2 lookahead chunks）；数据侧证据是动作库与筛选统计。结论段总结两大组件与三阶段训练 + 压缩流水线的组合，强调在实用延迟与算力约束下实现响应式、可控、长时运行的交互。需要注意的证据缺口是：本次检索到的片段未包含完整 Method 与 Experiments，RPA/ALA/蒸馏/量化的消融、与 TA2V 和 T2VA 基线的对比、口型同步类指标、主观评测与长时会话时长上限均无法从片段确认，需要回原文核对；若原文缺少这些，则“响应性、可控性”的主张在可横向比较性上会偏弱。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与用户画像中的 generation 方向（权重 0.10）直接重合：论文提供了一条把双向视频扩散改成分块因果流式生成的完整工程范式（KV cache 对齐、RoPE 锚定、少步蒸馏、量化、超分），对任何“少步 + 流式视频生成”的工作都可作为设计对照。

## 基本信息

- 作者：Zhengjia Li, Mingjun Zhao, Xiaopeng Sun, Siqi Chen, Jie Yang, Haolan Chen, Yanyifan Wang, Zhehao Fan, Jia He, Xiangheng He, Junjie Zhang, Wenbin Liu, Jinbo Huang, Peng Cao, Jian Tang, Jiang Bian, Zang Li, Yu Xu
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CV
- 日期：2026-12-21
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.35768v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了 PDF 语义检索证据（132 个 chunk 的命中片段，覆盖 background/method/results/limitations/relevance 五个槽位），并据此重建了系统架构、训练流水线与部署指标；heuristic_draft 中的多个字段（如 core_method、key_results、limitations）与论文语义明显错位（引用了口型案例和 system prompt），已按规则改用检索证据重写，对证据缺口之处（Method/Experiments 章节空缺、缺口型同步与质量指标）已在对应字段中标注需回原文核对。
