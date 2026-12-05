---
user_id: "cheng tan"
paper_id: 23336
arxiv_id: "2612.00577v1"
title: "Zero-Data On-Policy Self-Evolution of Large Language Models"
publish_date: "2026-11-30"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Nov 2026/2612.00577v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.00577v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Nov 2026.md"
saved_at: "2026-12-05T03:11:56"
---
# Zero-Data On-Policy Self-Evolution of Large Language Models

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：on-policy self-distillation · zero-data self-evolution · grpo · privileged information

## 一句话总结

OPSE 是一种零数据自进化方法：让模型自己充当出题者（synthesizer），围绕它作为解题者「可能忽略的策略」写出新题目，并把每条策略写成只有 teacher 能看到的 hint；再用 GRPO 训练 synthesizer，其奖励只有在 hint「保持模型多数答案不变」「提高完成回答比例」时才随 hint 诱导的教师-学生分歧放大；每轮按「学生回答早期分歧最小」挑选题目-hint 配对做 on-policy 自蒸馏，更新后的学生初始化下一轮，最终在四个竞赛数学基准、三个模型家族上取得单轮平均 1.5–3.3 分的提升。

## 摘要

> On-policy self-distillation (OPSD) pairs training problems with privileged information to supervise a model's own rollouts. The learning value of each pair depends on the current model, making effective pairs difficult to curate. We introduce On-Policy Self-Evolution (OPSE), a zero-data method in which the model acts as a synthesizer, writing problems around strategies it might overlook as a solver. It expresses each strategy in a hint that only the teacher sees. The synthesizer's GRPO reward scales with hint-induced teacher-student divergence only when the hint preserves the model's majority answer (the most frequent sampled answer) and increases its share of completed responses. Each training round distills the student on generated problem-hint pairs with the lowest divergence early in student responses. The updated student initializes the next round. Across three model families and four competition math benchmarks, one round improves average accuracy by 1.5-3.3 points, versus at most 0.7 for zero-data baselines and 0.3 for OPSD and GRPO on curated data. Qwen3-4B rises from 55.7% before training to 59.0% after one round and 62.6% after three. Code is available at https://github.com/GasolSun36/OPSE.

Q1: 这篇论文试图解决什么问题？

1. 论文瞄准的缺口（摘要明确陈述）
- OPSD 的范式是：给模型一道训练题 + 一份特权信息（例如完整解答或提示），让模型对「自己采样出来的 rollout」做蒸馏。摘要的判断是：每一对（题目, 特权信息）的学习价值取决于「当前模型」，因此有效配对极难预先筛选。
- 这直接挑战了静态数据集的隐含假设：同一道题在训练早期可能过难（几乎全错、无有效梯度），在训练后期可能过易（几乎全对、无信号）。数据价值是随模型状态漂移的函数，而不是数据集的固有属性。

2. 更深一层的自举悖论：模型不知道自己不知道什么
- OPSE 的措辞是让模型围绕「它作为解题者可能忽略的策略（strategies it might overlook as a solver）」写题。这句话隐含一个悖论：如果模型能显式列出自己不会的策略，它大概率已经掌握该策略。
- 因此需要一个「间接通道」：策略不直接写进 student 的输入，而是外化为只给 teacher 看的 hint。合理推断：这样做的目的是在「不改变 student 输入分布」的前提下改变 teacher 的分布，从而制造可控的师生差异——这是自蒸馏能提供信息的前提。

3. 三个必须同时成立的约束（本文问题定义最锋利的部位）
- 约束 A（保真 / 不改答案）：hint 不得改变模型的多数答案。否则蒸馏退化为「抄答案」：student 学到的是 hint 里夹带的答案，而不是推理路径；同时会激励 synthesizer 生成泄题式 hint（reward hacking 的经典通道）。
- 约束 B（可完成）：hint 必须提高「完成回答的比例」。这暗示训练中相当比例的 rollout 被截断或未完成，hint 的价值之一是让学生「走完流程」，否则正确率信号被未完成样本淹没。
- 约束 C（有信息量）：hint 诱导的 teacher-student 分歧必须足够大，否则蒸馏信号趋近于零（teacher 与 student 分布几乎相同，KL 项无梯度）。
- 三者构成一个很窄的可行窗口：「既不能改答案、又要有分歧、还要更可能做完」。本文的形式化贡献正是把这个窗口写成一个带约束的优化目标，而不是依赖人工直觉去判断「什么样的 hint 是好 hint」。

4. 为什么这是真问题而非工程细节
- 零数据自进化的已知失败模式包括：self-play 难度失控（题目漂移到无解或过易）、自奖励导致的 reward hacking、指令自生成造成分布漂移、无 verifier 时 GRPO 奖励塌缩。本文没有回避这些，而是把「奖励设计」当作核心机制：只有同时满足 A/B 并最大化 C 的合成样本才被 GRPO 奖励。合理推断：这是本文与「直接让模型自己出题自训」类工作的主要分野。
- 这也为「curated data 上 OPSD/GRPO 仅涨 0.3」这一反直觉结果提供解释入口：人工 curated 的题-hint 对是按「人认为的好」筛的（难度、覆盖、解法优雅度），而不是按「当前模型的分歧-保真-完成率联合窗口」筛的。

5. 隐含假设与可质疑之处（需要回原文确认）
- 假设 1：多数答案 = 正确答案。摘要只说「preserves the model's majority answer」，未说明是否有 ground-truth 校验或 self-consistency 过滤。若多数答案本身是错的，约束 A 会把错误锁死，蒸馏反而强化错解（推测）。
- 假设 2：分歧越大，信息量越大。分歧也可能来自 hint 引入的噪声或误导，二者在摘要层面无法区分。
- 假设 3：竞赛数学的能力提升可外推到其他能力维度。摘要只覆盖数学竞赛基准。
- 假设 4：「零数据」的语义边界。它应指无人工标注的训练题目/解答，但仍依赖 base model 的预训练知识、仍需要评测 benchmark、仍需要采样预算，因此并非「无任何外部信息」。
- 假设 5：策略空间可枚举。若模型真正「想不到」的策略无法被自身 prompt 出来，synthesizer 只能重排已知策略，长期自举会饱和（推测，是零数据自进化的共性风险）。

Q2: 有哪些相关研究？

说明：本次可用证据仅为 Abstract，论文的 Related Work 章节未被检索命中，以下为基于摘要术语与领域常识的定位推断，具体引用名单需回原文核对。

1. On-policy self-distillation（OPSD）——本文的直接出发点
- 摘要明确把 OPSD 作为 baseline 与问题来源：用「题目 + 特权信息」对模型自身 on-policy rollout 做监督。本文的贡献不是提出 OPSD，而是解决「OPSD 的配对如何筛选、如何生成」这一上游问题，属于对 OPSD 的数据侧改造。

2. Privileged information distillation / teacher-student 不对称
- 本文关键设计是 hint 只对 teacher 可见，student 输入不含 hint。这属于 classic「privileged information」范式（训练时可用、推理时不可用的信息）。合理推断：与该范式下的 self-distillation、hint-based distillation、rationale distillation 工作直接相关。

3. GRPO 与 RLVR（可验证奖励强化学习）
- synthesizer 用 GRPO（Group Relative Policy Optimization）训练，奖励是自定义的、非可验证的复合量（保真 + 完成率 + 分歧）。这与主流 RLVR（用答案正确性做奖励）形成对照：本文实际上在为一个「没有 verifier 的合成器」设计代理奖励。合理推断：会与 RLVR、self-reward、process reward 类工作对话。

4. 零数据 / 自进化 / self-play 训练
- 摘要中的「zero-data」把它放进 self-instruct、self-play、self-challenge、「zero external data」自进化这一谱系。这类工作的共同痛点是难度控制与信号退化；本文用「分歧 + 保真」门控来对冲，属于对该谱系失败模式的一次机制性回应。具体引用了哪些（例如 Absolute Zero 式自提出自求解、self-rewarding LM 等）无法从摘要确认。

5. 数据筛选 / 课程学习 / 样本价值估计
- 「按学生回答早期分歧最小挑选配对」是一种细粒度的样本选择策略，与 difficulty-based curriculum、influence-based data selection、uncertainty-based sampling 同族。其特殊之处在于：筛选信号是「hint 诱导的分布位移」，而不是「题目难度」或「loss 大小」，并且作用位置精确到「回答的早期 token」。

6. 数学推理基准上的后训练
- 四个竞赛数学基准 + 三个模型家族的设置，使它不可避免地与数学推理 RL/蒸馏（在 MATH、AIME、AMC、HMMT 类数据上做 RL 或 rejection sampling fine-tuning）的工作同台比较；摘要中「curated data 上的 OPSD 与 GRPO」正是这一族的代表配置。

7. 与本文最接近的差异点（推断）
- 相比「人工构造 hint / 人工构造课程」：本文把 hint 生成交给 GRPO 训练出的 synthesizer，并用 divergence 做可微式的间接筛选。
- 相比「自己出题自己解」的 self-play：本文不让 student 直接看 hint，避免信息泄漏与分布偏移。
- 相比「用正确答案做 RLVR」：本文的奖励是「不改变答案的前提下制造分歧」，因此不依赖外部标签。

Q3: 论文如何解决这个问题？

1. 总体框架：把「数据生成」本身变成一个可训练的 RL 问题
- OPSE 把同一个模型（或其副本）拆成两个角色：synthesizer（出题者）与 student/teacher（解题者，teacher 是带 hint 的同一模型）。摘要的表述是：模型作为 synthesizer，围绕它作为 solver 时可能忽略的策略写题；策略以 hint 形式表达，且只有 teacher 能看到。
- 因此每一轮产生的训练样本是一个三元组：(生成的题目, 只给 teacher 的 hint, student 的 on-policy rollout)。

2. 第一块：synthesizer 的 GRPO 奖励（本文最核心的设计）
- 基本量：hint 诱导的 teacher-student divergence（教师分布与学生分布的差异，具体度量形式摘要未给，需要回原文）。
- 奖励采用「门控 + 缩放」结构，而不是简单加权：只有当两个保真条件同时成立时，奖励才随 divergence 增大。
 - 条件 A：hint 保持模型的多数答案（majority answer，即多次采样中最频繁出现的答案）。
 - 条件 B：hint 提高「完成回答的比例」（share of completed responses）。
- 合理解读：A 是「不许泄题/不许改答案」的硬约束，B 是「让 rollout 走完」的可用性约束，二者把搜索空间压到「不改变结论但改变路径」的 hint 上；在这个子空间内再最大化 divergence，等价于寻找「信息量最大的合法提示」。
- 用 GRPO 而非 PPO，合理推断是为了避免训练 critic，用组内相对优势估计来适配「同一题目多次采样 hint」的天然分组结构（这一点需正文确认）。

3. 第二块：配对筛选——为什么选「学生回答早期分歧最小」
- 每轮从 synthesizer 产出的题目-hint 对中，挑选 divergence 在学生回答的早期位置最小的那些配对用于蒸馏。
- 这个选择方向与「选分歧最大」的直觉相反，需要解释（以下为合理推断，正文需核对）：
 - 分歧集中在早期，通常意味着 hint 一上来就把学生推离它原本的正确直觉，属于「强行扭转」而非「顺势引导」，蒸馏噪声大、易把正确答案教坏。
 - 早期分歧小、后续分歧拉开，说明学生认同 hint 给出的起点，但在中后段被引向更完整的推理路径——这正是「可学习但不冗余」的信号形态。
 - 也可能是纯工程原因：早期 token 的分歧与最终答案一致性相关性更强，便于做稳定筛选。
- 该设计同时是一个效率手段：只保留一部分配对，降低蒸馏成本。

4. 第三块：蒸馏与自进化循环
- 用筛选后的题目-hint 对，对学生做 on-policy self-distillation：学生先自己 rollout，再由带 hint 的 teacher 提供监督信号。
- 更新后的 student 初始化下一轮，形成 round-by-round 的自进化；摘要显示三轮后 Qwen3-4B 从 55.7% 升到 62.6%，说明循环不是一次性的。
- 合理推断：synthesizer 也随基座更新（否则新一轮的「可能忽略的策略」仍锚定在旧模型上），但摘要未明说，这是需要核对的关键实现细节。

5. 方法论的隐含主张
- 「数据的价值由当前模型定义」被显式写进奖励与筛选准则，等于把 curriculum 从离线设计改成在线度量。
- 「零数据」的可行性依赖一个前提：模型具备但未稳定激活的策略，可以被 hint 唤醒。若不存在这类「潜在可激活」策略，整个框架退化为无信号。这一前提是全篇最值得检验的假设。

Q4: 论文做了哪些实验？

证据说明：本次仅命中 Abstract，sections 为空，因此实验章节的具体表格、超参、采样数量、消融项名称均无法核实。以下区分「摘要明确」与「需要核对」。

1. 模型侧（摘要明确）
- 覆盖三个模型家族（three model families）。摘要只点名了 Qwen3-4B，另外两个家族成员未在证据中出现，需要回原文核对。
- 至少包含 4B 量级模型，说明方法目标不是超大模型专属，而是中小规模可复现设定。

2. 评测侧（摘要明确）
- 四个竞赛数学基准（four competition math benchmarks）。具体是哪四个（AIME / AMC / MATH-500 / HMMT / OlympiadBench 之类）摘要未列，属于明确信息缺口，不应臆测。
- 指标：average accuracy（跨基准平均准确率），以及训练中作为奖励项使用的 completion rate（完成回答比例）。

3. 对比基线（摘要明确给出量级）
- 零数据基线（zero-data baselines）：单轮最多提升 0.7 分。
- 在 curated data 上做 OPSD：最多提升 0.3 分。
- 在 curated data 上做 GRPO：最多提升 0.3 分。
- 本文 OPSE：单轮平均提升 1.5–3.3 分。
- 这组对照的设计意图很清楚：分别回答「零数据同行能到多少」与「有人工精选数据时经典方法能到多少」，从而把增益归因到「配对生成与筛选机制」而非「数据量」。

4. 纵向实验（摘要明确）
- 轮数 scaling：Qwen3-4B 55.7%（训练前）→ 59.0%（一轮）→ 62.6%（三轮）。

5. 合理推断存在但摘要未证实的实验项
- 奖励消融：分别去掉「保真约束 A」「完成率约束 B」「divergence 缩放」后的表现。
- 配对筛选消融：改为随机选、选分歧最大、按难度选等对照。
- hint 可见性消融：让 student 也看到 hint（检验是否只是信息泄漏带来的提升）。
- 轮数消融：2 轮、4 轮以上是否继续增益或崩溃。
- 采样预算分析：多数答案与 completion rate 需要多次采样，训练成本应与基线对齐后才公平。
- 与 SFT / rejection sampling fine-tuning 的对照。
- 跨家族一致性分析：三个模型家族的提升幅度是否同分布。
以上若原文缺失，则是评价设计上的实质空白；若原文包含，本次证据未能覆盖。

6. 可复现性
- 提供代码链接（github.com/GasolSun36/OPSE），属于工程可复现的正面信号；但数据合成依赖多次采样，算力门槛需在正文核对。

Q5: 发现了什么实验现象？

1. 「一轮就有明显增益」是本文最强的经验事实
- 单轮平均 +1.5～3.3 分，而零数据基线 ≤0.7、curated data 上的 OPSD/GRPO ≤0.3。三个数量级的差距（严格说是 2～11 倍）说明增益不是来自「多训了几步」，而来自「配对是否与当前模型匹配」这一维度。
- 合理推断：这也意味着在本文设定下，数据筛选机制的价值大于数据本身的质量——这是对「数据为王」直觉的一次反证。

2. 反直觉现象：curated data 上 OPSD 与 GRPO 几乎不动（≤0.3）
- 人工精选题-hint 对在 4B 级模型上收益接近噪声水平，这与「高质量数据必然有效」的常识冲突。可能解释（推测）：静态配对只在一个很窄的能力窗口内有效，而模型在一个 epoch 内就跨过了该窗口；也可能是 hint 与 student 当前策略分布不匹配，导致蒸馏目标与 on-policy 分布错位。
- 这一现象是全文论证的支点：如果 curated data 真的一直有效，OPSE 的动机就不成立。因此该结论的稳健性（是否只在特定 hint 形式、特定基准上成立）需要重点核查。

3. 轮数趋势：可累积，但边际增益下降
- 55.7 → 59.0（+3.3）→ 62.6（三轮累计 +6.9）。第一轮 +3.3，第二、三轮合计 +3.6，平均每轮约 +1.8，相对第一轮明显放缓（合理推断：存在边际递减，但摘要未给每轮分项，具体曲线需核对）。
- 未报告 4 轮及以上的走势，因此无法判断是「收敛」还是「即将崩溃」。零数据自进化最危险的失败模式是后期奖励塌缩或多样性枯竭，摘要没有正面回应。

4. 指标间的张力：accuracy vs completion rate
- completion rate 被写进奖励，说明训练中「未完成回答」是一个实质瓶颈；而 accuracy 提升可能部分来自「更多回答能走完流程」而非「推理更强」。摘要未给出 completion rate 的绝对变化，因此无法拆分这两个来源。这是评价设计上的关键缺口（合理推断，需正文核实）。
- 同理，若 hint 让回答变长，accuracy 提升可能混杂了 test-time compute 的增加。

5. divergence 的双面性
- 方法既用 divergence 做奖励（越大越好），又用 divergence 做筛选（早期越小越好）。这本身是一个值得注意的现象级设计：分歧不是单调的好东西，其「时间位置」比「大小」更重要。摘要没有给出「早期分歧 vs 后期分歧」的对照数据，这一主张目前更像设计直觉而非经验结论（推测）。

6. 负结果与失败案例的缺失
- 摘要未提及任何失败模式：如 synthesizer 生成泄题式 hint 的比例、约束 A 与 B 同时满足的样本通过率、训练中准确率是否出现过下降、不同随机种子的方差。对零数据自进化这类高方差方法，缺少这些信息会显著降低结论的可信度。

7. 跨模型家族的一致性
- 摘要只说「三个模型家族」，未报告各家族的分项增益。若增益高度集中于某一家族，方法的普适性主张会被削弱，这一点必须回原文核对。

Q6: 有什么可以进一步探索的点？

1. 轮数 scaling 的上限与崩溃点
- 目前只报告到三轮（62.6%）。需要回答：四轮、五轮、十轮会继续涨、平台化，还是出现 self-play 文献中常见的多样性塌缩与奖励 hacking？建议报告每轮的分项准确率、completion rate、回答长度、答案熵与 hint 通过率曲线。

2. 奖励设计的精细化
- 当前 divergence 是一个标量、位置无关（除了筛选阶段）的度量。可探索：token 级 / step 级分歧、语义等价下的分歧（避免把「换一种说法」当信息量）、以及把「hint 是否真的被使用」做因果归因（例如 hint 消融下的反事实增益）。
- 「早期分歧最小」目前是启发式，可替换为可学习的选择器，或用影响函数（influence function）直接估计样本对最终准确率的贡献。

3. 约束 A 的正确性前提
- 若「多数答案」本身是错解，保真约束会固化错误。可探索：用自一致性 + 跨模型投票、或轻量 verifier 校准多数答案；也可以把「多数答案」替换为「多数推理路径的关键中间结论」。

4. hint 的形态扩展
- 从「一句话策略提示」扩展到多步 hint、工具调用提示、代码片段、反例提示（negative hint）、以及「错误路径警告」。这直接影响 synthesizer 的表达能力上限。

5. 跨领域迁移
- 竞赛数学之外：代码（可用单元测试作为天然 verifier，与本文的「无 verifier 奖励」形成对照）、agent 任务（长程、稀疏奖励、完成率问题更突出）、科学推理（需要外部知识，零数据假设更脆弱）。用户若关注 agent 与 AI-for-science，这是最值得追的方向。

6. 与 verifier / RLVR 的混合
- 本文刻意绕开外部标签。一个自然问题是：在少量可验证信号存在时，把「分歧奖励」与「正确性奖励」做乘性或课程式组合，能否同时获得探索性与正确性？

7. synthesizer 与 student 的关系设计
- 当前二者同源。可探索：synthesizer 领先若干步、双模型对抗（synthesizer 被奖励去「骗过」student 但不改答案）、或维护一个显式的「策略库 / skill library」，让「可能忽略的策略」变成可枚举、可去重、可覆盖度量的对象。

8. 理论层面
- 「hint 诱导分歧」与「实际学习增益」之间的关系缺乏理论刻画。可尝试在 KL 正则化蒸馏的框架下给出「保真约束下的最优 hint」的解析形式，解释为什么「早期小分歧、后期大分歧」是最优形态。

9. 评测严谨性
- 竞赛数学基准的预训练污染风险高，零数据方法尤其需要污染检验（如题目改写、时间切分、n-gram 重叠分析）。
- 需要报告多种子方差、显著性检验，以及与基线在采样预算/算力上的对齐。

10. 「零数据」的边界再定义
- 若方法仍依赖 base model 的预训练知识，那么它更准确的定位是「零人工标注」而非「零信息」。沿着这条线可以研究：预训练知识密度与自进化收益的关系（知识越密，可激活的潜在策略越多？）。

Q7: 总结一下论文的主要内容

一、论证主线
论文的起点是一个关于数据价值的判断：在 on-policy self-distillation（OPSD）中，训练样本不是「题目 + 标准答案」，而是「题目 + 特权信息」，其监督对象是模型自己采样出来的 rollout。摘要明确指出，这样一对数据的学习价值取决于「当前模型」——同一对数据在训练早期和后期价值不同。由此推出两个后果：其一，静态 curated 数据无法持续命中有效区间；其二，有效配对必须在线生成、在线筛选。
紧接着是一个自举难题：模型要生成「自己作为解题者会忽略的策略」，但模型无法可靠地描述自己的盲区。论文的解法是把策略外化为一条只给 teacher 看的 hint：student 的输入分布不变，teacher 的分布被 hint 改变，二者之差就是可蒸馏的信号。这一步把「能力缺口」问题转化成了「分布位移」问题，是本篇最关键的范式转换。
但分布位移不能任意大：如果 hint 直接泄露答案，蒸馏就退化为答案复制，student 学到的是 hint 里的结论而不是推理过程。于是论文给出三条约束：hint 必须（A）保持模型的多数答案不变、（B）提高完成回答的比例、（C）尽量放大 teacher-student 分歧。A 与 B 是门控条件，C 是门控通过后的优化目标。这三条构成了「合法且有信息量」的特权信息的操作性定义。

二、技术主线
1) 角色拆分：同一模型既是 synthesizer（出题 + 写 hint），又是 solver（student 不带 hint，teacher 带 hint）。hint 只进 teacher 的上下文。
2) synthesizer 训练：用 GRPO。奖励不是一个平滑加权和，而是带门控的缩放——只有 hint 保留了多数答案、且提高了完成率时，奖励才随 hint 诱导的 divergence 增长。合理推断：这种「先门控、后缩放」的结构是为了硬性排除泄题式 hint，同时避免奖励在不可行区域给出错误梯度。
3) 配对筛选：每一轮只用「学生回答早期分歧最小」的题目-hint 对做蒸馏。方向与「选分歧最大」相反，合理推断其意图是排除「一上来就把学生从正确直觉上拽走」的样本，保留「认同起点、中后段被引向更完整推理」的样本——即挑选的是「可学习但不破坏既有正确性」的信号形态。
4) 循环：蒸馏后的 student 初始化下一轮，形成 round-by-round 自进化。摘要的三轮曲线说明循环确实在累积。
5) 「零数据」的确切含义：不依赖人工标注的训练题目/解答/hint，但仍依赖 base model 的预训练知识、benchmark 评测与采样预算。合理推断：synthesizer 每轮需要多次采样以获得「多数答案」与完成率统计，因此训练成本高于同规模的普通 SFT。

三、实验主线
实验设计的目标是三重归因：
- 归因到「零数据方法本身能不能work」——对照零数据基线，单轮最多 +0.7。
- 归因到「是不是只要有数据就行」——对照 curated data 上的 OPSD 与 GRPO，单轮最多 +0.3。
- 归因到「本文的生成+筛选机制」——OPSE 单轮平均 +1.5～3.3。
这个三角对照是全文最有说服力的部分：它把增益的来源从「数据量」和「训练步数」剥离，指向「配对与当前模型的匹配度」。同时，curated data 上仅 +0.3 这一反直觉结果，反过来成为方法动机的经验支撑。
纵向实验给出 Qwen3-4B 的 55.7% → 59.0%（一轮）→ 62.6%（三轮）。覆盖三个模型家族、四个竞赛数学基准，属于中等规模但跨家族的可复现设定。

四、定位与需核对处
- 定位：这是对「自进化训练的数据供给侧」的一次机制性改造，核心贡献不是新蒸馏损失，而是一个可训练的、带保真约束的数据生成器与一个分歧驱动的筛选准则。它与 self-play、self-reward、RLVR、curriculum learning 四条线交叉。
- 证据缺口（需回原文）：四个基准的具体名称；三个模型家族的具体成员（仅知 Qwen3-4B）；divergence 的具体度量（KL / JS / token-level 差异比例）；多数答案是否经 ground-truth 校验；synthesizer 是否随轮次更新；每轮采样预算；奖励通过率；多种子方差与显著性；消融细节；四轮以上的走势；回答长度与 completion rate 的绝对变化。
- 机构信息：本次提供的元数据 institution 为 null，检索文本也不含作者单位。作者列表包含 Jiawei Han、Jiaxuan You、Shaowen Wang 等，推测与 UIUC 相关，但证据不足，需回原文首页核对；因此 institution 字段留空。
- 总体判断：论证链条清晰、动机与对照设计到位，属于「机制清晰、边界待测」的工作。真正的检验点在于：增益是否只是 completion rate 与回答长度的副产物，以及在数学之外的领域是否仍然成立。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与 agent 方向的结构同源性：OPSE 本质是「自博弈式环境/任务生成 + 在线筛选」，与 agent 训练中的 self-play 环境生成、课程生成、任务难度自适应在框架层面高度一致，可作为 agent 自进化数据引擎的参考模板。

## 基本信息

- 作者：Jiashuo Sun, Xueqiang Xu, Hao Zhang, Chengsong Huang, Shaokun Zhang, Yixuan Xie, Heng Wang, Pengcheng Jiang, Tao Feng, Jiaxuan You, Jiaxin Huang, Shaowen Wang, Jiawei Han
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.AI, cs.CL, cs.LG
- 日期：2026-11-30
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.00577v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了 PDF 语义检索证据，但仅命中 Abstract 片段（sections 全为空），因此方法细节、实验设置与消融均基于摘要做合理推断，并已在对应字段逐条标注需回原文核对的缺口。
