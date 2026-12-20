---
user_id: "cheng tan"
paper_id: 24966
arxiv_id: "2612.22634v1"
title: "AS1Bench: Evaluating System-One Decisions Across the Agent Lifecycle"
publish_date: "2026-12-14"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.22634v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.22634v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-19T23:02:18"
---
# AS1Bench: Evaluating System-One Decisions Across the Agent Lifecycle

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：agent evaluation · system-one decision · agent lifecycle · benchmark

## 一句话总结

AS1Bench 是面向智能体全生命周期的 System-One 局部决策基准，用统一接口覆盖 8 个领域、80 个任务、15,696 条文本决策项，并评估 18 个决策模型，揭示长轨迹完成验证、多步失败定位与反思触发是核心瓶颈。

## 摘要

> Agentic systems make numerous local decisions throughout execution, such as skill selection, memory relevance, rubric grading, response verification, and safety checks. The rise of System-One decision models opens new opportunities for agents in both efficiency and effectiveness, but an agent-native benchmark spanning this entire lifecycle is missing. We present AS1Bench, a benchmark organized around the agent lifecycle with a common interface. The benchmark contains 15,696 text items across 8 domains and 80 tasks, with each item typed as categorical selection, binary judgment, or ordinal scoring. The tasks are adapted from established benchmarks, generated from programmatic rules, or extracted from agent trajectories and open-environment rollouts. For dataset quality control, we use two frontier language models to verify items through unanimous agreement, enforcing three-way agreement with reference labels where available. We evaluate 18 open-weight and proprietary decision models, with aggregate accuracy ranging from 44.3% to 76.2% with substantial headroom across both open and proprietary systems. Seventeen of the 18 decision models score lower on agent-native items than on adapted items, with the gap concentrated in long-trajectory completion verification. Multi-step failure localization and execution reflection triggering also remain key bottlenecks. At four matched parameter scales from 2B to 27B, the strongest dedicated decision model exceeds the corresponding direct-output Qwen3.5 judge by 6.0-8.3 percentage points. We release the benchmark, predictions, and scoring code to support evaluation of System-One models for agents.

Q1: 这篇论文试图解决什么问题？

一、核心问题不是“智能体能不能完成任务”，而是“智能体在生命周期中做出的局部判断是否可靠、失败由哪一类局部判断触发”。论文指出，现代智能体会在规划、执行、完成三个阶段做大量局部决策：检索记忆、评估证据相关性、选择工具/技能、执行安全约束、解释环境观察、过滤噪声反馈、触发反思、给输出评分、验证 rubric、归因失败。端到端任务分数把规划、执行和轨迹漂移纠缠在一起，无法定位是哪一个组件决策导致失败；长程交互中，局部看似合理的判断序列仍可能因单点错误传播而整体脱轨。
二、论文要补的空白是“覆盖完整 agent lifecycle 的 agent-native benchmark”。摘要明确说，System-One 决策模型的兴起同时带来效率与效果机会，但缺少跨越整个生命周期的 agent-native 基准；因此需要一个隔离组件决策、又能统一比较 heterogeneous 决策类型的评测层。
三、问题之所以难，在于生命周期决策的异质性：输出可能是类别选择、二元判断或有序评分；输入可能是单条 passage、候选记忆、工具清单、业务规则、对话/轨迹片段、执行记录或待评输出；评价标准可能是 exact match、偏好选择、安全拒绝、操作结果分类、失败归因或 rubric 合规。若没有共同接口，跨领域比较就会被接口差异而不是能力差异主导。
四、第二层问题是基准构造与质量控制。论文使用“既有基准改写 + 程序化规则生成 + 轨迹/开放环境 rollout 抽取”三种来源，并用两个前沿语言模型一致同意、参考标签三方一致来做筛选。这里隐含的假设是：两个模型的共同判断可以作为可靠标签代理；但一致同意也可能筛掉模型分歧大的高难条目，且“有参考标签时才三方一致”意味着不同子集的监督强度并不相同。
五、第三层问题是排名与指标的稳健性。论文特意同时报告 item-weighted aggregate、domain-macro equal weight、task-macro chance-corrected accuracy，并做 McNemar 检验。片段显示：按条目加权 Piccolo-27B 领先 WeMM-JEV 0.6 个百分点；按领域等权 WeMM-JEV 反超 77.6% 对 77.4%；任务宏平均 chance-corrected 下 AutoTrust-Decider-Pro-27B 也超过 Piccolo-27B。这说明“谁是第一名”高度依赖加权单位，基准必须把指标选择当作研究结论的一部分，而不是只给一个总榜。
六、第四层问题是 agent-native 与 adapted 的差异。摘要说 17/18 个模型在 agent-native 条目上低于 adapted 条目，差距集中在长轨迹完成验证；这意味着从公开基准改写的题，未必能代表真实轨迹中的决策难度。若只测 adapted 题，可能系统性高估模型在真实 agent 运行中的完成验证能力。
七、第五层问题是专用决策模型与通用直接输出 judge 的取舍。论文在四个匹配参数规模上比较“最强专用决策模型”与对应 direct-output Qwen3.5 judge，专用模型总体高 6.0–8.3 个百分点；但结论片段又指出，开启 CoT 的 Qwen3.5-27B 在 Relevance、Rules 上领先，直接 judge 在 response quality（尤其 preference selection）上领先，而专用模型在 Trace scoring、Rubrics、Skill 上保留优势。因此论文要解决的不是简单的“专用模型是否更好”，而是“在哪些生命周期环节、以何种推理预算与接口形式，专用模型更合适”。
八、论文的边界也应在问题定义中看清：它评的是局部决策，不是完整 agent 的端到端成功率；它不覆盖部署中所有决策（规划、观察中的间接 prompt injection、恢复动作选择、从已完成任务学习等未测或仅部分覆盖），且为纯文本。因而它诊断的是“组件决策能力”，不能直接替代对完整 agent 系统的系统性评估。

Q2: 有哪些相关研究？

说明：所给材料没有包含 Related Work 正文，以下只能依据 Introduction、Results、Conclusion 中的引用锚点和对比对象定位相邻研究；参考文献编号 [84]、[13,41]、[19,97] 的书目信息在片段中不可见，不能据此还原具体论文名。
一、端到端 agent 基准与任务成功率评估。论文的出发点是，已有 agent 评估通常给一个端到端任务分数，难以区分规划、执行和轨迹漂移。片段提到 τ² 的 telecom、airline、retail 等完成类任务，并将它们作为 agent-native 条目来源之一；τ² 完成任务的子集也是“agent-native vs adapted”差距集中的位置。与这类 benchmark 相比，AS1Bench 不评完整任务是否完成，而是把生命周期中的局部判断拆成可 exact-match 的条目。
二、LLM-as-a-judge / direct-output judge。论文把“专用决策模型”与“直接输出 Qwen3.5 judge”在 2B–27B 四个匹配规模上比较，并区分 direct-output 与开启 CoT 的 judge。相关研究轴包括：通用语言模型作为评分器、偏好选择、rubric grading、response verification 和 safety judgment。片段显示直接 judge 在 response quality、尤其 preference selection 上有优势，而在 Trace scoring、Rubrics、Skill 上专用模型更强，说明相邻工作的核心争议不是“judge 是否可用”，而是“judge 在哪些决策族上可靠、需要多少推理预算、是否应专门化”。
三、System-One 决策接口与专用决策模型。论文称其遵循 System-One decision interface [84]；从摘要和结果看，“System-One”在这里更接近生命周期中频繁发生的局部、快速、格式明确的决策，而不是对认知系统的机制证明。相邻模型族包括 Piccolo、WeMM-JEV、AutoTrust-Decider-Pro、Jev-1.13.0、Laya-421M、Open-Jev-2B 等，另有 Qwen3.5 judge 作为通用对照。片段中的“dedicated decision model”与“direct-output/CoT judge”构成主要的范式竞争。
四、agent memory、skill routing、rules 与 safety 的组件评估。论文把生命周期拆为 Memory、Relevance、Skill、Rules、Safety、Trace scoring 以及 Rubrics/response 相关域。相邻研究轴包括：记忆写入/检索/选择/评估，passage relevance judgment，tool need/routing/sufficiency/trust，业务规则应用，moderation/command/refusal 安全判断。片段特别提到 Safety 需要“拒绝不安全请求但不过度拒绝安全请求”，说明安全评估不仅是拒答率，还包含 over-refusal 的权衡。
五、benchmark 质量控制与合成/改写数据。AS1Bench 的条目来自 adapted benchmarks、程序化规则生成、智能体轨迹与开放环境 rollout。相邻方法学问题包括：LLM 生成/筛选数据的标签可靠性、reference label 与模型判断的三方一致、以及合成数据对 benchmark 生态效度的影响。论文用两个前沿语言模型的一致同意做质量控制；这在相邻工作中接近“多模型 consensus filtering”，但片段没有说明是否有人工仲裁。
六、污染与来源敏感性分析。结果片段报告：移除与其他 suite 共享的四个 tool 任务后，与完整排名的 Spearman ρ=0.99；移除 13 个带有 upstream training examples 的任务后 ρ=0.98。这说明相邻研究对 benchmark contamination、训练集重叠和任务共享非常敏感；AS1Bench 把“adapted 任务可能被上游训练覆盖”作为鲁棒性检查的一部分。
七、指标与统计比较。论文使用 paired McNemar test、item-weighted aggregate、domain-macro equal weight、task-macro chance-corrected accuracy，并报告延迟与稀疏/稠密模型比较。相邻的 evaluation methodology 研究关注的是：当领域规模不均衡（五个领域占 91%）且任务粒度差异很大时，单一条目加权排名会否被大类任务支配；AS1Bench 的结果表明答案是会。

Q3: 论文如何解决这个问题？

一、总体设计：把 agent lifecycle 中的局部决策抽出来，做成统一接口的决策基准。AS1Bench 覆盖 8 个领域、80 个任务、15,696 条文本条目；每条条目被标注为 categorical selection、binary judgment 或 ordinal scoring，并在共同接口下做 exact-match 评估。条目 metadata 包含 source、task、capability family、language 与 output primitive，便于按生命周期阶段、来源和能力族切片。
二、领域组织。片段可确认六个领域的条目数与任务类型：Memory 3,440 条（21.9%，write/retrieve/select/evaluate）；Relevance 223 条（1.4%，passage relevance judgment）；Skill 2,602 条（16.6%，tool need/routing/sufficiency/trust）；Rules 329 条（2.1%，business-policy application）；Safety 2,411 条（15.4%，moderation/commands/refusal）；Trace scoring 3,920 条（25.0%，operations/completion/attribution）。六域合计 12,925 条，剩余 2,771 条（约 17.7%）属于另外两个领域；结合摘要与结论，这两个领域涉及 Rubrics 与 response verification/response quality，但给定片段没有完整显示其确切域名和条目数。Trace scoring 内部跨多个 execution checkpoint，但每条仍只归入一个 primary domain。
三、条目来源。论文明确三条互补来源：第一，把 established benchmarks 改写成显式决策题；第二，按程序化规则生成；第三，从 agent trajectories 与 open-environment rollouts 中抽取。这样做的意图是同时获得可控制标签、可扩展覆盖和 agent-native 分布。片段提到 benchmark 为 bilingual，其中英文 14,786 条；按总数反推其余约 910 条应为中文，但原句后半被截断，需回原文确认。
四、质量控制。论文用两个 frontier language models 对条目做一致同意验证；在有 reference labels 的地方，要求模型判断与参考标签形成三方一致。这个设计把“模型共识”和“参考标签”结合，但仍属于 LLM-assisted QC，不等同于人工逐条仲裁；片段未见人工 adjudication、标注者一致性统计或失败样例处理细节。
五、评估协议。论文评估 18 个 open-weight 与 proprietary decision models；总体指标是 accuracy，同时报告 domain-macro equal-weight accuracy 与 task-macro chance-corrected accuracy，并用 paired McNemar test 做头部模型显著性比较。还比较四个匹配参数规模（2B–27B）下最强专用决策模型与对应 direct-output Qwen3.5 judge；另设 CoT 条件、稀疏/稠密模型效率比较、延迟比较，以及移除共享 tool 任务/上游训练覆盖任务后的排名稳健性检查。
六、接口与运行约束。片段说明 decision runner 把每个问题限制在 400 字符、每个候选限制在 100 字符，这会缩短 Memory 任务中的 criteria，并限制候选文本长度。该约束可能是为了统一接口和控制成本，但它同时也是重要的构念效度风险：不同模型看到的文本量被截断，Memory 等域的难度可能被重新定义。
七、发布物。作者发布 benchmark、direct predictions、decision-model probabilities 与 scoring code，目标是支持 component-level evaluation 与后续复现。摘要称发布 benchmark、predictions 和 scoring code；结论补充 decision-model probabilities。
八、方法上的取舍。AS1Bench 的优点是统一接口、输出原语明确、领域覆盖广、来源多样、指标稳健性分析充分；代价是条目被压缩成局部选择题/判断/评分，可能丢掉完整轨迹中的上下文依赖和开放式决策的细微差别。该取舍是否合理，取决于研究目标是“诊断组件能力”还是“预测完整 agent 成功率”；论文明确选择前者。

Q4: 论文做了哪些实验？

一、基准构成实验。论文统计 15,696 条、8 个领域、80 个任务、3 种输出原语，并报告各领域条目数与占比（Table 1 片段）。已知六域为 Memory 3,440、Relevance 223、Skill 2,602、Rules 329、Safety 2,411、Trace scoring 3,920；另外两域涉及 Rubrics 与 response 相关能力。五个领域占全部条目的 91%，因此论文并行报告 item-weighted aggregate 与 domain-macro equal-weight accuracy。基准为 bilingual，英文 14,786 条。
二、模型主实验。评估 18 个开放权重与专有决策模型，总体准确率 44.3%–76.2%（Table 2）。头部比较使用 paired McNemar test：Piccolo-27B 领先 WeMM-JEV 0.6 个百分点（p=0.03）；二者均显著高于 AutoTrust-Decider-Pro-27B 与 Jev-1.13.0（p<0.001）。差异分解显示，Piccolo-27B 在 Trace scoring 上多答对 187 题，WeMM-JEV 在其余七个领域合计多答对 98 题。
三、规模、延迟与稀疏性实验。准确率前沿从 Laya-421M 经 Open-Jev-2B 延伸到 Piccolo 系列（Figure 2）。4B dense tier 内部准确率跨度 8.5 个百分点。AutoTrust-Decider-Pro-35B 是稀疏模型，每 token 激活约 3B 参数，得分 65.9%，与最佳 dense 4B 模型持平；其 dense 27B sibling 达 72.6%。在 dedicated-GPU 对比中，稀疏模型还快于 dense sibling（Appendix D, Figure 4）。
四、指标敏感性实验。五个领域占 91% 条目。按领域等权，WeMM-JEV 以 77.6% 对 77.4% 略超 Piccolo-27B；按 task-macro chance-corrected accuracy，WeMM-JEV 与 AutoTrust-Decider-Pro-27B 均排在 Piccolo-27B 之前（Appendix Table 20）。该分析把“大类任务主导总榜”与“小任务等权后排名变化”显式暴露出来。
五、agent-native 与 adapted 对比。摘要把 17/18 个模型在 agent-native 条目上低于 adapted 条目作为核心发现，并指出差距集中在长轨迹完成验证。片段标题还出现“Full-trajectory completion and label collapse”，说明实验专门检查了完整轨迹完成类任务及其标签分布/多数类塌缩问题；但给定片段不足以还原完整分析。
六、τ² 完成类任务实验。在 τ² telecom 上，WeMM-JEV 达 67.0%，高于 53.6% 的 majority baseline；在 airline 与 retail 上，片段写作“no decision model beats the…”，按上下文最可能指 majority baseline，但原句被截断，需回原文确认。该结果构成重要的负结果/边界条件：并非所有 agent-native 完成验证任务都能被当前决策模型超过多数类基线。
七、专用决策模型 vs direct-output judge。四个匹配参数规模（2B–27B）上，最强专用决策模型比对应 direct-output Qwen3.5 judge 总体高 6.0–8.3 个百分点。结论片段补充：开启 CoT 的 Qwen3.5-27B 在 Relevance 与 Rules 上领先；专用模型在 Trace scoring、Rubrics、Skill 上仍有优势；direct judges 在 response quality、尤其 preference selection 上领先。这说明比较结果依赖是否给通用 judge 推理预算和具体领域。
八、污染与任务共享稳健性。移除与其他 suite 共享的四个 tool 任务后，排名与完整排名的 Spearman ρ=0.99；移除 13 个带有 upstream training examples 的任务后，ρ=0.98（Appendix Table 11）。这支持“头部排名对这两类来源扰动不敏感”，但不等于逐条去污染或证明所有任务都无训练重叠。
九、效率与范围实验。论文比较 latency、稠密/稀疏模型、不同参数规模；同时声明 concurrent throughput、repeated-run variance、multimodal inputs 不在本次评估范围内。Appendix Table 16 被片段引用于质量/覆盖相关统计，但具体内容不可见。

Q5: 发现了什么实验现象？

一、总体能力仍有明显 headroom。18 个模型总体准确率 44.3%–76.2%，说明即使最强模型也远未饱和；开放权重与专有系统都存在提升空间。头部差距很小：Piccolo-27B 仅领先 WeMM-JEV 0.6 个百分点（p=0.03），而两者对第三、第四名有更强显著性（p<0.001），呈现“双头部 + 长尾”格局。
二、聚合排名掩盖领域专业化，且与指标选择强耦合。五个领域占 91% 条目；条目加权下 Piccolo-27B 第一，但领域等权下 WeMM-JEV 以 77.6% 对 77.4% 反超；task-macro chance-corrected 下 WeMM-JEV 与 AutoTrust-Decider-Pro-27B 又排在 Piccolo-27B 之前。WeMM-JEV 在 Skill、Safety、Rubrics 领先，Piccolo-27B 在最大的 Trace scoring 上领先 4.8 个百分点。头部差异主要集中在 Trace scoring：Piccolo-27B 多答对 187 题，WeMM-JEV 在其余七域合计多答对 98 题。因此“谁第一”取决于把哪类任务、哪种粒度当单位，不能只看总准确率。
三、agent-native 条目系统性更难。17/18 个模型在 agent-native 条目上低于 adapted 条目，说明从公开基准改写的题不能代表真实轨迹决策难度；且差距集中在长轨迹完成验证，而不是均匀分布在所有领域。这是论文最重要的诊断性现象之一：模型可能在短题/改写题上表现尚可，但在需要阅读长执行轨迹、判断完整任务是否完成时明显退化。
四、长轨迹完成验证存在标签塌缩与多数类基线问题。片段小标题明确写“Full-trajectory completion and label collapse”；在 τ² telecom 上 WeMM-JEV 67.0% 对 53.6% majority baseline，但在 airline/retail 上“没有决策模型超过……”（按上下文应为 majority baseline，原句截断待核）。合理推断：部分完成判断任务的标签分布高度偏斜，模型可能通过预测多数类取得看似不低的分数；这会同时压低“难度信号”和“模型区分度”。具体标签比例与塌缩机制需回原文确认。
五、多步失败定位与执行反思触发仍是瓶颈。摘要和结论把这两项列为关键瓶颈；结合 Trace scoring 的 operations/completion/attribution 任务，可以合理推断：模型更擅长单步操作结果分类或局部规则判断，不擅长跨多个执行检查点定位“哪一步开始错”、也不擅长判断何时应触发反思。给定片段没有给出这两项的分领域数值，需查附录。
六、专用决策模型并非全面胜出，通用 judge 在部分决策族有优势。总体和四个匹配规模上，最强专用决策模型高于 direct-output Qwen3.5 judge 6.0–8.3 个百分点；但开启 CoT 的 Qwen3.5-27B 在 Relevance、Rules 上领先，direct judges 在 response quality（尤其 preference selection）上领先，专用模型在 Trace scoring、Rubrics、Skill 上保留优势。这揭示了一个反直觉的 trade-off：专用化提高总体效率/准确率，但通用模型在需要更丰富语义判断或推理预算的任务上可能反超。
七、参数规模不是唯一决定因素。4B dense tier 内准确率跨度 8.5 个百分点；稀疏 AutoTrust-Decider-Pro-35B 每 token 仅激活约 3B 参数，得分 65.9%，与最佳 dense 4B 持平，并在 dedicated-GPU 比较中快于 dense 27B sibling。其 dense 27B sibling 达到 72.6%。这说明模型架构、稀疏激活和训练配方对“决策专长”影响很大，不能只按总参数量排序。
八、排名对共享任务和训练覆盖扰动较稳健，但对指标不稳健。移除四个共享 tool 任务后 ρ=0.99，移除 13 个带 upstream training examples 的任务后 ρ=0.98；这说明头部排序不是由少数共享/疑似污染任务单独驱动。然而，同一批模型在 item-weighted、domain-macro、task-macro chance-corrected 下会换位，说明“稳健”只针对特定排名定义，不能外推为所有评价方式都稳定。
九、负结果和边界条件值得关注。airline/retail 上没有决策模型超过可能的 majority baseline，提示某些长轨迹完成验证任务可能接近标签塌缩或超出当前模型能力；如果 majority baseline 本身很高，accuracy 就不是好的区分指标，需要 balanced accuracy、per-class recall、MCC 或 chance-corrected 指标。片段没有说明这些任务是否同时报告了上述指标，需回原文核对。
十、评测范围有明确缺口。concurrent throughput、repeated-run variance、multimodal inputs 未纳入；planning、间接 prompt injection、recovery-action selection、从完成任务学习等部署决策未测或仅部分代表。因此实验现象主要适用于文本型、局部、单步或短轨迹式决策，而不是完整部署 agent 的端到端可靠性。

Q6: 有什么可以进一步探索的点？

一、补齐生命周期覆盖。论文明确列出尚未覆盖或仅部分覆盖的决策：规划、观察中的间接 prompt injection、恢复动作选择、从已完成任务中学习；此外还缺 multimodal input。后续可以构造这些环节的 agent-native 条目，并保留与 AS1Bench 共同接口的兼容性，形成真正的全生命周期评测。
二、把“局部决策准确率”连接到“端到端 agent 成功率”。当前基准隔离了组件决策，但尚未证明局部决策分数能预测完整任务成功率。后续可做干预实验：在同一 agent 上替换/扰动某一类局部决策，测量错误传播、恢复行为和最终成功率；也可估计局部准确率对端到端结果的因果边际贡献。
三、深入研究长轨迹完成验证与标签塌缩。既然 17/18 模型在 agent-native 条目落后且差距集中在长轨迹完成验证，后续应分析：轨迹长度、候选动作数、完成判定标准、标签分布、多数类比例、错误类型（提前结束、漏判失败、误判成功等）。需要报告 balanced accuracy、per-class recall、MCC、chance-corrected 指标，并给出标签塌缩的检测与缓解方法。
四、多步失败定位与反思触发。可把“失败定位”从单条分类扩展为跨检查点的序列标注/因果归因任务；把“是否触发反思”做成带成本的最优停止/干预问题，研究误触发、漏触发和触发时机对下游任务的影响。也可探索校准置信度、主动询问、回滚和重新规划。
五、专用决策模型 vs 通用 judge 的混合路由。当前结果显示专用模型总体更强，但 CoT Qwen3.5-27B 在 Relevance/Rules 上领先，direct judge 在 response quality/preference 上领先。后续可研究：按领域/难度/不确定性路由到不同模型；用专用小模型做快速筛选、通用大模型做困难复核；以及推理预算与延迟的 Pareto 前沿。
六、效率与部署约束。论文只报告部分 latency 与 dedicated-GPU 比较，concurrent throughput、repeated-run variance 未测。后续应做端到端 serving 评估：批处理、并发、显存、能耗、尾部延迟、模型切换成本；特别关注稀疏 MoE 在真实 agent loop 中的吞吐收益是否能抵消调度与通信成本。
七、质量控制与 benchmark 治理。当前 QC 依赖两个前沿语言模型一致同意，并在有参考标签时三方一致。后续可加入人工仲裁、标注者间一致性、分歧样本审计、对抗性/去偏采样，以及“模型共识是否偏向简单题”的分析。还应公开标签分布、多数类基线、条目级来源和污染检查，支持动态更新与版本化。
八、跨语言与跨文化规则应用。基准为双语但英文占 14,786/15,696（约 94.2%），中文条目约 910 条（据总数反推，待原文确认）。后续可扩展多语言、多地区 business rules、安全规范与 refusal 文化差异，检验模型是否在非英语规则应用和 over-refusal 上退化。
九、与 AI-for-Science / 科学智能体的交叉（延伸推测）。AS1Bench 是通用文本 agent 决策基准，不含生物医学专属任务；但 Memory、Relevance、Skill、Rules、Safety、Trace scoring 这些能力族可迁移到科学工作流，例如实验记录检索、证据相关性、工具/仪器选择、安全协议、实验失败归因。后续可构造科学域 rubric 和轨迹完成验证任务，但需要领域专家参与标签与安全边界设计。
十、指标标准化与排行榜设计。既然 item-weighted、domain-macro、task-macro chance-corrected 会改变头部排序，后续 benchmark 应默认同时报告多指标、置信区间、配对显著性、每域样本量与多数类基线；并明确“排行榜第一”对应哪种决策效用。对 ordinal scoring，还应补充校准误差、排序相关性或代价敏感指标，而不仅是 exact match（合理推断）。

Q7: 总结一下论文的主要内容

论文的主线是：智能体在生命周期中做大量局部决策，端到端任务分数无法定位失败组件，因此需要一个覆盖规划、执行、完成全过程、统一接口的 agent-native 基准，系统评估 System-One 决策模型。
一、问题与动机。作者指出，规划阶段会检索记忆、评估证据相关性、选择工具/技能、执行安全约束；执行阶段会解释环境观察、过滤噪声反馈、触发反思；完成阶段会评分输出、验证 rubric、归因失败。局部决策通常被认为支撑有效执行，但长程交互中单点错误会传播并导致轨迹脱轨。端到端分数把规划、执行和轨迹漂移混在一起，不能回答“哪个组件决策失败”。
二、基准构造。AS1Bench 含 15,696 条文本条目、8 个领域、80 个任务、3 种输出原语（categorical selection、binary judgment、ordinal scoring），用共同接口和 exact-match 评测。片段可确认六个领域：Memory 3,440 条、Relevance 223 条、Skill 2,602 条、Rules 329 条、Safety 2,411 条、Trace scoring 3,920 条；剩余 2,771 条属于 Rubrics 与 response 相关域（具体域名与条目数在片段中不完整）。条目 metadata 记录 source、task、capability family、language 与 output primitive，支持按生命周期阶段切片。基准为双语，英文 14,786 条。
三、条目来源与 QC。条目来自三条路径：改写 established benchmarks、程序化规则生成、从 agent trajectories 与 open-environment rollouts 抽取。质量控制使用两个前沿语言模型做一致同意验证，并在有参考标签时要求三方一致。论文没有在给定片段中说明人工仲裁、标注者一致性或失败条目处理，这是需要回原文确认的缺口。
四、评估协议。论文评估 18 个开放权重与专有决策模型，总体准确率 44.3%–76.2%。除条目加权总准确率外，还报告 domain-macro equal-weight、task-macro chance-corrected accuracy，并用 paired McNemar test 比较头部模型；同时分析参数规模、稠密/稀疏架构、延迟，以及四个匹配规模（2B–27B）下专用决策模型 vs 直接输出 Qwen3.5 judge。另做共享 tool 任务移除与 13 个上游训练覆盖任务移除的排名稳健性检查。
五、主要结果。18 个模型总体准确率 44.3%–76.2%，仍有明显提升空间。Piccolo-27B 以 0.6 个百分点领先 WeMM-JEV（p=0.03），二者显著高于 AutoTrust-Decider-Pro-27B 与 Jev-1.13.0（p<0.001）。但按领域等权 WeMM-JEV 以 77.6% 对 77.4% 反超；按 task-macro chance-corrected，WeMM-JEV 与 AutoTrust-Decider-Pro-27B 均超过 Piccolo-27B。头部差异集中在 Trace scoring：Piccolo-27B 多答对 187 题，WeMM-JEV 在其余七域合计多答对 98 题；WeMM-JEV 在 Skill、Safety、Rubrics 领先，Piccolo-27B 在 Trace scoring 上高 4.8 个百分点。
六、agent-native vs adapted。摘要的核心发现是 17/18 个模型在 agent-native 条目上低于 adapted 条目，差距集中在长轨迹完成验证；多步失败定位与执行反思触发仍是瓶颈。片段还出现“Full-trajectory completion and label collapse”，提示部分完成判断任务可能存在标签塌缩/多数类偏斜。τ² telecom 上 WeMM-JEV 达 67.0%，高于 53.6% majority baseline；airline/retail 上片段称没有决策模型超过（按上下文可能是 majority baseline，原句截断）。
七、专用模型与 judge。四个匹配参数规模下，最强专用决策模型比对应 direct-output Qwen3.5 judge 总体高 6.0–8.3 个百分点；但开启 CoT 的 Qwen3.5-27B 在 Relevance、Rules 上领先，direct judges 在 response quality（尤其 preference selection）上领先，专用模型在 Trace scoring、Rubrics、Skill 上保留优势。规模与架构方面，4B dense tier 内准确率跨 8.5 个百分点；AutoTrust-Decider-Pro-35B 稀疏激活约 3B/token、得分 65.9%，与最佳 dense 4B 持平，且在 dedicated-GPU 比较中快于 dense 27B sibling；其 dense 27B sibling 达 72.6%。
八、稳健性与限制。移除四个共享 tool 任务后的排名相关 ρ=0.99；移除 13 个带 upstream training examples 的任务后 ρ=0.98，说明头部排名对这两类扰动较稳健，但不等价于逐条去污染。主要限制包括：不覆盖规划、间接 prompt injection、恢复动作选择、从完成任务学习；纯文本、无多模态；decision runner 截断问题 400 字符、候选 100 字符，可能缩短 Memory criteria；QC 依赖 LLM 共识；标签塌缩与 majority baseline 问题；指标选择改变排名；18 个模型与部分延迟/吞吐评估范围有限。
九、贡献与定位。作者发布 benchmark、direct predictions、decision-model probabilities 与 scoring code，目标是支持组件级评测。论文的贡献不在于提出一个新的端到端 agent，而在于把 agent 生命周期拆成可比较的局部决策题，并用多来源、统一接口、多指标与污染敏感性分析来诊断模型能力结构。其最大信息量在于：强工具路由/规则应用与弱的失败定位/长轨迹完成验证并存；专用决策模型总体优于直接 judge，但并非在所有决策族上都优于带 CoT 的通用模型。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与用户画像中的 agent 方向直接重合：论文关注智能体局部决策、长轨迹完成验证、失败定位与反思触发，而不是泛化的端到端任务分数。

## 基本信息

- 作者：Zifei Shan, Yao Zhou, Haolin Yan, Dahai Peng, Lifan Zhao, Jizhan Fang, Qian Chen
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.AI, cs.CL
- 日期：2026-12-14
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.22634v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 PDF 语义检索命中的 62 个证据片段（主要来自 Introduction、Results、Conclusion），并与 heuristic_draft 交叉核对；对未在片段中完整出现的 Related Work 书目、第八领域名称及部分实验数值标注了证据缺口。
