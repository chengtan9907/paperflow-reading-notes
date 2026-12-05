---
user_id: "cheng tan"
paper_id: 23564
arxiv_id: "2611.40844v1"
title: "JARVIS-Bench: Benchmarking Personal Intelligence Agents on Long-Horizon Real-User Daily Traces"
publish_date: "2026-11-30"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Nov 2026/2611.40844v1.pdf"
pdf_url: "https://arxiv.org/pdf/2611.40844v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Nov 2026.md"
saved_at: "2026-12-05T03:19:15"
---
# JARVIS-Bench: Benchmarking Personal Intelligence Agents on Long-Horizon Real-User Daily Traces

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：personal intelligence agents · personalization benchmark · long-horizon memory · implicit preference inference

## 一句话总结

论文提出 JARVIS-Bench：以 42 名合格真实用户连续 28–44 天的多模态自我追踪日志为真实锚点、辅以 persona 与 100 题隐式偏好问卷驱动的合成轨迹扩增，构建覆盖隐式偏好推理、主动帮助预测、情绪感知建模、跨域迁移四个任务面、统一 event iterator 与长时记忆评测协议的个人智能体基准，并在 54 个 LLM（11 个模型家族）× 五档记忆条件的输入阶梯上做了系统测量。

## 摘要

> Personal intelligence agents aim to support users across daily-life tasks by learning their preferences, routines, needs, and emotional states from long-term interaction. They are expected to anticipate user needs, surface help proactively, and infer preferences a user has never explicitly articulated. Existing benchmarks for LLM personalization lack real user data spanning extended periods across various domains in real-world agentic settings, and typically reduce personalization to simplified tasks such as recommendation and fact retrieval. We introduce JARVIS-Bench, a new benchmark for evaluating personal intelligence agents, curated from real users' daily traces and augmented with synthetic trajectory expansions grounded in implicit-preference insights from surveys and structured personas. Specifically, JARVIS-Bench is built from participants who contributed 28 to 44 days of multimodal self-tracking logs, structured personas, and a 100-question implicit-preference survey spanning eight domains. JARVIS-Bench supports four downstream task surfaces: Implicit Preference Reasoning, Proactive Help Prediction, Emotion-Aware Modeling, and Cross-Domain Transfer, all consumed through a single uniform event iterator and evaluation pipeline with long-horizon user memory. We benchmark 54 LLMs from 11 model families (e.g., GPT, Claude, Gemini, Qwen, Grok) across a five-condition input ladder, ranging from no memory to lifelong memory. Results show that memory and model scaling improve personalization, yet current frontier models remain far from robust personal intelligence within the population covered by our dataset.

Q1: 这篇论文试图解决什么问题？

一、论文定位的核心缺口：显式个性化 vs 隐式个人智能
1. 论文的出发点是 agent 角色迁移：从 task-oriented tool 转向 personalized、proactive 的日常陪伴型助手，并用 J.A.R.V.I.S.（记录—理解—预判—行动）作为能力参照系。
2. 论文明确批评当前 agent 只做到「接入 user profile」或「接入某一领域的交互历史」，属于显式、浅层、单域的个性化。
3. 论文要评测的是个人智能的三个构成属性：implicit（从分布式行为信号而非用户明示中浮现）、long-horizon（跨周跨月积累）、cross-domain（跨情境适配）。这三者叠加，使「个性化」从推荐排序问题变成一个长时记忆 + 行为推断 + 主动决策问题。

二、被拆解出的四个可评测子问题
1. 隐式偏好推理：用户从未说过的偏好能否从行为痕迹中被正确读出。这是整个基准的「地基」，因为另外三个任务面在语义上都依赖它。
2. 主动帮助预测：agent 能否在用户没有发起请求时判断「此刻该不该出手、出什么手」，且需要区分真实信号与噪声（否则就是打扰）。
3. 情绪感知建模：能否从多模态日常痕迹中恢复用户情绪状态，并把情绪作为帮助决策的条件。
4. 跨域迁移：在 A 领域观测到的偏好在 B 领域是否仍然可用，即个性化信号是否可迁移、由哪个领域承载。

三、现有基准为何不够（论文给出的三类理由）
1. 任务太窄：多数个性化基准聚焦推荐或对话，无法回答「agent 是否真的理解一个人」。
2. 数据不真：大量基准依赖完全模拟的合成用户，缺少真实人群的长期真实痕迹作为锚点，从而使「难度」和「分布」都缺少外部效度。
3. 设定不 agentic：缺少长时用户记忆、事件流式消费、主动干预这类真实部署中的结构，评测被压缩成一次性问答。
论文在 Appendix A 的 Table 4 给出逐项对比（该表内容未在检索证据中出现，无法核对其对比维度与结论，需要回原文确认）。

四、评价设计上的真实难点（论文隐含处理、但值得显式指出）
1. ground truth 的效度问题：隐式偏好的「正确答案」最终由 100 题问卷给出，而问卷本身是显式自陈。用显式自陈作为隐式偏好的金标准，隐含假设是「用户能准确自陈且自陈与行为一致」，这条假设在情绪、习惯类问题上尤其脆弱（合理推断）。
2. oracle 条件的定义问题：论文把「全轨迹 + persona + 蒸馏后的问卷洞见」定义为 Lifelong Memory 的 oracle 上限。这使最高档条件同时包含行为证据与答案来源的摘要，因此 0.732 这个上限更接近「信息全给足时的推理上限」，不能直接读成「记忆机制的上限」。
3. 泄露控制问题：合成层的 survey-insight 摘要被刻意写得含糊、且不得出现题面文字与选项字母，说明作者意识到摘要洩题会直接抬高分数。这是该基准可信度的关键设计点。
4. 人群代表性：42 名合格参与者、28–44 天，能够支撑「个体内长时」评测，但不支撑人群层面泛化；论文结论也自我限定在数据集覆盖人群内。

五、对 heuristic_draft 的前提校正
1. heuristic_draft 的 research_background 字段是一串表格数字残片（.5 33.4 34.5…），不构成背景证据；core_method、key_results、main_contributions 中混入了表格行（C2_full / C3_full_persona / C4_skyline）与结论句，属于把「协议描述」误当「方法结论」。
2. 这些片段的原始语义更接近「记忆阶梯的条件定义表」与「跨域迁移结论句」，本节按摘要、Introduction、Conclusion 与检索片段重建，未沿用其判断。

Q2: 有哪些相关研究？

说明：论文的 Related Work 章节原文未出现在提供的材料中，以下按 Introduction 的引用簇、方法章的对比设计、以及 Appendix A 的 Table 4 线索重建；凡属领域常识补充而非论文明确表述的，均标注为「领域补充/推测」。

一、论文自身划定的四条相关工作脉络
1. 通用 agent 与工具型 agent（Introduction 引 [28]、[16,75]）：对应「task-oriented tools」一端，是论文要超越的起点。
2. 用户画像 / profile 驱动的个性化（引 [41,70]）：把静态或半静态的用户档案注入模型，属于显式个性化。
3. 领域特定交互历史驱动的个性化（引 [42,68]）：在单一场景内积累历史，缺跨域迁移。
4. 主动型个人陪伴 agent（引 [27,62]）：强调 proactive 与长期陪伴，但缺少可复现的评测面。
此外 Introduction 明确点名「现有 personalization benchmarks」[66,30,41,42] 作为被比较对象，并在 Appendix A Table 4 做逐项对照（表内容未检索到）。

二、论文相对这些脉络主张的差异点
1. 数据来源差异：真实用户 + 长期（28–44 天）+ 多模态自我追踪日志，而不是纯合成用户或单次会话。
2. 任务面差异：不止推荐与事实检索，而是四任务面（隐式偏好、主动帮助、情绪感知、跨域迁移）。
3. 评测结构差异：单一 event iterator + 长时记忆阶梯（无记忆 → 全轨迹 → 全轨迹+persona → +蒸馏问卷洞见），使「信息量」成为可操纵的自变量。
4. 合成层的定位差异：合成轨迹用于「扩增真实锚点」，而不是替代真实数据；这与「全合成 benchmark」是可辩护性上的关键区别。

三、可对照的相邻研究线（领域补充，论文是否逐条引用未在证据中确认）
1. LLM 个性化与偏好对齐：从对话历史或少量反馈中构造用户表示；通常评「推荐命中/生成风格匹配」，与本文的「行为→隐式偏好」评测目标不同。
2. 长期记忆 agent：检索式记忆、摘要式记忆、参数化记忆三条路线，本文的五档条件实际上是给这三条路线提供了一个可比较的外部标尺（合理推断）。
3. 主动式/共情式对话 agent：评「何时插话」「共情措辞」，多为人工或 LLM-as-judge，本文把它改写成可计算的预测任务（Proactive Help、Emotion-Aware）。
4. 合成用户 / persona 模拟：用 LLM 生成 persona 与行为轨迹做评测；本文的批评正是这类工作缺少真实锚点，因此其合成层设计（行为签名、planting plan、含糊化问卷摘要）值得作为方法论对照。
5. 个人数据与隐私治理：长期自我追踪数据涉及知情同意、去标识与再分发限制，这直接决定了该基准能否公开、以何种形式公开（推测，论文是否讨论未见证据）。

四、相关工作层面的证据缺口
1. 无法确认论文是否与 LaMP / PersonalLLM / PRISM 一类具体个性化基准逐项对比，也无法确认 Table 4 的对比维度（数据真实性、时长、任务面数量、是否含主动任务）。
2. 无法确认其对「synthetic persona benchmark」的具体批评对象与引用编号对应关系。

Q3: 论文如何解决这个问题？

一、总体架构：真实锚点 + 合成扩增 + 统一消费接口
1. 真实层：招募 70 名参与者、42 名合格者，每人贡献 28–44 天的多模态自我追踪日志（self-tracking logs），并配套结构化 persona 与 100 题隐式偏好问卷（覆盖 8 个领域）。
2. 合成层：在真实锚点日志之上做轨迹扩增，扩增的「偏好线索」来自问卷洞见与 persona，而非随机生成；论文强调合成层是「enrich」而非「replace」真实日志。
3. 消费层：四个任务面共用同一个 uniform event iterator 与同一套 evaluation pipeline，并统一在 long-horizon user memory 设定下消费同一份 artefact。这一设计使得「换任务面不换数据管线」，是可比性的前提。

二、合成轨迹的三阶段生成（依据检索片段）
1. Stage 1（persona profile）：产出结构化画像，并把问卷洞见蒸馏为一段刻意含糊的 survey-insight 摘要；关键约束是摘要不得出现任何题面文字或选项字母，防止下游阶段把问卷原文「 regurgitate 」出来造成洩题。
2. Stage 2（day skeleton and clue plan）：以 14 天为窗口生成日骨架与线索计划；生成条件包括 day theme、narrative continuity、参与者的 behavioural signature，以及一份 planting plan——明确指定哪些事件表达哪一条偏好。这是把「隐式偏好」落到「可追溯的行为证据」上的关键机制。
3. Stage 3（轨迹展开/事件填充）：在骨架与线索计划约束下展开具体事件（该阶段的细节在检索片段中不完整，需回原文确认）。
4. 每名参与者贡献三类监督信号（论文表述为 three forms of supervision）：真实轨迹本身、纵向反馈（longitudinal feedback）、以及问卷。

三、输入侧的五档记忆阶梯（把「信息量」做成自变量）
1. 无记忆档：只给任务问句，考察模型的先验/人群平均推断能力（该档的具体命名在证据中未出现，属推断）。
2. Long Trajectory（C2_full）：给全部天数的密集上下文轨迹，但不给 persona 文本，作为 dense-context probe。
3. Persona Memory（C3_full_persona）：在全轨迹基础上加入显式 profile。
4. Lifelong Memory（C4_skyline）：全轨迹 + persona + 蒸馏后的问卷洞见，作为 oracle ceiling。
5. 五档中其余一档的具体内容在检索片段中缺失，仅能从「five-condition input ladder，ranging from no memory to lifelong memory」与 Table 8（Appendix D）的存在推断其结构，需回原文核对。

四、评测协议与可复现性控制
1. 推理设置统一：所有模型、所有条件使用相同 prompt、相同 system message、相同 image payload；温度设为 0；对拒绝非默认温度的模型另有处理（细节未完整）。论文称对每个模型每个条件使用三种 inference setting。
2. 指标设计：Proactive Help 用 U-F1（per-user mean，覆盖 15 名用户），报告三次运行的 mean ± std，并用用户层面的 exact paired permutation test 给 p 值；Cross-Domain Transfer 用 drop-one 后的 same-domain accuracy 变化（diagonal Δ-accuracy）相对基线度量。
3. 跨域迁移的消融设计（S1 drop-one）：从 Long Trajectory（C2）中每次移除一个领域，观察同域准确率的下降，用于定位「哪个领域承载了可迁移的偏好信号」；两套消融都保留部分领域以维持叙事连续性。
4. 模态消融：同一 Proactive Help 任务分别以 text 与 image 形式提供证据，比较跨模型差异。

五、这套方法的三个隐含假设（应在阅读时重点核查）
1. 「问卷能代表隐式偏好」的效度假设；
2. 「合成轨迹的偏好线索与真实行为同分布」的保真假设——若合成层系统性放大某些领域（如 leisure）的信号，会直接污染跨域迁移结论；
3. 「统一 event iterator 能让四个任务面互相独立」的假设——四任务面共享同一份 artefact，任务间可能存在信息串扰（例如情绪标签与主动帮助标签的构造相关性），论文是否做了独立性检验在证据中不可见。

Q4: 论文做了哪些实验？

说明：提供的材料中 results 字段为空，discussion 亦为空，因此本节只覆盖「实验设计」与可从片段中确认的实验配置，不复述无法核实的分数表。

一、模型矩阵
1. 规模：54 个 LLM，来自 11 个模型家族（论文点名 GPT、Claude、Gemini、Qwen、Grok 等）。
2. 家族内规模梯度：至少 GPT-5 有三个 size 被分别评测（Figure 4 的 GPT-5 列是三个 size 的平均），说明模型规模被当作独立自变量。
3. 开放与闭源混合：从片段可见 Qwen3.6-27B、Gemma-4-31B 这类开放权重模型与 Gemini-3-Pro、Claude-Sonnet-4.6、GPT-5、GPT-6-Astra 等闭源模型同表比较。

二、条件矩阵
1. 五档输入阶梯（无记忆 → 全轨迹 → 全轨迹+persona → 全轨迹+persona+蒸馏问卷洞见），构成「信息量」的单调序列；C4 被明确定义为 oracle ceiling。
2. 每个模型 × 每个条件 × 三种 inference setting，temperature=0，prompt/system/image payload 严格统一。
3. 附录给了分领域的分档拆解（Table 与 D.2 节），至少对 Work & Study 等两个对比性生活方式领域做了逐档准确率报告。

三、四个任务面各自的实验
1. Implicit Preference Reasoning：以 100 题问卷为答案面，在五档条件下测准确率，得到 0.732 的 oracle 上限（GPT-6-Astra）。
2. Proactive Help Prediction：以 U-F1 为用户级指标，覆盖 15 名用户，报告三次运行的 mean ± std，并做用户级 exact paired permutation test；另外做了 text vs image 的模态对照（Table 13）。
3. Emotion-Aware Modeling：材料中未见该任务面的指标定义与结果细节，属明确证据缺口。
4. Cross-Domain Transfer：S1 drop-one 消融（从 C2 中逐个移除领域），在 GPT-5、Qwen3.6-27B、Gemma-4-31B 三个家族上重复，报告 diagonal Δ-accuracy（Table 14）。

四、统计与稳健性做法
1. 三次运行 + 标准差，用于压低采样噪声对家族间比较的干扰。
2. 用户层面的配对置换检验（而非样本层面的 t 检验），与「per-user mean」的指标定义一致，避免把「用户内多条样本」当作独立观测。
3. 跨家族复现：把同一个 drop-one 结论在三个模型家族上验证，用以区分「基准属性」与「某家族特有意癖」。这是本文方法学上最值得借鉴的一点。

五、证据缺口与存疑点
1. 主体结果表（四任务面 × 54 模型 × 5 条件）未出现在材料中，无法核实家族排名、方差、以及是否存在某档条件反而掉分的倒挂。
2. 片段中出现一张三列得分表（Gemini-3-Pro 0.675/0.688/0.641、Qwen3.6-27B 0.655/0.640/0.622、Gemma-4-31B 0.652/0.636/0.618、Claude-Sonnet-4.6 0.631/0.630/0.598、GPT-5 0.585/0.595/0.551），列头疑为不同合成来源（GPT synthesis / Qwen3.6-Plus synthesis），但该表究竟是「合成轨迹质量评分」还是「某条件下的准确率」在片段中不可判定，不做解读。
3. 未见成本、延迟、上下文长度上限对五档条件可行性的影响分析（C4 需要全轨迹 + persona + 洞见，token 预算极高，长上下文窗口是否成为混杂因素未被证据覆盖）。

Q5: 发现了什么实验现象？

一、记忆与规模都是有效但远不够的杠杆
1. 沿五档条件上升，个性化指标单调改善；家族内规模扩张也带来改善。二者方向一致，说明「给更多用户信息」和「给更强模型」在当前区间内仍然是正收益。
2. 但天花板很低：即使把全轨迹、persona、蒸馏问卷洞见全部给足（oracle 条件），最强模型 GPT-6-Astra 也只答对 73.2% 的问卷题（0.732）。这意味着约 27% 的隐式偏好错误不是「信息不可得」造成的，而是推理、对齐或标签定义本身造成的。这是全文最重要的现象级结论。

二、没有单一模型家族通吃四个任务面
1. 论文明确表述「no single family wins all four task surfaces」。这提示四任务面测的不是同一种能力：隐式偏好推理偏语言推断，主动帮助偏决策阈值校准，情绪感知偏多模态线索，跨域迁移偏知识组织。
2. 方法学含义：用单一聚合分排名「个人智能」会掩盖能力剖面差异，家族选择应任务面而定。

三、跨域迁移的领域不对称性（Table 14）
1. 从 Long Trajectory（C2）中移除 leisure 造成最大的同域准确率损失：GPT-5 −0.128、Qwen3.6-27B −0.155、Gemma-4-31B −0.105，即 10.5–15.5 个百分点。
2. 次大的是 work_study（−0.068 / −0.108 / −0.075），随后 food_dining（−0.060 / −0.062 / −0.035）与 commuting_travel（−0.050 / −0.088 …）。
3. daily_routine（−0.007 / −0.018 / −0.004）与 social_wellbeing 近乎冗余，移除几乎不掉分。
4. 三个家族的 top-2 与 bottom-2 完全一致，因此论文主张这是基准属性而非模型家族属性。这一「跨家族一致性」是该结论最有力的支撑，也是本文在消融设计上最规范的地方。
5. 反直觉之处：直觉上「作息（daily_routine）」应当是个人化的核心载体，但它在本文数据里几乎不承载可迁移信号。可能解释有二——(a) 自我追踪日志中的作息记录粒度过粗/噪声过大，导致测量无效；(b) 作息确实是高随机性、低偏好信息量的行为。论文把结论归因为「leisure 承载了不成比例丰富的偏好信息」，但对上述 (a) 未做排除（合理推断，需回原文确认是否讨论了测量效度）。

四、模态效应方向跨模型相反（Table 13）
1. Qwen3.6-27B：text U-F1 42.7 ± 1.7 vs image 25.2 ± 1.6，Δ = −17.6，p < 0.001。
2. Gemma-4-31B：40.6 ± 1.3 vs 36.3 ± 0.9，Δ = −4.3，p = 0.003。
3. GPT-5：39.3 ± 1.7 vs 53.2 ± 1.6，Δ = +13.8，p < 0.001。
4. 这是典型的「交互效应而非主效应」现象：图像证据不是普遍有用或普遍有害，而是取决于模型能否把视觉线索对齐到行为语义。对 Qwen 而言图像几乎是纯噪声甚至干扰源。任何「把多模态日志统一喂图」的工程默认都值得被这条结果挑战。
5. 同时注意 text 条件下三者差距不大（39–43），说明差距主要来自视觉通道利用能力，而非基础语言推断能力。

五、负结果与失败模式（从片段可推得的部分）
1. 多模态并非稳定增益（见上）；
2. 某些领域在轨迹中近乎可删（daily_routine / social_wellbeing），说明「更多天的日志」不等于「更多信息」，长上下文的价值高度依赖内容的信息密度；
3. oracle 条件下仍有系统性错误，暗示瓶颈可能落在「从行为到偏好的归纳步骤」，而不是检索步骤。

六、无法确认的观察
1. 五档条件之间是否存在某档倒挂（加 persona 反而降低准确率）——片段未覆盖；
2. 情绪感知任务的具体失败模式（如是否退化为情绪词匹配）——材料中无该任务面的任何结果；
3. 家族间方差与置信区间——只有 Proactive Help 的模态对照给了 std 与 p 值，其余任务面未见统计细节。

Q6: 有什么可以进一步探索的点？

一、基准本身的可扩展方向
1. 人群扩展：当前 42 名合格参与者只能支撑个体内长时评测，无法支撑跨文化、跨年龄、跨职业的人群结论。论文自己把结论限定在「数据集覆盖的人群内」。扩展人口多样性是提升外部效度的第一优先级。
2. 时间跨度扩展：28–44 天覆盖不了季节性、项目周期、人生事件级别的偏好漂移；把跨度拉到 6–12 个月，可以把「偏好稳定性 vs 漂移」变成可测量变量。
3. 领域补齐：daily_routine 与 social_wellbeing 在跨域消融中近乎冗余，这既可能是行为本质，也可能是测量伪影。需要更细粒度的记录协议（更高频、带情境标注）来判别，这一判别本身就是一个可发表的方法学研究。
4. 情绪任务面补强：当前材料中看不到 Emotion-Aware Modeling 的指标定义，情绪标签的标注者、粒度（离散/维度）、时序聚合方式都需明确，否则该任务面容易退化成情绪词分类。

二、评价范式层面的开放问题
1. 从 accuracy 走向 utility：主动帮助的真正代价是「打扰成本」，论文用 U-F1 度量预测正确性，但没有把误报的打扰代价写进目标。引入代价敏感指标（precision@干预预算、用户容忍阈值）会让任务更接近部署现实。
2. 隐式偏好金标准的效度研究：用 100 题自陈问卷作为隐式偏好的 ground truth 是整座基准的地基。可以做「自陈 vs 行为」一致性研究，把题目按一致性分层，检验模型是否在低一致性题目上集中失败。
3. oracle 条件的重新定义：C4 同时给了行为证据与答案来源摘要，导致 0.732 无法区分「推理瓶颈」与「检索瓶颈」。建议加一档「只给行为、不给问卷摘要」的高信息条件，把两条瓶颈拆开。
4. 与长上下文/RAG/参数化记忆三条技术路线的正交对照：五档条件本质是「信息量」轴，不是「记忆机制」轴。同一信息量下比较不同记忆架构，才是记忆研究的干净实验。

三、方法与建模层面的可探索点
1. 跨域迁移的结构化解释：leisure 为什么成为主导迁移源？可假设检验三条通路——(a) leisure 行为的选择自由度最高，因而最能暴露偏好；(b) leisure 记录的多模态密度最高，信息带宽大；(c) leisure 与其他领域存在行为因果耦合（如休闲影响作息与工作效率）。drop-one 只能定位「哪个领域重要」，不能区分机制。
2. 合成扩增的保真度控制：需要显式的 fidelity 度量（真实轨迹 vs 合成轨迹在行为统计量上的距离），并做「合成层开关」消融，检验跨域结论是否由合成层引入。这是本文最需要补的稳健性检验（合理推断）。
3. 视觉通道的差异化利用：模态消融显示方向跨模型相反，值得做机制级分析——是 OCR/场景识别弱，还是无法把图像事件映射到偏好语义？可用「图像→文本描述→模型」的级联对照来分解。
4. 个性化失败的安全面：过度推断、谄媚式迎合、以及从长期日志中恢复敏感属性（健康、宗教、经济状况）的风险，在「长期自我追踪 + 主动干预」设定下被放大。基准目前只测能力不测风险，风险维度是明显的空白。

四、评测工程与可复现性
1. 公开形式与隐私：长期自我追踪数据的再分发几乎必然受限，可能的折中是「协议 + 合成层 + 受控访问真实层」。这一治理设计会影响基准的长期影响力（推测）。
2. 成本可控性：54 模型 × 5 条件 × 三设置 × 全轨迹上下文的评测成本极高，需要报告 token 预算与可裁剪子集（如分层抽样条件），否则社区难以复现。
3. 生命周期维护：模型版本迭代极快（本文表中的 GPT-6-Astra、Qwen3.6、Gemini-3-Pro 等命名即为快照证据），基准需要版本化与污染检测机制，避免训练数据吸收题目。

五、跨领域连接
1. 与推荐系统的长期偏好建模（concept drift、序列推荐）共享「偏好漂移」问题；
2. 与 HCI 的 experience sampling / EMA 方法共享「自我追踪数据的测量效度」问题；
3. 与隐私计算（本地化记忆、差分隐私摘要）在「长期个人记忆如何安全存储与检索」上直接衔接。

Q7: 总结一下论文的主要内容

一、论证主线：为什么需要一个「真实用户 + 长时 + 跨域」的个人智能基准
论文的问题意识来自 agent 角色的迁移：从任务工具走向日常个人助手。作者用 J.A.R.V.I.S. 作为能力隐喻（记录、理解、预判、行动），并指出真正缺的不是「有用户画像的助手」，而是「能理解隐式偏好的助手」。论文把个人智能定义为三个不可分割的属性：implicit（来自分布式行为信号而非明示输入）、long-horizon（跨周积累）、cross-domain（跨情境适配）。在此基础上，论文对现有基准提出两条批评：一是任务被压缩成推荐与事实检索，测不到「是否理解一个人」；二是数据多来自完全模拟，缺少真实人群的长期真实痕迹作为锚点。这两条批评直接决定了本文的构建策略——真实锚点 + 受控合成扩增 + agentic 消费结构。

二、技术主线之一：三层数据构造
1. 真实层：70 名参与者报名、42 名合格者，每人提供 28–44 天的多模态 self-tracking 日志，并配套结构化 persona 与覆盖 8 个领域的 100 题隐式偏好问卷，另有纵向反馈（longitudinal feedback）作为过程性监督。
2. 合成层：在真实锚点之上生成扩增轨迹，但偏好线索不是随机生成，而是从问卷洞见与 persona 中提取，并写入一份「planting plan」指定哪些事件表达哪条偏好；生成以 14 天为窗口，条件包括 day theme、narrative continuity 与参与者的 behavioural signature。
3. 防洩题设计：Stage 1 蒸馏出的 survey-insight 摘要被刻意写得含糊，且禁止出现任何题面文字或选项字母，防止后续阶段把问卷原文复述出来。这是该基准可信度的核心技术点，也是「用问卷当标签」这一做法能否成立的前提。

三、技术主线之二：统一消费接口与五档记忆阶梯
1. 四个任务面（Implicit Preference Reasoning、Proactive Help Prediction、Emotion-Aware Modeling、Cross-Domain Transfer）共享同一个 uniform event iterator 与同一套 evaluation pipeline，全部在 long-horizon user memory 设定下消费同一份 artefact。
2. 输入侧被组织成五档条件阶梯：从无记忆，到 Long Trajectory（C2_full，全轨迹、无 persona，作为 dense-context probe），到 Persona Memory（C3_full_persona，加显式画像），再到 Lifelong Memory（C4_skyline，全轨迹 + persona + 蒸馏问卷洞见，作为 oracle ceiling）。
3. 这一阶梯的方法论价值在于：它把「给了多少用户信息」变成可操纵的自变量，从而能把「记忆有用吗」与「模型会推理吗」部分解耦。

四、实验主线：54 模型 × 11 家族 × 5 条件的测量
1. 评测覆盖 54 个 LLM、11 个家族，混合开放权重与闭源模型；GPT-5 一代内部还做了三个 size 的规模对照。所有模型、所有条件共享相同 prompt、system message 与 image payload，温度设为 0，每模型每条件三种 inference setting。
2. 指标设计偏保守：Proactive Help 用 per-user mean 的 U-F1（覆盖 15 名用户），报告三次运行的 mean ± std，并用用户层面 exact paired permutation test 给 p 值；Cross-Domain Transfer 用 drop-one 后的 diagonal Δ-accuracy。
3. 关键的稳健性设计是跨家族复现：同一个 drop-one 消融在 GPT-5、Qwen3.6-27B、Gemma-4-31B 三个家族上重复，用于区分「基准属性」与「模型特有意癖」。

五、主要发现
1. 记忆与模型规模都提升个性化，但天花板明显偏低：oracle 条件下最强模型（GPT-6-Astra）仅答对 73.2% 的问卷题。由于这一档同时给了全轨迹、persona 与问卷洞见，剩余错误更可能来自「行为→偏好」的归纳与对齐环节，而不是信息缺失。
2. 没有单一模型家族在四个任务面上全面领先，说明个人智能是多维能力剖面而非单一标量。
3. 跨域迁移存在强烈的领域不对称：移除 leisure 掉分最多（三家族分别为 −0.128 / −0.155 / −0.105），work_study 次之，daily_routine 与 social_wellbeing 近乎冗余；三个家族 top-2 与 bottom-2 排序完全一致，因此作者主张这是基准属性。
4. 模态效应方向跨模型相反：Qwen3.6-27B 从文本换图像掉 17.6 个 U-F1 点（p < 0.001），Gemma-4-31B 掉 4.3（p = 0.003），而 GPT-5 反而涨 13.8（p < 0.001）。多模态日志的收益是模型特定的交互效应，不是普适增益。

六、结论与自我限定
论文在结论中把贡献总结为：真实参与者 + 多模态长时痕迹 + persona + 纵向反馈 + 100 题问卷；合成层用于丰富而非替代真实锚点；四任务面共用一套 iterator；54 模型 11 家族的测量显示记忆与规模有益但远未稳健；跨域消融在三个家族上一致地把 leisure 定位为主导迁移源。同时明确声明「这些结论在数据集覆盖的人群内成立」——这是全文最重要的边界条件，也是对 42 人规模、28–44 天跨度的诚实承认。

七、证据完整性提示
提供的材料中 results 与 discussion 字段为空，因此本总结中的所有数值均来自摘要、Conclusion、以及 Appendix 片段（Table 13、Table 14、Table 8 相关描述），无法核对四任务面的完整主表、方差结构与家族排名。阅读原文时应优先补齐这张主表。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与当前画像中的 agent 方向（权重 0.10）直接重合：本文测的正是 agent 在长时记忆、主动干预、跨域迁移上的能力边界。

## 基本信息

- 作者：Weizhi Zhang, Wei-Chieh Huang, Yueqing Liang, Liwei Jiang, Zhengxiang Wang, Liangwei Yang, Zechen Li, Yuchen Wu, Haozhen Zhang, Yu Wang, Yuanchen Bei, Yue Zhou, Siqi Zhu, Henry Peng Zou, Jiahong Liu, Xinni Zhang, Paul Martin, Joseph Marvin Imperial, Yuyang Luo, Xiongxiao Xu, Baixiang Huang, Shanglin Wu, Lucas Resck, Yibo Wang, Yuqing Liu, Langzhou He, Chengze Li, Yuxin Tian, Kening Zheng, Enze Ma, Boi Huynh, Zheng Hui, Rui Yang, Tao Feng, Jie Yang, Shanghao Li, Haoran Wang, Wooseong Yang, Hanrong Zhang, Huanhuan Ma, Daye Yoon, Yaozu Wu, Shikan Lian, Xiaoqian Ruan, Fangxin Wang, Hyeonjeong Park, Hins Hu, Wenzhe Fan, Chen Wang, Yifan Wang, Jintao Huang, Yijun Wang, Haixin Wang, Yating Wu, Cheng Qian, Yifan Gu, Dongyuan Li, Song Wang, Aylin Caliskan, Jindong Wang, Xiao Luo, Yankai Chen, Kai Shu, Xue Liu, Yuexing Hao, Xiaomin Li, Philip S. Yu
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CL, cs.AI
- 日期：2026-11-30
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2611.40844v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 PDF 语义检索命中片段（Introduction、Method、Conclusion 及 Appendix 表片段），并在 results/discussion 为空的情况下对无法核实的主表与统计细节显式标注了证据缺口，同时纠正了 heuristic_draft 中把表格数字残片误作背景与方法结论的问题。
