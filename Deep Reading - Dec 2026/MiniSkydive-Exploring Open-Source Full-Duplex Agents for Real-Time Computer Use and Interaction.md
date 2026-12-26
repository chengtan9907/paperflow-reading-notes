---
user_id: "cheng tan"
paper_id: 25498
arxiv_id: "2612.35593v1"
title: "MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction"
publish_date: "2026-12-21"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.35593v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.35593v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-26T14:29:16"
---
# MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：computer-use agent · full-duplex interaction · real-time desktop collaboration · streaming audio-visual perception

## 一句话总结

MiniSkydive 是无需专门 duplex 训练的开源全双工计算机使用代理，在单一现成视觉语言模型上以“感知-执行解耦、共享上下文上的 System 1/2 协调、滚动上下文加按需记忆召回”三项设计实现实时桌面协作，并在 OSWorld-Verified、Skydive-Arena 与 OmniInteract 上以更少步骤匹配或超过 deliberative CUA、优于现有实时 CUA 与全双工/全模态基线。

## 摘要

> Computer-use agents (CUAs) are moving toward real-time human-AI desktop collaboration. However, existing open-source CUAs remain turn-based and rely on heavyweight reasoning, failing to meet real-time requirements, whereas emerging full-duplex multimodal models (e.g., MiniCPM-o 4.5) are designed primarily for spoken dialogue and fall short on desktop tasks. This paper presents MiniSkydive, a training-free full-duplex agent for real-time computer use and interaction. MiniSkydive is based on three core designs. First, we decouple continuous audio-visual perception from action execution, allowing the agent to act proactively as the user speaks and respond immediately to interruptions. Second, we unify fast execution (System 1) and slow reasoning (System 2) over a shared context, combining low-latency GUI control with on-demand deliberate planning. Third, we pair a compact rolling context with on-demand recall of raw interaction history, bounding context length without losing memory details. Coupling these designs enables responsive desktop collaboration and reliable long-horizon computer use. We conduct experiments to validate the effectiveness of MiniSkydive. On desktop tasks, MiniSkydive matches deliberative CUAs on OSWorld-Verified with 18.4% fewer steps while surpassing the real-time CUA Freefall by 28.1%. On our controlled real-time benchmark Skydive-Arena, we reveal a clear gap between current open-source agents and closed-source Skydive, yet MiniSkydive still surpasses the real-time CUA Open-Skydive by 22.6% in normalized score. For streaming interaction on OmniInteract, it outperforms all full-duplex and omni-modal baselines (e.g., Gemini 2.5 Flash Live and MiniCPM-o 4.5) by at least 12.9% in Global IA-QTF1, delivering a more responsive and reliable user experience.

Q1: 这篇论文试图解决什么问题？

【问题定义】论文面向实时人–AI 桌面协作：在墙钟时间 t≥0 上同时存在连续音频流 A≤t 和实时屏幕流 V≤t，用户可以在代理执行过程中继续说、补充或打断，代理需要边听、边看、边做，而不是等待完整指令后一次性响应。目标不是单纯把单步动作延迟压低，而是在连续交互中同时保持响应性、任务成功率和长程记忆一致性。
【现有方法的缺口】1) 传统 CUA 把感知、推理、执行串成阻塞式 turn-based 循环：等待完整 utterance、截取静态截图、进行数秒 chain-of-thought、再执行动作；在用户增量说话或打断时无法及时响应。2) 延迟导向方法（预编译 policy tree、experience reuse、speculative execution）主要优化“静态 upfront instruction”下的执行速度，仍假设指令一次性给出，无法处理流式交互和动态 UI 变化。3) 全双工多模态模型支持连续音视频流与语音打断，但主要面向 spoken dialogue，复杂桌面任务能力弱；把它们直接当 CUA 用会看到任务成功率很低。4) 将重推理和工具执行下放给异步后端的 duplex 系统，虽然能缓解前端延迟，但前后端上下文分离会碎片化交互历史、造成 visual grounding drift，并削弱长程协调。5) OpenAI Skydive 展示了闭源 full-duplex desktop agent 的方向，但开源侧仍缺少可比的系统。
【关键张力】论文要同时解决四组矛盾：低延迟动作 vs 复杂任务所需 deliberate reasoning；连续音视频感知 vs 动作执行的阻塞；长程任务需要保留早期指令/视觉线索 vs 上下文长度和推理延迟必须受限；主动执行/打断响应 vs 动作正确性与可验证性。现有工作通常只优化其中一侧：实时 CUA 快但任务弱，System-2 CUA 强但慢且半双工，全双工对话模型交互自然但桌面 grounding 不足。
【隐含假设与边界】MiniSkydive 的核心假设是：无需专门 duplex post-training，仅靠现成 VLM 加调度、共享上下文和外部记忆，就能在实时桌面任务上逼近 deliberative CUA；流式 ASR 的 partial utterances 与屏幕变化帧的紧凑 burst 足以驱动实时决策；System 2 可以在动作后验证并纠正错误；recall_history 可以按时间区间恢复被归档的早期信息。其边界也很明显：非语音声学事件、专用 GUI backbone、跨平台/多显示器、多人对话与隐私安全均未在证据中展开；OSWorld-Verified 是离线桌面基准，不能单独验证实时协作质量。

Q2: 有哪些相关研究？

【领域脉络】论文把相关工作放在三条线的交叉处。1) GUI foundation models、合成环境与在线强化学习推动了 CUA 在离线桌面基准上的进步；OSWorld-Verified 是主要评估平台之一，代表工作包括 GUI-Owl-1.5-32B、OpenCUA-72B 等 System-2 风格 CUA。2) 延迟导向 CUA：预编译 policy tree、experience reuse、speculative execution 等方法试图减少每步推理时间，但仍多为 turn-based，假设静态 upfront instruction；Freefall、Open-Skydive 是论文直接比较的 real-time CUA 原型。3) full-duplex multimodal models：以 Qwen3-Omni-30B、MiniCPM-o 4.5 以及 Gemini 2.5 Flash Live 为代表，支持连续音视频流和 spoken interruption，但主要面向语音对话，桌面任务能力有限。4) duplex systems with asynchronous backends：把重推理/工具执行放到后端，虽提升前端响应，但分离上下文会碎片化交互历史并引发视觉 grounding drift。5) OpenAI Skydive 被论文视为闭源 full-duplex desktop agent 的先例，Skydive-Arena 则用于暴露开源代理与闭源 Skydive 的差距。6) 评测方面，论文使用 OSWorld-Verified、自建的 Skydive-Arena 和 OmniInteract；OmniInteract 关注 streaming interaction 与 Global IA-QTF1。与上述工作相比，MiniSkydive 的差异是：不拆分前后端模型、不做专门 duplex post-training，而是在单个 off-the-shelf VLM 内共享上下文，协调解耦感知/执行、System 1/2 与滚动记忆召回。注：提供的片段未包含完整 Related Work 正文，以上按 Introduction 引用与实验 baseline 归纳，具体 citation 编号需回原文核对。

Q3: 论文如何解决这个问题？

【总体】MiniSkydive 是 training-free 的 full-duplex agent，全部机制围绕单个现成 vision-language model fθ 组织；它不做专门的 duplex post-training，也不把感知、交互和工具执行拆到不同模型/不同上下文。输入是连续音频 A≤t 与实时屏幕 V≤t，输出包括 GUI 动作、System 2 计划/验证结果以及 live desktop tool directive。
1) 感知与执行解耦（§3.1）：后台持续处理两路流，u_t=Φ_aud(A≤t)，I_t=Φ_vis(V≤t)，wake(t)=1[u_t≠∅]∨1[I_t≠∅]。Φ_aud 将 voice activity detection 与 streaming ASR 配对，输出 live transcripts，包含用户尚未说完时的 partial utterances；Φ_vis 监控帧级屏幕变化，在检测到变化时收集一段紧凑的近期变化帧 I_t。这样 listening、watching、acting 可以并发，代理不必等待完整 utterance 或静态截图，能够在用户说话时主动执行，并对打断立即响应。这里的“解耦”是功能与调度层面的解耦，不是拆成两个模型。
2) 共享上下文上的 System 1–2 协调（§3.2）：System 1 负责低延迟 GUI 控制，采用 act-first 执行；System 2 负责按需的 deliberate planning 与验证，二者共享同一上下文 H_t。System 2 可以给出具体 next-step plan，或发出 live desktop tool directive：run_bash 用于本地 shell inspection，recall_history 用于按时间区间 ψ_t=[t_a,t_b] 检索归档历史。执行后的 System 1 动作与 System 2 计划/验证结果都回到共享上下文，避免前后端分离造成的视觉 grounding drift 与历史碎片化。结果分析还显示，post-action System 2 verification 会检查动作后的实际屏幕 I^+_t，可及时发现 no-op clicks 并减少 redundant retries。
3) 滚动上下文压缩与按需记忆召回（§3.3）：完整交互轨迹直接放进 H_t 会让 prompt 长度和推理延迟持续增长，而朴素窗口截断会永久丢弃早期用户指令和视觉线索。MiniSkydive 将“活跃推理上下文”和“完整会话存储”解耦：H_t 是受上下文预算 W 限制的滚动上下文，外部 computer memory M_t 保存带时间戳的帧和日志；接近预算时把旧轮次归档，需要时通过 recall_history 在区间 ψ_t 上召回 R(M_t, ψ_t)，再与近期上下文和当前增量 δ_t 组合（文中以 H_t⊕δ_t⊕R(M_t,ψ_t) 示意）。这样既限制 prompt 长度与推理延迟，又保留可恢复的长程记忆。

Q4: 论文做了哪些实验？

【评测总览】论文围绕三项能力评估：复杂桌面任务执行（OSWorld-Verified）、实时交互控制（Skydive-Arena）和主动式流式交互（OmniInteract）。主干对比包括：System-2-Based CUAs（Baseline CUA、GUI-Owl-1.5-32B、OpenCUA-72B）、Real-Time CUAs（Freefall、Open-Skydive）、Full-Duplex and Omni-Modal Models（Qwen3-Omni-30B、MiniCPM-o 4.5，以及 OmniInteract 上的 Gemini 2.5 Flash Live）和闭源 Skydive。Baseline CUA 被定义为标准 turn-based agent，使用多轮 pre-action reasoning，并共享 DeepSeek-V4.1-Flash 主干。
1) OSWorld-Verified：在 1920×1080 分辨率下评估全部 360 个 Ubuntu desktop tasks，30-step budget；指标为 mean task score（Avg）、strict binary success rate（SR）和 average steps。Table 3 报告 MiniSkydive 47.5 Avg / 47.2 SR / 16.8 steps，Baseline CUA 47.2 / 46.7 / 20.6，GUI-Owl-1.5-32B 39.2 / 38.6 / 28.2，OpenCUA-72B 30.1 / 29.4 / 16.8，Freefall 19.4 / 19.2 / 26.4，Open-Skydive 14.4 / 14.2 / 27.3，Qwen3-Omni-30B 5.0 / 5.0 / 28.7，MiniCPM-o 4.5 0.3 / 0.3 / 29.8。
2) Skydive-Arena：论文自建的 controlled real-time benchmark，分为 A: Dynamic Vision、B: Audio-Visual Coordination、C: Real-Time Collaboration、D: Long-Horizon Memory、E: Comprehensive Challenges 五类，报告 Avg 与各类分数，并标注 best open-source。Table 4 可见：闭源 Skydive 814.7 Avg（A 742.0、B 787.3、C 955.0、D 991.0、E 713.2）；Baseline CUA 342.8（316.5、47.7、594.0、589.5、328.2）；Freefall 200.4（202.0、3.3、538.5、208.5、174.2）；Open-Skydive 226.8（214.0、95.3、524.0、173.5、209.8）；Qwen3-Omni-30B 45.8；MiniCPM-o 4.5 12.3；GUI-Owl-1.5-32B 61.9；OpenCUA-72B 33.2。检索片段提到“all 13 manually…”但后文截断，无法确认 13 是任务数还是场景数；MiniSkydive 的完整数值行也未出现在片段中。
3) OmniInteract：评估 proactive streaming interaction，指标为 Global IA-QTF1；论文报告 MiniSkydive 超过所有 full-duplex 与 omni-modal baselines（包括 Gemini 2.5 Flash Live、MiniCPM-o 4.5）至少 12.9%。
4) 效率与响应：检索片段称 MiniSkydive 与原生 MiniCPM-o 4.5 响应速度相当，并比 Qwen3-Omni-30B 快 2.2 倍；结果分析还提到对现有方法三类瓶颈的拆解，但片段只保留第一类开头。检索片段未包含完整消融表、延迟分布和统计检验，需回原文核对。

Q5: 发现了什么实验现象？

【OSWorld-Verified：少步骤匹配 deliberative CUA】MiniSkydive 以 47.5 Avg / 47.2 SR 略高于 Baseline CUA 的 47.2 / 46.7，同时平均步数从 20.6 降到 16.8，即少 18.4% 步骤；相对 Freefall 的 19.4 Avg 高出 28.1 个百分点（约 2.45 倍），相对 Open-Skydive 的 14.4 约为 3.30 倍。值得注意的是，Qwen3-Omni-30B 与 MiniCPM-o 4.5 在 OSWorld-Verified 上只有 5.0 和 0.3 Avg，说明“全双工/全模态对话模型”本身并不等于“桌面 CUA”；解耦感知、System 1/2 协调和记忆管理是把对话能力转成桌面任务能力的关键。但 OSWorld-Verified 是离线桌面基准，这一结果不能直接证明实时交互质量。
【Skydive-Arena：开源与闭源的巨大鸿沟，以及能力剖面分化】闭源 Skydive 以 814.7 Avg 遥遥领先；表 4 中开源侧可见最高值是 Baseline CUA 342.8，约为 Skydive 的 42%。分类别看：A Dynamic Vision 上 Skydive 742.0，Baseline CUA 316.5，Freefall 202.0，Open-Skydive 214.0；B Audio-Visual Coordination 上 Skydive 787.3，而 Baseline CUA 仅 47.7，Freefall 3.3，Open-Skydive 95.3—实时 CUA 在音视频协调上反而明显强于 turn-based Baseline CUA；C Real-Time Collaboration 上 Baseline CUA 594.0、Freefall 538.5、Open-Skydive 524.0，差距相对小；D Long-Horizon Memory 上 Baseline CUA 589.5，而 Freefall 208.5、Open-Skydive 173.5，turn-based 强推理在长程记忆上占优；E Comprehensive Challenges 上 Baseline CUA 328.2 高于 Open-Skydive 209.8。Qwen3-Omni-30B 与 MiniCPM-o 4.5 在各类别普遍偏低（如 Qwen3-Omni 45.8 Avg），进一步说明通用全双工对话模型在复杂桌面控制上仍有明显短板。
【MiniSkydive 在 Skydive-Arena 的位置与证据张力】摘要称 MiniSkydive 比 Open-Skydive（226.8 Avg）高 22.6% normalized score；但检索片段没有给出 MiniSkydive 的完整表格行。若 +22.6% 是相对 226.8 的线性增幅，则约为 278，低于表 4 中 Baseline CUA 的 342.8；这与“MiniSkydive 可能是 best open-source”的潜在定位存在张力，说明 normalized score 的定义、MiniSkydive 的绝对 Avg 或“best open-source”的统计口径需要回原文核对。这是当前证据中最值得核查的一处。
【OmniInteract 与效率：流式交互与响应速度】在 OmniInteract 上，MiniSkydive 在 Global IA-QTF1 上至少超过所有 full-duplex/omni-modal 基线 12.9%，说明解耦感知 + 共享上下文 + 滚动记忆在流式主动交互上带来可测收益，而不仅是离线任务分数。效率方面，片段称其与原生 MiniCPM-o 4.5 响应速度相当、比 Qwen3-Omni-30B 快 2.2 倍；若其主干与 MiniCPM-o 4.5 相关，这意味着额外调度/记忆机制没有引入显著额外延迟，但模型配置与测量协议需回原文确认。
【机制现象】结果分析提到 post-reasoning 会检查动作后的实际屏幕 I^+_t，能立即发现 no-op clicks 并减少 redundant retries；相反，pre-action reasoning 会浪费额外轮次诊断意外 UI 状态。这支持“act-first System 1 + post-action System 2 verification”的设计。片段还称现有方法存在三类反复出现的瓶颈，但只显示第一类与 utterance-triggered agents（如 Baseline CUA）有关，后续被截断；因此无法从当前证据完整复述三类瓶颈或 Figure 4(b) 的具体趋势。检索片段也未给出失败案例统计、消融趋势和统计显著性。

Q6: 有什么可以进一步探索的点？

1) 音频感知从“语音转写”扩展到 raw acoustic events：当前 Φ_aud 以 VAD + streaming ASR 为主，作者在结论中明确将 raw acoustic events 列为未来工作；可进一步覆盖系统提示音、环境声、非语音事件、韵律/情绪和多人声源，并保持 causal streaming。2) 将 full-duplex scheduling 与 specialized GUI backbones 结合：本文用单一 off-the-shelf VLM，未来可引入更强的 GUI grounding、OCR、UI element detection、高分辨率屏幕编码和专用动作头，探索 training-free 与 duplex post-training 的混合路线。3) 更系统的 System 1/2 调度：研究何时触发 System 2、如何做预算分配、如何避免过度验证拖慢交互、如何在打断/冲突指令下仲裁；可学习式调度器与可解释的触发策略都是方向。4) 记忆管理：改进 recall_history 的检索区间选择、摘要/压缩质量、时间对齐、冲突消解和隐私安全；探索分层记忆、可学习召回和遗忘机制。5) 评测扩展：Skydive-Arena 目前是受控基准，片段提到 13 个手工构造项但被截断；未来可扩展到更多任务、多应用、跨平台、多显示器、多人协作和真实长期使用，并补充统计显著性、失败案例库、人评与标准化延迟/成功率联合指标。6) 缩小开源与闭源 Skydive 的差距：需要更大规模数据、更强主干、在线 RL/duplex post-training 和系统级工程优化；同时保留开源可复现性。7) 应用层：可将实时桌面协作用于科学软件操作、仪器 GUI、数据分析工作流等 AI-for-science 场景，但需要领域验证与安全护栏。8) 鲁棒性：研究噪声 ASR、partial utterances、动态 UI、长程视觉 grounding drift、异步后端与共享上下文之间的取舍。

Q7: 总结一下论文的主要内容

MiniSkydive 论文的主线是：在“CUA 从回合制走向实时人–AI 桌面协作”的转折点上，现有开源 CUA 与全双工多模态模型各自只解决了一半问题，论文试图用系统级设计把二者接起来。具体而言，传统 CUA 的 half-duplex turn-based 循环要求完整指令、静态截图和数秒 chain-of-thought，无法在用户边说边操作、随时打断的桌面场景中实时响应；延迟导向的 policy tree、experience reuse、speculative execution 仍假设静态 upfront instruction。另一方面，Qwen3-Omni、MiniCPM-o 4.5 等 full-duplex/omni-modal 模型支持连续音视频流和语音打断，但主要面向 spoken dialogue，桌面任务能力弱；把重推理下放给异步后端又会因上下文分离造成 visual grounding drift 和交互历史碎片化。OpenAI Skydive 展示了闭源 full-duplex desktop agent 的可能性，但开源侧仍缺少可比的系统。
论文的解决方案是 MiniSkydive：一个 training-free、基于单个 off-the-shelf VLM 的开源 full-duplex CUA。它不依赖专门的 duplex post-training，也不把感知和执行拆成不同模型/不同上下文，而是围绕三个设计组织：第一，解耦连续音视频感知与动作执行。后台用 VAD + streaming ASR 产生包含 partial utterances 的 live transcripts，用帧级屏幕变化检测收集近期变化帧，并以 wake(t) 统一触发；这样 listening、watching、acting 可并发，代理能在用户说话时主动行动并即时响应打断。第二，在共享上下文 H_t 上统一 System 1 快速 GUI 执行与 System 2 按需推理。System 1 低延迟 act-first，System 2 做 deliberate planning 和 post-action verification，并可发出 run_bash、recall_history 等 live desktop tool directive；共享上下文避免前后端分裂造成的 grounding drift。第三，滚动上下文压缩配外部记忆按需召回。H_t 受预算 W 限制，外部 computer memory M_t 保存带时间戳的帧和日志；接近预算时归档旧轮次，需要时用 recall_history 在时间区间 ψ_t=[t_a,t_b] 上召回，再与近期上下文和当前增量组合，从而在控制 prompt 长度和推理延迟的同时不永久丢失早期指令与视觉线索。
实验主线覆盖三个层面。OSWorld-Verified 上，MiniSkydive 以 47.5 Avg / 47.2 SR / 16.8 steps 略高于 Baseline CUA 的 47.2 / 46.7 / 20.6，在匹配 deliberative CUA 的同时少用 18.4% 步骤；相对 Freefall（19.4 Avg）高 28.1 个百分点，相对 Open-Skydive（14.4 Avg）约为 3.30 倍；Qwen3-Omni-30B 与 MiniCPM-o 4.5 仅 5.0 与 0.3 Avg，显示通用全双工对话模型不能直接当桌面 CUA。Skydive-Arena 上，闭源 Skydive 以 814.7 Avg 遥遥领先，开源侧可见最高值 Baseline CUA 为 342.8；分类别看，turn-based Baseline CUA 在 C/D/E 类更强，而 Open-Skydive 在 B 类音视频协调上更强，说明不同架构的能力剖面明显分化。摘要称 MiniSkydive 比 Open-Skydive 高 22.6% normalized score，但检索片段缺少 MiniSkydive 的完整表格行；若按线性增幅推算约 278，低于 Baseline CUA 的 342.8，因此具体统计口径需回原文核对。OmniInteract 上，MiniSkydive 在 Global IA-QTF1 上至少超过所有 full-duplex/omni-modal 基线 12.9%；效率方面与原生 MiniCPM-o 4.5 响应速度相当、比 Qwen3-Omni-30B 快 2.2 倍。结果分析还显示，post-action System 2 verification 会检查动作后的实际屏幕，及时发现 no-op clicks 并减少 redundant retries；片段将现有方法瓶颈归为三类，但只保留第一类开头。
论文的结论是：无需专门 duplex post-training 或拆分前后端，单模型内协调解耦感知、System 1/2 和滚动记忆，可以在复杂桌面任务、实时交互控制和流式主动交互上同时取得有竞争力的结果；但开源与闭源 Skydive 仍有明显差距。作者将 raw acoustic events 和 specialized GUI backbones 列为未来方向。当前证据的主要缺口是：作者机构未给出、MiniSkydive 在 Skydive-Arena 的完整数值行缺失、完整消融/延迟分布/统计检验未出现、Skydive-Arena 的 13 个手工项含义被截断；这些都需要回原文确认。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与你当前画像中的 agent 方向直接相关（权重 0.10）：论文处理的是 full-duplex computer-use agent 的实时感知、执行、打断与长程记忆，属于 agent 系统层研究。

## 基本信息

- 作者：Chang Nie, Xiaoyu Liu, Yuhao Ji, Shaoqi Dong, Yuxuan Du, Chaoyou Fu
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CL
- 日期：2026-12-21
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.35593v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 PDF 语义检索证据（Introduction、Method、Results、Conclusion 的命中片段），并纠正了 heuristic_draft 中被截断或错位的内容；作者机构、MiniSkydive 在 Skydive-Arena 的完整数值行、完整消融与统计检验因证据不足已标注为缺口。
