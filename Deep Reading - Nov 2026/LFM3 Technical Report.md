---
user_id: "cheng tan"
paper_id: 23325
arxiv_id: "2612.00514v1"
title: "LFM3 Technical Report"
institution: "Liquid AI（合理推断：正文以「Liquid AI, 2025」「Liquid AI, 2026d」引用本系列前代模型，模型族名为 Liquid Foundation Models；元数据 institution 字段为空，给定片段中未见作者单位页眉，无法逐人核对 affiliation）"
publish_date: "2026-11-30"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Nov 2026/2612.00514v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.00514v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Nov 2026.md"
saved_at: "2026-12-05T03:10:23"
---
# LFM3 Technical Report

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：on-device foundation model · hybrid attention · multimodal llm · speech codec

## 一句话总结

LFM3 是 Liquid AI 第三代端侧原生多模态模型家族的技术报告：用一个 22T token 预训练、24 层中仅 6 层保留增长型 KV cache 的 tri-hybrid backbone，配合硬件在环搜索得到的 Liquid 视觉编码器、因果音频编码器与 LiquidCodec，派生出文本/agent、视觉、语音、全模态、决策共六个 2B 级模型，并以开放权重发布。

## 摘要

> We present LFM3, the third generation of Liquid Foundation Models: a family of natively multimodal models designed to run on phones, laptops, robots, and other edge devices. The first release contains six 2B-class models built on a single pre-trained backbone: models for local agents, vision, speech, joint audio-visual understanding, and fast decisions in pipelines. We used automated hardware-in-the-loop search to design the backbone together with three new multimodal components. The Liquid vision encoder matches the accuracy of the Qwen3.5-2B vision encoder at 2.2x lower compute, a causal audio encoder processes speech while the user is still talking, and the LiquidCodec speech codec decodes at 87x real time on a single CPU thread. The backbone combines gated short convolutions with sliding-window and global attention, so only a quarter of its layers keep a cache that grows with context. The backbone is pre-trained on 22T tokens, with the context window extended to 256K tokens. The text model averages 49.4 over 29 scores on agent, tool-use, coding, instruction-following, knowledge, and long-context benchmarks, against 47.2 for Qwen3.5-9B. The vision-language model averages 71.4 over 62 vision benchmarks, between Gemini 3.5 Flash Lite (70.0) and GPT-5.6 Luna (73.4). The audio model handles speech recognition, synthesis, and translation in 18 languages, with the lowest multilingual error rate (6.03 averaged over nine languages) among the models evaluated on all nine languages and the highest UTMOSv2 naturalness score (3.83) among the models evaluated on speech synthesis. The omni-modal model leads the larger Qwen2.5-Omni-7B by 8.8 points on the Daily-Omni audio-visual benchmark. All models are released with open weights.

Q1: 这篇论文试图解决什么问题？

（1）核心问题：把「能看、能听、能说、能调用工具」的多模态智能体压进 2B 级参数与端侧内存/延迟预算，同时不牺牲 agent 与长上下文能力。论文的切入点不是再训一个更大的通用模型，而是把 LFM2 已验证的 hardware-in-the-loop 架构搜索从 backbone 扩展到多模态组件，让编码器、编解码器与解码路径本身满足端侧约束。
（2）论文显式建模了四类端侧成本：其一，图像必须在首个输出 token 之前编码完成，编码器算力直接叠加到 time-to-first-token，视频再按帧数成倍放大；其二，语音是流式到达的，语音助手应当在用户说话时就开始编码，并且长录音下内存有界，这要求因果/流式音频编码器而不是「录完再编码」；其三，语音回复必须在同一套硬件上以快于实时的速度生成与解码，否则交互不成立；其四，agentic 使用会把工具返回与对话历史不断堆进上下文，backbone 必须让随上下文增长的 KV cache 只落在少数层上。
（3）继承的缺口：LFM2-VL 用 SigLIP2、LFM2-Audio 用 FastConformer 加 Mimi，这些组件是为通用目的设计的成熟模块，并非为端侧硬件预算搜索得到，编码成本与流式性质是「外挂」的。LFM3 的问题设定正是把这三块也纳入硬件感知设计，并用同一个 backbone 承载全家族，避免六次独立预训练。
（4）容量与能力的张力：1.7B 级模型要在 agent、工具调用、指令遵循与长上下文上超过五倍参数的 Qwen3.5-9B，这既是架构问题也是后训练（含 RL）问题。论文以 29 项未加权均分作为主指标，隐含假设是七组能力等权；但按文中描述，agent 7 项、工具使用 4 项、指令遵循 4 项合计 15 项恰好落在其自称领先的三组，均分对组构成的敏感性需要在读结果时自行折算（合理推断，基于文中给出的组内项数）。
（5）隐含假设与待核对项：端侧可行性被简化为编码算力、流式性、解码实时性、KV cache 规模四个可测量维度，能耗、热、内存带宽峰值在给定片段中未出现；六个模型共享一个 backbone 且通过分域 RL 与权重合并组合，隐含假设是各域 RL 的相互干扰可以被合并操作基本消除——而实验观察恰恰显示合并只保留了部分 text/vision 增益。
（6）对 heuristic_draft 的校准：草稿中的 research_background 段落实际是 GRPO 优势函数的错位片段（「advantage Âi=(ri−mean rj)/s」），core_method 段落是 sandbox 与并行 episode 的描述，key_results 段落是分支合并的描述，均不能直接当作问题背景使用；本字段依据摘要、Introduction 与 Conclusion 重建。

Q2: 有哪些相关研究？

说明：给定的 sections 中 related_work 为空，以下按 Introduction 的引用脉络、Results 的对比模型与检索片段重建，属于「论文对话对象的合理重建」，具体引用编号需回原文 Related Work 核对。
（1）高效混合 backbone 脉络。直接前作是 LFM2（Liquid AI, 2025），它提出门控短卷积加分组查询注意力（GQA）的最小混合结构，并用 hardware-in-the-loop 架构搜索选型，面向端侧推理。LFM3 在此之上加入滑动窗口注意力与全局注意力，形成 tri-hybrid，把随上下文增长的 KV cache 限制在 24 层中的 6 层。给定片段没有展开与线性注意力/状态空间模型谱系（如 Mamba 类）的对比，这一块的定位需回原文确认，本文的直接参照系是自家 LFM2 与 Qwen/Gemma/MiniCPM 等同规模模型。
（2）端侧小模型对照系。文本侧对比 LFM2.5-2.6B、MiniCPM5-2B（OpenBMB, 2026a）、Gemma 4 E4B（Google DeepMind, 2026）、Qwen3.5-4B 与 Qwen3.5-9B（Qwen Team, 2026）；视觉侧以 Qwen3.5-2B 的视觉编码器作为算力/精度锚点，并与 Gemini 3.5 Flash Lite、GPT-5.6 Luna 比较；全模态侧对比 Qwen2.5-Omni-7B。这一组对照说明论文的竞争框架是「同规模甚至更大规模的通用小模型」，而不是专用端侧模型。
（3）视觉编码器脉络。LFM2-VL 采用 SigLIP2（Tschannen et al., 2025），属于成熟的开源对比学习视觉编码器；LFM3 换成自研 Liquid 视觉编码器，目标函数是「精度对齐 Qwen3.5-2B 编码器、算力降 2.2 倍」。其技术细节（分辨率策略、token 压缩方式、层宽）在给定片段中缺失。
（4）语音脉络。编码侧，LFM2-Audio 采用 FastConformer（Rekesh et al., 2023），是离线/分块语音识别的强基线；LFM3 改为因果音频编码器以支持「边说边编码」。编解码侧，LFM2-Audio 采用 Mimi（Défossez et al., 2024），LFM3 改为 LiquidCodec（对称因果编解码、grouped FSQ、12.5 Hz、74M 参数），并以 Mimi 作为吞吐对照（Table 6）。
（5）Agentic RL 与工具评测。评测侧引用 BFCL V4（Patil et al., 2025）、ToolSandbox（Lu et al., 2025）、MCP-Atlas、AutomationBench 等 agent/工具基准；训练侧采用 group-relative 优势估计（GRPO 式），并以 sandbox 数量随 rollout 扩展的方式支撑大规模 agentic RL。相关工作里通常还会涉及 verifier、环境构造与 reward shaping，本文的具体取舍需看 §7.2。
（6）全模态与音视频理解。对比对象是 Qwen2.5-Omni 系列与 Daily-Omni 基准，属于「统一音视频输入 + 语音输出」的路线，与拼接式（ASR→LLM→TTS）流水线相对。
（7）机器人与 VLA。决策模型 d1-2B 的动作损失沿用 OpenVLA-OFT（Kim et al., 2025）风格并对 gripper 加二分类交叉熵；跨机器人泛化引用 Octo Model Team（2024）、Open X-Embodiment（2024）、Zheng et al.（2026）；小模型与延迟隐藏执行引用 Reuss et al.（2025）、Shukor et al.（2025）、Wang et al.（2026b）、Black et al.。
（8）模型合并与多任务后训练。论文用「分域 RL 分支 + 合并」替代单一混合 RL，这与模型合并（model merging）与多任务 RL 干扰的文献直接相关；给定片段未给出具体合并算法（线性加权/任务算术/TIES 之类），需回原文确认。

Q3: 论文如何解决这个问题？

（1）总体路线：一个预训练 backbone + 按需挂载的多模态组件 + 分域后训练 + 权重合并。摘要明确六个模型共享同一个预训练 backbone，因此「六个模型」的边际成本主要落在组件与后训练上，而不是六次独立预训练。
（2）Backbone：tri-hybrid。门控短卷积负责局部、高效的序列混合；滑动窗口注意力负责中程；全局注意力负责长程。24 层中只有 6 层保留随上下文增长的 KV cache，即「四分之一层」。预训练 22T token，上下文扩展到 256K（262,144）。相对 LFM2 的门控短卷积 + GQA 二元混合，LFM3 增加了滑窗与全局注意力的分工——合理推断：卷积层与滑窗层承担大部分 token mixing，global 层稀疏放置以控制长上下文成本，但论文给定片段未给出各层类型的配比消融。
（3）硬件在环搜索：用自动化 hardware-in-the-loop search 同时设计 backbone 与三个新多模态组件（摘要原话）。这是本文方法论的主线——不是先设计再测端侧，而是把端侧硬件指标放进搜索回路。搜索空间、代理指标与搜索成本在给定片段中缺失，是复现时最需要回原文确认的部分。
（4）Liquid 视觉编码器：与 Qwen3.5-2B 视觉编码器精度相当、算力低 2.2 倍。给定片段未给出其 token 化方式、分辨率策略与层数；从「编码器算力直接进入 TTFT、视频按帧数放大」的动机看，其设计目标应是降低每图/每帧的编码 FLOPs，可能涉及原生分辨率切块与 token 压缩（推测，需核对）。
（5）因果音频编码器：以流式/因果方式在用户说话过程中编码，避免「录完再编码」的固有等待，与 LFM2-Audio 的 FastConformer 形成对照。流式带来的感受野限制与精度损失如何补偿，给定片段未说明。
（6）LiquidCodec：对称因果 encoder/decoder，各 8 层 LFM3 层（5 层门控短卷积 + 3 层 attention），12 组 grouped-FSQ codebook，12.5 Hz 帧率，74M 参数；decoder 另有 3 层双向层的 parallel depth decoder。合理推断：并行 depth 解码用于一次性恢复多 codebook 的深度信息、减少自回归步数，这是解码能到 87× 实时的关键之一。单 Apple M4 Max CPU 线程上编码约 361× 实时、解码约 87× 实时，相对 Mimi 编码快 13×、解码快 2.9×；codec/音频侧在 264,000 小时、107 种语言语音上预训练。
（7）后训练配方：多阶段——音频适配（adaptation）、音频 midtraining、SFT、RL、合并；文本分支在 SFT checkpoint 上仅用文本做 mixed RL 训 400 步，长度奖励从第 100 步开始 ramp；视觉分支施加 vision RL（§8.5）；音频走两条并行 RL 分支，最后合并。合并保留大部分 audio/omni 增益与部分 text/vision 增益，说明分支间存在干扰、合并并非无损。
（8）Agentic RL：group-relative 优势 Âi=(ri−mean_j rj)/s，尺度 s 取组内奖励标准差或 1；sandbox 数量随 rollout 数增长而非 GPU 数，最多 2,560 个 episode 并行、总计约 150,000 个 episode。这种「算力换环境并发」的设计是小模型团队可复用的工程要点。
（9）d1-2B 决策模型：约 436,000 个 episode 训练一个 checkpoint，动作解码沿用 OpenVLA-OFT 风格，对 gripper logits 加二分类交叉熵，padding 维与 episode 结束后的 step 做 mask（附录 I.3 公式 14）。
（10）发布形态：全部开放权重，可在单张 GPU 上微调；目标硬件包括手机、笔记本、单板机与机器人平台。

Q4: 论文做了哪些实验？

（1）文本/agent 主实验。对比 LFM3-1.7B 与 LFM2.5-2.6B、MiniCPM5-2B、Gemma 4 E4B、Qwen3.5-4B、Qwen3.5-9B，共 29 项分数，分七组：agents、tool use、agentic coding、coding、instruction following、knowledge、long context（Table 12）。全部用 vLLM（Kwon et al., 2023）以 BF16、各自完整上下文服务；LFM3-1.7B、Qwen3.5-4B、Qwen3.5-9B 为 262,144 token，其余三个为 131,072。除特别说明，temperature 0.6、top-p 0.95，除上下文长度外不设输出上限；附录 A 列出各基准的具体设置。主指标是 29 项分数的未加权均值。
（2）视觉实验。LFM3-VL-2B 在 62 项视觉基准上取平均，得到 71.4，与 Gemini 3.5 Flash Lite（70.0）、GPT-5.6 Luna（73.4）比较；结论段另称相对同规模视觉语言模型领先至少 7.4 分。Liquid 视觉编码器的对照是 Qwen3.5-2B 视觉编码器，指标是「精度相当、算力 2.2× 更低」。
（3）语音实验。覆盖识别、合成、翻译，18 种语言；多语识别在九种语言上取平均错误率 6.03，语音合成用 UTMOSv2 自然度 3.83。对照集合是「在所有九种语言上都被评测过的模型」与「参与语音合成评测的模型」，即条件性对照而非全量对照。
（4）编解码器实验。Table 6 在单个 Apple M4 Max CPU 线程上比较 LiquidCodec 与 Mimi 的实时倍率：编码 361×、解码 87×，对应 13× 与 2.9× 加速。
（5）全模态实验。LFM3-Omni-2B 在三个音视频视频基准上与 Qwen2.5-Omni-7B 比较，Daily-Omni 上 +8.8 分，结论段称三个基准全部最好。
（6）决策实验。d1-2B 与 3B 前代在决策基准上比较，以约三分之二参数取得更好结果；训练侧涉及约 436,000 个 episode。
（7）训练规模实验（非评测但属于实验设计的一部分）。Agentic RL 最多 2,560 个并行 episode、约 150,000 个 episode 总量；文本 RL 400 步、长度奖励自第 100 步 ramp；音频五阶段训练与双分支 RL 合并；视觉分支单独 RL。这些配置本身构成对「分域 RL + 合并」路线的实证检验。
（8）缺失项（需回原文确认）：给定片段没有给出端侧 LLM 本身的 tokens/s、首 token 延迟、峰值内存、能耗或热数据；没有给出多 seed 方差或置信区间；没有数据污染/去重分析；没有 tri-hybrid 层配比、缓存层数、滑动窗口大小的消融表；没有对「未加权均分」的敏感性分析；没有 agentic RL 环境失败率的定量统计。

Q5: 发现了什么实验现象？

（1）均值领先但优势高度集中。LFM3-1.7B 在 29 项上均分 49.37，高于五倍参数的 Qwen3.5-9B（47.24）与前代 LFM2.5-2.6B（31.55），并在 29 项中的 28 项优于前代。但领先主要来自 agents（七项均分 44.4 vs 37.9）、tool use 与 instruction following（四项全部最好）。按未加权均分粗算，仅 agent 组 6.5 分的差距就贡献约 1.6 分，占总差距 2.13 分的约四分之三（由文中数字推算，非论文给出的分解）；换言之，均分胜出对七组权重高度敏感。
（2）工具使用并非全面领先，存在显著反例。论文自述只在四个工具基准中的两个（BFCL V4、ToolSandbox）领先，且在 MCP-Atlas 上明显落后：32.57 vs 42.67。同一能力维度内出现 +26 分（AutomationBench：41.29 vs 15.10）与 −10 分的极端分化，说明「工具使用」在基准之间并不同质——浏览器/业务应用长任务与 MCP 生态的多工具编排考察的是不同能力，均分会把它们抹平。
（3）视觉定位的表述张力。摘要说 71.4「介于 Gemini 3.5 Flash Lite（70.0）与 GPT-5.6 Luna（73.4）之间」，结论说「相对同规模模型领先至少 7.4 分」。这不是矛盾而是两个不同对照集：前者对标闭源 lite/旗舰-lite，后者对标同规模开源模型。读者需要自己判断「同规模」集合的构成，否则容易把两个结论叠加成过度乐观的印象。
（4）语音结论是条件性的。最低多语错误率 6.03 限定在「在全部九种语言上都被评测过的模型」集合内，最高 UTMOSv2 3.83 限定在「参与语音合成评测」的模型集合内；这类「条件最优」在对照集变化时可能翻转。另外 codec/编码器预训练覆盖 107 种语言，而下游评测只到 18 种语言、多语均值只取九种，覆盖面对不齐。
（5）编解码加速是非对称的。相对 Mimi，编码快 13×、解码只快 2.9×；绝对实时倍率则是编码 361×、解码 87×。这说明 Mimi 的解码端本来就相对更强，LiquidCodec 的主要收益在编码侧与「单线程可跑」这一部署属性上；对实时语音对话而言，解码 87× 已足够，但若要做高并发 TTS 服务，解码仍是瓶颈。
（6）分域 RL 存在相互拖累，合并只是部分恢复。论文明确说每个分支提升自己领域的同时、以其他领域为代价，合并「保留大部分 audio 与 omni 增益、部分 text 与 vision 增益」。这是一个偏负面的多任务后训练现象：能力合并不是无损的，text/vision 的增益在合并中被折损更多，提示 RL 分支之间的参数漂移较大，或合并算法对文本/视觉不够友好。
（7）大规模 agentic RL 的环境噪声。在 2,560 并行 episode 的规模下，「部分 episode 因与策略无关的原因失败」，意味着奖励信号中混入环境侧噪声；论文用 sandbox 数量随 rollout 而非 GPU 扩展的方式来维持吞吐，这本身是把工程瓶颈从算力转移到环境编排的观察。
（8）长度混杂风险。文本 RL 中显式加入长度奖励（自第 100 步 ramp），而评测「除上下文长度外不设输出上限」。这两点叠加会使长输出在偏好型/生成型基准上获得系统性优势（合理推断，论文给定片段未做该控制实验）。
（9）长上下文的取舍未被量化。只有 6/24 层保留增长型 cache，理论上大幅压低长上下文显存，但给定片段没有给出「缓存层数 vs 长上下文精度」的 Pareto 曲线，无法判断 256K 宣称在质量上是否站得住。
（10）代际提升的参照系偏内部。28/29 项优于 LFM2.5-2.6B 是清晰的代际进步，但这是自家前代；对外部同规模模型（MiniCPM5-2B、Gemma 4 E4B）的逐项胜负在给定片段中未展开，只给了均分。

Q6: 有什么可以进一步探索的点？

（1）容量扩展。Conclusion 的 Limitations 首条即「Capacity. At 1.7B parameters, LFM3-1.7B trails larger models on …」（原文被截断）。自然的下一步是把同一套 tri-hybrid + 硬件在环搜索 + 分域 RL 配方推到 4B/8B 或 MoE 稀疏结构，验证收益是来自架构/后训练还是纯粹参数量；也可以在保持 2B 级推理成本的前提下用更大教师蒸馏。
（2）把硬件在环搜索扩展到全系统。目前搜索覆盖 backbone 与三个多模态组件，但量化位宽、KV cache 驱逐策略、NPU/GPU 分工、动态分辨率等部署变量仍是事后决策；把这些纳入同一搜索回路，可能比单独优化组件更接近端侧最优。
（3）长上下文质量与缓存预算的 Pareto。需要系统回答：6/24 层缓存能撑到多长上下文、在哪些任务（检索、多跳、长文档 agent）上先崩、滑动窗口大小与 global 层放置如何影响衰减；以及是否可以用检索头识别 + 分层驱逐进一步压缩。
（4）流式与全双工。因果音频编码器解决了「边说边编码」，但真正的全双工还涉及打断（barge-in）、轮次预测、边说边想；与 omni 模型结合后的端到端延迟预算、以及流式视频（因果视觉编码）是明显空白。
（5）Agentic RL 的环境工程与奖励可靠性。sandbox 随 rollout 扩展的范式值得推广，但「部分 episode 因无关原因失败」需要机制化处理：失败分类、奖励截断、环境自校验、可复现快照；此外 verifier 成本、长程信用分配、跨基准迁移（AutomationBench 强而 MCP-Atlas 弱）都值得单独研究。
（6）多任务后训练的干扰与合并。分支 RL 互有代价、合并只部分恢复，指向三个可探索方向：合并算法（任务算术/TIES/稀疏化）、RL 阶段的正交性正则、以及「先合并再短程联合 RL」的两段式配方。
（7）语音覆盖面与质量。codec 预训练 107 语言但评测只到 18/9 语言，低资源语言、语码转换、口音鲁棒性、以及 TTS 的韵律/情感控制都是缺口；UTMOSv2 单指标也不足以代表自然度。
（8）机器人决策的泛化与实时性。d1-2B 以 2/3 参数超过 3B 前代，值得继续追问跨 embodiment 泛化、动作 tokenization 与延迟隐藏执行（latency-hiding execution）的交互，以及约 436k episode 的边际收益曲线。
（9）评测方法论。29 项未加权均分掩盖组间异质性与极端分化；社区更需要「能力维度 × 资源预算」的 Pareto 报告（精度 vs TTFT vs 峰值内存 vs 能耗），以及多 seed 方差、污染审计与长度控制。
（10）端侧安全与隐私。开放权重 + 本地数据 + 工具调用三者叠加，带来提示注入、工具滥用、设备侧数据外泄的新攻击面；论文给定片段未涉及，是明确的空白。
（11）与科学应用的嫁接（推测性）。若要把该架构用于科学多模态（显微图像、光谱、时序传感），需要重新做硬件在环搜索的目标函数与 token 化设计；本文没有科学场景实验，属于跨领域迁移问题而非论文的直接延伸。

Q7: 总结一下论文的主要内容

LFM3 是 Liquid AI 第三代 Liquid Foundation Models 的技术报告，主线可以概括为「一个 backbone、三类新组件、一套分域后训练、六个端侧模型」。
第一，问题设定。端侧助手被要求做的不再只是聊天：读截图、跟视频、转写并回答语音请求、在循环中调用工具，同时受设备内存与延迟约束且数据不出端。LFM2 已经用门控短卷积 + GQA 的最小混合结构服务这一场景，但其多模态版本外挂了 SigLIP2（视觉）、FastConformer + Mimi（语音），这些组件并非端侧硬件搜索的产物。LFM3 的核心动作是把 hardware-in-the-loop 架构搜索从 backbone 延伸到多模态组件。
第二，技术主线。backbone 从二元混合升级为 tri-hybrid：门控短卷积 + 滑动窗口注意力 + 全局注意力，24 层中只有 6 层保留随上下文增长的 KV cache，预训练 22T token、上下文扩到 256K。三个新组件分别是：Liquid 视觉编码器（与 Qwen3.5-2B 视觉编码器精度相当、算力低 2.2×）、因果音频编码器（用户说话时即可编码）、LiquidCodec（对称因果编解码、12 组 grouped-FSQ、12.5 Hz、74M 参数、带 3 层双向层的并行 depth decoder；单 Apple M4 Max CPU 线程编码 361×、解码 87× 实时，相对 Mimi 为 13× 与 2.9×）。据检索片段，编码器预训练语料为 264,000 小时、107 种语言。
第三，训练主线。单一 backbone 先做大规模预训练与长上下文扩展，再按域做 adaptation/midtraining/SFT；后训练采用「分域 RL + 合并」而非单一混合 RL：文本分支在 SFT checkpoint 上用 GRPO 式 group-relative 混合 RL（Âi=(ri−mean rj)/s，长度奖励自第 100 步 ramp）训 400 步，视觉分支跑 vision RL，音频走两条并行 RL 分支，最后合并。Agentic RL 的工程规模值得注意：sandbox 数随 rollout 而非 GPU 扩展，最多 2,560 个 episode 并行、约 150,000 个 episode 总量。决策模型 d1-2B 在约 436,000 个 episode 上训练，动作解码沿用 OpenVLA-OFT 并对 gripper 加二分类交叉熵。
第四，实验主线与关键数字。文本侧在 agent、工具使用、agentic coding、coding、指令遵循、知识、长上下文共 29 项分数上以未加权均分比较六个模型，LFM3-1.7B 得 49.37，高于 Qwen3.5-9B 的 47.24 与前代 LFM2.5-2.6B 的 31.55，并在 29 项中的 28 项优于前代；优势集中在 agents（44.4 vs 37.9）、工具使用（四个基准中赢两个，含 BFCL V4、ToolSandbox）与指令遵循（四项全胜），典型极端项是 AutomationBench 41.29 vs 15.10，反例是 MCP-Atlas 32.57 vs 42.67。视觉侧 LFM3-VL-2B 在 62 项基准上均分 71.4，介于 Gemini 3.5 Flash Lite（70.0）与 GPT-5.6 Luna（73.4）之间，结论段另称比同规模模型领先至少 7.4 分。语音侧覆盖 18 种语言，九语平均错误率 6.03 为参评模型最低，UTMOSv2 3.83 为参评模型最高。全模态侧在 Daily-Omni 上领先 Qwen2.5-Omni-7B 8.8 分，三个音视频基准均最好。决策侧 d1-2B 以约 2/3 参数超过 3B 前代。
第五，结论与边界。作者把 LFM3 定位为可在手机、笔记本、单板机与机器人平台上运行、单卡可微调、开放权重的原生多模态 2B 级家族。Limitations 首条即承认 1.7B 的容量劣势，在更大模型擅长的项目上落后；此外分支 RL 互有代价、合并只部分恢复，语音最优结论是条件性的，均分对组构成敏感。整体看，这是一篇「系统工程 + 后训练配方」型技术报告：真正的贡献不在单点算法创新，而在把架构搜索、流式编码、实时解码、KV cache 控制与分域 RL 合并成一个可部署的产品化组合，并用一组覆盖面很宽的基准给出经验证据。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与 agent 方向直接相关：29 项评测中 7 项 agent、4 项工具、4 项指令遵循，agentic RL 的 sandbox 扩展方式与 MCP-Atlas 反例都是可复用的经验

## 基本信息

- 作者：Mayank Agarwal, Rouzbeh Amin Tafreshi, Alexander Amini, Ishwarya Ananthabhotla, Farris Atif, Mihir Bafna, David Berrios, Samuel J. Broughton, Jonathan Buchanan, Aldo Gael Carranza, Tanush Chopra, Tarek Dakhran, Song Duong, Alfred Eng, Fernando Fernandes Neto, Sinoué Gad, Akhilesh Deepak Gotmare, Marc Härkönen, Ramin Hasani, Brandon Huang, Saniya Karwa, Calder Katyal, Yuri Khrustalev, Yongmin Kim, Maxime Labonne, Aurélien Lac, Mathias Lechner, Simon Sanghyuk Lee, Zetian Li, Jens Lücke, Karthik Macherla, Anthony Maltsev, Piotr Mazurek, Leonie Monigatti, Edoardo Mosca, Tyler Murray, Khoi Nguyen, Paul Pak, Rom N. Parnichkun, Anna Piunova, Nathan Ranchin, Bettina Schlager, Sina J. Semnani, Tim Seyde, Alay Shah, Ryan Shubert, Satyen Singh, Jimmy T. H. Smith, Samuel Stevens, Aditya Tadimeti, Masao Taketani, Sergei Tilga, Liren Tu, Raahul Vignesh, Jiahui Wang, Kyle Bruce Wheeler, Paul Willot, Changyi Yang, Tianshu Yu, Alex Yuan, Hongkuan Zhang
- 机构：Liquid AI（合理推断：正文以「Liquid AI, 2025」「Liquid AI, 2026d」引用本系列前代模型，模型族名为 Liquid Foundation Models；元数据 institution 字段为空，给定片段中未见作者单位页眉，无法逐人核对 affiliation）
- 来源：arxiv
- 主题/分类：cs.LG, cs.AI
- 日期：2026-11-30
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.00514v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先使用了 PDF 语义检索命中的片段（224 个 chunk 中命中 Introduction/Results/Conclusion 的证据，用于 codec 规格、RL 优势函数、sandbox 规模、音频五阶段训练、d1 动作损失等细节），并核对了 heuristic_draft；draft 的 research_background、core_method、key_results、limitations 多条为跨段落错位截取（GRPO 公式、sandbox 描述、作者名单），未作为事实依据，已在对应字段标注。
