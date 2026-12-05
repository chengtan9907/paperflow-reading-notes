---
user_id: "cheng tan"
paper_id: 23302
arxiv_id: "2611.41901v2"
title: "EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training"
institution: "Microsoft Research Asia；苏州大学（基于作者名单推断；论文元数据 institution 为空，PDF 片段未展示 affiliation，需以原文为准）"
publish_date: "2026-11-30"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Nov 2026/2611.41901v2.pdf"
pdf_url: "https://arxiv.org/pdf/2611.41901v2"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Nov 2026.md"
saved_at: "2026-12-05T03:07:52"
---
# EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：tool-using agents · recursive self-improvement · environment optimization · agent post-training

## 一句话总结

EnvOpt 将工具智能体后训练中的环境构造改造成以可追踪行为地图、忠实环境实现和目标条件上下文精炼为核心的闭环优化过程，使数据智能体能够随目标模型变化持续生成更匹配的训练环境。

## 摘要

> Data-centric recursive self-improvement (RSI) seeks to improve a model by repeatedly turning its evolving behavior into new training data. For tool-using agents, sustaining this process is more difficult because the data are executable environments: each round must preserve a coherent and tight connection from observed behavior to training intent, executable realization, and realized learning outcomes. Our analysis finds that even a capable agent frequently loses this connection, showing an incomplete understanding of model behavior, unfaithful implementation of intended environments, and ineffective use of feedback across iterations. To address these challenges, we introduce \method{}, a framework that organizes environment evolution around traceable training targets. It combines a traceable behavioral map to expose recurring patterns, iterative environment construction to faithfully realize training targets as executable environments, and target-conditioned context refinement to facilitate accumulated feedback utilization. This turns environment generation from a sequence of isolated attempts into a closed-loop data improvement process that adapts as the target model changes. Extensive experiments on $τ^2$-Bench, BFCL-v4, and AppWorld show that \method{} yields substantial improvements in the target model's performance, while the vanilla agent baseline shows no consistent improvement trend.

Q1: 这篇论文试图解决什么问题？

一、问题定位
论文要解决的不是“如何再生成一批工具调用样本”，而是“当目标模型在每轮训练后发生变化时，数据智能体能否可靠地把上一轮的行为证据、训练意图和评测反馈转成下一轮可执行训练环境”。这把数据中心 RSI 的数据面从静态数据生成提升为数据-模型共同演化的闭环控制问题。
二、为什么工具智能体更难
工具智能体的训练数据是可执行实例，定义状态、工具行为、任务和结果验证。环境实现若有偏差，RL 可能学到验证器或环境伪影，而不是目标能力；目标模型变化又会导致行为分布漂移，上一轮有效的任务可能迅速失效。因此，数据构造必须同时满足可执行、可验证、与当前模型能力匹配、能产生学习信号四个条件。
三、论文诊断的三类断裂
1. 行为分析不完整：自由文本式轨迹总结容易遗漏恢复机制、误判失败原因，形成对目标模型的部分或偏置视图。
2. 环境实现不忠实：从训练意图到环境、任务、验证器的翻译走样，数据没有真正压测想要训练的能力。
3. 跨轮反馈利用低效：训练奖励与评测结果没有转成下一轮可学习任务设计，迭代退化为一系列孤立尝试。
四、现有路线缺口
AgentScaler、EnvScaler、ScaleEnv、Agent World Model、EnvFactory 等工作证明可执行环境可以自动合成和扩展，但它们多是一次性、静态或与目标模型脱钩；RSIBench-Data 则显示数据智能体能发现有用策略，却难以跨训练轮稳定改进，存在 discovery–reliability gap。
五、核心研究问题与隐含假设
核心问题是：反馈能否可靠指导下一轮数据构造，使环境随模型共同演化。方法隐含假设包括：可执行验证器足够可靠；行为覆盖度和失败覆盖度可测；公开 split 可指导演化而私有 split 可防污染；强数据智能体可以承担分析、构建和评审。若这些假设不成立，闭环可能放大错误而不是自我改进。
六、评价难点
环境质量难以直接度量，论文只能用下游模型性能、行为覆盖度、分析长度、跨轮稳定性等间接指标。需要区分“数据更多”与“数据更对”，并警惕公开 split 过拟合、验证器漏洞和 LLM 评审偏差。

Q2: 有哪些相关研究？

说明：提供的原文片段未包含完整 Related Work 章节，以下依据引言、方法、实验中的引用线索重组，不能替代原文综述。
一、递归自我改进与数据智能体
MetaRSI 把数据、harness、模型视为三个可写表面；本文聚焦数据与模型表面的交互，即数据智能体随目标模型演化构造训练数据。RSIBench-Data 揭示数据智能体的 discovery–reliability gap：能发现有用策略，但跨训练轮难以稳定改进。EnvOpt 直接回应这一缺口。
二、工具使用智能体与可执行评测
τ²-Bench、BFCL-v4（multiturn）、AppWorld 提供多轮工具调用、状态化环境和结果验证。它们既是评测基准，也是训练环境来源；与静态问答 benchmark 不同，工具智能体的数据必须包含工具定义、交互轨迹和可执行验证。
三、可执行环境合成与缩放
AgentScaler、EnvScaler、ScaleEnv、Agent World Model、EnvFactory 证明环境、任务和验证器可以自动构造或规模化扩展。这些路线主要解决“有没有足够环境”，而 EnvOpt 进一步问“环境是否忠实对应目标模型的训练意图，并能随模型变化迭代修正”。
四、智能体强化学习后训练
论文用 GRPO 训练目标模型，并与固定环境集的 online RL 比较。相关路线通常把环境视为给定资源，重点在算法、奖励或轨迹采样；EnvOpt 把环境质量本身作为可优化变量，且保持训练与评测服务固定，以隔离数据面的贡献。
五、行为分析、失败归因与可追踪性
TBM 用源轨迹 grounding 的机制记录、分层合并和抽查评审，连接行为机制、任务要求、失败/恢复模式与来源条件。这与自由文本总结、单轮 LLM 评审形成对比；其评价指标是任务模式覆盖率和失败机制覆盖率，属于 LLM 辅助的间接度量，仍需人工效度验证。
六、与相邻范式的差异
Codex-Vanilla 是自主数据智能体但缺少结构化可追踪分析和闭环修正；Fixed-Env 有在线 RL 但环境不更新；AWM/EnvScaler 扩大静态环境数量但不以目标模型反馈为条件。EnvOpt 的增量在于把“行为理解—环境实现—学习反馈”组织成闭环，而不是单纯扩大数据规模。
七、可能遗漏的相关线
完整综述可能还覆盖课程学习、self-play、环境随机化、验证器合成、合成数据筛选、agent memory 与多智能体协作；这些在提供的片段中未展开，需回原文核对。

Q3: 论文如何解决这个问题？

一、总体闭环
EnvOpt 把第 t 轮的研究上下文 C_t 作为条件，先由 TBM 产出对目标模型行为与失败模式的紧凑可追踪分析，再由 IEC 构建环境-任务-验证器集合 D_t，交给固定的训练与评测服务更新目标模型并返回反馈，最后由 TCR 把“期望—观察”差异整理成 C_{t+1}。数据智能体因此不是生成一批静态数据，而是在每轮根据目标模型的实际学习结果修正下一轮数据构造。
二、可追踪行为地图 TBM
1. 输入是任务 i 的原始轨迹 T_{t,i}，包含指令、工具定义和观察到的交互。
2. ExtractReview 从轨迹中抽取并源审校出一组机制记录 M_t；每条记录把环境机制、任务要求、观察到的失败或恢复，链接到来源轨迹和适用条件。
3. FactorMerge 做有界分层合并：抽取共享前提，但保留不同 actor、scope、dependency 和 recovery branch，避免把不同失败机制过度合并。
4. 为控制评审成本，随机抽取 10% 的机制记录构成 M_check 做精炼检查；这意味着覆盖是抽样保障而非完备保证。
5. 最终同时保留持久证据层和紧凑阅读视图，使分析既可复核又可被下游构建器消费。
三、迭代环境构建 IEC
IEC 按“规划—实现—独立评审”生成候选三元组 (e, x, v)，即环境、任务、验证器。Builder 子智能体按规格产出候选；当前目标模型在代表性任务上做 probe rollout；独立 review agent 检查实现是否忠实于规格、任务是否可执行、验证器是否真的测到目标能力。未通过则回到规划或实现阶段修正。这样把“训练意图”逐层翻译成可执行实例，并用目标模型的实际行为做目标条件校验。
四、目标条件上下文精炼 TCR
TCR 组织三类信号：训练目标、实际 RL 经验、评测反馈。它做“期望能力—RL 动态—相关表现”的对照：预期模型应获得什么能力，实际训练奖励/轨迹显示什么动态，最终评测又表现如何。数据智能体联合检查训练奖励与评测结果，把差异归因为任务难度、验证器偏差、覆盖缺口或反馈误读，再写入下一轮研究上下文。
五、设计权衡
1. 可追踪性 vs 压缩：证据层保留来源，阅读视图压缩给构建器；若压缩过度会丢失长尾机制。
2. 忠实实现 vs 成本：probe rollout 和独立评审提高保真度，但增加 LLM 调用与 GPU 开销。
3. 反馈利用 vs 过拟合：目标条件化能贴合当前模型弱点，但也可能把环境收窄到当前模型的失败分布，损害多样性和长期迁移。
4. 独立评审 vs 同源偏差：评审 agent 仍是 LLM，可能与 builder 共享盲点，独立性是相对的。
六、与基线的机制差异
Codex-Vanilla 缺少结构化行为地图和跨轮上下文；Fixed-Env 只做一次环境生成；AWM/EnvScaler 扩大静态环境池但不根据目标模型反馈修正。EnvOpt 的闭环把“数据质量”从一次性生成问题变成可迭代的控制问题。

Q4: 论文做了哪些实验？

一、评测对象与划分
基准 | 公共/私有划分 | 用途
τ²-Bench | 1:1 public/private | 公共 split 指导环境演化，私有 split 仅最终评测
BFCL-v4（multiturn） | 1:1 public/private | 同上
AppWorld | train split 作公共评测，test-normal 作私有评测 | 同上
所有 benchmark 分数取 3 次评测平均。
二、目标模型与训练
目标模型为 Qwen3-4B-Instruct-2507、Qwen3-8B、Qwen3-30B-A3B-Instruct；仅 Qwen3-8B 开启 reasoning。训练算法为 GRPO。报告完整演化过程后的最终 checkpoint 在 held-out private split 上的成绩。
三、数据智能体与预算
DataAgent 基于 Codex，可访问 GPT-5.5 API，演化期间使用 4 张 A100。EnvOpt 的环境-任务预算为 960 个任务。基线在各自公开环境/任务中采样 3K 任务训练，约为 EnvOpt 的 3 倍，且数据在整个训练过程中固定。
四、基线
1. Codex-Vanilla：让 Codex 作为自主数据智能体，不加 EnvOpt 的结构化闭环。
2. Fixed-Env：用 Codex 一次性生成固定环境集，再做 online RL，不迭代修正。
3. AWM（3K）：静态环境缩放方法，采样 3K 任务。
4. EnvScaler（3K）：静态环境缩放方法，采样 3K 任务。
五、度量
1. 下游性能：三个 benchmark 的最终分数及平均。
2. 行为分析质量：任务模式覆盖率、失败机制覆盖率、分析长度；在 1,860 条跨 benchmark 轨迹上比较。
3. 跨轮稳定性：dev/test 曲线是否持续保持增益，是否出现回退。
4. 消融：TBM、IEC、TCR 组合的贡献；结论段称消融支持三者结合，但片段未给出完整消融表。
六、比较设计的强点与缺口
强点：公共/私有 split 分离、3 次评测平均、用 960 任务对比 3K 静态数据、固定训练评测服务以隔离数据面。缺口：演化轮数、每轮任务数、总 token/GPU 成本、置信区间、完整消融、人工评审协议在片段中缺失；片段还出现 GPT-5.5 与 GPT-6 Astra 的配置差异/措辞歧义，需回原文核对数据智能体是否同等强弱。

Q5: 发现了什么实验现象？

一、主结果：EnvOpt 在三个规模上平均分最高
Results 片段称 EnvOpt 在三个模型规模上都取得最高平均测试性能：4B 为 38.30%，8B 为 36.03%，30B 为 38.54%。4B 超过 Codex-Vanilla 17.96 pp（另一片段给 16.20 pp，可能对应不同基线或平均口径）；8B 与 30B 分别以 3.83 pp、3.85 pp 超过 Codex-Vanilla。EnvOpt 仅在 30B AppWorld 上落后 Fixed-Env。
二、可重建的 Qwen3-8B 行
以下数值来自 Results 片段，未训练基线为按增量反推，需以原表为准：
方法 | τ²-Bench | BFCL-v4 | AppWorld | 平均
未训练（反推） | 28.54 | 39.50 | 17.86 | 28.63
Codex-Vanilla | 31.41 (+2.87) | 42.58 (+3.08) | 22.62 (+4.76) | 32.20 (+3.57)
AWM (3K) | 28.78 (+0.24) | 45.00 (+5.50) | 10.12 (−7.74) | 27.97 (−0.67)
EnvScaler (3K) | 26.38 (−2.16) | 40.42 (+0.92) | 17.66 (−0.20) | 28.15 (−0.48)
EnvOpt | 37.41 (+8.87) | 46.67 (+7.17) | 24.01 (+6.15) | 36.03 (+7.40)
三、静态环境缩放失效
AWM 和 EnvScaler 即使使用约 3 倍任务预算，平均分仍略低于未训练模型（−0.67、−0.48）。这不是“数据越多越好”，而是环境分布与目标模型不匹配时会伤害学习。AWM 在 BFCL 上 +5.50，却在 AppWorld 上 −7.74，显示强烈的 benchmark/领域间张力；EnvScaler 的 BFCL +0.92、AppWorld −0.20 则接近无效。
四、朴素数据智能体不稳定
Codex-Vanilla 在 8B 上平均 +3.57 pp，但片段另一处称其 8B 平均增益 3.17 pp，约为 EnvOpt 的一半；口径可能不同。更关键的是，4B 上 Codex-Vanilla 在两个 benchmark 上跌到未训练模型以下，说明没有结构化行为理解和反馈修正的自主数据智能体会产生误导性数据。
五、行为分析质量
在 1,860 条轨迹上，TBM 报告平均任务模式覆盖 78.1%、失败机制覆盖 58.8%。相比同轨迹的 Codex-Vanilla，平均提升 18.4 pp 任务覆盖和 23.2 pp 失败覆盖；BFCL-v4 上提升最大，分别为 26.6 pp 和 31.9 pp。TBM 分析还比 vanilla 短 12%–29%，且是在使用较弱 GPT-5.5 的条件下取得（若基线使用 GPT-6 Astra，则这是保守设置）。Figure 10 的定性例子显示 vanilla 会遗漏恢复机制或错误刻画失败原因。
六、反馈利用与稳定性
Discussion 称 vanilla 常无法把训练和评测反馈转成可学习任务设计；EnvOpt 能跨迭代维持学习信号，dev 曲线通常保持增益。但片段在关键处截断，缺少完整曲线和逐轮数值，无法判断闭环是否长期收敛、是否振荡。
七、消融
结论称分析与消融支持“行为理解、忠实环境实现、自适应反馈”三者结合；但片段没有给出 TBM/IEC/TCR 各自移除后的具体分数、方差和交互效应，需回原文表格核对。
八、值得注意的反直觉与替代解释
1. 4B 的 38.30% 高于 8B 的 36.03%，规模不单调；可能与 8B 开启 reasoning、基线强度、数据智能体与目标模型的能力差有关，片段不足以定论。
2. 失败机制覆盖仅 58.8%，说明即使 TBM 也有明显盲区；“覆盖率提升”不等于“理解完备”。
3. 分析更短但覆盖更高，可能是更强的结构化压缩，也可能是覆盖度指标偏好关键词而非深度；需要人工评审。
4. 30B AppWorld 上 Fixed-Env 更好，说明在强模型/特定环境上，固定环境池仍有竞争力；也可能是方差或 AppWorld 分布特性。
5. 公开 split 指导演化存在 benchmark-specific overfit 风险；私有 split 缓解但不能完全排除。

Q6: 有什么可以进一步探索的点？

一、长期闭环稳定性与 scaling law
需要研究多轮、更多迭代下环境质量、任务难度、多样性和验证器准确率如何共同演化；建立“每轮数据预算—模型增益”的 scaling 曲线，检测闭环是否振荡、退化或收敛到狭窄分布。
二、更可靠的行为归因
把 10% 随机抽查升级为主动的、不确定性驱动的评审：优先检查低置信、罕见失败、跨任务冲突的机制记录；引入因果追踪、过程级 credit assignment 和多评审者一致性，降低 LLM 评审同源偏差。
三、环境保真度与验证器可靠性
研究 verifier synthesis 的对抗评审、metamorphic testing、形式化约束和奖励黑客检测；把“环境是否忠实实现训练意图”做成可自动度量、可审计的指标，而不是只靠独立 review agent。
四、降低对强数据智能体的依赖
EnvOpt 目前依赖 Codex/GPT-5.5 与 4×A100。可探索小模型数据智能体、蒸馏、工具化搜索、多智能体辩论和成本感知规划，检验方法在弱数据智能体下是否仍有收益。
五、目标条件化的课程与数据选择
在“贴合当前模型弱点”与“保持多样性和长期迁移”之间做权衡；可用 bandit、active learning、难度估计和覆盖度约束选择任务，避免把环境收窄成当前失败模式的过拟合课程。
六、跨领域与跨模态扩展
把闭环迁移到多智能体、具身、Web/软件工程、科学工作流和多模态工具使用；这些场景的状态、验证器和长程依赖更复杂，可能需要分层环境模型和记忆机制。
七、评价科学
增加人工评审、统计功效分析、置信区间、compute-matched 基线、污染检测和跨 benchmark 迁移测试；尤其要区分“环境质量提升”与“公开 split 过拟合”。
八、安全、治理与部署
研究沙箱权限、数据来源追踪、环境泄漏、恶意任务注入和审计日志；在真实部署前建立环境/验证器的安全边界。
九、理论与工程
理论上刻画闭环改进的条件、误差传播上界和反馈延迟的影响；工程上做异步分布式演化、增量构建、缓存和成本优化，使 RSI 可持续。
十、与 harness/model 表面的联合优化
本文固定 harness 与训练算法，只优化数据面。后续可研究数据、harness、模型三表面的联合闭环，观察是否存在协同或冲突。

Q7: 总结一下论文的主要内容

一、论文定位
这篇论文属于数据中心递归自我改进（RSI）与工具智能体后训练的交汇点。它不提出新的 RL 算法，也不主要提出新的 benchmark，而是把“训练环境/数据如何构造”本身作为优化对象：让一个数据智能体在每轮目标模型更新后，重新分析行为、构建可执行环境、吸收训练与评测反馈，形成闭环。
二、问题诊断
作者指出，工具智能体的训练数据是可执行实例，包含状态、工具行为、任务和结果验证。因此数据构造必须保持“观察到的行为→训练意图→可执行实现→实际学习结果”的紧密链路。即便强数据智能体也常断裂：行为分析不完整或偏置，环境实现不忠实，跨轮反馈利用低效。现有环境合成工作证明环境可以自动生成和扩展，但多是一次性、静态、与目标模型脱钩；RSIBench-Data 则显示数据智能体存在 discovery–reliability gap。论文由此提出：当目标模型变化时，上一轮反馈能否可靠指导下一轮数据构造。
三、方法主线
EnvOpt 由三个组件构成。TBM 把原始轨迹抽取为源 grounded 的机制记录，记录环境机制、任务要求、失败/恢复及适用条件；通过有界分层合并保留不同 actor、scope、dependency 和 recovery branch；再用 10% 记录抽查做精炼，形成既可追踪又紧凑的行为地图。IEC 按规划—实现—独立评审生成环境-任务-验证器三元组，并让当前目标模型做 probe rollout，以目标条件校验实现是否忠实、任务是否可执行、验证器是否测到目标能力。TCR 把训练目标、实际 RL 经验和评测反馈组织成“期望—观察”对比，分析预期能力、RL 动态和相关表现之间的差异，把差异写回下一轮研究上下文。三者由固定的训练与评测服务串联，目标模型更新后返回反馈，形成闭环。
四、实验主线
论文在 τ²-Bench、BFCL-v4（multiturn）和 AppWorld 上评测，采用 public/private 划分：公共 split 指导环境演化，私有 split 仅最终评测，分数取 3 次平均。目标模型为 Qwen3-4B-Instruct-2507、Qwen3-8B（仅此规模开 reasoning）和 Qwen3-30B-A3B-Instruct，用 GRPO 训练。数据智能体基于 Codex 与 GPT-5.5 API，演化使用 4×A100；EnvOpt 预算 960 任务。基线包括 Codex-Vanilla、Fixed-Env、AWM（3K）和 EnvScaler（3K），静态基线任务数约为 EnvOpt 的 3 倍且固定。
五、关键发现
1. EnvOpt 在三个模型规模上平均分最高：4B 38.30%、8B 36.03%、30B 38.54%；4B 比 Codex-Vanilla 高 17.96 pp（另一片段为 16.20 pp，口径需核对），8B/30B 分别高 3.83/3.85 pp；仅在 30B AppWorld 上落后 Fixed-Env。
2. 静态环境缩放失效：AWM/EnvScaler 用 3 倍任务预算，平均分仍略低于未训练模型；AWM 在 BFCL +5.50 但 AppWorld −7.74，说明环境分布不匹配会伤害学习。
3. 朴素数据智能体不稳定：Codex-Vanilla 在 4B 的两个 benchmark 上跌到未训练以下；8B 平均增益片段有 3.17/3.57 两个口径，均明显低于 EnvOpt 的 7.40。
4. TBM 在 1,860 条轨迹上任务覆盖 78.1%、失败覆盖 58.8%，比 vanilla 平均高 18.4/23.2 pp，BFCL 上高 26.6/31.9 pp；分析还短 12%–29%，且使用较弱 GPT-5.5。
5. 消融与讨论支持三组件结合，但完整消融表、逐轮曲线和方差在片段中缺失；失败覆盖仅 58.8% 说明行为理解仍有盲区。
六、边界与批判
论文的外部效度受限于三个工具使用 benchmark 和 Qwen3 系列；数据智能体依赖强 Codex/GPT-5.5 与多卡算力；10% 抽查、LLM 独立评审和覆盖度指标都缺少人工效度验证；公开 split 指导演化仍有 benchmark-specific overfit 风险；长期多轮 RSI 的稳定性、成本和安全性未充分展开。片段中 GPT-5.5 与 GPT-6 Astra 的配置描述存在歧义，4B>8B 的非单调现象也需原文解释。
七、结论
EnvOpt 的核心贡献是把环境生成从孤立尝试变成以可追踪训练目标为组织的闭环数据改进过程，并用多 benchmark、多模型规模和静态基线对比证明“数据更对”比“数据更多”更重要。对做 agent 数据飞轮、环境合成和 RL 后训练的研究者，这是一篇系统性较强的参考工作；但其闭环的长期可靠性、评审独立性和跨领域迁移仍需后续验证。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与 agent 方向直接重合：工具智能体后训练、可执行环境、闭环数据飞轮，是当前 agent 数据工程的核心问题。

## 基本信息

- 作者：Zisu Huang, Zicong Zhang, Jingwen Xu, Rui Wang, Yifan Yang, Muzhao Tian, Xuemei Gao, Qi Dai, Bei Liu, Kai Qiu, Dongdong Chen, Xiaoqing Zheng, Chong Luo
- 机构：Microsoft Research Asia；苏州大学（基于作者名单推断；论文元数据 institution 为空，PDF 片段未展示 affiliation，需以原文为准）
- 来源：arxiv
- 主题/分类：cs.AI
- 日期：2026-11-30
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2611.41901v2`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了 PDF 语义检索命中的 Introduction、Method、Results、Discussion、Conclusion 片段，并与 heuristic_draft 交叉校正；完整表格、消融和附录未提供，部分数值与配置存在片段间口径差异，已在相应字段标注需回原文核对。
