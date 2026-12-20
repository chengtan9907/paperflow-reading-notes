---
user_id: "cheng tan"
paper_id: 25285
arxiv_id: "2612.23219v1"
title: "CoCo-Alpha: Continual Co-Evolving Long-Horizon Agentic On-Policy Self-Distillation for Alpha Mining"
publish_date: "2026-12-14"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.23219v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.23219v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-19T23:13:36"
---
# CoCo-Alpha: Continual Co-Evolving Long-Horizon Agentic On-Policy Self-Distillation for Alpha Mining

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：alpha mining · agentic reinforcement learning · on-policy self-distillation · long-horizon decision making

## 一句话总结

COCO-ALPHA 将 alpha mining 建模为部分可观测马尔可夫决策过程下的长时程 agentic 任务，让单一 LLM 智能体在与股市交互中把自身历史总结为可复用的 alpha-skills，并通过 on-policy self-distillation 与 GRPO 联合训练、共享参数地共同演化，从而在部署时无需外部记忆或多智能体编排，并在 CSI500 未见测试种子上取得窗口外正收益。

## 摘要

> 论文针对金融 alpha 挖掘中高维、时变波动、重尾、低信噪比以及 alpha 衰减与拥挤带来的持续发现问题。现有 LLM 方法要么在冻结的专有大模型外编排多智能体并用外部记忆积累经验，要么只以稀疏的轨迹级奖励训练单智能体，难以在长时程交互中做细粒度信用分配。作者提出 COCO-ALPHA：把 alpha mining 形式化为 POMDP 下的长时程智能体 RL，单一 LLM 通过与市场环境的多轮工具交互产生 alpha 因子；智能体再把自身交互历史总结为自然语言的结构性 alpha-skills，并以这些 skills 为条件充当自己的教师，通过 OPSD 提供 token 级稠密监督；同时用 GRPO 优化环境结果奖励，策略与 alpha-skill researcher 共享参数、共同演化。部署时不再需要 researcher 或外部记忆。基于 Qwen3-4B-Thinking 的 COCO-ALPHA-4B 在 CSI500 未见测试种子上，演化窗口内 AER 为 0.582，窗口外 AER 为 0.407、IR 为 3.657；由 Kimi-K3、DeepSeek-V4-Pro 等前沿 LLM 驱动的单智能体与多智能体基线均为负 AER 和 IR。

Q1: 这篇论文试图解决什么问题？

一、任务层面的核心矛盾
Alpha mining 要从金融市场中发现可预测未来收益的 alpha 因子。论文将 alpha 视为 DSL 中的符号函数 f，由市场变量、横截面算子和组合规则构成。其困难不只是搜索空间随算子与特征数量组合爆炸，还包括：市场高维、时变波动、重尾和低信噪比；alpha 会因公开与拥挤而衰减；因此一个有用 alpha 必须同时具备预测力、样本外稳健性、与现有因子的差异性，并需要持续发现新 alpha。
二、现有方法留下的空白
1. 遗传编程与基于公式 token 的 RL 属于无语义先验的符号搜索，难以理解回测反馈，搜索成本高，且容易产出冗余或退化表达式。
2. LLM 多智能体方法通常编排冻结的、常为专有的 LLM，把经验存在外部记忆或工作流中，而不是写入模型参数；部署时需要多智能体编排、记忆和更长上下文，成本与脆弱性高。
3. 单智能体 RL 若只用轨迹级结果奖励，奖励稀疏、噪声大且只在长轨迹结束后出现，难以对中间推理 token、工具调用和单个 alpha 做细粒度信用分配。
三、论文要解决的具体问题
论文把 alpha mining 形式化为部分可观测马尔可夫决策过程（POMDP）下的长时程 agentic RL：观测是回测反馈，动作包含推理 token 与多个可执行回测工具调用，一条轨迹包含多轮强耦合交互，任务级结果 R(τ) 只在最后可得。它要回答的是：能否让单一 LLM 智能体在与市场交互中，把长时程经验沉淀为可复用的结构性 alpha-skills，并用这些 skills 产生 token 级稠密监督，从而在不依赖外部记忆或多智能体编排的情况下实现持续共同演化，并让 alpha 在未见测试种子和演化窗口之外仍然有效。
四、隐含假设与评价要求
该问题设定隐含假设：交互历史中存在可总结、可迁移的技能；教师条件化于 skills 后的 token 分布能提供有用监督；共享参数不会让教师与学生互相强化错误。评价上还必须避免把具体股票池、时间区间等市场信息通过工具或 prompt 泄露给模型，并要求跨时间窗口、跨种子、样本外验证，否则所谓发现 alpha 可能只是拟合了回测期。

Q2: 有哪些相关研究？

一、公式化 alpha 与传统自动搜索
公式化 alpha 将算子与价格、成交量等市场特征组合为可解释、易部署的表达式。片段引用 Kakushadze（2016）说明这一范式；Engle（1982）对应时变波动；McLean 与 Pontiff（2016）对应 alpha 公开后衰减与拥挤。自动搜索方面，片段提到遗传编程（Zhang et al., 2020）以及直接在公式 token 上做 RL（Yu et al., 2023；Zhu & Zhu, 2025）。论文对这类工作的批评是：它们缺乏语义先验，不能解释回测反馈，搜索空间大。
二、LLM 驱动的 alpha 挖掘
片段显示，现有 LLM 路线包括：用研究与开发型智能体联合优化因子和预测模型；Kou et al.（2024）用多模态智能体提出 alpha 并配合动态加权阶段；AlphaAgent（Tang et al., 2025）把 idea agent 等角色串成链条；另有工作引入复杂度与冗余正则的反馈闭环；QuantaAlpha（Han et al., 2026）在多个研究方向间做轨迹级 mutation/crossover；AlphaPROBE（Guo et al., 2026）在 alpha 空间中导航，片段在此截断。这些工作多依赖冻结的专有 LLM、显式多智能体编排或外部记忆；经验积累在上下文或记忆层，而非参数层。
三、LLM 智能体 RL 与信用分配
现有 LLM 智能体 RL 常用轨迹级结果奖励，适合短程或结果易评的任务，但在长时程、工具调用密集、结果稀疏且带噪的金融环境中，信用分配非常粗。论文因此把问题放到 POMDP 长时程设定下，并引入 token 级稠密监督。
四、自蒸馏与 OPSD 的技术谱系
片段明确引用 SDAR（Lu et al., 2026）作为 OPSD 的直接相关方法：OPSD 想把特权教师监督转成 token 级信任权重（trust weight），同时保持环境驱动的 GRPO 目标不变；COCO-ALPHA 沿用这一思路，把 skills 条件下的教师分布与学生策略之间的差异映射为 token 级权重。GRPO 则作为组相对策略优化器，用组内相对结果构造更新信号。
五、基准与数据
片段提到 ALPHA158（Yang et al., 2020）作为 alpha 演化测试种子集，以及本文构建的 AlphaOPD-3.5k，其中包含 ALPHASFT400 和 ALPHA400。从证据看，本文与相关工作的关键边界是：不再把经验放在外部多智能体或外部记忆里，而是通过共享参数的 alpha-skill researcher 与 OPSD 把经验内化到单模型权重中。

Q3: 论文如何解决这个问题？

一、POMDP 任务建模
论文定义 DSL 中的合法市场变量、横截面算子与组合规则，alpha 因子为符号函数 f，输出因子值 z_f=f(X)，用于预测未来收益。在时刻 t，策略收到市场环境的观测或回测反馈 o_t，维护交互上下文 c_t=(o_0,a_0,o_1,a_1,…,o_t)。动作 a_t 包含策略生成的推理 token 与多次可执行回测工具调用；每个工具调用对应一个 alpha 因子。策略按 a_t∼πθ(·|c_t) 生成动作。一条完整的多轮强耦合轨迹为 τ={(o_t,a_t,r_t)}_{t=0}^{T−1}，任务级结果 R(τ)∈R。论文强调在金融市场中 R(τ) 稀疏、带噪、只在轨迹完成后作为最终任务分数出现；标准目标是 L(θ)=E_{τ∼πθ}[R(τ)]。
二、共享参数的双角色与 alpha-skills
框架中有两个共享参数的角色：alpha mining actor 与 alpha-skill researcher。Researcher 分析并总结 actor 自身与市场交互的历史，把长轨迹压缩为自然语言的、结构性的 alpha-skills；这些 skills 不是外部记忆库条目，而是作为条件信息供模型在 teacher 模式下使用。Actor 与 researcher 共享同一组参数，因此两者在训练中共同演化：actor 产生新轨迹，researcher 从轨迹中提炼 skills，skills 再反哺 actor 的策略。
三、OPSD：把特权监督变成 token 级信任权重
OPSD（on-policy self-distillation）的关键是模型充当自己的教师：给定 alpha-skills 作为特权条件，同一模型生成教师分布；学生策略在常规上下文中行动。论文不把 OPSD 设计成替换 GRPO 的纯模仿损失，而是依据 SDAR 的思路，把教师与学生之间的分布差异映射为 token 级 trust weight，将稠密监督注入策略更新，同时保持环境驱动的 GRPO 目标不变。这是从片段能确认的机制要点；完整损失形式、权重函数及与 GRPO 的组合系数在片段中未给出。这样，轨迹末端稀疏的结果奖励之外，每个 token 也能获得与 skills 一致性的稠密信号，缓解长时程信用分配。
四、GRPO 与因子池复合奖励
GRPO 负责环境结果驱动的策略优化。片段指出，驱动 GRPO 的 episode-level R(τ) 是对一次 rollout 所产生因子池的复合评分；奖励至少显式涉及有效性或覆盖率（片段出现 n_syn、n_deg 等量）以及可控失败 n_fail 的惩罚，其中语法错误和退化因子等可控失败会被计数，同一 rollout 中同类失败重复出现还会重复计数。这使奖励不只奖励预测指标，也惩罚无效、退化或重复失败。
五、共同演化与部署
联合优化时，actor 与 researcher 共享参数并共同更新；researcher 产出的 skills 改善教师监督，教师监督改善 actor，actor 的新轨迹又改善 researcher。部署阶段，论文主张单模型即可工作，不需要 alpha-skill researcher 的多智能体编排，也不需要外部记忆；在算力允许时，推理阶段仍可继续运行 actor–researcher 循环做持续共同演化。片段还指出部署可降低推理成本与能耗。
六、方法层面的隐含假设与缺口
上述机制依赖三个假设：交互历史可被可靠压缩为可迁移 skills；skills 条件下的教师分布确实比学生更接近有效 alpha 策略；共享参数的 self-distillation 不会导致教师与学生共同漂移。论文片段未给出 skills 的具体结构、数量、更新频率、teacher 与 student 的 prompt 差异、OPSD 的完整公式、GRPO 组大小、奖励各分项权重及防坍塌机制；这些是阅读原文时应重点补足的实现细节。

Q4: 论文做了哪些实验？

一、数据集与演化基准
论文构建专家整理的数据集 AlphaOPD-3.5k，包含 ALPHASFT400 与 ALPHA400。ALPHA400 作为 alpha-evolution benchmark：300 个 seed alphas 用于训练，50 个用于验证，50 个用于同分布测试。主结果聚焦 OOD 泛化，并引入 ALPHA158（Yang et al., 2020）作为 alpha 演化测试种子集。片段没有给出 AlphaOPD-3.5k 各子集的完整规模、seed 的筛选标准或数据公开情况。
二、回测环境与时间窗口
回测在多个经典市场环境上进行；主实验聚焦 CSI300 与 CSI500，时间跨度 2023 年 1 月至 2025 年 12 月，覆盖熊市与牛市。用于策略演化的训练市场数据只有 2023-01-01 至 2024-01-01。评估使用两个市场时间窗口：2023-01-01 至 2024-01-01（论文标注为 bearish）与 2024-02-01 至 2025-12-31（包含 bullish），均使用测试划分中的 seed alpha。评估工具或任务 prompt 不向模型披露具体股票池或时间区间，以降低信息泄露。组合构建上，每个调仓周期至多做多市场前 10% 股票，调仓频率为每 5 个交易日。
三、指标
论文使用四个预测力指标：IC、ICIR、RankIC、RankICIR；其中 RankIC 与 RankICIR 衡量 alpha 与后续总收益之间的单调关系，而非线性关系。另用三个组合绩效指标：IR、AER、MDD。片段没有给出 IC、RankIC 或 MDD 的具体数值。
四、模型与基线
主模型 COCO-ALPHA-4B 从 Qwen3-4B-Thinking 训练。基线包括由 Kimi-K3、DeepSeek-V4-Pro 等前沿 LLM 驱动的单 LLM 智能体与多 LLM 智能体框架。摘要称这些基线在窗口外均出现负 AER 与负 IR。片段未给出完整基线清单、各基线工具权限、上下文预算、训练或调优程度和推理成本，因此公平性需要回原文核对。
五、实验设计要点与证据缺口
实验设计的关键控制是：训练只使用 2023 年数据，测试使用未见 seed 和更晚窗口；模型不能从工具或 prompt 获知股票池或时间范围；同时报告预测力指标与组合绩效指标。这使窗口外是否仍可盈利成为核心检验。所给片段未展示消融实验（如去掉 OPSD、去掉 alpha-skill researcher、去掉 GRPO、改变奖励分项）、多随机种子方差、统计显著性、交易成本、滑点、容量假设或实盘结果；正文若包含这些内容，需要另行核查。

Q5: 发现了什么实验现象？

一、窗口内外均保持正收益，但窗口外出现衰减
摘要报告 COCO-ALPHA-4B 在 CSI500 未见测试种子上，演化窗口内 AER 为 0.582；窗口外仍保持 AER 0.407、IR 3.657。若两窗口数值可直接比较，AER 从 0.582 降到 0.407，约下降 30%，说明跨时间窗口的性能衰减确实存在，但没有像基线那样转为负值。
二、前沿 LLM 编排基线在窗口外为负
摘要明确称，由 Kimi-K3、DeepSeek-V4-Pro 等前沿 LLM 驱动的单智能体和多智能体基线均出现负 AER 与负 IR。这一结果的反直觉之处在于：更强的通用前沿模型加多智能体编排，没有转化为跨窗口的稳定 alpha 发现；相反，一个 4B 级、在市场中持续演化的单模型在窗口外保持正收益与高 IR（3.657）。作者据此主张，把市场反馈内化到小模型权重，可能比围绕冻结 LLM 扩展编排更有效。
三、评价协议本身带来的解释
实验刻意不向评估工具或 prompt 披露股票池和时间范围，并使用未见 seed 与更晚窗口。因此结果更像是信息受限条件下的演化能力，而不是记住某段行情。但片段没有给出各基线在窗口内的数值，也没有说明基线是否接受与 COCO-ALPHA 同等的工具调用预算、上下文长度或领域适配，不能仅凭摘要断定差距全部来自方法。
四、奖励与失败模式线索
方法片段显示奖励会统计语法错误、退化因子等可控失败，同一 rollout 中同类重复失败重复计数；这说明作者在实验中关注可控失败和重复无效尝试。片段未给出失败率、退化因子比例、语法错误率、覆盖率或有效性随训练的变化曲线，因此无法判断这些惩罚实际改变了哪些行为。
五、证据缺口
所给片段没有提供 IC、ICIR、RankIC、RankICIR、MDD、不同市场（如 CSI300）的逐项结果，也没有消融实验、学习曲线或跨 seed 方差。因而 OPSD 带来了多少增益、共享参数共同演化是否关键、reward 设计如何影响窗口外稳健性，目前只能看到作者在结论中的总体判断，不能从片段中独立复核。结论还明确承认窗口外稳健性对 reward design 敏感，这是一个值得重视的边界条件。

Q6: 有什么可以进一步探索的点？

一、跨市场与跨资产验证
当前证据集中在中文 A 股，摘要主结果在 CSI500，设置还提到 CSI300，训练窗口仅 2023 年。可进一步测试美股、港股、期货、外汇、加密资产等不同市场结构，以及不同流动性、做空约束和交易制度；同时检验同一 skills 是否能跨市场迁移，还是只适配 A 股横截面因子。
二、从回测到可交易：成本、容量与风险约束
片段未说明是否计入佣金、印花税、滑点、冲击成本、停牌、涨跌停、容量与借券成本。后续应做成本敏感性与容量分析，加入换手率约束、行业与风格中性、最大回撤约束、风险预算和组合优化，并比较不同调仓频率与 top-k 选择。只有扣除真实成本后的净 AER 与 IR 才能判断可部署性。
三、持续学习与非平稳性
论文的核心是 continual co-evolution，但训练只覆盖 2023 年，窗口外测试固定。可研究在线或增量更新、概念漂移检测、regime-aware skills、灾难性遗忘控制、经验回放与参数隔离，以及持续更新后 alpha 拥挤和衰减如何演化。还需考察推理阶段继续共同演化的收益、稳定性和算力成本。
四、OPSD 与共同演化的理论与机制
需要回答：教师与学生分布差异为何能作为可靠的 token 级信用分配信号；trust weight 是否会放大教师错误；共享参数是否导致 self-confirmation bias、模式坍塌或奖励黑客；skills 的自然语言表示是否会幻觉。可探索技能验证器、反事实技能、技能压缩与去重、教师与学生分歧校准、课程式或不确定性感知的权重，以及收敛性和稳定性分析。
五、奖励设计与评价基准
结论承认窗口外稳健性对 reward design 敏感。可系统研究预测指标、IC 与 RankIC、组合 AER 与 IR 与 MDD、换手、多样性、复杂度、失败惩罚之间的权衡，避免对某一回测期过拟合。还应建立标准化 benchmark：统一 DSL、数据切分、信息隐藏、baseline 工具权限、交易成本和多 seed 统计，报告置信区间与显著性。
六、可解释性与风险治理
自然语言 alpha-skills 若可审计，可能帮助研究员理解模型学到的市场结构；但也可能生成似是而非的金融叙事。需要研究技能的因果效度、可验证性、来源追踪、对抗性市场环境下的鲁棒性，以及模型在极端行情中的失效模式。
七、跨领域迁移
该框架的抽象结构——DSL 中的符号假设生成、环境反馈、历史总结为技能、技能条件教师、OPSD 与结果 RL——可迁移到材料筛选、基因调控网络推断、化学反应路径发现等 AI-for-science 场景。这是推测性方向；迁移时需要处理领域不同的验证成本、噪声结构和安全约束。

Q7: 总结一下论文的主要内容

一、论证主线：从 alpha 衰减到经验内化
论文的起点是 alpha mining 的实际矛盾：金融 alpha 需要可解释的公式化表达，但候选空间组合爆炸，市场又具有高维、时变波动、重尾和低信噪比；更关键的是 alpha 会随着公开和拥挤而衰减，因此必须持续发现并保持样本外有效。现有自动搜索——遗传编程和基于公式 token 的 RL——缺乏语义先验，不能解释回测反馈；LLM 多智能体方法虽然引入金融知识，却往往围绕冻结的专有模型做编排，把经验放在外部记忆而非参数中；单智能体 RL 又只得到稀疏的轨迹级奖励，无法在长时程交互中精细分配信用。
二、技术主线：POMDP、技能研究者与 OPSD
COCO-ALPHA 把 alpha mining 形式化为部分可观测马尔可夫决策过程下的长时程 agentic RL。策略在每轮接收回测反馈，输出推理 token 与多个可执行回测工具调用，每个工具调用对应一个 alpha 因子；完整轨迹包含多轮强耦合交互，最终只得到稀疏、带噪的任务级结果 R(τ)。框架让 alpha mining actor 与 alpha-skill researcher 共享参数：researcher 分析 actor 自身的市场交互历史，将其总结为自然语言的、结构性的 alpha-skills；条件于这些 skills，同一模型充当 teacher，通过 on-policy self-distillation 提供 token 级稠密监督。OPSD 的核心不是替换 GRPO，而是把教师与学生的分布差异映射成 token 级 trust weight，在保持环境驱动 GRPO 目标的同时注入稠密信号。GRPO 使用的奖励是对一次 rollout 中因子池的复合评分，并显式惩罚语法错误、退化因子和重复失败。两者共同优化，使 actor 与 researcher 持续共同演化；部署时则不需要 researcher 或外部记忆，且在算力充足时可继续运行共同演化循环。
三、实验主线：未见 seed 与跨窗口检验
实验使用专家整理的 AlphaOPD-3.5k，包含 ALPHASFT400 与 ALPHA400；ALPHA400 的 300 个 seed 用于训练、50 个用于验证、50 个用于同分布测试，主结果聚焦 OOD，并使用 ALPHA158 作为演化测试种子集。回测覆盖 CSI300 与 CSI500、2023 年 1 月至 2025 年 12 月；训练只使用 2023-01-01 至 2024-01-01，评估使用 2023-01-01 至 2024-01-01 与 2024-02-01 至 2025-12-31 两个窗口。评估工具与 prompt 不披露股票池或时间范围；每个调仓周期至多做多前 10% 股票，每 5 个交易日调仓。指标包括 IC、ICIR、RankIC、RankICIR、IR、AER 与 MDD。
四、主要发现与作者结论
基于 Qwen3-4B-Thinking 的 COCO-ALPHA-4B 在 CSI500 未见测试种子上取得演化窗口内 AER 0.582，窗口外 AER 0.407、IR 3.657；摘要称由 Kimi-K3、DeepSeek-V4-Pro 等前沿 LLM 驱动的单智能体与多智能体基线均为负 AER 和 IR。作者据此论证：把市场反馈内化到小模型权重，可能比围绕冻结 LLM 扩展多智能体编排更有效，并能减少部署推理成本与能耗。
五、边界与证据缺口
论文自述的局限包括：评估限于中文 A 股市场，窗口外稳健性对 reward design 敏感。所给片段还没有展示完整消融、统计显著性、交易成本与容量假设、技能表示细节及 OPSD 完整公式；这些缺口会影响对增益来源和实盘可用性的判断。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：直接命中 agent 方向：论文把工具调用、长时程交互、POMDP、轨迹级结果奖励、token 级信用分配和持续学习放在同一个 agentic RL 框架中，适合关注 LLM 智能体训练与部署形态的读者。

## 基本信息

- 作者：Gaochen Wu, Yuehan Jin, Junhui Liu, Dingbin Huang, Hengyu Zhang, Yu Lei, Min Yang
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.LG, cs.AI, cs.CE, cs.CL
- 日期：2026-12-14
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.23219v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了 51 个 PDF 语义检索片段及其字段证据锚点，并对摘要、引言、方法、结果和结论中未出现的公式、消融与数值保留了缺口标注。
