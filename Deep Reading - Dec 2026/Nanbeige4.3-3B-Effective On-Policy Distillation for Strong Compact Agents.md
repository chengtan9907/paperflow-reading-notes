---
user_id: "cheng tan"
paper_id: 24935
arxiv_id: "2612.22025v1"
title: "Nanbeige4.3-3B: Effective On-Policy Distillation for Strong Compact Agents"
institution: "Nanbeige Lab（作者列表署名；可见元数据未提供更细的大学、公司或实验室信息）"
publish_date: "2026-12-14"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.22025v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.22025v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-19T23:01:42"
---
# Nanbeige4.3-3B: Effective On-Policy Distillation for Strong Compact Agents

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：on-policy distillation · compact language model · agentic language model · long-horizon interaction

## 一句话总结

Nanbeige4.3-3B 以同家族 33B 教师对 3B Looped Transformer 学生做跨规模 on-policy distillation，并用响应级奖励加权、错误轮次上采样和轨迹切片等数据策划手段强化长程多轮 agent 能力，在 41 个基准及 9 个 benchmark–harness 组合上超过所有 ≤4B 基线并整体领先 9B、15B 模型。

## 摘要

> Nanbeige4.3-3B 是 Nanbeige Lab 的紧凑型语言模型，非 embedding 参数为 3B，基于 Looped Transformer 架构，并以 Nanbeige4.2-3B 为初始化。其核心主张是：同规模领域专家作为 OPD 教师时，教师本身的能力上限会限制学生；因此改用同家族 33B 教师 Nanbeige4.3-33B 进行跨规模 on-policy distillation，以增强长程多轮交互能力。方法包含两个支柱。第一，数据策划：把轨迹切成训练前缀，混合 thinking 模式，针对关键决策、困难轮次和学生错误做轮次级增强，再通过 capability-aware sampling 保留高价值前缀，并过滤教师监督不可靠或提升空间不足的轮次；可见片段还给出 intra-turn 与 inter-turn repetition 的切片规则。第二，Reward-Weighted OPD：把 dense token-level 蒸馏与在 student-generated turns 上的 RL 目标结合，用响应级、batch-normalized 的奖励权重把更新集中到学生更需向教师学习的响应上。评测覆盖 41 个基准，横跨 coding、tool use、professional office work、deep search 和 complex reasoning；论文称其超过所有 ≤4B 基线并总体领先 9B、15B 模型，在 9 个 benchmark–harness 组合中均领先；非 thinking 快速模式在已评测 agentic 任务上超过同规模 thinking-enabled 模型。OPD 有独立收益，并能为后续 RL 提供更好初始化。模型权重开源于 Hugging Face。

Q1: 这篇论文试图解决什么问题？

【核心问题】论文要回答的是：在 3B 非 embedding 参数这一紧凑预算下，如何让模型同时具备复杂 reasoning 能力和可靠的长程、多轮 agentic 执行能力，而不只是优化单轮问答或短程工具调用。作者把问题放在 post-training 阶段：小型模型越来越多用于 software engineering、office workflows、deep research 等本地或端侧工作流，这些任务要求连续多轮决策、工具调用、错误恢复和长上下文状态维护；仅靠预训练或 SFT 很难把“会推理”与“会执行”统一起来。

【同规模 OPD 范式的瓶颈】论文明确指出的既有范式是：先由共享 backbone 经过预训练、mid-training、SFT 得到基础模型，再训练同一参数规模上的领域专家，最后用 on-policy distillation（OPD）把多个专家合并回统一 checkpoint。该范式能把多领域技能压缩到一个模型里，但教师本身也是小模型，其能力受参数规模限制，于是监督质量被“教师上限”封顶；学生再强也不可能通过 OPD 学到超出教师分布的能力，尤其难以覆盖复杂、长程的 agent 任务。

【跨规模 OPD 的难点】1. 师生能力差：33B 教师与 3B 学生的分布差异大，直接 token-level 蒸馏可能在学生生成的 on-policy 状态上出现监督不可靠或信号稀疏。2. 长程信用分配：多轮工具交互中，单轮 token 的监督未必对应最终任务成功，需要把响应级质量信号与 token 级监督耦合。3. 数据选择：长轨迹中大量轮次是常规操作，真正决定成败的是关键决策、困难轮次和学生错误；不加区分地蒸馏会浪费预算，还可能把教师错误或学生已掌握的内容放大。4. 失败模式：重复生成、无效工具调用、教师监督噪声等，会让 on-policy 数据质量不稳定。论文因此同时改造 OPD 目标和数据策划，而不是只扩大教师。

【隐含假设】1. 同家族教师的知识与接口习惯可跨规模迁移；论文选择 Nanbeige4.3-33B，合理推断其假设同家族分布更利于蒸馏。2. 学生生成的 on-policy 状态比固定教师轨迹更接近部署分布；这是合理推断，符合 on-policy distillation 的一般动机。3. 响应级奖励或质量信号能可靠刻画“学生还有多少可学”，并能经 batch normalization 在批次间稳定使用；其可靠性依赖 reward 设计，可见片段未给出完整 reward 来源。4. 数据过滤与上采样规则不会系统性地删掉探索性但有用的轨迹。5. 3B 非 embedding 参数已足以承载这些能力，收益主要来自后训练而非单纯参数扩张。

【边界与证据缺口】可见文本只覆盖摘要、Introduction、Results、Conclusion 片段和若干检索片段；未给出 OPD 损失公式、奖励模型细节、完整超参、训练 token 数和统计置信区间。因此“为什么有效”的机制解释只能按论文框架归纳，不能把具体因果链当成已被消融完全确认的结论。另，摘要中的表格数字存在明显错位，不能据此可靠还原各基准的具体分数。

Q2: 有哪些相关研究？

【证据说明】可见材料没有提供完整 Related Work 章节；以下按 Introduction 的引用框架、出现的前作编号与评测语境归纳，不虚构作者或方法名。

【1. 紧凑模型与 agentic 工作负载】论文把小型模型放在 software engineering、office workflows、deep research 等场景中，引用 [27,1,35] 说明小模型在 reasoning 与多步 agent 任务上的进展；其现实动机是响应式 on-device assistance，并强调多轮执行能力与核心推理能力需要同时保留。

【2. 共享 backbone、领域专家与 OPD】论文重点对照的既有范式是：同一 backbone 经 pre-training、mid-training、SFT 后，训练同参数规模的领域专家，再用 OPD 把专家合并为统一模型 [5]。这条路线擅长多技能合并，但教师能力受小参数规模限制；本文的直接差异是把同规模专家换成同家族 33B 教师，做跨规模 OPD。

【3. on-policy distillation 与 RL 后训练】论文将 OPD 定位在 SFT 与 RL 之间，强调学生生成轮次上的 on-policy 数据、dense token-level 监督以及 response-level reward weighting；OPD 产物还可接后续 online RL。可见片段未列出其与具体 KD 变体、DPO、PPO、GRPO 等 RL 算法的逐项对比，因此无法从现有证据判断它相对这些方法的具体优势边界。

【4. 数据策划与失败模式】相关线索包括轨迹前缀切片、hybrid-thinking mixing、关键轮次和学生错误上采样、教师监督可靠性过滤，以及 repetition failure 处理；这些属于后训练数据工程，而非新的预训练架构。

【5. agent harness 评测】论文关注 office workflows、web search、research report synthesis 等不同 harness，并报告 9 个 benchmark–harness 组合；相关研究背景是 agent 评测对工具接口、系统提示和 harness 高度敏感。

【与本文最直接的差异】把同规模专家换成同家族 33B 教师，做跨规模 OPD；同时改 OPD 目标和数据策划。由于 Related Work 缺失，论文对相邻方法的完整谱系、引用清单和公平比较条件仍需回原文核对。

Q3: 论文如何解决这个问题？

【总体设计】论文把 OPD 放在 SFT 与 RL 之间：以 Nanbeige4.2-3B 作为学生初始化，以同家族 33B 教师 Nanbeige4.3-33B 提供监督，在 student-generated turns 上做 on-policy 蒸馏，再把 OPD 产物交给后续 RL。核心不是单一损失，而是“跨规模教师 + Reward-Weighted OPD + 数据策划”的组合。

【1. 学生与教师】学生为 Nanbeige4.3-3B，基于 Looped Transformer 架构并初始化自 Nanbeige4.2-3B，非 embedding 参数 3B；教师为同家族 Nanbeige4.3-33B。论文明确把教师规模视为打破同规模专家能力上限的关键变量，目标是弥补教师—学生 capability gap，并强化长程交互。

【2. 数据策划 pipeline】1）轨迹切片：把长轨迹切成可训练的 prefix，而非整段轨迹直接蒸馏。2）hybrid-thinking mixing：可见片段提到 enable_thinking=False 时 chat template 在生成前预填空的 占位符；另有 cross-mode，会移除历史 reasoning_content，同时设置 enable_thinking=True，以训练学生在需要时产生 fresh reasoning。合理推断这些模式用于避免学生机械复用历史推理，并覆盖 thinking/非 thinking 两种行为。3）targeted turn enhancement：对关键决策、困难轮次和学生错误轮次做上采样，让训练分布偏向高信息量位置。4）失败与重复处理：intra-turn repetition 时，把该轮标记为 failure turn 并在重复前切片；inter-turn repetition 时，在连续重复的 assistant 轮次之后切片，并保留前一段重复。后一条可见文本被截断，完整规则需回原文核对。5）capability-aware sampling：保留高价值 prefix，并过滤教师监督不可靠或提升空间有限的轮次。

【3. Reward-Weighted OPD 目标】论文将 dense token-level 蒸馏（摘要表述为 supervised dense token-level / SFT 风格监督）与在 student-generated turns 上的 RL 目标结合；具体做法是对响应级 reward 做 batch normalization 后作为权重，把更新集中到学生更需向教师学习的较弱响应上。其目标不是对所有 token 等权，而是在 token 级分布对齐之外叠加响应级质量信号。

【4. 训练流程与 RL 接口】论文把 OPD 视为 SFT 与 RL 之间的阶段：OPD 本身带来 standalone gains，并为后续 online RL 提供更强初始化。可见片段没有给出完整损失公式、奖励来源、KL/正则项、权重系数、批次构造和训练 token 数，因此无法复核其精确优化目标。

【5. 与标准 OPD 的差别】第一，教师从同规模领域专家改为同家族大 10 倍以上的 33B 模型；第二，新增响应级 reward weighting 与 batch normalization；第三，数据侧加入 prefix slicing、hybrid thinking、关键轮次/错误轮次上采样、repetition failure 切片和教师监督可靠性过滤。

【6. 证据缺口】可见片段对 OPD baseline 的命名被截断，Table 5 可能涉及 No-OPD 或 re-OPD 对比，但不能确认；需要回原文核对具体消融设置、损失形式和 reward 来源。

Q4: 论文做了哪些实验？

【1. 主对比实验】论文在 41 个基准、五个能力域上比较 Nanbeige4.3-3B 与 7 个 open-weight baseline，覆盖紧凑模型（≤4B）和更大模型（≤15B）。五个域包括：coding、software engineering 与 terminal tasks；tool use；professional office work；deep search；complex reasoning。可见片段提到的基准包括 SWE-bench Pro、SWE-Atlas-QnA、Terminal-Bench 2.1、Terminal-Bench 4.1、JobBench、APEX-Agents v1.1、DRACO、AutomationBench、GDPval、xbench、HarveyLAB 等；完整 41 项列表在可见片段中不全。

【2. harness 鲁棒性实验】论文在 office workflows、web search、research report synthesis 等异构 agent harness 上评测，报告 9 个 benchmark–harness 组合，并称 Nanbeige4.3-3B 在这 9 个组合中均领先对比模型。这部分的重点是检验 agent 能力是否会随 harness 改变而失效。

【3. 非 thinking 模式实验】针对延迟敏感和本地部署场景，论文在受限 token 预算下测试关闭显式 reasoning 的 non-thinking 模式，并与开启 thinking 的同规模或更大模型比较。

【4. OPD 诊断实验】Results 片段列出四类控制性诊断：post-training stage progression；不同模型版本在 OPD 前后的对比；数据与目标层面的消融；训练动力学。每个模型版本在六个 agentic benchmarks 上做 before/after OPD 评测，覆盖不同初始能力。可见片段提到 xbench、Terminal-Bench、SWE-Atlas、GDPval、HarveyLAB 等名称，但完整六项集合未完全出现。

【5. 评测协议】可见片段显示部分评测使用 1,306 条 task-specific rubrics，以 GPT-6 Luna（xhigh reasoning effort）作为 judge，并对每条 criterion 做 5-vote majority voting；还出现 max_tokens unset、Claw-Eval、Toolathlon-verified 等设置。由于上下文被截断，不能可靠确定这些细节分别对应哪个 benchmark。

【6. 结果表可读性】摘要中的表格数字与 benchmark 名称存在明显错位，无法据此可靠复原分数；Table 5 的 OPD baseline 名称也被截断。因此本报告只采用正文与结论中明确给出的“整体领先”“9/9 组合领先”等陈述，不引用不可靠的具体数值。

Q5: 发现了什么实验现象？

【1. OPD 的训练动态】论文报告在六个 agentic benchmarks 上，整体 mean 在训练早期快速上升，随后稳定在显著更高的平台，且未见 late-stage degradation。这说明在该设置下 OPD 的收益不是短暂尖峰，也没有明显后期崩塌；但可见片段未给出曲线数值、方差或显著性检验。

【2. OPD 不只提高完成率】作者把整体提升分解为任务完成度（Success rate）和成功样本的条件响应质量（Mean on success），观察到两者同时提升。合理推断这意味着 OPD 不只是让更多任务“勉强成功”，也改善了成功样本的响应质量；不过 Mean on success 的分母会随成功集合变化，仍需原文报告更多统计量来排除构成效应。

【3. OPD 的独立收益与 RL 初始化】论文称 OPD 在不同模型版本上都有 substantial standalone gains，并为后续 online RL 提供更强初始化。换言之，OPD 不是“只对 RL 前处理有用”的辅助步骤，而是本身带来能力提升；可见片段未给出 RL 之后逐项增益的数值。

【4. 主基准表现】在 41 个 benchmarks 上，Nanbeige4.3-3B 超过所有 ≤4B baseline，并总体领先更大的 9B、15B 模型；摘要还提到它在多数模型接近零分的若干挑战性任务上能够完成。这里的“leading”是 overall 结论，不等于每个单项都领先。

【5. harness 泛化】在 9 个 benchmark–harness 组合中均领先对比模型，支持 agent 能力跨 harness 迁移；但 harness 的提示模板、工具 schema、系统提示和评分细节仍需逐项核对。

【6. non-thinking 模式】相对于自身 Thinking reference 分数，Non-Thinking 模式保留可靠的端到端执行质量，同时实现快速响应。摘要称其在已评测 agentic 任务上超过同规模 thinking-enabled 模型；Conclusion 进一步限定为在 local professional work 与 deep research 上平均超过 thinking-enabled ≤4B peers。这是一个值得注意的反直觉结果：关闭显式 thinking 并未在 agentic 执行上必然变差，但其适用范围需要看逐任务表格。

【7. 与更大模型的张力】一个 3B 非 embedding 参数模型在整体上领先 9B、15B 模型，说明后训练配方和教师规模可能比单纯扩大模型更关键；但这也可能反映 baseline 的训练阶段、thinking 模式或 harness 适配差异，不能仅凭总分判断“3B 优于 15B”。

【8. 失败与负结果】可见片段没有给出失败案例、逐域消融数值、长程交互极限或教师错误如何影响最终指标。数据消融和目标消融只被列为已做实验，结果未在片段中出现；因此无法判断 reward weighting、错误轮次上采样和 repetition 切片各自贡献多少。

Q6: 有什么可以进一步探索的点？

【论文明确的下一步】1. 研究 cross-scale OPD 的数据 scaling laws：需要回答教师规模、学生规模、轨迹长度、上采样比例和过滤强度如何共同影响收益。2. 研究更强的蒸馏目标：现有 Reward-Weighted OPD 只是 dense token-level 监督与响应级奖励加权的组合，后续可探索更细粒度的信用分配和更稳定的目标函数。

【教师与迁移边界】3. 测试跨家族教师、不同 tokenizer、不同规模教师和多教师集成，判断“同家族 33B”是否是必要条件。4. 分析 teacher–student capacity gap 的最优区间：教师并非越大越好，过大可能带来监督稀疏、分布不匹配和推理成本问题。

【奖励与数据策划】5. 改进 response-level reward 的来源与校准：可探索过程奖励、可验证结果奖励、教师不确定性估计和鲁棒归一化，避免 batch normalization 放大噪声。6. 自动化关键轮次识别、学生错误检测、教师监督可靠性判断和重复失败切片；可进一步研究 curriculum：先学可迁移技能，再学长程关键决策。7. 研究数据过滤的选择偏差：被过滤的探索性轨迹是否可能在 RL 阶段更有价值。

【RL 与长程交互】8. 研究 OPD 与 online RL 的更优衔接，包括 OPD 后 RL、交替训练、多轮工具环境中的 verifier reward、长程信用分配和失败恢复策略。9. 扩展到更长上下文、更多工具、更复杂 API 和真实工作流；检验 9 个 harness 之外的迁移。

【评测与部署】10. 补充 contamination 检查、LLM judge 偏差分析、多种子方差、人类评测和成本—延迟报告；当前可见片段主要依赖 rubric judge。11. 研究 3B 非 embedding 模型在量化、端侧内存、批处理和长上下文下的实际效率；参数小不等于部署成本低。12. 研究 non-thinking 与 thinking 的自适应切换：何时值得付出推理 token，何时快速模式已足够。

Q7: 总结一下论文的主要内容

【论文定位】这篇论文是一份模型技术报告，核心命题是：在 3B 非 embedding 参数的紧凑规模上，跨规模 on-policy distillation（OPD）可以显著增强长程、多轮 agentic 能力，并在部分场景超过更大模型。作者以 Nanbeige4.2-3B 为初始化，构建 Nanbeige4.3-3B；模型基于 Looped Transformer 架构（摘要抽取文本中写作 Looped Transformer2026，按上下文理解为架构名，原文为准）。

【动机】既有后训练范式通常是：共享 backbone 经过预训练、mid-training、SFT 后，训练同参数规模的领域专家，再通过 OPD 合并为统一模型。该范式能合并多领域技能，但同规模教师的能力上限会封顶学生，难以支撑复杂、长程的 agent 任务。论文因此把教师换成同家族 33B 的 Nanbeige4.3-33B，并同时改造 OPD 目标和数据策划，试图回答两个问题：跨规模同家族教师能否解锁更大 OPD 收益，以及数据与目标如何配合完成能力迁移。

【方法主线】1）数据策划：将长轨迹切成 prefix；做 hybrid-thinking mixing，覆盖 thinking 与非 thinking 行为，并在 cross-mode 中移除历史 reasoning_content、要求模型生成新的推理；对关键决策、困难轮次和学生错误上采样；对 intra-turn 与 inter-turn repetition 做切片处理；通过 capability-aware sampling 保留高价值前缀；过滤教师监督不可靠或提升空间有限的轮次。2）Reward-Weighted OPD：把 dense token-level 蒸馏与在 student-generated turns 上的 RL 目标结合，使用响应级、batch-normalized 的奖励权重，把更新集中到学生更需向教师学习的响应上。3）流程定位：OPD 位于 SFT 与 RL 之间，既产生独立收益，也为后续 online RL 提供更强初始化。

【实验主线】主对比覆盖 41 个 benchmarks、五个能力域，并对比 7 个 open-weight baseline，跨度从 ≤4B 到 ≤15B；同时做 9 个 benchmark–harness 组合的鲁棒性评测，以及 non-thinking 快速模式评测。OPD 诊断包括 post-training stage progression、不同模型版本在 OPD 前后的六基准对比、数据与目标消融、训练动力学。部分评测使用 1,306 条 task-specific rubrics、GPT-6 Luna（xhigh reasoning effort）judge 和 5-vote majority。

【主要结果】论文称 Nanbeige4.3-3B 在 41 个基准上大幅超过所有 ≤4B baseline，并总体领先 9B、15B 模型；在 9 个 benchmark–harness 组合中均领先；在若干多数模型接近零分的挑战性任务上能够完成。OPD 在六个 agentic benchmarks 上的整体 mean 早期快速上升并稳定在更高平台，没有 late-stage degradation；Success rate 与 Mean on success 同时提升。OPD 在不同模型版本上有独立收益，并能改善后续 RL 的初始化。Non-thinking 模式相对自身 Thinking reference 保留可靠执行质量，并实现快速交互；在 local professional work 和 deep research 上平均超过同规模 thinking-enabled 模型。

【结论与边界】论文把结论落在“跨规模同家族 OPD 能在紧凑参数预算下带来强 agent 能力”，并开源模型权重。但可见材料缺少完整损失公式、奖励定义、训练 token 数、逐项消融数值、多种子方差和 contamination 分析；表格数字还有抽取错位。因此这篇报告更适合作为“跨规模 OPD 配方与系统评测框架”的参考，具体增益大小和机制归因需要回原文表格与方法核对。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与你关注的 agent 方向直接相关：论文核心是多轮工具使用、长程交互、错误恢复和 agent harness 鲁棒性，而不是一般意义上的文本生成。

## 基本信息

- 作者：Nanbeige Lab, :, Chen Yang, Chengrui Huang, Fufeng Lan, Hanhui Chen, Hao Zhou, Haojia Lin, Jianyong Xia, Jiaying Zhu, Jinlin Niu, Kai Wang, Li Wang, Muxuan Li, Qibin Jin, Qiliang Liang, Ran Le, Tao Gu, Tao Zhang, Tianyu Luo, Weizheng Gu, Yang Song, Yun Xing, Yuntao Wen, Zetian Zhang, Ziyao Xu, Zongchao Chen, Zongqiang Li
- 机构：Nanbeige Lab（作者列表署名；可见元数据未提供更细的大学、公司或实验室信息）
- 来源：arxiv
- 主题/分类：cs.CL, cs.AI
- 日期：2026-12-14
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.22025v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了 PDF 语义检索返回的 46 个 chunk 及 field_evidence_map 锚点，优先采用 Introduction、Results、Conclusion 证据，并纠正了 heuristic_draft 中把数据策划与重复切片内容误置于 research_background 的错位；对截断、表格错位和缺失公式处已标注证据缺口或合理推断。
