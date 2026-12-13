# On-Policy Distillation & Post-Training

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：On-Policy Distillation & Post-Training
- 方法：math-pr, math-st
- 论文/报告：1 篇
- Minimalist Recursive Self-Improvement: Autonomous Strategy Evolution and Its Stability Limits
- 画像/前沿：该主题来自当前精读论文与研究画像的交集，供 Wiki 可视化和后续检索使用。
<!-- paperflow-topic-summary:end -->

<!-- paperflow:e001678c0184ddb7 -->
## Minimalist Recursive Self-Improvement: Autonomous Strategy Evolution and Its Stability Limits

[[Deep Reading - Dec 2026/Minimalist Recursive Self-Improvement-Autonomous Strategy Evolution and Its Stability Limits|Deep Reading]]

[https://arxiv.org/pdf/2612.07676](https://arxiv.org/pdf/2612.07676)

- **一、论证主线。论文的起点不是极简主义，而是一个被精心建起来的复杂系统。作者先按当代主流配方构造 ScafRSI：每个问题扩展四个相互竞争的候选动作，用双样本轨迹过滤把关，引入参考解，做胜者回放，并按验证集贪心选择 checkpoint；基座是 Qwen2.5-Math-1.5B Base，语料是固定的、以 K12 为主的数学题库，三个随机种子跑 22 代。结果是平滑、无崩塌的提升——从工程角度看这套系统“成功”了。但两条负结果同时出现：边际收益在训练后半程明显收窄，终端精度明显低于官方 instruction-tuned 模型。作者没有停在调参上，而是去做分布层面的审计：全词表精确 Shannon 熵在第 1 代短暂上升后，从初始化的 0.424 nats 一路收缩到第 22 代均值 0.080 nats。这就把“曲线饱和”从一个现象变成了一个机制假设——自训练的瓶颈不是没有数据，而是策略分布塌缩导致采样不再提供新信息。

二、技术主线的反转。沿着这个假设，作者做了方向相反的事：不是继续加脚手架，而是把整套脚手架一次性拆掉。MinRSI 只保留四件东西：直接从基座自采样（无监督热启动）、二元答案校验作为唯一奖励（无学习型奖励模型、无蒸馏）、rank-32 LoRA（无全参数优化）、Dr. GRPO 作为优化器。检查点记为 R0–R15，R0 就是共享的 M0，因此两条路线可以逐代对齐。三个种子下，MinRSI 用约 ScafRSI 报告 native accelerator-hours 的十分之一追平其终端平均准确率，并在第 15 代后反超；单条纯文本 lineage 全程不到 30 A100-hours。片段中的算力明细可做一致性校验：三条 Text-RSI 的 R0–R5 共享前缀分别是 10.55、10.43、10.54 A100-hours，且论文明确提示共享前缀不可跨行相加、项目唯一总耗时需去重；按每 5–6 代约 10.5 A100-hours 外推，R15 约 30 A100-hours，与摘要自洽。

三、两个关于“必要性”的消融。其一是采样：均匀采样就...**

# Multimodal Models & Visual Reasoning

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：Multimodal Models & Visual Reasoning
- 方法：agent, multimodal-learning, deep-learning, cross-modal
- 论文/报告：3 篇
- Learning to Act from Unified Visual Experience
- VLX-Decide: A System One Model for Multimodal Agents across Digital and Physical Environments
- Unlocking Global Latent Workspaces at Scale for Naturalistic Multimodal Datasets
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

# Reward Models & Reinforcement Learning

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：Reward Models & Reinforcement Learning
- 方法：agent
- 论文/报告：3 篇
- PaRe: Pareto Frontier Snapshot-Based Resampling for Efficient Agent RL
- Do Empathy Rewards Reflect Real Users?
- Which Way Does the Bias Go? The Implied Objectives of Reward-Dependent Sampling in RLVR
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

# Data, Benchmarking & Evaluation

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：Data, Benchmarking & Evaluation
- 方法：agent, generation, language, reasoning, math-pr, math-st
- 论文/报告：3 篇
- AWE-bench: Evaluating How Reliably LLM Agents Edit Language Model Weights
- RubricShift: How Observing Outputs Changes Visual Generation Evaluation
- WorldAA: A Unified Framework for World Model Evaluation and Capability Analysis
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

# World Models, Generation & Audio

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：World Models, Generation & Audio
- 方法：agent, generation
- 论文/报告：8 篇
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

# Research Agents & Scientific Discovery

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：Research Agents & Scientific Discovery
- 方法：agent
- 论文/报告：1 篇
- RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research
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

# Agent Skills, Harness & Tooling

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：Agent Skills, Harness & Tooling
- 方法：agent, generation, retrieval, gui-agent, stat-ml, stat-me
- 论文/报告：6 篇
- Repo2Reproduce: An Agentic System Guided by Skills and Tools for Reproducing ML Research on AMD ROCm
- CompactSkills: From Textual Skills to Latent Steering for LLM Agents
- HarnessNet: From Engineered Harnesses to Unified Neural Feedback Control
- EvoSkillQA: Failure-Driven, Regression-Gated Evolution of Web Question Answering Skill Libraries
- MiniMax Code: Harness Engineering for Agent Efficiency
- Improving the Improver: Does Recursive Harness Improvement Emerge in Web Search Agents?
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

# Memory, Personalization & Long-Horizon Agents

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：Memory, Personalization & Long-Horizon Agents
- 方法：agent
- 论文/报告：1 篇
- EnMem: Experience as Intuitive Encoder Memory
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

# AI for Science & Biology

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：AI for Science & Biology
- 方法：agent, ai-for-science, science-discovery
- 论文/报告：3 篇
- FrontierDrugBench: Benchmarking Intrinsic LLM Capabilities Across Drug Discovery and Development
- Agent One Technical Report
- AI4Sci-Bench: End-To-End Science Tasks for AI Agents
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

<!-- paperflow:c3958505d7f13810 -->
## AI4Sci-Bench: End-To-End Science Tasks for AI Agents

[[Deep Reading - Dec 2026/AI4Sci-Bench-End-To-End Science Tasks for AI Agents|Deep Reading]]

[https://arxiv.org/pdf/2612.13502v1](https://arxiv.org/pdf/2612.13502v1)

- ****一、动机与定位**
论文的出发点是：AI for science 已出现一批标志性系统（AI 辅助 Riemann 猜想证明、RamanGPT 的晶体结构—拉曼光谱双向预测、AlphaGenome 2 的 DNA 变体调控效应预测），但评测正在饱和——前沿模型在 HLE-Diamond 上已达 80.2%、Terminal-Bench-Science 上达 78.1%。作者认为，真正未被回答的是两个问题：这些单项能力能否转化为持续的科学进展？被报告的成功是否有他人可独立检查、验证、复现的过程证据？现有 agentic science benchmark 要么任务粒度短、要么环境合成、要么只判最终输出，无法回答这两个问题。AI4Sci-Bench 因此被设计为端到端：任务来自真实研究组的真实分析，输入是原始仪器文件/公开数据/模拟器，工具是领域专用软件，agent 在时限内自主选择方法。

**二、基准设计**
100 项任务由 10 余所高校、研究所与国家实验室的科学家和 PI 共建，覆盖生命科学、化学与材料、临床与人群健康、物理、数学、神经科学六个领域；领域选择标准是计算研究体量大、结果可与 ground truth 核对。任务分三层：T1 已知答案（有 ground truth，且每个任务都有能从同样输入与工具到达答案的 reference solution）；T2 专家工作流（从实验室原始数据出发复现该组实际分析流程）；T3 开放问题（无已知答案，按 milestone 评分，全部达成即视为解决）。任务指令列出 verifier 打分的每一项 measure，只隐藏 tolerances、thresholds 与 margins，且不给出方法。verifier 重跑 agent 代码，与 sealed references 比对，使用 expert-validated outcome checks；pass 要求每个 graded output 都落在专家限内。作者还在 agent 运行前用固定 control 集合测试 verifier 本身，并公开任务、v...**

# Language Models

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：Language Models
- 方法：agent, language, audio, math-pr, math-st
- 论文/报告：4 篇
- MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale
- LoopDistill: Student-Aware Knowledge Distillation for Looped Language Models
- Making Self-Play Generalize for LLM Recursive Self-Improvement
- Speak Early, Commit Late: An Anchor-Producer Architecture for Thinking While Speaking in a Full-Duplex Voice Model
- 画像/前沿：该主题来自当前精读论文与研究画像的交集，供 Wiki 可视化和后续检索使用。
<!-- paperflow-topic-summary:end -->

<!-- paperflow:7b907fa021002b96 -->
## MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontier Scale

[[Deep Reading - Dec 2026/MiniMax Sparse Attention 2-Hardware-Efficient Long-Context Modeling at Frontier Scale|Deep Reading]]

[https://arxiv.org/pdf/2612.07395](https://arxiv.org/pdf/2612.07395)

- **1. 论文定位：MSA2 是 MiniMax 稀疏注意力系列的第二代工作，目标不是再提出一种新的稀疏模式，而是解决「稀疏注意力降了 FLOPs，却在现代 GPU 上跑不快」的系统问题。论文以长程 agent 的百万级上下文为背景，指出 softmax attention 已成为训练与 serving 的主导成本；MSA v1 已经用 GQA + 两分支 block-sparse 在百万 token 上下文上保持全注意力质量，但其 128-token 大块和 GQA 复用不足导致硬件效率受限。
2. 问题拆解：作者把端到端效率归因于三条硬件约束。第一，矩阵单元算术强度限制块粒度：GQA 下每个 KV token 只在一个 query group 内复用，MSA 被迫用 KV-outer kernel 和 128-token 大块来填满矩阵 tile；大块让选择变粗、KV cache 变大。第二，SFU 指数吞吐限制索引分支：聚合 softmax 概率需要 exp，低精度 QK 点积很快但 exp 成为瓶颈。第三，计算/通信/访存编排：解码时 KV cache 占 HBM，训练时 CP 面临因果负载不均与稀疏 mask 通信不规则。
3. 方法主线：MSA2 保留 Index Branch + Main Branch 两分支，但协同重设计。Main Branch 用 shared-KV MQA，所有 query head 共享一个 KV head，同时扩展 query head 数和 head 维度，提高每个 KV token 的复用次数与矩阵乘算术强度；因此可以用 16-token 细粒度块，而不是 128-token 大块，并把 Main-Branch cache 降到 MSA 的 1/4。片段还显示层内 KV 共享使前向 KV 内存流量与反量化开销减半，反向合并 K/V 梯度。Index Branch 用多 head logits 的最大值做块评分，只做低精度矩阵乘和 max reduction，避免 exp；索引 key 用 learned softmax pool...**

<!-- paperflow:4b2b566dc6ef2d07 -->
## LoopDistill: Student-Aware Knowledge Distillation for Looped Language Models

[[Deep Reading - Dec 2026/LoopDistill-Student-Aware Knowledge Distillation for Looped Language Models|Deep Reading]]

[https://arxiv.org/pdf/2612.12385v1](https://arxiv.org/pdf/2612.12385v1)

- **一、问题主线。LoopLM 通过反复应用共享 Transformer 块来增加有效深度，在不按比例增加参数的情况下提升推理能力。知识蒸馏被视为把小模型推理能力拉近大模型的重要手段，但常规蒸馏默认学生只有一个输出流：教师生成一条 CoT 轨迹，学生统一学习这条轨迹。LoopLM 不是这种结构。同一 token 位置在不同循环深度有不同读出，可能产生不同长度、不同结构的推理轨迹；一条教师轨迹很难对所有循环都合适，而只训练最终读出又会让中间循环缺少直接推理监督。论文的核心问题因此是：如何为循环学生的不同计算深度构造合适监督，并在共享参数下协调多个深度目标。
二、方法主线。LoopDistill 由三个部件组成。第一是深度特定轨迹适配：对每个训练问题，在选定的递归深度生成学生自己的轨迹，让教师改写，再用验证流程筛选可接受的改写，作为该深度的监督目标。这样目标既来自学生实际会访问的状态，又经过教师纠正，保留了该深度的推理长度与结构。第二是多循环监督：对多个被选深度同时施加各自的 next-token 损失，而不是只监督最终读出。第三是最终循环锚定的梯度对齐：由于所有循环共享同一组参数，不同深度的损失可能互相干扰；方法用最终循环目标作为锚点，约束中间循环的更新方向，以保持最终读出的优化方向。形式上，每个深度 r 的读出为 pθ^(r)(·|z1:ℓ)=softmax(lmhead(hℓ^(r)))，对应损失为 L_r(θ)=-E[1/|ỹ^(r)| Σ log pθ^(r)(ỹ_t^(r)|x,ỹ_<t^(r))]；总目标由多个深度损失与对齐项组成，具体加权与对齐算子在给定片段中未完整给出。
三、实验主线。学生为 Ouro-2.6B-Base，教师为 Qwen3-30B-A3B 与 gpt-oss-20B。数学训练数据为 DAPO-Math-8k-Stratified 的 7,500 题训练集与 500 题验证集；代码训练数据为 KoDCode-Light-RL-10k 的 10,000 题。评测包括 AIME24、AIME25、AIME26、OlympiadBench OE_TO...**

<!-- paperflow:3ceea4c286bd82a8 -->
## Making Self-Play Generalize for LLM Recursive Self-Improvement

[[Deep Reading - Dec 2026/Making Self-Play Generalize for LLM Recursive Self-Improvement|Deep Reading]]

[https://arxiv.org/pdf/2612.09570v1](https://arxiv.org/pdf/2612.09570v1)

- **这篇论文的主线可以概括为：先诊断自博弈 RSI 的奖励设计错误，再提出一个可计算的泛化奖励，最后用多组实验证明它在数学/代码、跨模型、零人类和长程设置下都优于难度匹配基线。

一、问题与动机。LLM 的递归自我改进依赖可扩展的训练数据，自博弈让 proposer 生成任务、solver 求解、二者共演化，理论上可以摆脱人类数据瓶颈。但现有方法把 proposer 奖励设计成“让 solver 的通过率接近 50%”：太简单没有学习信号，太难全是失败，50% 似乎信息量最大。R-Zero、R-Quest、EvoHeir 等都在这一范式内改进。论文指出，这个目标只控制了难度，没有控制任务对 solver 更新方向的影响。

二、理论诊断。论文把问题形式化为“方向盲区”：在二元奖励下，pass rate p 只控制奖励方差 prefactor √(p(1-p))；GRPO 的组内 advantage normalization 会除以组内标准差，把该因子抵消。因此 p 对任务诱导更新与 OOD 评测梯度的对齐没有约束。两个任务即使 p 都等于 0.5，也可以一个正对齐、一个负对齐，却获得相同的 proposer 奖励。于是 proposer 在 KL 正则下会偏向高先验、易生成的任务模式，而不是真正可迁移的任务。

三、方法。作者提出 Generalization-Rewarded Self-Play（GRSP）。对每个候选任务 z，不直接看 z 上的通过率，而是在未见 hard frontier probes 上，用共享前缀 KV-cache 做廉价前向，计算 solver 对 probe 参考解的 Top-k 尾部 token 对数概率增益 R_gen。这个信号被解释为前向元梯度代理：它近似“在 z 上做内更新后，probe loss 梯度与评测梯度的内积”。作者在全部 36 个 block 中均匀取 12 层，用深度跨度 attention fast-weight 梯度作为参照，得到 r=+0.407，p=1.8×10⁻⁴，成本约低 100 倍。Sparse-Trans...**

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

# AI Agents

<!-- paperflow-topic-summary:start -->
## PaperFlow Summary
- 概念：AI Agents
- 方法：agent, language, optimization, machine-learning, deep-learning, gui-agent, detection, ai-detection
- 论文/报告：4 篇
- BayesianAgent: Guiding Agentic Evolution with Bayesian Optimization
- Training Language Models to Orchestrate Their Own Exploration
- A Deconfounded Memory Mechanism for Machine Learning Engineer Agent Systems
- Can LLM Interviewers Hear What Is Not Said: A Benchmark and Human Interview Corpus for Deep Listening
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

<!-- paperflow:f445e54f551d4af3 -->
## A Deconfounded Memory Mechanism for Machine Learning Engineer Agent Systems

[[Deep Reading - Dec 2026/A Deconfounded Memory Mechanism for Machine Learning Engineer Agent Systems|Deep Reading]]

[https://arxiv.org/pdf/2612.14007v1](https://arxiv.org/pdf/2612.14007v1)

- **这篇论文的主线可以概括为：把 ML engineer agent 的跨 episode 记忆更新从“按结果奖惩”改造成“对结果做因果归因后再更新”。作者首先指出，基于 LLM 的 agent 已能覆盖 ML 研发的方案设计、代码实现、实验执行与性能评估，AIDE、R&D-Agent、MLE-Ideator、MARS 等系统通过树搜索、研究/开发分工、并行探索、预算感知搜索和比较反思提升自动化程度；这些系统的共同盲点是，它们通常用 episode 的最终成败来决定记忆中的假设应被提升还是降级。问题在于，episode 失败并不等于假设无效：实现 bug、资源不足、评估噪声、环境差异等都可能造成负结果。若把这种混杂负结果直接归因于假设，真正有效的假设会被错误降级，并在后续检索中永久缺席，形成 false-negative lock-in。作者将这类“真实有效但在当前 episode 中因混杂因素得到负结果”的假设定义为 false-negative hypothesis，并把它作为核心问题。

方法上，DEC-MEM 在 episode 得到负结果后，不立即降级假设，而是先从执行日志中估计失败原因，必要时进行成本感知的反事实探测，在最小计算预算内收集足够证据。论文在方法片段中列出 HYP、HNS、CPT、MSN 四类潜在原因，并说明这些原因与方案设计、代码实现、实验执行、性能评估的步骤相对应；具体每类缩写的完整定义在可见文本中不完整，需要回原文核对。归因完成后，写入策略把假设、归因原因和支持证据一起存入记忆，而不是只存一个标量结果。这样，负结果可以被解释为“假设问题”或“非假设问题”，后者不会自动摧毁假设的候选资格。检索阶段，DEC-MEM 在下一个 episode 前同时检索相关假设和有效性仍不确定、探索不足的假设，并用一个新的排序指标识别与混杂负结果相关的记忆项，使它们获得重审机会。这个设计的实质是把记忆从结果缓存变成带因果标注的证据库，并把检索从“只选最可能成功”改为“在利用与重审之间分配注意力”。

评价上，论文提出量化记忆机制识别假阴性假设和在后续 episode...**

<!-- paperflow:533397e0ae02078e -->
## Can LLM Interviewers Hear What Is Not Said: A Benchmark and Human Interview Corpus for Deep Listening

[[Deep Reading - Dec 2026/Can LLM Interviewers Hear What Is Not Said-A Benchmark and Human Interview Corpus for Deep Liste|Deep Reading]]

[https://arxiv.org/pdf/2612.12757v1](https://arxiv.org/pdf/2612.12757v1)

- **一、论文要解决的问题。论文的起点是一个容易被忽视的区分：面试官“会提问”不等于“会倾听”。在真实访谈中，敏感、尴尬或有所保留的信息很少被单个问题直接问出；受访者可能先说“还行”， later 才透露团队变化、提案被否、主管复用想法等线索。面试官需要跟踪受访者视角、理解话语含义、发现前后矛盾，并决定何时追问、等待或转向。现有 LLM 面试官评测主要看单个问题质量、话题覆盖和任务完成度，无法单独判断一次互动是否让隐含或 guarded 信息浮现。论文因此提出 DeepListenBench，试图把“深层倾听”变成可交互、可评分、可训练的构念。

二、论证主线。论文的论证可以概括为四步。第一步，指出 fluent interviewing 与 deep listening 的差别：前者产出流畅、礼貌、话题相关的问题，后者产出能带来可核查证据的对话轨迹。第二步，指出现有评测的构念错位：问题质量、覆盖度和任务完成度都可能奖励表面流畅，却不检验证据是否出现。第三步，构造一个交互式基准，把受访者置于 free、conditional、resistant 三种披露层级，用 source-grounded 问题检验面试官是否在最终 transcript 中留下了事实、矛盾、模式、言外之意和记忆型信息。第四步，用人类面试官话轮做 SFT，证明这种能力可以通过数据注入得到提升。

三、技术主线。DeepListenBench 从真实访谈转写出发，覆盖五种访谈形式和三种披露层级。合理推断的流程是：从转写中抽取受访者 profile 与证据底稿；让被测 LLM 面试官与受访者进行多轮互动；互动结束后，由回答器仅根据最终 transcript 回答基准问题；问题锚定具体证据，分别评估 factual recall、contradiction detection、behavioral pattern recognition、subtext understanding 和 memory-fact elicitation。论文还进行独立人工审计，以验证自动评分的可靠性。训练侧，作者整理 73,000 余...**
