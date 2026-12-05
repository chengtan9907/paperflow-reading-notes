---
user_id: "cheng tan"
paper_id: 23595
arxiv_id: "2611.41621v1"
title: "ProactiveAudioBench: Evaluating Condition-Driven Responses in Audio Streams"
publish_date: "2026-11-30"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Nov 2026/2611.41621v1.pdf"
pdf_url: "https://arxiv.org/pdf/2611.41621v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Nov 2026.md"
saved_at: "2026-12-05T03:20:00"
---
# ProactiveAudioBench: Evaluating Condition-Driven Responses in Audio Streams

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：proactive audio · streaming audio benchmark · condition-driven interaction · audio language models

## 一句话总结

ProactiveAudioBench 是一个覆盖声音、语音、音乐三域、包含四类任务与 22 个子任务、共 1,999 条监听请求的流式音频基准，用于联合评测模型能否在用户指定条件满足时于正确时间给出正确通知，并在条件不满足时保持沉默。

## 摘要

> As multimodal models advance from offline understanding to real-time interaction, audio assistants must continuously monitor user-specified targets and respond proactively when the requested conditions are met. Existing evaluations, however, do not systematically cover the diverse listening targets and notification requirements across sound, speech, and music. We introduce ProactiveAudioBench, comprising four task families and 22 subtasks across these three domains, including pronunciation correction, tool calling, musical section tracking, and matching against reference audio. These tasks combine diverse listening targets with rules specifying notifications at the first, every, or $N$th qualifying occurrence, while also testing whether models remain silent when conditions are unmet. The benchmark contains 1,999 listening requests with reference notification times and responses, curated through automated checks and two-stage human review. Our evaluation framework supports both simulated and native streaming and jointly assesses notification timing and response content. Experiments across 23 model-interface configurations show that high event coverage does not ensure reliable execution of listening requests, as models struggle to avoid both omissions and extra outputs. Further diagnostics reveal limitations in event counting and temporal grounding even without autonomous notification timing, suggesting that reliable listening requires improvements in both rule execution and the underlying audio capabilities.

Q1: 这篇论文试图解决什么问题？

【核心问题】论文要解决的不是“模型能否听懂一段音频”，而是“模型能否在连续音频流中执行一条用户设定的监听任务”：用户指定一个目标（某类声音事件、某个发音错误、某个工具调用线索、某段音乐结构，或与参考音频的匹配关系），并规定通知策略（第一次、每一次或第 N 次满足条件时通知），模型需要在正确的时间主动发出正确内容的通知；当条件不满足时，模型应保持沉默。这一任务把音频理解、状态跟踪、计数、时序定位、规则执行、响应生成和拒答/静默控制耦合在一起。摘要明确将现有评测的缺口概括为：没有系统覆盖声音、语音、音乐三域中多样的监听目标与通知要求。

【为什么现有评测不够】传统音频评测多以“给定完整音频后回答一个问题/生成一段描述”为中心，评价的是内容理解或事件覆盖；即使模型能识别目标事件，也不代表它能在流式场景中判断“现在是否该说话”“这是第几次出现”“通知是否已经重复”。论文的结果片段也直接指出，高事件覆盖并不保证监听请求的可靠执行，模型会在漏报与额外输出两端犯错。合理推断：这对应两类失败，一是条件已满足但不通知或通知太晚，二是条件未满足/不应重复时仍然输出；二者在现实助手场景中分别对应“漏提醒”和“骚扰/误触发”。

【问题拆解】按论文的任务族与摘要，可把问题拆成若干能力：1）目标感知：从混合音频流中检测声音事件、语音现象、音乐段落或参考音频匹配；2）状态维护：在长时间流中记住目标是否已出现、出现次数、当前段落；3）时序定位：把“通知”对准参考时间窗口，而不是在整段音频结束后才回答；4）规则执行：正确解释 first/every/Nth 规则，处理重复通知与终止条件；5）响应生成：通知内容要与目标、规则和上下文一致；6）静默/拒答：负例中不输出。论文用四类任务族和 22 个子任务来覆盖这些能力，并用正负请求、参考通知时间、内容判定与时序匹配来联合评价。

【隐含假设与评价难点】第一，用户目标与通知规则可以被自然语言较无歧义地表达；第二，“参考通知时间”存在可标注的客观窗口，但不同标注者对于事件边界、音乐段落边界、发音纠正时机的判断可能有差异。第三，模拟流式用检查点近似实时交互，能提高可复现性，但可能改变模型看到上下文的方式；原生流式更真实，却更难统一比较。第四，内容判定若依赖模型裁判，温度和提示会引入偏差。第五，complete-request success 与 FAR 等指标可能被“始终沉默”策略部分利用，片段中 always-silent 流式 baseline 达到 43.3% complete-request success，说明指标设计必须同时看召回、误报和负例响应率。论文用正负请求、R/P/F1 与 FAR 联合约束，但这不是完全的代价敏感评价。

【论文的切入点】作者不是提出一个新的音频编码器，而是把“条件驱动的主动响应”形式化为可测的任务空间：跨三域、四任务族、多通知规则、正负样本、双流式接口、时间与内容联合指标，并加入事实性问题对照来区分“不知道目标是否出现”与“知道但不会执行规则”。这一拆解的价值在于把“主动”从产品口号变成可复核的评测对象；其边界是，它评价的是特定请求分布下的行为表现，不等于真实开放环境中的长期主动性。

Q2: 有哪些相关研究？

【证据边界】论文正文的 Related Work 未在检索片段中完整出现，以下按摘要、任务命名与参考文献片段重建相关研究版图；凡不是论文明确比较的对象，均标注为“邻近方向/合理推断”。

【主动式交互评测】最直接的邻居是 ProactiveVideoQA 一类工作：它们把“模型是否在合适时机主动响应”作为评测目标，但对象是视频流。ProactiveAudioBench 的差异在于把监听目标扩展到声音、语音、音乐三域，并把通知规则（首次/每次/第 N 次）、负例静默、参考通知时间与响应内容联合起来。参考文献片段出现 ProactiveVideoQA，说明论文将其视为主动交互评测的参照。

【音频理解与描述资源】WavCaps 一类大规模音频—文本/描述数据为音频语言模型提供语义监督与评测基础；通用音频理解基准通常关注事件分类、描述、问答或检索。它们能测“听到了什么”，但不直接测“什么时候该通知、通知几次、何时不该说话”。ProactiveAudioBench 的增量主要不在音频内容覆盖，而在条件—动作映射与流式决策。

【事件检测、计数与时序定位】声音事件检测/音频事件识别关注目标是否存在及其时间边界；计数任务关注重复事件的数量；时序定位关注输出与参考时间的对齐。论文的实验现象表明，这些基础能力仍是主动执行的瓶颈：即使把请求改写成事实性问题，计数与时序定位仍会失败。相关研究通常分别研究检测、计数、grounding，而本基准把它们放进同一个请求执行回路。

【指令遵循与工具调用】语音域中的工具调用、发音纠正等任务把“音频理解”连接到“行动”。这与 LLM 的指令遵循、函数调用、agent 决策研究相邻：模型不仅要识别触发条件，还要按规则生成结构化/自然语言响应。论文的“首次/每次/第 N 次”规则可视为一种轻量策略语言，测试模型能否把条件规则落实到输出时序。

【音乐结构与参考音频匹配】音乐段落跟踪属于音乐结构分析/音乐信息检索；参考音频匹配与发音纠正属于比较式音频判断。它们要求模型在同一音频流中维持参照表征并做细粒度比较。论文的 Matching 结果出现域间不一致（例如 Qwen3.5-Omni-Plus 在 Music 上的 recall 高于 Speech，49.4% 对 40.5%），提示“难度”依赖具体监听目标，不能用单一音频理解分数概括。

【与流式/全双工模型的交叉】原生流式与 simulated streaming 的对比连接到流式 ASR、流式音频语言模型、全双工对话系统。论文的 Figure 4 现象——正确模拟流式回复在参考检查点附近峰值，而正确原生流式回复倾向晚于参考时间——说明接口和延迟特性会改变“主动”的表现，评测不能只看内容准确率。

【缺口】现有研究要么偏内容理解，要么偏通用主动交互（视频），要么只做单点检测/计数；缺少跨声音、语音、音乐的系统性条件驱动监听评测。ProactiveAudioBench 填补的是这个评测层缺口，而不是提出新的感知模型。

Q3: 论文如何解决这个问题？

【总体思路】论文把“主动音频助手”拆成可评测的请求执行问题：输入是音频流加一条监听指令，指令包含目标与通知规则；输出是一串带时间的通知/响应，或在条件不满足时保持沉默。基准用参考通知时间与参考响应作为监督/评分锚点，并用模拟流式与原生流式两种接口评估。

【任务空间】四个任务族、22 个子任务，覆盖三域：1）Detection：检测用户指定的声音/语音/音乐目标并在满足规则时通知；2）Tracking：跟踪随时间变化的状态或段落（如音乐段落跟踪），在进入/离开/切换时按规则响应；3）Counting：对重复出现的目标计数，支持 first/every/Nth 通知；4）Matching：将流内容与参考音频或参考模式匹配（如发音纠正、参考音频匹配）。摘要明确列出 pronunciation correction、tool calling、musical section tracking、matching against reference audio 等代表场景。任务族命名与具体子任务对应关系在检索片段中不完整，以上按任务名与摘要合理推断。

【请求与规则】每条 listening request 把目标与通知策略组合：首次满足时通知、每次满足时通知、第 N 次满足时通知；同时包含正例与负例。负例用于测试“条件不满足时是否沉默”，正例用于测试“该通知时是否通知、通知内容是否正确、时间是否对齐”。这使模型不能只做事件分类，而必须执行一个小型策略。

【数据构建】1,999 条请求，配有参考通知时间与参考响应；经过自动检查与两阶段人工审核。自动检查可能用于筛除格式/时间戳/目标不一致的样本，人工审核用于语义与时间边界质量控制——这是合理推断，原文细节未在片段中展开。两阶段审核表明作者重视标注可靠性，但审查者一致性、分歧解决机制在现有证据中缺失。

【评测接口】1）模拟流式：将音频按检查点/前缀喂给模型，在最后一个参考通知机会之后的若干检查点观察输出，最多到录音结束；2）原生流式：模型持续接收音频并异步输出，观察完整录音。模拟流式便于让离线模型参与评测并提高可复现性；原生流式更接近真实产品，但配置更少（23 个配置中 6 个原生）。两种模式都同时评估通知时间与响应内容。

【评分】R、P、F1 要求时间与内容同时正确；FAR 是负例请求上的响应率，用于惩罚不该说话时说话。时间匹配遵循 panel-specific rule，即不同任务/面板可能有不同的时间容差。另有 complete-request success 等请求级指标。内容判定使用 judge，温度设为 0 以减少随机性。片段还出现 off-window、silent 等错误类别，说明评分会区分“时间不对”和“该沉默却输出”等失败模式。

【诊断设计】为区分“音频事实判断失败”与“规则执行失败”，论文设置条件 A：把请求改写成关于目标是否存在、参考是否匹配、是否已达到指定次数的 factual question；条件 B：保留原始监听指令。片段显示两者使用相同音频前缀、参考音频、系统提示与生成设置。若 A 明显高于 B，说明模型“知道”但不会执行；论文片段明确说该比较支持 factual judgment 与 execution 之间存在 performance gap，但它是描述性的，不是因果估计，不能隔离感知、记忆、决策机制。另有计数条件对比（28 条请求：8 Sound、10 Speech、10 Music；16 正、12 负）与指令位置对照（同一指令放在音频前/后、仅追加指令），用于探查失败来源。

Q4: 论文做了哪些实验？

【实验规模】共 23 种 model–interface 配置：17 种 simulated streaming、6 种 native streaming；Table 2 展示其中 13 种，MiniCPM-o 4.5 同时在两种模式下评测。片段中出现的模型包括 Qwen3.5-Omni-Plus、Muse-Spark-1.2、Doubao-Seed-2.0-Lite、MiniCPM-o 4.5；这只是检索片段可见的部分，不能代表完整名单。

【任务与指标】覆盖 Detection、Tracking、Counting、Matching 四类任务族，按声音、语音、音乐三域汇总。R、P、F1 需要时间与内容同时正确；FAR 衡量负例请求上的响应率；另有 complete-request success 等请求级指标。时间匹配采用 panel-specific rule，说明不同任务面板可能有不同的时间容差，不能把不同 panel 的原始分数直接横比。

【流式协议】模拟流式下，正例通常在最后一个参考通知机会之后的三个检查点内观察，最多到录音结束；负例使用预定义录音终点；原生流式观察完整录音。内容 judge 温度设为 0。这个设计使离线模型也能在固定检查点被评估，同时保留原生流式的异步行为观察。

【主要实验】1）主表：23 种配置在四类主动任务上的 R/P/F1/FAR；2）时序分析：Figure 4 比较正确/错误回复相对于参考通知机会的分布；3）事实性对照：条件 A 将请求改写为 factual question，条件 B 保留原始监听指令，比较 one-shot accuracy 与 simulated-streaming complete-request success；4）计数诊断：同一批 28 条请求（8 Sound、10 Speech、10 Music；16 正、12 负）在不同条件下的计数表现；5）指令位置/追加指令对照：同一指令放在音频前、音频后或仅追加，主音频、参考音频、系统提示与生成设置固定；6）负例/静默分析：always-silent 流式 baseline 与真实模型的 complete-request success 对比，检查指标是否被沉默策略利用。片段还显示表格按 1st/2nd/3rd/4th+、Off-window、Silent 等类别统计通知时机与错误类型；具体列义在残片中不完整，不能过度解读。

【数值证据的边界】检索片段可见 Qwen3.5-Omni-Plus 的一行数值（17.0、35.1、13.5、18.7、7.9、4.1、38.1、62.9、18.2、44.6、27.0、8.3、60）以及 Muse-Spark-1.2、Doubao-Seed-2.0-Lite 的部分数值（含多个 100.0），但列名、任务顺序和汇总方式在片段中缺失，不能据此断言具体模型排名。可安全引用的是正文片段：Qwen3.5-Omni-Plus 在 Matching 上 Music recall 49.4%，高于 Speech 的 40.5%；某些配置的 complete-request success 为 56.7%，而 always-silent baseline 为 43.3%。这些数字说明任务难度和目标依赖，但不应外推为全榜结论。

Q5: 发现了什么实验现象？

【现象 1：事件覆盖与请求执行脱耦】论文摘要与结果片段都强调，高事件 coverage 不保证可靠执行 listening request。模型可以在“是否出现目标”上表现不错，却在“是否在正确时间通知、通知几次、内容是否正确”上失败。这说明主动行为不是音频理解的附属产物，而是独立的规则执行能力。

【现象 2：漏报与额外输出并存】模型同时难以避免 omissions 和 extra outputs：该通知时不通知，或在不该通知/已通知过后继续输出。表格残片把 Off-window 与 Silent 单列，并用 1st/2nd/3rd/4th+ 统计通知落在第几次机会，暗示错误不仅是“没检测到”，还包括“通知落在错误窗口”和“该沉默却说话”。这对应现实中的两类代价：漏提醒与误打扰。

【现象 3：计数是显著瓶颈】D.2 的计数诊断使用 28 条请求（8 Sound、10 Speech、10 Music；16 正、12 负），说明作者专门检查模型能否数清第 N 次出现。片段明确说，即使把请求改写成事实性问题、去掉自主通知时序要求，event counting 与 temporal grounding 仍有局限。合理推断：模型可能在长流中丢失计数状态，或把相似事件合并/重复计数。

【现象 4：模拟流式与原生流式的时序分布不同】Figure 4 显示，正确的 simulated-streaming 回复在参考检查点附近达到峰值；正确的 native-streaming 回复倾向晚于参考时间；错误的 native 回复还有更长的 late tail。这说明原生流式的延迟/异步输出会系统性改变“及时性”，模拟流式的检查点设计则可能把输出“对齐”到检查点。评价主动系统时，接口本身是变量，不能把两种模式的分数直接等同。

【现象 5：负例与沉默策略会扭曲指标】片段显示 always-silent streaming baseline 达到 43.3% complete-request success，而某配置为 56.7%。这意味着若指标只看请求级成功、不正视负例响应率 FAR 和召回，沉默策略可以“白拿”相当一部分分数。论文用 FAR 与正负请求联合约束，但片段没有给出完整的代价敏感分析；这是读表时要重点检查的地方。

【现象 6：域间/任务间难度不一致】正文片段指出 Matching 上 Qwen3.5-Omni-Plus 的 Music recall 高于 Speech（49.4% 对 40.5%），并说 main difficulty depends on specific listening target。另有片段提到某些模型在 Speech/Music 上相对 Sound/Music 的结果更好。可推出的结论是：不能用一个“音频理解能力”标量解释所有主动任务；目标类型、参考音频、通知规则都会改变难度排序。

【现象 7：事实判断与规则执行有 gap，但机制未隔离】条件 A（factual question）通常高于条件 B（原始监听指令），支持“知道不等于会执行”。但作者自己说明该比较是描述性的，不是因果估计，不能区分内部感知、记忆、决策的贡献。读这篇论文时应把“gap 存在”与“gap 由何造成”分开。

【现象 8：指令位置可能有影响，但证据不完整】检索片段出现“同一指令放在音频前/后、仅追加指令”的对照，主音频、参考音频、系统提示和生成设置固定。这暗示提示位置会影响主动行为；但片段没有给出结果方向，不能断言“前置更好”或“后置更好”。

【现象 9：典型失败案例】Triangle-strike 例子中，指令要求第三次 triangle strike 时通知，模型可能在实际未达到第三次时输出，或时间到达但内容错误。这个例子把“计数+时序+内容”三重耦合展示得很清楚，适合作为读论文时理解任务定义的锚点。

Q6: 有什么可以进一步探索的点？

【1. 从“事件检测”转向“何时行动”的训练目标】当前模型多在离线音频理解上训练，缺少对通知策略的显式优化。可探索把 first/every/Nth 规则、静默代价、延迟代价纳入强化学习或偏好优化，让模型学习“该说时说、不该说时沉默”的策略，而不是只学习音频内容表征。

【2. 显式计数与状态跟踪】计数失败提示模型需要外部化状态：事件计数器、已通知集合、当前段落指针、时间戳记忆。可研究可微分计数、神经状态机、记忆槽、工具辅助计数，以及长流中的状态压缩与遗忘机制。

【3. 时序定位与流式对齐】可探索更细粒度的 streaming grounding：事件边界检测、延迟校准、可学习的时间容差、异步输出控制。Figure 4 的 native late tail 说明“正确但太晚”是独立失败模式，训练目标应显式惩罚延迟而不只惩罚内容错误。

【4. 分离感知、记忆与决策的诊断】论文的 A/B 对照是描述性的；后续可设计因果干预：控制目标显著性、插入干扰事件、改变计数长度、替换参考音频，分别测量感知、记忆、规则执行的瓶颈。也可做机制可解释性分析，看模型内部是否维护计数状态。

【5. 扩展任务与声学条件】当前基准覆盖声音、语音、音乐三域与 22 个子任务，但真实场景还有重叠语音、噪声、混响、多人对话、长时背景音乐、跨语言、方言、情感/韵律目标。可扩展多目标并发监听、优先级冲突、用户个性化阈值。

【6. 多目标与优先级】真实助手可能同时监听多个目标（例如“有人叫我名字”且“水烧开”且“音乐进入副歌”），需要决定通知顺序、合并通知、抑制低优先级目标。这是当前 first/every/Nth 单目标规则的自然扩展。

【7. 评价指标与代价敏感】complete-request success 可能被沉默策略利用；可引入固定 FAR 下的召回、时间容忍曲线、通知成本、用户打扰预算、校准误差、部分得分。应报告正负例分布与不同时间窗下的敏感性，避免单一排行榜。

【8. 原生流式接口标准化】native streaming 只有 6 个配置，说明接口适配仍是瓶颈。可推动统一的流式 API、时间戳协议、异步输出评测、延迟与计算预算报告，使不同模型可比。

【9. 与 agent/工具调用闭环结合】语音域的工具调用任务可以扩展为“监听—决策—调用—反馈”的闭环：通知后是否需要执行工具、如何确认用户收到、如何处理失败重试。这与通用 agent 的 event-driven orchestration 相邻。

【10. 数据构建与可复现性】两阶段人工审核保证质量，但成本高。可研究自动生成+主动学习+人审抽样的混合流程；公开数据、提示、裁判模型与评测代码，报告标注者一致性、裁判偏差、模型版本，提升可复现性。

【11. 安全、隐私与社会影响】主动监听涉及持续收音与误触发成本；后续应评估隐私保护、用户同意、误报/漏报的非对称代价，以及不同人群/口音/环境的公平性。现有摘要未展开这些维度，是值得补的空白。

Q7: 总结一下论文的主要内容

【问题与动机】论文的出发点是多模态模型正从离线音频理解走向实时交互。传统音频模型在整段音频输入后回答问题或生成描述；实时助手则要持续监听用户指定的目标，并在条件满足时主动通知。比如用户说“当有人叫我的名字时提醒我”“当我第三次弹错这个音时指出”“当音乐进入副歌时告诉我”“当出现与参考音频相似的片段时匹配”。这类任务的关键不只是识别目标，还包括判断何时说、说几次、说什么，以及在不该说时保持沉默。论文指出，现有评测没有系统覆盖声音、语音、音乐三域中多样的监听目标与通知要求，因此无法判断模型是否真正具备“条件驱动的主动响应”能力。

【基准设计】作者提出 ProactiveAudioBench，包含四个任务族、22 个子任务，覆盖声音、语音、音乐。四个任务族是 Detection、Tracking、Counting、Matching；代表场景包括发音纠正、工具调用、音乐段落跟踪、参考音频匹配。每条 listening request 把监听目标与通知规则组合：首次满足时通知、每次满足时通知、第 N 次满足时通知；同时包含负例，测试条件不满足时是否沉默。基准共 1,999 条请求，配有参考通知时间与参考响应，经过自动检查与两阶段人工审核。这个设计的核心是把“主动”拆成可评分的请求执行：目标感知、状态跟踪、计数、时序定位、规则执行、内容生成、静默控制。

【评测框架】论文支持两种流式接口。模拟流式把音频按检查点/前缀输入，正例通常在最后一个参考通知机会之后的三个检查点内观察，最多到录音结束；负例使用预定义录音终点。原生流式让模型持续接收音频并异步输出，观察完整录音。评分联合看通知时间与响应内容：R、P、F1 要求时间与内容同时正确；FAR 衡量负例请求上的响应率；另有 complete-request success 等请求级指标。时间匹配遵循 panel-specific rule。内容判定使用 judge，温度设为 0。论文还设置诊断对照：条件 A 把 listening request 改写成关于目标是否存在、参考是否匹配、是否达到指定次数的事实性问题；条件 B 保留原始监听指令；片段显示两者使用相同音频前缀、参考音频、系统提示与生成设置，以观察“知道”与“执行”的差距。片段明确说该比较是描述性的，不是因果估计。

【实验主线】实验覆盖 23 种 model–interface 配置：17 种 simulated streaming、6 种 native streaming；Table 2 展示 13 种，MiniCPM-o 4.5 在两种模式下都评测。片段中可见 Qwen3.5-Omni-Plus、Muse-Spark-1.2、Doubao-Seed-2.0-Lite 等模型。除主表外，论文分析通知时机的分布（Figure 4），做计数条件对比（28 条请求：8 Sound、10 Speech、10 Music；16 正、12 负），并比较指令放在音频前/后/仅追加时的差异。还设置 always-silent baseline 检查指标是否被沉默策略利用。

【关键发现】第一，高事件覆盖不保证可靠执行监听请求；模型同时难以避免漏报和额外输出。第二，即使去掉自主通知时序要求、把请求改写成事实性问题，事件计数与时序定位仍是瓶颈，说明底层音频能力与上层规则执行都有问题。第三，模拟流式与原生流式的时序分布不同：正确模拟回复在参考检查点附近峰值，正确原生回复倾向晚于参考时间，错误原生回复有更长 late tail。第四，负例/沉默会显著影响指标：片段中 always-silent 流式 baseline 达到 43.3% complete-request success，某配置为 56.7%，提示单一请求成功率可能高估实际能力。第五，难度依赖具体监听目标：例如 Qwen3.5-Omni-Plus 在 Matching 上 Music recall 为 49.4%，高于 Speech 的 40.5%。第六，事实判断与规则执行存在 performance gap，但论文的诊断不能隔离感知、记忆、决策机制。

【贡献与边界】贡献主要是：把条件驱动的主动音频响应形式化为跨三域、四任务族、多通知规则、正负样本、双流式接口的基准；提供 1,999 条带参考时间与响应的请求和两阶段人审；给出时间+内容联合指标与诊断实验；系统评测 23 种配置并揭示“覆盖率≠执行可靠性”。边界是：基准仍是特定请求分布下的评测，不等于开放环境的长期主动性；模拟流式是近似，原生流式配置较少；内容裁判与时间标注可能引入偏差；complete-request success 与 FAR 需要一起读；A/B 对照不是因果识别。整体上，这篇论文的价值在评测范式：它把“什么时候该说话”变成可测量对象，而不是只测“听到了什么”。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：把“何时行动”作为一等评测对象，与 agent 方向的事件触发、工具调用、策略执行高度同构；其任务组织可迁移到通用 agent 的 proactive 行为评测。

## 基本信息

- 作者：Meng Gao, Yunfei Chu, Yifan Yang, Hui Wang, Wenxiang Guo, Qi Chen, Zihan Liu, Ling Wang, Yinsong Yan, Wen Huang, Xize Cheng, Yuxuan Wang, Jin Xu, Yujiu Yang
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.SD, cs.AI, eess.AS
- 日期：2026-11-30
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2611.41621v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了 PDF 检索命中的 Results 片段，并用摘要补足任务与动机；对片段无法确认的列义、模型排名与数据细节均已标注证据边界或合理推断。
