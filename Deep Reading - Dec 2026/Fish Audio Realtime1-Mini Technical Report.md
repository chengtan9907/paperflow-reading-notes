---
user_id: "cheng tan"
paper_id: 24923
arxiv_id: "2612.21664v1"
title: "Fish Audio Realtime1-Mini Technical Report"
institution: "Fish Audio（依据标题、摘要中的 Fish Audio 全双工语音代理与 fish.audio 网址判断；元数据未提供机构字段，未见作者单位列表）"
publish_date: "2026-12-14"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.21664v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.21664v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-19T23:01:05"
---
# Fish Audio Realtime1-Mini Technical Report

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：real-time voice agent · full-duplex speech interaction · speech-language model · hybrid linear attention

## 一句话总结

论文提出并开源 Fish Audio Realtime1-Mini：一个把因果流式音频编码器与 35B-A3B 混合线性注意力 MoE 语言模型配对、在回答或调用工具前先进行显式思维、并作为 Fish Audio 全双工实时语音代理大脑的语音输入—文本输出推理模型；经音频—文本中期训练、SFT 与三阶段强化学习后，其完整系统在 Artificial Analysis Speech-to-Speech 指数上取得 84.9。

## 摘要

> 摘要清洁版（按可见摘要与结论整理）：
> 1. 模型定位：Realtime1-Mini 是语音输入、文本输出的实时推理模型，服务于 Fish Audio 全双工语音代理。模型本身不直接合成语音，语音输出由 Fish Audio TTS 流式完成。
> 2. 架构：因果流式音频编码器 + Realtime1-Mini-Thinker。Thinker 为 35B-A3B 混合线性注意力 MoE 语言模型，每 token 激活 35B 中的 3B，回答或调用工具前先产生显式 thinking 块。
> 3. 编码器改造：把预训练非因果音频编码器转成因果版本，音频随到随编码且无需二次编码；编码器与冻结的 Thinker 对齐后，编码器在余下训练中保持冻结。
> 4. 训练：音频—文本中期训练、面向推理和语音代理行为的监督微调、三阶段强化学习；最后一阶段在含打断来电者的模拟嘈杂电话通话上训练，用单一结果奖励同时塑造模型对音频的利用、思考与行动，并将每轮思考缩短约五分之一。
> 5. 结果：完整语音代理在 Artificial Analysis S2S v2.1 指数得分 84.9，23 个系统中第五；在比较的头部实验室实时系统中指数第三，Big Bench Audio 99.7 与 τ-Voice 2.0 80.7 第一。独立 Thinker 在 Audio MultiChallenge 多轮语音对话通过率 63.6%，官方文本输出榜仅 Gemini 4 系更高。
> 6. 发布：模型开源；实时语音代理可在 fish.audio 体验。

Q1: 这篇论文试图解决什么问题？

问题分析（本字段主要依据摘要、Introduction 残段、方法配置与评测设定重建；输入未包含完整 Introduction，以下标注了推断强度）：
1. 核心任务场景：多轮客服、预订等语音代理需要持续听、在嘈杂电话线中捕捉姓名和账号、跟随对话并在被用户打断后继续工作；Fish Audio ATD 每 320 ms 判断来电者是否说完，包括来电者打断代理之后。论文要解决的是这种持续听、边听边决策、再回答或调用工具的实时交互问题。
2. 音频流式化：预训练音频编码器通常非因果，需看未来上下文或整段音频，无法边到边编码；若在 spoken LLM 中反复编码历史音频，又会增加延迟和计算。论文将非因果编码器改为因果编码器，使同一段音频只编码一次，这是系统实时性的关键前提。
3. 把连续音频接入强推理 LM：需要把 16 kHz 音频转成约 780 token/分钟的离散表示，通过 projector 接到 35B-A3B Thinker，并让 Thinker 在文本空间中显式思考、回答或调用工具；同时要保留 262,144 token 长上下文下的多轮对话能力。
4. 推理延迟与交互节奏的张力：显式 thinking 提升复杂任务的可解释性和推理能力，但会拉长响应；论文最后一阶段 RL 使每轮 thinking 缩短约五分之一，说明作者把“想得更好”和“想得更短”作为同一优化问题的一部分（合理推断）。
5. 训练信号与信用分配：真实语音代理的失败可能来自没听清、没想对、没调对工具。论文最后一阶段用单一结果奖励同时训练“如何使用听到的音频、如何思考、如何行动”，并把共享前缀的多轮通话组织成 prefix tree 计算；但输入片段在“In agentic RL… only…”处截断，无法确认奖励具体形式、优势估计或哪些 token/模块参与更新。
6. 评价边界：端到端全双工系统分数与独立 Thinker 的离线文本输出分数不是一回事。论文分别报告 Artificial Analysis S2S（完整系统）、Audio MultiChallenge（独立 Thinker、离线文本输出）以及 MMSU/MMAR（独立 Thinker），读者不能把这些数字直接混用。
隐含假设与可能薄弱处：其一，因果化和冻结编码器是否能保留非因果编码器的全部声学信息，在可见文本中没有量化消融；其二，单结果奖励在含打断、噪声和工具调用的长程任务中是否足够密集，未见奖励设计细节；其三，全双工能力由 ATD、TTS 与 API 编排共同实现，模型本身是 speech-in/text-out，论文标题中的“full-duplex voice agent”应理解为系统级能力而非单一模型能力。

Q2: 有哪些相关研究？

相关工作（输入未包含 Related Work 正文，以下按可见引用锚点重建，不能视为完整综述）：
1. 语音语言模型与音频推理：论文提到音频模型可以从 textual traces（Tian et al., 2025）或 audio-conditioned latent targets（Wu et al., 2026b）学习推理；本文在需要推理的样本上同时监督 thinking 块和文本回复，非推理任务（如转写）采用另一目标格式（片段截断，完整格式待核对）。
2. 编码器与语言模型底座：音频编码器承自 Qwen3-Omni-30B-A3B-Captioner（Xu et al., 2025）的 encoder；Thinker 从 Qwen3.5-35B-A3B（Qwen Team, 2026a）初始化。二者构成“预训练音频编码器 + 预训练 MoE LM”的组合，再通过因果化、对齐和训练适配语音代理。
3. 混合序列建模：Thinker 使用 Gated DeltaNet 与 attention 的混合层，以及 35B-A3B MoE；这与长上下文、每 token 只激活 3B 的效率目标相关。片段显示层模式以 10×[3 Gated DeltaNet…] 开头，完整结构被截断。
4. 全双工语音代理：Fish Audio ATD（Fish Audio Team, 2026）负责每 320 ms 的轮次结束检测；TTS 侧沿用把推理与语音合成解耦的流式路线（Zhang et al., 2024；Yan et al., 2025）。系统通过 OpenAI Realtime-compatible WebSocket API 对外服务。
5. 强化学习与代理后训练：论文有三阶段 RL；最终阶段在模拟嘈杂电话通话上使用单一结果奖励，并用 prefix tree 复用通话轮次共享前缀。可见文本没有展开与 PPO/GRPO 等具体算法的关系，也没有展示其他代理 RL 工作的系统对比。
6. 评测与统计：使用 Artificial Analysis（2026）的端到端语音代理测试、Big Bench Audio、τ-Voice 2.0、Arena、Audio MultiChallenge、MMSU、MMAR；重复评测用 10,000 次 item bootstrap 重采样给出 95% 置信区间（Efron, 1979）。
研究缺口：可见片段没有给出与级联式 ASR→LLM→TTS、其他端到端 speech-to-speech 模型或非因果编码器的系统对照；也没有显示因果化损失、RL 各阶段贡献的消融，因此“相关工作定位”目前只能确认技术谱系，不能判断相对创新幅度。

Q3: 论文如何解决这个问题？

解决方案（按可见 Method、Figure 2、Table 1 片段整理）：
1. 系统级编排：Realtime1-Mini 是一个三部分全双工语音代理的大脑。Fish Audio ATD 听来电者并每 320 ms 判断其轮次是否结束，包括来电者打断代理的情形；Realtime1-Mini 读取音频、思考，然后回复或调用工具；Fish Audio TTS 在文本流式输出时同步合成语音，使推理与语音合成解耦。系统通过 OpenAI Realtime-compatible WebSocket API 提供服务，Section 4.1 的 live benchmark 测的就是该端点。
2. 音频前端与因果编码器：输入 16 kHz 音频，转为 128-bin log-mel；25 ms 窗、10 ms hop，且不做 centering，使任一帧不依赖后续采样。三层 stride-2 卷积的 stem 把每 1 秒的 100 帧压成 13 个 token，因此 1 分钟语音约 780 个音频 token。编码器为 32 层、因果、只看到过去音频；配置片段还显示“注意前 255 个 token 且不看后续 token”（具体归属层与完整窗口语义需回原文核对）。编码器由预训练非因果版本改造而来，论文强调音频到达即可编码、无需二次编码。
3. 编码器-Thinker 对齐与冻结：先将因果编码器对齐到冻结的 Realtime1-Mini-Thinker，随后编码器在余下训练中保持冻结；后续训练主要更新 Thinker。这一设计避免音频编码器在后续 RL 中漂移，也把流式编码器与文本推理模型解耦。
4. projector 与输入格式：两层 projector，维度 1,280 → 2,048；音频 token 与文本 token 在 Thinker 的序列中 inline 排列。这样 Thinker 可以把“听到的内容”当作上下文的一部分进行显式推理。
5. Thinker 结构：从 Qwen3.5-35B-A3B 初始化；35B 总参数、每 token 激活 3B；40 层、宽度 2,048；词表 252,288；上下文 262,144 token。层模式片段以 10×[3 Gated DeltaNet…] 开头，结合图中的“Gated DeltaNet + attention”，合理推断为 10 组、每组 3 层 Gated DeltaNet 加 1 层 attention（共 40 层），但片段被截断，需以原文 Table 1 为准。
6. 训练流程：音频—文本中期训练；面向推理与语音代理行为的 SFT；三阶段 RL。推理样本同时监督 thinking 块和文本回复；非推理样本（例如转写）使用另一目标格式，片段在“start with an…”处截断。最后一阶段 RL 在模拟嘈杂电话通话上训练，来电者会打断，单一结果奖励同时作用于“利用听到的音频、思考、行动”；通话各轮共享前缀，训练时组织为 prefix tree，使共享前缀只计算一次；此阶段每轮 thinking 缩短约五分之一。片段在“In agentic RL, as in the first RL stage, only…”处截断，无法确认具体更新范围。
7. 解码效率：可见片段报告某“P layer”一次草拟 3 个 token，使解码速度从 243 提升到 367 tokens/s，输出与标准解码只差浮点归约顺序；由于层名在片段中截断，不能把它可靠还原为 MTP、Medusa 或某具体推测解码方法。
8. 评价与统计：最终 checkpoint 统一评测；多次运行的基准先对每个 item 跨 run 平均，再用 10,000 次 item bootstrap 重采样报告 95% 置信区间；Appendix A 给出协议。
设计权衡：把音频编码器冻结、只用 projector 对齐，有利于保留流式编码器语义和训练稳定性，但可能限制声学前端对下游代理任务的适应性；显式 thinking 提供推理能力但增加延迟，最终 RL 的 thinking 压缩是明确对冲；35B-A3B MoE 和 draft 3 token 则用于控制服务成本。

Q4: 论文做了哪些实验？

实验设计与评测协议（只覆盖输入中可见的最终 checkpoint 实验）：
1. 统计协议：最终 checkpoint；多次运行的基准报告均值与 95% 置信区间，区间来自 10,000 次 item bootstrap 重采样，且每个 item 先在运行间平均；Appendix A 给详细协议。
2. 主评测：Artificial Analysis Speech-to-Speech v2.1。Artificial Analysis 通过公开 endpoint 端到端测试语音代理，因此 Fish Audio 的分数对应 Section 2.1 的完整系统，而非单独 Thinker。该指数是四项等权平均：Big Bench Audio（语音回答的 spoken reasoning 问题）、τ-Voice 2.0（三个领域的带工具客服通话）、Arena score（两个代理间的盲测人类偏好）和 Arena task success rate（最终工具调用是否完成任务）。其他系统分数取自 2026-12-11 的 leaderboard；Fish Audio 使用 Artificial Analysis 对生产 endpoint 的官方结果。Table 3 可见行：Gemini 4 Live (High) 为 86.6/97.9/79.3，Air/Ret/Tel 80.7/72.7/84.7，Arena 78.3，Task Succ. 90.7，τ-Voice 1.0 75.0；Grok Voice 3.0 为 85.5/98.5/66.9，71.3/54.0/75.3，81.9，94.8，71.6；Fish Audio Realtime1-Mini 为 84.9/99.7/80.7，78.7/68.0/95.3，76.8，82.6，68.7†。GPT-Live-1 (Astra…) 行被截断，无法还原完整表。
3. τ-Voice 2.0：450 个通话中通过 363 个；按 airline、retail、telecom 三域拆分，论文称 telecom 95.3 比表中下一系统高 9.3 分（可见表格片段无法定位该“下一系统”，因为 GPT 行不完整）。
4. Arena：Fish Audio 分数 76.8，Elo 1008，95% CI 983–1034，在 32 个系统中排第 10，在可见 Table 3 中排第三；任务成功率 82.6。
5. τ-Voice 1.0：Artificial Analysis 已不再运行该协议，作者用其 278 个任务对生产 endpoint 跑三次，得到 67.5、67.6、71.0，均值 68.7†；其他系统使用 archived board。该行应视为补充信息而非与 τ-Voice 2.0 同等的官方当前结果。
6. Audio MultiChallenge：在开源 release 的独立 Thinker 上评测，离线文本输出，不是全双工语音代理；模型通过 63.6% 的多轮语音对话，官方文本输出榜上只有 Gemini 4 系分数更高。
7. 同规模开放音频模型对比：结论称独立 Thinker 在 MMSU 和 MMAR 上领先同规模开放音频语言模型；可见文本没有给出具体分数、对比模型列表或置信区间。
8. 解码吞吐：草拟 3 个 token 的机制把解码从 243 提到 367 tokens/s，约提升 51%，输出差异仅在浮点归约顺序。
未在可见文本中看到的实验：延迟分解（ATD、编码、Thinker 首 token、TTS）、因果化前后质量对比、三阶段 RL 的逐阶段消融、训练数据规模与配比、不同噪声/打断强度曲线、工具调用失败类型分析、安全与隐私评估；这些可能在附录或未提供的章节，不能据此断言论文没有做。

Q5: 发现了什么实验现象？

实验现象与结果解读（重点区分系统级结果、单项结果与证据边界）：
1. 总分与单项的反差：Fish Audio S2S 指数 84.9，23 个系统中第五，在作者比较的头部实验室实时系统中第三。它并不是全面第一：Gemini 4 Live (High) 为 86.6，Grok Voice 3.0 为 85.5。其强项集中在 Big Bench Audio 99.7（可见表最高，高于 Gemini 97.9、Grok 98.5）和 τ-Voice 2.0 80.7（可见表最高，高于 Gemini 79.3、Grok 66.9）；弱项是 Arena 76.8 和 Arena task success 82.6。
2. 四项等权的可复核性：按四项均值，(99.7+80.7+76.8+82.6)/4=84.95，与 84.9 一致；Gemini 与 Grok 也可由同式复核。这说明指数对“会不会做题/通话”和“人类偏好/任务是否真的完成”同样敏感。Fish Audio 的 BBA 与 τ-Voice 强，但任务成功率拖累总分。
3. 领域异质性：τ-Voice 2.0 中 telecom 95.3 明显高于 airline 78.7 和 retail 68.0；retail 68.0 低于 Gemini 的 72.7，airline 78.7 低于 Gemini 的 80.7，说明三个领域的工具调用和对话难度并不均衡。telecom 的 95.3 比可见 Gemini 84.7 高约 10.6 分，但论文正文称比“下一系统”高 9.3 分，二者差异提示表中还有未完整显示的系统，需核对原表。
4. 人类偏好与任务完成之间的张力：Arena score 76.8、Elo 1008（95% CI 983–1034）在 32 个系统中排第 10，在可见 Table 3 中第三；但 task success 82.6 是可见比较中最低，低于 Gemini 90.7 和 Grok 94.8。作者在结论中明确把“在开放式 live 对话中完成工具调用”列为最大弱点。这提示模型可能更擅长听懂、推理和生成自然回复，但最终动作闭环较弱。
5. τ-Voice 1.0 的低分与方差：均值 68.7，三次运行 67.5/67.6/71.0，极差 3.5 分；低于 Gemini 75.0、Grok 71.6。但该协议已退役，Fish Audio 使用自跑生产 endpoint，其他系统是 archived board，跨系统可比性有限，且运行方差本身说明单次数值不宜过度解读。
6. 独立 Thinker 与完整代理的边界：Audio MultiChallenge 63.6% 是在独立 Thinker、离线文本输出、开源 release 上测的，不是全双工代理；结论称只有 Gemini 4 系在官方文本输出榜更高。MMSU/MMAR 也只说明同规模开放音频语言模型中的位置，不能直接外推到端到端语音代理。
7. 训练现象：最终 RL 阶段在含打断来电者的模拟嘈杂电话上，用单一结果奖励训练“听—想—做”，使每轮 thinking 缩短约五分之一；这是一个值得注意的效率现象，但可见文本没有报告准确率/任务成功是否同时提升，无法判断是“更高效推理”还是“部分牺牲推理深度”。
8. 解码与系统现象：草拟 3 token 把解码从 243 提到 367 tokens/s，约 +51%，且输出仅因浮点归约顺序不同；prefix tree 使共享前缀只算一次，但没有给出实际吞吐或延迟收益。
9. 负结果/风险信号：Arena task success 最低、τ-Voice 1.0 低于 Gemini/Grok、τ-Voice 2.0 的 retail 偏弱，是最清晰的三类失败信号；因果化、冻结编码器、三阶段 RL 各自的代价在可见文本中不可见。

Q6: 有什么可以进一步探索的点？

可进一步探索的方向（基于论文暴露的缺口与结果张力，不等于作者已承诺的路线）：
1. 闭合工具调用能力：围绕 Arena task success 最低这一主弱点，研究更密的工具执行反馈、可验证奖励、调用前后状态校验、失败重试、用户模拟器和真实工具环境 RL；区分“选错工具、参数错、未确认、被中断后忘记目标”等失败类型。
2. 延迟预算与自适应思考：把 ATD 每 320 ms 检测、编码、Thinker 首 token、thinking 长度与 TTS 首包时延纳入同一 p50/p95 延迟指标；研究按任务难度/风险触发 thinking、在简单轮次直接回复，以及 thinking 缩短 20% 是否伴随精度损失。
3. 因果化与编码器冻结的代价：补做非因果 vs 因果编码器、冻结 vs 微调、不同注意力窗口和 token 率（当前约 780 token/分钟）的消融，量化转写、音频推理、噪声鲁棒性和吞吐之间的权衡。
4. 真实电话分布：从模拟嘈杂电话走向真实客服/预订数据，覆盖口音、方言、code-switching、背景人声、姓名与账号、数字串、弱网和打断；同时设计隐私保护、敏感信息不入日志、工具调用授权与确认机制。
5. 推理目标与模态：比较 textual traces 与 audio-conditioned latent targets（论文引用的两条路线），探索更紧凑的音频 token、交错音频文本、长上下文 262,144 下的记忆压缩和缓存复用；评估 thinking 的可解释性及对工具调用正确性的因果贡献。
6. RL 训练效率与奖励设计：三阶段 RL 的逐阶段消融、单一 outcome reward 与多目标奖励（任务成功、音频证据一致性、确认、时延）的对比、prefix tree 的信用分配、离线/在线数据配比，以及奖励黑客和过度简化 thinking 的风险。
7. 评测标准化：同时报告完整系统与独立 Thinker，明确 τ-Voice 1.0 已退役、τ-Voice 2.0 的 450 通话分域结果、Arena Elo 与 task success 的置信区间；建立可复现的 full-duplex 协议，区分“人类偏好”与“任务完成”，并报告多次运行方差。
8. 部署与开放生态：35B-A3B 的服务成本、量化/蒸馏、边缘部署、streaming TTS 与 barge-in 协同、多语言和情绪/韵律；开源 checkpoint 后社区可复现因果化、RL 与评测流程。
9. 安全与相邻应用：语音 prompt injection、冒名与账户安全、工具越权、长通话中的目标漂移；相邻方向包括语音作为实验室自动化/科学工具的自然交互层，但本论文没有科学实验证据，跨到 AI-for-science 需要额外验证。

Q7: 总结一下论文的主要内容

一、论文定位。Fish Audio Realtime1-Mini Technical Report 报告一个语音输入、文本输出的实时推理模型，定位为 Fish Audio 全双工实时语音代理的大脑。论文的主张不是“单一模型直接做语音到语音”，而是用外部 ATD 做轮次检测、用 Thinker 做显式思考与工具调用、用流式 TTS 说回复，从而把“听、想、做、说”拆开又保持端到端低延迟。模型开源，并在 fish.audio 提供实时语音代理体验。
二、问题主线。多轮客服/预订要求代理持续听、在噪声电话中抓姓名和账号、处理打断，并在 320 ms 级轮次检测后决定回复或工具调用。障碍包括：预训练音频编码器通常非因果，无法边到边编码；历史音频反复编码代价高；显式 thinking 会拉长延迟；工具调用需要把听觉证据、推理和行动用同一个训练信号连起来；端到端代理与独立 Thinker 的评测口径又不同。
三、技术主线。Realtime1-Mini 由因果音频编码器、projector 和 Realtime1-Mini-Thinker 组成。音频为 16 kHz、128-bin log-mel、25 ms 窗/10 ms hop，不做 centering；三层 stride-2 卷积把每 1 秒 100 帧变为 13 个 token（约 780 token/分钟）。编码器 32 层、因果、只看过去音频，由 Qwen3-Omni-30B-A3B-Captioner 系 encoder 改造；与冻结 Thinker 对齐后被冻结。projector 两层、1,280→2,048，音频 token 与文本 inline。Thinker 从 Qwen3.5-35B-A3B 初始化，35B 总参数/3B 激活，40 层、宽度 2,048、词表 252,288、上下文 262,144，层模式为 Gated DeltaNet 与 attention 的 10 组混合（完整模式被片段截断，合理推断为每组 3 层 Gated DeltaNet 加 1 层 attention）。
四、训练主线。先做音频—文本中期训练，再做推理与语音代理行为 SFT：需要推理的样本同时监督 thinking 块和文本回复；非推理样本采用另一格式。随后三阶段 RL，最后阶段在模拟嘈杂电话通话上训练，来电者会打断，单一结果奖励同时训练模型如何使用音频、思考与行动；通话轮次共享前缀，用 prefix tree 只计算一次共享前缀；该阶段每轮 thinking 缩短约五分之一。训练细节如具体算法、奖励函数、数据规模和每阶段更新范围在可见片段中未给出。
五、服务主线。系统通过 OpenAI Realtime-compatible WebSocket API 提供端点；TTS 在文本流式输出时同步合成，支持打断。解码侧草拟 3 个 token 将速度从 243 提到 367 tokens/s，输出与标准解码只差浮点归约顺序。
六、实验主线。最终 checkpoint 统一评测；重复基准用 10,000 次 item bootstrap 重采样报告 95% CI，item 先跨 run 平均。Artificial Analysis S2S v2.1 通过公开 endpoint 测完整系统，指数为 BBA、τ-Voice 2.0、Arena 偏好和 Arena 任务成功率的等权均值。结果 84.9，23 个系统中第五；在头部实验室实时系统中第三，BBA 99.7 与 τ-Voice 2.0 80.7 第一。τ-Voice 2.0 通过 363/450 通话，telecom 95.3；Arena 76.8、Elo 1008（95% CI 983–1034）、32 系统中第 10，任务成功率 82.6 为可见比较最低。τ-Voice 1.0 因已退役由作者自跑 278 任务三次，均值 68.7（67.5/67.6/71.0）。独立 Thinker 在 Audio MultiChallenge 离线文本输出通过 63.6%，官方文本输出榜仅 Gemini 4 系更高；MMSU/MMAR 上作者称其领先同规模开放音频模型。
七、结论与边界。论文结论是：因果化使语音只编码一次，冻结编码器后训练 Thinker，再用含打断噪声电话的 RL 可得到一个端到端分数 84.9 的开源语音代理；主要弱点是开放式 live 对话中的工具调用完成率。需要读者保留的边界：完整代理分数与独立 Thinker 分数不可混用；τ-Voice 1.0 是退役协议且跨系统使用 archived 分数；可见 Table 3 的 GPT-Live-1 行被截断，无法还原全部比较；因果化、冻结编码器、三阶段 RL 的单独贡献没有在可见文本中量化。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与用户画像中的 agent 方向直接相关：论文把全双工语音代理拆成轮次检测、音频编码、显式思考、工具调用与流式 TTS，并用结果奖励 RL 训练代理行为。

## 基本信息

- 作者：Yifan Cheng, Shijia Liao, Jiahua Liu, Qingzheng Wang, Chang Zeng, Haoyang Zhang, Xiangyu Zhang, Xin Chen, Zeyuan Cui, Tianyi Guan, Shidong Li, Tianyu Li, Songting Liu, Yun Liu, Gangin Park, Jiawei Qian, Xuan Shi, Xuehao Yang
- 机构：Fish Audio（依据标题、摘要中的 Fish Audio 全双工语音代理与 fish.audio 网址判断；元数据未提供机构字段，未见作者单位列表）
- 来源：arxiv
- 主题/分类：cs.SD, cs.AI, cs.CL
- 日期：2026-12-14
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.21664v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 PDF 语义检索命中的 67 个片段，并结合摘要、Method、Results 与 Conclusion 的可见内容；启发式草稿中的断行片段（如“P layer”）未被当作可靠方法名。
