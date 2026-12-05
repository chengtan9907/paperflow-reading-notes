---
user_id: "cheng tan"
paper_id: 23559
arxiv_id: "2611.41324v2"
title: "InfiX-V1: New Progressive Training Paradigm towards Cost-Efficient Frontier Intelligence"
publish_date: "2026-11-30"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Nov 2026/2611.41324v2.pdf"
pdf_url: "https://arxiv.org/pdf/2611.41324v2"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Nov 2026.md"
saved_at: "2026-12-05T03:17:41"
---
# InfiX-V1: New Progressive Training Paradigm towards Cost-Efficient Frontier Intelligence

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：progressive training · model growth · mixture-of-experts · expert parallelism

## 一句话总结

论文提出 PACE（Progressive Adaptive Cognitive Expansion）渐进式训练范式，通过 InfiGrow2026 的模型宽度与深度增长、InfiCoScale 的数据多样性、难度与质量协同扩展、以及 InfiEPFlow 的专家并行负载均衡，在匹配算力下分四个增长阶段训练出 209B 总参数、14B 激活参数的 MoE 模型 InfiX-V1，并宣称其以约 8 倍“智能/算力”效率达到前沿水平。

## 摘要

> 论文针对固定模型架构与固定数据日程导致的后期学习放缓与算力浪费，提出 PACE 训练范式。PACE 包含三个协同设计支柱：第一，InfiGrow2026 在预训练过程中逐步扩展模型宽度与深度，并通过 Growth Scaling Law 实验在匹配算力预算下比较增长模型与固定规模模型；第二，InfiCoScale 随每个增长阶段同步提升训练数据的多样性、难度与质量，避免数据与当前模型容量错配；第三，InfiEPFlow 提供系统级专家并行负载均衡，在保持严格计算平衡的同时联合优化计算与通信，论文称其相对 force balancing 提升 8% 训练效率。作者按四个连续增长阶段训练 InfiX-V1，一个总参数 209B、激活参数 14B 的 MoE 模型。InfiX-V1-base 被报告在多个基准上超过 DeepSeek-V4-Flash-Base 与 MiMo-V2.5-Base；后训练后的 InfiX-V1-preview 被报告超过 DeepSeek-V4-Flash（0731），并在若干领域匹配 DeepSeek-V4.1-Flash（1017）。论文最终给出约 8 倍于最强竞争模型的“智能/算力”效率结论，并用代码、数学、语言与推理、知识等维度的对比图支撑其高成本效率主张。

Q1: 这篇论文试图解决什么问题？

1. 核心问题不是“再训练一个更大的 MoE”，而是“如何让训练过程本身随模型能力演化”。论文指出，固定模型架构与固定数据日程从训练一开始就锁定，会带来两个后果：模型容量在后期的学习收益递减，而数据难度与模型容量不匹配时又会浪费算力。PACE 试图把训练维持在“有挑战但可行”的高效学习区间，使每一单位算力带来的能力增量最大化。
2. 论文把“后期学习放缓”归因于固定模型容量，这是一个强假设。它隐含认为容量瓶颈是后期收益递减的主因，而不是数据质量、目标函数、优化器状态、长尾知识覆盖或评测饱和。若后期放缓主要来自数据重复或任务分布单一，单纯扩大宽度/深度未必是主要解。论文用 Growth Scaling Law 实验在匹配算力下比较增长模型与固定规模模型，正是为了支撑这一归因；但检索片段没有给出完整实验规模、token 预算与统计显著性，因此该归因目前只能视为“论文主张 + 部分实验支持”。
3. 第二个问题是数据日程的静态性。固定数据配比、固定难度课程在模型容量变化后会产生错配：早期模型学不动的数据被反复消耗，后期模型又缺少足够困难与多样的数据。InfiCoScale 把数据多样性、难度、质量与增长阶段绑定，理论上可以降低这种浪费，但论文摘要没有说明三个维度如何量化、如何在线估计、如何避免课程设计引入新的偏差。
4. 第三个问题是系统层瓶颈。MoE 的专家并行在大规模训练中会同时受到计算负载不均与通信开销的约束。InfiEPFlow 试图在严格计算平衡的前提下联合优化计算与通信，相对 force balancing 提升 8% 训练效率。这里的隐含假设是：严格计算平衡不会显著损害专家专业化与模型质量；通信优化带来的收益不会被调度开销抵消；8% 的测量口径在更大规模与更复杂网络下可复现。
5. 第四个问题是评价口径。论文提出“约 8 倍智能/算力”这一高层结论，但摘要与检索片段没有给出该指标的完整定义、算力分母的边界（是否包含增长搜索、数据筛选、失败重跑、后训练蒸馏与评测成本）以及基准加权方式。若“智能”是多个基准的复合分数，“算力”只统计某一阶段的有效 FLOPs，那么 8× 的结论对口径非常敏感。这是全文最需要回原文核验的判断之一。
6. 论文的隐含假设还包括：增长操作可以保留已学知识且不引发严重灾难性遗忘；新增专家/层/宽度能在合理步数内收敛；数据难度与多样性可被可靠测量；后训练阶段从十多个 SFT/RL teacher 蒸馏的成本可以被排除在“低成本”叙事之外；基准套件能够代表前沿能力。任何一条不成立，PACE 的“成本效率”结论都会被削弱。
7. 边界条件方面，PACE 是一种大规模工业训练范式，依赖模型增长基础设施、数据管线、专家并行系统和教师模型集合。对小规模团队或单卡环境，增长带来的工程复杂度可能超过收益；对多语言、长上下文、安全对齐等维度，检索证据没有覆盖。论文的“前沿智能”主张主要落在代码、数学、语言推理、知识与 agentic 基准上，不能直接外推到所有能力维度。

Q2: 有哪些相关研究？

1. 论文的 Related Work 没有在检索片段中完整出现，因此以下按 Introduction 的引用线索与领域地图组织，并明确区分“论文显式提及”与“相邻文献背景”。论文 Introduction 显式提到 DeepSeek-AI（2024、2026）、OpenAI（2025）、Xiaomi LLM-Core Team（2026b），并把 MoE 视为开放模型扩大总参数、保持每 token 计算量较小的主流选择。
2. 第一类相关工作是缩放律与算力最优训练。经典路线在固定架构下研究参数、数据与算力的最优分配；PACE 把“架构本身可变”引入缩放律，提出 Growth Scaling Law，在匹配算力预算下比较“增长模型”与“固定规模模型”。它的新意不在于重新拟合一条固定架构的缩放曲线，而在于把增长时间表作为可优化变量。
3. 第二类是渐进式/增长式网络。领域内已有 Net2Net、Progressive Stacking、bert2BERT、LiGO、MSG 等宽深增长与函数保持方法，核心难点是新增参数如何初始化、如何保持已有函数、如何重置优化器状态、如何避免增长后的性能回退。InfiGrow2026 显然属于这一谱系，但检索片段没有给出它具体采用哪种增长算子，也没有说明是否对 router、归一化层与残差结构做特殊处理。
4. 第三类是 MoE 与专家并行系统。GShard、Switch Transformer、DeepSpeed-MoE、Tutel、FasterMoE、MegaBlocks 等工作分别从路由、容量因子、专家并行通信与负载均衡角度推进。InfiEPFlow 的差异点被描述为“系统级专家并行负载均衡，联合优化计算与通信，并在严格计算平衡下取得 8% 效率提升”。这更像系统论文的贡献，而不是路由算法本身的创新。
5. 第四类是数据课程与数据混合。已有工作研究数据配比、质量过滤、难度课程、领域重加权与 mid-training 数据选择。InfiCoScale 把多样性、难度、质量三个维度与增长阶段同步，理论上接近“课程学习 + 数据混合律”的结合。检索片段还出现 mid-training mixture 的 recalled portion、agentic-style 交互数据与长上下文长度扩展等线索，说明其数据管线可能同时覆盖通用语料、agentic 轨迹与长上下文数据；但具体配比与消融不在证据中。
6. 第五类是后训练与蒸馏。论文提到从“十多个 SFT 与 RL teacher”向学生策略迁移能力，并对每个 RL teacher 按其 RL 训练分布采样输入进行蒸馏；多轮 agent 数据采用 prefix replay。这与多教师蒸馏、RL 教师到学生策略的能力迁移、以及 agentic 轨迹回放相关工作直接相邻。PACE 把后训练也纳入“渐进能力扩展”的总叙事，但摘要中的成本效率主张主要针对预训练，后训练教师成本是否计入需要核对。
7. 第六类是 agentic 评测。论文使用 SWE-bench Verified、SWE-Bench Pro、Terminal-Bench 2.1、BFCL-v4、τ3-Bench、τ3-Banking、BrowseComp、DeepSearchQA、Agents’ Last Exam 等基准，覆盖软件工程、工具调用、浏览与研究型搜索。这些基准与当前 agent 研究方向高度重合，但也带来环境版本、验证器偏差、数据污染与可复现性问题。
8. 第七类是“生物认知发展”类比。论文用人类大脑随学习推进逐步扩展功能容量、知识难度与多样性同步上升来类比模型训练。这是动机性框架，不是可检验的理论；它帮助论文把“增长”和“课程”统一到“认知扩展”叙事中，但不能替代对增长收益的机制解释。

Q3: 论文如何解决这个问题？

1. 总体思路：PACE 把预训练视为“模型容量—数据课程—系统效率”三维联合调度问题，而不是先固定架构与数据日程再一次性训练。它按四个连续增长阶段组织训练，每个阶段同时调整模型宽度/深度、数据多样性/难度/质量以及专家并行执行策略，使模型始终处于有挑战但可学习的状态。
2. 第一支柱 InfiGrow2026：在预训练中逐步扩展模型宽度与深度。论文称在匹配算力预算下，增长模型一致优于固定规模模型，并用 Growth Scaling Law 实验支撑。检索片段显示 Figure 6 比较了“有增长”与“无增长”模型在相同训练算力下的平均分数，并指出宽度增长与深度增长都存在；但片段在关键处截断，无法确认具体增长幅度、增长时刻、参数初始化方式、优化器状态是否重置、学习率是否重新 warmup，以及 router/专家是否随宽度扩展。
3. 第二支柱 InfiCoScale：随每个增长阶段协同扩展训练数据的多样性、难度与质量。其目标是避免“小模型吃太难的数据”和“大模型反复吃太简单的数据”两种浪费。论文摘要没有给出三维指标的定义，但可以合理推断其数据管线包含质量过滤、难度分层、领域/任务多样性采样与阶段化配比。检索片段还提到 mid-training mixture 的 recalled portion、agentic-style 软件工件交互数据与长上下文长度扩展，说明数据课程可能跨越通用预训练、mid-training 与长上下文阶段；这些属于片段线索，具体机制需回原文确认。
4. 第三支柱 InfiEPFlow：系统级专家并行负载均衡。论文称其联合优化计算与通信，在保持严格计算平衡的同时相对 force balancing 提升 8% 训练效率。这里的“严格计算平衡”意味着不牺牲各专家的计算负载均衡来换取通信收益；实现上可能涉及专家到设备的重映射、token 路由的容量控制、all-to-all 通信调度与计算/通信重叠。检索证据只给出结论，没有给出算法伪代码、通信模型或消融。
5. 训练流程：按四个增长阶段训练 InfiX-V1，最终得到 209B 总参数、14B 激活参数的 MoE 模型。论文把 base 模型与 preview 模型分开报告：base 用于与 DeepSeek-V4-Flash-Base、MiMo-V2.5-Base 等 base 模型比较；preview 经过后训练，用于与 DeepSeek-V4-Flash（0731）、DeepSeek-V4.1-Flash（1017）等 post-trained 模型比较。
6. 后训练：检索片段显示，论文把十多个 SFT 与 RL teacher 的能力迁移到学生策略；每个 RL teacher 在其 RL 训练分布上采样输入进行蒸馏；多轮 agent 数据采用 prefix replay；agent 在隔离沙箱中完成多轮任务，领域验证器与 rollout grader 提供正确性与质量信号；rollout 并发执行，教师感知调度器在 worker 组之间平衡 token 分配，并用有界预取控制主机内存。这些细节说明其后训练不是简单的单教师 SFT，而是多教师、多轮、带验证器的蒸馏/RL 管线。
7. 为什么三支柱要协同：只有模型增长而没有数据协同，新增容量可能被简单数据“喂不满”；只有数据课程而没有增长，后期容量瓶颈仍在；只有算法而没有 EPFlow，大规模 MoE 的通信与负载不均会吞掉收益。PACE 的卖点是把三者放在同一时间轴上联合设计，而不是分别优化。
8. 证据缺口：检索片段没有给出 InfiGrow 的具体增长算子、增长时间表、参数预算分配、router 扩展方式、数据难度/多样性指标、InfiEPFlow 的调度算法与 8% 的测量细节，也没有给出四阶段各自的 token 数与算力分配。因此“如何解决”的机制层描述只能部分成立，关键实现仍需回方法章节与附录核对。

Q4: 论文做了哪些实验？

1. 评测组织：论文把评测分为通用能力与 agentic 能力两大类，并使用内部框架与统一协议评测所有模型。通用能力基准包括 IFBench、AutoLogi、GPQA Diamond、AA-Omniscience-v1.1 Public、HMMT 2026、IMO-AnswerBench-v2、SciCode、ICPC 2025、IOI 2026；agentic 能力基准包括 JobBench、τ3-Banking、τ3-Bench、SWE-Bench Pro、DeepSWE-v1.1、HLE with tools、BrowseComp、BrowseComp-ZH、WideSearch、DeepSearchQA、Agents’ Last Exam、AutomationBench、SWE-bench Verified、Terminal-Bench 2.1、BFCL-v4。附录 E 据称给出详细基准规格与评测协议，但检索片段未包含附录内容。
2. 对比模型：摘要明确提到 InfiX-V1-base 对比 DeepSeek-V4-Flash-Base 与 MiMo-V2.5-Base；InfiX-V1-preview 对比 DeepSeek-V4-Flash（0731）与 DeepSeek-V4.1-Flash（1017）。摘要中的对比图图例还出现 DeepSeek-V4-Pro、DeepSeek-V4-Pro-base、Hy3-preview、GLM-5.3-Flash 等名称，说明论文的对比集合不止两个基线。
3. Growth Scaling Law 实验：论文在匹配算力预算下比较“逐步增长模型”与“固定规模模型”的平均分数，并用 Figure 6 展示。检索片段明确提到宽度增长与深度增长两条线，并称两者在相同训练算力下都带来更高平均分；但具体横轴（训练 FLOPs、token 数还是阶段算力）、纵轴（哪些基准的平均）、模型规模点、随机种子与置信区间均未在片段中出现。
4. 数据协同实验：InfiCoScale 的效果主要以“避免数据与容量错配、减少浪费算力”的叙事出现。检索片段没有给出“固定数据日程 vs 协同扩展数据”的消融表，也没有给出多样性/难度/质量三个维度各自的贡献。因此数据协同目前是方法论主张，缺少可复核的定量拆解。
5. 系统实验：InfiEPFlow 与 force balancing 对比，报告 8% 训练效率提升，并强调保持严格计算平衡。检索片段没有说明效率是吞吐、MFU、step time 还是端到端 wall-clock，也没有给出不同专家数、不同网络拓扑、不同 batch size 下的扩展曲线。
6. 主结果表：Results 片段给出一张四列结果表的部分行：AutomationBench 为 50.50、37.30、56.17、49.50；SWE-bench Verified 为 92.00、88.00、95.00、89.65；Terminal-Bench 2.1 为 85.39、83.90、86.89、75.28；BFCL-v4 为 71.06、70.27、69.28、70.92。片段没有捕获列头，因此不能仅凭该片段把每一列归给具体模型。heuristic_draft 将第一列归为 InfiX-V1-preview，并补充 DeepSWE-v1.1 69.03、SWE-Bench Pro 64.30、SWE-bench Verified 92.00、Terminal-Bench 2.1 85.39 等数字；这些数字中只有部分能在检索片段中看到，列归属需回原文核对。
7. 数学结果：检索片段还出现“MATH 64.10，领先 DeepSeek-V4-Flash +2.08，领先 MiMo-V2.5、Mistral-Large-3、Step-3.5-Flash”的描述，说明论文在竞赛级数学基准上做了单独比较；但该片段的上下文不完整，无法确认是 base 还是 preview、是否使用工具、评测协议是否与对比模型一致。
8. 后训练实验：检索片段显示后训练涉及十多个 SFT/RL teacher、按 teacher 的 RL 分布采样、多轮 agent 数据的 prefix replay、隔离沙箱、领域验证器与 rollout grader、并发 rollout、教师感知调度与有界预取。这些是工程与数据管线层面的实验设计，但片段没有给出教师数量、蒸馏 token 数、RL 步数、验证器类型与失败率。
9. 消融与负结果：检索证据中能确认的消融只有“增长 vs 不增长”的匹配算力比较，以及“InfiEPFlow vs force balancing”的系统比较。没有看到数据课程消融、增长算子消融、宽度/深度单独贡献的完整表、router 扩展策略消融、后训练教师消融或规模扩展曲线。失败模式方面，检索片段提到训练中出现明显 loss spike 与激活离群值，之后才引入 SwiGLU clipping；这说明增长训练存在稳定性问题，但论文是否系统报告失败案例尚不清楚。

Q5: 发现了什么实验现象？

1. 增长在匹配算力下优于固定规模，这是论文最核心的实验现象。检索片段称 Figure 6 比较了同一训练算力下有增长与无增长模型的平均分，并显示宽度增长和深度增长都存在正向收益。该现象支持“容量扩展时点”本身是一个可优化变量，而不仅是“最终模型多大”。但片段没有给出增益幅度、误差条与规模点，无法判断收益是随规模扩大而增大、饱和还是反转。
2. 宽度与深度可能不是同一种收益来源。论文把两者都纳入 InfiGrow，但检索片段只说到“both width and depth growth”，没有拆解各自对平均分、收敛速度、稳定性与专家路由的影响。合理推断：宽度增长更直接影响表示维度与专家容量，深度增长更影响组合深度与推理步数；两者对数据难度课程的需求可能不同。这是后续阅读应重点核对的消融点。
3. 数据协同扩展的效果目前主要是“避免浪费”的机制性论断，而不是可直接观察的曲线。论文没有在检索片段中展示“固定数据日程”与“协同数据日程”在相同算力下的对比，因此无法判断 InfiCoScale 的增益是否独立于模型增长。若数据课程本身就能带来大部分收益，PACE 的三支柱叙事会被削弱。
4. InfiEPFlow 的系统收益是明确的：相对 force balancing 提升 8% 训练效率，同时保持严格计算平衡。这个现象说明在大规模 MoE 中，负载均衡策略的通信感知设计可以带来实际吞吐收益。但“严格计算平衡”可能限制专家特化：为了计算均衡而频繁重映射 token，可能降低路由的语义一致性；8% 是吞吐收益还是端到端收益，也需要核对。
5. 主结果表呈现的不是“全面碾压”，而是“局部领先 + 局部持平/落后”的格局。以检索片段中的四列为例：SWE-bench Verified 有一列达到 95.00，高于 92.00；Terminal-Bench 2.1 有一列 86.89，高于 85.39；AutomationBench 有一列 56.17，高于 50.50；BFCL-v4 的最高值是 71.06，与 70.92 非常接近。若 heuristic_draft 的列归属正确，即第一列是 InfiX-V1-preview，那么它在 SWE-bench Verified 与 BFCL-v4 上领先，但在 Terminal-Bench 2.1 与 AutomationBench 上并非最高。这与摘要中“在若干领域匹配 DeepSeek-V4.1-Flash”的措辞一致，而与“全面超越”的强主张不完全一致。
6. Agentic 能力是 preview 的主要卖点。检索片段称 InfiX-V1-preview 在 agentic 与 tool-use 基准上尤其强，并在除两个任务外的所有任务上超过 DeepSeek-V4-Flash-0731。这个“all but two”的说法来自 heuristic_draft，检索片段只支持“particularly strong on agentic and tool-use benchmarks”，没有给出完整的任务级胜负表。合理推断：preview 的后训练大量依赖 agentic 轨迹、沙箱验证器与多教师蒸馏，因此其优势集中在软件工程、工具调用与多轮任务，而在纯知识或竞赛数学上未必同样领先。
7. “8× 智能/算力”与基准表上的有限领先之间存在张力。若 InfiX-V1 只在部分基准上领先几个点，8× 的效率结论必须依赖算力分母的显著缩小，或依赖一个对成本敏感的复合指标。检索片段没有给出该指标的计算方式，也没有给出与最强竞争模型的算力对比表。因此更稳妥的解读是：论文报告了一个“成本效率包络”层面的结论，而不是“每个基准都 8× 更好”。
8. 训练稳定性是一个被间接揭示的失败模式。检索片段提到 SwiGLU clipping 不是从训练开始就使用，而是在观察到明显 loss spike 后才引入，且这些 spike 与激活离群值同时出现。这说明增长训练并非平滑无痛：新增容量可能引发激活尺度漂移，需要后验的稳定化手段。论文是否对增长阶段的 warmup、归一化、路由温度或优化器状态做特殊处理，是判断其可复现性的关键。
9. 专家扩展的收敛问题也被片段提及。检索片段出现“routed experts 的扩展需要让新增专家收敛”的表述，暗示 MoE 增长不是简单复制/router 扩容，新增专家需要足够的 token 与训练步数才能专业化。若增长阶段过短，新增专家可能成为“死专家”或负载不均来源，进而影响 InfiEPFlow 的负载均衡。
10. 后训练管线的复杂度可能被“低成本”叙事低估。十多个 SFT/RL teacher、按 teacher 分布采样、多轮 agent prefix replay、隔离沙箱、领域验证器、rollout grader、并发 rollout、教师感知调度与有界预取，这些都是显著的系统与数据成本。论文的 8× 效率是否只统计预训练算力，还是也包含后训练与教师推理成本，是实验观察中最需要追问的口径问题。
11. 负结果与边界案例在检索证据中几乎缺失。没有看到增长失败案例、数据课程反效果、EPFlow 在异构网络下退化、后训练蒸馏导致遗忘、或 agentic 基准过拟合的报告。这不代表论文没有做，而是当前证据不足以判断其失败模式覆盖程度。

Q6: 有什么可以进一步探索的点？

1. 增长策略的学习与自动化。当前 PACE 的增长时间表是人工设计的四阶段方案；后续可以把“何时增长、增长宽度还是深度、增长多少专家”建模为受算力约束的序列决策问题，用在线收益估计或贝叶斯优化搜索增长策略。关键不是再手工调一个 schedule，而是建立可迁移的 growth policy，使不同模型规模与数据预算都能复用。
2. 增长缩放律的理论化。论文提出 Growth Scaling Law 的实验现象，但缺少解释：为什么在匹配算力下增长优于固定规模？收益来自优化景观、表示容量、数据效率还是课程匹配？后续可以在小规模可控实验中分离这些因素，研究增长时刻与数据难度分布的交互，甚至给出增长模型的损失上界或有效容量模型。
3. 增长算子的系统比较。需要比较宽度增长、深度增长、专家扩展、以及三者组合在函数保持、梯度尺度、优化器状态迁移、router 扩展与归一化层处理上的差异。特别是 MoE 场景下，新增专家如何初始化、如何避免路由坍塌、如何让旧专家与新专家负载均衡，都是尚未在检索证据中展开的问题。
4. 数据难度、多样性与质量的在线度量。InfiCoScale 的核心难点是把三个抽象维度变成可操作的采样信号。后续可以研究基于模型损失、梯度、置信度、验证器通过率或 IRT 类模型的数据难度估计；研究多样性度量与领域覆盖的关系；研究质量过滤与难度课程之间的耦合，避免“越难越采”导致低质量长尾数据被过度加权。
5. 数据课程与模型增长的联合消融。需要设计 factorial 实验：固定模型增长但关闭数据协同、固定数据日程但开启模型增长、两者都开启、两者都关闭，并在相同算力与相同 token 预算下比较。只有这样才能判断 PACE 的三支柱是否存在超加性协同，还是主要收益来自其中某一支柱。
6. 专家并行调度的通信—计算联合优化。InfiEPFlow 的 8% 是一个起点；后续可以研究异构网络、跨数据中心、弹性训练与故障恢复场景下的负载均衡，研究通信压缩、拓扑感知路由、all-to-all 重叠与专家重映射的联合策略。还需要明确“严格计算平衡”对模型质量的影响，避免为了吞吐牺牲专家特化。
7. 后训练与增长的耦合。论文的后训练发生在增长完成之后；一个自然问题是：能否在后训练阶段继续增长，或让 SFT/RL 教师的能力迁移与模型容量扩展交替进行？多教师蒸馏、RL teacher 到学生的能力迁移、多轮 agent prefix replay 都可以与增长 schedule 联合设计，形成“预训练—mid-training—后训练”一体化的认知扩展。
8. Agentic 训练的验证器与环境扩展。论文依赖隔离沙箱、领域验证器与 rollout grader 提供信号；后续可以研究验证器的可靠性、奖励黑客、环境版本漂移与多轮信用分配。对于软件工程、浏览、研究型搜索等任务，如何构建可复现、抗污染、覆盖长尾的 agentic 环境，比单纯增加 benchmark 数量更重要。
9. “智能/算力”指标的定义与标准化。需要把算力分母拆分为预训练、增长搜索、数据筛选、后训练、教师推理、失败重跑与评测成本；把“智能”拆分为通用、代码、数学、知识、agentic 与安全等维度，并报告不同加权下的敏感性。只有标准化口径，8× 这类结论才能跨论文比较。
10. 跨领域外推。PACE 目前主要在语言与代码/agentic 基准上验证；可以外推到多模态、科学发现、生物信息学、长上下文、具身智能与端侧模型。不同领域的“数据难度”和“容量瓶颈”定义不同，增长策略是否需要领域特定的课程，是值得研究的问题。
11. 可复现性与小规模复现。论文依赖大规模工业基础设施与专有数据；后续需要给出小规模开源复现配方，包括增长算子、数据课程、EP 调度与评测脚本，并报告多种子方差。只有在较小规模上可复现，Growth Scaling Law 才能被独立验证。
12. 安全与对齐。渐进增长可能改变模型的安全行为与拒答边界；后训练蒸馏也可能把教师的不安全行为迁移给学生。后续应研究增长阶段的安全评估、对齐税、以及多教师蒸馏中的安全过滤与责任归属。

Q7: 总结一下论文的主要内容

论文的主线不是单一模型结构创新，而是把预训练视为一个随模型能力演化的动态过程。作者首先给出动机：当前 LLM 依靠参数与数据规模持续进步，MoE 成为开放模型扩大总参数、保持每 token 计算量较小的主流选择，但预训练成本不断上升；固定模型架构与固定数据日程从训练一开始就锁定，会导致后期学习放缓，并让数据难度与模型容量错配，浪费算力。论文用生物智能的发育过程作类比：人脑不是一开始就满容量，而是随学习推进逐步扩展功能容量，同时接触越来越难、越来越多样的知识。由此提出 PACE（Progressive Adaptive Cognitive Expansion），试图让训练节奏适应模型不断演化的认知容量。
PACE 由三个协同设计支柱组成。第一是 InfiGrow2026：在预训练中逐步扩展模型宽度与深度，而不是从第一步就训练最终架构。论文用 Growth Scaling Law 实验说明，在匹配算力预算下，增长模型一致优于固定规模模型；检索片段还显示 Figure 6 比较了相同训练算力下有增长与无增长模型的平均分，并指出宽度增长与深度增长都带来收益。第二是 InfiCoScale：随每个增长阶段同步提升训练数据的多样性、难度与质量，避免把算力花在与当前模型容量不匹配的数据上；其目标是让数据课程与模型容量同步上升，而不是用一套固定数据配比贯穿始终。第三是 InfiEPFlow：面向专家并行的系统级负载均衡方案，联合优化计算与通信，在保持严格计算平衡的同时，相对 force balancing 提升 8% 训练效率。三者分别对应模型容量、数据课程与系统效率，论文强调它们是 co-designed，而不是三个独立技巧的拼接。
在训练流程上，作者按四个连续增长阶段训练 InfiX-V1，最终得到一个总参数 209B、激活参数 14B 的 MoE 模型。论文把模型分为 base 与 preview 两个报告对象：InfiX-V1-base 用于和 DeepSeek-V4-Flash-Base、MiMo-V2.5-Base 等 base 模型比较，被报告为达到 state-of-the-art；InfiX-V1-preview 经过后训练，用于和 DeepSeek-V4-Flash（0731）、DeepSeek-V4.1-Flash（1017）等 post-trained 模型比较，被报告为超过前者并在若干领域匹配后者。摘要还给出一个更高层的结论：InfiX-V1 相对最强竞争模型提供约 8 倍“智能/算力”效率，说明前沿能力可以在更高效的节奏化训练路径上实现。
实验部分覆盖通用能力与 agentic 能力两大类。通用基准包括 IFBench、AutoLogi、GPQA Diamond、AA-Omniscience-v1.1 Public、HMMT 2026、IMO-AnswerBench-v2、SciCode、ICPC 2025、IOI 2026；agentic 基准包括 JobBench、τ3-Banking、τ3-Bench、SWE-Bench Pro、DeepSWE-v1.1、HLE with tools、BrowseComp、BrowseComp-ZH、WideSearch、DeepSearchQA、Agents’ Last Exam、AutomationBench、SWE-bench Verified、Terminal-Bench 2.1、BFCL-v4。论文称使用内部框架与统一协议评测所有模型，附录 E 给出基准规格与评测协议。
从检索到的结果片段看，InfiX-V1-preview 在 agentic 与工具使用基准上表现突出。结果表片段显示四列模型在 AutomationBench 上分别为 50.50、37.30、56.17、49.50；SWE-bench Verified 为 92.00、88.00、95.00、89.65；Terminal-Bench 2.1 为 85.39、83.90、86.89、75.28；BFCL-v4 为 71.06、70.27、69.28、70.92。由于片段没有捕获列头，不能仅凭该片段把每一列归给具体模型；heuristic_draft 将第一列归为 InfiX-V1-preview，并补充 DeepSWE-v1.1 69.03、SWE-Bench Pro 64.30 等数字，但这些归属需要回原文核对。即便按该归属解读，InfiX-V1-preview 也不是所有基准都最高：SWE-bench Verified 有列达到 95.00，Terminal-Bench 2.1 有列达到 86.89，AutomationBench 有列达到 56.17。这与摘要“在若干领域匹配 DeepSeek-V4.1-Flash”的措辞一致，说明论文的强项是局部领先与整体竞争力，而不是全面碾压。
论文还报告了 MATH 64.10、领先 DeepSeek-V4-Flash +2.08 的数学结果，以及 Growth Scaling Law 中“相同训练算力下增长模型平均分更高”的现象。系统层面，InfiEPFlow 相对 force balancing 的 8% 效率提升是少数给出明确数字的机制性结果。后训练层面，检索片段显示论文使用十多个 SFT 与 RL teacher 向学生策略迁移能力，每个 RL teacher 在其 RL 训练分布上采样输入进行蒸馏，多轮 agent 数据采用 prefix replay；agent 在隔离沙箱中完成多轮任务，领域验证器与 rollout grader 提供正确性与质量信号；rollout 并发执行，教师感知调度器在 worker 组之间平衡 token 分配，并用有界预取控制主机内存。这说明 preview 的 agentic 能力不是单纯来自预训练，而是来自一条复杂得多教师蒸馏与验证器驱动管线。
论文的论证主线可以概括为：固定容量与固定数据日程造成后期收益递减和算力浪费；PACE 通过模型增长、数据协同与专家并行系统优化，把训练保持在高效学习区间；四阶段训练得到 209B/14B MoE；base 与 preview 分别在 base 与 post-trained 比较中取得有竞争力的结果；最终以“智能/算力”效率而非单纯绝对分数作为核心卖点。这条主线是连贯的，但证据链有几个薄弱处：第一，Growth Scaling Law 的完整实验设置、规模点与方差未在检索片段中出现；第二，InfiCoScale 缺少独立的消融证据，数据协同的增益可能被模型增长掩盖；第三，InfiEPFlow 的 8% 是吞吐、MFU 还是端到端 wall-clock 不明确；第四，“8× 智能/算力”的指标定义与算力分母边界未给出；第五，主结果表列头缺失，部分数字归属不确定；第六，后训练依赖大量教师与验证器，其成本是否计入“低成本”叙事需要核对；第七，训练中出现 loss spike 与激活离群值，SwiGLU clipping 是后验引入的稳定化手段，说明增长训练并非无痛。
总体而言，这篇论文的价值更可能落在“训练范式与系统协同”层面：它把模型增长、数据课程与专家并行放在同一时间轴上，提出了一套可操作的工业训练流程，并用 209B/14B MoE 与多类基准展示其可行性。它的最强主张是成本效率与 agentic 能力，而不是每一个基准的绝对 SOTA；读者应把“8× 效率”视为需要核对口径的复合结论，把“全面超越”视为需要逐表核对的具体主张。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与 agent 方向直接相关：论文使用多轮沙箱任务、领域验证器、rollout grader、十多个 SFT/RL teacher 蒸馏与 prefix replay 训练 agentic 能力，并在 SWE-bench Verified、Terminal-Bench 2.1、BFCL-v4、τ3-Bench 等基准上报告结果。这些工程细节对构建…

## 基本信息

- 作者：Botao Yang, Cheng Li, Chenghao Zhang, Congkai Xie, Dongkuan Wu, Donglai Ge, Fangwei Zuo, Gengqi Yang, Hanjie Fu, Hao Ruan, Hao Xue, Jihang Zhang, Jingwei Shi, Jinjia Li, Kejing Yang, Lei Chen, Ming Li, Ouxiang Zhou, Pan Sun, Pengxiang Li, Qiang Xu, Ran Liu, Shizhan Fang, Shuyue Deng, Songmiao Wang, Su Lu, Tian Wang, Tianyi Lyu, Tong Bai, Weiqian Lin, Wenjun Wang, Xijun Xiang, Xinxin Peng, Xuan Ma, Xuhuan Li, Ya Gao, Yanggan Gu, Yifan Yang, Yijin Zhou, Yiming Zhang, Youhui Bai, Yuanyi Wang, Yueyang Xing, Yuhang Liu, Yujie He, Yujuan Cao, Yuqin Huang, Yuyang Cheng, Yuzhe Li, Zhan Chen, Zhaoyi Yan, Zhen Hu, Zheng Liu, Zhenquan Yao, Zhichao Zheng, Zhijie Sang, Zhitian Hou, Jianmin Wu, Hongxia Yang
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CL, cs.LG
- 日期：2026-11-30
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2611.41324v2`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了 PDF 语义检索的 Introduction、Results 与 References 片段，但 field_evidence_map 多个锚点被参考文献噪声污染（如 1,600 NCOs、125 aircraft、ZNDH 等内容与本文无关），已优先采用摘要、Introduction 与 Results 的干净片段，并对无法确认的表头、数值归属与机制细节标注了证据缺口。
