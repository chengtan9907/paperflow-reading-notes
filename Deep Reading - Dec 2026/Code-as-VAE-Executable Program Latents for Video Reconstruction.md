---
user_id: "cheng tan"
paper_id: 24875
arxiv_id: "2612.22347v1"
title: "Code-as-VAE: Executable Program Latents for Video Reconstruction"
publish_date: "2026-12-14"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.22347v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.22347v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-19T23:00:35"
---
# Code-as-VAE: Executable Program Latents for Video Reconstruction

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：code-as-video · executable program · video reconstruction · vision-language agent

## 一句话总结

Code-as-VAE 将真实视频表示为可由固定确定性 YUV 解释器执行的视觉程序（高层符号规划加低层宏块搜索），并用 Qwen3.5-9B 视觉语言 agent 通过 SFT 与 GRPO 学习生成这种程序 latent，以在人类可读、可解释/可局部编辑的程序表示与高保真视频重建之间探索新折中。

## 摘要

> 论文针对视频表示中的两难：code-as-video 用 agent 编写 3D 场景脚本，具显式结构和细粒度时空控制，但因几何与程序化着色简化而真实感不足；H.264/HEVC/AV1、神经视频压缩和 latent video autoencoder 能高保真重建，却输出不透明码流或黑盒连续张量，缺乏人类可读性和严格局部编辑能力。受 latent video diffusion 先训练编码-重建模型再构建下游能力的启发，作者提出 Code-as-VAE，主张首次把由固定确定性 YUV 解释器执行的可执行视觉程序作为真实视频的 latent。方法将紧凑符号规划与低层块搜索解耦，并用 SFT 后接 GRPO（以可验证执行奖励）训练开源视觉语言 agent Qwen3.5-9B。

Q1: 这篇论文试图解决什么问题？

1. 表征两难：已有 code-as-video 让 agent 编写 3D 场景脚本，优点是对象、相机和场景布局显式可读、可细粒度控制；但脚本依赖简化几何与程序化 shader，与自然视频相比存在明显 realism gap。相反，H.264/HEVC/AV1、神经视频压缩和 latent video autoencoder 在 rate-distortion 或感知质量上很强，却把像素流编码成不可读码流或黑盒连续张量，人类无法直接理解，也难以严格局部编辑。论文试图解决的不是单一码率问题，而是“高保真重建—透明可读—局部可编辑—紧凑”的兼容问题。
2. 训练与生成侧难点：若让视觉语言模型直接输出稠密运动矢量或大块纹理，会 token-inefficient 且容易产生语法错误。因此论文把高层结构规划与低层像素搜索解耦（合理推断：这是受限 token 预算与程序可执行性共同驱动的关键设计）。
3. 核心研究问题：能否让开源视觉语言 agent 只产生紧凑符号计划（片段称 64 帧约 2 KB），再由确定性 YUV 解释器/realizer 执行低层操作，在可验证执行奖励下重建真实视频，并形成可复用的 video latent？
4. 关键假设与范围：视频被表示成平面 YUV 4:2:0 帧，以 16×16 宏块为局部操作单元；帧间参考、可选全局 affine/blur/gain、块运动/亮度偏移开关与 refresh 像素块足以覆盖自然视频；程序序列化大小与重建误差可定义 rate-distortion；可选 byte budget B 用于控制码率。
5. 边界与批判：从现有片段未见概率先验、ELBO 或采样生成实验，“VAE”更像 codec/autoencoder 的类比，是否严格变分自编码器需核对；人类可读性和局部可编辑性未被定量验证；85.8% 程序预算实际落在刷新像素块上，说明高层语义可读不等于字节级符号化；实验片段只明确显示与 h264lite 的比较，尚不足以支撑对现代 codec 或扩散模型的全面优越性判断。

Q2: 有哪些相关研究？

1. Code-as-video / 程序化视觉生成：近期工作让 agent 编写脚本生成 3D 场景，把对象、相机和场景布局显式写成代码，可解释且可细粒度控制；局限是脚本依赖简化几何与程序化 shader，和自然视频相比存在明显 realism gap。本文把问题从“用代码生成合成场景”推进到“用可执行代码表达真实视频”。
2. 传统与神经视频编码：H.264、HEVC、AV1 等混合编码器以及神经视频压缩、latent video autoencoder 在 rate-distortion 或感知质量上很强，但码流或连续 latent 不透明，人类无法直接阅读，也难以做严格局部编辑。
3. Latent video diffusion 与“先表征后能力”：Blattmann et al. 2023、Yang et al. 2025、Tencent Hunyuan Foundation Model Team 2025、Wang et al. 2026a 等先训练编码-重建模型，再在 latent 上构建生成能力；本文借用这一 foundational representation 思路，但用可解释程序替代黑盒 latent。
4. Agentic VLM 与强化学习：Qwen3.5-9B 作为开源视觉语言 agent；SFT 学习程序/工具轨迹，GRPO（Shao et al. 2024）用执行可验证奖励优化策略；还引用多轮 ReAct 轨迹、工具调用以及高低层规划解耦（Yu et al. 2026d）等工作。
5. 与本文关系：本文横跨 code-as-video 与 video codec，把 agent 当作高层 planner、把确定性 YUV 解释器和宏块搜索当作低层 realizer/decoder；与高压缩率神经编解码器是路线竞争而非单纯增量。

Q3: 论文如何解决这个问题？

1. 可执行程序表示：把视频写成轻量逐帧操作序列 π_sym = {p_t}_{t=0}^{T-1}，其中每个 p_t = (s_t, θ_globt, ω_t, c_t)。s_t 指定参考源，θ_globt 是可选全局 affine/blur/gain 参数，ω_t 是启用块运动与亮度偏移的二进制标志，c_t 是 refresh 块数。片段称 64 帧计划约 2 KB。片段还出现 shared JPEG atlas A 和 commit，但它们在序列化/刷新中的完整接口未被检索片段完整展示，需核对。
2. 确定性 realizer：给定帧 X 与可选 byte budget B，realizer R(π_sym, X) 在每个 16×16 宏块 b 上，于局部搜索半径 r=20 内寻找最小化亮度 SAD 的整数位移 v_b*，并加入位移惩罚 λ_mv=4；随后拟合亮度偏移等低层参数。这样 VLM 只做紧凑结构规划，稠密运动矢量与纹理选择由搜索器承担，避免直接生成稠密数组的高 token 与语法错误问题。
3. 解释器执行：程序由固定确定性 YUV 解释器执行；片段提到宏块级 refresh mask M_t ∈ {0,1}^{(H/16)×(W/16)}，并广播到 YUV 平面；帧间参考满足因果 DAG 关系 r_t < t，再串联全局和局部操作。码率与失真直接由序列化程序大小和重建误差衡量。
4. Agent 训练：以开源 Qwen3.5-9B 为策略模型，先做 SFT，再用 GRPO 做强化学习。SFT 片段提到 2,888 条 rendered synthetic plans 与 30,528 条重放的 multi-turn ReAct 工具轨迹；完整数据配比和筛选规则未显示。GRPO 使用执行器/结果奖励（片段称 mean ORM reward）和 rate-distortion score 等可验证信号，训练 466 步时保持 1.00 structural integrity，KL 约束在 0.0165–0.0465。
5. 目标与协议：高层符号计划与低层搜索解耦，使程序既紧凑又可执行；训练时在重建质量、程序大小/压缩率与结构有效性之间权衡。需要注意，片段中 R(π_sym, X) 的 X 定义不完整：必须核对解码端是否只能使用已解码历史与共享 atlas，否则可能存在把原始帧信息带入解码流程的协议风险。

Q4: 论文做了哪些实验？

1. 数据与切分：训练语料来自 8 个视频数据集——ActivityNetQA、Breakfast、Charades-STA、HMDB51、Kinetics-700、QVHighlight、Something-Something v2、UCF101。作者用确定性搜索编码器在多组 rate-distortion 配置下生成 81,972 个 ground-truth real-clip programs，并按视频级严格切分为 6,200 个训练 clip、346 个验证 clip、285 个 out-of-distribution 验证 clip；OOD 设计为留出 Charades-STA 与 QVHighlight 中 15% 的 8 帧短片段。
2. 训练与对照：比较 SFT 与 SFT 后接 GRPO 的单次重建表现；报告 mean/median PSNR、mean ORM reward、rate-distortion score、压缩率、程序大小等指标。片段还显示训练数据包含 2,888 条 synthetic plans 与 30,528 条重放 multi-turn ReAct 轨迹。
3. 定量评测：在 8 个评估数据集共 6,831 个 clip 上报告 median BD-rate，与 lightweight h264lite 比较；片段还给出约 0.69 bpp 下 28.06–39.80 dB median PSNR 的范围，以及 GRPO 在动态验证片段上的逐 clip 增益。
4. 消融：测试 refresh threshold（Figure 5(a)），并在 τ=4…2048 范围内比较 max-error macroblock selection 与 sum-error selection；还分析预算构成（刷新像素块、运动矢量、容器元数据分别占多少程序字节）。
5. 定性：用 41–64 帧、5.1–8.0 秒的未见验证视频，每隔 16 帧均匀采样展示 Original、SFT、GRPO 的 filmstrip，观察运动、场景切换、面部与手物边界等细节。
6. 证据边界：现有片段明确显示的强 baseline 只有 h264lite；未见与 HEVC/AV1、完整神经视频编解码器、latent video diffusion 的直接比较，也未见 FVD/LPIPS 等感知指标或人类可读性/编辑性实验。

Q5: 发现了什么实验现象？

1. GRPO 相对 SFT 的单次重建质量提升：mean PSNR 从 37.38 dB 升到 38.38 dB（+1.01 dB），median PSNR 从 38.57 dB 升到 39.50 dB（+0.93 dB）；mean ORM reward 从 1.13 升到 1.53（约 +35%），mean rate-distortion score 从 −18.45 到 −18.39（改善幅度很小）。这组数字说明质量/奖励提升并非完全转化为 RD 分数提升，存在明显的率失真权衡。
2. 程序大小与码率出现反向张力：上述提升伴随平均程序大小从 122.4 KB 增至 144.1 KB（约 +17.7%），平均压缩率报为 283.0×。另有图注片段称 compression ratio 提升 15%；这与程序体积增大在直观上不一致，可能来自不同实验设置、不同指标定义或不同基线，需核对原文。
3. 动态片段收益远大于平均值：GRPO 在 challenging dynamic clips 上更有效地分配 refresh capacity，报告 ActivityNetQA 从 21.40 到 30.40 dB（+9.00 dB）、Something-Something v2 从 36.56 到 40.89 dB（+4.33 dB）、Charades-STA 从 33.24 到 37.43 dB（+4.19 dB），跨四个数据集动态验证案例的逐 clip PSNR 增益为 +3.74 到 +9.00 dB。合理推断：SFT 的主要短板是高层时间规划和刷新预算分配，而不是低层搜索本身。
4. 定性 filmstrip 中，SFT 在快速运动或场景切换下频繁出现 temporal ghosting 和 block artifacts；GRPO 抑制这些现象，并恢复更清晰的面部细节、手物边界和背景结构。该观察来自作者展示的 16 帧抽样，不能替代整体分布统计。
5. 程序预算结构揭示“可读性”的真实层级：图注片段报告程序字节中约 85.8% 用于 refreshed pixel blocks，9.9% 用于 16×16 motion vectors，容器元数据仅 0.7%。这意味着高层计划可能可读，但绝大多数字节仍是像素块数据；人类可读性和局部可编辑性需要区分“符号计划层”和“像素载荷层”。
6. RL 稳定性：GRPO 训练 466 步，保持 1.00 structural integrity，KL 在 0.0165–0.0465 内有界，说明策略没有因执行奖励而快速破坏程序语法/可执行性。这是正向结果，但片段未报告奖励攻击、长度偏置或失败采样的比例。
7. 消融趋势：在 refresh threshold 扫描中，max-error macroblock selection 在 τ=4 到 2048 范围内持续优于 sum-error selection；片段后续指标区间被截断，不能完整引用。该结果支持“优先刷新误差最大宏块”的策略，但其对码率和感知质量的影响仍需结合完整数据判断。
8. 跨数据集结果：在 8 个数据集共 6,831 个 clip 上，Code-as-VAE 的 median BD-rate consistent 地优于 lightweight h264lite；但 h264lite 是轻量 baseline，因此不能据此推断其优于现代完整 codec。片段还出现 window drift 并额外增加 3.73 KB 的失败模式描述，上下文被截断，推测与滑窗/流式执行中的时间漂移有关，需回原文确认。

Q6: 有什么可以进一步探索的点？

1. 从重建走向可验证的局部编辑与生成：论文把“strictly localized editability”作为卖点，但现有片段没有编辑实验。可进一步设计 object/camera/lighting 级程序编辑、局部替换、时序一致性评估和用户研究，验证“改代码即改视频”的细粒度控制是否真实成立。
2. 与 latent video diffusion 结合：当前工作主要是编码-重建模型，可作为 latent diffusion 的第一阶段。可研究在程序空间训练扩散/自回归先验，把可执行代码既当压缩 latent 又当可控生成接口；这也能检验 Code-as-VAE 是否具备真正的生成式 latent 价值。
3. 强化学习和奖励设计：可探索更细的过程奖励、语法/可执行性约束、byte budget 硬约束、rate-distortion 与感知质量联合奖励、长程 credit assignment，以及针对 reward hacking、程序长度膨胀和刷新预算过度分配的防护。多轮 ReAct 工具轨迹与 GRPO 的结合值得系统研究。
4. 表示能力扩展：当前操作以 YUV 4:2:0、16×16 宏块、全局 affine/blur/gain、块运动/亮度偏移和 refresh 像素块为主。可引入对象级、层级化、相机/光照/遮挡感知基元，降低对 85.8% 刷新像素块的依赖；也可研究更紧凑的纹理表示或 shared atlas 的自适应更新。
5. 强基线与评价体系：需要与 HEVC/AV1、完整神经视频压缩、latent autoencoder 和视频扩散模型比较；除 PSNR/BD-rate 外加入 LPIPS、FVD、DISTS、时序一致性、计算成本和人类可读性/可编辑性指标。压缩率必须同时报告分辨率、帧数、像素格式和码率定义，避免跨设置误读。
6. 长视频、流式与鲁棒性：当前片段集中在 41–64 帧、5.1–8.0 秒的 clip，OOD 仅是 8 帧短片段。可研究长时漂移、滑窗执行、场景切换、遮挡、细碎纹理、文字和快速运动，以及 window drift 和额外字节开销的根因与修复。
7. 编码效率与系统化：局部搜索半径 r=20、逐宏块 SAD 搜索和程序生成的计算成本尚未在片段中体现；可研究并行搜索、学习型 realizer、快速运动估计、GPU/专用硬件实现和实时编码；同时明确 byte budget B 的强制方式与 rate-control 策略。
8. 理论与跨领域连接：可补足真正的概率 latent 表述（是否引入先验、变分下界、离散 code prior），从 rate-distortion 理论分析程序长度与重建误差的边界；也可把可执行程序 latent 用于机器人/世界模型、科学视频压缩、视频理解、训练数据蒸馏和可审计的视觉内容生产。

Q7: 总结一下论文的主要内容

一、问题定位：论文把“视频的基础表示”作为核心问题。现有两条路线各有明显缺口：code-as-video 用 agent 编写 3D 场景脚本，结构透明、对象和相机可控，但依赖简化几何与程序化 shader，真实感显著落后于自然视频；H.264/HEVC/AV1、神经视频压缩和 latent video autoencoder 能以较高 fidelity 重建自然视频，却将视频压成不透明码流或黑盒连续张量，缺乏人类可读性、可解释性和严格局部编辑能力。作者希望找到一种既是“代码”又能高保真重建真实视频的 latent representation，并把它放在“先构建表征，再构建下游能力”的 latent video diffusion 研究脉络中。
二、核心方法：Code-as-VAE 用由固定确定性 YUV 解释器执行的可执行视觉程序替代黑盒 latent。程序写成逐帧计划 π_sym = {p_t}，每帧 p_t = (s_t, θ_globt, ω_t, c_t)：s_t 指定参考源，θ_globt 可选全局 affine/blur/gain，ω_t 控制是否启用块运动/亮度偏移，c_t 给出 refresh 块数；64 帧计划约 2 KB。页面片段还提到 shared JPEG atlas A、commit、以宏块为单位的 refresh mask M_t 以及因果参考 DAG r_t < t，但完整序列化和解码接口未被完整展示。
为了不让视觉语言模型直接生成稠密运动矢量或大纹理数组，作者将高层结构规划与低层像素搜索解耦：模型只输出轻量符号计划；确定性 realizer 在每个 16×16 宏块、局部半径 r=20 内寻找使亮度 SAD 最小的整数位移，并施加 λ_mv=4 的位移惩罚，随后拟合亮度偏移等低层参数。码率和失真直接来自序列化程序大小与重建误差，可选 byte budget B 用于约束码率。
三、训练范式：使用开源 Qwen3.5-9B 视觉语言 agent，先做监督微调，再用 GRPO 强化学习。SFT 片段提到程序/渲染合成计划与重放的 multi-turn ReAct 工具轨迹（2,888 条 rendered synthetic plans、30,528 条轨迹）；GRPO 利用执行器可验证的结果奖励（mean ORM reward）和 rate-distortion score 优化策略，并受到 KL 约束。训练 466 步时 structural integrity 保持 1.00，KL 在 0.0165–0.0465 之间，显示强化学习没有破坏程序可执行性。
四、实验主线：作者从 ActivityNetQA、Breakfast、Charades-STA、HMDB51、Kinetics-700、QVHighlight、Something-Something v2 和 UCF101 八个数据集构建语料，用确定性搜索编码器生成 81,972 个 ground-truth real-clip programs，按视频级切分为 6,200 训练、346 验证、285 OOD 验证（OOD 为 Charades-STA 与 QVHighlight 中 15% 的 8 帧短片段）。核心比较是 SFT 与 GRPO：GRPO 将 mean PSNR 从 37.38 提升到 38.38 dB、median PSNR 从 38.57 提升到 39.50 dB，mean ORM reward 从 1.13 提升到 1.53；但平均程序大小从 122.4 KB 增至 144.1 KB，rate-distortion score 仅从 −18.45 小幅改善到 −18.39。动态验证片段上的增益远大于平均值，如 ActivityNetQA +9.00 dB、Something-Something v2 +4.33 dB、Charades-STA +4.19 dB；定性 filmstrip 显示 SFT 在快速运动和场景切换下出现 temporal ghosting 与 block artifacts，而 GRPO 能明显抑制，并恢复面部、手物边界和背景结构。
五、消融与发现：在 refresh threshold 扫描和 max-error 与 sum-error 宏块选择对比中，max-error 选择在 τ=4…2048 范围持续更好。程序预算的绝大部分（85.8%）用于刷新像素块，运动矢量占 9.9%，容器元数据仅 0.7%，说明程序的高层语义可读，但字节层面仍然以像素块载荷为主。跨 6,831 个 clip，median BD-rate 一致优于 lightweight h264lite；但这不是与完整现代 codec 的全面比较。
六、结论与边界：作者主张 Code-as-VAE 首次把可执行程序作为真实视频 latent，用确定性 YUV 解释器执行，并通过 SFT+GRPO 让开源 agent 学会生成高保真程序。当前证据支持“程序 latent 可行且 agent 的高层规划策略可通过 RL 显著改善动态重建”这一较弱结论；但“VAE”是否严格、程序的人类可读性和局部可编辑性、对现代 codec 与视频扩散模型的优势、长视频/流式场景（片段提到 window drift 与 3.73 KB 额外开销）以及感知指标和人类研究，都需要回到完整论文进一步核对。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与用户画像中的 agent 方向直接相关：开放视觉语言 agent Qwen3.5-9B 经 SFT+GRPO 生成可执行计划，并用确定性解释器的 verifiable execution reward 训练，适合观察 agentic codec 与工具式推理的设计。

## 基本信息

- 作者：Hongzhu Yi, Yujia Yang, Yuanxiang Wang, Tong Li, Zhenyu Guan, Tianyu Zong, Jiahuan Chen, Chenxi Bao, Tiankun Yang, Xinming Wang, Ruilin Gao, BingKang Shi, Zining Wang, Yibo Wang, Hao Liu, Jungang Xu
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CV
- 日期：2026-12-14
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.22347v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 retrieved_evidence 中 Abstract、Method、Results、Conclusion 的 34 个命中片段，并按 field_evidence_map 分配证据锚点；对 PDF 断行、截断和 OCR 噪声造成的定义缺口，已在各字段以“片段显示/合理推断/推测/待核对”标注。
