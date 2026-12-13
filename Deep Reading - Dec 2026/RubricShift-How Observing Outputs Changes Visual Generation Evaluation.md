---
user_id: "cheng tan"
paper_id: 24421
arxiv_id: "2612.14003v1"
title: "RubricShift: How Observing Outputs Changes Visual Generation Evaluation"
publish_date: "2026-12-08"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.14003v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.14003v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-14T00:14:28"
---
# RubricShift: How Observing Outputs Changes Visual Generation Evaluation

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：rubric evaluation · visual generation · human study · video generation evaluation

## 一句话总结

RubricShift 用 259 个任务、860 条输出知情（output-informed）准则增补与 23,034 次准则—输出判断的配对人类研究，量化了“先看生成结果再补评分准则”这一常见做法如何改变视觉生成评测的要求，并发现 69% 的增补准则检查的是原先完全未指定的属性、80.6% 的新增失败在输出盲准则下没有对应失败、20% 任务的首选输出集合因此改变（且主要靠打破平局）。

## 摘要

> Generation instructions describe what an image or video should depict, but often leave implicit how faithfully, consistently, or plausibly that content should be rendered. Rubrics constructed from instructions and source media may therefore overlook important visual failures, even when every specified criterion is correctly evaluated. Inspecting generated outputs can reveal missing requirements, but may also introduce criteria tailored to the observed generations. We introduce RubricShift, a paired human study examining how output exposure changes evaluation requirements and whether the discovered criteria improve visual generation evaluation. Across 259 tasks spanning five image and video generation settings, annotators first construct output-blind rubrics and then add criteria after inspecting outputs from three generators, yielding 860 additions and 23,034 criterion--output judgments. We identify a substantial specification--discovery gap: 69% of additions check previously unspecified properties, and 80.6% of their detected failures are unmatched by corresponding output-blind failures. These additions change the top-scoring output set in 20% of tasks, primarily by resolving ties.

Q1: 这篇论文试图解决什么问题？

一、论文瞄准的评测失灵
1. 当前视觉生成评测的主流范式是：给一条生成指令（外加首帧、参考图、源视频等源媒体），据此构造一组评分准则（rubric），再对人、AI judge 或奖励模型按准则打分。
2. 但指令在语义上是“欠定”的：它规定应该出现什么对象、什么动作、什么场景关系，却基本不规定这些内容要以多高的保真度、多强的时间一致性、多合理的物理/因果方式被渲染出来。
3. 于是出现一种隐蔽的失效：rubric 里每一条准则都被正确评估，评测流程本身没有 bug，但评测整体仍然漏掉了大量真实且重要的视觉失败。作者把这一缺口命名为 specification–discovery gap（规格—发现缺口）。

二、问题的双重性（全文的核心张力）
1. 正向：把输出摆到标注者面前，会激活“看到才发现”的需求，例如闪烁、时序不一致、物体恒存被破坏、身份漂移、动作节拍错位——这些在只看指令时几乎不会被写进准则。
2. 反向：看输出同样会诱导标注者写出专门解释眼前这几个样本的准则（output-tailored criteria），使评测对新生成器不再公平，甚至退化为对少量样本的过拟合。
3. 因此论文真正要回答的不是“输出暴露有没有用”，而是“输出暴露带来的是真需求还是样本特异的偏见，以及它是否让评测结论更接近正确”。

三、被拆成可测量形式的三个子问题
1. 变了什么：增补准则落在哪些评测维度与类目上？是补“元素是否出现”，还是补“行为、持续性、源保持”？
2. 是不是真需求：增补准则抓到的失败，能不能被输出盲 rubric 捕获？匹配率有多高？放宽到“同一评测维度内任一失败即算命中”后还剩多少？
3. 是否改善评测：加入增补后任务内排序是否改变？改变是系统性重排还是仅仅打破平局？相对更细的人类判断、AI judge、既有 benchmark rubric，一致性是否提升？

四、隐含假设与可质疑处
1. 隐含假设一：“输出盲 rubric 已经正确评估了它写下的每一条”。这在真实标注中并不成立；论文用同一标注者的配对设计来压缩这一误差（合理推断），但无法完全消除。
2. 隐含假设二：“增补准则抓到的失败 = 被遗漏的重要失败”。需要排除“看过输出后对失败的定义变严”（criterion drift）这一替代解释；作者用同维度放宽匹配后仍有 56.2% 落在 OB 通过处来回应（片段证据）。
3. 隐含假设三：“改变 top-scoring set = 改善评测”。当改变只发生在 20% 任务且主要由解 tie 驱动时，这个等式很弱；论文因此补充了 selection regret、与人类偏好及 AI judge 的一致性、与既有 rubric 的对比等外部效度指标。
4. 概念边界：论文并不主张“准则越多越好”，也不主张“输出盲准则无用”，而是主张两者测的不是同一批属性。

五、为什么这个问题现在重要
1. rubric 化评测同时被用于 leaderboard 排名与后训练奖励信号；如果 rubric 系统性漏掉“怎么渲染”的维度，模型会被优化到“元素齐全但时序崩坏”的方向，而且这种退化在现有榜单上不可见。
2. 视频生成把问题放大：单帧可判的属性已被覆盖，剩下的失败大多只在时间轴上可见，恰恰是最难被“凭空写准则”想到的部分。

Q2: 有哪些相关研究？

说明：本轮未检索到论文 Related Work 章节的连续文本，以下依据摘要、片段中出现的引用编号（VideoArgus [32]、V2V-Bench [18]）与作者的问题设定重建；标“推测”的归类需回原文核对。

一、视觉生成 benchmark 与 rubric 化评测
1. 视频生成一侧，片段直接出现 VideoArgus [32] 与 V2V-Bench [18]，二者都是自带评分准则的生成评测基准，也是本文的主要对照对象（论文把自己的准则与它们自带的 rubric 直接比较差值）。
2. 图像生成一侧，按该领域惯例应覆盖指令遵循类基准（元素/属性/关系/计数）与感知质量类指标（FID、CLIPScore、人类偏好模型），但片段中未出现具体名称，属推测。
3. 本文与这些工作的关系不是“提出更好的 benchmark”，而是“测量 benchmark 的准则集在构造方式上会漏掉什么”。

二、LLM-as-a-judge / 多模态 AI judge
1. 片段显示作者用 Gemini 作为 AI judge，在同一套准则上复现打分，并单独分析其 decisions 与 selection regret（对应 Sec. 4.2、Sec. 8.4、8.5），报告其 top-scoring set 与人类的一致性（约 49.3% 量级）。
2. 相关工作脉络包括：judge 与人类偏好的一致性、位置/顺序偏置、评分校准与 self-consistency；本文的差异点是把 judge 误差与“准则缺口”当作两个可分离的误差源。

三、人类评测方法学与配对设计
1. RubricShift 采用 within-annotator 的配对设计（同一人先 OB 后 OI），这是人类评测方法学中控制个体差异的标准手段；一致性用 AC1 报告（片段说明选 AC1 的理由与答案分布高度集中有关）。
2. 相关的成对比较、Elo/Bradley–Terry 排序、标注者间一致性（Cohen/Fleiss kappa、Krippendorff alpha、Gwet AC1）文献构成其统计工具箱（推测具体引用）。

四、准则的自动生成与 rubric-based reward
1. 近年有大量工作让 LLM 自动生成评分细则、或用 rubric 作为可解释奖励信号（推测，需核对本文是否将其列入 Related Work）。
2. 本文与这类工作的关键差别：它不训练模型、不提出自动生成器，而是把“输出暴露”当作一个自变量，在同一标注者内做对照，属于 measurement study 而非 method paper。

五、评测效度、规格与 Goodhart 效应
1. “规格写不全导致测不准”这一主题在行为测试（CheckList 式的能力/行为分解）、多维评测框架（HELM 式）与 specification gaming / Goodhart 的经典讨论中都有对应（推测性关联）。
2. 本文的贡献是把这一抽象担忧操作化为一个可计数的量：增补准则中有多少检查的是此前未指定的属性（69%）。

六、标注偏差与 criteria drift
1. 心理学与标注质量文献中的确认偏误、anchoring、事后合理化，是“看过样本再定标准”最直接的对照解释；本文用同维度放宽匹配（56.2%）作为对“只是标准变严”这一解释的部分反驳。

Q3: 论文如何解决这个问题？

一、总体设计：同一标注者的配对（paired within-annotator）两阶段研究
1. 阶段 A（output-blind, OB）：标注者只拿到生成指令、源媒体，以及该设置的类目表、权重说明与评分口径，在完全不看任何生成结果的情况下写出整套 rubric。
2. 阶段 B（output-informed, OI）：同一位标注者打开三个生成器的输出（固定顺序 A/B/C，以并列标签页呈现），在 OB rubric 基础上做“增补”，而不是重写。增补被逐条记录，共 860 条。
3. 这个“只增不改”的约束是方法学关键：它让 OB 与 OI 落在同一坐标系内，使“增补带来了什么”可以被逐条归因，而不是被整体重写掩盖。

二、任务、设置与刺激材料
1. 259 个任务，覆盖 5 种图像与视频生成设置；片段中可确认的设置标签包括 Image→Video 与 Video→Video，其余推测含 Text→Image 类与图像编辑/参考图类，需回原文核对。
2. 每个任务固定三个生成器输出；片段提到每个输出都在其生成器的默认分辨率与默认质量设置下生成，以避免分辨率差异污染判断（片段语义不完整，需核对）。
3. 准则具有结构化字段：所属类目（来自该设置的类目表，语料中共 48 个不同类目名）、权重、以及评分口径；片段显示 95% 的标签能对应到该设置的一个类目，说明类目体系基本被覆盖。

三、打分、聚合与排序
1. 单个输出的得分 = 各准则得分的加权和，再归一化到 0–100，使跨任务可比。
2. 排序与 tie-breaking 有明确规则：OI 准则按“被多少个输出失败”排序，被恰好一个输出失败的准则排在更前面，即优先使用区分度最高的准则；这与“按先验重要性排序”形成对照（片段可见该排序逻辑）。
3. 全研究共产生 23,034 条准则—输出判断。

四、分析口径（本文最实质的方法贡献）
1. 失败匹配分析：把 OI 准则检出的失败与 OB 准则检出的失败配对。严格口径（同一属性）得到 80.6% 无匹配；放宽口径（同一评测维度内任一 OB 失败即算命中）后仍有 56.2% [50.3, 61.9] 落在“OB 判定该维度通过”的位置。
2. 维度体系：论文在 9 个评测维度上做分析，并细分到 48 个类目名（片段明确提到“我们分析的九个评测维度”与 48 个类目名）。
3. 结论稳定性指标：top-scoring set 变化率（20%）、变化是否由解 tie 驱动、以及 selection regret（按 OB 领先幅度分箱：Tie / 0–5 / 5–10 / >10 分，统计重排后所选输出的得分损失）。
4. 外部效度：与人类偏好判断、Gemini AI judge、以及既有 benchmark 自带 rubric（VideoArgus、V2V-Bench）比较，全部给出 bootstrap 95% 置信区间。
5. 一致性：以 AC1 报告标注者间一致性（片段说明选择 AC1 与答案分布高度集中有关），并单独分析“失败严重度”（a lot / a little）的分歧结构。

五、与自动 rubric 生成类工作的差别
1. 本文不训练模型、不发布自动打分器，而是把“是否看过输出”当作唯一被操纵的变量，在同一标注者内做因果式对照。
2. 因此其结论形态是“某种评测构造流程会产生多大的系统性偏移”，而不是“某个新指标更高”。

Q4: 论文做了哪些实验？

一、实验规模与对象
1. 259 个任务 × 5 种图像/视频生成设置 × 3 个生成器；每个任务产生一对可比的 OB 与 OI rubric。
2. 人类标注产出：860 条 OI 增补准则、23,034 条准则—输出判断。
3. 对照侧：Gemini 作为 AI judge；VideoArgus [32] 与 V2V-Bench [18] 的自带 rubric 作为既有准则基线。

二、实验组与对照组的组织
1. 主对照：同一任务、同一批输出上，OB rubric 与 OB+OI rubric 的排序、通过率、失败集合。
2. 准则来源对照：RubricShift 准则 vs 既有 benchmark 自带 rubric（片段表格按 Image→Video、Video→Video 等设置分行，每行报告两组准则的得分对与差值及置信区间；其中“VideoArgus 自有 rubric”一行为 44.5/34.9，差值 +11.5 [+4.4, +18.5]；另有 +3.7 [−2.6, +10.3]、+1.4 [−2.9, +6.2] 等区间跨零的对比）。
3. judge 对照：人类 OI 判断 vs Gemini 在同一准则集上的 top-scoring set 与 selection regret。
4. 匹配口径的“消融”：严格属性匹配（80.6%）vs 同维度放宽匹配（56.2%），用来界定“新增准则到底新在哪里”。
5. 统计：bootstrap 95% CI；AC1 报告一致性；对严重度分歧单独统计。

三、主要测量指标
1. 增补准则中检查“此前未指定属性”的比例：69%。
2. OI 失败在 OB 下的可匹配率：严格 80.6% 无匹配；放宽后 56.2% [50.3, 61.9] 仍落在 OB 通过处。
3. 通过率变化：片段显示在一个 201 任务的子集上，人类评定的通过率为 OB 12% vs OI 21%。
4. 结论变化：top-scoring set 在 20% 任务中改变，主要来自解 tie。
5. selection regret：按 OB 领先幅度分箱统计（Tie / 0–5 / 5–10 / >10 分），片段中出现的置信区间如 [−2.0, 3.0]，整体接近零。
6. 与人类偏好的一致性、judge 与人类的一致性（片段出现约 49.3% 量级的 top-set 匹配率）。
7. 跨设置异质性：每个设置单独报告，而非只报总体。

四、证据缺口（精读时必须回原文核对）
1. 五个生成设置的确切名称与任务构成（片段只确证 Image→Video 与 Video→Video）。
2. 三个生成器的身份与版本；片段出现疑似匿名化的代号，不能据此推断具体模型。
3. 9 个评测维度与 48 个类目名的完整清单与定义。
4. AC1 的具体数值、严重度分歧的完整分布。
5. VideoArgus / V2V-Bench 对比表中各列的确切含义（哪个数字是准则侧得分、哪个是 baseline、差值方向如何定义）。
6. 片段中出现的 602/134、504/177、219(43)、210、7,330 等计数语义不完整，不能直接引用为结论。

Q5: 发现了什么实验现象？

一、最硬的发现是“规格—发现缺口”确实存在且量级很大
1. 69% 的增补准则检查的是 OB rubric 完全没有指定的属性——这不是“把已有准则写得更细”，而是引入了新的评价对象。
2. 80.6% 的 OI 失败在 OB 下找不到对应失败；即使把匹配条件放宽到“同一评测维度内只要有任何 OB 失败就算命中”，仍有 56.2% [50.3, 61.9] 的 OI 失败发生在 OB 判定该维度通过的地方。
3. 这两层证据合起来反驳了最自然的替代解释（“只是标准变严了”）：新增准则捕捉的是 OB 结构上无法表达的信息。

二、增补有明显的方向性：从“有没有”转向“稳不稳”
1. 片段明确写道：增补强调的是生成内容“如何表现、如何持续、如何保持其来源”，而不是“请求的元素是否出现”。
2. 对应的维度是时序稳定性（时间一致性、闪烁、物体恒存、时序/节拍）一类；这与视频生成的典型失败模式吻合——这类失败在单帧上不可见，因此在只看指令时很难被想到（合理推断）。

三、对最终结论的影响是“局部但真实”的
1. top-scoring set 在 20% 的任务中改变，且主要由解 tie 驱动：说明总体排序稳健，但在相当一部分任务上，原准则根本没有把第一名叫开。
2. selection regret 的分箱结果（Tie / 0–5 / 5–10 / >10 分）显示重排损失集中在 OB 领先幅度小的箱，领先幅度大时几乎不翻转；置信区间多在零点附近（如 [−2.0, 3.0]），即“改变是边界性的”（片段推断，需核对表格）。
3. 可读出的判断：准则增补提高的是分辨力（discrimination），而不是推翻既有结论。

四、反直觉结果：准则更细，通过率反而更高
1. 片段显示人类评定的通过率从 OB 的 12% 升到 OI 的 21%。
2. 合理解释（推测）：OB 准则多写成“必须出现 X”这类硬条件，容易判失败；OI 准则多写成“X 在整段中保持一致”这类可分级条件，落在中间档时会被判通过。
3. 这构成一个重要的方法学张力：更全面的 rubric 可能同时带来“发现更多失败”和“更高通过率”，单看通过率会误判评测的严格程度。

五、AI judge 不是万能补丁
1. 在 OI 准则上，Gemini 的 top-scoring set 与人类的一致性约 49.3%（片段），说明即使把准则修好，judge 与人类仍有明显差距。
2. 作者把 judge 的 decisions 与 selection regret 单独分析（Sec. 8.4/8.5），等于把“准则缺口”和“judge 误差”拆成两个可分离的误差源——这是本文在方法学上比较克制的处理。

六、与既有 benchmark rubric 的对比是混合结果
1. 与 VideoArgus 自有 rubric 的对比出现 +11.5 [+4.4, +18.5] 这类不跨零的正向差值。
2. 但同一张表中也出现 +3.7 [−2.6, +10.3]、+1.4 [−2.9, +6.2] 这类跨零区间，说明收益强烈依赖设置与对照选择，不能概括为“全面提升”。这是一个诚实的弱/负结果，精读时应优先核对列定义。

七、一致性结构：对“是否失败”一致，对“多严重”不一致
1. 用 AC1 报告一致性，原因是答案分布高度集中（片段）。
2. 片段提到“后果严重度”的分歧约九成发生在 a lot 与 a little 之间；这对加权 rubric 是直接威胁，因为权重会乘以一个本身就不一致的严重度判断。

Q6: 有什么可以进一步探索的点？

一、把“输出暴露”制度化，同时防止它退化为过拟合
1. 跨生成器 held-out 验证：用生成器 A/B 的输出发现准则，在生成器 C 上检验其区分力，直接量化 output-tailored 程度（这是本文提出但未完全闭合的问题）。
2. 准则的重复性检验：同一任务多次采样输出，区分“反复出现的新增准则（稳定需求）”与“只出现一次的准则（样本特异）”。
3. 设计准则发现与准则评估的分离协议：发现阶段允许看输出，评估阶段在未参与发现的输出上做盲测。

二、自动化准则发现
1. 用多模态 LLM 执行“先看输出再提准则”，与人类 OI 增补做对齐研究；关键风险是模型倾向于为已观察到的失败编造理由。
2. 主动选择暴露哪些输出（active evaluation）：优先暴露最可能揭示准则空白的输出，而不是随机取三个。
3. 准则去重与合并：860 条增补中哪些是同一底层属性的不同表述，可用聚类/蕴含判定压缩成更小、更可复用的准则集。

三、从“发现失败”走向“修正评分”
1. 严重度校准：用成对比较或 Bradley–Terry / Thurstone 模型替代 a lot / a little 的绝对等级，直接针对本文观察到的一致性结构问题。
2. 权重学习：把准则权重当作可学习参数，用人类偏好做监督，检验 OI 准则的边际增益是否值得其标注成本。
3. 分级准则 vs 二值准则的对照实验：验证“通过率上升”是否由评分口径（硬条件 vs 可分级）而非准则内容导致。

四、把 rubric 接回训练回路
1. 作为 reward model / RLHF 的奖励信号，检验“元素齐全但时序崩坏”的输出是否会被奖励，以及 OI 准则能否修正这一激励错位。
2. 作为 agent 自评（self-critique）的提示集：测试智能体能否在没有人类的情况下自我发现 OI 类失败——这与 agent 方向直接相关。
3. 把准则发现做成生成器的内省环节（生成后自检并重写准则），测量其对下游质量的实际提升。

五、评测理论层面的问题
1. 形式化 specification–discovery gap：给定指令分布与准则集，定义“漏检失败率”的下界，把 rubric 完备性从定性担忧变成可测量量。
2. tie 与 leaderboard：既然 20% 的 top-set 变化主要来自解 tie，说明当前基准的排序分辨力不足；应报告前 k 集合、配对显著性检验或置信区间，而非单一排名。
3. 准则数量的边际收益曲线：更多准则在什么点之后只增加标注成本而不改变结论。

六、覆盖扩展
1. 更长时长视频、音视频联合、3D/4D、交互式与可控生成；本文只覆盖 9 个维度、5 个设置、3 个生成器。
2. 多语言、多文化指令下“隐式要求”的差异（论文未涉及，纯推测）。
3. 把“行为类/持续性类”维度作为固定附加模块并入 VideoArgus、V2V-Bench 等既有基准，测量 leaderboard 的实际变动幅度。

七、成本—收益
1. 860 条增补与 23,034 条判断的标注成本，对比 20% top-set 变化与接近零的 selection regret，需要给出“多少标注换多少结论稳定性”的边际曲线，才能指导实践者是否值得做 OI 阶段。

Q7: 总结一下论文的主要内容

一、研究动机与问题设定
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
1. 规格—发现缺口被量化：69% 的增补检查此前未指定的属性；80.6% 的 OI 失败在 OB 下无对应失败；放宽到同维度匹配后仍有 56.2% [50.3, 61.9] 落在 OB 通过处。三组数字共同排除了“只是标准变严”的解释。
2. 增补有方向性：它们强调内容“如何表现、如何持续、如何保持来源”，而不是“元素是否出现”；对应时间一致性、闪烁、物体恒存、时序等维度。这与视频生成的失败模式吻合——这些失败在单帧上不可见，只看指令时很难想到。
3. 对结论的影响是局部但真实的：20% 的任务 top-scoring set 改变，且主要由解 tie 驱动；selection regret 集中在 OB 领先幅度小的箱，领先大时几乎不翻转。即增补提升的是分辨力，而非推翻结论。
4. 反直觉：人类评定的通过率从 OB 的 12% 升到 OI 的 21%（片段中的 201 任务子集），说明“准则更全”与“评测更严”不是同义词，评分口径（硬条件 vs 可分级）会主导通过率。
5. judge 侧：Gemini 在 OI 准则上的 top-scoring set 与人类一致性约 49.3%，说明修好准则并不自动修好 judge；作者把 judge 误差与准则缺口当作两个独立误差源分别报告。
6. 与既有基准对比：相对 VideoArgus 自有 rubric 出现 +11.5 [+4.4, +18.5] 的正向差值，但同表也有 +3.7 [−2.6, +10.3]、+1.4 [−2.9, +6.2] 这类跨零区间，收益依设置而异。
7. 一致性结构：AC1 用于应对答案分布高度集中；严重度分歧约九成落在 a lot 与 a little 之间，即“是否失败”较一致、“多严重”不一致，这对加权 rubric 是直接威胁。

四、论证结构与写作定位
1. 论文是 measurement study 而非 method paper：不训练模型、不提出打分器，而是把“是否看过输出”作为唯一被操纵变量，在同一标注者内做因果式对照。
2. 结论形态因此是“某种评测构造流程会产生多大的系统性偏移”，对 benchmark 设计者、AI judge 使用者与 rubric-based reward 的实践者都有直接可用的量化依据。
3. 边界也很清楚：9 个维度、5 个设置、3 个生成器、单一标注者配对设计，且增补准则是增量式的，未检验“重写式”修订下的行为。

五、可复核性提示
1. 元数据中 publish_date 为 2026-12-08、venue 为 arxiv、institution 为空，需以 PDF 首页核对。
2. 本轮检索到的正文片段断行严重、表格列名缺失，具体数值的方向与量级可参考，但精确语义（例如对比表各列定义、602/134 等计数）必须回原文核对。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与生成方向（权重 0.10）直接相关：它不提出生成模型，但直接决定生成模型被如何评价与如何被奖励，属于评测基础设施层面的工作。

## 基本信息

- 作者：Shweta Bhardwaj, Ankit Khedia, Shikha Kumari, Syed Shakeel Imdad, Navaneeth Bodla, Tianyi Zhou
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.AI, cs.CV
- 日期：2026-12-08
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.14003v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成主要参考了 PDF 语义检索命中的 Full Text 片段（覆盖摘要事实、9 个维度/48 类目、56.2% 同维度匹配、12% vs 21% 通过率、selection regret 与 VideoArgus/V2V-Bench 对比等），并以摘要作为事实主干；heuristic_draft 文本严重破碎、多为断行残片，仅用于提示字段方向而未采信其结论，所有片段推断处均已标注需回原文核对。
