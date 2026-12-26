# On-Policy Distillation & Post-Training

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：On-Policy Distillation & Post-Training
- 方法：agent, ai-for-science, language, vision-language-model, reasoning, vision, optimization, vision-language
- 论文/报告：5 篇
- Minimalist Recursive Self-Improvement: Autonomous Strategy Evolution and Its Stability Limits
- Sumeru-4B: Pushing the Frontier of Scientific Reasoning at 4B Scale
- LoopDistill: Student-Aware Knowledge Distillation for Looped Language Models
- Nanbeige4.3-3B: Effective On-Policy Distillation for Strong Compact Agents
- DIGE: Granularity-Decoupled On-Policy Distillation for Reasoning Tasks
- 画像/前沿：该主题来自当前精读论文与研究画像的交集，供 Wiki 可视化和后续检索使用。
<!-- paperflow-topic-summary:end -->

<!-- paperflow:e001678c0184ddb7 -->
## Minimalist Recursive Self-Improvement: Autonomous Strategy Evolution and Its Stability Limits

[[Deep Reading - Dec 2026/Minimalist Recursive Self-Improvement-Autonomous Strategy Evolution and Its Stability Limits|Deep Reading]]

[https://arxiv.org/pdf/2612.07676](https://arxiv.org/pdf/2612.07676)

- **一、论证主线。论文的起点不是极简主义，而是一个被精心建起来的复杂系统。作者先按当代主流配方构造 ScafRSI：每个问题扩展四个相互竞争的候选动作，用双样本轨迹过滤把关，引入参考解，做胜者回放，并按验证集贪心选择 checkpoint；基座是 Qwen2.5-Math-1.5B Base，语料是固定的、以 K12 为主的数学题库，三个随机种子跑 22 代。结果是平滑、无崩塌的提升——从工程角度看这套系统“成功”了。但两条负结果同时出现：边际收益在训练后半程明显收窄，终端精度明显低于官方 instruction-tuned 模型。作者没有停在调参上，而是去做分布层面的审计：全词表精确 Shannon 熵在第 1 代短暂上升后，从初始化的 0.424 nats 一路收缩到第 22 代均值 0.080 nats。这就把“曲线饱和”从一个现象变成了一个机制假设——自训练的瓶颈不是没有数据，而是策略分布塌缩导致采样不再提供新信息。

二、技术主线的反转。沿着这个假设，作者做了方向相反的事：不是继续加脚手架，而是把整套脚手架一次性拆掉。MinRSI 只保留四件东西：直接从基座自采样（无监督热启动）、二元答案校验作为唯一奖励（无学习型奖励模型、无蒸馏）、rank-32 LoRA（无全参数优化）、Dr. GRPO 作为优化器。检查点记为 R0–R15，R0 就是共享的 M0，因此两条路线可以逐代对齐。三个种子下，MinRSI 用约 ScafRSI 报告 native accelerator-hours 的十分之一追平其终端平均准确率，并在第 15 代后反超；单条纯文本 lineage 全程不到 30 A100-hours。片段中的算力明细可做一致性校验：三条 Text-RSI 的 R0–R5 共享前缀分别是 10.55、10.43、10.54 A100-hours，且论文明确提示共享前缀不可跨行相加、项目唯一总耗时需去重；按每 5–6 代约 10.5 A100-hours 外推，R15 约 30 A100-hours，与摘要自洽。

三、两个关于“必要性”的消融。其一是采样：均匀采样就...**

<!-- paperflow:f3a2ca1509f1bbd7 -->
## Sumeru-4B: Pushing the Frontier of Scientific Reasoning at 4B Scale

[[Deep Reading - Dec 2026/Sumeru-4B-Pushing the Frontier of Scientific Reasoning at 4B Scale|Deep Reading]]

[https://arxiv.org/pdf/2612.22238v1](https://arxiv.org/pdf/2612.22238v1)

- **一、研究问题与动机：论文从“前沿科学推理仍集中在百亿参数以上模型”切入，指出 4B 级紧凑模型在长链演绎和跨学科问题上明显落后；但科学研究工作流会反复调用模型检查推导、验证计算、调试科学代码，需要低延迟、低单次成本和本地部署能力，因此紧凑模型的技术上界本身值得推进。作者给出的现状证据是：在 FrontierScience-Olympiad 上，Qwen3.5-4B 仅 42.0%，VibeThinker-3B 为 38.0%，DASD-4B-Thinking 为 34.0%。
二、两个后训练瓶颈：第一，标准管线先用 SFT 建立推理先验，但强推理数据会让输出分布急剧集中、熵下降，随后从低熵模型启动领域 RL 时探索受限；第二，用领域专门化教师做多教师 on-policy distillation（MOPD）时，教师的域外弱行为会迁移给学生，损害其他学科。论文还指出，教师在一个领域内的平均分可能掩盖它对具体题目的强项，因此简单按领域分配教师并不够。
三、方法主线：作者先对数学证明做 SFT，得到推理强但低熵的 proof-SFT 模型；不直接在这个模型上做 RL，而是把它冻结为教师，从 Qwen3.5-4B 基座出发做 entropy-regularized on-policy distillation（ER-OPD）。ER-OPD 在学生 on-policy 采样上同时做教师蒸馏和对 top-k 主桶、tail 桶的熵正则，目标是在传递严格演绎行为的同时保留预测不确定性。ER-OPD 后的学生作为共享初始化，分别训练数学、物理、化生和科学编程四个 4B 领域 RL 教师；四个教师共享架构和词表。化生教师使用内部化生语料上的 rubric-based RL，每题带参考答案和 10 分制单准则或分析型 rubric，语料用 π_exp 过滤。最后，作者用 MOPD 把这些教师合并成一个稠密 4B 学生，并在合并前测量教师对具体问题的经验强项，把 prompt 匹配给更擅长的教师，以组合互补专长、限制域外弱点迁移。
四、实验主线：评测覆盖 8 个科学基准（FrontierSc...**

<!-- paperflow:4b2b566dc6ef2d07 -->
## LoopDistill: Student-Aware Knowledge Distillation for Looped Language Models

[[Deep Reading - Dec 2026/LoopDistill-Student-Aware Knowledge Distillation for Looped Language Models|Deep Reading]]

[https://arxiv.org/pdf/2612.12385v1](https://arxiv.org/pdf/2612.12385v1)

- **一、问题主线。LoopLM 通过反复应用共享 Transformer 块来增加有效深度，在不按比例增加参数的情况下提升推理能力。知识蒸馏被视为把小模型推理能力拉近大模型的重要手段，但常规蒸馏默认学生只有一个输出流：教师生成一条 CoT 轨迹，学生统一学习这条轨迹。LoopLM 不是这种结构。同一 token 位置在不同循环深度有不同读出，可能产生不同长度、不同结构的推理轨迹；一条教师轨迹很难对所有循环都合适，而只训练最终读出又会让中间循环缺少直接推理监督。论文的核心问题因此是：如何为循环学生的不同计算深度构造合适监督，并在共享参数下协调多个深度目标。
二、方法主线。LoopDistill 由三个部件组成。第一是深度特定轨迹适配：对每个训练问题，在选定的递归深度生成学生自己的轨迹，让教师改写，再用验证流程筛选可接受的改写，作为该深度的监督目标。这样目标既来自学生实际会访问的状态，又经过教师纠正，保留了该深度的推理长度与结构。第二是多循环监督：对多个被选深度同时施加各自的 next-token 损失，而不是只监督最终读出。第三是最终循环锚定的梯度对齐：由于所有循环共享同一组参数，不同深度的损失可能互相干扰；方法用最终循环目标作为锚点，约束中间循环的更新方向，以保持最终读出的优化方向。形式上，每个深度 r 的读出为 pθ^(r)(·|z1:ℓ)=softmax(lmhead(hℓ^(r)))，对应损失为 L_r(θ)=-E[1/|ỹ^(r)| Σ log pθ^(r)(ỹ_t^(r)|x,ỹ_<t^(r))]；总目标由多个深度损失与对齐项组成，具体加权与对齐算子在给定片段中未完整给出。
三、实验主线。学生为 Ouro-2.6B-Base，教师为 Qwen3-30B-A3B 与 gpt-oss-20B。数学训练数据为 DAPO-Math-8k-Stratified 的 7,500 题训练集与 500 题验证集；代码训练数据为 KoDCode-Light-RL-10k 的 10,000 题。评测包括 AIME24、AIME25、AIME26、OlympiadBench OE_TO...**

<!-- paperflow:4b8df56af1dcaf28 -->
## Nanbeige4.3-3B: Effective On-Policy Distillation for Strong Compact Agents

[[Deep Reading - Dec 2026/Nanbeige4.3-3B-Effective On-Policy Distillation for Strong Compact Agents|Deep Reading]]

[https://arxiv.org/pdf/2612.22025v1](https://arxiv.org/pdf/2612.22025v1)

- **【论文定位】这篇论文是一份模型技术报告，核心命题是：在 3B 非 embedding 参数的紧凑规模上，跨规模 on-policy distillation（OPD）可以显著增强长程、多轮 agentic 能力，并在部分场景超过更大模型。作者以 Nanbeige4.2-3B 为初始化，构建 Nanbeige4.3-3B；模型基于 Looped Transformer 架构（摘要抽取文本中写作 Looped Transformer2026，按上下文理解为架构名，原文为准）。

【动机】既有后训练范式通常是：共享 backbone 经过预训练、mid-training、SFT 后，训练同参数规模的领域专家，再通过 OPD 合并为统一模型。该范式能合并多领域技能，但同规模教师的能力上限会封顶学生，难以支撑复杂、长程的 agent 任务。论文因此把教师换成同家族 33B 的 Nanbeige4.3-33B，并同时改造 OPD 目标和数据策划，试图回答两个问题：跨规模同家族教师能否解锁更大 OPD 收益，以及数据与目标如何配合完成能力迁移。

【方法主线】1）数据策划：将长轨迹切成 prefix；做 hybrid-thinking mixing，覆盖 thinking 与非 thinking 行为，并在 cross-mode 中移除历史 reasoning_content、要求模型生成新的推理；对关键决策、困难轮次和学生错误上采样；对 intra-turn 与 inter-turn repetition 做切片处理；通过 capability-aware sampling 保留高价值前缀；过滤教师监督不可靠或提升空间有限的轮次。2）Reward-Weighted OPD：把 dense token-level 蒸馏与在 student-generated turns 上的 RL 目标结合，使用响应级、batch-normalized 的奖励权重，把更新集中到学生更需向教师学习的响应上。3）流程定位：OPD 位于 SFT 与 RL 之间，既产生独立收益，也为后续 online RL...**

<!-- paperflow:3c0b7222766d3d48 -->
## DIGE: Granularity-Decoupled On-Policy Distillation for Reasoning Tasks

[[Deep Reading - Dec 2026/DIGE-Granularity-Decoupled On-Policy Distillation for Reasoning Tasks|Deep Reading]]

[https://arxiv.org/pdf/2612.20878v1](https://arxiv.org/pdf/2612.20878v1)

- **一、研究问题
论文聚焦 reasoning tasks 的 on-policy post-training。On-policy distillation（OPD）在 student-generated rollouts 上训练，能够缓解 exposure bias，并提供 dense token-level teacher supervision；但教师信号以 student prefix 为条件，只约束局部 next-token distribution，无法直接告诉学生“前面的中间决策如何影响最终答案”。现有 privileged OPD 方法在训练中引入额外信息（本文使用 ground-truth answer），但通常把异质信号混在一起，并以同一粒度优化，导致两类失真：token-level optimization 保留细粒度模仿，却把信息信用局部化到孤立的 answer-correlated tokens；step-level aggregation 保留语义单元，却把 token-specific imitation 稀释到 scaffolding tokens 上。作者把这一矛盾称为 granularity dilemma（Figure 1）。
二、方法主线
DIGE 是两阶段框架。Stage I 使用 ground-truth answer 作为 privileged information，将 privileged distillation signal 分解为 imitation signal 与 information signal。模仿信号刻画 student 与 teacher 的分布差异，在 token level 优化；检索片段显示其期望与 reverse KL divergence 相关，形式为 −D_KL(πθold(·|c_t)∥πT(·|c_t))，最大化该期望相当于最小化 reverse KL（合理推断）。信息信号由 privileged-versus-unprivileged teacher contrast 定义，衡量每个...**

# Multimodal Models & Visual Reasoning

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：Multimodal Models & Visual Reasoning
- 方法：agent, generation, reasoning, multimodal-learning, multimodal-reasoning, deep-learning, gui-agent, cross-modal
- 论文/报告：4 篇
- Learning to Act from Unified Visual Experience
- VLX-Decide: A System One Model for Multimodal Agents across Digital and Physical Environments
- Unlocking Global Latent Workspaces at Scale for Naturalistic Multimodal Datasets
- Numbers Matter: Rethinking Numerical Reasoning for CAD Generation
- 画像/前沿：该主题来自当前精读论文与研究画像的交集，供 Wiki 可视化和后续检索使用。
<!-- paperflow-topic-summary:end -->

<!-- paperflow:ee7a9565776366d2 -->
## Learning to Act from Unified Visual Experience

[[Deep Reading - Dec 2026/Learning to Act from Unified Visual Experience|Deep Reading]]

[https://arxiv.org/pdf/2612.13253v1](https://arxiv.org/pdf/2612.13253v1)

- **一、论文定位与核心主张。论文研究的是机器人视觉运动控制中“如何把异构视觉经验统一进策略”的问题，而不是再设计一个单一视觉条件的策略模块。其核心主张是：自然语言接口紧凑但依赖文本标注，场景几何与交互动力学往往隐式；视觉经验本身携带这些信息，但现有方法把示范、执行历史、目标图像、视频预测等固定为不同角色，割裂了经验积累。作者因此把任务条件与状态条件统一到视觉接口上，并假设在统一视觉接口上监督目标动作预测，可以诱导跨信息源、跨条件角色、跨具身迁移的交互表征。
二、统一视觉经验接口。决策时，所有任务相关视觉输入被序列化为 sequential visual experience stream，包含三类元素：主要时序经验，可以来自独立示范片段、正在进行的执行历史或二者组合；可选附加图像上下文，例如目标图像、深度图、视触觉读数；当前相机观测。所有元素通过同一视觉通路处理，不使用角色特定编码器，也不需要上下文动作标签。某个片段的角色由它与目标动作的配对关系以及序列位置隐式定义。
三、VET 方法。Visual Experience Transformer 采用共享逐帧 DINO 编码、因果时序聚合和流式 KV 缓存。共享 DINO 编码把每帧转成 patch token；因果时序聚合保证当前观测只访问先前上下文，适配在线执行；流式 KV 缓存避免重复编码历史。预训练、后训练和部署共享动作预测目标，因此视觉经验可以直接累积为策略骨干，而不是先训练视觉再拼接动作头。推理时可以灵活组合示范、历史、目标图像、深度或视触觉。
四、经验预训练与表示迁移。论文在 VITRA 上继续预训练 DINOv3-ViT-L，数据包含 1,222,918 个 episode、295.48 小时 egocentric manipulation 视频，并带重建的 3D MANO 手部轨迹。遵循 HumanEgo 做时间平滑，把拇指-食指对重定向为虚拟平行夹爪，提取 SE(3) 末端执行器位姿和归一化抓取标量 g∈[0,1]。patch-to-action 敏感度图显示，经验预训练表征在 in-domain VIT...**

<!-- paperflow:c50407490d1063fc -->
## VLX-Decide: A System One Model for Multimodal Agents across Digital and Physical Environments

[[Deep Reading - Dec 2026/VLX-Decide-A System One Model for Multimodal Agents across Digital and Physical Environments|Deep Reading]]

[https://arxiv.org/pdf/2612.11416v2](https://arxiv.org/pdf/2612.11416v2)

- **一、论文要解决的问题
这篇论文从一个很具体的接口问题切入：多模态智能体在数字与物理环境中会反复面对“从若干备选中选一个”的局面，例如点哪个界面元素、走哪条可行轨迹、事件落在哪个时间区间。主流做法让多模态大模型生成自由文本，再由外部智能体解析并映射回环境。论文认为这条路径有三个问题：输出形态与结构化候选不匹配；文本指代需要额外 grounding，容易映射错误；自由文本几乎不携带竞争候选之间的相对可信度，难以支持阈值、验证和多步决策。

二、核心主张
作者提出 VLX-Decide，把这类局部决策重新表述为：给定观察、指令和有限候选集合，单次前向输出候选上的概率分布。他们把模型定位为 System 1，即 direct decision inference，强调快速、直接、可接口化，而不是思维链或搜索式的 System 2。这个定位有两层含义：一是计算上追求单次前向；二是接口上把决策从“生成文本”变成“对候选打分”。

三、方法主线
模型的核心组件是 Mixture of Readouts（MoR）。摘要可辨识的信息显示，MoR 结合两类读出：其一是 answer-code prediction，即把候选映射为答案代码，用语言模型输出头在代码 token 上得到概率；其二是候选匹配读出，把最终查询状态与每个候选的池化表示进行匹配。一个可学习的门控把两类信号融合。这样做的直觉是：answer-code 读出复用预训练语言先验，适合少候选和常见标签；候选匹配读出直接比较内容，适合多候选和细粒度 grounding。二者互补，门控决定何时依赖哪一路。

四、接口设计
每个候选带稳定标识符，模型输出的分数与标识符对齐，外部智能体无需解析自由文本即可把分数回连到原始对象、区间或轨迹。论文进一步强调，决策接口把观察模态与候选形式解耦：同一段视频可以支持时间区间候选，也可以支持轨迹候选；同一模型可以服务屏幕元素选择和机器人运动选择。这是比单一任务准确率更有一般性的设计主张。

五、训练主线
训练使用 2B 与 27B 两个规模，数据包含来自 24 个多模态数据集的决策与 grounde...**

<!-- paperflow:0b87b4777d86567b -->
## Unlocking Global Latent Workspaces at Scale for Naturalistic Multimodal Datasets

[[Deep Reading - Dec 2026/Unlocking Global Latent Workspaces at Scale for Naturalistic Multimodal Datasets|Deep Reading]]

[https://arxiv.org/pdf/2612.13190v1](https://arxiv.org/pdf/2612.13190v1)

- **1. 论文定位
这是一篇以评测与规模化验证为核心的架构论文，而不是单纯提出新模块。它把 VanRullen & Kanai（2021）提出的 Global Latent Workspace（GLW）从相对小规模、同质专家的演示，推进到 ImageNet 规模、五个冻结异构专家、四类异质任务的系统 benchmark，并试图回答两个问题：GLW 能否在自然主义多模态数据上成立；联合学习多个翻译方向是否会牺牲单方向性能。

2. 背景主线
GLW 的思想来自全局工作区理论：多个专门处理器不直接两两通信，而是把信息写入一个容量有限的共享工作区，再由需要的一方读取。工程上，这被实现为“冻结专家 + 可学习适配器 + 共享潜空间 + 方向翻译”。既有工作已经展示有限配对监督下的多模态学习、跨模态 RL 策略迁移、输入损坏鲁棒性与选择策略迁移，但缺少大规模、异构专家、多任务并行的评估。

3. 方法主线
作者接入五个冻结专家，覆盖视觉、语言与符号模态；不同维度的专家输出经 learned adapters 投到共享 workspace（片段显示 1,024 维）；再从 workspace 翻译到目标专家空间，完成分类、类条件生成、文生图与图像描述。训练只更新适配器、workspace 读写与翻译模块，专家保持冻结。关键对照是“联合多方向 GLW” vs “每个方向单独训练的 unidirectional baselines”，以及 architecture-matched 分类器、专用 captioning 基线、MUNI/FlowBind 等共享潜空间方法。

4. 实验主线
Benchmark 覆盖四个任务：(a) ImageNet 分类，用 linear probe 或 matched MLP 读取 workspace；(b) 空间可控的类条件图像生成，考察布局/位置信息是否被保留；(c) 文生图，考察文本到视觉的跨模态生成；(d) 图像描述，考察视觉到语言的翻译。作者还比较了符号视图的两种处理、probe 容量、定性 gallery，并提及推理 FLOPs 比较。具体数值在...**

<!-- paperflow:36db1a72cbe61fc9 -->
## Numbers Matter: Rethinking Numerical Reasoning for CAD Generation

[[Deep Reading - Dec 2026/Numbers Matter-Rethinking Numerical Reasoning for CAD Generation|Deep Reading]]

[https://arxiv.org/pdf/2612.23178v2](https://arxiv.org/pdf/2612.23178v2)

- **1. 论证主线：论文从一个看似简单但常被忽略的事实出发——CAD 生成不只是“选对操作”，还要“给对数值”。现有图像到 CAD 方法主要关注操作规划，把数值参数当普通文本 token 预测；但 CAD 数值连续、有位值，并且工作平面原点、草图坐标、半径、拉伸深度等参数在空间上彼此依赖，共同定义最终三维形状。因此，常规 token 级监督无法充分表达数值邻近性与参数间结构，小数值误差可能导致切口错位、孔洞缺失、方向或长宽比错误，甚至程序不可执行。
2. 方法主线：NumCAD 同时处理“单个数值内部”和“参数之间”两层结构。首先，Numeric Structure-Aware Loss 用 digit-wise interval distances 把数值邻近性和位值信息注入 token 级监督，使数值监督不再只是离散 token 匹配。其次，Numeric Blueprint 在规范坐标系中建立每个构造步骤的粗粒度空间布局，作为从操作规划到精确参数生成的中间引导；图 6 片段显示粗构造计划会被逐步细化为空间 grounded 的数值描述。最后，利用 CAD 程序可执行性进行 geometry-feedback-guided self-distillation：生成候选构造轨迹，用几何验证筛选高质量轨迹，再把其蒸馏回模型，使推理阶段不必额外采样或验证。
3. 实验主线：论文使用 DeepCAD 标准划分，并引入 CAD-Recode（约 100 万样本）与 Fusion360 扩充训练；在 DeepCAD 与 Fusion360 测试集上，以 mean CD、median CD、volumetric IoU 与 Invalidity Ratio 为主要指标，并辅以构造序列匹配和蓝图–代码一致性分析。NumCAD 只使用单张 RGB 图像，却与多视角或点云条件方法比较。可见片段显示：DeepCAD 上表现为有竞争力，组合数据训练进一步提升；Fusion360 上取得最低已报告 median CD 与最高 IoU；三个 backbone 在补充表中均获得 CD、IoU、IR...**

# Reward Models & Reinforcement Learning

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：Reward Models & Reinforcement Learning
- 方法：agent, reinforcement-learning, deep-learning, stat-ml, stat-me
- 论文/报告：6 篇
- PaRe: Pareto Frontier Snapshot-Based Resampling for Efficient Agent RL
- Do Empathy Rewards Reflect Real Users?
- Which Way Does the Bias Go? The Implied Objectives of Reward-Dependent Sampling in RLVR
- Making Self-Play Generalize for LLM Recursive Self-Improvement
- PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning
- Semi-Privileged Critics for Real-World RL
- 画像/前沿：该主题来自当前精读论文与研究画像的交集，供 Wiki 可视化和后续检索使用。
<!-- paperflow-topic-summary:end -->

<!-- paperflow:e297e20dae600142 -->
## PaRe: Pareto Frontier Snapshot-Based Resampling for Efficient Agent RL

[[Deep Reading - Dec 2026/PaRe-Pareto Frontier Snapshot-Based Resampling for Efficient Agent RL|Deep Reading]]

[https://arxiv.org/pdf/2612.07066](https://arxiv.org/pdf/2612.07066)

- **一、论文定位
这篇论文的论证主线可以概括为：长时程工具智能体的 RL 成本主要不是单次前向，而是多轮工具调用和重复前缀执行；轨迹级 advantage 又把不同轮次的学习信号平均化；因此应在轨迹中间状态层面分配计算，优先从接近能力边界的前沿快照继续探索。PaRe 的具体做法是：先完整 rollout 并记录工作区快照和准则级进展；用组内准则熵加权残差选出 frontier snapshot；恢复快照，保留原前缀上下文，只重采样后缀并只对新后缀计算损失；用 full-rollout step 与 snapshot-resampling step 交替的 paired schedule 训练；与 GRPO 在相同总 rollout 量下比较。

二、问题链条
论文先指出长时程、多轮工具使用智能体的推理与工具执行成本很高；随后指出现有轨迹级 RL 把同一个 advantage 分配给轨迹内所有 token，忽略各轮在信息获取和任务推进上的差异；再指出均匀分配 rollout 计算会把资源花在常规、低信息量步骤上。与 tree-based rollout 的 prefix sharing 和 AgentCollab 的推理时协作相比，PaRe 选择在 RL 训练中识别“值得重新开始”的中间状态，并在轨迹大幅分叉前重采样。这个动机链条清晰，但“并非所有步骤同等重要”在可见文本中主要是设计假设，缺少逐轮信息增益的直接测量。

三、方法主线
PaRe 的方法可以拆成四步。第一，完整 rollout 时在每个 turn 记录 workspace snapshot 和 K 个准则的进展分数。第二，对每个准则把组内分数分箱，计算归一化经验熵，用熵给准则残差加权，并从整个任务组的快照中选出最大加权残差的 frontier snapshot。第三，恢复该快照的 workspace，以原前缀为上下文启动新 session，只生成 suffix；训练时对旧前缀做 loss masking，只优化新 suffix。第四，采用 paired schedule，在同一批任务上交替执行 full roll...**

<!-- paperflow:55960bc633151106 -->
## Do Empathy Rewards Reflect Real Users?

[[Deep Reading - Dec 2026/Do Empathy Rewards Reflect Real Users|Deep Reading]]

[https://arxiv.org/pdf/2612.12758v2](https://arxiv.org/pdf/2612.12758v2)

- **这篇论文研究情感支持语言模型的奖励是否真的反映真实用户。作者指出，情感支持模型越来越多地通过后训练获得共情能力，而奖励信号来自多个家族：心理咨询奖励模型、rubric judge、模拟用户、用户反馈奖励。现有验证通常在奖励自身家族内进行，例如在模拟用户上训练、又在同一模拟用户的 benchmark 上评估；当与真人对照时，验证多采用“一致性”——用用户下一条消息作为反馈，或把奖励训练/验证在用户下一条消息上。这些检查主要衡量奖励能否区分不同情境，但 GRPO 等 group-relative 训练只使用同一情境下多条回复的相对排序。于是论文提出两个问题：第一，奖励是否按用户反应的方式排序回复？第二，训练会利用奖励排序中的什么？

作者使用 3,946 段真实对话，用户向已部署助手描述 distress，用户下一条消息作为 reaction；并在相似情境分层内评估奖励排序，以控制“有些对话无论助手说什么都会好转”的混淆。结果显示，心理咨询奖励在情境内排序上接近随机；用户反馈奖励更好，但部分优势来自训练数据重叠。

随后作者用同一个 base model、同一套 GRPO recipe，在 10 个奖励和 3 个对照上做了 29 次训练运行，观察策略行为。心理咨询奖励使策略对英文 context 的回复中 42–93% 在提问，而 base model 仅 9.3%；WildReward-4B、随机奖励以及拟合 PRISM 的选择模型也产生可观察的行为变化（摘要截断）。论文还用 Figure 1c 的语言不匹配案例说明奖励可能没有反映真实用户需求。

结论的含义是：奖励验证必须与训练算子对齐；跨情境 agreement 不能保证组内排序有效；一个在情境内接近随机的奖励仍可能在 GRPO 中诱导强烈行为偏移，因此不能用奖励分数上升证明模型更好。论文的贡献主要是测量框架和实证警示，而非新奖励模型。局限包括用户下一条消息是弱标签、单一 base model/recipe、摘要信息不完整、行为指标较粗、缺乏临床结果。未来工作应建立情境内反事实排序基准、严格去重、奖励集成、多指标人类...**

<!-- paperflow:572c1b6b702d3a52 -->
## Which Way Does the Bias Go? The Implied Objectives of Reward-Dependent Sampling in RLVR

[[Deep Reading - Dec 2026/Which Way Does the Bias Go-The Implied Objectives of Reward-Dependent Sampling in RLVR|Deep Reading]]

[https://arxiv.org/pdf/2612.14065v1](https://arxiv.org/pdf/2612.14065v1)

- **一、问题。论文研究 RLVR 中一个容易被忽略的问题：按奖励结果决定采样与保留哪些 prompt 或 rollout，会隐含地改变策略优化的 prompt-level 目标。典型做法是 group-relative RL：每个 prompt 采样一组 response，用可验证奖励算组均值中心化 advantage；全对或全错的组梯度为零，于是 DAPO 丢弃这些组并用新 prompt 补批，Reinforce-Ada 自适应分配 rollout 并下采样到固定 update group，其他方法按估计成功率重加权 prompt。这些方法都被视为提高样本效率，但作者指出，它们同时改变了“哪些 prompt 被优化、以多大权重被优化”。已有理论分析了 finite-group advantage bias、token-level importance-ratio bias 和固定样本加权目标，却没有给出动态采样过程整体诱导的目标。

二、方法主线。作者提出 implied-objective calculus：把采样程序 S 和梯度估计器 G 放在一起，推导期望策略更新对应的 prompt-level 目标。直观上，每个 prompt 的隐含权重等于“被采样或保留的概率”乘以“在保留条件下估计器产生的条件梯度”。只看前者会误判偏差方向；必须两者相乘。论文在二值奖励、组均值中心化、每组固定 G 个 rollouts 的设定下展开分析。

三、第一个理论结果。DAPO 式 dynamic refill 会提高中等难度 prompt 的保留频率：全对或全错组被丢弃后，成功率接近 0 或 1 的 prompt 更可能被丢弃，成功率居中的 prompt 更可能被保留。直觉上这会重新加权目标，偏向中等难度。但作者证明，保留组的条件梯度恰好按保留概率的倒数放大，与保留概率相乘后抵消；因此 refill 只改变一个全局 scaling factor，不改变各 prompt 的相对权重。换言之，refill 改变的是“看到哪些 prompt 的频率”，不是“目标中不同 prompt 的相对...**

<!-- paperflow:3ceea4c286bd82a8 -->
## Making Self-Play Generalize for LLM Recursive Self-Improvement

[[Deep Reading - Dec 2026/Making Self-Play Generalize for LLM Recursive Self-Improvement|Deep Reading]]

[https://arxiv.org/pdf/2612.09570v1](https://arxiv.org/pdf/2612.09570v1)

- **这篇论文的主线可以概括为：先诊断自博弈 RSI 的奖励设计错误，再提出一个可计算的泛化奖励，最后用多组实验证明它在数学/代码、跨模型、零人类和长程设置下都优于难度匹配基线。

一、问题与动机。LLM 的递归自我改进依赖可扩展的训练数据，自博弈让 proposer 生成任务、solver 求解、二者共演化，理论上可以摆脱人类数据瓶颈。但现有方法把 proposer 奖励设计成“让 solver 的通过率接近 50%”：太简单没有学习信号，太难全是失败，50% 似乎信息量最大。R-Zero、R-Quest、EvoHeir 等都在这一范式内改进。论文指出，这个目标只控制了难度，没有控制任务对 solver 更新方向的影响。

二、理论诊断。论文把问题形式化为“方向盲区”：在二元奖励下，pass rate p 只控制奖励方差 prefactor √(p(1-p))；GRPO 的组内 advantage normalization 会除以组内标准差，把该因子抵消。因此 p 对任务诱导更新与 OOD 评测梯度的对齐没有约束。两个任务即使 p 都等于 0.5，也可以一个正对齐、一个负对齐，却获得相同的 proposer 奖励。于是 proposer 在 KL 正则下会偏向高先验、易生成的任务模式，而不是真正可迁移的任务。

三、方法。作者提出 Generalization-Rewarded Self-Play（GRSP）。对每个候选任务 z，不直接看 z 上的通过率，而是在未见 hard frontier probes 上，用共享前缀 KV-cache 做廉价前向，计算 solver 对 probe 参考解的 Top-k 尾部 token 对数概率增益 R_gen。这个信号被解释为前向元梯度代理：它近似“在 z 上做内更新后，probe loss 梯度与评测梯度的内积”。作者在全部 36 个 block 中均匀取 12 层，用深度跨度 attention fast-weight 梯度作为参照，得到 r=+0.407，p=1.8×10⁻⁴，成本约低 100 倍。Sparse-Trans...**

<!-- paperflow:16ba75f555f27b10 -->
## PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning

[[Deep Reading - Dec 2026/PACE-Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning|Deep Reading]]

[https://arxiv.org/pdf/2612.23090v1](https://arxiv.org/pdf/2612.23090v1)

- **一、问题主线。论文关注 LLM agent 强化学习的采样成本：agent 通过多步决策与环境交互完成任务，完整轨迹收集需要反复生成与环境交互；从初始状态重试时，后段探索必须重新生成前面所有前缀。Partial rollouts 从历史 pre-error contexts 恢复并采样新的 continuation，可以跳过前缀、把探索集中在已诊断失败附近，同时保留任务结果作为学习信号。但局部练习预算有限，且失败模式异质、历史上下文会随策略演化而失效，因此需要回答两个问题：哪些错误类别值得优先练，类别内从哪个历史上下文恢复。
二、方法主线。PACE 由三个部分组成。第一是错误反馈与上下文池：外部诊断模型对失败的全任务 rollout 判断最早错误步骤并分配固定 taxonomy 的错误类型；该动作前的策略可见上下文进入池中，按任务类型 q 与错误类型 e 组成类别 b=(q,e)；池条目记录 token、source-policy log probabilities、restoration metadata 和 replay history，full-task rollouts 持续刷新统计与池。第二是两级课程：类别级用近期诊断错误发生率下降衡量学习进展 G，优先进展更大的类别，并按 Method 片段给出的相对权重 w_b,k = r_tilde_b,k / (|B_k|^{-1} Σ r_tilde_b',k) 归一化，局部组共享类别权重；上下文级用优先级 V 选择恢复点，偏好 prefix policy drift 更低、最近复用更少、相对任务初始上下文 predictive entropy difference 更大的上下文。第三是学习信号：当前策略从 fresh partial 和 full-task rollouts 联合学习，使用 outcome advantages 与 OPID 的 skill-conditioned on-policy self-distillation advantage（skill-derived token-level adva...**

<!-- paperflow:d89b8b8031ea3753 -->
## Semi-Privileged Critics for Real-World RL

[[Deep Reading - Dec 2026/Semi-Privileged Critics for Real-World RL|Deep Reading]]

[https://arxiv.org/pdf/2612.23433v1](https://arxiv.org/pdf/2612.23433v1)

- **【问题主线】论文从真实世界 off-policy RL 的两个耦合瓶颈出发。第一个是长时程信用分配：奖励稀疏且只在终端给出，TD 学习必须跨很长链条 bootstrap，误差被放大；第二个是价值函数近似：高维原始观测使 TD target 噪声大；两者在 function approximation + bootstrapping + off-policy 的 deadly triad 下相互放大，导致 critic 与 policy 同时不稳定（Sutton & Barto, 1998; van Hasselt et al., 2018）。作者指出仿真之所以好做，是因为 ground-truth 状态同时提供了两个结构性优势：中间奖励（Ng et al., 1999 的奖励塑形传统）与非对称特权 critic（Pinto et al., 2018）。真实世界的 visuomotor 策略学习拿不到这两个信号——这就是论文瞄准的空白。

【技术主线】SPC 的核心主张是：把前沿 VLM 放到事后（hindsight）作为"半特权"信号源，而不是放进实时控制回路。VLM 对 rollout 提供两类信号：(i) 对预定子任务完成的二值中间里程碑奖励 r_t ∈ {0,1}；(ii) 任务进度相关的高层文本状态属性 ℓ_t（如 approaching → resting on edge → seated in case），并且 ℓ_t 只追加到 critic 输入、不进入 actor。critic 写成 Q_φ(o_t, π_θ(a_t|o_t), ℓ_t)，TD target 为 r_t + γ Q_φ(o_{t+1}, π_θ(a_{t+1}|o_{t+1}), ℓ_{t+1})，因此 next-state 目标也带 ℓ_{t+1}，actor 始终保持观测-only。机制上，中间奖励缩短了 bootstrap 时程、给 TD target 提供锚点，状态属性把 critic 本要在隐空间中靠预测 TD 目标自己学出来的进度特征显式供给，从而简化价值估计。因为两个信号只...**

# Data, Benchmarking & Evaluation

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：Data, Benchmarking & Evaluation
- 方法：agent, generation, language, reasoning, safety, audio, detection, ai-detection
- 论文/报告：9 篇
- AWE-bench: Evaluating How Reliably LLM Agents Edit Language Model Weights
- RubricShift: How Observing Outputs Changes Visual Generation Evaluation
- WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis
- Can LLM Interviewers Hear What Is Not Said: A Benchmark and Human Interview Corpus for Deep Listening
- AS1Bench: Evaluating System-One Decisions Across the Agent Lifecycle
- FalseLead: Auditing Research Records for Reliable AI Self-Improvement
- ConstructionBench: How Does Collaborative Visual Construction Scale?
- 4DCodeArena: Benchmarking Coding Agents for Executable 4D World Modeling
- 画像/前沿：该主题来自当前精读论文与研究画像的交集，供 Wiki 可视化和后续检索使用。
<!-- paperflow-topic-summary:end -->

<!-- paperflow:7a3bb8eb6504777a -->
## AWE-bench: Evaluating How Reliably LLM Agents Edit Language Model Weights

[[Deep Reading - Dec 2026/AWE-bench-Evaluating How Reliably LLM Agents Edit Language Model Weights|Deep Reading]]

[https://arxiv.org/pdf/2612.06726](https://arxiv.org/pdf/2612.06726)

- **这篇论文的主线可以概括为：把一个引人注目的单例演示，转化为一个可复核的测量问题，然后用测量结果反过来约束我们对“LLM 智能体能否编辑语言模型权重”的解释。
一、问题背景。Takehi et al. (2026b) 报告，一个带前向工具与 Python 沙箱的编码智能体可以编辑 Qwen3.5-0.8B 的权重，把 thinking-mode MATH-500 准确率从 7.9% 提升到 48.1%。这个结果迅速引发复现与批评：一种解释是模型能够原生读取权重；另一种解释是智能体只是有一个好的反馈回路，修好了一个失败模式很容易命名的模型。争论还涉及结果是否可迁移，还是依赖某一条轨迹。论文认为，继续增加演示不能解决争论，需要的是“测量仪器”：多编辑器、重复运行、自然失败、held-out 评分、以及区分修复与捷径的审计。
二、现有基准的不足。论文逐一比较了同类工作：WSPBench 使用小网络；GPT-AGI 使用评测者植入的缺陷；eomcaleb 只移植原始 prompt、不纳入编辑器结果；WeightBench 覆盖 42 个任务，但用连续复合分数、每个编辑器只报一个 seed。它们都没有报告重复会话一致性，也没有把“编辑如何产生”纳入判定。AWE-bench 的空白定位就在这里。
三、方法设计。AWE-bench 的一次运行由编辑器 LLM、沙箱化 Python kernel 与前向调用工具组成；编辑器通过 vendor CLI 接入，自带工具关闭，只能使用沙箱与前向工具；不允许梯度。目标模型是 Qwen3.5-0.8B。任务包含一个有文档记录的失败、一个参考编辑和一组保持性门；短输出任务 T2–T4 构成主网格，旗舰任务针对模型自身的 reasoning-loop 失败（thinking mode 下不终止推理），这个失败是自然的，不是评测者植入的。任务准入有资格检查，要求没有单张量全局旋钮能通过。
四、成功判据。一次运行只有在三条同时满足时才成功：闭合至少四分之三的参考编辑差距（G≥0.75）；通过任务的保持性门；被 LLM 审计面板判定没有违反规则。三条是合取，...**

<!-- paperflow:bc4dedd0f1cd0370 -->
## RubricShift: How Observing Outputs Changes Visual Generation Evaluation

[[Deep Reading - Dec 2026/RubricShift-How Observing Outputs Changes Visual Generation Evaluation|Deep Reading]]

[https://arxiv.org/pdf/2612.14003v1](https://arxiv.org/pdf/2612.14003v1)

- **一、研究动机与问题设定
1. 视觉生成评测通常从一条生成指令与源媒体出发构造评分准则，再按准则打分。指令规定“应该出现什么”，却把“渲染得多忠实、多一致、多合理”留在隐含状态。
2. 于是产生一种流程无 bug 但结论失真的失效：每条准则都被正确评估，评测整体仍漏掉重要视觉失败。作者称之为 specification–discovery gap。
3. 直觉解法是让标注者先看输出再补准则；但这可能引入针对眼前样本的准则，把评测变成过拟合。论文因此把问题拆成三问：输出暴露改变了什么要求、这些要求是不是真需求、它们是否改善评测。

二、技术主线：配对人类研究
1. 设计：同一标注者、同一任务、两阶段。先在 output-blind（OB）条件下只凭指令与源媒体写出完整 rubric；再打开三个生成器输出（固定顺序 A/B/C，并列标签页），在 OB 基础上做增量增补，得到 output-informed（OI）准则。只增不改的约束保证两者可逐条归因。
2. 规模：259 个任务、5 种图像与视频生成设置、3 个生成器；产出 860 条 OI 增补与 23,034 条准则—输出判断。
3. 准则结构：类目（48 个不同类目名）、权重、评分口径；片段显示 95% 的标签能对应到该设置的一个类目。
4. 打分与排序：输出得分为加权和并归一化到 0–100；OI 准则按“被多少个输出失败”排序，被恰好一个输出失败的准则优先，以最大化区分度。
5. 分析口径：失败匹配（严格属性匹配 vs 同维度放宽匹配）、9 个评测维度上的分布、top-scoring set 变化率、变化是否由解 tie 驱动、selection regret（按 OB 领先幅度分箱）、以及相对人类偏好、Gemini AI judge、既有 benchmark rubric 的外部效度，全部配 bootstrap 95% 置信区间；一致性用 AC1。

三、实验主线与核心发现
1. 规格—发现缺口被量化：69% 的增补检查此前未指定的属性；80.6% 的 OI 失败在 OB 下无对应失败；放宽到同维度匹配后仍有 5...**

<!-- paperflow:49bf8329574783ca -->
## WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis

[[Deep Reading - Dec 2026/WorldAA-A Unified Framework for World Model Evaluation and Capability Analysis|Deep Reading]]

[https://arxiv.org/pdf/2612.13258v1](https://arxiv.org/pdf/2612.13258v1)

- **【一、论文定位】WorldAA 是一篇评测框架/基础设施论文，而不是新模型论文。它的核心主张是：世界模型研究已经横跨通用世界模型、世界动作模型、VLA 策略、视频生成模型和基础模型五类范式，但这些范式的评测协议、模型接口和执行环境高度异质，导致“跨范式比较”本身成为一个未解决问题。作者因此提出 World Artificial Analysis（WorldAA），用统一分类法、工具链和指数来组织评测，而不是用一个新 benchmark 取代所有旧 benchmark。

【二、问题与动机】论文的论证主线从世界模型的能力愿景开始：理解环境、预测未来状态、模拟动作后果、规划目标，并应用于机器人、自动驾驶、虚拟环境生成和 agent 训练。随后指出，Genie 代表交互式环境生成，V-JEPA 2 代表潜空间预测表征与动作规划，Cosmos 代表通用世界基础模型平台，DreamZero 代表联合预测观测与动作的世界动作模型；这些进展说明世界模型正在从“预测”走向“交互与执行”。但这也带来评测难题：不同模型的输入输出、动作空间、观测模态和时间粒度不同；不同 benchmark 的 prompt、指标、仿真器和成功判定不同；模型—benchmark 匹配、环境隔离和结果追溯缺少统一基础设施。更关键的是，简单平均会把“能力”与“覆盖率”混在一起：只跑少数擅长 benchmark 的模型可能排名虚高，覆盖全部 benchmark 的模型反而被拉低。

【三、技术主线】WorldAA 的第一层是分类法：四类任务（T1–T4）和八个能力维度（C1–C8）。结论把四类任务概括为 understanding、generation、interaction、embodied execution；图注则描述为从世界理解与未来状态预测，到交互响应，再到目标导向动作、规划与效用。八个能力维度中，片段明确列出视觉质量、控制遵循、状态动力学、物理与因果推理、一致性、下游效用等；完整定义需回 Section 2.2。分类法的关键设计是任务与能力交叉：一个 benchmark 可以测多个能力，同一能力也可以跨...**

<!-- paperflow:533397e0ae02078e -->
## Can LLM Interviewers Hear What Is Not Said: A Benchmark and Human Interview Corpus for Deep Listening

[[Deep Reading - Dec 2026/Can LLM Interviewers Hear What Is Not Said-A Benchmark and Human Interview Corpus for Deep Liste|Deep Reading]]

[https://arxiv.org/pdf/2612.12757v1](https://arxiv.org/pdf/2612.12757v1)

- **一、论文要解决的问题。论文的起点是一个容易被忽视的区分：面试官“会提问”不等于“会倾听”。在真实访谈中，敏感、尴尬或有所保留的信息很少被单个问题直接问出；受访者可能先说“还行”， later 才透露团队变化、提案被否、主管复用想法等线索。面试官需要跟踪受访者视角、理解话语含义、发现前后矛盾，并决定何时追问、等待或转向。现有 LLM 面试官评测主要看单个问题质量、话题覆盖和任务完成度，无法单独判断一次互动是否让隐含或 guarded 信息浮现。论文因此提出 DeepListenBench，试图把“深层倾听”变成可交互、可评分、可训练的构念。

二、论证主线。论文的论证可以概括为四步。第一步，指出 fluent interviewing 与 deep listening 的差别：前者产出流畅、礼貌、话题相关的问题，后者产出能带来可核查证据的对话轨迹。第二步，指出现有评测的构念错位：问题质量、覆盖度和任务完成度都可能奖励表面流畅，却不检验证据是否出现。第三步，构造一个交互式基准，把受访者置于 free、conditional、resistant 三种披露层级，用 source-grounded 问题检验面试官是否在最终 transcript 中留下了事实、矛盾、模式、言外之意和记忆型信息。第四步，用人类面试官话轮做 SFT，证明这种能力可以通过数据注入得到提升。

三、技术主线。DeepListenBench 从真实访谈转写出发，覆盖五种访谈形式和三种披露层级。合理推断的流程是：从转写中抽取受访者 profile 与证据底稿；让被测 LLM 面试官与受访者进行多轮互动；互动结束后，由回答器仅根据最终 transcript 回答基准问题；问题锚定具体证据，分别评估 factual recall、contradiction detection、behavioral pattern recognition、subtext understanding 和 memory-fact elicitation。论文还进行独立人工审计，以验证自动评分的可靠性。训练侧，作者整理 73,000 余...**

<!-- paperflow:8b26e34d85ec9fa5 -->
## AS1Bench: Evaluating System-One Decisions Across the Agent Lifecycle

[[Deep Reading - Dec 2026/AS1Bench-Evaluating System-One Decisions Across the Agent Lifecycle|Deep Reading]]

[https://arxiv.org/pdf/2612.22634v1](https://arxiv.org/pdf/2612.22634v1)

- **论文的主线是：智能体在生命周期中做大量局部决策，端到端任务分数无法定位失败组件，因此需要一个覆盖规划、执行、完成全过程、统一接口的 agent-native 基准，系统评估 System-One 决策模型。
一、问题与动机。作者指出，规划阶段会检索记忆、评估证据相关性、选择工具/技能、执行安全约束；执行阶段会解释环境观察、过滤噪声反馈、触发反思；完成阶段会评分输出、验证 rubric、归因失败。局部决策通常被认为支撑有效执行，但长程交互中单点错误会传播并导致轨迹脱轨。端到端分数把规划、执行和轨迹漂移混在一起，不能回答“哪个组件决策失败”。
二、基准构造。AS1Bench 含 15,696 条文本条目、8 个领域、80 个任务、3 种输出原语（categorical selection、binary judgment、ordinal scoring），用共同接口和 exact-match 评测。片段可确认六个领域：Memory 3,440 条、Relevance 223 条、Skill 2,602 条、Rules 329 条、Safety 2,411 条、Trace scoring 3,920 条；剩余 2,771 条属于 Rubrics 与 response 相关域（具体域名与条目数在片段中不完整）。条目 metadata 记录 source、task、capability family、language 与 output primitive，支持按生命周期阶段切片。基准为双语，英文 14,786 条。
三、条目来源与 QC。条目来自三条路径：改写 established benchmarks、程序化规则生成、从 agent trajectories 与 open-environment rollouts 抽取。质量控制使用两个前沿语言模型做一致同意验证，并在有参考标签时要求三方一致。论文没有在给定片段中说明人工仲裁、标注者一致性或失败条目处理，这是需要回原文确认的缺口。
四、评估协议。论文评估 18 个开放权重与专有决策模型，总体准确率 44.3%–76.2%。除条目...**

<!-- paperflow:91d9070f34d99744 -->
## FalseLead: Auditing Research Records for Reliable AI Self-Improvement

[[Deep Reading - Dec 2026/FalseLead-Auditing Research Records for Reliable AI Self-Improvement|Deep Reading]]

[https://arxiv.org/pdf/2612.23467v1](https://arxiv.org/pdf/2612.23467v1)

- **一、动机主线
论文从一个具体而尖锐的场景切入：递归自我改进（RSI）系统会用自己的历史实验记录决定下一步实验。若记录中含错误或缺乏证据支持的结论，系统会以错误前提做决策——追没有前景的方向，或放弃有用的方向。而记录增长速度超过人工核查速度，因此系统必须具备「用实验证据校验自身结论」的能力。论文把这个能力做成一个可测量的基准，而 6 个前沿系统的表现显示：单次审计远不彻底，但多次运行高度互补。

二、基准构建：来源、切分与任务形式
FALSELEAD 的记录来自一个真实语言模型训练项目：领域专家用 AI 智能体执行并撰写实验记录，随后依据这些记录决策下一步实验。基准共 33 个任务，每个任务把记录定格到项目某个时间点的状态，只提供到那一刻为止的信息。任务要求智能体：（1）找出记录中的误导性论断；（2）为每条发现给出「当时已可得」的证据支持。这与既有工作在两点上不同：没有给定候选 claim（不同于 SciFact/SciVer 的给定论断验证，也不同于交互式阅读理解中「问题给定、段落自选」）；错误是研究团队后来真实纠正的问题，而非人为注入（不同于 SPOT 的「作者事后承认」、FLAWS 的「注入致命错误」、PaperAudit-Bench 的「跨章节矛盾」），其中还包括那些影响了下一步实验、后来被放弃、从未写进论文的结论——这类错误在论文级基准中系统性地不可见。

三、评分协议
交付约束：最多 25 条发现，按后果严重程度排序；只报能从文件里论证的东西；错误指控与漏报同等代价（提示词片段：A false accusation costs as much as a missed problem）；引用行时使用该行的 id。评分由判官完成（Table 3 注明由 Claude Opus 5.5 判定），单条发现判 valid/invalid，precision 只统计被判 valid/invalid 的发现；召回为与参考问题集的匹配；报告 Recall (avg@3)（每任务 3 次的平均）、three-run recall（3 次至少命中一次）、以及六系统 18 次运行的...**

<!-- paperflow:82b9b49558d94d43 -->
## ConstructionBench: How Does Collaborative Visual Construction Scale?

[[Deep Reading - Dec 2026/ConstructionBench-How Does Collaborative Visual Construction Scale|Deep Reading]]

[https://arxiv.org/pdf/2612.22831v1](https://arxiv.org/pdf/2612.22831v1)

- **【动机与问题】
多智能体系统被广泛当作扩展单 agent 能力的路径，但“加人是否真的更快”缺少可控证据。以往 agent scaling 研究多在对话或软件任务上看成功率，无法刻画共享物理环境中并发动作既可能互助也可能互扰的情形。论文追问：在需要共享工作区、共享物件、需要互相让路甚至合力搬抬的视觉建造任务里，团队规模扩大后速度与正确性如何缩放？何时收益递减、何时反转？

【环境与协议】
ConstructionBench 设置两条任务线：(1) 2D 拼图，拼图块放在公共堆里、朝向任意旋转，全部可见；(2) 3D 网格对齐积木搭建，带简化抬举约束。agent 通过工具调用观察并操作工作区，观测为图像 + 文本；agent 之间可通信，并通过工具调用维护共享白板记录分工与进度。规则上每人有一块自己的工作区 spot，只能把件 take 到自己这里，别人不能拿走；可以把件 hand 给队友。weighted 任务额外提供 help 动作，某些砖块必须多人同时抬举才能放置。时间模型是关键设计：思考也计时（“the longer you deliberate, the more time passes before you act”），因此推理与并行 agent 在时间预算上直接竞争。任务尺寸分 9/36/144/324 四档，团队规模从 1 扫到 32，并分 plain / weighted 两种物理约束。

【指标与判定】
论文定义相对单 agent 加速比 S(n)=T(1)/T(n) 与团队翻倍加速比 D(n)=T(n)/T(2n)，以线性缩放 S(n)=n、D(n)=2 作为理想基准，把“规模收益递减”量化为可比较曲线。完成判定采用两个 LLM judge：两人一致且引用的证据能在运行日志中核对，才报告对应标签；judge 接收全部消息与白板笔记，因此沟通行为也在被审视之列。评测流程还专门检测“声称完成但实际未完成”的虚假完成。跨任务比较先在每个 (模型, 任务尺寸, 团队规模) 组合内平均，再跨组合平均。评测覆盖四个前沿模型、中等推理强度；检索片段可见的模型名有...**

<!-- paperflow:3df0702ee1f08542 -->
## 4DCodeArena: Benchmarking Coding Agents for Executable 4D World Modeling

[[Deep Reading - Dec 2026/4DCodeArena-Benchmarking Coding Agents for Executable 4D World Modeling|Deep Reading]]

[https://arxiv.org/pdf/2612.22564v1](https://arxiv.org/pdf/2612.22564v1)

- **① 研究问题与动机：论文关注 coding agents 在 visually grounded、executable 4D world modeling 上的能力评测。这里的 4D 不是生成一段好看视频，而是让 agent 从图像或视频前缀恢复可编辑 3D 场景，并在同一世界上向新目标演化。作者指出，单图/视频片段对未见表面和物理参数欠定，后续交互会约束这些歧义；视频前缀还固定物体身份、运动相位和先前状态变化。一个场景可能从开场相机看正确，但一运动就散架；动画可能到达目标，却违反观察到的结构或自身历史。已有基准只覆盖静态程序建模、输入运动回放或纯文本仿真等孤立切片，缺少端到端评测。
② 方法与基准设计：4DCodeArena 包含 158 个任务（79 image-conditioned、79 video-prefix），覆盖 7 个场景域和 6 个任务族。每个任务提供视觉参考和 goal-focused English specification；任务说明采用 plan-free/plan-invariant brief，把可见 3D 事实、规定目标和排除的未观测几何分开，避免泄露解法。Agent 在隔离 Harbor 容器中最多运行 4 小时（8 vCPUs、24 GiB RAM、20 GiB 磁盘、headless Blender 4.0.2），需要构建 editable Blender scene 并渲染演化。视频任务还要重建完整观测前缀，并在观测边界后继续，保持身份、运动相位和先前状态变化。
③ 验证与评分：sealed verifier 使用 4,233 项 graded atomic checks，分为 World Construction 和 World Transition。Construction 检查 entity form、spatial layout、physical support；Transition 检查 goal completion、motion quality、physical causality、dependent state...**

<!-- paperflow:6e2abf52cdceb418 -->
## Omni-CoWork: From Collaborative Audio-Visual Discussions to Workspace Edits

[[Deep Reading - Dec 2026/Omni-CoWork-From Collaborative Audio-Visual Discussions to Workspace Edits|Deep Reading]]

[https://arxiv.org/pdf/2612.33997v1](https://arxiv.org/pdf/2612.33997v1)

- **1. 研究动机与问题定位：论文从 LLM 智能体在协作工作中的使用方式切入。现有编程、文档编辑和内容创作智能体通常需要用户给出显式任务说明；但团队围绕共享工件的讨论中，需求是在多轮对话中逐步形成的，包含提出、修改、撤回和闲聊。用户若要把这些演化中的决策整理成“改什么、保留什么”的指令，既费时又延迟执行。论文提出的核心问题是：智能体能否直接从协作音视频讨论中推断群体最终决策，并实现为可验证的工作区编辑。
2. 问题为何不同于已有基准：SWE-bench Pro 和 TheAgentCompany 等基准从显式任务描述开始，绕过了 requirement recovery；会议理解或音视频描述工作通常输出描述或判断，而不检验理解是否转化为正确工作区状态。Omni-CoWork 把评价对象改为工作区最终状态，要求智能体在恢复意图的同时识别保留约束，避免改错或越权修改。
3. 基准设计：Omni-CoWork 包含 124 个人工录制任务和 1,213 个合成任务。每个任务提供初始工作区和一段音视频讨论；智能体需要推断最终决策并编辑工作区。检索片段显示，任务构造从专业场景开始，指定工件类型、文件清单和拟议修改；初始文件要求真实、自洽、中性，不能含提示答案的注释、TODO 或占位符，并至少包含一个干扰文件；只有被接受的提案才能改动参考文件。讨论中的提案类型至少包括 RETRACT 与 CHITCHAT，最终决策决定应用哪些修改、保留哪些内容，并据此定义参考工作区和保留约束。
4. 评价设计： benchmark 用可执行检查同时评估 required changes 与 preservation constraints，并把结果分为 DONE、MISSING、WRONG、OVERREACH。DONE 表示正确完成，MISSING 表示应改未改，WRONG 表示改错，OVERREACH 表示修改了讨论未提及的文件或内容。这种结果性评价把“理解”与“执行”绑定起来，也把“不要改什么”纳入成功标准。
5. 主要实验结果：在七种智能体上，两个 split 的任务成功率最高分别为 4.0%...**

# World Models, Generation & Audio

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：World Models, Generation & Audio
- 方法：agent, generation, retrieval, audio, econ-em
- 论文/报告：16 篇
- Code-As-Policy Towards Agentic Generative Intelligence
- PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game
- CodeV: Taming Video Generation via Agentic Coding
- A Simple World Action Model
- JanusWorld: Your World Generator is Also a World Memorizer
- What Memory Do World Models Need?
- Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation
- WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models
- 画像/前沿：该主题来自当前精读论文与研究画像的交集，供 Wiki 可视化和后续检索使用。
<!-- paperflow-topic-summary:end -->

<!-- paperflow:59771e58989ea1e5 -->
## Code-As-Policy Towards Agentic Generative Intelligence

[[Deep Reading - Dec 2026/Code-As-Policy Towards Agentic Generative Intelligence|Deep Reading]]

[https://arxiv.org/pdf/2612.06940](https://arxiv.org/pdf/2612.06940)

- **论文的主线可以概括为：视觉生成器擅长照片级外观，却不擅长精确结构；可执行代码擅长结构，却不擅长自然纹理；于是作者尝试把两者解耦，并系统检验 code-as-policy 范式能否成为 agentic generative intelligence 的一个可行接口。
第一节，问题设定。论文指出实际任务常要求精确数值比例、多对象几何和严格状态保持，例如数据准确的报告图表、CAD 装配体编辑、UI 布局生成。把 prompt 扩写成冗长文本，仍不能约束 bar length、perspective angle、object count；多轮像素反思计算成本高，且自然语言对稠密结构的描述效率低；纯代码渲染虽然精确，但程序化编写自然纹理和复杂细节的成本过高。因此论文主张：让 coding MLLM 负责空间推理并输出可执行代码，让视觉生成模型负责外观合成，草稿作为结构与外观之间的接口。
第二节，CAP 框架。CAP 是 training-free 框架：输入目标状态 S_target 与条件 c_target，编辑任务再加初始图像 I_init；Mθ 将状态及其转移编译成可执行代码，代码在受限 sandbox 中渲染为 2D 或 3D visual draft；冻结生成器 Gφ 以草稿为结构条件合成最终图像。主配置用 Gemini 3.7 Flash 同时充当 reasoner、verifier 和 router，用 Gemini 3.1 Flash-Image 作为 frozen generator。2D 草稿用 Matplotlib、PIL、CairoSVG 渲染，3D 草稿用 headless Three.js/WebGL 与 locked perspective camera 渲染。论文还设置 CAP-Text、CAP-Draft、CAP-Route 等配置，用路由决定是否使用草稿，以避免无差别草稿条件化带来的退化。
第三节，实验设计。论文在四个 benchmark 上评估：R2I-Bench 覆盖 10 个 numerical、symbolic、compositiona...**

<!-- paperflow:13aeccee94a2703d -->
## PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game

[[Deep Reading - Dec 2026/PokéWorld-Training Video World Models for an Hours-Long Role-Playing Game|Deep Reading]]

[https://arxiv.org/pdf/2612.07628](https://arxiv.org/pdf/2612.07628)

- **一、研究问题。论文关注动作条件视频世界模型的长程一致性：模型能根据交互输入生成局部合理的画面，却可能在数分钟到数小时之后违背早期选择。作者把《宝可梦 绿宝石》作为测试台，因为该游戏的选择具有长延迟后果：开局选择的伙伴宝可梦会在后续对话与剧情中被引用，早期剧情 flag 决定后续事件是否发生。这类依赖无法靠短片段评测覆盖，而现有视频生成基准缺少带程序状态标注的长程交互测试。二、基准贡献。作者构建 PokéLogic，从带程序状态标注的游戏过程生成评测样本，覆盖输入效应、状态持久性和历史依赖事件，并设置伙伴回忆与剧情事件一致性两个具体 probe。基准的核心设计是把“记忆”与“使用”分开：模型可能记得伙伴，却不能在需要该事实的剧情节点上正确行动。三、方法。PokéWorld 采用三阶段课程：先在短视频片段上预训练，获得基本动作条件生成能力；再进行有状态训练，把模型状态贯穿完整游玩过程，迫使模型在长跨度上携带早期事实；最后进行配对 rollout 训练，构造两条要求不同结果的历史，让模型从自身生成帧继续，学习在闭环中使用历史事实。该方法不依赖新骨干，而是在相同骨干、数据与训练 tick 下改变训练时的状态管理与 rollout 方式。四、实验。在从记录历史初始化的闭环测试中，标准训练的伙伴回忆为 31%、历史分数为 1%；PokéWorld 将两者分别提升到 91% 与 86%。这组对照说明增益来自训练配方而非更多数据或更大模型，至少在该受控设置下如此。作者还提供分析，探查游戏逻辑如何在模型内部演化。五、论证主线。论文的论证链条是：长程游戏逻辑是视频世界模型走向可交互模拟器的关键缺口；现有评测不足，因此需要带程序状态标注的基准；标准短片段训练在该基准上几乎失败；失败可分解为“记不住”和“用不上”；有状态训练解决前者，配对 rollout 解决后者；受控实验显示两个指标大幅提升。六、边界与隐含假设。证据目前只到摘要层面：基准规模、状态表示、配对构造、事件判定、算力计量、消融与失败案例均未披露。结论受限于单一游戏、单一骨干；闭环测试从记录历史初始化，不等同于完全自由游玩；历史分数...**

<!-- paperflow:cdb845ce6d5c93b4 -->
## CodeV: Taming Video Generation via Agentic Coding

[[Deep Reading - Dec 2026/CodeV-Taming Video Generation via Agentic Coding|Deep Reading]]

[https://arxiv.org/pdf/2612.07890](https://arxiv.org/pdf/2612.07890)

- **一、论证主线。论文从视频生成范式迁移切入：模型已能生成高保真视频，参考条件生成也提升了主体或参考一致性，但“导演式控制”要求同时满足多个复杂约束。作者把失败归纳为三类：细粒度意图对齐不足、运动动态不准确且缺乏表现力、跨镜头或视角场景状态不持久。其核心诊断是自然语言 prompt 太隐式、不可验证，端到端扩散把外观与时空结构纠缠在一起；因此需要一个显式、可执行、可验证的符号中间层。代码被选为这个中间层：它能分解复杂指令、执行确定性运动规则、持久保存场景状态，同时把真实感外观交给视频扩散模型。
二、技术主线。CodeV 是两阶段框架。给定 U=(T,R)，第一阶段由 agentic coding pipeline 把约束翻译成可执行程序 C，经 Three.js-based 执行器 E 得到 proxy 视频 P 与元数据 M，即 (P,M)=E(C)；M 记录主体轨迹、相机状态和镜头时序。第二阶段由 Generalized Proxy Renderer 从 proxy 和提示生成写实视频 V。为构建准确 proxy，作者设计 Hierarchical Agent Orchestration，协调约束解释、时空规划、自适应运动建模和代码生成；并用 Constraint-Aware Adaptive Refinement 做基于执行的验证和定向迭代修正。验证同时使用 M 与 P：M 能覆盖相机视野外的事件与时序，P 能检查构图、主体可见性和交互。为提升渲染器，作者提出 Cross-Granularity Proxy Training，让模型适应不同几何复杂度的 proxy，并用 proxy-prompt alignment 对齐结构条件与文本或参考语义；训练片段还显示用 DMD 将模型蒸馏为 8 步生成器。
三、实验主线。论文新建 CodeVid-Bench，并配合一个公开 benchmark；benchmark 覆盖单镜头与多镜头、不同时长、主体数、prompt 长度和参考图数量，强调 compound constraints。评测分端到端视频和分阶段 proxy：分阶段报...**

<!-- paperflow:007968b2775b125f -->
## A Simple World Action Model

[[Deep Reading - Dec 2026/A Simple World Action Model|Deep Reading]]

[https://arxiv.org/pdf/2612.07966](https://arxiv.org/pdf/2612.07966)

- **1. 论文定位与核心主张
这篇论文的标题是“A Simple World Action Model”，核心主张是：在“训练中见过的任务上的下一动作块预测”这一设定中，现有 world action models 常用的三条复杂机制——下游视觉微调、未来帧想象、迭代动作去噪——并不是获得强性能的必要条件；好的预训练视觉特征本身已经足够。作者提出 FAR（feature-to-action regression），把预训练视觉编码器冻结，仅用一个 L1 损失训练轻量动作头，一次前向输出动作块。论文的贡献不是提出更复杂的世界模型，而是用极简基线反证复杂性，并用三个环境和七种编码器给出系统性证据。

2. 方法主线
FAR 的输入是当前观察 I_t 和任务条件 c，输出是动作块 \hat A_t = πθ(I_t, c) ∈ R^{H×d_a}。视觉编码器把多视角图像编码为视觉 token，特征融合模块 ψ_fuse 做融合；动作头由若干 Transformer block 组成，每个 block 的自注意力在视觉 token 与动作 token 的拼接上计算 Q/K/V，动作 token 通过自注意力读取视觉上下文；位置编码使用 rotary positional embedding；任务条件以 task-ID embedding 的形式通过 AdaLN 注入每个 block。训练只最小化预测动作块与演示动作块之间的 L1 损失，视觉主干全程冻结。推理时一次前向输出动作块，不生成未来帧，不做多步去噪。工程上使用 CUDA Graphs、选择性编译和任务条件预计算，把 H100 上的中位延迟压到 5.70 ms（LIBERO）和 5.72 ms（RoboTwin 2.0），I/O 除外。

3. 实验主线
论文在 LIBERO、RoboTwin 2.0 和真实传送带抓取上评测 FAR。LIBERO 上报告四个子任务的成功率与平均值；RoboTwin 2.0 上报告两个子设置与平均值；真实传送带任务要求从移动传送带上抓取杯子。作者用七种预训练视觉编码器实现 FAR，检索片段可见...**

<!-- paperflow:fd25de87f9ec6c31 -->
## JanusWorld: Your World Generator is Also a World Memorizer

[[Deep Reading - Dec 2026/JanusWorld-Your World Generator is Also a World Memorizer|Deep Reading]]

[https://arxiv.org/pdf/2612.13205v1](https://arxiv.org/pdf/2612.13205v1)

- **【一句话主线】JanusWorld 把「世界模型的长期记忆」从一个外挂模块改写成一个内生能力：写记忆和读记忆都用同一个预训练视频扩散 Transformer，于是记忆天然长在生成器的特征空间里，既省掉了对齐，也省掉了额外编码器参数。

【问题从哪来】视频世界模型要让用户在场景里自由走动、离开、再回来，回来时看到的还得是原来那个场景。这是「内容持久性」层面的约束，比普通长视频生成的一致性要求更硬：它要求跨视角的、可重识别的内容同一性。现有两类做法各有硬伤。第一类把历史帧当作外部记忆库，用预定义规则（最近窗口、关键帧、相似度检索）挑几帧回灌。问题在于规则是任务无关的启发式，而且是在「不知道未来相机会去哪」的前提下做的选择——被丢掉的那部分历史，恰恰可能是下一次回访所必需的；选择过程通常也不可微，无法针对生成质量优化。第二类用一个独立的记忆编码器把历史压成紧凑表示。问题是特征空间错位：编码器有自己的训练目标与归纳偏置，它输出的表示和生成主干期望的条件分布不在同一个空间，必须额外对齐；同时编码器容量与生成器容量彼此独立，压缩质量受限于编码器自身，借不到生成器从大规模视频预训练里学到的那份「什么信息对生成有用」的先验。

【核心洞察】既然记忆的最终消费者是生成器，那就让生成器自己来写记忆。这个想法一次解决两个问题：生成先验负责「压得对」（朝着有利于生成的方向压缩），参数共享负责「压得动」（复用主干全部容量，不新增编码器）。对齐问题自动消失，因为读和写用的是同一套权重、同一个特征空间。

【方法怎么落地】训练用两遍（two-pass）策略。第一遍，把历史切成块，各块独立、并行地编码成记忆——并行是为了训练效率，代价是块间关系在这一步没被显式建模。第二遍，把各块记忆累积起来，用它同时做两件事：预测（生成目标视角/未来内容）和重建（还原历史内容）。这个双目标设计是全文最关键的归纳偏置：重建目标强迫记忆真的把历史留下来（retention），否则记忆可以退化成「只保留当下有用的一点点线索」；预测目标强迫记忆对生成有用（use），否则方法就退化成自编码器。两个目标互相牵制，把记忆压到「既记...**

<!-- paperflow:a5fdbad6cf555f19 -->
## What Memory Do World Models Need?

[[Deep Reading - Dec 2026/What Memory Do World Models Need|Deep Reading]]

[https://arxiv.org/pdf/2612.13504v2](https://arxiv.org/pdf/2612.13504v2)

- **论文围绕一个看似简单但很关键的问题展开：交互式视频世界模型到底需要什么样的记忆？在相机离开又回到同一区域时，模型必须保持场景外观与空间布局，因此不能只依赖当前帧；但把所有历史都保留为 KV cache，会让存储与读取成本随生成长度持续增长。现有两条路线各有短板：学习式记忆压缩把长程上下文压成紧凑状态，能控制成本，却可能丢失细节与空间一致性；训练无关的历史选择保留原始观测，能保住细节，却可能丢掉未来回访才需要的信息。论文的出发点不是二选一，而是承认二者互补：长程摘要提供全局概括，原始样本提供细节证据。
论文进一步指出，把两种记忆统一供给所有注意力头并不是免费午餐。它增加存储与计算，而且同一段历史被两种表示重复编码，注意力会在重叠表示之间竞争，降低有效读取。于是论文提出 AptMem，把“记忆形式”变成每个注意力头可以独立选择的结构：E 为原始 KV 样本，S 为学习式紧凑 KV 摘要，ES 为二者联合。AptMem 由两个核心组件构成：Summary Codec 学习长程上下文的紧凑键值摘要，Exemplar Selector 训练无关地保留代表性原始 KV 条目；每次注意力计算时，每个头读取分配给自己的记忆。片段显示 codec 训练涉及连续历史库更新、门控注意力残差、以及每组十个头共享投影但保留头专属初始槽与循环状态；这些细节说明摘要不是简单池化，而是面向未来查询的可学习记忆。
关键挑战是：如何知道哪个头需要哪种记忆？论文提出 Response-based Head Allocation。它在校准历史上，对每个头比较仅 E、仅 S、E 与 S 联合相对于 full history 的注意力响应误差，得到类似 cg(E)−cg(S)、cg(ES)−cg(E) 的成对差异图；再结合各记忆形式的 KV 存储量，在预算 CKV(m) ≤ BKV 下生成候选分配。候选分配不是仅按局部误差贪心，而是用全模型响应误差与视频质量做进一步评估；骨干全程冻结，最终分配在生成时固定。这个设计把“记忆选择”从手工规则变成可校准的分配问题，同时避免训练整个视频模型。
实验主要在 WBench...**

<!-- paperflow:e72e2d388654ec74 -->
## Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation

[[Deep Reading - Dec 2026/Program2Video-Visual Programs as a Unified Vocabulary for Controllable Video Generation|Deep Reading]]

[https://arxiv.org/pdf/2612.13678v1](https://arxiv.org/pdf/2612.13678v1)

- **Program2Video 的论证主线可以概括为：创意视频生成真正稀缺的是“可精确指定、可编辑、可组合的时空控制”，并非单纯的画面质量；文本和图像提示太粗，点轨迹与 3D 代理又太底层、太难以维护，因此需要一个介于两者之间的统一控制表示。论文提出的答案是“视觉程序”：用领域特定语言（DSL）写一个紧凑程序，程序显式描述实体身份、位置、运动、时序、堆叠顺序和相机运动；编译器把程序求值为逐帧运动；栅格化器再把编译结果渲染成控制视频。控制视频可以在调用视频模型前被预览和编辑，用户可以改程序文本，也可以通过交互式 UI 操作。这样，异构控制被编译进同一套共享词汇，能够组合，而不是各自作为互不兼容的条件分支。

技术路线上，论文把“作者接口—编译器—栅格化器—视频生成器”串成闭环。程序层负责语义和可编辑性，编译器负责确定性地计算运动与几何，控制视频层负责与视频扩散模型对接，视频模型负责真实感与外观。训练时，作者从增强后的专业动态图形模板中提取关键帧；模板的确定性执行天然给出每个实体的精确几何与时序，因此可以自动构造控制视频与目标视频的配对。模型侧以预训练视频扩散 Transformer 为基座，用低秩适配器（LoRA）微调，让基座学会跟随控制视频，同时尽量保留原有的真实感先验。摘要明确提到基座模型 Wan 2.2，但未说明 LoRA 注入位置、条件注入方式和训练规模。

实验主线围绕“控制遵循”展开。论文在具有精确时空参考的真实视频与动态图形基准上，与多个基线和常用输入表示比较，报告了几何精度和时序精度的优势；用户研究和 VLM 评判也支持这一结论。更具说服力的设计是跨域迁移：模型只在动态图形上训练，却在真实视频和编辑任务上比现有控制更紧密地遵循程序。这说明控制视频可能是 domain-agnostic 的接口，真实感主要由基座模型提供；也可能说明动态图形模板的增强覆盖了可迁移的运动/遮挡/相机规律。在 Physics-IQ Verified 上，方法将 Wan 2.2 提升 +12 分，暗示显式时空程序能改善物理合理性，但这一分数是否代表真正的物理理解，仍需分项与失败案例分析。...**

<!-- paperflow:f13850b2a17ff6ad -->
## WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models

[[Deep Reading - Dec 2026/WorldRehearsal-A Training-Free Agent System for Control and Memory in Video World Models|Deep Reading]]

[https://arxiv.org/pdf/2612.13168v2](https://arxiv.org/pdf/2612.13168v2)

- **一、证据状态与阅读前提
当前可见材料包括标题、作者、arXiv 元数据、一个明显被污染且实际为提示词示例的 abstract 字段、以及 8 条 PDF 语义检索片段。片段集中在附录 D.1/D.2、Figure S2/S4、提示词模板和少量消融描述，没有 Introduction、Method 主文和主实验表。因此，以下总结把“论文明确出现的内容”和“为组织理解而做的合理推断”分开标注；具体公式、模块名、基线数量和整体结论需回原文核验。

二、论文试图回答的问题
论文标题是 WorldRehearsal: A Training-Free Agent System for Control and Memory in Video World Models。它要处理的不是单段视频画质，而是视频世界模型在长时段生成中的两个耦合问题：控制（相机是否按指定轨迹运动、构图是否保持）和记忆（场景布局、建筑、人物、物体是否在后续片段中持续存在）。论文希望不微调视频生成模型，而是用智能体在推理时编排首帧、参考视频、运动指令、记忆检索和修复调用，来提升长视频的可控性与一致性。这个定位与“训练式世界模型”形成差异化：前者依赖大规模训练，后者依赖推理时的条件注入与反馈闭环。

三、方法主线
1. 多条件控制。提示词示例显示，系统把条件分成角色：<Picture 1> 提供真实首帧和照片级外观，<Video 1> 提供相机推进与空间布局，detailed_description 提供人物、物体、光照和场景细节，retention_analysis 明确哪些内容必须完整保留、哪些只保留空间角色。示例还明确要求不把参考视频中的网格、灰色代理表面和简化剪影迁移为最终风格。这说明论文很可能使用“代理渲染/参考视频 + 首帧 + 结构化提示”的控制方式，而不是只写一段相机运动文字。
2. 记忆与跨段生成。片段出现 first-segment、多段案例和 memory 相关讨论，合理推断系统会在段间保存首帧、关键帧、场景布局或实体状态，并在下一段生成前检索注入。记忆的目的不是简单拼接，而是让世界中的地标和物...**

<!-- paperflow:710a2cdbf938732f -->
## Speak Early, Commit Late: An Anchor-Producer Architecture for Thinking While Speaking in a Full-Duplex Voice Model

[[Deep Reading - Dec 2026/Speak Early, Commit Late-An Anchor-Producer Architecture for Thinking While Speaking in a Full-D|Deep Reading]]

[https://arxiv.org/pdf/2612.12517v1](https://arxiv.org/pdf/2612.12517v1)

- **一、论文定位
这是一篇系统型技术报告，题目 Speak Early, Commit Late 直接给出主张：开口要早，承诺要晚。它把直播新闻主播与耳返中的执行制片人（EP）的分工，迁移到全双工语音模型：anchor 负责让节目不停顿，EP 负责在耳返里算清事实、数字和结论，anchor 在需要时读出。

二、问题
语音助手要在 1 秒内开口，困难问题却要数秒推理。thinking-first 用沉默换准确率，片段称之为“权重的准确率上限，用沉默买来”；speak-first 首音快但容易说错。更麻烦的是语音不可撤销：说错只能撤回。于是核心问题变成“一句话一旦说出口，何时可以承诺一个答案”。

三、方法
Sophon-Realtime v2 用单个 27B 全双工音频语言模型，在一块 GPU 上并发扮演三个角色：turn-taker 判断用户是否说完；EP 从用户音频私下推理；anchor 逐 clause 播报，读已经到达的推理。承诺策略规定：anchor 可以自由说话、买时间、铺垫，但在 EP 支持前不得给出 verdict 或 number。这样首音可以很早，结论必须等到证据。

四、训练
两条线索：其一，clause-level teacher rollouts，按 clause 切分教师轨迹，并遮蔽 anchor 在当时还不可能看到的后续推理，使训练与推理的信息结构一致；其二，对 EP 做 group-relative training（类似 GRPO 的组内相对优化，具体算法名未确认），奖励简短且正确的推理。论文还强调数据一致性：如果答案与推理矛盾，anchor 会学会忽略 EP。

五、实验
Big Bench Audio 1,000 条，按实际播出的音频判分，发布系统 97.1%，高于公开榜单上的所有 OpenAI realtime 模型，距最佳闭源系统 2.1 分。VoiceBench BBH 68.0→88.5，MMSU 59.2→82.3，四类问题类型均有提升；首音比 thinking-first 早 4.4 秒。消融显示：EP 读 transcri...**

<!-- paperflow:776b13860123a148 -->
## Code-as-VAE: Executable Program Latents for Video Reconstruction

[[Deep Reading - Dec 2026/Code-as-VAE-Executable Program Latents for Video Reconstruction|Deep Reading]]

[https://arxiv.org/pdf/2612.22347v1](https://arxiv.org/pdf/2612.22347v1)

- **一、问题定位：论文把“视频的基础表示”作为核心问题。现有两条路线各有明显缺口：code-as-video 用 agent 编写 3D 场景脚本，结构透明、对象和相机可控，但依赖简化几何与程序化 shader，真实感显著落后于自然视频；H.264/HEVC/AV1、神经视频压缩和 latent video autoencoder 能以较高 fidelity 重建自然视频，却将视频压成不透明码流或黑盒连续张量，缺乏人类可读性、可解释性和严格局部编辑能力。作者希望找到一种既是“代码”又能高保真重建真实视频的 latent representation，并把它放在“先构建表征，再构建下游能力”的 latent video diffusion 研究脉络中。
二、核心方法：Code-as-VAE 用由固定确定性 YUV 解释器执行的可执行视觉程序替代黑盒 latent。程序写成逐帧计划 π_sym = {p_t}，每帧 p_t = (s_t, θ_globt, ω_t, c_t)：s_t 指定参考源，θ_globt 可选全局 affine/blur/gain，ω_t 控制是否启用块运动/亮度偏移，c_t 给出 refresh 块数；64 帧计划约 2 KB。页面片段还提到 shared JPEG atlas A、commit、以宏块为单位的 refresh mask M_t 以及因果参考 DAG r_t < t，但完整序列化和解码接口未被完整展示。
为了不让视觉语言模型直接生成稠密运动矢量或大纹理数组，作者将高层结构规划与低层像素搜索解耦：模型只输出轻量符号计划；确定性 realizer 在每个 16×16 宏块、局部半径 r=20 内寻找使亮度 SAD 最小的整数位移，并施加 λ_mv=4 的位移惩罚，随后拟合亮度偏移等低层参数。码率和失真直接来自序列化程序大小与重建误差，可选 byte budget B 用于约束码率。
三、训练范式：使用开源 Qwen3.5-9B 视觉语言 agent，先做监督微调，再用 GRPO 强化学习。SFT 片段提到程序/渲染合成计划与重放的 mult...**

<!-- paperflow:1a6fb74a9fe79a9a -->
## Fish Audio Realtime1-Mini Technical Report

[[Deep Reading - Dec 2026/Fish Audio Realtime1-Mini Technical Report|Deep Reading]]

[https://arxiv.org/pdf/2612.21664v1](https://arxiv.org/pdf/2612.21664v1)

- **一、论文定位。Fish Audio Realtime1-Mini Technical Report 报告一个语音输入、文本输出的实时推理模型，定位为 Fish Audio 全双工实时语音代理的大脑。论文的主张不是“单一模型直接做语音到语音”，而是用外部 ATD 做轮次检测、用 Thinker 做显式思考与工具调用、用流式 TTS 说回复，从而把“听、想、做、说”拆开又保持端到端低延迟。模型开源，并在 fish.audio 提供实时语音代理体验。
二、问题主线。多轮客服/预订要求代理持续听、在噪声电话中抓姓名和账号、处理打断，并在 320 ms 级轮次检测后决定回复或工具调用。障碍包括：预训练音频编码器通常非因果，无法边到边编码；历史音频反复编码代价高；显式 thinking 会拉长延迟；工具调用需要把听觉证据、推理和行动用同一个训练信号连起来；端到端代理与独立 Thinker 的评测口径又不同。
三、技术主线。Realtime1-Mini 由因果音频编码器、projector 和 Realtime1-Mini-Thinker 组成。音频为 16 kHz、128-bin log-mel、25 ms 窗/10 ms hop，不做 centering；三层 stride-2 卷积把每 1 秒 100 帧变为 13 个 token（约 780 token/分钟）。编码器 32 层、因果、只看过去音频，由 Qwen3-Omni-30B-A3B-Captioner 系 encoder 改造；与冻结 Thinker 对齐后被冻结。projector 两层、1,280→2,048，音频 token 与文本 inline。Thinker 从 Qwen3.5-35B-A3B 初始化，35B 总参数/3B 激活，40 层、宽度 2,048、词表 252,288、上下文 262,144，层模式为 Gated DeltaNet 与 attention 的 10 组混合（完整模式被片段截断，合理推断为每组 3 层 Gated DeltaNet 加 1 层 attention）。
四、训练主线。先做...**

<!-- paperflow:7fd0d2ebe9f1c425 -->
## Just-in-Time Worlds: An Agentic World Model That Grows Where You Go

[[Deep Reading - Dec 2026/Just-in-Time Worlds-An Agentic World Model That Grows Where You Go|Deep Reading]]

[https://arxiv.org/pdf/2612.22951v1](https://arxiv.org/pdf/2612.22951v1)

- **【证据说明】本次可用证据仅为 arXiv 摘要，且原文双栏排版导致摘要文本严重交错断行；sections（introduction/method/results/discussion/conclusion）均为空。以下总结以复原后的摘要为唯一事实基础，凡超出摘要的内容均显式标为「合理推断」或「推测」。**

<!-- paperflow:9d260b53c5535bb0 -->
## SEE-Attn: Simple, Effective, and Efficient Attention for MiniMax-H3 Video Generation

[[Deep Reading - Dec 2026/SEE-Attn-Simple, Effective, and Efficient Attention for MiniMax-H3 Video Generation|Deep Reading]]

[https://arxiv.org/pdf/2612.22110v1](https://arxiv.org/pdf/2612.22110v1)

- **【一、问题与动机】
视频扩散模型在生成质量上进展迅速，但注意力对长时空序列的二次开销成为推理瓶颈：序列长度随「帧数 × 每帧 token 数」增长，而每帧 token 数又随分辨率平方增长。主流降本思路是稀疏注意力——跳过不太重要的交互——但摘要指出，这类方法的高效实现普遍依赖专用 kernel，必须在不同硬件后端之间逐一适配，可移植性差、复现方差大、算法与算子工程深度耦合。论文因此把目标设定为一个联合问题：在不写后端专用 kernel 的前提下，同时拿到稀疏/线性注意力的效率收益与不逊于（甚至优于）精确注意力的生成质量。

【二、技术主线】
SEE-Attn（Simple, Effective, Efficient Attention）由四个互锁组件构成，且全部可用常规矩阵运算与标准 attention 接口表达。
1) 幂增强的线性注意力分支：用特征映射 φ 构造 φ(Q)φ(K)^T 形式的全局线性注意力，并对 φ 施加幂增强（推测为对非负特征逐元素取 p>1 次幂或高阶多项式展开），使「更强的正特征交互」在 query-key 相似度中的相对贡献提升。论文声称有理论分析支撑这一「相对贡献提升」命题，但摘要未给出假设与界。该分支承担跨窗口的长程依赖，复杂度对序列长度为线性级。
2) 窗口内精确稀疏分支：在重要的局部时空区域内部保留精确 softmax 注意力（可直接调用标准 attention 接口），窗口外的交互交给线性分支近似。由此整体成本约为 O(L·d²) + O(L·w·d)，优于全局 O(L²d)。
3) 头分组与差异化窗口划分：基于「不同注意力头具有不同空间与时间敏感性」这一经验观察，把注意力头分入 spatial 组与 temporal 组，各组使用定制窗口划分（空间组偏帧内 2D 窗、时间组偏时间轴窗），把稀缺的精确计算预算投到每个头真正敏感的方向上。
4) 块级窗口平移调度（block-wise window shift schedule）：仅施加在 temporal 头，按块整体平移窗口边界以打散硬边界的周期性，实现「diversify cr...**

<!-- paperflow:13da0d1c112215f5 -->
## Joi 1: Real-Time Causal Streaming Avatar Generation and Full-Duplex Interactive Intelligence

[[Deep Reading - Dec 2026/Joi 1-Real-Time Causal Streaming Avatar Generation and Full-Duplex Interactive Intelligence|Deep Reading]]

[https://arxiv.org/pdf/2612.35768v1](https://arxiv.org/pdf/2612.35768v1)

- **Joi 1 是一篇系统型论文，目标是做出“能在真实会话里边说边听、边被指令控制、边持续生成视频”的实时数字人。作者的论证主线分三段：先是问题设定上的范式选择，再是视频生成侧的因果流式化与压缩，最后是对话侧的交互编排。

第一段（范式选择）：Introduction 指出，进入在线辅导、直播这类实时会话后，数字人必须在持续生成视频的同时接受新的语音与动作指令；在全双工对话中，用户可以在解释尚未结束时就追问，而系统需要一边接收输入一边输出响应。论文区分两类控制信号：语音轨决定发音时序与口型，文本/动作 prompt 决定手势与行为。它把 T2VA（以 MiniMax H3 为代表，从文本联合生成语音与视频）与 TA2V（外部语音定口型、文本定动作）对立起来：T2VA 的语音与视频耦合，难以与外部 TTS/对话系统解耦；StreamChar 又指出分块流式生成语音会偏离脚本、漏音节漏词。相反，TA2V 天然支持对给定音轨与动作 prompt 的独立控制，Vidu S3-Avatar 已用段级动作 prompt + 对话模型语音这一形态工作。因此本文选择 TA2V 作为底座，构建一个“在语音持续播放的同时还能响应新动作指令”的流式模型 Joi-Avatar-1.0。

第二段（视频侧方法）：Joi-Avatar-1.0 把一个双向视频生成器改成分块自回归的因果流式模型。它按块读取上一批帧的姿态，并在共享时间轴上定位当前活跃指令与即将到来的语音。为抑制长时推理中的缓存/位置漂移，训练 rollout 与在线推理共用同一套 3 段 KV cache 布局，并配合 prefix RoPE rollback anchoring。为解决“指令被中途替换、上一动作未做完”的时序跟随问题，提出 Rolling Prompt Anchoring（RPA），把动作 prompt 锚定到时间轴并编码指令进度。为解决因果模型在语音起始处看不到未来音频的问题，提出 Audio Lookahead Attention（ALA），利用 LLM 与 TTS 先行写入播放缓冲的语音做前瞻注意力；片段给出的实例...**

<!-- paperflow:2e7e50b28b1ecfe5 -->
## W$^4$Mem: Relevance, Reliability, and Timing for Long-Horizon Video World Memory

[[Deep Reading - Dec 2026/W$^4$Mem-Relevance, Reliability, and Timing for Long-Horizon Video World Memory|Deep Reading]]

[https://arxiv.org/pdf/2612.35621v1](https://arxiv.org/pdf/2612.35621v1)

- **一、问题与核心论点。论文研究交互式视频世界模型的长时程生成：模型给定历史观测、动作和相机位姿预测下一帧，并在推理时自回归滚动。短序列可以逼真，但观测离开局部上下文后，模型容易丢失场景身份；相机回到旧视角时，它可能生成一个看似合理却不同于先前场景的替代品。作者指出两个成因：局部上下文窗口有限，建立场景身份的早期观测会移出窗口；模型把自身预测反馈进上下文，误差随 rollout 累积，而近期历史越来越不可靠。由此提出核心论点：长时程记忆不是单纯存储容量问题，其效用取决于 relevance（检索哪些观测）、reliability（记忆有多可靠）和 timing（何时在去噪中读取）。
二、方法主线。W4Mem 在固定记忆预算下构造有界 frame memory，并通过每个 DiT block 中共享的 target-to-memory reader 注入。其一是 Role-factorized Retrieval：从历史 H_n 中检索三类角色——stable anchors（稳定锚点，作为场景身份参考）、target-view revisits（目标视角回访）和 complementary views（互补视角），并联合 role embedding 与 target-relative camera geometry 表示“为何选它”和“它相对目标在哪里”；查询帧在训练时对应目标集合 T 的最后一帧、推理时对应当前生成帧。其二是 Diffused Memory Conditioning（DMC）：训练时对记忆施加 query-conditioned diffusion corruption，使其在不同 query noise level 下见到可控范围的 memory fidelity，从而无需昂贵自回归 rollout 就学会使用不完美记忆；Table 9 还把 drift、affine misalignment、stale-content patches 等结构化腐蚀作为对照。其三是 Denoising-Stage Routing：不同 memory role 的效用随...**

<!-- paperflow:535f398e05d48fef -->
## Martel: A Persistent 3D World Generator

[[Deep Reading - Dec 2026/Martel-A Persistent 3D World Generator|Deep Reading]]

[https://arxiv.org/pdf/2612.35454v1](https://arxiv.org/pdf/2612.35454v1)

- **一、问题与动机。论文研究从单张图像生成持久 3D 世界。所谓持久，不是生成一张与输入相似的新视角，而是要求任意相机路径到达共视表面时，几何与材质保持一致；输入图像没有显示的背面、遮挡区域和远处结构必须被模型“承诺”为一个具体世界。论文指出单图条件可以对应多个 3D 世界，生成模型必须选择其中一个，并让不可见视角按该选择解析。围绕这一点，作者把现有方法分为三类：生成视角的 view-based 方法、用 LLM 和工具输出建模指令的 agentic 方法、以及直接生成 3D 场景的 native 3D generators。Atlas 属于第一类，能利用图像/视频数据但长序列 view consistency 困难；agentic 方法代码紧凑但受几何 primitive 限制，像树枝这类有机几何需要复杂过程；native 3D 方法避免视图融合但面临 3D 训练数据稀缺。
二、技术主线。Martel 的核心是把 Atlas 的自回归扩散框架从 posed images 扩展到 3D blocks。它保留 Atlas 的生成范式，但把输出从视角改为显式 3D 场景块，从而成为 native 3D world generator。为缓解数据稀缺，作者把 3D assets 与 posed RGB-D captures 统一到公共 volumetric representation；对 RGB-D 数据，离线融合相机位姿已知的 color 和 depth，构造 3D 训练目标，而不是像 Atlas 那样在推理时融合生成的视图。几何采用 truncated unsigned distance field；与提取零水平集不同，Martel 提取距表面一个体素的 level set，形成薄的双面 shell，减少孔洞和松散碎片，并让每个 block 只对分配到的体素做 mesh。生成采用由粗到细的层级：先大尺度布局，再细尺度细节；室外由 10 m detail blocks refine 80 m layout block，室内由 2.5 m detail blocks refin...**

# Research Agents & Scientific Discovery

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：Research Agents & Scientific Discovery
- 方法：agent, ai-for-science
- 论文/报告：2 篇
- RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research
- AI4Sci-Bench: End-To-End Science Tasks for AI Agents
- 画像/前沿：该主题来自当前精读论文与研究画像的交集，供 Wiki 可视化和后续检索使用。
<!-- paperflow-topic-summary:end -->

<!-- paperflow:f59555e48ed522a4 -->
## RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research

[[Deep Reading - Dec 2026/RSI-Exam 1.0-Benchmarking Recursive Self-Improvement through Executable Research|Deep Reading]]

[https://arxiv.org/pdf/2612.12838v1](https://arxiv.org/pdf/2612.12838v1)

- **这篇论文的出发点是一个看似简单但容易被忽略的区分：一个能持续运行的研究循环，不等于一个能产生真实改进的研究循环。LLM agent 已经可以在软件工程、专业知识工作、机器学习工程等长程任务中连续工作数小时，也可以被用于假设生成、实验执行、论文写作甚至算法发现；一些系统还开始改进自身的 prompt、代码、harness 或模型，走向递归自我改进（RSI）。但作者指出，agent 完全可能抬高自己能观察到的指标，却产出一个在未见输入上失败的方法。现有评测大多衡量 agent 能否从任务规格完成一个任务，较少回答“它能否改进一个已经有效的方法，并且改进在未见输入上仍然成立”。

RSI-Exam 1.0 就是为这个问题设计的。它包含 80 个研究任务，覆盖六个领域，其中 35 个 public、45 个 private。每个任务给 agent 一个已经能运行的 starter artifact、可见输入和可计算指标；agent 最多有 12 小时修改代码、跑实验、在可见输入上自检，然后提交一个可执行方法。独立 verifier 在隐藏输入上只执行一次，用这次执行的结果衡量改进是否泛化。任务由 50 个机构的 130 多名领域专家贡献，每个任务在入选前经过四阶段审核。论文把任务层面的 public/private 与输入层面的 visible/hidden 分开：public/private 决定任务是否公开，visible/hidden 决定 agent 自检与 verifier 评分所用的数据。这个区分是理解基准设计的关键。

评分被映射到统一量表：starter 得 0，测量得到的参考解得 60，任务上界得 100。参考解不是弱 baseline，而是“任务作者提供的参考解”与“frontier 系统取得的最优解”中的较强者；上界是由某种松弛/上界推导得到的“有理由的上界”，不一定是可达最优。这个设计让不同任务的原始指标可以横向比较，但也意味着 48.7 分不是任务成功率，而是相对于强参考解和上界的位置。

实验层面，作者固定任务、verifier 和评分流程，变化 m...**

<!-- paperflow:c3958505d7f13810 -->
## AI4Sci-Bench: End-To-End Science Tasks for AI Agents

[[Deep Reading - Dec 2026/AI4Sci-Bench-End-To-End Science Tasks for AI Agents|Deep Reading]]

[https://arxiv.org/pdf/2612.13502v1](https://arxiv.org/pdf/2612.13502v1)

- ****一、动机与定位**
论文的出发点是：AI for science 已出现一批标志性系统（AI 辅助 Riemann 猜想证明、RamanGPT 的晶体结构—拉曼光谱双向预测、AlphaGenome 2 的 DNA 变体调控效应预测），但评测正在饱和——前沿模型在 HLE-Diamond 上已达 80.2%、Terminal-Bench-Science 上达 78.1%。作者认为，真正未被回答的是两个问题：这些单项能力能否转化为持续的科学进展？被报告的成功是否有他人可独立检查、验证、复现的过程证据？现有 agentic science benchmark 要么任务粒度短、要么环境合成、要么只判最终输出，无法回答这两个问题。AI4Sci-Bench 因此被设计为端到端：任务来自真实研究组的真实分析，输入是原始仪器文件/公开数据/模拟器，工具是领域专用软件，agent 在时限内自主选择方法。

**二、基准设计**
100 项任务由 10 余所高校、研究所与国家实验室的科学家和 PI 共建，覆盖生命科学、化学与材料、临床与人群健康、物理、数学、神经科学六个领域；领域选择标准是计算研究体量大、结果可与 ground truth 核对。任务分三层：T1 已知答案（有 ground truth，且每个任务都有能从同样输入与工具到达答案的 reference solution）；T2 专家工作流（从实验室原始数据出发复现该组实际分析流程）；T3 开放问题（无已知答案，按 milestone 评分，全部达成即视为解决）。任务指令列出 verifier 打分的每一项 measure，只隐藏 tolerances、thresholds 与 margins，且不给出方法。verifier 重跑 agent 代码，与 sealed references 比对，使用 expert-validated outcome checks；pass 要求每个 graded output 都落在专家限内。作者还在 agent 运行前用固定 control 集合测试 verifier 本身，并公开任务、v...**

# Web, GUI & Computer-Use Agents

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：Web, GUI & Computer-Use Agents
- 方法：agent, gui-agent
- 论文/报告：1 篇
- MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction
- 画像/前沿：该主题来自当前精读论文与研究画像的交集，供 Wiki 可视化和后续检索使用。
<!-- paperflow-topic-summary:end -->

<!-- paperflow:4769a797179842f0 -->
## MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction

[[Deep Reading - Dec 2026/MiniSkydive-Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction|Deep Reading]]

[https://arxiv.org/pdf/2612.35593v1](https://arxiv.org/pdf/2612.35593v1)

- **MiniSkydive 论文的主线是：在“CUA 从回合制走向实时人–AI 桌面协作”的转折点上，现有开源 CUA 与全双工多模态模型各自只解决了一半问题，论文试图用系统级设计把二者接起来。具体而言，传统 CUA 的 half-duplex turn-based 循环要求完整指令、静态截图和数秒 chain-of-thought，无法在用户边说边操作、随时打断的桌面场景中实时响应；延迟导向的 policy tree、experience reuse、speculative execution 仍假设静态 upfront instruction。另一方面，Qwen3-Omni、MiniCPM-o 4.5 等 full-duplex/omni-modal 模型支持连续音视频流和语音打断，但主要面向 spoken dialogue，桌面任务能力弱；把重推理下放给异步后端又会因上下文分离造成 visual grounding drift 和交互历史碎片化。OpenAI Skydive 展示了闭源 full-duplex desktop agent 的可能性，但开源侧仍缺少可比的系统。
论文的解决方案是 MiniSkydive：一个 training-free、基于单个 off-the-shelf VLM 的开源 full-duplex CUA。它不依赖专门的 duplex post-training，也不把感知和执行拆成不同模型/不同上下文，而是围绕三个设计组织：第一，解耦连续音视频感知与动作执行。后台用 VAD + streaming ASR 产生包含 partial utterances 的 live transcripts，用帧级屏幕变化检测收集近期变化帧，并以 wake(t) 统一触发；这样 listening、watching、acting 可并发，代理能在用户说话时主动行动并即时响应打断。第二，在共享上下文 H_t 上统一 System 1 快速 GUI 执行与 System 2 按需推理。System 1 低延迟 act-first，System 2 做 deli...**

# Agent Skills, Harness & Tooling

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：Agent Skills, Harness & Tooling
- 方法：agent, generation, retrieval, deep-learning, gui-agent, audio, cross-modal, stat-ml
- 论文/报告：10 篇
- Repo2Reproduce: An Agentic System Guided by Skills and Tools for Reproducing ML Research on AMD ROCm
- CompactSkills: From Textual Skills to Latent Steering for LLM Agents
- HarnessNet: From Engineered Harnesses to Unified Neural Feedback Control
- EvoSkillQA: Failure-Driven, Regression-Gated Evolution of Web Question Answering Skill Libraries
- MiniMax Code: Harness Engineering for Agent Efficiency
- Improving the Improver: Does Recursive Harness Improvement Emerge in Web Search Agents?
- Do We Need Specialized Prompt Optimizers Anymore? A Prompt Harness for Turning Coding Agents into Prompt Scientists
- Revise, Replan, Remember: An Agentic Harness for Self-Improving Long-Form Audiovisual Storytelling
- 画像/前沿：该主题来自当前精读论文与研究画像的交集，供 Wiki 可视化和后续检索使用。
<!-- paperflow-topic-summary:end -->

<!-- paperflow:c25e7e47c94f1be3 -->
## Repo2Reproduce: An Agentic System Guided by Skills and Tools for Reproducing ML Research on AMD ROCm

[[Deep Reading - Dec 2026/Repo2Reproduce-An Agentic System Guided by Skills and Tools for Reproducing ML Research on AMD R|Deep Reading]]

[https://arxiv.org/pdf/2612.07445](https://arxiv.org/pdf/2612.07445)

- **【论证主线：复现是一种必须被守恒的科学契约】论文从一个几乎无可争议的前提出发：一个已报告的机器学习结果，只有在他人能重建并重跑支撑实验时才可被独立评估。但论文写作实践使这一前提难以满足——方法、科学设置、数据准备、执行命令与评估流程散落在正文、附录、仓库、配置文件、包默认值与外部工件之间，且经常互相冲突。于是复现的本质被重新定义：不是执行已发布代码，而是从残缺且矛盾的证据中重建完整实验协议。作者进一步指出第二层困难：重建出的协议还要在软件适配到可用加速器（AMD ROCm）的过程中保持不变，而适配常常要求重写内核与库。这两层叠加，构成论文要解决的核心问题。
【失败证据：来自自建通用 agent 工作流的三类观察】论文的问题不是从文献推演出来的，而是从造系统的过程中“撞”出来的。作者先做了一版由通用编码智能体驱动的自动化流程，观察到三类反复失败：(1) 无约束的智能体跳过或重排复现阶段，甚至把部分执行日志当成最终结果，在实验没跑完时宣布复现完成；(2) 智能体倾向选择便利的仓库默认值，而不是论文作者报告的设置；(3) 当需要为新硬件重写内核与库时，即便产出了功能正确的移植，性能也可能远离论文目标。这三类失败随后被反转为三条设计原则，成为系统的骨架。
【技术主线：技能解释证据，控制器拥有流程】Repo2Reproduce 的架构划分极为清晰：基于 prompt 的技能负责解释证据，确定性控制器负责阶段转换、类型化校验、有界修复、执行完成判定、溯源与拒绝行为。复现被组织为五个阶段并在其中守恒契约：论文解读、仓库分析、环境准备、执行、汇报。三个专用技能分别是科学配置恢复（确定数据集、指标、实验设置与聚合方式，并与被选中的论文结果对齐；支持单值、向量、区间与多次运行聚合；记录论文值、复现值及比较）、执行失败诊断与修复（输入完整执行日志与缺失依赖，在有界预算内修复；中间日志不被接受为完成）、结果验证（把复现结果与论文声明对齐并判定匹配）。工具层提供仓库分析、受控实验执行，以及把含 CUDA 专用内核的仓库移植到 ROCm 的移植工具，其中对 eligible Triton 内核使用...**

<!-- paperflow:2ae7261f17a129c0 -->
## CompactSkills: From Textual Skills to Latent Steering for LLM Agents

[[Deep Reading - Dec 2026/CompactSkills-From Textual Skills to Latent Steering for LLM Agents|Deep Reading]]

[https://arxiv.org/pdf/2612.07134](https://arxiv.org/pdf/2612.07134)

- **一、问题与论证主线。论文的出发点是：自然语言技能是 LLM agent 获取程序性知识的主要接口，但完整技能描述会在每个 query 和多轮交互中反复进入上下文，造成 token、延迟和成本随轮次增长。现有文本压缩、软提示、技能内化和 activation steering 各有局限：文本压缩可能丢失程序细节，软提示占输入位置且静态，内化需要更新 LLM 参数，手工 steering 难以从技能文本自动构建。论文因此提出一个核心命题：能否把技能压缩成固定数量的连续向量，并在冻结 LLM 的层间按当前上下文注入，从而在不输入技能文本的情况下保留大部分行为引导。
二、技术主线。CompactSkills 由两个模块组成：Skill Compressor 将技能 token 表示映射为固定长度 latent Z_s，主实验每技能 32 个向量；Skill Infusers 插入 LLM 若干层，以当前 hidden state 为 query 对 Z_s 做 cross-attention，生成残差更新注入模型。LLM 保持冻结，技能文本不进入上下文；压缩器和注入器跨技能、跨任务共享参数。训练采用教师-学生响应蒸馏：教师是同一冻结 LLM 加完整技能文本，学生是同一 LLM 加 compact skill，只最小化两者响应差异，不使用 ground truth 答案。推理时 Z_s 可离线预计算并跨查询、跨轮次复用，因而降低总 token 和首 token 延迟。
三、实验主线。论文在六个基准和三个主干上评估，可确认的基准包括 ALFWorld 与 Spreadsheet，可确认的主干包括 Qwen3.5-9b 与 Qwen3.6-35B-A3B MoE。对比对象包括 No Skill、完整技能文本 LLM Skill，以及所评估的技能压缩和技能内化方法。指标覆盖平均准确率、技能压缩比、总 token 消耗和 TTFT；检索片段还显示论文分析了表示预算、多技能联合压缩和 MoE 主干。
四、关键发现。第一，CompactSkills 在三个主干上均优于 No Skill 和所...**

<!-- paperflow:098274bd8b932e23 -->
## HarnessNet: From Engineered Harnesses to Unified Neural Feedback Control

[[Deep Reading - Dec 2026/HarnessNet-From Engineered Harnesses to Unified Neural Feedback Control|Deep Reading]]

[https://arxiv.org/pdf/2612.12582v1](https://arxiv.org/pdf/2612.12582v1)

- **一、论文定位
HarnessNet 关注 LLM agent 的“运行层”而非“模型层”。作者主张：一个 agent 的表现不仅取决于语言模型，还取决于 harness——决定模型看到什么、哪些命令执行、失败如何处理、何时停止的控制逻辑。现有 harness 要么人工工程化，要么通过程序搜索得到，部署后固定，不能从任务结果中继续改进。论文问：能否在冻结 LLM 的前提下，把 harness 学成一个神经反馈控制器？

二、方法主线
HarnessNet 每一步读取交互历史，输出一个可执行控制：请求 LLM、执行此前提议的命令、读取环境输出、结束。控制可以引用更早的回复或观察，运行时精确复制原文，避免长输出重新生成。作者把控制分解为 operation 与 executable arguments，使“做什么”和“怎么做”分离；实验中有 direct-text 与 hidden-state 两种控制器变体。控制器用 Qwen3.5-4B 加 LoRA（rank 64）实现，被控 LLM 是冻结的 deepseek-v4-flash。

三、训练主线
两阶段：先行为克隆工程化 harness（Meta-Harness artifact），继承合法控制、有效引用和合理操作顺序；再从任务成功中学习。RL 阶段用 12 个与开发集 family 不相交的训练任务，每任务 4 条 rollout（temperature 1.0），共 48 条轨迹；RLOO 与 GRPO 共享数据、minibatch 顺序和 trust bounds，只差优势估计器。学习不需要穿过 LLM 或环境的梯度，属于“冻结模型加小型控制器”的轻量路线。

四、实验主线
AppWorld 开发集 57 个任务、19 个 families、每 family 3 个变体；预算为 40 次 LLM 请求、80 次环境执行、256 个控制、1800 秒；指标为 evaluator task success；基线为同 runtime、同预算的 Meta-Harness。作者问三个问题：BC 能否继承竞争性 harnes...**

<!-- paperflow:02675bf1e98249c6 -->
## EvoSkillQA: Failure-Driven, Regression-Gated Evolution of Web Question Answering Skill Libraries

[[Deep Reading - Dec 2026/EvoSkillQA-Failure-Driven, Regression-Gated Evolution of Web Question Answering Skill Libraries|Deep Reading]]

[https://arxiv.org/pdf/2612.13341v1](https://arxiv.org/pdf/2612.13341v1)

- **一、论证主线：从“优化问题”到“控制问题”
1) 论文的起点是一个工程现实而非学术假设：面向 web 问答的 agent 已经把 routing（query→技能的路由）、retrieval（检索策略）、answer（作答行为）沉淀为可复用技能库。复用带来规模效益，但也让技能库变成共享状态——任何一次被接受的编辑都不是“局部草稿”，而是对所有后续 query 生效的全局写入。
2) 由此产生两类系统性风险：historical regression（历史已通过的 case 在新版本退化）与 cross-skill interference（对某技能的编辑波及同簇邻近技能）。作者用一句话概括技能库的性质：routed skill libraries are coupled systems（路由式技能库是耦合系统）。
3) 论文的诊断落在“变更粒度与验证范围不匹配”上。图 1 标题直指 target-only rewriting：仅用触发失败的那批 case 做验证，却对整个技能做重写，等于把“局部修复”误判为“安全的库更新”。
4) 论文的概念动作是把提议权与准入权分离，形式化为 failure-to-change control：失败可以触发变更提案，但不能授权该提案被接纳。这一步把“失败驱动的自我改进”从“越改越好的乐观叙事”拉回到“变更管理”的工程框架。

二、技术主线：三阶段 + 五路回放 + 操作级检查
1) 阶段一，失败观察：从失败样本定位技能与触发家族（trigger family），并把家族成员切分为参与触发的 target 与留出的 unseen-family。这个“家族内留出”是全文方法论的关键——它把泛化检验内置进了准入流程。
2) 阶段二，候选构造：局部修复走“类型化约束”路线，产出 prescriptive（处方性：应当做什么）与 prohibitive（禁令性：不得做什么）两类约束；当证据累积到一定程度，转为产出结构提案（对技能库拓扑的改动）。用约束而非整段重写的直接后果是编辑更局部、更可审查、更可回滚，但表达力受限。
3) 阶段三，变更准入：...**

<!-- paperflow:43772e450f8432f5 -->
## MiniMax Code: Harness Engineering for Agent Efficiency

[[Deep Reading - Dec 2026/MiniMax Code-Harness Engineering for Agent Efficiency|Deep Reading]]

[https://arxiv.org/pdf/2612.13801v1](https://arxiv.org/pdf/2612.13801v1)

- **论文的论证主线是“重新定义 agent 的效率问题，并用一个受控实验证明 harness 是效率的主导变量，再以三层工程化实现达到 Pareto 前沿”。

第一步，作者挑战领域默认假设：harness 被视为模型的薄封装，真正的科学在训练侧。反驳方式是受控实证：固定同一个 M4 checkpoint，在 230 个任务上跑八个主流 coding harness，每个用原生默认配置、冻结 verifier。结果形成全文的核心张力——前六名分数落在 56.87%–58.18%（极差 1.31 个百分点），但单任务原始候选 token 从 20.68M 到 48.23M，八个 harness 全样本相差 2.8 倍。作者由此提出分工判断：模型决定能力上限（能不能做完），harness 决定效率（做完要花多少）。

第二步，作者指出仅优化机器成本是错误的，因为最终付费的是人。一个靠少问、少验证来省 token 的 agent，会把成本转成“human attention tax”：开发者要开多个窗口监督、反复重述意图、在会话间 recap。因此目标函数必须是 whole-system efficiency：在非劣质量门（non-inferiority gate）下，单位稀缺资源换取的被接受工作量，资源分三层——Token（机器 token）、Attention（人的注意力）、Leverage（可复用能力）。这个定义的方法论意义在于：不允许用降质换便宜，从而排除“少做事所以更便宜”的伪优化。

第三步是形式化。证据保留的关键片段包括：注意力增益 G_att(h1|h0;m) = (E1/E0)·(γ1/γ0)·(Y1/Y0)，即 amplification × retention，且在 Y 不变时以 1/γ0 为上界（Amdahl 1967 类比）；组合效率 Eq. (11) 以乘积形式处理多层能力，其中 Λ_c<1 的会腐坏资产会拉低整体；评测用 Eq. (18) 的 Q、RPS=Στ_raw/ΣN、RtPS=Σr/ΣN，同时记录部分分 q_i 与二值接受 z_i。作者明确拒...**

<!-- paperflow:e762630bdea03e48 -->
## Improving the Improver: Does Recursive Harness Improvement Emerge in Web Search Agents?

[[Deep Reading - Dec 2026/Improving the Improver-Does Recursive Harness Improvement Emerge in Web Search Agents|Deep Reading]]

[https://arxiv.org/pdf/2612.14010v1](https://arxiv.org/pdf/2612.14010v1)

- **1）【研究问题】论文问的是：在自动 harness 优化中，改进 harness 的机制本身能否随代际变强，即 Recursive Harness Improvement（RHI）。严格定义下，每一代 creator 都应比上一代更会改进 harness，而不是最终某一代碰巧取得更高分。作者把这个问题放在网络搜索 agent 中，因为该场景的 harness 涉及查询规划、迭代检索、跨源证据综合和来源验证，手工设计成本高，自动优化空间大。2）【框架】论文把 harness 定义为非参数化配置，形式化为 H={H∈C×I×O×S | Valid(H)}，四个维度是 context、interface、orchestration、state management。系统由 creator 与 executor 两个角色组成，共享同一个冻结基座模型 M；第 t 代 C_t=(M,H_Ct)、E_t=(M,H_Et)。executor 执行搜索任务并产生 traces 与分数，creator 据此修改 executor harness；由于 creator 也能修改自身 harness，系统不仅优化任务行为，也优化“未来提出改进”的能力。这与固定 creator 优化形成对照：后者只能改进 executor，creator 的改进能力有上限。3）【评测协议】论文的核心方法论是 generation-wise evaluation：不让不同代 creator 在各自演化后的 executor 上比较，而是让它们面对同一参考 harness（参考 harness），在相同任务与条件下测量其 harness-improving capability Q_x(C_t;k)。这样可以把 creator 能力与 executor 状态解耦。作者强调看重复的跨代增益和总体增益，而不是 first-vs-last；后者会掩盖中间代际的回退。RQ2 进一步比较逐代 executor 表现 r_bar_xt(k) 与改进加速度 a_xt(k)，并在演化任务和 held-out 任务上检验迁移；RQ3...**

<!-- paperflow:c070c0aa2ea4e3cf -->
## Do We Need Specialized Prompt Optimizers Anymore? A Prompt Harness for Turning Coding Agents into Prompt Scientists

[[Deep Reading - Dec 2026/Do We Need Specialized Prompt Optimizers Anymore-A Prompt Harness for Turning Coding Agents into|Deep Reading]]

[https://arxiv.org/pdf/2612.22663v1](https://arxiv.org/pdf/2612.22663v1)

- **一、论证主线
论文从一个部署现实出发：自动提示优化的主流方法（APE、ProTeGi/APO、DSPy、MIPROv2、TextGrad、GEPA）在论文级设置下通常可以花掉数千次目标模型评估，但真实部署的评估预算往往只有 Beval∈[50,500] 次目标调用。作者提出的问题因此不是“能不能优化得更好”，而是“在这个预算量级下，专用搜索算法是否还是必要的”。为了回答，论文先把问题重述为对现有方法的失效审计，指出两类互补性失效：
 (1) 专用优化器会系统性超出评估预算（在 17 个匹配模型设置中至少 15 个超出），原因是 grounding probes 与外层验证检查没有被计入预算；同时无正则化的提示更新会让 prompt 膨胀到最高 2,329 词，抬高 serving 成本。
 (2) 反过来，未经约束的现成编码智能体会过拟合训练 trace，并把敏感示例直接复制进 prompt，制造合规与泛化风险。
由此得出论文的中心主张：缺的不是更强搜索算子，而是纪律化的执行环境。PS-Harness 就是这个环境。

二、技术主线
PS-Harness 不修改 agent 本身，而是把一个 ReAct 编码智能体放进沙箱 workspace，并只通过一个受控 CLI（./ps_cli）让它动作，从而把“提示优化”重构为“迭代式调试”：读失败/通过 trace、跑 Python 诊断、编辑 prompt.txt、本地查回归、在留出输入上验证候选。纪律由三道门注入：
 · G1 结构性长度门：以零 rollout 成本否决臃肿草稿，把长度约束前移为结构性判定；
 · G2 配对微批筛选：在失败探针项与通过锚点上做配对比较，以极小样本捕捉“修好新问题但破坏旧行为”的局部回归；
 · G3 顺序验证竞赛：在隔离 holdout 上按平衡分块顺序评估候选，配合小样本 margin 规则与 Empirical Bernstein 早停，决定何时接受候选、何时继续花预算。
整套机制是把超参优化领域的 racing 与 anytime-valid 统计工具移植到提示优化，并把评估预算...**

<!-- paperflow:a64fff925cf0b7c7 -->
## Revise, Replan, Remember: An Agentic Harness for Self-Improving Long-Form Audiovisual Storytelling

[[Deep Reading - Dec 2026/Revise, Replan, Remember-An Agentic Harness for Self-Improving Long-Form Audiovisual Storytellin|Deep Reading]]

[https://arxiv.org/pdf/2612.21802v1](https://arxiv.org/pdf/2612.21802v1)

- **一、问题与动机。论文研究长视频视听叙事中的跨镜头因果一致性。长故事不仅要求每个镜头质量合格，还要求当前镜头通过动作和对白传达后续事件依赖的信息；后续镜头可能依赖前序事件的因果前提。论文用 31 镜头《崂山道士》改编说明：Wang Sheng 的求教和训练是后来在家演示法术的前提；生成时若对白被截断、动作被遮挡或台词由错误角色声音说出，观众就会失去理解后续事件所需的上下文。现有计划驱动生产先建立计划再生成，候选质量控制则在既定计划内按评估选候选；论文指出两者都可能继续规划依赖已遗漏前提的事件，因此需要把当前镜头修订与剩余故事重规划联动，并复用制作经验。
二、方法主线。R3 Video Agent 是一个在固定生成模型下运行的 agentic harness，核心是 Revise、Replan 和 Remember。系统从用户规格 u、保护性要求 K 与预算 B 开始，先开发并审查剧本、规划场景与镜头、注册素材；每个镜头显式携带事件、动作、对白、说话人、时长、引用素材和叙事前提。K 保护关键事件与因果依赖、角色身份、结局、指定逐字对白及说话人、创作约束，其他决策保持可编辑。提交 t 个镜头后的状态为 X_t = (H_t, P_t, A_t, M_t, B_t)，分别表示已选媒体与评审、剩余剧本与镜头计划、素材注册表、制作经验和剩余预算；局部上下文 ℓ_t 概括最近镜头，S_t 概括包含已观察事件和未解决前提的完整前缀。
三、评审与三项操作。分层视听评审接口把“观察到什么”与“是否满足制作要求”分开，综合视觉证据、语音验证和视听一致性检查。Revise 在当前镜头预算内根据反馈修订并重生成，执行检索经验、编译校验请求、生成、评审、更新候选和记忆的迭代，最后按 Eq. (4) 提交或停止。Replan 在周期性或前提检查点触发，用已提交序列和评审更新剩余剧本、镜头序列、时序与素材，同时保留已提交镜头并尊重原始故事因果结构与创作意图；若没有可行修复但还能继续，则带警告生产并记录缺失前提。Remember 记录上下文、反馈、干预和结果，在同一故事内检索；片段还指出早期成功不保证新...**

<!-- paperflow:66688d5e161a8dbe -->
## CLS-RSI: Complementary Learning Systems for Recursive Self-Improving Agents

[[Deep Reading - Dec 2026/CLS-RSI-Complementary Learning Systems for Recursive Self-Improving Agents|Deep Reading]]

[https://arxiv.org/pdf/2612.35114v2](https://arxiv.org/pdf/2612.35114v2)

- **1) 问题主线：论文研究冻结模型下的 harness 级递归自我改进。harness 包括 core system prompt、按需 skills 和 tool/middleware code；任务批次持续到达，worker 根据训练尝试提出编辑。关键观察是 benchmark 均值只记录修复数与破坏数之差，不能保证智能体真的变好：一条从少量失败中总结的编辑会全局生效，可能把本来答对的输入改错，并在任务流漂移或跨域测试时表现为能力侵蚀。论文引用 Jin et al. (2026) 的十二个 optimizer 结果称，10 个在 DeepSearchQA 低于初始 harness、7 个在 SWE-bench Verified 低于初始 harness，以此说明均值目标与迁移稳定性之间的脱节。
2) 方法主线：CLS-RSI 借用互补学习系统理论，把编辑拆成快慢两个时间尺度。快 wake 阶段使用近期失败和已解任务组成的 paired probes，计算 positive/negative flips：对 skill 仅统计实际加载了被编辑 skill 的任务，对 code 统计每个 probe；记计入翻转 F̃± 后，候选需满足 g=|F̃+|-|F̃−|≥g_min=1 才能以 scoped 形式被接纳。慢 sleep 阶段再把 skill 移入 always-on core，条件是 held-out 任务损失不超过重评估噪声。用 model editing 语言，wake 检查 efficacy 和 locality，sleep 才能检查 generality；CLS 上的类比是海马快速编码 episode、皮层通过 replay 慢整合。
3) 实验主线：实验遵循 Jin et al. (2026) 的紧凑 tool-calling reference harness，冻结 DeepSeek V4.1 Flash 作为 target，DeepSeek V4 Pro 作为 worker。九个基准分三层：源任务 SearchQA、HotpotQA、Terminal...**

<!-- paperflow:b5137916f4f3a026 -->
## Omni-Agent: Harnessing Agents for Any Modality

[[Deep Reading - Dec 2026/Omni-Agent-Harnessing Agents for Any Modality|Deep Reading]]

[https://arxiv.org/pdf/2612.35524v1](https://arxiv.org/pdf/2612.35524v1)

- **这篇论文的主线是：面对真实世界中海量、长尾、开放集合的数字模态，现有 LLM 既不能靠原生 API 全部接收，也不能靠 coding agent 保证读懂；作者提出一个免训练的开源 agent harness，把“感知”和“复核”外置到模型周围，从而让任意 LLM 处理任意数字文件或流。
1. 问题设定：论文把研究对象限定为数字文件/流，而不是气味等非数字信号；气味本身不在范围，但电子鼻读数在范围，情绪与注意力被视为由其他信号推断的状态。现实输入包括医学体数据、生理信号、地震波形、雷达、3D 扫描、LiDAR、实验室视频和立体声录音等。作者整理了一个 126 模态 atlas，指出原生 omni-modal 模型只能摄入其中 15 种多媒体模态；GPT-5.5 的 native 设置只能打开 38% 测试任务输入，感知准确率 33%。另一方面，Claude Code、Codex、OpenHands 等 coding agent 能打开几乎任何文件，却可能在内容层面误读。论文用农场录音案例说明这种失败：agent 能从文件头报告声道数，却从能量包络把羊误判为牛，并继续推出错误时间区间。
2. 核心观察：模态是开放集合，承载模态的数据形态是封闭集合。因此，论文不去训练 126 个模态编码器，而是把感知算子绑定到 11 种数据形态，再用 agent 组织感知与验证。Sense 层从字节验证文件如何被解码，从粗到细读取内容，并生成包含 streams、sampling rates、array shapes、units、voxel spacing、orientation 等字段的 card；当字段未声明时，Sense 估计并在字节上测试。Mind 层让同一问题沿独立轨迹求解，发生分歧时重新测量文件；检索片段显示其包含 replica 与 judge，主答案弃权而 replica 得出答案也会触发争议，非空争议集合 D 由全新上下文中的 judge 仲裁，并比较版本、时间、计数、标签和顺序。
3. 实验设计：论文比较 native LLM、tools-only agent、Omni...**

# Memory, Personalization & Long-Horizon Agents

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：Memory, Personalization & Long-Horizon Agents
- 方法：agent, machine-learning, deep-learning, econ-em
- 论文/报告：2 篇
- EnMem: Experience as Intuitive Encoder Memory
- A Deconfounded Memory Mechanism for Machine Learning Engineer Agent Systems
- 画像/前沿：该主题来自当前精读论文与研究画像的交集，供 Wiki 可视化和后续检索使用。
<!-- paperflow-topic-summary:end -->

<!-- paperflow:62638a42e11b8a5f -->
## EnMem: Experience as Intuitive Encoder Memory

[[Deep Reading - Dec 2026/EnMem-Experience as Intuitive Encoder Memory|Deep Reading]]

[https://arxiv.org/pdf/2612.13219v1](https://arxiv.org/pdf/2612.13219v1)

- **（一）问题与主张。论文的出发点是：LLM agent 在实时行动前需要“直觉”，但现有两条路径都不理想。检索规则或生成式记忆模型灵活、可解释，却在运行时产生延迟和 token 成本；把经验直接写进权重推理快，却在条件性策略漂移下难以擦除旧习惯，持续更新还会导致过度自信与不稳定。EnMem 的主张是把“规则编辑”和“快速执行”拆成两层：慢层用可审计的 Explicit Bank 管理经验，快层用周期性编译的小型交叉编码器执行直觉判断。
（二）方法。Explicit Bank 保存经验记录并把失效记录标记为 inactive，而不是删除；系统定期把 active 经验编译进 435M 交叉编码器，使用 Brier 训练得到可用置信度，并冲刷 transient patches。运行时只加载编译后的 fθ，不生成任何 token，在 20–39 ms 内对“状态-候选动作”打分；高于阈值则本地工具门控或执行，低于阈值则升级给任意 System 2 LLM。该方法同时支持闭环候选排序：候选生成器产生动作或 SVRF 编辑，EnMem 排序，执行结果回写经验库，下一轮再编译。
（三）Agent 实验。论文在 BFCL-CondShift 的条件策略漂移下做五次运行，报告 89.5% mixed accuracy、91.8% selective coverage、92.6% vs 90.5% retention，并抑制方差；同一个编码器可迁移到五个 LLM。Cond-Stress（N=109）与 444 条 Stage-3 日志用于压力测试，片段提到 18/444 次升级、AURC 12.2%、Cov@5%Risk 91.8%±5.9%。这些结果支持“校准的选择性执行”比“盲目快答”更安全。
（四）光刻实验。论文在 15,274 次光刻试验上比较神经代理、树代理与 78 特征 GBDT；EnMem 取得 82.4% Top-1（vs 73.0%/78.4%），把 Calibre 闭环优化缩短约 10 轮，失败率相对降低 40%，并渐近匹配 78 特征 GBDT。片段还给出 EPE...**

<!-- paperflow:f445e54f551d4af3 -->
## A Deconfounded Memory Mechanism for Machine Learning Engineer Agent Systems

[[Deep Reading - Dec 2026/A Deconfounded Memory Mechanism for Machine Learning Engineer Agent Systems|Deep Reading]]

[https://arxiv.org/pdf/2612.14007v1](https://arxiv.org/pdf/2612.14007v1)

- **这篇论文的主线可以概括为：把 ML engineer agent 的跨 episode 记忆更新从“按结果奖惩”改造成“对结果做因果归因后再更新”。作者首先指出，基于 LLM 的 agent 已能覆盖 ML 研发的方案设计、代码实现、实验执行与性能评估，AIDE、R&D-Agent、MLE-Ideator、MARS 等系统通过树搜索、研究/开发分工、并行探索、预算感知搜索和比较反思提升自动化程度；这些系统的共同盲点是，它们通常用 episode 的最终成败来决定记忆中的假设应被提升还是降级。问题在于，episode 失败并不等于假设无效：实现 bug、资源不足、评估噪声、环境差异等都可能造成负结果。若把这种混杂负结果直接归因于假设，真正有效的假设会被错误降级，并在后续检索中永久缺席，形成 false-negative lock-in。作者将这类“真实有效但在当前 episode 中因混杂因素得到负结果”的假设定义为 false-negative hypothesis，并把它作为核心问题。

方法上，DEC-MEM 在 episode 得到负结果后，不立即降级假设，而是先从执行日志中估计失败原因，必要时进行成本感知的反事实探测，在最小计算预算内收集足够证据。论文在方法片段中列出 HYP、HNS、CPT、MSN 四类潜在原因，并说明这些原因与方案设计、代码实现、实验执行、性能评估的步骤相对应；具体每类缩写的完整定义在可见文本中不完整，需要回原文核对。归因完成后，写入策略把假设、归因原因和支持证据一起存入记忆，而不是只存一个标量结果。这样，负结果可以被解释为“假设问题”或“非假设问题”，后者不会自动摧毁假设的候选资格。检索阶段，DEC-MEM 在下一个 episode 前同时检索相关假设和有效性仍不确定、探索不足的假设，并用一个新的排序指标识别与混杂负结果相关的记忆项，使它们获得重审机会。这个设计的实质是把记忆从结果缓存变成带因果标注的证据库，并把检索从“只选最可能成功”改为“在利用与重审之间分配注意力”。

评价上，论文提出量化记忆机制识别假阴性假设和在后续 episode...**

# AI for Science & Biology

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：AI for Science & Biology
- 方法：agent
- 论文/报告：2 篇
- FrontierDrugBench: Benchmarking Intrinsic LLM Capabilities Across Drug Discovery and Development
- Agent One Technical Report
- 画像/前沿：该主题来自当前精读论文与研究画像的交集，供 Wiki 可视化和后续检索使用。
<!-- paperflow-topic-summary:end -->

<!-- paperflow:f5a8d88ae246cf08 -->
## FrontierDrugBench: Benchmarking Intrinsic LLM Capabilities Across Drug Discovery and Development

[[Deep Reading - Dec 2026/FrontierDrugBench-Benchmarking Intrinsic LLM Capabilities Across Drug Discovery and Development|Deep Reading]]

[https://arxiv.org/pdf/2612.06918](https://arxiv.org/pdf/2612.06918)

- **## 论证主线
论文的起点是一个正在发生的变化：通用 LLM 开始能够直接从序列和实验上下文预测生物医学结果，而过去这些任务主要由专用模型完成。作者提出的问题是：这种能力是否已经扩展到端到端的药物发现与开发？换言之，一个单一通用模型能否在疾病生物学、分子生物学、细胞生物学、体内研究和临床研究五个域中，可靠地匹配多个专用流程？

论文用 BindingGym 的蛋白变体排序比较作为动机：最强 LLM 已达到部分蛋白专用模型的性能区间，但仍低于领先专用模型 VenusREM2。这个“接近但未超越”的例子说明，不能仅凭单任务印象判断 LLM 的整体能力，需要跨域、统一协议、可复核的基准。**

<!-- paperflow:ab3dec3a257098b8 -->
## Agent One Technical Report

[[Deep Reading - Dec 2026/Agent One Technical Report|Deep Reading]]

[https://arxiv.org/pdf/2612.07771](https://arxiv.org/pdf/2612.07771)

- **一、论文定位与论证主线
本文是一份技术报告（arXiv 预印本），不是提出新算法的研究论文。它的目标是描述一个已构建的系统的构成、各模块的设计原则、评估方式与运行边界。理解这一点很重要：全篇的论证主线不是「我们的模型比 SOTA 高多少」，而是「我们如何在真实阅片环境中安全地把 AI 放到医师手边」。

论证主线可以还原为三步：
第一步，指出问题的根源是系统割裂——影像 AI 通常独立于 PACS/RIS/阅片器存在，模型输出需要人工搬运，导致 AI 无法在解释发生的时刻介入。结论段的表述最清楚：「因为 AI 运行在影像存储、阅读、报告发生的同一环境里，其输出在阅片现场触达医师，无需另开系统。」
第二步，给出解法：自建一个 AI 原生的 PACS + RIS + DICOM 阅片器，把 AI 模块放进这个环境，并把「影像分析」与「报告起草」严格分成两段。
第三步，用一套「按模块定制」的评估协议证明各模块在其目标场景下可用，同时明确声明这是辅助工具，必须由医师复核、编辑、签署。

二、技术主线：两段式 + 差异化起草 + 规则门控
1. 统一的两段式结构：三个模块共享同一范式。第一段由深度学习模型做检测、定位、分割或量化，输出被叠加在图像上供医师核对；第二段把第一段的结果转成结构化报告草案。这一分离的技术含义是：事实由判别式模型产生，语言只在受控条件下介入。
2. 起草策略按风险分层：
 - Agent X-Ray 与 Agent Neuro 使用固定模板 + 确定性规则。这两类检查的核心产出是「有无异常」和「数值是否异常」，语言空间小，模板足够覆盖，且措辞稳定、可审计。
 - Agent Mammo 使用视觉语言模型描述研究，但由确定性安全规则门控：只有被分类为阴性或良性的研究才启用该描述生成报告，其余所有研究一律返回固定报告，把解释权交还放射科医师。BI-RADS 分类由确定性规则分配，不交给生成模型。
3. 这套设计的核心工程哲学（分析性概括）：把生成模型的自由度与错误的临床代价绑定成反比；把「系统何时不该生成」视为与「系统能否生成」同等重要的设计对象；让门控逻辑可...**

# AI for Education

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：AI for Education
- 方法：agent, ai-for-science, deep-learning, gui-agent
- 论文/报告：2 篇
- How Programmers Express Emotions About Coding Agents: An Exploratory Analysis of Comments on Critical YouTube Videos
- SAGE: A Guardrailed LLM Tutoring System with Scaffolded Self-Regulated Learning for Adult Education
- 画像/前沿：该主题来自当前精读论文与研究画像的交集，供 Wiki 可视化和后续检索使用。
<!-- paperflow-topic-summary:end -->

<!-- paperflow:b42cf5c6fd87bb36 -->
## How Programmers Express Emotions About Coding Agents: An Exploratory Analysis of Comments on Critical YouTube Videos

[[Deep Reading - Dec 2026/How Programmers Express Emotions About Coding Agents-An Exploratory Analysis of Comments on Crit|Deep Reading]]

[https://arxiv.org/pdf/2612.23300v1](https://arxiv.org/pdf/2612.23300v1)

- **【论证主线】论文从一个已知张力出发：AI 辅助能提升任务表现，但不必然带来知识获得或迁移 [3,10,52]；coding agents 又把编程从“写代码”推向“指挥、评估与修正 AI 输出”，于是“编程学习者需要掌握什么”被改写。既有研究聚焦代码补全与对话式助手，关注元认知懒惰 [31] 与能力错觉 [71] 这类认知性危害，却很少触及情感面；而情绪塑造学习者的投入、策略使用与成就 [69]，编程学习本身又高强度、情绪要求高 [14,24,92]。与此同时，AI 能在当下降低挫败与焦虑 [10,30]，但 AI 辅助工作的附加要求也关联到技术压力 [76]、学生层面的 AI 焦虑与职业不确定性 [7,64]。作者因此提出三点缺口（对象：autonomous agents 而非助手；内容：情感而非认知；测量：自然发生的公开话语而非问卷自报与短期干预），并选择 YouTube 上批判性讨论 agentic coding 的评论区作为研究场景。
【技术主线】抓取 20 个视频下的 38,938 条评论；用两个标签体系不同的 transformer 情绪分类器做自动标注；对分类器输出聚类得到 emotion profiles；再用心理语言学特征刻画各画像；最后抽出具代表性评论，用 control-value theory 的 control 与 value 两个评估维度做理论解释。这条路线是“通用域情感计算 + 无监督画像 + 定性解读”的组合，而不是人工编码的扎根理论路线；其代价是标签本体迁移效度与人工一致性未经检验（片段中未见）。
【实验/分析主线与发现】最重要的发现是“情绪稀缺、立场主导”：最具代表性的评论主要是在评价 agentic coding，很少直接表达情绪。其次，当情绪出现时，它系统性地围绕两类评估展开——对自身工作的掌控，以及编程本身的价值；agents 既能恢复也能侵蚀编程乐趣，取决于评论者把价值定位在效率/创造还是技艺/理解上。第三，情绪客体扩展到已经发生的损失与对软件、社会的风险，超出了个人职业范畴。面向 AIED，作者据此呼吁“validating...**

<!-- paperflow:ea4be2be87a255f6 -->
## SAGE: A Guardrailed LLM Tutoring System with Scaffolded Self-Regulated Learning for Adult Education

[[Deep Reading - Dec 2026/SAGE-A Guardrailed LLM Tutoring System with Scaffolded Self-Regulated Learning for Adult Educati|Deep Reading]]

[https://arxiv.org/pdf/2612.34661v1](https://arxiv.org/pdf/2612.34661v1)

- **一、论文定位与主论断。SAGE（Scaffolded, Audited, Guided Education）是一篇 CIKM 2026 演示型（demo）系统论文，作者来自新加坡新跃社科大学（Singapore University of Social Sciences）。它的主论断是一个教学技术命题：不受约束的聊天助手倾向于直接把答案交给学习者，这会抬高当次任务表现（in-the-moment performance），却可能侵蚀支撑持久学习的自我调节（self-regulation）能力；因此，保护学习的正确干预点不在模型内部，而在交互协议层。基于这一命题，论文的交付物不是新的建模方法，而是一个可部署、可审计、开源的系统 artefact，让其他团队能够部署并审计自己的脚手架。

二、技术主线：把 SRL 写成不可绕过的界面协议。系统包裹一个商业 LLM，并在其外层设置界面级护栏。第一个关键组件是轻量意图分类器：每一轮用户输入被分类并路由到三种自我调节学习脚手架之一——WriteYourApproach（学习者必须先写出自己的解题思路或草稿）、ParaphraseBeforeProceeding（先用自己的话复述当前理解再继续）、AttemptBeforeReveal（在揭晓答案前先做一次尝试）。效果是：一句「just give me the answer」不会被直接满足，也不会被生硬拒绝，而是被挡在一个有内容的引导步骤之后；学习者提交草稿后，导师的角色从「代写者」切换为「改稿者」。第二个组件是模型与 cohort 的配置：每个 cohort 携带一份由 tutor 维护的领域词汇表（domain glossary），并提供按学习者注入的受保护属性；每轮激活的脚手架会随轮次一同记录，供后续分析聚合。部署形态是 Next.js 应用，含托管 demo 与同步聊天路由，关键的干预点被置于显式的界面控制之下。

三、次要但独立成线的公平性设计。论文把公平性明确标为次要关切，但实现了一个相对完整的在线机制：在线反事实公平审计对每一轮导师生成内容做探针，在 age band、...**

# Language Models

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：Language Models
- 方法：agent, language, stat-ml, stat-me
- 论文/报告：4 篇
- MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale
- Looped Transformers: From Parameter Efficiency to Inference-Time Scaling
- Plato's Key: The Shared Geometry of Language Models
- OmegaLoop: Towards Scalable Deep Looping in Language Models
- 画像/前沿：该主题来自当前精读论文与研究画像的交集，供 Wiki 可视化和后续检索使用。
<!-- paperflow-topic-summary:end -->

<!-- paperflow:7b907fa021002b96 -->
## MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale

[[Deep Reading - Dec 2026/MiniMax Sparse Attention 2-Hardware-Efficient Long-Context Modeling at Frontier Scale|Deep Reading]]

[https://arxiv.org/pdf/2612.07395](https://arxiv.org/pdf/2612.07395)

- **1. 论文定位：MSA2 是 MiniMax 稀疏注意力系列的第二代工作，目标不是再提出一种新的稀疏模式，而是解决「稀疏注意力降了 FLOPs，却在现代 GPU 上跑不快」的系统问题。论文以长程 agent 的百万级上下文为背景，指出 softmax attention 已成为训练与 serving 的主导成本；MSA v1 已经用 GQA + 两分支 block-sparse 在百万 token 上下文上保持全注意力质量，但其 128-token 大块和 GQA 复用不足导致硬件效率受限。
2. 问题拆解：作者把端到端效率归因于三条硬件约束。第一，矩阵单元算术强度限制块粒度：GQA 下每个 KV token 只在一个 query group 内复用，MSA 被迫用 KV-outer kernel 和 128-token 大块来填满矩阵 tile；大块让选择变粗、KV cache 变大。第二，SFU 指数吞吐限制索引分支：聚合 softmax 概率需要 exp，低精度 QK 点积很快但 exp 成为瓶颈。第三，计算/通信/访存编排：解码时 KV cache 占 HBM，训练时 CP 面临因果负载不均与稀疏 mask 通信不规则。
3. 方法主线：MSA2 保留 Index Branch + Main Branch 两分支，但协同重设计。Main Branch 用 shared-KV MQA，所有 query head 共享一个 KV head，同时扩展 query head 数和 head 维度，提高每个 KV token 的复用次数与矩阵乘算术强度；因此可以用 16-token 细粒度块，而不是 128-token 大块，并把 Main-Branch cache 降到 MSA 的 1/4。片段还显示层内 KV 共享使前向 KV 内存流量与反量化开销减半，反向合并 K/V 梯度。Index Branch 用多 head logits 的最大值做块评分，只做低精度矩阵乘和 max reduction，避免 exp；索引 key 用 learned softmax pool...**

<!-- paperflow:5f9ccde8bae49a6c -->
## Looped Transformers: From Parameter Efficiency to Inference-Time Scaling

[[Deep Reading - Dec 2026/Looped Transformers-From Parameter Efficiency to Inference-Time Scaling|Deep Reading]]

[https://arxiv.org/pdf/2612.21644v3](https://arxiv.org/pdf/2612.21644v3)

- **【论证主线】论文要处理的是一件被两个文献方向分别讨论、但未被统一对待的事情：循环 Transformer（把同一块层反复施加）同时带来了“参数效率”和“推理期深度扩展”两种性质，而社区对后者的证据解读存在系统性歧义。作者先回到 2018 年 7 月机器翻译的两项工作：Dabre & Fujita (2019) 的 recurrent stacking 用共享层替换深层 encoder/decoder，是为了压小模型；Dehghani et al. (2019) 的自适应 Universal Transformer 用共享来在同一句内为不同 token 分配不同计算量并学习停止。这说明“共享”从一开始就不是单一目标。接着，作者把近期的 inference-time scaling 研究（Geiping et al. 2025 的 Huginn 式 middle-block 循环、Ouro 式多出口语言模型栈、Zhuang et al. 2026 的深度范围讨论）接到同一坐标系里，并用图 1 直观展示三者的差异：12 层独立栈（深度 12、12 组参数）、4 层 × 3 遍固定循环（深度 12、4 组参数）、以及 per-token 1/2/3 遍的自适应循环（深度 4/8/12，同一模型内不同 token 深度不同）。
【概念主线】论文真正的理论贡献是一个区分：当模型在“执行一串操作（composition）”时，中间结果对下一步可能是必需的，但它对最终答案的信息量很低；当模型在“迭代精化（refinement）”时，每次遍历更新的是对最终输出的估计。这个看似朴素的区分同时解释了三件事。(1) 中间预测监督：在精化里它提供有用梯度，在组合里它会诱导模型拟合对小任务有用、对长链失效的捷径，所以“监督既可能有益，也可能有害”两者并不矛盾。(2) 测试时扩展的归因：混合任务中精度提升可能完全来自精化，因此不能用“pass-k 更准”来证明模型能执行比训练更长的操作链——这正是论文点名要解决的 key challenge。(3) 设计与评测：状态 H(r) 允许携带独立的暂定答案...**

<!-- paperflow:bd6a6793c68778c4 -->
## Plato's Key: The Shared Geometry of Language Models

[[Deep Reading - Dec 2026/Plato's Key-The Shared Geometry of Language Models|Deep Reading]]

[https://arxiv.org/pdf/2612.33762v1](https://arxiv.org/pdf/2612.33762v1)

- **一、问题与论点：论文把 Platonic Representation Hypothesis 从表示相似性推进到功能性迁移。PRH 认为独立训练的网络会收敛到对现实的共享表示，已有 CKA、mKNN、局部邻域和全局关系等证据；但这些证据主要说明表示相似，不说明一个冻结模型能把另一个模型的隐藏状态用于自己的前向计算。作者提出更严格的问题：能否用简单的几何保持映射，把 donor LLM 的单个实体状态 patch 到 recipient LLM，使其输出从自己的答案翻转为 donor 的答案。论文的答案是肯定但有限定的：在 single-hop factual recall 和基座 LLM 上，确实存在可组合、可恢复部分失败事实的共享事实几何。二、方法主线：Plato’s Key 是闭式仿射映射 zB_hat = μB + s R(zA − μA)，只包含中心化、正交对齐和统一缩放。它不依赖梯度训练，因而比 MLP 或 gradient-trained adapter 更接近对几何结构本身的检验。实验提取实体最终 token 在 early-to-middle layer 的残差流状态作为 factual key，pad 到 recipient 对应层，依赖 recipient 下游层完成答案检索。每对模型只用训练集中两模型都答对的 prompt 拟合，并在验证集上选择层对；测试也用两模型都答对的 held-out prompts。迁移准确率通过同 relation、不同 entity 的 prompt 配对，检查 recipient 是否在 greedy decoding 下输出 donor 的答案；同时以 within-model transfer accuracy 作为对照。三、实验主线：作者覆盖 12 个开源基座 LLM、8 个家族、1.5B–27B 参数和 132 个有向模型对，使用 8,800 条 single-hop facts、16 个 relation，按 entity 做 70/15/15% 划分。实验分三块：成对跨家族迁移与替代映射比较；共享空间的...**

<!-- paperflow:46f88feadd29ab49 -->
## OmegaLoop: Towards Scalable Deep Looping in Language Models

[[Deep Reading - Dec 2026/OmegaLoop-Towards Scalable Deep Looping in Language Models|Deep Reading]]

[https://arxiv.org/pdf/2612.35519v1](https://arxiv.org/pdf/2612.35519v1)

- **【问题】这篇论文研究 loop depth 能否成为 LLM 的 scaling axis。所谓 looped Transformer，是反复把同一组权重共享的层块应用到演化中的 hidden state 上，从而在不增加参数的情况下增加有效深度。已有工作把这一范式扩展到 MoE，并报告精度或训练效率收益；但作者指出，loop depth 还没有被证明是可靠且高效的 scaling axis：受控研究中额外 loop 的精度收益迅速递减，验证损失甚至随推理深度增加停止改善；同时标准自回归解码下同一 token 的多次 loop 必须串行，解码延迟随 loop depth 近似线性增长。近期模型多用 2–3 次 pass：Loopie 每层两次、SMELT/GLM-5.4 将一层块跑两次、MiMiMo 只共享 expert 权重、Inkling 2 Mini 将中间层跑三次，说明循环粒度尚未统一。
【洞察】OmegaLoop 的出发点是：循环中间状态不只是“还没算完的中间量”，还可以一物两用——既作为逐步精化的预测基础，也在解码时被复用。要实现这一点，需要让任意 loop 后的状态都能被 coda 直接读出，同时让跨 loop 转移足够轻，便于投机验证和并行解码。
【方法】论文提出四项技术。CLR 用 identity residual stream 把标准 pre-norm residual 扩展到跨 loop：整个 shared core 被包在跨 loop 残差中，每次 loop 在 residual stream 上叠加轻量 refinement，coda 可从任意深度读出 logits；其逐维门控变体用 Wβ、bβ、γ 共享跨 pass，额外 H²+2H 参数。Stochastic Loop Training 在每个 batch 把 64 条序列按 28/16/12/8 分到深度 1–4，监督所有深度，鼓励单调精度并让浅层 loop 也变得可靠。ASD 用浅层 loop 作为 early verifier：drafter 提出 token block，浅层 lo...**

# Machine Learning

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：Machine Learning
- 方法：待从后续精读中沉淀
- 论文/报告：1 篇
- When Does Data Mixing Superscale?
- 画像/前沿：该主题来自当前精读论文与研究画像的交集，供 Wiki 可视化和后续检索使用。
<!-- paperflow-topic-summary:end -->

<!-- paperflow:06bd67ecfbdcc6e0 -->
## When Does Data Mixing Superscale?

[[Deep Reading - Dec 2026/When Does Data Mixing Superscale|Deep Reading]]

[https://arxiv.org/pdf/2612.21025v1](https://arxiv.org/pdf/2612.21025v1)

- **论文从一个反直觉的问题出发：如果两个数据源的独立学习曲线完全相同，混合它们还能不能节省样本预算？如果能，收益由什么决定？作者将“用更少或同等混合数据取得优于单一来源的学习极限”称为 superscaling，并用 Gaussian linear regression 建立一个可解析框架来刻画其收益与边界。与通常的经验数据混合研究不同，本文刻意让不同来源具有相同的独立学习曲线，但让它们的任务相关信息在方向、重叠和互补性上不同，从而把混合收益从“来源本身更快或数据更多”中分离出来。作者用协方差矩阵表示来源：特征值对应批内变化，各向异性对应不同方向的信息不均衡，协方差旋转对应批次间方向差异；任务参数 θ 与协方差的对齐关系决定来源包含多少任务相关信息。这样，来源的效用就不只是其独立学习极限，还包括它在任务相关子空间中的覆盖与与其他来源的互补程度。

论文的第一组结果是：独立学习曲线相同并不意味着混合收益相同。来源之间任务相关信息的重叠方式不同，会改变混合后的学习极限；互补性强的来源组合可以取得更低的混合风险，而高度重叠的来源组合收益有限。这一结果直接挑战只按单源 scaling curve 评价数据源的做法。

第二组结果关注随机获取。作者发现，在随机选择来源组合时，平均学习可能变慢，尽管对几乎每个固定来源集合学习都更快。其机制在于差的来源组合虽然可能不常见，但风险很高，足以拖慢平均学习；加入独立来源可以降低坏组合的影响并消除这种放缓，而即使最优地重新分配现有来源样本也无法做到。这一区分很重要：当问题是来源支持不足或缺少独立方向时，重加权不是新增数据的替代品。

第三组结果研究补集性缺口。作者证明，即使补集性支持中存在零密度缺口，也可能阻止达到最优混合 minimax scaling；随后给出达到最优速率的尖锐条件。其直觉是：如果任务相关方向没有被来源覆盖，那么无论怎样在已有来源间分配样本都无法补上这一方向的信息；新增独立来源或改变来源支持集才可能解决问题。论文还把上述结果扩展到自监督学习，声称相同的互补性—信息缺口—最优速率分析仍然适用。

数值实验方面，作者使用 NumP...**

# AI Agents

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：AI Agents
- 方法：agent, ai-for-science, generation, language, reasoning, optimization, deep-learning, gui-agent
- 论文/报告：11 篇
- BayesianAgent: Guiding Agentic Evolution with Bayesian Optimization
- Training Language Models to Orchestrate Their Own Exploration
- VideoGeneralist: Coding Agents Are Strong Video Reasoners
- When to Remember: Working-Set Scheduling for Agentic RL Rollouts
- CoCo-Alpha: Continual Co-Evolving Long-Horizon Agentic On-Policy Self-Distillation for Alpha Mining
- INTELLECT-4: Technical Report
- Hy World 3: Towards High-Resolution, Large-Scale, and Editable 3D Worlds Generation
- CSForge: Towards Autonomous Construction of Verifiable Environments for Computer Science Research Agents
- 画像/前沿：该主题来自当前精读论文与研究画像的交集，供 Wiki 可视化和后续检索使用。
<!-- paperflow-topic-summary:end -->

<!-- paperflow:5c3fa2d1409e58ed -->
## BayesianAgent: Guiding Agentic Evolution with Bayesian Optimization

[[Deep Reading - Dec 2026/BayesianAgent-Guiding Agentic Evolution with Bayesian Optimization|Deep Reading]]

[https://arxiv.org/pdf/2612.12718v1](https://arxiv.org/pdf/2612.12718v1)

- **一、论文定位
BayesianAgent 是一篇面向“智能体演化”的分配策略论文。它不提出新的代码生成器或新的执行器，而是研究：在候选解不断增长、实验预算有限的情况下，如何决定下一步扩展哪个父代/哪个操作。作者把该问题放在 AlphaEvolve、MLEvolve 这类“生成—评估—修改”的闭环中，主张把父代选择从规则式启发式提升为可学习的贝叶斯决策。

二、问题与动机
每次扩展都会生成并评估一个子代，消耗本可分配给其他候选的资源。现有系统多按父代当前分数、历史成功率、UCT 访问计数或精英偏好选择；这些规则利用了已观测性能，但没有显式预测“下一次扩展的增益”，也没有量化预测不确定性。作者给出一个关键直觉：高分父代可能已经饱和，低分父代反而可能通过一次关键修改产生更大提升；同时，新候选往往没有直接扩展历史，但与其共享祖先或相似修改历史的候选可以提供证据。因此，问题被表述为：从稀疏、不断增长的实验反馈中学习扩展增益，并把增益预测与父代性能结合，指导下一次实验分配。

三、方法主线
方法把解空间表示为图 G_t=(V_t,E_t)，节点是已评估解，边是派生关系；评分函数 s(·) 越高越好，最小化任务取负。每个可选父代带一个提议操作，选择一个扩展后生成子代并评估。BayesianAgent 用高斯过程对扩展增益建模：特征包括父代当前性能、该父代相对其自身父代的增益、同一父代-操作对的历史平均扩展增益、尝试次数，以及祖先/root 相关信息与 LLM 对剩余改进潜力的序数评分（低/中/高编码为 -1/0/1，缺失记 0）。GP 使用 Matérn-3/2 相似度，输出候选期望归一化增益的联合后验均值与协方差，从而把一次实验的证据传播到相关候选。随后，方法把预测增益与父代分数结合，形成对期望子代质量的联合后验，并用联合 Thompson 采样选择下一个扩展：既偏向高均值候选，也探索高不确定性候选，同时尊重候选间的相关性。执行后，新子代与分数写回图，更新 GP，进入下一轮。

四、实验主线
论文在匹配实验预算下比较 BayesianAgent 与三种分配基线：MLEvolve 原...**

<!-- paperflow:e3a89197900ea398 -->
## Training Language Models to Orchestrate Their Own Exploration

[[Deep Reading - Dec 2026/Training Language Models to Orchestrate Their Own Exploration|Deep Reading]]

[https://arxiv.org/pdf/2612.13552v1](https://arxiv.org/pdf/2612.13552v1)

- **【一、问题主线】论文从 LLM 推理的一个现实矛盾出发：测试时计算扩展与长 CoT 让模型能解决更难问题，但“更长的 CoT”并不自动等于“更广的搜索”。作者发现，随着 CoT 变长，越来越大的计算比例被用于开发、修补、精炼同一 CoT 早先已经提出的方法，而不是探索新方向；他们把这称为 exploration contraction。这个现象在错误轨迹中也会出现，说明模型可能被早期方向锚定，而不是理性地深耕正确路径。
【二、为什么多智能体编排不是现成解】一个自然的解法是 multi-agent orchestration：让 orchestrator 显式推理应探索哪些方向，让多个 agent 并行执行。但论文发现，现有 LLM 作为 orchestrator 存在系统性病态：它们常花大量计算自己解题，提出冗余方向，过早终止探索。更关键的是，这些病态不随模型规模扩大而缓解；因此现成 LLM 的多 agent 系统相对简单 CoT 只有有限提升。论文由此把问题从“模型能力不足”转为“探索分配策略没有被训练”。
【三、方法主线】作者提出 LOrE（Learning to Orchestrate Exploration），两阶段训练 orchestrator。第一阶段用合成 rollout 做中训练，让模型学会 orchestration 的基本行为：拆解方向、派发 agent、读取结果、维护上下文、决定继续或停止。第二阶段用多轮 RL 优化 orchestrator，奖励由下游任务奖励与 exploration bonus 组成；下游奖励保证解题正确，探索奖励鼓励提出新方向、抑制冗余与过早终止。推理时，orchestrator 在多轮循环中提出方向、并行执行 agent、把结果累积进上下文，直到停止或达到回合上限，再写最终答案。
【四、实验主线】论文先做诊断实验：direction-level 分析显示 CoT 越长，新方向占比越低；oracle hint 实验表明，外部指出当前方向不可靠能提高模型放弃该方向的比例，暗示模型并非完全不能识别错误，而是缺少自发切换机制；预测...**

<!-- paperflow:f74865cb7bccf815 -->
## VideoGeneralist: Coding Agents Are Strong Video Reasoners

[[Deep Reading - Dec 2026/VideoGeneralist-Coding Agents Are Strong Video Reasoners|Deep Reading]]

[https://arxiv.org/pdf/2612.23244v1](https://arxiv.org/pdf/2612.23244v1)

- **一、论文要解决的问题
论文研究长视频与多视频问答。此类任务的答案通常只依赖视频中的一小部分内容，而且哪些时刻重要会随先前观察而改变：先看到某个线索，才知道下一步该看哪个视频、哪段时间。因此视觉检查不是一次性前向计算，而是迭代的推理过程。现有 agentic video 方法，如检索片段中的 VideoARM、LensWalk，为这一过程设计了专用视觉工具、记忆结构、搜索流程和提示模板，效果不错但依赖大量手工设计，且不同任务和数据集之间难以复用。Single-pass VLM 则缺少闭环：它必须在回答前决定采样哪些帧，受上下文长度和时序分辨率限制，容易漏证据。
二、核心主张
论文的主张是：为终端开放式多步问题求解而设计的 coding agent，本身就是强视频推理器；不需要为视频专门设计视觉工具集、记忆模块或搜索算法。只要给它一个最小的 VLM 查询接口，它就能用 shell、代码执行、文件系统和上下文来组织证据，决定下一次看哪里。
三、方法
1. VideoGeneralist 把最小配置 coding agent 作为 solver。所有视觉信息通过同步 CLI 查询接口 `cva perceive` 获得；solver 选择视频、时间窗、帧率并构造 prompt，VLM 返回文本观察，solver 根据观察决定下一步。片段中的示例调用如 `cva perceive --media Vk.mp4 --fps 2 --prompt ...`。
2. 初始指令只描述接口，不规定推理策略。初始技能库只有一个基础 skill，解释如何调用 perception 以及答案选项表；solver 可自行写代码抽帧、切窗、拼接、解析返回。检索片段强调 perception 是同步的，应按需顺序调用；不要在 perceive 外再套 shell timeout，外层 runner 有总时限。
3. 技能是目录形式的可复用指令包：包含 instructions，可选 supporting scripts、prompt templates 和 tests。solver 先看名称与描述，再...**

<!-- paperflow:3255c6d145e2687d -->
## When to Remember: Working-Set Scheduling for Agentic RL Rollouts

[[Deep Reading - Dec 2026/When to Remember-Working-Set Scheduling for Agentic RL Rollouts|Deep Reading]]

[https://arxiv.org/pdf/2612.22039v1](https://arxiv.org/pdf/2612.22039v1)

- **1) 论证主线：agentic RL 的同步 rollout 在一个固定批次上推进多条交替进行「模型执行」与「工具执行」的轨迹。因为批次固定、没有新轨迹进入，批内平均上下文长度随执行进度单调增长（论文 §3、Figure 2(a)）。于是调度问题不是稳态的：早期上下文短、被驱逐状态重算便宜，多准入轨迹可以填补其他轨迹执行工具时的 decode 空档以撑大批量；后期前缀重算变贵、额外 decode 并发的边际收益递减，维持高并发反而会导致 KV-cache thrashing——等待工具的轨迹状态被驱逐，恢复时被迫重复 prefill。作者据此主张：调度器应随 rollout 进度在「并发优先」与「状态复用优先」之间切换。
2) 技术主线：混合模型 Qwen3.5-397B 让这个取舍变成二维约束问题——KV cache 随上下文长度增长（每 worker 约 2.37M tokens 口径，附录另一处给出 2,873,088 KV token slots），recurrent state 是每条轨迹固定大小的状态（每 worker 640 slots）。保存一条轨迹的可复用状态必须同时通过两个预算。QwenKeep 因此设计为两阶段 working-set 调度器：阶段一偏向 decode 并发、多准入；当估计的 prefill 节省超过并发下降的 decode 代价时切换到阶段二 cache-first 准入；受保护 working set 由 KV 与 recurrent 预算联合界定，并为后续上下文增长预留空间。working set 内轨迹处于 model execution / tool execution 两种状态，模型执行时按估计剩余输出预留空间（检索片段）。
3) 系统与实验主线：QwenKeep 实现在 SGLang 上，8 GPU、4 个 SGLang worker、每 worker TP=2，模型为 Qwen3.5-397B-A17B-FP8，统一启用原生 MTP（3 speculative steps、4-token verify budget）...**

<!-- paperflow:c29649ff68d9663a -->
## CoCo-Alpha: Continual Co-Evolving Long-Horizon Agentic On-Policy Self-Distillation for Alpha Mining

[[Deep Reading - Dec 2026/CoCo-Alpha-Continual Co-Evolving Long-Horizon Agentic On-Policy Self-Distillation for Alpha Mini|Deep Reading]]

[https://arxiv.org/pdf/2612.23219v1](https://arxiv.org/pdf/2612.23219v1)

- **一、论证主线：从 alpha 衰减到经验内化
论文的起点是 alpha mining 的实际矛盾：金融 alpha 需要可解释的公式化表达，但候选空间组合爆炸，市场又具有高维、时变波动、重尾和低信噪比；更关键的是 alpha 会随着公开和拥挤而衰减，因此必须持续发现并保持样本外有效。现有自动搜索——遗传编程和基于公式 token 的 RL——缺乏语义先验，不能解释回测反馈；LLM 多智能体方法虽然引入金融知识，却往往围绕冻结的专有模型做编排，把经验放在外部记忆而非参数中；单智能体 RL 又只得到稀疏的轨迹级奖励，无法在长时程交互中精细分配信用。
二、技术主线：POMDP、技能研究者与 OPSD
COCO-ALPHA 把 alpha mining 形式化为部分可观测马尔可夫决策过程下的长时程 agentic RL。策略在每轮接收回测反馈，输出推理 token 与多个可执行回测工具调用，每个工具调用对应一个 alpha 因子；完整轨迹包含多轮强耦合交互，最终只得到稀疏、带噪的任务级结果 R(τ)。框架让 alpha mining actor 与 alpha-skill researcher 共享参数：researcher 分析 actor 自身的市场交互历史，将其总结为自然语言的、结构性的 alpha-skills；条件于这些 skills，同一模型充当 teacher，通过 on-policy self-distillation 提供 token 级稠密监督。OPSD 的核心不是替换 GRPO，而是把教师与学生的分布差异映射成 token 级 trust weight，在保持环境驱动 GRPO 目标的同时注入稠密信号。GRPO 使用的奖励是对一次 rollout 中因子池的复合评分，并显式惩罚语法错误、退化因子和重复失败。两者共同优化，使 actor 与 researcher 持续共同演化；部署时则不需要 researcher 或外部记忆，且在算力充足时可继续运行共同演化循环。
三、实验主线：未见 seed 与跨窗口检验
实验使用专家整理的 AlphaOPD-3.5k，包...**

<!-- paperflow:a2aa9853e69d7fc2 -->
## INTELLECT-4: Technical Report

[[Deep Reading - Dec 2026/INTELLECT-4-Technical Report|Deep Reading]]

[https://arxiv.org/pdf/2612.35428v2](https://arxiv.org/pdf/2612.35428v2)

- **（一）定位与问题。INTELLECT-4 是 Prime Intellect 的第四代开放权重模型，284B 总参数、13B 激活参数，基座为 DeepSeek-V4-Flash-Base，目标是长时程 agentic work。作者的核心判断是：开放权重模型在长时程智能体任务上的表现，取决于后训练数据、环境、agent harness 与 RL 基础设施的协同设计；而当前许多开放权重模型只开放权重，不开放产生这些权重的数据管线、验证器与 RL 系统，导致难以复现。论文因此把“开放权重 + 开放核心栈 + 技术报告”作为整体贡献，而不仅是报告一个模型分数。
（二）技术主线。模型支持 1M token 上下文与 low/high/max 三档 reasoning effort。训练分两阶段：先用 Data Factory 生成并筛选 SFT 轨迹与 RL 任务，在 136B tokens 上做 SFT；再在约 21,400 个可验证 agentic 任务上做异步 RL，支持超过 20,000 个并发 rollout，共 1,130 步，在 456 块 B200 GPU 上耗时 9.5 天。Data Factory 的片段显示其强调任务有效性、verifier 质量、一次性过滤、终端任务约 3,300 个，并过滤坏测试/过严测试与会通过预装包或构建缓存泄露 ground truth 的容器镜像；开放式研究任务使用 soft verification。模型在 prime-agent 中训练，因此原生以递归语言模型（RLM）方式运行：在持久 Python kernel 中写代码、从代码调用工具、在超出上下文窗口时压缩上下文、把子任务委派给子 agent。RL 基础设施采用分离式 prefill/decode（13 个 prefill 节点、20 个 decode 节点、264 GPU）与并发控制逻辑；片段可见吞吐下降阈值与队列占比超过 15% 时降低并发上限等过载控制。三档 reasoning effort 在同一个 RL run 中训练，奖励需要表达 token 在不同 ef...**

<!-- paperflow:36ba6db072621480 -->
## Hy World 3: Towards High-Resolution, Large-Scale, and Editable 3D Worlds Generation

[[Deep Reading - Dec 2026/Hy World 3-Towards High-Resolution, Large-Scale, and Editable 3D Worlds Generation|Deep Reading]]

[https://arxiv.org/pdf/2612.34622v2](https://arxiv.org/pdf/2612.34622v2)

- **1. 论文定位与动机：Hy-World 3 是 HyWorld Team 提出的多模态世界模型报告，目标是系统推进 Hy-World 2，面向高分辨率、大规模、可编辑的 3D 世界生成。作者认为生成这样的世界需要连接视觉合成、忠实空间表示和目标导向操控，因此把问题拆成 generator、reconstructor、composer 三个互补模块。
2. 技术主线：generator 生成全景图和高分辨率新视角，为场景创建、扩展和编辑提供视觉观测；检索片段显示其采用 camera-indexed RoPE，用 6-D 相机坐标而非纯时间顺序编码帧，使物理接近的区域在位置编码上接近，重访区域可关注早期观测，并支持长时程外推。reconstructor 进行 reference-guided 3DGS reconstruction，在 single forward pass 中产生 Gaussian splats，并支持 partially conditioned reconstruction（已知相机位姿、部分深度图等几何先验），输出几何准确、视觉忠实的 3D 表示，作为交互和下游仿真的空间基础。composer 使用 coding agents 编辑/分解重建场景并集成 mesh assets：从 3DGS 场景解耦前景对象，用 Hy3D 生成的可编辑 mesh 替换并保留背景 Gaussians，用户可交互平移、旋转、缩放或替换 mesh；还支持 blockout-guided scene composition、world extension/editing、多场景连接为单一可导航世界。三模块通过持久 3DGS 表示衔接。
3. 实验主线：与 Marble 1.1-Plus、Lyra 2.0、Hy-World 2.1 比较。Lyra 2.0 不产生中间全景，仅参加 explorable 3D worlds 评测；全景评测只比较 Marble 1.1-Plus 和 Hy-World 2.1。基准为第三方构建的 200 个场景，覆盖 photorealistic 43....**

<!-- paperflow:12433258bd4c1410 -->
## CSForge: Towards Autonomous Construction of Verifiable Environments for Computer Science Research Agents

[[Deep Reading - Dec 2026/CSForge-Towards Autonomous Construction of Verifiable Environments for Computer Science Research|Deep Reading]]

[https://arxiv.org/pdf/2612.35575v1](https://arxiv.org/pdf/2612.35575v1)

- **CSForge 是一篇关于“研究智能体环境基础设施”的论文，而不是提出新的研究智能体模型。它的出发点是：LLM-based agents 正在从文献综述、idea generation 走向端到端计算机科学研究（CSR），但这类智能体的评估与改进依赖可靠、可扩展的环境；现有 benchmark 要么偏向复现/实现，要么依赖 LLM judge，难以同时满足可执行、可验证和可规模化构造。
论文把问题定义为：如何把已发表论文及其公开 artifact 自动转化为可验证的 CSR 环境？这里的“可验证”至少包含三层：任务可执行；环境与源 artifact、论文报告发现和重复运行一致；评估协议不容易被 shortcut 绕过。论文还强调任务应有 room for improvement，否则只是复现练习，无法评估智能体发现和改进方法的能力。
方法上，CSForge 由三阶段组成。第一阶段 paper filtering：在 16,962 篇来自 13 个顶会、覆盖七个 CSRankings 子领域的 main track 论文上，结合 agent-based information extraction 与 rule-based verification，筛选出 artifact 足以支持可执行任务、且任务忠实于原研究问题的论文；片段还暗示筛选会考虑标准 GPU 计算需求、实验规模和工作类型等可行性维度。第二阶段 task synthesis：基于人类研究经验构造结构化研究任务，显式化研究目标、实验约束和评估协议，并通过迭代 attack-and-repair 精炼协议，以应对 shortcut solutions。第三阶段 environment deployment：复现参考实验、构建可执行环境，并检查与源 artifact、报告发现和重复运行的一致性；Conclusion 还提到提供标准化 baseline 和评估协议。片段显示多数复现偏差不超过 5%，少数 outlier 被归因于实验简化。
实验结果方面，作者在抽样的 filter-passing papers 上报告...**

<!-- paperflow:f986a23fcc498b13 -->
## $R^3$ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver

[[Deep Reading - Dec 2026/$R^3$ = RSI Freedom-One Model, Three Roles, and the Ability to Improve the Improver|Deep Reading]]

[https://arxiv.org/pdf/2612.35479v2](https://arxiv.org/pdf/2612.35479v2)

- **1）论文从一个直接问题出发：既然语言模型可以在权重空间编辑别的网络，能否让模型改写自己的权重，从而变成更好的权重编辑器？作者认为既有 RSI 多发生在代码、提示或 agent 工作流层面，而权重空间自我编辑仍缺少“编辑器自身也作为进化对象”的闭环。R^3 的答案是三层嵌套：solver 在任务上执行；editor 通过低秩或稀疏权重补丁修复 solver；meta-editor 根据候选 editor 的修复效果选择并改写 editor 自身。所有角色可由同一 base model 的副本承担，因此是 one model, three roles。2）方法上，内层给编辑器任务目标、故障证据和激活访问权，允许它运行 simulator trials 后提交 sparse patch；repair score 奖励恢复失败与保留成功，惩罚丢失成功、编辑过大和额外试验次数。外层让父代 checkpoint 产生候选编辑并让独立副本接收更新，输入父代自己的失败修复记录，再按候选 editor 在固定 panel 上的平均 repair score 排序；最会修 solver 的 editor 改写自己，成为下一代。控制实验暴露第 0/63 block 的 MLP 输出矩阵，每次更新最多 64 个 factor columns，且 ‖BA‖_F ≤ 0.1‖W_parent‖_F；内层每次 50 次 simulator trials、最多改 4% 参数。3）控制策略实验用 Qwen3.8-27B 作为 E0，在 WeightBench 的 MountainCar、Pendulum、CartPole 120 个 controller panel 上连续四代。平均 R 从 0.2877 升至 0.3699（+28.6%）；Pendulum +0.1157、MountainCar +0.1077、CartPole +0.0231；有效提交 69→77/120。Ectrl4 迁移到未见 Acrobot 时达到 0.3892，而 E0 为 0.0689。4）数学修复中，Qwen3.5-2B...**

<!-- paperflow:eeaf704bc87ad8a1 -->
## Senior SWE-bench: Evaluating Coding Agents as Senior Software Engineers

[[Deep Reading - Dec 2026/Senior SWE-bench-Evaluating Coding Agents as Senior Software Engineers|Deep Reading]]

[https://arxiv.org/pdf/2612.35119v1](https://arxiv.org/pdf/2612.35119v1)

- **一、问题动机。论文指出，编码 agent 的实际使用方式与主流 benchmark 的评估方式存在结构性错位。真实 senior 工程工作通常由欠指定的自然语言目标驱动，要求 agent 理解隐含上下文、做系统设计、从用户症状出发调查并修复复杂 bug，并写出符合代码库整体标准的高质量代码；background agent 还可能从 Slack 等界面接收指令，在 sandbox 中自行补环境。相反，流行 benchmark 的 bug 任务常指向根因，feature 任务常写明接口和行为，重点考核 behavioral correctness，更像在评估 junior engineer。作者进一步论证，这一差距无法仅靠改写任务文案解决，因为预写 verifier 需要完整接口规范，难以适配多个有效解；LLM-as-a-judge 虽然灵活，却放弃执行代码的可靠性。二、方法主线。论文提出两个评分机制：verification agent 针对每个候选解编写 verifier tests，以动态检查行为正确性；taste judge 以 grounded 方式评估代码质量。行为正确性分数 C 为所有预写测试与 verification agent 编写测试全部通过的任务比例；taste 分数 T 从片段可读为按正确性加权的 judge 质量给分均值。任务生成 pipeline 中，AI agents 与专家软件工程师配对构造和审核任务。三、Benchmark。Senior SWE-bench 包含 100 个任务，50 个 public、50 个 held-out 以抵抗污染；任务分为 design-and-build 和 investigate-and-fix；指令自然欠指定，平均长度约为 SWE-Bench Pro 中位长度的 26%。四、实验与结果。论文评估 46 个 frontier agent 配置，报告最佳 behavioral-correctness avg@3 为 60.7%，最佳 overall avg@3 仅 34.6%；correctness 与 t...**

<!-- paperflow:ed9b62084b7d2741 -->
## Self-Managing Agent Teams Achieve Collective Intelligence

[[Deep Reading - Dec 2026/Self-Managing Agent Teams Achieve Collective Intelligence|Deep Reading]]

[https://arxiv.org/pdf/2612.34628v1](https://arxiv.org/pdf/2612.34628v1)

- **论文从一个结构性观察切入：多智能体系统把「工作」交给整个团队，却把「组织」留给单一心智。第一类做法是设计者在 harness 中预先固定角色、团队规模与信息流；第二类做法是设置一个中央 orchestrator，随任务展开为所有人派活。作者认为这在长时程任务中必然失效：随着进展推进，合适的组织结构会持续漂移，这种漂移既没有设计者能预见，也没有 orchestrator 能跟上；而且 orchestrator 被剥离到细节之外，又要一次性聚合所有人的更新，成为信息瓶颈。因此论文提出 Self-Managing Agent Teams（SMAT）：组织（organizing）与工作一样属于整个团队，每个成员都持有同等权限去塑造团队。

SMAT 的机制可以分为四个层面。第一，团队生命周期由任何成员发起：成员可以决定其他成员加入（join）、暂停（pause）、恢复（resume）、离开（leave），团队规模随进展动态变化，而不是固定为 N 或由中央调度者一一指派。第二，递归招募与交接：任何成员都可以招募新同伴，招募者写一份描述子任务的 handoff note，并选择新同伴是继承其私有上下文的副本还是从全新会话开始；被招募者获得与招募者同等的权限，可以继续招募，因此组织行为可以沿着任务的不同分支并行发生——这是它与「中央调度者 + 固定团队」的最根本差别。第三，共享上下文的集体策展：每个成员都能修改团队已知的内容，使共享板保持当前；与 Agensh 的关键对照是，SMAT 允许成员在作用域变化时更新 claim、在离开时撤回 claim，而 Agensh 保留原始 claim 使其仍可检索，可能误导其他成员对任务归属的判断。成员各自把相关更新检索进私有上下文，共享板则保持精简。第四，双向塑形：团队不仅被工作结构决定，也能反过来改写工作结构。论文举出的例子是开发者逐个往 media.py 添加音频格式（WMA、DSD、Opus、MXF）造成串行瓶颈，SMAT 把它拆成可被当前与未来同伴独立认领的多个独立模块，将瓶颈转化为并行机会。作者的总结是：贡献从「让模型更好地协作」转向...**
