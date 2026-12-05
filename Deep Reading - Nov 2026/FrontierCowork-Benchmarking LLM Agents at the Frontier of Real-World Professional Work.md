---
user_id: "cheng tan"
paper_id: 23307
arxiv_id: "2611.41685v1"
title: "FrontierCowork: Benchmarking LLM Agents at the Frontier of Real-World Professional Work"
publish_date: "2026-11-30"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Nov 2026/2611.41685v1.pdf"
pdf_url: "https://arxiv.org/pdf/2611.41685v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Nov 2026.md"
saved_at: "2026-12-05T03:08:40"
---
# FrontierCowork: Benchmarking LLM Agents at the Frontier of Real-World Professional Work

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：llm agents · benchmark · cowork agents · professional work

## 一句话总结

FrontierCowork 是一个面向真实专业工作的 LLM agent 基准，用 120 个跨六个领域、要求可交付成果的任务和隐藏验证器评测十个前沿系统，最强系统仅得 58.2/100，且在六个领域中的四个低于 60。

## 摘要

> LLM agents are increasingly asked to carry out professional work rather than answer questions about it. Real assignments often require agents to continue existing work under evolving requirements and coordinate information across heterogeneous resources. Existing benchmarks capture these demands only partially, leaving the limitations of current agents insufficiently understood. We characterize six cowork challenges along temporal and spatial axes: work continuation, long-horizon execution, dynamic adaptation, requirement discovery, cross-resource dependency, and multimodal grounding. We present FrontierCowork, a benchmark of 120 tasks spanning office documents, communication, research, engineering, business operations, and media design. Each task is constructed from expert requirements and authentic materials and requires a usable professional deliverable, such as a working spreadsheet or an editable design project. Reproducible environments and validated scoring procedures support consistent comparisons across systems, with hidden verifiers assessing deliverables and independent model-based review reserved for qualities that cannot be checked programmatically. Across ten frontier systems, the strongest achieves only 58.2 out of 100 and remains below 60 in four of the six domains.

Q1: 这篇论文试图解决什么问题？

一、核心研究问题
论文试图回答的不是“模型能否回答专业问题”，而是“agent 能否在真实专业工作中交付可用成果”。它将 cowork agent 定义为能够理解目标、规划工作、操作真实应用并交付可用结果的系统。与 coding agent 相比，cowork agent 缺少像软件仓库那样可执行、可验证、可大规模挖掘的评测基础，技术路线尚未收敛，基准也不成熟。因此论文的核心问题是：当前 agent 在真实专业工作中究竟哪里不足，以及如何可靠、可复现地测量这些不足。

二、现有基准的三类限制
Introduction 明确指出，现有基准只部分捕捉 cowork 挑战，原因有三类限制。检索片段只完整展开了第 (1) 条：missing temporal challenges，即多数基准从空白开始，要求 agent 一次性完成任务，而不是从已有工作状态继续、在长程执行中保持状态、或在需求变化后动态调整。第 (2)(3) 条在可见文本中被截断，无法确认原文措辞；按摘要的“时间轴/空间轴”框架合理推断，它们可能对应空间维度的需求发现、跨资源依赖与多模态接地，但这是推断，需回原文核对。论文并未在可见片段中给出三类限制的完整清单，这是本报告的证据缺口。

三、六类 cowork 挑战
论文沿时间轴定义三类挑战：(1) work continuation，工作延续：agent 必须理解并接续已有的文档、表格、项目状态或沟通线程，而不是从零开始；(2) long-horizon execution，长程执行：任务需要多步规划、工具调用、状态维护和错误恢复；(3) dynamic adaptation，动态适应：需求会在执行过程中变化，agent 要识别变化并重规划。沿空间轴定义三类挑战：(4) requirement discovery，需求发现：真实需求往往不显式、不完整，agent 需要从材料、上下文或利益相关者处发现约束；(5) cross-resource dependency，跨资源依赖：信息分散在文档、邮件、ERP、代码库、设计文件等异构资源中，需要保持实体、版本和状态一致；(6) multimodal grounding，多模态接地：交付物涉及版式、图表、图片、可编辑设计文件等，agent 必须在视觉和结构层面正确落地。

四、为什么这些挑战难以被现有评测覆盖
传统 QA 或静态任务基准通常有唯一答案、短交互、单模态输入和程序化评分；cowork 任务则要求多轮操作、跨应用状态、真实文件格式和“同事可接手”的交付物。仅看最终文本会漏掉版式损坏、公式失效、单元格引用错误、设计文件不可编辑等问题；仅看过程又难以规模化。论文因此采用“隐藏验证器检查交付物 + 独立模型评审主观质量”的混合路线，并用可复现环境控制运行差异。

五、隐含假设与边界条件
论文隐含假设包括：专业工作可以被分解为可评分的任务；真实软件和文件格式可以在受控环境中复现；交付物质量可以被程序化检查或模型评审可靠判断；120 个任务能够代表六个领域的核心挑战。这些假设都有边界：任务采样偏差、评审偏差、环境保真度、模型记忆与污染、单次运行方差都会影响结论。论文没有在可见片段中报告人类专业者基线，因此 58.2 的绝对含义仍需参照系。

六、证据缺口
可见材料缺少 Method 与 Related Work 正文，无法确认任务如何采样、六个 construction gates 的具体内容、隐藏验证器的覆盖率和误判率、专家评审一致性、任务许可与去污染措施。heuristic_draft 中 problem_analysis 相关字段没有有效内容，且 core_method/key_results 含明显损坏的占位串，不能作为证据使用。

Q2: 有哪些相关研究？

一、论文自身的定位
论文在可见 Introduction 中将相关工作划分为两条路线：coding agent 与 cowork agent。coding agent 的进展受益于可执行环境和可验证基准，这些基准从真实软件仓库中挖掘任务（论文明确提到 Jimenez et al., 2023，即 SWE-bench 传统）。cowork agent 面对的是办公文档、沟通、研究、工程、业务运营和媒体设计等更开放的工作，交付物格式多样、可验证性较弱、主观质量成分更高，因此尚缺像代码测试那样统一的评价基础设施。论文把自己的差异定位在“真实专业工作 + 已有工作延续 + 跨异构资源 + 可用交付物”上。

二、可执行与可验证基准传统
与 FrontierCowork 最接近的方法学传统是“环境 + 隐藏测试”的 agent 评测：给 agent 一个可操作环境，让它修改文件或系统状态，再用测试或检查器验证结果。这类传统在软件工程 agent 中较成熟，强调可复现、可自动评分、防作弊。FrontierCowork 继承了隐藏验证器和可复现环境的思想，但把对象从代码仓库扩展到办公文档、ERP 记录、设计文件和沟通材料。论文没有在可见片段中逐条比较这些基准，因此这里只做领域定位，不声称是论文原文引用。

三、GUI/computer-use 与办公文档基准
相邻研究还包括 GUI/computer-use agent 基准、文档理解与文档编辑基准、电子表格/演示文稿操作基准。它们通常关注界面操作、单个应用内的任务完成或文档问答，但较少同时要求“从已有工作继续 + 需求变化 + 跨资源依赖 + 多模态交付物”。FrontierCowork 的六领域设计试图覆盖这些组合，尤其是 Communication 与 Media 领域，前者涉及沟通语境和收件人约束，后者涉及版式、尺寸标注、可编辑设计工程等视觉落地问题。

四、长程、多轮与动态需求
长程 agent 基准通常强调多步工具调用、状态跟踪和错误恢复；多轮对话基准强调需求澄清与上下文保持。FrontierCowork 把 work continuation、long-horizon execution、dynamic adaptation 放在时间轴上，说明它关心的不是单轮指令遵循，而是“工作已经存在、需求还会变化”的连续性。这与传统多轮 QA 的差别在于：agent 要修改真实交付物，而不仅是生成下一轮回答。

五、多模态文档与设计交付物
多模态文档理解研究关注图表、版式、扫描件和跨页信息抽取；设计生成研究关注图像/版式生成质量。FrontierCowork 的 Media 领域把两者推进到“可编辑设计项目”和“可用交付物”层面：不仅要识别内容，还要保证裁剪、尺寸标注、图层、可编辑性等工程属性不丢失。检索证据中的案例显示，Sonnet 的裁剪从尺寸标注带右侧开始，导致数值丢失；Astra 保留尺寸带并重复尺寸。这说明多模态 grounding 的失败往往不是“看不懂”，而是“交付物在版式/裁切/结构层面不可用”。

六、评测方法学
在基准方法学上，论文与以下传统对话：真实材料优于合成题目，隐藏测试优于公开答案，专家审核优于纯众包，程序化验证优于纯 LLM 打分，LLM-as-judge 用于主观质量但需盲评和 fresh context。FrontierCowork 采用 hidden reference solutions、hidden verifiers、domain experts 的 six construction gates、以及 GPT-6.1 Sol 作为媒体交付物的独立评审。这些设计提高了生态效度和防 gaming 能力，但也带来成本、评审偏差和可解释性问题。

七、研究空白
论文要补的空白可以概括为：现有基准缺少时间维度的工作延续与动态适应，缺少空间维度的跨资源依赖与多模态接地，缺少对“可用专业交付物”的端到端验证，缺少模型+harness 作为完整系统的横向比较。FrontierCowork 用 120 个任务和六挑战分类覆盖这些空白，但每个任务组合多个挑战而非隔离单一挑战，因此它更像“真实工作压力测试”，而不是“单能力诊断工具”。

Q3: 论文如何解决这个问题？

一、总体定位
需要先说明：heuristic_draft 的 core_method、key_results 与 main_contributions 字段包含明显损坏的占位串（如“ked prelim.: not linked”），不能作为方法证据。以下依据摘要、Introduction、Results 3.1/3.2 与 Conclusion 重建论文的技术路线。FrontierCowork 的核心不是提出新模型，而是构建一套面向真实专业工作的评测基础设施：六挑战分类、120 个任务、六领域、可复现环境、隐藏验证器和混合评分。

二、任务构建
论文从专家需求与真实材料出发构建任务，覆盖办公文档、沟通、研究、工程、业务运营、媒体设计六个领域。每个任务要求一个“可用的专业交付物”，例如可工作的电子表格或可编辑的设计项目，而不是一段解释性回答。任务被封装在 Harbor 执行平台中，配有隐藏参考解和验证器，并在发布前由领域专家按六个 construction gates 审核。Introduction 中的 ERP 例子说明任务会要求 agent 在业务系统中维护项目与任务记录，体现跨资源状态一致性。

三、六挑战如何嵌入任务
时间轴包括 work continuation、long-horizon execution、dynamic adaptation；空间轴包括 requirement discovery、cross-resource dependency、multimodal grounding。论文明确说案例任务共同覆盖六挑战，但每个任务组合多个挑战，而不是隔离单一挑战。这提高了真实性和难度，却降低了诊断性：总分低不能直接归因于某一挑战。任务设计因此更像“综合工作样本”，需要配合案例分析和领域分数来理解失败来源。

四、环境与可复现性
所有任务在 Harbor 平台上运行，论文强调 reproducible environments 和 validated scoring procedures。运行失败若由基础设施导致会重跑，保证每个系统在每个任务上都有有效分数。任务打包包含隐藏参考解和验证器，使被测系统无法直接看到评分逻辑。真实材料、真实文件格式和真实应用状态提高了生态效度，但也带来环境保真、许可、隐私和污染控制等未在可见片段中充分说明的问题。

五、评分体系
评分采用两层结构：隐藏验证器检查可程序化的交付物属性；独立模型评审只用于无法程序化检查的质量维度。媒体交付物由 GPT-6.1 Sol 在高 reasoning effort 下评审，每个交付物使用 fresh context，且评审者不知道被测系统身份。分数为 0 到 100。总体分数是六个领域分数的等权平均。这个设计的权衡是：隐藏验证器减少 gaming、提高可复现性，但覆盖范围有限；LLM 评审能处理主观质量，但引入评审偏差和与人类专家一致性的问题。

六、实验协议
论文评测十个前沿模型，每个模型与其 harness 作为一个完整系统。Astra 在 Codex 中运行，其他九个模型在 Claude Code 中运行；所有系统使用其支持的最高 reasoning effort；每个任务运行一次；媒体交付物由独立评审模型评分。总体分数排序见表 2，领域分数包括 Office、Comm.、Research、Eng.、Business、Media。这个协议把“模型能力”和“agent scaffold/工具链能力”捆绑在一起，是理解结果时必须注意的混杂因素。

七、设计权衡
第一，真实交付物提高生态效度，但评分复杂、成本高。第二，隐藏验证器提高防作弊能力，但限制外部复现和错误分析。第三，LLM judge 支持主观质量，但需要盲评、fresh context 和偏好校准。第四，任务组合多挑战提高真实性，但削弱单能力归因。第五，每任务一次运行控制成本，但无法估计方差和置信区间。第六，六领域等权平均避免大领域主导，但可能掩盖领域内任务难度分布。

八、证据缺口
Method 正文缺失，无法确认六挑战如何操作化成 rubric、每个领域多少任务、六个 construction gates 的具体标准、隐藏验证器的实现与覆盖率、专家审核一致性、任务去污染和许可。完整十系统表只显示前四行，DeepSeek V4.1 Flash 行被截断，不能补全。

Q4: 论文做了哪些实验？

一、被评测系统
论文评测十个前沿模型，每个模型与其 harness 组成一个完整系统。Results 3.1 明确：Table 2 列出系统与 harness；Astra 在 Codex 中运行，其他九个模型在 Claude Code 中运行。所有系统在其支持的六个领域中均使用最高 reasoning effort。这里的“system”不是裸模型，而是模型加工具链、文件操作、终端/浏览器能力和运行 scaffold 的组合。

二、运行协议
所有系统在同一 120 个任务上评测，遵循 Section 2.5 的方法；每个任务运行一次；运行平台为 Harbor。因基础设施导致的失败会重跑，因此每个系统在每个任务上都有有效分数。媒体交付物由 GPT-6.1 Sol 以高 reasoning effort 担任独立评审，每个交付物使用 fresh context，且评审者不知道被测系统身份。分数报告为 0 到 100。

三、指标与表格
Table 2 报告 Overall 以及六个领域分数：Office、Comm.、Research、Eng.、Business、Media。Overall 是六个领域分数的等权平均；行按 Overall 排序；粗体表示该列最高值。表格只显示了前四行，后续系统被截断，因此无法在本次证据中重建完整十系统排名。

四、可见主结果
GPT-6.2 Astra（Codex）总体 58.2，Office 59.1，Comm. 44.4，Research 73.3，Eng. 62.5，Business 57.0，Media 53.0。Claude Opus 5.5（Claude Code）总体 49.5，Office 54.5，Comm. 33.0，Research 67.0，Eng. 62.5，Business 49.4，Media 30.3。Claude Fable 5.1（Claude Code）总体 44.9，Office 36.4，Comm. 28.8，Research 62.0，Eng. 50.0，Business 46.9，Media 45.3。Claude Sonnet 5.5（Claude Code）总体 41.8，Office 36.4，Comm. 31.6，Research 61.8，Eng. 62.5，Business 33.9，Media 24.3。DeepSeek V4.1 Flash 行只出现模型名，后续数值被截断，不能编造。

五、案例分析
论文包含案例研究，用来说明失败如何在交付物中体现。检索证据中的媒体案例：Sonnet 的裁剪从平面图左侧尺寸标注带的右边开始，导致尺寸数值丢失；倾斜和平行平面也以同样方式丢失尺寸；Astra 保留了尺寸带，并在 live 视图中重复尺寸。这个案例说明 benchmark 不只检查“是否提到正确内容”，还检查交付物的版式、裁切和可读性。案例任务共同覆盖六挑战，但每个任务组合多个挑战，不隔离单一挑战。

六、未报告或未在证据中出现的内容
可见片段没有给出：领域内任务数量、任务难度分布、完整十系统表、重复运行方差、置信区间、显著性检验、人类专业者基线、成本/延迟/工具调用次数、失败分类统计、评审者与人类一致性、任务污染控制、许可与隐私处理。也没有看到消融实验或 scaling trend。对这些内容的判断只能等待原文。

Q5: 发现了什么实验现象？

一、总体天花板低
最强系统 GPT-6.2 Astra 仅得 58.2/100，且在六个领域中的四个低于 60。这说明当前前沿 agent 能完成真实专业工作的一部分，但远未达到可靠交付。这个结论与摘要和 Conclusion 一致，是论文最核心的实验观察。

二、领域不均衡明显
Research 是可见分数最高的领域：Astra 73.3，Opus 67.0，Fable 62.0，Sonnet 61.8。Communication 是最低领域之一：Astra 44.4，Opus 33.0，Fable 28.8，Sonnet 31.6。Media 对 Claude 系列尤其低：Opus 30.3，Sonnet 24.3，但 Fable 45.3，呈现非单调差异。Office 领域 Astra 59.1，明显高于 Claude 系列的 54.5、36.4、36.4。Engineering 多个系统达到 62.5（Astra、Opus、Sonnet），Fable 50.0。Business 分数居中：Astra 57.0，Opus 49.4，Fable 46.9，Sonnet 33.9。整体看，“研究型、可文本化、可程序化检查”的任务分数较高，“沟通、媒体、办公交付物”分数较低。

三、模型与 harness 混杂
Astra 在 Codex 中运行，其他九个模型在 Claude Code 中运行，因此系统间差异不能纯归因于模型能力。合理推断：harness 的工具集、文件操作、渲染/预览能力、终端权限和错误恢复策略会显著影响 Office、Media 等交付物任务。论文把每个系统作为完整 model+harness 评测，这符合产品现实，但削弱了“哪个模型更强”的可比性。阅读结果时应把 harness 作为解释变量，而不是噪声。

四、交付物可用性失败
媒体案例显示，Sonnet 的裁剪从尺寸标注带右侧开始，数值被裁掉；倾斜和平行平面也丢失尺寸；Astra 保留标注带并重复尺寸。这类失败不是“内容完全不会”，而是多模态接地、版式保真和交付物可用性失败。它揭示了一个重要现象：在专业工作中，局部裁切错误就足以让整个交付物不可用，而传统文本评分可能完全漏掉。

五、挑战组合与诊断性
论文明确说案例任务覆盖六挑战，但每个任务组合多个挑战，而不是隔离单一挑战。这意味着总分低不能直接说明是 work continuation、dynamic adaptation 还是 cross-resource dependency 失败。雷达图片段提到系统均值与六边形 profile，且“Long-horizon execution and cross-resource dependency occur…”一句被截断，无法确认具体趋势。可以合理推断不同系统的挑战 profile 不同，但具体形状需看完整图表。

六、指标间张力
Research 高而 Communication 低，说明“会研究/会分析”不等于“会协作/会交付”。Engineering 多个系统 62.5，可能反映该领域任务更可程序化验证、反馈更明确；Media 主观评审更严或更依赖视觉落地，分数更低。Office 领域 Astra 与 Claude 系列差距大，提示电子表格/文档结构操作仍是瓶颈。Business 领域 Sonnet 33.9 明显低于同系列 Opus 49.4 与 Fable 46.9，说明同一家族内不同模型/后训练策略对业务操作影响很大。

七、负结果与失败模式
可见的负结果主要是低分领域：Communication、Media、Office 对部分系统构成明显失败面。Fable 的 Media 45.3 高于 Opus 30.3 和 Sonnet 24.3，是一个反直觉点：更强或更新的模型未必在媒体交付物上更好，可能与视觉工具使用、设计文件操作策略或评审偏好有关。另一个失败模式是“交付物局部损坏导致整体不可用”，这在媒体案例中最清楚。

八、统计与可复现性缺口
每个任务只运行一次，未报告方差、置信区间或显著性；领域分数由少量任务构成时波动可能很大。评审由单一模型 GPT-6.1 Sol 完成，未报告与人类专家的一致性。隐藏验证器的误判率和覆盖范围未知。因此上述领域差异应视为“值得追踪的趋势”，而不是已经稳定的效应量。

Q6: 有什么可以进一步探索的点？

一、诊断性任务设计
最有价值的后续工作是把六挑战从“组合压力测试”推进到“可归因诊断”。可以设计单挑战受控任务、挑战组合矩阵和最小配对任务：同一交付物只改变是否存在需求变更、是否跨资源、是否需要视觉接地，从而估计每个挑战的独立效应和交互效应。论文已经承认每个任务组合多个挑战，这直接限制了归因能力。

二、评测方法学
可以探索：多轮重复运行与方差报告；领域分层抽样与置信区间；人类专业者基线与专家评分一致性；LLM judge 的偏好校准、盲评协议和跨评审者一致性；隐藏验证器的可解释反馈与误判分析；过程评分与结果评分结合；任务污染与记忆检测；公开/私有任务划分。论文的 hidden verifier + independent model review 是重要起点，但需要系统校准。

三、能力研究方向
围绕时间轴：work continuation 需要状态重建、版本追踪和“接手同事工作”的接口；long-horizon execution 需要长程记忆、计划修复、错误恢复和成本控制；dynamic adaptation 需要需求变更检测、影响分析和重规划。围绕空间轴：requirement discovery 需要主动询问、从材料推断约束和冲突需求处理；cross-resource dependency 需要跨文档/邮件/ERP/代码的实体一致性与事务语义；multimodal grounding 需要渲染后自检、裁切/版式/尺寸标注保真、可编辑文件结构验证。

四、系统与 harness
后续可以解耦模型与 harness：同一模型换不同 scaffold，同一 scaffold 换不同模型，估计工具链贡献。还可以研究文件格式原生操作、GUI 与 API 混合、权限与安全边界、长任务成本/延迟、失败恢复策略、以及“交付前自检”机制。Astra 在 Codex、其他在 Claude Code 的设定使 harness 成为重要混杂变量，值得单独研究。

五、领域扩展
120 个任务覆盖六个领域，但专业工作远不止这些。可以扩展到更多职业（法律、医疗、财务审计、教育、制造）、跨语言/跨文化沟通、合规与安全敏感场景、真实企业部署与 human-in-the-loop 协作。也可以增加任务规模、难度分层和领域内多样性，检验 benchmark 的饱和曲线。

六、科学应用外推
如果关注 ai-for-science，可把 Research 领域的 claim audit、统计核查、跨资源依赖和交付物验证外推到科研工作流：实验记录、数据/代码/文档一致性、论文图表可复现性、审稿式核查。但论文不是专门的科学 benchmark，这一联系属于合理外推，需要另行验证。

七、治理与部署
真实材料带来隐私、版权、许可和污染问题；隐藏验证器带来可复现性与透明性张力；模型评审带来偏见和责任归属问题。后续工作需要任务许可协议、去污染流程、评审审计、失败披露和部署前的安全/权限评估。

Q7: 总结一下论文的主要内容

一、论文要解决的问题
论文的出发点是：LLM agent 正从“回答问题”走向“直接完成工作”。真实专业工作，例如核对财务工作簿、通过邮件协调项目、审计统计声明、修复工程产物、产出设计交付物，具有标准化、软件化、可委托的特征。cowork agent 因此被视为基础模型与日常生产力之间的桥梁。但与 coding agent 不同，cowork agent 还没有可执行环境和大规模可验证基准支撑，技术路线未收敛，评测也不成熟。论文提出的核心问题是：当前 agent 在真实专业工作中哪里不足，如何可靠测量。

二、六挑战分类
作者通过分析 agent 在真实工作任务中的失败，提出六类 cowork 挑战。时间轴包括：work continuation，要求 agent 接续已有工作状态；long-horizon execution，要求多步执行、状态维护和错误恢复；dynamic adaptation，要求在执行中识别需求变化并调整。空间轴包括：requirement discovery，要求从材料和上下文中发现不显式的要求；cross-resource dependency，要求跨文档、沟通、业务系统、代码、设计文件等异构资源协调信息；multimodal grounding，要求交付物在视觉、版式和可编辑结构上正确落地。论文认为现有基准只部分覆盖这些挑战，原因包括缺少时间维度挑战等三类限制；可见文本只完整展开第一类，其余需回原文确认。

三、FrontierCowork 的构建
论文提出 FrontierCowork，包含 120 个任务，覆盖办公文档、沟通、研究、工程、业务运营、媒体设计六个领域。每个任务由专家需求与真实材料构建，要求产出可用的专业交付物，例如可工作的电子表格或可编辑的设计项目。任务打包在 Harbor 执行平台中，配有隐藏参考解和验证器，并在发布前由领域专家按六个 construction gates 审核。论文强调可复现环境和经过验证的评分流程，使不同系统可以在同一条件下比较。

四、评分与实验设计
评分采用混合路线：隐藏验证器检查可程序化的交付物属性；独立模型评审只用于无法程序化检查的质量维度。媒体交付物由 GPT-6.1 Sol 在高 reasoning effort 下评审，每个交付物使用 fresh context，评审者不知道被测系统身份。实验评测十个前沿模型，每个模型与其 harness 作为完整系统；Astra 在 Codex 中运行，其他九个在 Claude Code 中运行；所有系统使用最高 reasoning effort；每个任务运行一次；基础设施失败会重跑；分数为 0 到 100；总体分数是六个领域分数的等权平均。

五、主要结果
最强系统 GPT-6.2 Astra 总体 58.2/100，且在六个领域中的四个低于 60。可见分数显示明显的领域差异：Astra 的 Research 73.3、Engineering 62.5、Office 59.1、Business 57.0、Media 53.0、Communication 44.4。Claude Opus 5.5 总体 49.5，Research 67.0、Engineering 62.5、Office 54.5、Business 49.4、Communication 33.0、Media 30.3。Claude Fable 5.1 总体 44.9，Media 45.3 高于 Opus 和 Sonnet，但 Office 36.4、Communication 28.8、Engineering 50.0。Claude Sonnet 5.5 总体 41.8，Engineering 62.5，但 Business 33.9、Media 24.3。DeepSeek V4.1 Flash 行在证据中被截断，不能补全。整体趋势是：研究型任务分数较高，沟通、媒体、办公交付物分数较低；系统间差异不能纯归因于模型，因为 harness 不同。

六、案例与失败模式
论文用案例研究展示失败如何在交付物中体现。媒体案例中，Sonnet 的裁剪从平面图左侧尺寸标注带的右边开始，导致尺寸数值丢失；倾斜和平行平面也以同样方式丢失尺寸；Astra 保留了尺寸带，并在 live 视图中重复尺寸。这说明失败往往不是“完全不会做”，而是多模态接地、版式保真和交付物可用性失败。另一个重要观察是：案例任务覆盖六挑战，但每个任务组合多个挑战，不隔离单一挑战，因此总分不能直接诊断某一能力。

七、结论与贡献
论文结论是：当前 agent 能完成真实专业工作的一部分，但远未可靠完成；最强系统仅 58.2。FrontierCowork 的贡献包括：六挑战分类、120 个跨六领域任务、专家需求与真实材料、可用交付物、可复现 Harbor 环境、隐藏参考解与验证器、六个 construction gates、专家审核、程序化验证与独立模型评审结合的评分、十个前沿系统的横向评测，以及揭示媒体交付物裁切/尺寸丢失等失败模式。论文希望该基准和挑战分类能指导可被信任的 cowork agent 发展。

八、证据边界
本报告依据摘要、Introduction 片段、Results 3.1/3.2、Conclusion 和语义检索片段写成。Method 与 Related Work 正文缺失，无法确认任务采样、评分 rubric、验证器实现、专家一致性、完整十系统表和统计检验。heuristic_draft 的 core_method/key_results/main_contributions 含明显损坏的占位串，未采用。元数据日期 2026-11-30 与 GPT-6.2、Claude Opus 5.5、GPT-6.1 Sol 等模型命名呈现未来设定，需核对论文真实性；本报告按给定材料处理，不把这些名称当作现实产品事实。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：对 agent 评测：FrontierCowork 提供真实专业工作基准和六挑战分类，可用于诊断 agent 在办公、沟通、研究、工程、业务和媒体任务中的短板。

## 基本信息

- 作者：Zheng Jiang, Fang Niu, Yong Yan, Fangzhou Xiong, Xinjie Lin, Yuzhao Peng, Deyao Hong, Houde Qian, Huan-ang Gao, Lifeng Sun
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CL
- 日期：2026-11-30
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2611.41685v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 PDF 语义检索命中的 Introduction/Results/Conclusion 片段，并剔除了 heuristic_draft 中明显损坏的占位文本；Method/Related Work 细节和完整十系统表未在证据中充分出现，相关判断已标注为推断或缺口，元数据中的未来日期与模型命名也需回原文核对。
