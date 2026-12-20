---
user_id: "cheng tan"
paper_id: 25101
arxiv_id: "2612.20878v1"
title: "DIGE: Granularity-Decoupled On-Policy Distillation for Reasoning Tasks"
publish_date: "2026-12-13"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.20878v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.20878v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-19T23:07:18"
---
# DIGE: Granularity-Decoupled On-Policy Distillation for Reasoning Tasks

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：on-policy distillation · privileged information · reinforcement learning with verifiable rewards · credit assignment

## 一句话总结

论文提出 DIGE，一个面向推理任务的两阶段、粒度解耦 on-policy 后训练框架：Stage I 以 ground-truth answer 作为 privileged information，将蒸馏信号分解为 token 级模仿信号与 reasoning-step 级信息信号，并用折扣未来信息回报把后步信息信用传回前步；Stage II 移除教师，继续用 RLVR 自提升。

## 摘要

> 论文摘要的主线可以拆成五层。
> 1. 背景：On-policy distillation（OPD）通过在 student-generated rollouts 上训练来缓解 exposure bias，同时提供 dense token-level teacher supervision；但教师信号以 student prefix 为条件，仍是局部监督，对“中间决策如何影响最终答案”指导有限。
> 2. 现有方法的问题：privileged OPD 在训练中引入额外信息，但通常把异质信号混在一起，并以同一粒度优化。Figure 1 将这一矛盾概括为 granularity dilemma：token-level optimization 保留细粒度模仿，却把信息信用局部化到孤立的 answer-correlated tokens；step-level aggregation 保留语义单元，却把 token-specific imitation 稀释到 scaffolding tokens 上。
> 3. 方法：DIGE 是两阶段框架。Stage I 用 ground-truth answer 作为 privileged information，并把 privileged distillation signal 分解为 imitation signal 与 information signal：前者刻画 student 与 teacher 的分布差异，后者衡量每个 token 如何改变 teacher 对 ground-truth answer 的信念。DIGE 在 token level 优化 imitation，在 reasoning-step level 优化 information，并用 discounted future-information returns 把后步信息信用回传到前步。
> 4. Stage II：移除 teacher，继续通过 reinforcement learning with verifiable rewards（RLVR）进行 self-improvement。
> 5. 结果：在九个 benchmark 上，DIGE 在两个模型规模上都取得所有被评估 post-training baselines 中最高的平均性能；初始 4B 与 8B 模型分别提升 24.33 与 21.77 个百分点；所得 non-thinking 模型达到与 thinking-mode counterparts 相当的性能。摘要未给出逐基准分数、teacher 具体身份、训练成本与各组件消融数值，这些需要回正文核对。

Q1: 这篇论文试图解决什么问题？

1. 论文要解决的核心问题是：在 reasoning tasks 的 on-policy distillation 中，如何让 teacher supervision 既保留 token-level 的密集校正能力，又能对 reasoning steps 之间的因果贡献进行信用分配，同时在训练结束后不依赖 teacher。
2. OPD 的局部性问题：OPD 用 student-generated rollouts 训练，缓解 exposure bias；教师对每个 student prefix 给 dense token-level 监督。但该监督以 prefix 为条件，只能约束局部 next-token distribution，不能直接告诉学生“前面哪个中间决策导致最终答案正确或错误”。因此，学生得到的是一种“局部像老师”的信号，而不是“中间步骤对最终答案有多大贡献”的信号。
3. 现有 privileged OPD 的信号混淆：现有方法在训练中引入额外信息（本文具体使用 ground-truth answer），但通常把异质信号混在一起并在同一粒度优化。这样做的问题是，模仿信号和信息信号的最优粒度不同：模仿需要 token-level 的细粒度分布校正；信息需要 reasoning-step 级的语义单元来承载“这一步是否推进了最终答案”的信用。
4. Figure 1 所称的 granularity dilemma：token-level optimization 保留 fine-grained imitation，但会把 information credit 局部化到孤立的 answer-correlated tokens，忽略推理步骤作为语义整体的作用；step-level aggregation 保留 semantic units，但会把 token-specific imitation 稀释到 scaffolding tokens 上，导致学生与教师之间真正有信息量的 token 分布差异被平均掉。二者不是简单加权可以同时解决的，因为优化粒度本身不同。
5. 跨步信用分配问题：即使已经得到 step-level 信息，后步信息还必须回传到前步，才能告诉学生“早期决策如何影响后续步骤和最终答案”。DIGE 使用 discounted future-information returns 做这种跨步 credit assignment；这暗示作者认为信息信号在时间上具有延续性，后续步骤的信息量可以折现回前步。
6. 两阶段问题：Stage I 有 teacher 和 privileged answer，Stage II 移除 teacher 后用 RLVR 继续 self-improvement。作者需要回答的不是“蒸馏能否提升”，而是“蒸馏得到的推理能力能否在去掉教师后被 RLVR 巩固和继续放大”，以及这种两阶段设计是否优于直接 teacher-free GRPO 或单阶段 privileged OPD。
7. 隐含假设：ground-truth answer 是有效的 privileged information；privileged teacher 与 unprivileged teacher 的对比能够近似“token 对教师正确答信念的边际影响”；用双换行符切出的 reasoning steps 具有语义连贯性；discounted future-information return 能合理近似长期信用；异构外部 teacher 即使不与 student 共享参数，其 token-level 信号仍可对齐。
8. 边界条件：方法依赖可验证的 ground-truth answer，因此天然适用于数学、科学问答等 verifiable reasoning tasks，但不直接覆盖开放式写作、无唯一答案任务、多轮交互和工具使用任务。Stage I 依赖 teacher，Stage II 依赖可验证 reward；步骤切分采用启发式规则，遇到代码、表格或长段落推理时可能不稳定。
9. 评价设计上的关键问题：需要确认 DIGE 的提升是相对于 initial model、teacher-free GRPO 还是 representative teacher-guided OPD；需要检查是否在相同 teacher、相同 student、相同数据与相同 rollout 预算下比较；需要看九个 benchmark 的平均分是否被少数高分任务主导；还需要看 non-thinking 与 thinking-mode 的比较对象是否公平。摘要只给出总体结论，未给逐项分数，因此这些判断需要回正文核对。

Q2: 有哪些相关研究？

1. On-policy distillation 与 exposure bias：传统序列级知识蒸馏在 teacher-generated 数据上训练，容易产生 train-test distribution mismatch；OPD 改用 student-generated rollouts，让 teacher 在学生访问到的 prefix 上给监督。检索片段中出现 MiniLLM（Gu et al. 2024）与 Trust Region On-Policy Distillation（Xing et al. 2026）等参考文献，说明本文与 reverse KL、trust-region 式 on-policy 蒸馏脉络相关。DIGE 的模仿信号片段也显示其期望与 −D_KL(πθold(·|c_t)∥πT(·|c_t)) 有关，这一支与 MiniLLM 式 reverse KL 蒸馏接近（合理推断）。
2. Privileged OPD：摘要明确指出，现有 privileged OPD 方法引入额外信息，但通常 conflate heterogeneous signals 并在同一粒度优化。检索片段中出现 OPCD、EOPD、Uni-OPD、SCOPE 等名称，位置看起来像对比方法或配置；由于表格 OCR 错行，不能确认它们各自的完整定义与数值。本文与这一类方法的关键区别是：DIGE 把 privileged distillation signal 拆成 imitation 与 information，并分别放在 token level 和 reasoning-step level 优化。
3. RLVR 与策略优化：Stage II 使用 reinforcement learning with verifiable rewards；检索片段显示训练使用 token-averaged DAPO objective，并带 asymmetric clipping（Schulman et al. 2017; Yu et al. 2025）。相关脉络包括 PPO、GRPO、DAPO 等 LLM 后训练策略优化方法，以及 teacher-free GRPO 基线。DIGE 把 Stage I 的蒸馏信号与 Stage II 的 RLVR 串成两阶段，而不是只用单一 RL 目标。
4. Credit assignment 与 process supervision：本文关心“后步信息如何回传前步”，与 step-level reward、process reward model、discounted return、within-step credit assignment 等研究相邻。检索片段提到 DIGE 对 within-step credit assignment rule 的选择具有稳健性，但具体比较了哪些规则在片段中不可见。
5. 粒度问题：token-level 蒸馏保留密集监督，sequence-level 或 step-level 聚合保留语义单元；本文把这一常见张力明确化为“granularity dilemma”。与一般 multi-granularity distillation 不同，DIGE 不是把同一信号在多个粒度上平均，而是把不同性质的信号（imitation 与 information）分配给不同粒度。
6. 两阶段后训练：常见范式是 SFT/蒸馏后接 RL，或直接 RLVR。DIGE 的 Stage I 不是普通 SFT，而是 privileged on-policy distillation；Stage II 则去掉 teacher 继续 RLVR。其研究问题是蒸馏信号能否为后续 RL 提供更好的起点，以及去掉教师后收益是否保持。
7. 证据边界：检索片段还包含一段关于 “mathematical facts, established definitions, ordinary scientific knowledge…” 的文字，看起来像附录中的 shortcut 判定说明，不是论文研究背景；本字段未将其当作 related work 证据。

Q3: 论文如何解决这个问题？

1. 问题设定与符号：学生策略为 πθ，教师为 πT，rollout 由学生旧策略 πθold 生成；response 被切成 reasoning steps；ground-truth answer 记为 a*，实际实现似乎通过 h(a*) 模板构造 privileged 条件。检索片段明确说本文研究 “heterogeneous external-teacher setting without parameter sharing”，即教师是外部异构模型，不与学生共享参数。
2. 步骤切分：检索片段显示，DIGE 用 double-newline separators（\n\n）把每个 student-generated response 切成 reasoning steps；第 k 步表示为 S_k = {b_k, ..., e_k}，其中 b_k 和 e_k 是该步的起止 token。这个切分是 Stage I 中 step-level 信号与跨步信用分配的基础，但它是启发式规则，不是学习得到的语义分割器。
3. 模仿信号（imitation signal）：在 token level 优化，用于捕捉 student 与 teacher 的分布差异。检索片段显示，其期望与 reverse KL divergence 相关，形式为 −D_KL(πθold(·|c_t)∥πT(·|c_t))；最大化该期望等价于最小化学生旧策略与教师之间的 reverse KL（合理推断）。因此，这一项保留 dense token-level supervision，负责细粒度分布校正。
4. 信息信号（information signal）：定义为 privileged-versus-unprivileged teacher contrast，衡量每个 token 如何改变教师对 ground-truth answer 的信念。摘要把它放在 reasoning-step level 优化。检索片段还显示，在 ideal answer conditioning 下，raw information statistic 可解释为 token-induced change；但实际实现使用的是 h(a*) 模板构造的 privileged proxy，而不是精确访问理想条件分布。
5. 从 token 到 step 的聚合：信息信号先在 token 级定义，再在 reasoning step 内聚合成 step-level 信号；具体聚合算子（sum、mean、max 或其他）在检索片段中不可见。DIGE 的关键设计是：模仿信号不被 step-level 平均稀释，信息信号不被孤立 token 局部化。
6. 跨步信用分配：DIGE 使用 discounted future-information returns，把后步的信息信号折现回前步。按论文描述，可概念化为 G_k = Σ_{j≥k} γ^{j-k} r_j^{info} 这类折扣回报形式（合理推断，具体公式需回正文确认）。这样，早期 reasoning step 不仅获得自身信息信号，还获得后续步骤信息信号的折现和。
7. 优化目标：检索片段显示，学生使用 token-averaged DAPO objective，并带 asymmetric clipping。DIGE 将 token-level imitation 与 step-level information 在其各自粒度上组合进该策略优化框架；但检索片段没有显示两项信号的具体权重、advantage 归一化方式、step-level 信号如何广播到 token 的细节。不能据此复述完整损失函数。
8. Stage I 与 Stage II 的分工：Stage I 同时使用 teacher、student rollouts、ground-truth answer 和 privileged contrast，完成“模仿 + 信息 + 跨步信用”的蒸馏；Stage II 移除 teacher，继续用 verifiable rewards 做 RLVR self-improvement。摘要中的 “removes the teacher” 指的是 Stage II 不再需要教师模型，不是 Stage I 也不需要。
9. 设计理由：token-level imitation 保留教师对每个 token 的细粒度约束；step-level information 让语义单元承载“是否推进正确答案”的信用；discounted future-information returns 解决后步信息如何影响前步决策；两阶段设计则希望把蒸馏获得的能力在无教师条件下继续巩固。
10. 未解决的问题与实现前提：信息信号仍是 privileged proxy，不是精确的理想条件分布；h(a*) 模板可能引入格式或答案提示效应；双换行切分对步骤边界敏感；discounted return 仍是局部近似，不等于全局因果信用；异构教师与学生之间的 tokenizer/词表对齐、教师质量与答案噪声都可能影响 token-level 信号。

Q4: 论文做了哪些实验？

1. 主实验规模：摘要称在九个 benchmark 上评估，覆盖 4B 与 8B 两个模型规模；比较对象包括初始模型、teacher-free GRPO，以及 representative teacher-guided online distillation 方法。检索片段还显示 OPD 与 DIGE 在相同 teacher、相同 student 下做受控比较。
2. 基线方法：检索片段中出现 OPCD、EOPD、Uni-OPD、SCOPE 等名称，位置看起来像对比方法或配置；但片段中伴随的 64/8/220、64/8/200 等数字被 OCR 错行打乱，无法确认其含义，不能据此复述具体实验配置。
3. 粒度消融：检索片段明确提到 Table 3 比较不同 granularity configurations；结果显示 imitation signal 在某一粒度下更好，但片段在 “the imitation signal is better…” 后被截断。结合摘要可合理推断：最佳配置是 token-level imitation 加 step-level information，而将两者放在同一粒度会次优；但完整排序需回 Table 3 核对。
4. 信用分配消融：检索片段提到 DIGE 对 within-step credit assignment rule 的选择具有稳健性；具体比较了哪些规则、是否比较无折扣与有折扣 future-information returns，片段未显示。
5. 初始能力实验：检索片段提示 DIGE 的表现依赖 student model 的初始 capability；更强的 first-stage model 为后续阶段提供更好的 starting point。片段还说作者将 DIGE 与 teacher-free GRPO 以及 representative teacher-guided online distillation 方法比较。
6. Stage II 与 thinking/non-thinking：摘要报告 Stage II 移除 teacher 后继续 RLVR；所得 non-thinking 模型达到与 thinking-mode counterparts 相当的性能。具体比较的是同模型规模的 thinking 版本、基线模型的 thinking 版本，还是其他设置，摘要未说明。
7. 评测细节：检索片段中出现“graduate-level domain knowledge and reasoning”“each question is associated with four answer choices”等描述，合理推断评测中包含 GPQA 类四选一科学问答；还出现 AIME 2024 的数据集引用，可能属于九个 benchmark 之一，但无法确认完整清单。片段提到通过比较答案判断正确性。
8. 指标：主指标为九个 benchmark 的平均 performance；摘要报告相对初始 4B/8B 模型的提升为 24.33 与 21.77 percentage points，并称 DIGE 在两个模型规模上都是所有被评估 post-training baselines 中平均性能最高。未给出逐 benchmark 分数、方差、置信区间和显著性检验。
9. 训练与推理成本：摘要和检索片段未提供 teacher 调用次数、rollout 数量、Stage I/II 训练步数、token 预算或推理延迟，因此无法评估两阶段方案相对单阶段 OPD/RLVR 的 cost-effectiveness。

Q5: 发现了什么实验现象？

1. 主结果是“双规模、平均最优”：DIGE 在 4B 与 8B 上均取得所有被评估 post-training baselines 中最高的平均性能；相对初始模型分别提升 24.33 与 21.77 个百分点。这个提升幅度很大，但摘要没有给逐基准 breakdown，无法判断是普遍提升还是由少数 benchmark 拉动。
2. 粒度消融揭示了核心现象：token-level 与 step-level 不是可以任意互换的优化粒度。片段显示 imitation signal 在 token-level 更合适；结合摘要，information signal 在 step-level 更合适。将异质信号放在同一粒度会产生 Figure 1 所述的两类失真：token-level 把信息信用局部化，step-level 把模仿信号稀释。
3. 解耦后的趋势：DIGE 的完整配置（token-level imitation + step-level information + discounted future-information returns）优于单一粒度配置（合理推断，Table 3 片段被截断）。这说明“信号性质决定粒度”比“在一个粒度上混合所有信号”更有效。
4. 跨步信用分配的作用：discounted future-information returns 被用于把后步信息折现到前步；片段未给单独消融数值，但该组件是 DIGE 区别于普通 step-level 信息加权的关键。若去掉它，早期步骤只能获得局部信息信号，可能退化为“后步奖励、前步无信用”的短视优化（合理推断）。
5. 对 within-step credit assignment rule 的稳健性：检索片段称 DIGE 在该设置下对 within-step credit assignment rule 的选择具有稳健性。这意味着 step 内部如何把信息信号分配给 token 不是主要瓶颈；但这只是片段结论，具体规则与数值不可见。
6. 初始能力依赖：片段提示学生初始 capability 会影响 DIGE 效果；更强的 first-stage model 提供更好的 starting point。这说明 DIGE 不是“任何弱模型都能被拉到同一水平”的万能蒸馏器，Stage I 的起点质量会影响 Stage II 的 RLVR 上限（合理推断）。
7. 两阶段的有效性：Stage II 去掉 teacher 后继续 RLVR，最终 non-thinking 模型达到与 thinking-mode counterparts 相当的性能。摘要将这一点作为结果陈述，暗示蒸馏把部分推理能力内化到了非显式 thinking 模式；但“comparable”的具体定义（同分、同区间还是统计不显著）需要回正文确认。
8. 反直觉/张力：通常认为 token-level 监督越密越好，step-level 聚合越语义化越好；DIGE 的实验现象是二者不能在同一粒度上同时最大化。另一个张力是：信息信号本来由 token 级统计定义，却要在 step level 优化；模仿信号本来需要 token 级精度，却不能被 step 平均稀释。DIGE 的贡献正是把这种张力显式化并拆开处理。
9. 证据缺口：检索片段没有展示失败案例、负结果、跨 benchmark 的方差或 reward hacking 现象；因此不能从当前证据判断 DIGE 在弱教师、噪声答案、超长推理链或开放域任务上的退化模式。

Q6: 有什么可以进一步探索的点？

1. 更精确的 privileged signal：当前实现似乎用 h(a*) 模板构造 privileged proxy，而不是精确访问理想条件分布。可以探索更接近理想 answer-conditioned teacher 的构造、去偏的 privileged contrast，或对答案模板进行因果校准，减少答案提示与格式伪影。
2. 学习式步骤分割：DIGE 用双换行符切分 reasoning steps。可以研究可学习的语义分割、基于推理结构（子问题、计算、验证、回溯）的分割，或在 token 与 step 之间引入 sub-step/span 级粒度，避免启发式切分对代码、表格、长段落推理的脆弱性。
3. 更一般的跨步信用分配：discounted future-information returns 是折现回传的近似。可以比较反事实信用、Shapley/COOL 式贡献分解、token-to-step 的因果归因、学习式 value function 或 process reward model，检验在长推理链上是否优于简单折扣。
4. 粒度自适应：不同任务、不同推理阶段可能需要不同粒度。可以研究按 token 不确定性、步骤语义密度或教师-学生分歧动态选择 token-level 与 step-level 优化，而不是固定“imitation 在 token、information 在 step”。
5. 开放域与不可验证任务：DIGE 依赖 ground-truth answer 和 verifiable rewards。可以探索弱监督、偏好奖励、过程奖励、执行反馈或工具反馈下的粒度解耦蒸馏，把方法扩展到写作、规划、代码修复和多轮 agent 任务。
6. 教师质量与异构性：本文研究 heterogeneous external teacher without parameter sharing。可以进一步分析教师规模、教师家族、tokenizer 差异、教师错误率对信息信号的影响，并研究多教师、自教师或 teacher-free privileged signal 的构造。
7. Stage II 的 RLVR 风险：需要研究 Stage II 是否会出现 reward hacking、长度膨胀、格式投机或对 verifiable reward 的过拟合；也需要比较单阶段 RLVR、两阶段 DIGE 与“蒸馏后 SFT 再 RLVR”的 sample efficiency。
8. 成本与效率：两阶段、教师调用、token-level/step-level 双信号都会增加训练复杂度。可以研究单阶段近似、缓存教师信息、稀疏化 privileged contrast、只对关键 token 或关键步骤计算信息信号，以降低训练成本。
9. 理论与机制：需要解释为什么 token-level imitation 与 step-level information 的粒度错配会同时伤害两类信号，discounted future-information return 在什么条件下能改进信用分配，以及 privileged contrast 的信息量如何随步骤长度和答案不确定性变化。
10. 跨领域迁移：可把 DIGE 的“信号性质决定粒度”思想迁移到 agent 工具使用、科学推理、代码生成、多模态推理等场景；尤其适合“中间步骤多、最终结果可验证”的任务，但需要重新定义步骤边界与信息信号。
11. 评测扩展：当前摘要只给九个 benchmark 的平均结果；未来应报告逐任务分数、长链推理子集、分布外任务、教师消融、答案噪声鲁棒性、计算预算匹配下的比较，以及失败案例分类。

Q7: 总结一下论文的主要内容

一、研究问题
论文聚焦 reasoning tasks 的 on-policy post-training。On-policy distillation（OPD）在 student-generated rollouts 上训练，能够缓解 exposure bias，并提供 dense token-level teacher supervision；但教师信号以 student prefix 为条件，只约束局部 next-token distribution，无法直接告诉学生“前面的中间决策如何影响最终答案”。现有 privileged OPD 方法在训练中引入额外信息（本文使用 ground-truth answer），但通常把异质信号混在一起，并以同一粒度优化，导致两类失真：token-level optimization 保留细粒度模仿，却把信息信用局部化到孤立的 answer-correlated tokens；step-level aggregation 保留语义单元，却把 token-specific imitation 稀释到 scaffolding tokens 上。作者把这一矛盾称为 granularity dilemma（Figure 1）。
二、方法主线
DIGE 是两阶段框架。Stage I 使用 ground-truth answer 作为 privileged information，将 privileged distillation signal 分解为 imitation signal 与 information signal。模仿信号刻画 student 与 teacher 的分布差异，在 token level 优化；检索片段显示其期望与 reverse KL divergence 相关，形式为 −D_KL(πθold(·|c_t)∥πT(·|c_t))，最大化该期望相当于最小化 reverse KL（合理推断）。信息信号由 privileged-versus-unprivileged teacher contrast 定义，衡量每个 token 如何改变 teacher 对 ground-truth answer 的信念，在 reasoning-step level 优化。每个 response 用双换行符（\n\n）切成 steps；DIGE 进一步使用 discounted future-information returns，把后步信息信用折现回传前步。训练使用 token-averaged DAPO objective，并带 asymmetric clipping；具体信号权重、step-level 信号向 token 的广播方式和归一化细节在检索片段中不可见。Stage II 移除 teacher，继续通过 reinforcement learning with verifiable rewards（RLVR）做 self-improvement。
三、实验主线
论文在九个 benchmark、4B 与 8B 两个模型规模上评估 DIGE。比较对象包括初始模型、teacher-free GRPO 以及 representative teacher-guided online distillation 方法；检索片段显示 OPD 与 DIGE 在相同 teacher、相同 student 下做受控比较，并出现 OPCD、EOPD、Uni-OPD、SCOPE 等基线/配置名称，但因 OCR 错行无法确认其具体角色。粒度消融 Table 3 比较不同 granularity configurations；片段显示 imitation signal 在某一粒度下更好，后续结论被截断。另有实验考察 within-step credit assignment rule 的稳健性，以及 student 初始 capability 对 DIGE 的影响。摘要报告：DIGE 在两个模型规模上均取得所有被评估 post-training baselines 中最高的平均性能；初始 4B 和 8B 模型分别提升 24.33 与 21.77 个百分点；所得 non-thinking 模型达到与 thinking-mode counterparts 相当的性能。
四、结论与边界
论文的核心论点是：privileged OPD 中的模仿信号与信息信号具有不同最优粒度，不能在同粒度上混合优化；token-level imitation 与 step-level information 的解耦，加上 discounted future-information returns 的跨步信用分配，可以在 Stage I 更有效地利用 privileged answer；Stage II 的 RLVR 则用于去掉 teacher 后继续提升。该方法的边界是：依赖 ground-truth answer 和可验证 reward；依赖 teacher；步骤切分是双换行启发式；信息信号仍是 h(a*) 模板构造的 privileged proxy，而非精确理想条件分布；性能还受学生初始能力影响。摘要未提供逐基准结果、训练成本、失败案例和完整消融数值，因此当前证据支持“平均性能强”，但不足以判断各组件贡献比例、跨域鲁棒性和计算性价比。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与生成方向直接相关：论文研究 LLM reasoning 的后训练、on-policy distillation、RLVR 和 credit assignment，属于生成式模型训练方法的核心议题。

## 基本信息

- 作者：Rongchuan Mu, Zexin Wang, Qianyu Wang, Jiafeng Liang, Haoyuan Xu, Zhenyu Hu, Zhihao Zhu, Yaqi Li, Chenxing Li, Liqun Liu, Ming Liu
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CL
- 日期：2026-12-13
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.20878v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了 76 个 PDF 语义检索片段，并优先采用与摘要、方法、实验对应的片段；但片段存在 OCR 断行、表格错位和截断，部分结论只能标注为合理推断，且无法确认完整基准清单与逐项数值，检索片段中关于 “mathematical facts…” 的文字看起来是附录的 shortcut 判定说明而非研究背景，已作为非背景噪声忽略。
