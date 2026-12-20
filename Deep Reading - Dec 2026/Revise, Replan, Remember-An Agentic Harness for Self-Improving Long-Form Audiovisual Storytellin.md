---
user_id: "cheng tan"
paper_id: 25045
arxiv_id: "2612.21802v1"
title: "Revise, Replan, Remember: An Agentic Harness for Self-Improving Long-Form Audiovisual Storytelling"
institution: "南京大学（由摘要中的 NJU-PCALab 代码仓链接推断；作者单位与院系在提供片段中未显式给出，需回原文确认）"
publish_date: "2026-12-14"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.21802v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.21802v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-19T23:05:26"
---
# Revise, Replan, Remember: An Agentic Harness for Self-Improving Long-Form Audiovisual Storytelling

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：long-form video generation · agentic video production · audiovisual storytelling · self-improving agent

## 一句话总结

提出 R3 Video Agent，一个在固定生成模型下通过 Revise、Replan、Remember 与分层视听评审协调当前镜头修订、剩余故事重规划并复用制作经验的长视频叙事代理框架，同时构建 LAVStoryBench 验证其对叙事连贯性、视听一致性和故事保真度的提升。

## 摘要

> Long-form audiovisual storytelling requires generated shots to convey the actions and dialogue that
> later events depend on. When a shot omits such information, the agent must decide how to revise
> the current shot and whether to adapt the remaining story plan. We present R3 Video Agent, an2026 agentic harness that coordinates these decisions through Revise, Replan, and Remember. Revise uses
> audiovisual feedback to revise and regenerate the current shot within a bounded budget. Replan uses
> the selected audiovisual sequence and its feedback to update the remaining screenplay, shot sequence,Dec timing, and assets while preserving committed shots and respecting the source story’s causal structure
> and creative intent. A shared hierarchical critique interface separates observation of generated me-
> dia from assessment against production requirements, combining visual evidence, speech verification,14
> and audiovisual consistency checks. Remember records production context, feedback, interventions,
> and observed outcomes, and retrieves relevant records to guide later revision and replanning within
> the same story. Together, these operations enable self-improvement during production with fixed
> generation models. We evaluate R3 Video Agent on our newly constructed LAVStoryBench, demon-
> strating its effectiveness in improving narrative coherence, audiovisual consistency, and story fidelity
> in long-form audiovisual storytelling.[cs.CV]
> Project Page: https://chenzhaonju.github.io/R3Agent/
> Code: https://github.com/NJU-PCALab/R3-Video-Agent

Q1: 这篇论文试图解决什么问题？

一、核心问题不是单镜头画质，而是叙事前提（narrative prerequisite）能否跨镜头完整传递。论文明确要求镜头通过动作和对白传达后续事件依赖的信息，后续镜头依赖前序信息；如果一个必要条件在当前成片中没有被观众看见或听见，后续事件就会失去解释。论文给出的例子是 31 镜头《崂山道士》改编：Wang Sheng 向师父求教以及在寺中训练，是后来在家演示师父法术的前提；生成过程中可能出现对白被截断、动作被遮挡、台词由错误角色的声音说出等错误，一旦落在关键前提上，观众就难以理解后续事件为何发生。
二、现有两类生产范式存在共同缺口。计划驱动生产（plan-driven production）先建立完整计划再执行，属于生成跟随既定计划 [11,36]；候选质量控制（candidate quality control）在已有计划内用评估选候选 [10,27]。论文指出，两者都可能让剩余计划继续调用依赖“已生成镜头中遗漏的叙事前提”的事件：前者不会因成片反馈修改剩余计划，后者即使选出相对更好的候选，也无法解决所有候选都遗漏前提的问题。因此问题不是简单多生成几版或提高单镜头画质，而是需要把当前镜头修订与剩余故事重规划联动起来。
三、R3 试图解决的是三个耦合决策：当前镜头是否值得继续修订、修订到什么程度；如果当前镜头无法修复，剩余剧本和镜头计划应如何改写；这些干预的经验如何在同一故事内被后续步骤复用。这里存在明显权衡：过度 Replan 会破坏已提交内容和原始因果结构，过度 Revise 又会浪费生成预算；只修当前镜头可能让未来仍然缺少前提，只改未来计划又可能浪费已经可用的当前镜头。
四、论文必须同时满足若干约束。生成与最终视频时长有预算上限；Replan 要保留已提交镜头；必须遵守关键事件与因果依赖、角色身份、结局、明确指定逐字保留的对白及说话人、创作约束等保护性要求 K；系统要持续追踪成片实际传达了什么，以及还有哪些未解决前提；评审不能只给一个笼统好/坏标签，而要区分媒体观察和制作要求判断；制作经验只能在同一故事内复用。
五、术语边界需要强调。论文所说的 self-improvement 是固定生成模型条件下的生产时编排与经验层自我改进，不是更新生成模型参数，也不是跨故事学习；结论明确承认经验复用局限于单个故事。

Q2: 有哪些相关研究？

证据边界：提供材料没有独立的 Related Work 章节。以下只能根据 Introduction 对两类范式的描述、Method 的组件说明、引用编号以及 Table 1 中的对比方法整理；[10,11] 和 [12,32,34,53] 未在片段中给出标题，具体文献需回原文补齐。
1. 计划驱动的长视频生成与代理。Introduction 将 plan-driven production 描述为“生成遵循事先建立的计划”，并引用 [11,36]；结果表中 MovieAgent [36] 是这一类代表。其优势是先确定整体结构，劣势是剩余计划可能与实际生成媒体脱节，尤其当前镜头漏掉后续依赖的叙事前提时，计划本身不会自动修正。R3 的 Replan 正是针对这一缺口。
2. 候选质量控制与评估式筛选。另一类范式用评估指导在既有计划内选择候选，引用 [10,27]；AniMaker [27] 同时是 Table 1 的对比方法。该类方法能在候选之间择优，但选择空间受既有计划限制：如果所有候选都遗漏同一前提，筛选无法让后续故事绕开该缺失信息。R3 将候选修订与剩余计划重写联合考虑。
3. 因果叙事与长程一致性。Introduction 引用 [12,32,34,53] 支撑“后续镜头依赖前面传达的信息”；论文据此把叙事前提显式写入镜头表示，并在前缀摘要中记录已观察事件与未解决前提。片段未给出这些引用对应的具体方法，不能进一步比较其任务设定。
4. 视听评审与 VLM-as-a-judge。R3 使用共享的分层批评接口，将媒体观察与制作要求评估分开，综合视觉证据、语音验证和视听一致性检查。其视觉和音频评审分别使用 VLM 对采样帧与音频片段评分。提供片段没有列出此前 VLM 评审工作的名称，因此只能确认该组件在本系统中的角色，不能可靠陈述与既有评审框架的逐一差异。
5. 制作经验记忆与自我改进代理。Remember 将制作上下文、反馈、干预和观察结果关联，并在同一故事内检索；片段还讨论“早期结果不保证新媒体成功”和“持续/不确定发现可作为先前尝试的局限”。与此前记忆增强代理的具体区别在提供材料中不可见，但可以确认 R3 的复用范围是单个故事。
6. 长视频叙事基准。论文新建 LAVStoryBench，并用 film-level VLM ratings 评估多个维度；片段未显示既有基准名称和基准间差异。整体上，R3 的定位是系统层的 agentic harness，而非提出新的生成模型。

Q3: 论文如何解决这个问题？

一、总体定位。R3 Video Agent 是一个 agentic harness（生产编排层），不是新的视频生成模型；目标是在固定生成模型条件下，根据视听反馈进行局部修订、全局重规划和经验复用。输入为用户规格 u、保护性要求 K 与预算 B；首先生成并审查剧本、规划场景和镜头、注册参考素材，然后进入逐镜头生产循环。
二、镜头表示与保护约束。每个镜头显式记录事件、动作、对白、说话人、时长、引用素材与叙事前提，即后续依赖的信息或事件。K 保护关键事件与因果依赖、角色身份、结局、明确要求逐字保留的对白及说话人分配、创作约束；其余剧本和镜头决策可编辑。
三、状态与上下文。提交 t 个镜头后状态为 X_t = (H_t, P_t, A_t, M_t, B_t)：H_t 为已选视听媒体及评审，P_t 为剩余剧本与有序镜头计划，A_t 为素材注册表，M_t 为制作经验，B_t 为剩余生成预算与最终视频时长预算。局部上下文 ℓ_t 概括最近已选镜头；S_t 概括完整前缀，包含已观察事件与未解决前提。Replan 后剩余镜头数可以变化。
四、分层视听评审。共享的 hierarchical critique interface 将“对生成媒体的观察”与“对照制作要求做评估”分离，综合视觉证据、语音验证和视听一致性检查三类证据。片段显示视觉侧由 VLM 对按时间排序、每 2 秒采样的帧进行视觉身份与制作质量评估，并在 24 个均匀时间窗内加密采样；音频侧由 Gemini 3.6 Flash 对连续 30 秒单声道片段评估声音一致性与音频呈现。具体提示模板、证据如何汇总成层级判断未在片段中完整给出，需回原文核对。
五、Revise。Revise 使用当前镜头的视听批评，在有限预算内修订并重生成当前镜头。Algorithm 1 显示其迭代形式：检索经验并提出修订 z(k)；应用素材、编译并校验请求 c(k)；若没有可行请求则退出；生成 y(k) 并扣除生成预算；评审并更新候选集 C 与经验 M；在值得且允许再试时继续。最后由 Eq. (4) 选择并提交；若 C 为空则保留 H 并终止。公式 (4) 的具体打分或选择准则在提供片段中缺失。
六、Replan。Replan 在周期性检查点或叙事前提检查点触发，使用 Eq. (5) 更新剩余剧本、镜头序列、时序与素材，同时保留已提交镜头 H_t，并遵守原始故事因果结构与创作意图。其目标不是无休止重写：文本强调避免在没有新证据时反复重规划。若没有可行修复被采纳但制作仍可执行，系统以显式警告继续，并记录缺失前提及受影响镜头。公式 (5) 的约束形式和优化目标在片段中未展开。
七、Remember。Remember 记录制作上下文、评审反馈、干预动作和观察结果，供同一故事内后续修订或重规划检索。片段还提示：某个置景或处理在早期媒体上成功，并不保证在新媒体上成功；持续或不确定的评审发现也可视为先前尝试的局限信息。M 随提交和待处理发现更新。
八、主循环与终止。Algorithm 1 每轮刷新前缀摘要与 M 中的后续事项，检查下一镜头前提，必要时先 Replan，再重新选择下一镜头并复核前提；准备当前镜头 p 与兼容候选 C，进入 Revise 内循环；提交后推进 P、扣除选中镜头的实际时长、把提交与待处理发现写回 M。P 为空时组装 H，报告完成与未解决发现。
九、设计假设。论文把自我改进限定在制作时的编排与经验层，生成模型参数不变；因此其收益来自更好的修正、规划与记忆策略，而不是模型能力提升。经验复用限制在同一故事内，跨故事迁移被结论列为未来工作。

Q4: 论文做了哪些实验？

一、基准。论文在自建的 LAVStoryBench 上评估 R3 Video Agent；摘要仅说明其是新构造的长视频视听叙事基准，提供片段未显示样本数量、故事来源、平均时长和字幕或剧本标注方式。
二、指标。Table 1 使用 film-level VLM ratings，包含 11 个维度：视觉身份一致性 ID、视觉制作质量 Craft、声音一致性 Voice、音频呈现 Audio、来源故事保真度 Src、叙事连贯性 Narr、对白保真度 Dlg、视听一致性 AV、戏剧实现度 Dram、情绪可信度 Emo、主题回报 Theme。表头将前两项归为 Visual，Voice 与 Audio 归为 Audio，其余归为 Audiovisual；caption 说明数值越高越好，粗体表示最高均值。
三、评审协议。片段显示视觉侧由一个名称被截断为“...d 2.0 Pro”的 VLM 评估视觉身份与制作质量：输入为按时间排序、每 2 秒采样的视频帧，并在 24 个均匀时间窗内加密采样；音频侧由 Gemini 3.6 Flash 使用连续 30 秒单声道音频片段评估声音一致性与音频呈现。
四、对比方法。Table 1 可见 AniMaker [27] 与 MovieAgent [36] 两行；结合 Introduction，MovieAgent 被作为计划驱动生产代表，AniMaker 被作为候选质量控制代表。表中 MovieAgent 行在提供片段中被截断，R3 行未显示。
五、主结果声明。摘要和结论声称 R3 在 LAVStoryBench 上改善叙事连贯性、视听一致性和故事保真度，且生成模型不更新。
六、证据缺口。提供片段未显示 R3 的具体评分、完整 baseline 列表、消融实验、人工评测、评审者一致性、预算或成本曲线、失败案例统计，因此当前只能记录论文声明和可见的评审设计，不能复核提升幅度和模块贡献。

Q5: 发现了什么实验现象？

一、可见表格中的基线关系。仅按提供片段中能看到的 Table 1 行，MovieAgent 在 ID、Craft、Voice、Audio 四项上分别为 83.64、82.06、86.03、80.38，均高于 AniMaker 的 79.58、80.25、77.59、73.12。AniMaker 其余可见值为 Src 74.50、Narr 71.91、Dlg 66.41、AV 64.25、Dram 70.78、Emo 69.53、Theme 75.53；MovieAgent 的后续列在片段中被截断。由于 R3 行和完整基线段不可见，这只能说明在该 VLM 评分协议下两个可见基线在前四个维度的相对关系，不能推断 R3 的排名或提升幅度。
二、评估信号的性质。所有可见指标都是 film-level VLM ratings，而非人工评分；评审输入采用跨时间采样帧和连续 30 秒音频片段，并在 24 个时间窗内加密视觉采样，说明协议更关注长程视觉身份、声音和视听一致性，而非单镜头质量。其好处是可覆盖整部影片，但也带来评审模型偏差、时间采样覆盖误差和评分校准问题；提供片段没有给出人工评测或评审一致性证据。
三、机制层面的失败与降级路径。Algorithm 1 明确存在多条非成功出口：Revise 中若没有可行请求则退出；若候选集 C 为空则保留 H 并终止；Replan 中若没有可行修复被采纳但制作仍可执行，则继续并输出显式警告；最终报告还会保留未解决发现。这些路径说明系统不假设总能修复叙事前提，而是选择记录风险或提前停止。它们是机制设计层面的边界，不是提供片段中的实验统计。
四、经验复用的反直觉点。Remember 片段强调早期成功不保证新媒体成功，持续或不确定的发现可以揭示先前尝试的局限；因此记忆不是简单的成功案例复用，而是带有结果不确定性的上下文。该设计有助于避免过度信任历史干预，但也意味着需要检索和结果归因机制；片段未展示其消融效果。
五、重规划触发约束。Replan 由周期性检查点或前提检查点触发，并且文本强调避免在没有新证据时反复重规划，以减少无效计算。由此合理推断，检查点频率会影响修复及时性、成本和已提交序列的稳定性。
六、缺失的实验现象。提供片段没有出现消融曲线、不同预算下的质量-成本权衡、负结果、跨故事或跨模型 scaling 结果、长期电影长度扩展实验；这些不能在当前材料中确认。

Q6: 有什么可以进一步探索的点？

1. 论文明确提出的方向是跨故事迁移制作知识：当前 Remember 只服务同一故事，未来需要把生产中积累的干预、反馈和结果迁移到新故事，同时避免把特定故事的成功经验错误泛化。
2. 经验记忆的表示与检索策略。可探索如何区分成功、失败、持续性和不确定性记录，如何做结果归因、经验去噪与冲突消解，以及何时值得检索经验而不是直接修订。
3. 批评器的校准与鲁棒性。可研究 VLM 评审在时间采样、长片、低质量音频和跨角色声音上的偏差，引入多评审聚合、人工校准、置信度和可解释证据，避免把评审误差当作真实制作缺陷。
4. 评测扩展。LAVStoryBench 可继续补充人工评测、盲评、评审者一致性、不同故事长度和类型、失败案例集，以及对叙事前提恢复率的直接测量；可探索更细粒度的镜头级与因果链级指标。
5. 成本与预算分配。Revise 与 Replan 共享制作预算，可研究何时继续修当前镜头、何时重规划、何时接受带警告的降级输出，以及生成预算和最终时长预算的联合优化。
6. 生成模型泛化。论文在固定生成模型上验证，合理推断还需要测试对更多视频、音频和语音模型的泛化，并研究当基础模型能力变化时 Revise/Replan 的收益是否稳定。
7. 叙事前提的自动抽取与形式化。可探索从剧本、分镜和用户规格中自动构建前提依赖图，把 Replan 的约束从保护性 K 扩展到更完整的因果图、角色知识状态和时间逻辑。
8. 跨领域迁移是推测性方向：分层评审、受限修订和经验记忆的 harness 可能迁移到科学传播或教学视频等需要严格前提一致性的长视频制作，但论文没有验证这类应用。

Q7: 总结一下论文的主要内容

一、问题与动机。论文研究长视频视听叙事中的跨镜头因果一致性。长故事不仅要求每个镜头质量合格，还要求当前镜头通过动作和对白传达后续事件依赖的信息；后续镜头可能依赖前序事件的因果前提。论文用 31 镜头《崂山道士》改编说明：Wang Sheng 的求教和训练是后来在家演示法术的前提；生成时若对白被截断、动作被遮挡或台词由错误角色声音说出，观众就会失去理解后续事件所需的上下文。现有计划驱动生产先建立计划再生成，候选质量控制则在既定计划内按评估选候选；论文指出两者都可能继续规划依赖已遗漏前提的事件，因此需要把当前镜头修订与剩余故事重规划联动，并复用制作经验。
二、方法主线。R3 Video Agent 是一个在固定生成模型下运行的 agentic harness，核心是 Revise、Replan 和 Remember。系统从用户规格 u、保护性要求 K 与预算 B 开始，先开发并审查剧本、规划场景与镜头、注册素材；每个镜头显式携带事件、动作、对白、说话人、时长、引用素材和叙事前提。K 保护关键事件与因果依赖、角色身份、结局、指定逐字对白及说话人、创作约束，其他决策保持可编辑。提交 t 个镜头后的状态为 X_t = (H_t, P_t, A_t, M_t, B_t)，分别表示已选媒体与评审、剩余剧本与镜头计划、素材注册表、制作经验和剩余预算；局部上下文 ℓ_t 概括最近镜头，S_t 概括包含已观察事件和未解决前提的完整前缀。
三、评审与三项操作。分层视听评审接口把“观察到什么”与“是否满足制作要求”分开，综合视觉证据、语音验证和视听一致性检查。Revise 在当前镜头预算内根据反馈修订并重生成，执行检索经验、编译校验请求、生成、评审、更新候选和记忆的迭代，最后按 Eq. (4) 提交或停止。Replan 在周期性或前提检查点触发，用已提交序列和评审更新剩余剧本、镜头序列、时序与素材，同时保留已提交镜头并尊重原始故事因果结构与创作意图；若没有可行修复但还能继续，则带警告生产并记录缺失前提。Remember 记录上下文、反馈、干预和结果，在同一故事内检索；片段还指出早期成功不保证新媒体成功，持续或不确定发现可作为先前尝试的局限。
四、生产算法。Algorithm 1 逐轮刷新前缀摘要与记忆中的后续事项，检查下一镜头前提，必要时 Replan，再重新选择镜头并复核前提；随后准备当前镜头与候选，进入 Revise 内循环；提交后推进剩余计划、扣除实际时长并写回记忆。剩余计划为空时组装成片并报告完成及未解决发现。
五、实验主线。论文新建 LAVStoryBench，以 film-level VLM ratings 评估 11 个维度，包括 ID、Craft、Voice、Audio、Src、Narr、Dlg、AV、Dram、Emo 和 Theme；视觉评审使用按时间采样帧，音频评审使用连续 30 秒单声道片段。Table 1 可见 AniMaker 与 MovieAgent 两行对比，但 R3 行和部分数值在提供片段中被截断。摘要和结论声称 R3 改善了叙事连贯性、视听一致性和故事保真度。
六、结论与局限。论文把 R3 定位为不更新生成模型的生产时自我改进框架，并承认 Remember 的经验复用目前局限于单个故事，未来需要跨故事迁移制作知识。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与 agent 方向直接重合：论文不仅使用 VLM 做评估，还把专长拆成 Revise、Replan、Remember 三个可执行操作，并用状态、预算、保护约束和主循环组织成长时程制作代理。

## 基本信息

- 作者：Chen Zhao, Yahui Zhao, Hongyu Li, Qilong Huang, Daqin Chen, Zhuoliang Kang, Xiaoming Wei, Ying Tai
- 机构：南京大学（由摘要中的 NJU-PCALab 代码仓链接推断；作者单位与院系在提供片段中未显式给出，需回原文确认）
- 来源：arxiv
- 主题/分类：cs.CV
- 日期：2026-12-14
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.21802v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了 24 个 PDF 语义检索命中片段，并优先按 field_evidence_map 的字段锚点组织；对被截断的 Table 1、公式 (4)/(5) 与缺失的 Related Work 信息，已在对应字段标注证据缺口。
