---
user_id: "cheng tan"
paper_id: 25487
arxiv_id: "2612.35114v2"
title: "CLS-RSI: Complementary Learning Systems for Recursive Self-Improving Agents"
publish_date: "2026-12-21"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.35114v2.pdf"
pdf_url: "https://arxiv.org/pdf/2612.35114v2"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-26T14:23:12"
---
# CLS-RSI: Complementary Learning Systems for Recursive Self-Improving Agents

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：recursive self-improvement · complementary learning systems · harness optimization · continual learning

## 一句话总结

CLS-RSI 将冻结模型的 harness 级递归自我改进视为持续学习问题，借鉴互补学习系统把编辑拆成快速 wake（仅在配对探针上净修复为正时接纳按需加载的 scoped 技能/代码）和慢速 sleep（仅在留出任务退化不超过重评估噪声时把技能并入常驻核心），在九个 QA、编程与深度搜索基准上以更少的负向翻转和更强的迁移稳定性超过十二种自我改进方法。

## 摘要

> Recursive self-improving (RSI) agents learn from their own experience by updating either their model weights or, with the model frozen, the prompts, skills and code of their harness. Most harness-level methods keep an edit whenever it raises the benchmark mean, yet an edit learned from a few failures acts on every later input, so it can break answers the agent already got right and fail to transfer to unseen tasks. We introduce CLS-RSI, which follows complementary learning systems (CLS) theory and separates two update speeds: a fast wake stage admits scoped skills and code only if they fix more than they break on paired probes of recent failures and solved tasks, and a slow sleep stage moves a skill into the always-on core only if held-out tasks lose no more than re-evaluation noise. Judged by the criteria of model editing, the fast stage checks efficacy and locality, measured by negative flips from correct to incorrect, while only the slow stage can test generality. Across nine QA, coding and deep-search benchmarks, CLS-RSI outperforms twelve self-improvement methods, including GEPA, ACE, ADAS and MetaHarness, with the best score on six and an average of 77.11 against 68.35 for the strongest. It passes 83.33% of Terminal-Bench 2.0 tasks against 76.67%, leads on DeepSearchQA by 16 points, and is the only method above its initial harness on every transfer benchmark.

Q1: 这篇论文试图解决什么问题？

1) 核心问题：论文研究冻结目标模型下的 harness 级递归自我改进。harness 由核心 system prompt、按需加载的 skills 和 tool/middleware code 组成；任务批次持续到来，worker 根据已评分的训练尝试提出编辑。与一次性优化不同，RSI 要在吸收新经验的同时保留已经答对的行为。
2) benchmark 均值的失真：对二元评分 s(H,x)∈{0,1}，候选 H′ 相对现任 H 在任务集 S 上的准确率变化等于 (|F+_S(H′,H)|−|F−_S(H′,H)|)/|S|，其中 F+ 是 0→1 的修复，F− 是 1→0 的 negative flip。均值只看两者之差，完全可能“修好几个、破坏更多但破坏被更大修复掩盖”。论文用“把 supporting text 中的名字逐字复制”的编辑说明：从少数失败总结的规则会在不适用的问题上被过度应用，造成本可答对的题变成错误。
3) 持续学习矛盾：同一基准内会混有不同的、甚至相互冲突的修复需求，任务流又会漂移；一条从少量失败学到的规则会作用于所有后续输入，因此既有 plasticity（吸收新修复）又有 stability（保留旧正确行为）的要求。现有 harness 级方法主要按 benchmark mean 保留编辑，论文引用 Jin et al. (2026) 的十二个 optimizer 结果称，其中 10 个在 DeepSearchQA 低于初始 harness、7 个在 SWE-bench Verified 低于初始 harness，说明当前优化目标会把“均值提升”误当成“智能体变好”。
4) 评价框架缺口：模型编辑研究区分 efficacy（是否修复目标失败）、locality（是否破坏原本正确的行为）和 generality（是否在留出任务上泛化）。对 harness 编辑而言，快阶段在少量失败与已解任务的探针上最多能可靠检验前两项，无法可靠检验 generality；因此需要把“接受编辑”和“把编辑巩固成常驻能力”拆成不同时间尺度与不同门控。论文借 CLS 的“海马快速学习单个 episode、皮层通过睡眠 replay 慢整合”来组织这个问题。
5) 隐含前提与边界：方法假设任务评分可二值化、源基准有 train/dev/test，worker 看不到 dev，dev 只作门控；目标模型采样使分数具有随机性，故需要以重评估噪声定义“没有变差”。实验上每个 harness 在单个 source benchmark 上分别演化，再冻结迁移到 near/OOD，并没有完整模拟同一 agent 连续经历多源域的长程非平稳任务流。此外，给定片段主要说明 skill 可在慢阶段并入 always-on core，未完整交代 core system prompt 与 code 的长期巩固规则。这些边界会影响结论的外推，但不改变“以均值选编辑会掩盖回归”这一核心问题的合理性。

Q2: 有哪些相关研究？

给定材料未包含完整 Related Work 段，以下根据 Introduction 的引用簇、Method 的概念来源和 Results 的基线列表重建；个别论文标题不在片段中，故只保留作者-年份与类别，不臆造标题。
1) RSI 两条路线：Zelikman et al. (2022)、Yuan et al. (2024)、Su et al. (2026) 代表用自生成数据训练模型权重；论文明确选择冻结模型、只改 harness 的另一条路线（Jin et al. 2026；Lee et al. 2026a;b）。这条路线更新离散、可审计，但把问题转化为持续的行为编辑与记忆巩固问题。
2) prompt/program 与 agent 搜索：OPRO、EvoPrompt、GEPA 属于 prompt optimizers；Khattab et al. (2024)、Yuksekgonul et al. (2024) 等把优化对象扩展到 pipeline/program（按引文位置推断，片段未给标题）；ADAS 做 agent design search；ACE、SkillOpt、Evo-Harness、MetaHarness 等做 context/skill/harness 层面的自我改进。论文的共同批评是这些方法主要以 benchmark mean 作为保留标准。
3) 持续学习与稳定性-可塑性：McCloskey & Cohen (1989)、Mermillod et al. (2013) 对应 catastrophic forgetting 与 stability-plasticity 的背景；CLS 理论（McClelland et al. 1995；Kumaran et al. 2016）提供快速 episodic 学习与慢速 replay/consolidation 的类比。CLS-RSI 并不直接做权重反向传播，而是把“快学 scoped skill、慢并入 core”制度化为编辑门控。
4) 模型编辑与负向翻转：Yan et al. (2021)、Srivastava et al. (2020) 等对应 regression-free model updates/model editing 的 efficacy、locality、generality 评价；本文把 positive flips 和 negative flips 作为核心指标，用“答案由对变错”的 negative flip 衡量 locality。其创新是把三项标准拆到两个时间尺度：wake 检验 efficacy/locality，sleep 才能检验 generality。
5) 基准与协议：SearchQA、HotpotQA、Terminal-Bench 2.0 是源自演化基准；Natural Questions、TriviaQA、MuSiQue、SWE-bench Verified 为近域迁移；OfficeQA Pro、DeepSearchQA 为域外迁移。Jin et al. (2026) 的 reference harness 与十二优化器比较协议是主要对照框架。与这些工作相比，CLS-RSI 的差异不在提出新 prompt 优化器或新 agent scaffold，而在把 harness 编辑选择改成带翻转审计和双速巩固的门控过程。

Q3: 论文如何解决这个问题？

1) 形式化设定：源基准提供训练、开发、测试划分 D_tr、D_dev、D_te；harness 快照 H 包含指令、按需 skills 和 code，目标模型冻结。RSI 把 D_tr 作为批次流 B_1,...,B_S 处理；每个批次后 worker 读取 scored attempts 并提出编辑，形成候选 H′。worker 从不见开发任务，开发集只用于门控编辑；最终 H_S 冻结后在 D_te 和未参与演化的 near-domain、out-of-domain 基准上测试。
2) 翻转准则：正翻转 F+_S(H′,H)={x∈S: s(H,x)=0, s(H′,x)=1}，负翻转 F−_S(H′,H)={x∈S: s(H,x)=1, s(H′,x)=0}；准确率变化只由 |F+|-|F-| 决定。均值不能代替翻转审计，因为二者可在同一均值下交换。
3) 快速 wake 阶段：候选 scoped skill 或 code 先在配对探针 P 上评估；P 由近期失败任务和 incumbent 已解任务构成。对 skill，只有实际加载了被编辑 skill 的任务计入 credited flips；对 code，每个 probe 计入。记计入后的翻转为 F̃±，候选被接纳的条件是 g(H′,H)=|F̃+_P|-|F̃−_P|≥g_min，且给定片段中 g_min=1。即至少净修复一个计入任务，修复必须多于破坏。该阶段面向 efficacy 和 locality。
4) 慢速 sleep 阶段：被接纳的 scoped skill 仍需在留出任务上检查，只有“held-out 任务损失不超过重评估噪声”时才允许移入 always-on core。这样把常驻化与局部可用性分开；摘要将这一阶段对应到 model editing 的 generality 检验，因为只有慢阶段才可能看到足够多样的留出任务。
5) 统计与 CLS 解释：论文称 paired probes 可降低 admission 的方差，但片段也承认 probe 仍然是有限样本。CLS 映射是：wake 类似海马快速编码单个 episode，生成作用域受限的 skill/code；sleep 类似皮层 replay/consolidation，仅在慢门控通过后把能力写入常驻核心。
6) 评估闭环：最终冻结快照在源测试、近域迁移和域外迁移上评估，迁移基准不参与演化。结果表片段还出现 Evolution tokens (M)、Default batch、batch size B 决定 wake steps、one edit per batch 与 SearchQA N_tr=400 等信息；但完整表注被截断。
7) 给定材料中未完全展开的部分：重评估噪声的具体估计方法、探针数量与采样方式、sleep 的触发频率、core system prompt 与 code 如何巩固/回滚、多个候选如何排序与合并，以及 worker 的详细 prompt，均需回原文确认。慢阶段在摘要中主要被描述为把 skill 移入 always-on core；不能推断所有编辑类型都遵循同一巩固规则。

Q4: 论文做了哪些实验？

1) 协议与模型：跟随 Jin et al. (2026) 的 reference harness，即紧凑的 tool-calling loop，含三个可编辑部分：core system prompt、按需 skill、tool 与 middleware code。生产级 coding agents（论文举 Claude Code）有同类部件但规模更大；reference harness 足够小，以便审查每个 accepted edit。目标模型为冻结的 DeepSeek V4.1 Flash，worker 为 DeepSeek V4 Pro，负责提出编辑。
2) 源任务与迁移任务：九个 QA、coding、deep-search 基准分为三层。源任务：SearchQA、HotpotQA、Terminal-Bench 2.0。近域迁移：NQ（SearchQA 演化后）、TriviaQA（SearchQA）、MuSiQue（HotpotQA）、SWE-bench Verified（Terminal-Bench）。域外迁移：OfficeQA Pro（SearchQA）、DeepSearchQA（HotpotQA）。迁移基准只测试，源 harness 冻结，不参与演化。论文结论段还指出“每个 harness 在单个 source benchmark 上分别演化”。
3) 对照：initial harness 与十二种自我改进方法。给定片段可见 OPRO、EvoPrompt、GEPA、ADAS、ACE、SkillOpt、Evo-Harness；摘要另点名 MetaHarness；完整十二项列表在 Results 片段中被截断，不能据此列出全部方法。
4) 指标：二元任务得分/pass rate、positive/negative flips、准确率变化、源域与迁移得分、九项平均、Evolution tokens (M)。片段还提到 batch size B 决定 wake steps；SearchQA 的 N_tr=400 可见，但 N_te 等信息被截断。
5) 主要报告：CLS-RSI 在九项中六项最佳，平均 77.11 对最强基线 68.35（约 +8.76）。Terminal-Bench 2.0 通过率 83.33% 对最强基线 76.67%，初始 harness 为 66.67%。DeepSearchQA 领先 16 分。源任务平均领先最强基线 4.63 分，近域迁移领先 3.83 分，域外迁移领先 14.71 分。它是唯一在九个基准上都高于初始 harness 的方法。
6) 翻转结果：源域 QA 修复 9.6–17.5% 的问题，造成 0.3–5.0% 的负向翻转；除 HotpotQA 外，负向翻转处于重评估噪声之内。
7) 基线退化报告：Introduction 引用 Jin et al. (2026) 的十二个 optimizer 中，10 个在 DeepSearchQA 低于初始 harness，7 个在 SWE-bench Verified 低于初始 harness。论文还强调在 DeepSearchQA 上“10 of 12”低于初始 harness。
8) 证据缺口：给定材料没有完整呈现各基准逐项表、误差/置信区间、多随机种子进化、完整消融、逐基线预算以及 appendix；因此无法独立判断平均分与迁移优势的统计显著性和公平性。

Q5: 发现了什么实验现象？

1) “均值上升不等于智能体变好”被基线行为放大：论文 Intro 引用 Jin et al. (2026) 的十二个 optimizer 中 10 个在 DeepSearchQA 低于初始 harness、7 个在 SWE-bench Verified 低于初始 harness。这与动机一致：源域优化可能产生过拟合或遗忘，跨域测试会暴露回归。但给定材料没有逐方法预算和实现细节，不能把原因完全归因于 mean-only 选择，也可能包含 optimizer 强度、搜索空间和源域适配差异（合理推断）。
2) 源域 QA 的翻转结构：结论段报告 CLS-RSI 在 QA 上修复 9.6–17.5% 的问题、破坏 0.3–5.0%；这些破坏“除 HotpotQA 外均在重评估噪声内”。高正翻转与低负翻转可以同时出现，说明 fast gate 的“净修复为正”确实压低了回归；但 HotpotQA 例外表明多跳任务上仍可能有超过噪声的 locality 损失，不能写成绝对“无遗忘”。
3) 源域编程任务：Terminal-Bench 2.0 从初始 66.67% 升到 83.33%，强基线为 76.67%；绝对提升 16.66 个百分点，相对最强基线 +6.66 个百分点。这是显著收益，但只有一个 pass-rate 指标和单个 benchmark，尚不能区分门控、更多 evolution tokens 与任务特定 skill 各自的贡献。
4) 迁移层的反直觉结构：论文称 near-domain transfer 领先 3.83 分、out-of-domain 领先 14.71 分，且是唯一在九个基准上都高于初始 harness 的方法；DeepSearchQA 领先 16 分。按报告数字，OOD 的领先幅度反而大于 near-domain，这与“越接近源域越容易迁移”的一般直觉形成张力；可能反映强 baseline 在 OOD 上掉得更厉害，或 scoped skill 更抗分布偏移，但在没有逐基准表、置信区间和等预算信息时只能作为待核对模式。
5) “最佳六个”与“全部高于初始”的差别：CLS-RSI 并非九项都最好，但它是唯一在所有九项上高于初始 harness 的方法；平均 77.11 对最强基线 68.35。这说明贡献更偏向“少崩、稳定、总体提高”，而不是每项拔尖；DeepSearchQA 上 10/12 基线低于初始 harness 也提示跨域平均差异可能被基线的灾难性遗忘放大。
6) 探针与统计设计：论文指出 paired probes 降低 admission 方差，g_min=1 要求 credited flips 至少净 +1；这比纯均值更保守，但仍允许净修复掩盖少量负翻转，且 probe 分布或数量偏斜时会误接纳/误拒绝。给定片段没有展示“随机探针 vs 配对探针”“wake only / sleep only / no gate”“paired probes 消融”等，因此无法从现有证据分离各组件贡献。
7) 成本与批次：片段出现 Evolution tokens (M)、Default batch、batch size B 决定 wake steps、SearchQA N_tr=400 等信息，说明论文关注编辑预算/演化步数；但完整表注与趋势被截断，无法判断 token 成本、batch size、探针数对 accuracy/negative flips 的 scaling 关系，也无法确认是否与基线做等预算比较。
8) 随机性与可复现性：方法明确目标模型采样使 s(H,x) 随机，但给定片段未说明重复 rollout 数、置信区间、evolution seeds；HotpotQA 例外和跨域领先是否超出运行间方差，需要核对原文表格/Appendix/代码。实验以二元评分和 QA、coding、deep-search 任务为主，未覆盖连续评分、开放式长程交互或多模态任务，这是观察范围边界。
9) 设定边界：每个 harness 在单个 source benchmark 上分别演化，迁移是冻结后测试；这避免了源域混合，但也意味着“任务流漂移”主要由训练批次和后续迁移测试近似，而不是持续多源域演化。核心 prompt 与 code 的慢速巩固结果在给定片段中也不充分，无法观察它们是否同样受益于 CLS 门控。

Q6: 有什么可以进一步探索的点？

1) 统计学门控：把“loss 不超过重评估噪声”的形式化估计写清楚，用重复 rollout、bootstrap 置信区间、配对检验或贝叶斯方法联合估计 efficacy、locality 与 generality；进一步研究 g_min、探针数量、探针采样分布与误接纳率/误拒绝率的权衡，以及是否采用序贯检验或 FDR 控制来避免对 dev 集重复使用造成过拟合。
2) 机制消融：系统比较 wake 门控、sleep 门控、paired probes、credited flips 的 skill/code 作用域规则、g_min=1、噪声阈值等组件，分离每个设计对 negative flips、源域提升与 near/OOD 迁移的作用；同时报告多随机种子和逐基准置信区间。
3) 更真实的持续学习流：让同一个 agent 顺序经历多个源域和多轮分布漂移，而不是每个 harness 在单个 source benchmark 上分别演化；研究 replay buffer、sleep 调度、批大小 B、源域混合比例和长期遗忘曲线。
4) 扩大到 code、core prompt 与复杂记忆：明确 slow stage 如何巩固 tool/middleware code、核心 system prompt、多个 skill 的依赖与版本冲突；研究可回滚的版本化核心记忆、编辑合并、冲突检测、依赖解析和分层常驻权限。
5) 模型与 harness 多样性：在更多 target/worker 模型家族、不同规模、不同供应商的 agent、真实生产级 harness 上验证；研究 worker 与 target 同家族时是否存在偏差，以及冻结模型与权重级 RSI 的混合更新是否能与双速门控互补。
6) 评价与任务边界：扩展到非二元、部分得分、开放式生成、长程多轮、工具调用、多模态和交互式环境；把 model editing 的 efficacy/locality/generality 与任务成功率、成本、延迟、可维护性联合评估，并报告跨运行方差。
7) 统计与预算效率：报告准确率—evolution tokens—延迟 Pareto 前沿；研究自适应停止、按不确定性分配探针、复用已有 rollout、只对高冲突任务调用 worker，以及批量/并行编辑下的成本控制。
8) 理论化 CLS 类比：把“快学 scoped skill、慢整合 core”与 continual learning 的稳定性—可塑性、replay、贝叶斯更新或在线学习理论建立更形式化的联系；分析在何种任务漂移和探针分布下双速门控优于单速门控，何时会因慢门控过严而损失可塑性。
9) 安全与治理：自修改 harness 需要研究 reward hacking、prompt injection、技能投毒、不可审计核心记忆、权限升级与回滚机制；CLS-RSI 的门控可作为安全层的一部分，但还需要权限隔离、人类审批、变更审计和对抗性编辑评测。
10) 应用迁移：对需要长期积累工具与流程的科研智能体（含 AI-for-science/bio 工作流）可以测试“可审计 skill 记忆 + 慢速核心巩固”是否能减少流程回归；但论文本身没有生物或科学应用实验，这一方向目前只是合理推断。

Q7: 总结一下论文的主要内容

1) 问题主线：论文研究冻结模型下的 harness 级递归自我改进。harness 包括 core system prompt、按需 skills 和 tool/middleware code；任务批次持续到达，worker 根据训练尝试提出编辑。关键观察是 benchmark 均值只记录修复数与破坏数之差，不能保证智能体真的变好：一条从少量失败中总结的编辑会全局生效，可能把本来答对的输入改错，并在任务流漂移或跨域测试时表现为能力侵蚀。论文引用 Jin et al. (2026) 的十二个 optimizer 结果称，10 个在 DeepSearchQA 低于初始 harness、7 个在 SWE-bench Verified 低于初始 harness，以此说明均值目标与迁移稳定性之间的脱节。
2) 方法主线：CLS-RSI 借用互补学习系统理论，把编辑拆成快慢两个时间尺度。快 wake 阶段使用近期失败和已解任务组成的 paired probes，计算 positive/negative flips：对 skill 仅统计实际加载了被编辑 skill 的任务，对 code 统计每个 probe；记计入翻转 F̃± 后，候选需满足 g=|F̃+|-|F̃−|≥g_min=1 才能以 scoped 形式被接纳。慢 sleep 阶段再把 skill 移入 always-on core，条件是 held-out 任务损失不超过重评估噪声。用 model editing 语言，wake 检查 efficacy 和 locality，sleep 才能检查 generality；CLS 上的类比是海马快速编码 episode、皮层通过 replay 慢整合。
3) 实验主线：实验遵循 Jin et al. (2026) 的紧凑 tool-calling reference harness，冻结 DeepSeek V4.1 Flash 作为 target，DeepSeek V4 Pro 作为 worker。九个基准分三层：源任务 SearchQA、HotpotQA、Terminal-Bench 2.0；近域迁移 NQ、TriviaQA、MuSiQue、SWE-bench Verified；域外迁移 OfficeQA Pro、DeepSearchQA。对照为初始 harness 和十二种自我改进方法，包括 OPRO、EvoPrompt、GEPA、ADAS、ACE、SkillOpt、Evo-Harness、MetaHarness 等。迁移基准只测试，源 harness 冻结；结论段还指出每个 harness 在单个 source benchmark 上分别演化。
4) 主要发现：CLS-RSI 在九项中六项最佳，平均 77.11 对最强基线 68.35；Terminal-Bench 2.0 通过率从初始 66.67% 升到 83.33%，强基线为 76.67%；DeepSearchQA 领先 16 分；源任务平均 +4.63、近域 +3.83、域外 +14.71；是唯一在九个基准上都高于初始 harness 的方法。源域 QA 修复 9.6–17.5% 的问题、破坏 0.3–5.0%，负向翻转除 HotpotQA 外处于重评估噪声内。附录未提供，统计细节和消融在给定材料中不完整；部分结果表片段出现 evolution tokens、batch size、N_tr=400 等信息。
5) 结论与边界：论文的核心主张是，自我改进不能只按均值保留编辑，而要审计编辑修好了什么、破坏了什么以及能否在留出任务上巩固；双速门控使 scoped 经验先局部生效，再在慢阶段进入核心。其证据覆盖九个基准和十二个强基线，但仅使用一个 target/worker 模型组合，源域演化按单个 benchmark 分开进行，评价以二元评分和 QA、coding、deep-search 任务为主；HotpotQA 上的例外、重评估噪声估计、核心 prompt/code 的巩固规则、完整消融与预算公平性都需要回原文进一步核对。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与用户画像中的 agent 方向直接重合：论文讨论冻结模型下的 harness 级递归自我改进、技能记忆、代码/提示编辑和持续学习，是 agent 自我进化与记忆管理的核心议题。

## 基本信息

- 作者：Ziyang Zhou, Fangzhou Xie, Ziqi Liu, Moayad Aloqaily, Kun Wang, Yang Liu
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.AI
- 日期：2026-12-21
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.35114v2`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了 PDF 语义检索命中的 70 个片段，并按 field_evidence_map 优先核对 Introduction、Method、Results 与 Conclusion 的对应锚点，对未在片段中出现的完整消融、统计细节和全部基线列表保留了证据缺口标注。
