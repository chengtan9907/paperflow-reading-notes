---
user_id: "cheng tan"
paper_id: 24629
arxiv_id: "2612.12385v1"
title: "LoopDistill: Student-Aware Knowledge Distillation for Looped Language Models"
publish_date: "2026-12-08"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.12385v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.12385v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-14T00:23:29"
---
# LoopDistill: Student-Aware Knowledge Distillation for Looped Language Models

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：looped language models · knowledge distillation · student-aware distillation · recurrent depth

## 一句话总结

LoopDistill 针对循环语言模型（LoopLM）不同递归深度读出会产生不同推理轨迹的特点，用学生自身在各深度生成的轨迹经教师改写与验证构造深度特定监督目标，并在多循环监督下用最终循环锚定的梯度对齐抑制目标间干扰，在四个数学基准与一个代码基准上取得最高平均分。

## 摘要

> Looped language models (LoopLMs) increase effective depth by repeatedly applying shared Transformer blocks, offering a parameter-efficient approach to reasoning. While knowledge distillation provides a promising way for further enhancing their reasoning capabilities, conventional distillation does not explicitly account for their recurrent computation. In particular, readouts at different recurrent depths can generate reasoning trajectories with different lengths and structures. A single teacher trajectory may therefore provide uneven supervision across loops, while training only the final readout leaves intermediate loops without direct reasoning supervision. We introduce LoopDistill, a student-aware distillation framework that leverages trajectories generated at selected recurrent depths to construct depth-specific supervision targets. Each selected loop is supervised with a target adapted to its own reasoning behavior, while final-loop-anchored gradient alignment mitigates interference among depth-specific learning objectives. We evaluate LoopDistill on four mathematical reasoning benchmarks (AIME24, AIME25, AIME26, and OlympiadBench) and one code generation benchmark (LiveCodeBench v5), using Ouro-2.6B-Base as the student and Qwen3-30B-A3B or gpt-oss-20B as the teacher. Across the five benchmarks, LoopDistill achieves the highest average score with both teachers, outperforming the strongest baseline by 12.7 and 3.5 percentage points with Qwen3-30B-A3B and gpt-oss-20B, respectively.

Q1: 这篇论文试图解决什么问题？

1. 问题定位：论文要解决的不是「再做一次 LLM 推理蒸馏」，而是「当学生是 LoopLM 时，蒸馏目标应该落在哪个计算深度、以什么轨迹为目标」。LoopLM 的同一 token 位置会在 r 个循环后产生多个可读出的分布，不同深度的隐藏状态可能对应不同长度、不同结构的推理轨迹。常规 KD 默认学生只有一个输出流，把教师的一条 CoT 轨迹当作统一目标，于是出现两类错配：其一是深度错配，教师轨迹未必适合早期循环的粗糙表示；其二是监督错配，只训练最终读出会让中间循环没有直接推理监督，而用同一目标监督所有循环又可能让共享参数上的梯度互相干扰。
2. 第二个难点是学生-教师分布错配。教师轨迹来自教师分布，训练时学生被要求续写教师前缀，推理时却要续写自己生成的前缀；在循环模型中，这种错配还会沿递归深度累积。论文因此强调「学生感知」：目标应从学生自己的多深度轨迹出发，而不是只拿教师独立采样的轨迹。
3. 技术难点可以拆成四层：(a) 深度选择，哪些循环值得监督，监督太多会冲突，太少又浪费中间计算；(b) 目标构造，中间循环的轨迹可能不完整或错误，教师改写后需要验证，否则会引入噪声监督；(c) 优化冲突，LoopLM 共享 Transformer 块，不同深度的损失直接竞争同一组参数，需要约束更新方向；(d) 评价设计，数学和代码可以用最终答案验证，但开放式推理的中间轨迹质量更难评估。
4. 论文的隐含假设是：中间循环的读出具有可读、可评估的推理行为；教师有能力把学生中间轨迹改写成可验证的正确目标；验证器能够筛掉错误改写；最终循环是可靠的优化锚点。若这些假设不成立，深度特定监督可能退化为昂贵的噪声蒸馏。
5. 问题边界：现有证据只覆盖 2.6B 学生、两个非循环教师、数学与代码基准；不能直接推断到更大模型、其他循环架构、开放式生成、agent 任务或科学推理。常规 KD 在片段中出现「低于未适配学生」的负迁移，说明该问题不是简单增加教师数据就能解决，也让「如何监督递归深度」成为独立的方法问题。

Q2: 有哪些相关研究？

1. LoopLM 与递归深度：论文把 LoopLM 放在 latent computation 路线中，相关代表包括 Geiping 等（2026）、Saunshi 等（2025）、Zhu 等（2025）、Marchenko 等（2026）、Yao 等（2026）、Park 等（2026）、Yang 等（2026b）。这类模型反复应用共享 Transformer 块来更新隐藏表示，增加有效深度而不成比例增加参数；Zhu 等（2025）的 Ouro-2.6B-Base 是本文学生。论文的出发点是：递归深度提供了新的推理扩展轴，但也让蒸馏目标必须面对多个读出。
2. LLM 推理蒸馏：Kim & Rush（2016）奠定知识蒸馏框架，Magister 等（2023）与 Shridhar 等（2023）把教师生成的逐步 CoT 轨迹用于监督小模型。问题在于教师轨迹来自教师分布，训练时学生续写教师前缀，推理时续写自己的前缀，存在分布错配。Agarwal 等（2024a）与 Ko 等（2024）因此把学生生成序列纳入蒸馏，试图让学生在自己的状态分布上学习。LoopDistill 继承这一「学生感知」思路，但把学生状态从单一时序扩展到多个递归深度。
3. 先进蒸馏基线：RSR（Yang 等，2026c）用 Rank-Surprisal Ratio 选择教师生成的推理轨迹，衡量其信息量以及与学生之间的对齐程度；TRD（Jiang 等，2026）让教师精炼学生 rollout，再沿精炼后的轨迹做 token-level 蒸馏。二者都与 LoopDistill 接近，但 RSR 仍是在选一条教师轨迹，TRD 仍是在构造一个精炼目标，均未显式为多个递归深度分别构造监督。
4. 与逐层蒸馏的区别：常规 layer-wise distillation 可以把不同层视为相对独立的表示层级；LoopLM 的深度是时间递归，参数共享，不同深度的目标直接作用于同一组权重。因此本文把「多深度目标如何优化」提升为核心设计问题，而不是附带的工程细节。
5. 研究空白：已有工作要么研究 LoopLM 的架构与推理能力，要么研究一般 LLM 的推理蒸馏，缺少「面向 recurrent readout 的深度特定监督 + 多目标优化」这一交叉点。LoopDistill 的定位就在这里。需要指出，heuristic_draft 把 RSR 的描述放进了 key_results，属于字段错位；RSR 与 TRD 是相关工作/基线，不是本文实验结果。

Q3: 论文如何解决这个问题？

1. 形式化基础：设 hℓ^(r) 为位置 ℓ 经过 r 个循环后的隐藏状态，读出分布为 pθ^(r)(·|z1:ℓ)=softmax(lmhead(hℓ^(r)))。因此每个递归深度都可以计算 next-token 损失，而不是只能从最终循环读出。这为「深度特定监督」提供了接口。
2. 深度特定轨迹适配（depth-specific trajectory adaptation）：对每个训练问题，先在选定的递归深度上生成学生自己的轨迹；再用教师对学生轨迹进行改写，并通过验证流程筛选可接受的改写；被接受的改写 ỹ^(r) 作为对应循环的监督目标。对应损失可写为 L_r(θ)=-E[1/|ỹ^(r)| Σ log pθ^(r)(ỹ_t^(r)|x,ỹ_<t^(r))]。关键设计是：目标不是教师独立采样的一条 CoT，而是从学生该深度的推理行为出发、由教师纠正后的目标，因此保留了该深度的轨迹长度和结构特征。
3. 多循环监督（multi-loop supervision）：对多个被选深度同时施加各自的 L_r，而不是只监督最终读出。这样中间循环也能获得直接推理监督。证据片段中出现「two-loop supervision」的表述，说明主实验或关键消融采用了两个受监督循环；但具体是哪两个循环、是否随训练阶段变化，给定片段没有完整展开，需要回原文核对。
4. 最终循环锚定的梯度对齐（final-loop-anchored gradient alignment）：由于所有循环共享同一组 Transformer 参数，多个 L_r 的梯度可能互相冲突。LoopDistill 用最终循环目标作为锚点，约束中间循环的更新方向，以「preserving the optimization direction of the final-loop objective」。合理推断其实现可能是梯度投影、方向约束或加权对齐；具体算子与超参数在给定片段中未给出，属于需要回原文确认的复现细节。
5. 训练流程可以概括为：训练题 → 在选定深度生成学生轨迹 → 教师改写 → 验证器接受/拒绝 → 用接受样本构造深度特定目标 → 多循环损失相加或加权 → 加最终循环锚定的梯度对齐 → 更新共享参数。该流程把「教什么」（目标构造）与「怎么监督」（多目标优化）分开处理，这是论文反复强调的「adapt both what to teach and how to supervise」。
6. 设计权衡：监督更多循环会带来更丰富的信号，但也增加梯度冲突与训练成本；教师改写能提高目标正确性，但可能抹平学生原本的推理风格；验证器能提高目标精度，但会降低接受率并引入筛选偏差。论文的方法收益依赖于这三者的平衡。

Q4: 论文做了哪些实验？

1. 模型设置：学生为 Ouro-2.6B-Base，是一个 looped language model；教师为两个非循环模型 Qwen3-30B-A3B 与 gpt-oss-20B。使用两个教师的目的，是检验 LoopDistill 在不同教师推理模式下是否都有效。
2. 训练数据：数学使用 DAPO-Math-8k-Stratified，共 8,000 题，其中 7,500 题训练、500 题验证；代码使用 KoDCode-Light-RL-10k，共 10,000 道编程题。对每个训练问题，学生在固定递归深度生成轨迹，教师改写后用验证流程筛选，接受的改写监督对应循环。
3. 评测基准：四个数学基准为 AIME24、AIME25、AIME26 与 OlympiadBench 的英文纯文本竞赛数学子集 OE_TO_maths_en_COMP；一个代码基准为 LiveCodeBench v5。指标为准确率，并报告五个基准的平均分。
4. 研究问题：(1) LoopDistill 是否提升 looped student 的数学推理与代码生成能力；(2) 学生感知的、深度特定的轨迹适配是否比直接蒸馏教师轨迹更有效。
5. 基线：至少包括未适配学生、常规知识蒸馏、RSR、TRD 以及不同的 LoopDistill 组件组合；完整基线列表与逐项数值未在给定片段中完整给出，需要查主表。片段明确提到「Comparison with advanced distillation methods」，说明 RSR/TRD 是正式对比对象。
6. 消融：论文考察不同受监督递归深度的组合，证据指向 Appendix D.2 的 Table 14；还考察学生感知改写、两循环监督、梯度对齐等组件组合。片段提到「supervising loops 3...」后截断，无法从现有证据判断最佳组合是越多越好还是存在中间最优。
7. 主要结果：LoopDistill 在两种教师下都取得五个基准的最高平均分；以 Qwen3-30B-A3B 为教师时平均 63.0%，比最强基线高 12.7 个百分点；以 gpt-oss-20B 为教师时比最强基线高 3.5 个百分点。片段还显示，常规 KD 在 gpt-oss-20B 下低于未适配学生，五项平均从 42.3% 降到 30.6%；另一片段显示常规 KD 将 AIME24 从 40.0% 降到 36.7%，但该句对应的教师归属被截断，需要回表确认。
8. 评价缺口：给定证据没有提供逐基准完整表格、代码基准的分项数值、训练成本、教师改写接受率、显著性检验或不同随机种子的方差。因此「平均最高」不能直接推出每个单项都提升。

Q5: 发现了什么实验现象？

1. 常规 KD 可能出现负迁移，这是最值得注意的现象。证据片段显示，在 gpt-oss-20B 教师下，常规 KD 在五个基准上都低于未适配学生，平均从 42.3% 降到 30.6%；另一处显示常规 KD 把 AIME24 从 40.0% 降到 36.7%。这说明教师轨迹并不是天然有益：对 LoopLM 而言，教师轨迹的分布、长度和结构与学生的递归读出可能不匹配，强行蒸馏会破坏学生原有能力。
2. 学生感知的深度特定监督在 Qwen3-30B-A3B 教师下改善了全部四个数学基准。片段中的「student-aware rewrites with two-loop supervision and gradient alignment improves performance on all four benchmarks」支持这一点。它揭示的现象是：把目标从「教师独立轨迹」改成「学生该深度轨迹的教师改写」，可以降低分布错配，让监督落在学生实际会访问的状态上。
3. 多循环监督与梯度对齐需要一起看。多循环监督提供更密集的信号，但共享参数会让不同深度的损失互相竞争；论文专门设计最终循环锚定的梯度对齐，说明作者认为「冲突」是实际存在的优化问题，而不是理论上的担忧。合理推断：若去掉对齐，中间循环的监督可能拉偏最终读出，导致平均分下降；但给定片段没有给出具体消融差值，需查表。
4. 教师依赖性明显。Qwen3-30B-A3B 下相对最强基线的提升为 12.7 个百分点，gpt-oss-20B 下只有 3.5 个百分点。合理解释包括教师推理风格与学生循环读出的兼容性不同、教师改写被验证接受的比率不同、以及不同教师在数学/代码上的能力分布不同；这些都需要原文的接受率与分项结果来确认。
5. 受监督深度的选择是敏感超参。论文专门研究不同递归深度组合，说明「监督哪些循环」不是无关紧要的细节。片段截断在「supervising loops 3...」，无法判断是早循环、晚循环还是中间循环更有效；可以确定的是，不能简单外推为「监督越多深度越好」。
6. 平均分与单项之间存在张力。论文强调五个基准的平均分最高，但平均分可能掩盖某些基准的回退；尤其是 AIME 系列题量小、单题波动大，LiveCodeBench v5 又是版本化代码基准，跨版本稳定性未知。需要看逐项表格才能判断收益是否均匀。
7. 失败模式与边界：若中间循环的轨迹太短、不可读或错误太多，教师改写和验证的接受率会下降，深度特定监督可能退化为少量样本的过拟合；若验证器只看最终答案，过程错误但答案正确的改写可能被误收；若教师改写抹平学生风格，学生感知的优势会被削弱。这些是合理推断，论文给定片段未逐一展开。

Q6: 有什么可以进一步探索的点？

1. 自适应选择受监督的递归深度。作者在结论中明确把「adaptive selection of supervised recurrent depths」列为未来工作；可以进一步研究按样本难度、循环置信度或验证反馈动态决定监督哪些深度，而不是全局固定组合。
2. 扩展到更广泛的循环架构与推理任务。作者明确提到「broader range of recurrent architectures and reasoning tasks」；可测试不同参数共享方式、不同循环次数、不同读出机制的 LoopLM，以及开放式生成、科学推理、agent 多步决策等任务。
3. 降低目标构造成本。当前流程需要多深度学生 rollout、教师改写与验证，训练成本可能较高；未来可以研究更便宜的教师改写、批量验证、拒绝采样复用，或让学生模型自己学习改写/验证。
4. 理论分析梯度对齐。需要解释为什么多深度目标会冲突、最终循环锚定在什么条件下能保持优化方向、对齐强度如何影响收敛与泛化；这部分在给定证据中主要是经验设计，理论刻画是明显空白。
5. 与强化学习/可验证奖励结合。数学和代码都有可验证答案，可以把 LoopDistill 的深度特定监督与 RLVR、拒绝采样微调或过程奖励模型结合，比较蒸馏信号与奖励信号的互补性。
6. 研究推理时循环深度与蒸馏的交互。LoopDistill 训练了多个深度，但推理时是否利用中间读出、是否做深度集成、是否根据难度自适应停止，都是可探索方向；这直接关系到 test-time compute 的收益。
7. 数据效率与接受率分析。需要报告不同教师、不同深度、不同题型的改写接受率，分析被拒绝样本是否集中在某些推理结构上，从而指导数据筛选。
8. 跨领域迁移。把方法迁移到科学推理、医疗、法律或 agent 工具调用时，验证器更难构造，可能需要过程验证、工具执行验证或人类反馈。
9. 可解释性。中间循环是否真的形成了可读的「阶段性推理」，还是只是不同噪声水平的读出，值得用探测、因果干预或轨迹可视化研究；这能解释为什么深度特定目标有效。
10. 评价与安全性。需要更多基准、更多随机种子、污染控制与失败案例分析；在开放式任务中，还要研究多深度监督是否会放大有害或错误推理。

Q7: 总结一下论文的主要内容

一、问题主线。LoopLM 通过反复应用共享 Transformer 块来增加有效深度，在不按比例增加参数的情况下提升推理能力。知识蒸馏被视为把小模型推理能力拉近大模型的重要手段，但常规蒸馏默认学生只有一个输出流：教师生成一条 CoT 轨迹，学生统一学习这条轨迹。LoopLM 不是这种结构。同一 token 位置在不同循环深度有不同读出，可能产生不同长度、不同结构的推理轨迹；一条教师轨迹很难对所有循环都合适，而只训练最终读出又会让中间循环缺少直接推理监督。论文的核心问题因此是：如何为循环学生的不同计算深度构造合适监督，并在共享参数下协调多个深度目标。
二、方法主线。LoopDistill 由三个部件组成。第一是深度特定轨迹适配：对每个训练问题，在选定的递归深度生成学生自己的轨迹，让教师改写，再用验证流程筛选可接受的改写，作为该深度的监督目标。这样目标既来自学生实际会访问的状态，又经过教师纠正，保留了该深度的推理长度与结构。第二是多循环监督：对多个被选深度同时施加各自的 next-token 损失，而不是只监督最终读出。第三是最终循环锚定的梯度对齐：由于所有循环共享同一组参数，不同深度的损失可能互相干扰；方法用最终循环目标作为锚点，约束中间循环的更新方向，以保持最终读出的优化方向。形式上，每个深度 r 的读出为 pθ^(r)(·|z1:ℓ)=softmax(lmhead(hℓ^(r)))，对应损失为 L_r(θ)=-E[1/|ỹ^(r)| Σ log pθ^(r)(ỹ_t^(r)|x,ỹ_<t^(r))]；总目标由多个深度损失与对齐项组成，具体加权与对齐算子在给定片段中未完整给出。
三、实验主线。学生为 Ouro-2.6B-Base，教师为 Qwen3-30B-A3B 与 gpt-oss-20B。数学训练数据为 DAPO-Math-8k-Stratified 的 7,500 题训练集与 500 题验证集；代码训练数据为 KoDCode-Light-RL-10k 的 10,000 题。评测包括 AIME24、AIME25、AIME26、OlympiadBench OE_TO_maths_en_COMP 与 LiveCodeBench v5，指标为准确率与五项平均。实验试图回答两个问题：LoopDistill 是否提升数学与代码表现；学生感知的深度特定适配是否优于直接蒸馏教师轨迹。
四、发现主线。LoopDistill 在两种教师下都取得最高平均分：Qwen3-30B-A3B 下平均 63.0%，比最强基线高 12.7 个百分点；gpt-oss-20B 下比最强基线高 3.5 个百分点。更值得注意的是，常规 KD 可能出现负迁移：gpt-oss-20B 下五项平均从 42.3% 降到 30.6%，低于未适配学生；另一片段显示 AIME24 从 40.0% 降到 36.7%。这说明教师轨迹并非天然有益，LoopLM 的递归读出需要专门适配。消融进一步显示，受监督循环的组合是敏感超参，学生感知改写、两循环监督与梯度对齐的组合在 Qwen3-30B-A3B 下改善全部四个数学基准；但具体最佳深度组合与各组件增量在给定证据中被截断。
五、边界与评价。论文的贡献在于把「深度特定目标」与「多目标优化」引入 LoopLM 蒸馏，并用负迁移现象说明常规 KD 的失效模式。局限也明显：只用一个 2.6B 学生、两个非循环教师、数学与代码基准；训练需要多深度 rollout、教师改写与验证，成本未充分报告；逐基准完整表格、代码分项、接受率、方差与显著性在给定片段中缺失；自适应深度选择被作者留作未来工作。整体上，这是一篇方法清晰、经验信号强、但外推边界仍需补足的工作。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与生成方向弱相关：论文研究推理轨迹的生成与蒸馏，涉及 CoT 目标构造、学生 rollout 与教师改写，可迁移到生成式推理数据构造。

## 基本信息

- 作者：Yucheng Zhang, Yuhang Zhou, Bo Peng, Yifan Wu, Zhuokai Zhao, Serena Li, Bruno Ribeiro, Lizhu Zhang, Mingyi Wang
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CL
- 日期：2026-12-08
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.12385v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 PDF 语义检索命中的 Introduction、Results 与 Conclusion 片段，并对 heuristic_draft 中 core_method 与 key_results 的字段错位（把结果/相关工作片段误作方法与结果）作了纠正；未提供的公式细节、完整表格与逐项数值仍标记为需回原文核对。
