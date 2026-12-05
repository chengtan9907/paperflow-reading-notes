---
user_id: "cheng tan"
paper_id: 23523
arxiv_id: "2611.41405v1"
title: "StreamDR: Benchmarking Deep Research on Streaming Video"
publish_date: "2026-11-30"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Nov 2026/2611.41405v1.pdf"
pdf_url: "https://arxiv.org/pdf/2611.41405v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Nov 2026.md"
saved_at: "2026-12-05T03:15:16"
---
# StreamDR: Benchmarking Deep Research on Streaming Video

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：streaming deep research · streaming video · multimodal benchmark · agentic search

## 一句话总结

论文提出 StreamDR——一个面向流式视频深度研究的基准，用 522 段视频和 1,029 个触发点把问题按证据与请求的时间关系分为回溯定位、前向触发、跨时跟踪和不可回答四类，并给出 StreamDR-Live 流式研究架构，在正确性与触发/研究时延上评测八个 turn-based MLLM 与流式视频模型。

## 摘要

> Multimodal deep research has progressed from images to offline videos, with the complete visual input before a question is asked. Instead, a deployed assistant typically sees a stream. The moment of asking then decides what evidence is available and when to answer. Existing streaming benchmarks take answers from the video itself or define search in a naive setting, leaving deep research on streaming videos underexplored. To this end, we propose StreamDR, to our knowledge the first benchmark designed for streaming deep research, requiring both the stream and external knowledge across 522 videos, 1,029 trigger points. We define four scenarios by the timing between the evidence and request: (1) Backward Grounding: locate past entities, actions, or easily overlooked regions in time and / or space, then answer with searched knowledge; (2) Forward Triggering: give a knowledge-grounded response, once or continually, whenever future targets meet a standing instruction; (3) Cross-Time Tracking: research an in-view target once later clues are enough, or new targets given the stream history; (4) Unanswerable: report that the clues are insufficient to answer even with deep research. We also propose StreamDR-Live, an architecture where a model keeps watching the stream while conducting research. We evaluate eight turn-based MLLMs and streaming video models, scoring both the correctness and timing of every expected response.

Q1: 这篇论文试图解决什么问题？

一、核心问题不是“视频问答”，而是“在时间不确定的流上做研究”。离线多模态深度研究默认模型在提问时已拥有完整图像或视频，可以从容检索、比对和多跳推理；部署中的助手却只看到截至当前时刻的流。提问发生在什么时候，直接决定哪些证据已经出现、哪些还没出现、模型是否应该等待、以及什么时候给出答案。论文把这一矛盾概括为：研究能力与流式可见性耦合，答案正确不等于响应时机正确。

二、现有基准留下三个缺口。第一，流式视频基准多把答案来源限制在视频内部，模型只需做视频内的定位、识别或计数，不需要外部知识检索与多跳验证；这与 deep research 的“视频证据+外部知识”不同。第二，已有工作即使引入搜索，也常把搜索定义成一次性、朴素查询，缺少“研究什么、何时研究、研究多久、何时停止”的决策链。第三，离线视频深度研究假设完整视频在提问前可见，无法评价模型在证据尚未出现时是否会等待、在证据不足时是否会弃答。论文据此提出 StreamDR，用 522 段视频、1,029 个触发点把流式深度研究拆成四类时间关系。

三、四类任务对应四种决策失败模式。Backward Grounding 要求回看过去实体、动作或小区域，再做外部检索；失败模式是漏看、定位错、检索错。Forward Triggering 要求对未来目标执行 standing instruction，一次或持续触发；失败模式是早触发、晚触发、漏触发、重复触发。Cross-Time Tracking 要求随流中后续线索研究当前目标或新目标；失败模式是过早承诺、不会修正、丢失目标。Unanswerable 要求报告线索不足；失败模式是幻觉作答或误报。四类任务共同把“何时研究”与“研究什么”变成一等公民。

四、评价难点在于正确性、时机与弃答的联合。论文的评分片段显示 Acc 由“响应时间落在真值附近 D 内”与“Judge 判定答案正确”共同决定；此外报告 DR、trigger latency、research latency、false alarms。这样的设计比单一 QA accuracy 更接近部署，但也引入 D 的选取、Judge 偏差、重复响应计分等新问题。

五、隐含假设与可能误导。其一，流被离散成帧，最近 50 秒按 2 fps 送入，历史由固定摘要器压缩；这假设关键证据可在该管线中被保留。其二，外部工具与搜索可用且延迟可接受；真实部署中工具成本可能主导。其三，触发时间有可标注的真值；连续流中的“正确时刻”可能本身有模糊性。其四，heuristic_draft 中的断句容易把 StreamDR-Live 说成单一模型；从检索片段看它更像 Observer+Memory+Research agent 的架构或评测 harness（合理推断），具体是否训练需核对。其五，“首个流式深度研究基准”的声明需要完整 Related Work 核对，不能用摘要替代。尽管有这些边界，论文把问题从静态 QA 推向“时间敏感的研究策略”，这是有价值的重构。

Q2: 有哪些相关研究？

一、多模态深度研究。论文的出发点是把 deep research 从图像或离线视频扩展到流式视频。相关研究通常让 agent 对视觉输入进行多跳检索、工具调用、证据整合和长答案生成；离线设定可在提问前获得完整视频，因此研究策略主要是“如何找”而不是“何时找”。StreamDR 的差异在于把可见性截断在当前时刻，并要求模型同时决定研究目标、研究时机与回答时机。

二、视频问答与时空定位。传统 VideoQA、moment retrieval、temporal grounding、spatial grounding 关注从视频内部找答案，评价多是答案准确率或 IoU。StreamDR 的 Backward Grounding 借用了“回看定位”的能力，但额外要求把定位到的实体、动作或区域作为查询去外部检索，因此不是单纯视频问答。

三、流式视频理解与在线基准。现有 streaming video benchmarks 关注在线视频中的事件检测、主动响应、流式问答或记忆压缩；论文批评它们“答案来自视频本身”或“搜索设定朴素”，缺少视频加外部知识的深度研究。StreamDR 通过四类时间关系把 online perception 与 agentic search 接起来。这里的具体对比清单需回 Related Work 核对，当前片段只能支持大致分类。

四、Deep research benchmarks。文本或网页 deep research 基准强调多步搜索、引用、长答案和事实性；多模态版本把图像或视频作为证据。StreamDR 的贡献是把“流”作为一等输入，并引入 trigger time、research latency、false alarm 等时间指标。它与纯文本 deep research 的差别是证据出现顺序不可预知，模型不能先把所有材料收齐再规划。

五、Agent 架构与记忆。StreamDR-Live 的 Observer 与 Research agent 分工、分层记忆（最近帧、近期 chunk、中期与长期摘要）、按需委派、工具调用（搜索、反查、裁剪）与通用 tool-use agent、proactive assistant、streaming memory 研究相邻。其特点是把“研究”做成可异步委派的子过程，主模型继续看流；这与一次性 ReAct 式循环不同。

六、评价与主动性。trigger latency、false alarm、unanswerable 等指标与 proactive dialogue、anomaly detection、event triggering 的评价传统相近。StreamDR 把这些指标放进深度研究场景，形成“正确性、时机与成本”的联合评价。总体看，论文的相关工作横跨多模态研究、视频理解、流式基准和 agent 系统；当前证据不足以列出完整文献名单，阅读时应以原文 Related Work 为准。

Q3: 论文如何解决这个问题？

一、任务形式化。给定截至时刻 t 的视频流 S_{≤t}、用户请求 q（可在证据之前或之后出现，也可是一条持续指令），模型需要在某个流时间 τ 输出答案 a，或者报告不可回答。每个目标 g 带有真值触发时间 τ(rg)、证据区间、所需外部知识、参考答案和 unanswerable 标签。评分同时检查 |τ_a(rg)-τ(rg)|≤D 与 Judge(rg,A(g))=1，因此“答对但太晚或太早”不算完全正确。四类任务由证据与请求的时间关系定义：Backward 的证据在请求前，Forward 的证据在请求后，Cross-Time 的证据跨请求前后累积，Unanswerable 则没有足够证据。

二、基准构建。论文报告 522 段视频、1,029 个触发点。从片段可见，数据包含真实场景视频（例如飞机起飞、时装秀开场），查询涉及实体识别、属性检索、事件年份、空间小区域等；每个触发点需要标注“何时算触发”“答案是什么”“需要搜索什么”。具体采集来源、视频时长分布、标注者协议、质量控制不在当前片段中，需回原文核对。

三、StreamDR-Live 架构。它不是把完整视频一次性喂给模型，而是让模型在流上持续工作：
1. Observer 每步只看到最新帧，帧上带流时间戳（如 <125.0 seconds>），当前帧即“现在”。这强制模型区分“已发生”与“正在发生”。
2. 分层记忆。最近 50 秒保留 2 fps 的帧；更早内容被压缩成 recent chunk、mid-term、long-term summaries，摘要由固定 Qwen3-VL-4B 完成。记忆对所有被评测模型一致，用于控制变量。
3. Research agent 委派。主模型判断需要研究时，把用户请求、研究任务和最近 50 秒帧交给 research agent；后者看不到主对话，只能看任务与最近帧。更早的证据通过关键帧或记忆访问。这种隔离避免 research agent 被对话历史污染，也迫使主模型明确“要查什么”。
4. 工具。片段出现 reverse image search、select frame、crop、search 等操作，说明架构支持以图搜图、裁剪小区域、外部检索。Backward Grounding 中的“易忽略区域”尤其依赖 crop 或反查。
5. 异步。主模型在 research agent 工作时继续看流；研究结果返回后，主模型决定是否回答、继续等或再次委派。Forward Triggering 需要这种持续监控；Cross-Time Tracking 需要在新线索到来时重新研究。

四、与 turn-based 的区别。Turn-based MLLM 通常在提问时获得一段完整视频或帧集合，再一次性回答；StreamDR-Live 把“看”与“查”拆成两个并发过程，模型必须自己决定何时查、查什么、何时停。论文的评测把这种策略差异显式化。需要注意：StreamDR-Live 从片段看更像模型无关的推理架构或评测 harness，而非端到端训练的新模型；其收益可能来自记忆、委派和工具编排，不能直接归因于底座模型能力（合理推断，需核对原文）。

Q4: 论文做了哪些实验？

一、评测对象。论文报告对八个 turn-based MLLM 与流式视频模型进行评测；片段中明确出现的包括作为 StreamDR-Live 底座的 Qwen3.8-Omni-Flash，以及作为固定记忆摘要器的 Qwen3-VL-4B（后者不是主评测模型）。完整八模型名单、参数规模、是否开源、是否用相同工具权限，当前片段未完整给出，需回原文核对。

二、数据与任务。实验覆盖 522 段视频、1,029 个触发点，按 Backward Grounding、Forward Triggering、Cross-Time Tracking、Unanswerable 四类分层报告。每个触发点有真值触发时间与参考答案；评分要求响应落在 D 容忍窗内且答案被 Judge 判对。片段中的 Acc 公式显示，先对每个目标算“时间正确乘答案正确”，再在目标与视频层面平均。

三、指标。论文报告 Deep Research Rate（DR）、trigger latency、research latency、false alarms（FA），以及答案正确率或综合准确率。DR 的具体定义在片段中未展开，按字面推测是满足深度研究要求（可能需要外部检索或多跳证据）的比例；需核对。Trigger latency 衡量模型在目标出现后多久触发；research latency 衡量研究耗时；FA 衡量不该触发或不该回答时的误报。三者与 accuracy 形成张力。

四、实验条件与消融。片段显示作者设置了 60s 延迟限制，比较 StreamDR-Live 与其他模型；还报告了 without tools 的去工具条件。固定记忆由 Qwen3-VL-4B 构建，对所有模型一致，说明作者试图把记忆差异控制住，让比较集中在策略或模型能力上。是否还有记忆消融、帧率消融、D 敏感性分析、每类任务的细分表，片段不足以确认。

五、比较组。至少包括 turn-based MLLM 与 streaming video models 两类；前者在提问时可利用完整历史片段（合理推断），后者按流处理。这个比较是论文最关键的实验设计，也是最需要公平性核对的地方：如果输入协议不同，准确率差距不能直接解释为流式研究能力差距。片段还提到“在可回答目标上，turn-based MLLMs 达到 58.3%–93.1%，流式视频模型最高约 25.0%”，这组数字应结合输入协议阅读。

六、可复现性。外部搜索或反查工具、Judge 模型、D 的取值、视频采样与摘要器版本都会影响结果；当前片段未给出这些细节。阅读时应优先找附录中的工具列表、prompt、标注协议和 compute 预算。

Q5: 发现了什么实验现象？

一、最大的现象是“离线式强、流式式弱”的断崖。片段显示，在可回答目标上 turn-based MLLM 的准确率可达 58.3%–93.1%，而流式视频模型最高约 25.0%。这不只是感知精度问题：流式模型要在不完整历史上决定何时研究、研究什么，任何一步错都会导致答案错或时机错。反过来说，turn-based 模型的高分可能部分来自提问时能回看完整历史片段；若如此，这个对比混合了“输入完整性”与“流式决策”两个变量，不能简单说成 turn-based 模型更适合流式研究。这是读 Table 4 时必须先确认的协议问题。

二、正确性与时机解耦。评分要求响应落在真值附近 D 内；模型可能答对内容但触发太晚，或触发很早却答错。Trigger latency 与 research latency 的加入，让“先研究再回答”的代价显性化：研究越久，答案可能越准，但越容易错过触发窗口。60s 限制下的比较正是在刻画这种 Pareto 张力。

三、不可回答目标是主要失败源。论文专门设置 Unanswerable，并要求模型报告线索不足；片段中的 FA 指标说明作者关注“不该答却答”的误报。合理推断：流式模型在持续输入下更容易被无关帧诱导，产生幻觉答案；turn-based 模型也可能因为“必须回答”的惯性而误报。Unanswerable 的分数低不一定是感知差，可能是校准或弃答策略差。

四、工具与架构的增益。片段显示，在 60s 限制下 StreamDR-Live 搭配 Qwen3.8-Omni-Flash 优于其他模型；并出现 without tools 的条件，提示作者做了去工具消融。可能的解释是：分层记忆保留了近期细节，research agent 的隔离让查询更聚焦，反查或裁剪补足了小区域识别；但收益有多少来自工具、多少来自底座模型，片段不足以拆分。若去工具后仍强，说明编排或记忆有独立贡献；若掉很多，说明工具是主因。阅读时应找这张消融表。

五、记忆是双刃剑。最近 50 秒 2 fps 保留细节，更早历史被 Qwen3-VL-4B 压缩成摘要；这能控制上下文长度，但可能丢掉小物体、文字、精确时间戳。Backward Grounding 中“易忽略区域”若在摘要阶段被丢掉，后续再强的搜索也补不回来。因此错误可能发生在记忆瓶颈，而不是研究策略。由于所有模型共享同一记忆，这个瓶颈不会造成模型间不公平，但会限制整个基准的上限。

六、待核对的反直觉信号。片段中出现“某指标从 30.6% 降到 2.9%/3.8%”的断句，但缺少指标名与实验条件，不能安全引用；还出现“正确计分记录几乎都来自 unanswerable 目标”的断句，若按字面理解会暗示可回答目标上的评分异常。这两处都建议回原文表格或附录核对，不宜直接写进结论。总体看，实验揭示的核心不是某个模型分数，而是流式深度研究的失败模式分布：漏触发、晚触发、错研究、幻觉作答、记忆丢失，且这些失败在不同任务类型上表现不同。

Q6: 有什么可以进一步探索的点？

一、任务与数据扩展。把视频流扩展到音频、语音旁白、多摄像头、第一视角、遥感、监控、实验设备等长时流；引入多语言、低资源领域、遮挡、模糊、低帧率、流中断与重连。当前 522 视频、1,029 触发点的规模适合做诊断，但要支持训练和泛化，需要更大规模、更难的长尾和对抗性 unanswerable。还可以把“用户请求”从单句扩展到多轮澄清、动态修改的 standing instruction，以及多个用户并发指令。

二、从架构到策略学习。StreamDR-Live 目前更像手工编排的 harness；下一步可以把“何时委派研究、查什么、何时停止、何时回答或弃答”建模为 POMDP 或最优停止问题，用强化学习或模仿学习训练 when-to-search 策略。奖励应同时包含答案正确性、触发时延、工具成本、误报惩罚；可以用 oracle 研究轨迹做过程监督，减少长程信用分配难度。还可以学习记忆策略：哪些帧值得保留、哪些实体需要持续跟踪、何时把短期记忆固化。

三、异步与系统优化。研究 agent 与 observer 并发后，工具调用延迟成为关键；可以研究 speculative retrieval、缓存、增量索引、提前反查、结果复用。对 Forward Triggering，需要持续监控与去重机制，避免重复触发；对 Cross-Time Tracking，需要增量 belief 更新与目标重识别。真实部署还要处理用户打断、权限、隐私和工具失败。

四、评测与指标。需要研究 D 的敏感性、重复响应计分、LLM judge 与人工 judge 的一致性、答案等价性、引用正确性。建议报告 accuracy-latency-cost 的 Pareto 前沿，而不是单点分数；把 false alarm 的成本显式化，区分“可恢复的晚触发”与“不可恢复的错答”。还应加入校准指标、弃答收益、研究过程的可审计性。动态流会带来数据污染与版本漂移，需要时间切分和隐藏测试集。

五、跨领域连接。流式深度研究与主动对话、事件检测、异常监控、机器人感知、视频监控、直播电商、在线教育、临床监护共享“何时介入”的问题；可以与 streaming ASR、event camera、recommender system 的触发策略互鉴。对 AI for science，若把视频流换成显微成像、实验设备日志或遥感时间序列，四类时间关系可迁移，但需要领域知识与专用工具。理论层面，可用信息价值、序贯假设检验、最优停止来解释“等待更多证据”的收益与成本。最后，benchmark 本身需要从静态数据集走向可交互、可更新的流式评测环境。

Q7: 总结一下论文的主要内容

这篇论文的主线可以概括为：把多模态 deep research 从“离线完整视频”推进到“在线视频流”，并用一个基准和一个参考架构回答三个问题——什么时候值得研究、研究什么、什么时候回答或弃答。

一、研究动机。现有多模态深度研究通常假设提问时已经拥有完整视觉输入：图像可以反复看，离线视频可以预先抽帧、建索引、多轮检索。但真实助手面对的是连续流，提问时刻之前可能只有部分证据，之后才出现关键线索。流式设定把“研究”从静态检索变成时间敏感决策：太早研究，证据不足；太晚研究，错过响应窗口；不研究，可能答错；过度研究，增加延迟和误报。论文指出，现有流式视频基准多把答案来源限制在视频内部，或把搜索定义成朴素的一次性查询，未覆盖“流加外部知识”的深度研究，因此提出 StreamDR。

二、任务定义。StreamDR 用“证据与请求的时间关系”划分四类：
1. Backward Grounding：请求发生在证据之后。模型要回看过去出现过的实体、动作或容易忽略的空间区域，先做时间或空间定位，再用外部搜索补足知识。例如视频里出现一架飞机，提问要求识别机型或注册号；或某个人物出现后，要求查其出道年份。难点是“过去时”的定位与细粒度区域识别。
2. Forward Triggering：请求发生在证据之前，是一条 standing instruction。模型要在未来目标出现时触发，给出一次或持续性的知识 grounded 响应。例如“当开场模特出现时，报告她的名字和出道年份”。难点是早触发、晚触发、漏触发、重复触发。
3. Cross-Time Tracking：证据在请求前后累积。模型先看到一个在视目标，但当时线索不足；随着后续帧提供新线索，再研究该目标，或根据流历史研究新目标。难点是增量信念更新、目标重识别和避免过早承诺。
4. Unanswerable：即使深度研究，线索也不足以回答；模型应报告不可回答。难点是校准与弃答，避免在持续流中产生幻觉答案。

论文报告 522 段视频、1,029 个触发点；每个触发点对应一个需要响应的时间与答案。评分不只看答案对不对，还看响应是否落在真值附近 D 内：Acc 由时间窗指示与 Judge 正确性共同决定。这个设计把“时机”变成一等公民。

三、StreamDR-Live。论文提出一个让模型边看流边研究的架构。从检索片段可见：
- Observer 每步只看最新帧，帧上带流时间戳；当前帧就是“现在”。模型不能假设未来帧可见。
- 分层记忆：最近 50 秒保留 2 fps 的帧；更早内容压缩成 recent chunk、mid-term、long-term summaries，摘要由固定 Qwen3-VL-4B 完成。记忆对所有模型一致，用于控制变量。
- 主模型在需要时把用户请求、研究任务和最近 50 秒帧委派给 research agent；后者看不到主对话，只能基于任务与最近帧工作，更早证据通过关键帧或记忆访问。这种隔离迫使主模型明确“查什么”，也避免研究 agent 被对话历史干扰。
- 工具包括外部搜索、reverse image search、select frame、crop 等；Backward Grounding 的小区域或易忽略对象可以裁剪后反查。
- 研究是异步的：主模型在 research agent 工作时继续看流，结果返回后再决定回答、继续等或再次委派。Forward Triggering 和 Cross-Time Tracking 都依赖这种持续监控。
需要强调：从片段看，StreamDR-Live 更像模型无关的推理架构或评测 harness，而不是端到端训练的新模型；其收益可能来自记忆、委派和工具编排，不能直接归因于底座模型（合理推断，需核对原文）。

四、实验。论文对八个 turn-based MLLM 与流式视频模型评测，报告 Deep Research Rate、trigger latency、research latency、false alarms 和综合准确率。片段显示，在可回答目标上 turn-based MLLM 达到 58.3%–93.1%，而流式视频模型最高约 25.0%；在 60s 限制下，StreamDR-Live 搭配 Qwen3.8-Omni-Flash 优于其他模型，并出现 without tools 的去工具条件。这个结果说明流式深度研究的瓶颈不只是视觉感知，而是“何时研究、研究什么、何时回答”的策略；同时也要警惕输入协议差异——如果 turn-based 模型在提问时能回看完整历史片段，高分不能直接解释为流式能力强。片段中还有若干断句（如 30.6% 到 2.9%/3.8%、正确计分记录几乎都来自 unanswerable）缺少上下文，不能安全引用，需回表核对。

五、贡献与边界。贡献主要有三：一是把 streaming deep research 形式化为四类时间敏感任务，并给出 522 视频、1,029 触发点的基准；二是提出 Observer、Memory、Research agent 的参考架构，展示边看边研究的可行组织方式；三是设计正确性与时机的联合评测，报告 DR、latency、FA，揭示流式模型与 turn-based 模型的差距及失败模式。边界也很明显：固定摘要器与帧率、外部工具版本、D 的选取、Judge 偏差、Unanswerable 标注模糊性都会影响结论；基准规模与域覆盖是否足够、是否公开、是否有训练集，当前片段不足以确认。总体而言，这篇论文的价值更在“问题重构、评测协议、失败模式”而非单点模型分数；它把 deep research 的研究对象从静态证据集推进到时间敏感的流，这对流式助手、具身 agent 和在线监控都是更接近部署的设定。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：对 agent 方向：论文把 deep research 从静态文档或图像推到连续流，核心是 when-to-research、what-to-research、when-to-answer 或 abstain 的策略问题，和 tool-use agent 的决策循环高度同构。

## 基本信息

- 作者：Duowen Chen, Xudong Xie, Teng Yihua, Jihao Wu, Minghui Liao, Dandan Tu, Yan Wang
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CV, cs.AI
- 日期：2026-11-30
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2611.41405v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成主要依据论文摘要与 53 个 PDF 语义检索片段，并按 field_evidence_map 分配证据；片段存在断行、表格残片和指代缺失，heuristic_draft 中 Qwen3.8-27B 与检索片段的 Qwen3.8-Omni-Flash 不一致，本文采用后者，具体数值、模型名单与实验设定需回原文核对。
