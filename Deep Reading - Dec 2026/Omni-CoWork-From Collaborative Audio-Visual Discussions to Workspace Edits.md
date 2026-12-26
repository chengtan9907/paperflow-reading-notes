---
user_id: "cheng tan"
paper_id: 25550
arxiv_id: "2612.33997v1"
title: "Omni-CoWork: From Collaborative Audio-Visual Discussions to Workspace Edits"
institution: "元数据未披露作者单位；Introduction 脚注显示部分作者的工作完成于阿里巴巴（Alibaba）实习期间，完整机构信息需回原文确认。"
publish_date: "2026-12-21"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.33997v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.33997v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-26T14:34:52"
---
# Omni-CoWork: From Collaborative Audio-Visual Discussions to Workspace Edits

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：llm agents · audio-visual discussion · workspace editing · collective decision making

## 一句话总结

论文提出 Omni-CoWork 基准，要求智能体从多人音视频讨论中恢复群体最终决策并落实为可验证的工作区编辑，同时保留不应改动的内容；在 124 个人工录制任务和 1,213 个合成任务上，七种智能体的成功率最高仅 4.0% 与 24.3%，核心瓶颈被定位为连接集体意图与工件执行的 grounded collective reasoning。

## 摘要

> Large language model (LLM) agents can substantially support collaborative work by assisting with coding, document editing, and content creation. However, when teams discuss changes around shared artifacts, users must still consolidate their evolving decisions into explicit instructions before delegating edits to agents, adding effort and delaying execution. This raises a key question: can agents infer and implement a group's final decisions directly from audio-visual discussions into workspace edits? To explore it, we introduce \textbf{Omni-CoWork}, a benchmark for translating collaborative audio-visual discussions into verifiable workspace edits. It contains 124 tasks with human-recorded views and 1,213 synthetic tasks, with executable checks assessing both required changes and preservation constraints. Across seven agents, task success reaches at most 4.0\% and 24.3\% on the two splits, respectively, whereas substantial gains with gold instructions point to intent understanding as a major bottleneck. Investigating this bottleneck, we find that richer audio-visual descriptions alone remain insufficient: task success improves when agents ground discussion references in artifacts and revisit evidence during execution. These findings highlight the need for \emph{grounded collective reasoning}: recovering final collective decisions, grounding them in artifacts, and verifying their realization as the workspace evolves. We translate these requirements into an Omni-CoWork skill that yields consistent gains on two agents but leaves most tasks unsolved, underscoring the need for more effective methods to bridge the gap to reliable practical use.

Q1: 这篇论文试图解决什么问题？

1. 现实动机：团队围绕共享工件（代码仓库、文档、设计稿等）讨论修改时，最终决策往往不是某一句现成指令，而是在提出、修订、撤回和闲聊中逐步形成的。现有工作流要求用户先把这些演化中的决策人工整理成“改什么、保留什么”的显式请求，智能体才能执行；这一步既增加认知负担，也延迟执行。论文要消除的是这个“人工需求整理”环节，而不是简单把录音转成文字。
2. 核心研究问题：智能体能否直接从协作音视频讨论中推断出群体的最终决策，并将其实现为工作区编辑？这要求同时完成四件事：区分最终被接受的决策与被撤回、未采纳的提案；把讨论中的口语指代和模糊描述绑定到可编辑工件中的具体文件、段落或字段；识别必须保持不变的内容，避免越权修改；在工作区状态变化后验证修改是否真正落实。
3. 为什么这不是普通的会议理解：会议摘要、会议问答或音视频描述通常只要求输出对讨论的描述或解释，而 Omni-CoWork 评价的是最终工作区。理解必须导致正确编辑，且不能破坏受保护内容；因此任务同时考验多模态感知、多主体决策追踪、指代消解、工具使用、编辑规划和约束保持。论文将这一能力概括为 grounded collective reasoning：恢复集体最终决策、把决策 grounded 到工件、并在工作区演化中验证其实现。
4. 评测缺口：SWE-bench Pro 和 TheAgentCompany 等基准从显式任务描述开始，绕过了从讨论中恢复需求的阶段；现有音视频理解工作又往往以描述或判断为输出，不对“理解是否转化为正确工作区状态”做结果性检验。论文因此把任务定义为：给定初始工作区和一段讨论记录，要求智能体推断最终决策并编辑工作区，再用可执行检查验证必需修改与保留约束。
5. 隐含难点与边界：讨论可能包含被撤回的提案、与任务无关的闲聊、多个近似文件中的干扰项、跨模态指代（例如“左边那个版本”或“刚才屏幕上那一段”）、以及必须保留的格式或内容约束。若智能体只做转录或摘要，容易把已撤回提案当作最终决策；若只依赖文本转录，容易丢失屏幕共享或语气中的决策状态信息；若执行后不复核，则可能在动态工作区中漏改或误改。这些难点共同构成从“理解讨论”到“可靠执行”的鸿沟。

Q2: 有哪些相关研究？

1. LLM 智能体与显式指令依赖：论文在 Introduction 中把编程智能体（Wang et al., 2025a）、文档编辑智能体（Zhang et al., 2025）和内容创作智能体（Zheng et al., 2025）列为相关方向，并指出它们仍依赖显式用户指令（Ma et al., 2025）。这意味着现有智能体能力评估大多从“任务已经说清楚”开始，而不是从“任务还在讨论中”开始。
2. 协作讨论与需求恢复：论文引用 Ju & Aral (2025) 说明需求常围绕共享工件在讨论中涌现；引用 da Silva & Gama (2026) 强调需要区分最终决策与被丢弃的提案；引用 Wang et al. (2025b) 强调把讨论中的指代 grounded 到可编辑工件。这三条构成了 Omni-CoWork 的问题分解：决策状态识别、工件 grounding、保留约束识别。
3. 智能体基准：论文明确对比 SWE-bench Pro（Deng et al., 2026）与 TheAgentCompany（Xu et al., 2025），指出这些基准从显式任务描述开始，因而绕过了 requirement recovery。Omni-CoWork 的差异在于：输入不是任务说明，而是音视频讨论；输出不是补丁文本或对话回答，而是工作区最终状态；评价不是只看任务是否完成，还检查是否保留了不应改动的内容。
4. 多模态/全模态理解：References 检索片段出现 omnimodal understanding for multimodal LLMs（ICLR 2026）的引用，但作者与标题在片段中被截断，无法可靠归属。论文对这类工作的定位是：其输出通常描述或解释录制内容，而 Omni-CoWork 评价理解是否转化为正确工作区编辑，并把音视频理解与智能体执行连接起来。
5. 相邻研究谱系（合理推断）：与会议理解、多模态对话摘要、计算机使用/GUI 智能体、代码仓库编辑基准、约束满足与可验证执行等方向存在交叉。给定材料未完整列出这些文献，因此只能按领域关系归类，不能据此断言论文逐一比较了哪些基线。
6. 证据边界：目前可见的 Related Work 信息主要来自 Introduction 的引用句与 References 片段；论文正式 Related Work 章节在给定材料中为空。因此上述谱系是“论文明确引用 + 领域合理推断”的混合，具体对比对象和实验基线需回原文核对。

Q3: 论文如何解决这个问题？

1. 任务定义：Omni-CoWork 把任务定义为“初始工作区 + 一段协作音视频讨论 → 最终工作区”。智能体需要从讨论中恢复群体最终决策，执行必要修改，并保持不应改动的内容；评价对象是工作区结果，而不是摘要或对话回答。
2. 数据构造：论文构建 124 个人工录制任务和 1,213 个合成任务。检索片段显示，每个任务从一个专业场景开始，场景指定工件类型、文件清单和拟议修改；随后实例化初始工作区。构造要求包括：初始文件必须真实、自洽且中性，不能含提示答案的注释、TODO 或占位符；至少包含一个干扰文件；只有被接受的提案才能改动参考文件。
3. 讨论与决策建模：片段提到 Table 1 中存在 RETRACT、CHITCHAT 等提案/发言类型，每个提案指定目标与预期修改，而最终决策决定哪些修改要应用、哪些内容要保留；这些决策进一步定义参考工作区和保留约束。完整类型表在给定材料中不可见，因此不能断言只有这两类。
4. 可执行评价： benchmark 用可执行检查同时评估 required changes 和 preservation constraints，并把编辑结果区分为 DONE（正确完成）、MISSING（应改未改）、WRONG（改错）和 OVERREACH（修改了讨论未提及的文件/内容）。这使评价从“理解得像不像”转向“工作区对不对”，并能暴露越权修改和漏改。
5. 输入与工具接口：检索片段提到 perception model、tool-use 预算、transcripts 与 annotations 等条件，说明智能体可通过工具检查工作区、调用感知模型处理音视频证据；实验还比较了用 annotations 替代 transcripts、提供 decision status 等输入条件。具体接口协议在给定 Method 正文中缺失，需回原文核对。
6. Grounded collective reasoning 与 skill：作者把发现归纳为三项要求：恢复最终集体决策、把决策 grounded 到工件、在工作区演化中验证实现。基于此蒸馏出 Omni-CoWork skill，并在两个智能体上验证；但给定片段未展示 skill 的具体算法、提示结构或工具编排，只能确认它带来“consistent gains”且多数任务仍未解决。
7. 方法边界：论文的方法主文在给定材料中为空，以上主要依据摘要、Introduction 和 References 检索片段整理；因此不能把某些实现细节（例如具体感知模型、编辑工具、预算数值）当作论文已明确陈述的事实。

Q4: 论文做了哪些实验？

1. 评测对象与 split：在 124 个人工录制任务与 1,213 个合成任务上评测七种智能体；摘要报告两个 split 的任务成功率最高分别为 4.0% 与 24.3%。检索片段提及 Claude、Gemini、Opus 等模型，但完整七智能体清单在给定材料中不可见。
2. 诊断条件一：gold instructions。论文向智能体提供人工给出的正确编辑指令，以区分“感知/执行能力”与“从讨论恢复意图”的瓶颈。片段显示，对 Opus，gold instructions 将 perception errors 从 28.6% 降到 7.2%，将 localization errors 从 22.4% 降到 6.5%（均为占全部任务的比例）。
3. 诊断条件二：更丰富的音视频描述。摘要指出，仅提供更丰富的 audio-visual descriptions 仍不足；任务成功率提升来自把讨论指代 grounded 到工件，并在执行中 revisit evidence。
4. 输入表征消融：检索片段显示，引入 decision status 后，Gemini 的任务成功率从 4.1% 提升到 23.1%；用 annotations 替换 transcripts 再带来 0.7 与 8.6 个百分点的提升，达到 34.3% 与 31.7%。按数值可合理推断这两个结果分别对应 Claude 与 Gemini（Gemini 从 23.1% + 8.6 个百分点到 31.7%），但片段被截断，Claude 的起点需回原文确认。
5. 错误分析：Figure 5a 比较 MISSING 与 WRONG 的检测/识别召回：Claude 从 47.4% 降到 22.7%，Gemini 从 66.4% 降到 43.2%。论文用 DONE/MISSING/WRONG/OVERREACH 分类统计编辑结果，并分析 perception、localization、tool-use loop 等失败来源。
6. 工具使用与预算：片段提到 budget-exhaustion 类失败中，66.9% 是反复调用 perception model 直到预算耗尽；该片段前缀被截断，具体分母和适用智能体需回原文确认。
7. 技能实验：作者把 grounded collective reasoning 要求蒸馏为 Omni-CoWork skill，在两个智能体上取得一致增益，但多数任务仍未解决；具体增益数值在给定片段中未完整给出。
8. 部分完成指标：片段提到 Claude 在 human-recorded 任务上 E-Rate 为 43.3%，但 E-Rate 定义在给定材料中未展开；这与整体 task success 很低形成张力，说明“完成部分编辑”与“完整正确且不越权”之间仍有距离。

Q5: 发现了什么实验现象？

1. 主结果呈现明显 split gap：人工录制任务最高成功率仅 4.0%，合成任务最高 24.3%。这表明合成数据上的表现不能直接外推到真实录制讨论，真实音视频中的口音、重叠发言、指代模糊、屏幕共享噪声和决策演化可能显著增加难度。
2. Gold instructions 带来大幅提升，指向“意图理解”而非单纯“感知/执行”是主要瓶颈：对 Opus，感知错误从 28.6% 降到 7.2%，定位错误从 22.4% 降到 6.5%。但即使有 gold instructions，错误仍未归零，说明感知与定位仍是次级瓶颈，不能把问题完全归结为“听懂讨论”。
3. 更丰富的音视频描述不是充分解：论文发现，单纯增强描述仍不足以提升任务成功率；真正有效的是把讨论中的引用 grounded 到工件，并在执行过程中回看证据。这提示“多模态感知质量”与“可执行意图恢复”是两个不同维度，前者提升不一定自动转化为工作区编辑正确率。
4. 决策状态信息价值很高：检索片段显示，提供 decision status 可使 Gemini 从 4.1% 提升到 23.1%；进一步把 transcripts 换成 annotations 后达到 34.3% 与 31.7%。这说明“哪些提案被接受/撤回”的状态信息，以及更结构化的标注，能显著降低意图歧义；但即使如此，两个智能体仍远低于可靠使用水平。
5. MISSING 与 WRONG 存在不对称：Figure 5a 显示，Claude 的召回从 47.4% 降到 22.7%，Gemini 从 66.4% 降到 43.2%（按原文语序对应 MISSING 检测与 WRONG 识别）。智能体更容易发现“应改未改”，却更难识别“改错了”或“改到了不该改的地方”，这直接关联 preservation constraints 与 OVERREACH 风险。
6. 失败模式不只是“没听懂”：66.9% 的 budget-exhaustion 失败表现为反复调用 perception model 直到预算耗尽，说明感知困难会转化为长时间工具循环，消耗预算并阻塞编辑执行。这类“工具使用行为失败”与“语义理解失败”相互耦合。
7. 部分完成与整体成功之间存在张力：Claude 在 human-recorded 上 E-Rate 达到 43.3%，但整体 task success 仍很低；这意味着智能体可能完成了相当比例的部分编辑，却因漏改、错改或越权修改而无法通过完整检查。E-Rate 的具体定义需回原文确认，不能直接等同于任务成功率。
8. 保留约束与越权修改是核心评价维度：OVERREACH 类别的存在说明，仅仅“把要求改的地方改了”不够，修改未提及的文件或内容会被判错。这使任务更接近真实协作中的“最小必要修改”要求，也提高了对工件 grounding 和范围控制的要求。
9. 技能蒸馏的增益有限但方向一致：Omni-CoWork skill 在两个智能体上均有提升，说明 grounded collective reasoning 的部分原则可被工程化；但多数任务仍未解决，表明仅靠提示/技能封装不足以跨过可靠性门槛，需要更系统的方法设计。

Q6: 有什么可以进一步探索的点？

1. 方法层：开发真正的 grounded collective reasoning 智能体，包括显式维护“提案—状态—最终决策”的决策图谱，把讨论中的指代持续绑定到工件节点，并在每次编辑后重新检查保留约束。关键不是再加一个摘要器，而是把决策状态、工件状态和执行状态放在同一表示中联合推理。
2. 多模态感知层：提升多人重叠发言、说话人归属、屏幕共享内容、光标/高亮/拖拽等视觉指代、跨模态共指（“这个”“左边那个”“刚才那段”）的识别；研究感知置信度与编辑决策的耦合，避免感知错误直接转化为错误编辑。
3. 长程证据回看：论文发现 revisit evidence 有效，后续可研究何时回看、回看哪一段、如何增量维护证据记忆；结合检索式记忆、时间戳对齐和决策状态变化检测，减少重复调用 perception model 导致的预算耗尽。
4. 保留约束与安全编辑：把 preservation constraints 显式建模为可验证约束，研究最小必要修改、修改范围预测、越权修改检测、回滚与审计；在真实部署中还需考虑权限控制、敏感文件保护和人类确认机制。
5. 评测扩展：扩大人工录制任务规模，覆盖更多语言、领域、会议形态和工件类型；增加真实长会议、多人争论、撤回后重启、隐含决策、跨文件依赖、对抗性干扰文件等场景；报告更细的错误分类、成本/时延、工具调用次数和置信度校准。
6. 训练与反馈：探索用可执行检查作为奖励进行过程监督或强化学习，训练智能体预测“下一步应编辑哪个工件、应保留什么、何时需要回看证据”；也可研究从 human-recorded 到 synthetic 的迁移与反向验证。
7. 智能体架构：把 planner、executor、verifier 分离，引入编辑前影响分析、编辑后差异审查、约束检查器和失败恢复策略；研究多智能体分工（记录员、决策追踪者、工件定位者、执行者、审查者）是否优于单智能体。
8. 部署与跨领域：将基准扩展到软件工程、设计评审、数据科学、科研协作等场景；同时研究隐私、同意、会议记录留存、版权和审计责任。对生物医学等高风险领域，还需额外验证领域约束与可追溯性，不能只依赖通用编辑成功率。

Q7: 总结一下论文的主要内容

1. 研究动机与问题定位：论文从 LLM 智能体在协作工作中的使用方式切入。现有编程、文档编辑和内容创作智能体通常需要用户给出显式任务说明；但团队围绕共享工件的讨论中，需求是在多轮对话中逐步形成的，包含提出、修改、撤回和闲聊。用户若要把这些演化中的决策整理成“改什么、保留什么”的指令，既费时又延迟执行。论文提出的核心问题是：智能体能否直接从协作音视频讨论中推断群体最终决策，并实现为可验证的工作区编辑。
2. 问题为何不同于已有基准：SWE-bench Pro 和 TheAgentCompany 等基准从显式任务描述开始，绕过了 requirement recovery；会议理解或音视频描述工作通常输出描述或判断，而不检验理解是否转化为正确工作区状态。Omni-CoWork 把评价对象改为工作区最终状态，要求智能体在恢复意图的同时识别保留约束，避免改错或越权修改。
3. 基准设计：Omni-CoWork 包含 124 个人工录制任务和 1,213 个合成任务。每个任务提供初始工作区和一段音视频讨论；智能体需要推断最终决策并编辑工作区。检索片段显示，任务构造从专业场景开始，指定工件类型、文件清单和拟议修改；初始文件要求真实、自洽、中性，不能含提示答案的注释、TODO 或占位符，并至少包含一个干扰文件；只有被接受的提案才能改动参考文件。讨论中的提案类型至少包括 RETRACT 与 CHITCHAT，最终决策决定应用哪些修改、保留哪些内容，并据此定义参考工作区和保留约束。
4. 评价设计： benchmark 用可执行检查同时评估 required changes 与 preservation constraints，并把结果分为 DONE、MISSING、WRONG、OVERREACH。DONE 表示正确完成，MISSING 表示应改未改，WRONG 表示改错，OVERREACH 表示修改了讨论未提及的文件或内容。这种结果性评价把“理解”与“执行”绑定起来，也把“不要改什么”纳入成功标准。
5. 主要实验结果：在七种智能体上，两个 split 的任务成功率最高分别为 4.0% 与 24.3%。Gold instructions 带来显著提升：对 Opus，感知错误从 28.6% 降到 7.2%，定位错误从 22.4% 降到 6.5%。这说明从讨论中恢复意图是主要瓶颈，而不是单纯的感知或执行能力不足。
6. 瓶颈分析：论文发现，更丰富的音视频描述仍不足；任务成功率提升来自把讨论中的指代 grounded 到工件，并在执行中 revisit evidence。检索片段显示，decision status 使 Gemini 从 4.1% 提升到 23.1%；用 annotations 替换 transcripts 再提升 0.7 与 8.6 个百分点，达到 34.3% 与 31.7%。但即使有这些改进，智能体仍远低于可靠使用水平。
7. 错误与失败模式：Figure 5a 显示 MISSING 与 WRONG 检测之间存在持续差距：Claude 的召回从 47.4% 降到 22.7%，Gemini 从 66.4% 降到 43.2%。片段还显示，budget-exhaustion 类失败中 66.9% 是反复调用 perception model 直到预算耗尽；Claude 在 human-recorded 任务上的 E-Rate 为 43.3%，但整体成功率仍低，说明部分编辑与完整正确之间存在张力。
8. 方法启示与 skill：作者把发现归纳为 grounded collective reasoning 的三项要求：恢复最终集体决策、把决策 grounded 到工件、在工作区演化中验证实现。基于此蒸馏出 Omni-CoWork skill，在两个智能体上取得一致增益，但多数任务仍未解决。论文因此强调，需要更有效的方法把集体意图与执行连接起来，才能达到可靠的实际使用。
9. 论证主线：论文先指出“人工整理讨论决策”这一现实摩擦，再论证现有基准绕过了需求恢复，随后构建以工作区结果为导向的 Omni-CoWork，最后通过 gold instructions、输入表征消融、错误分析和 skill 实验，把瓶颈定位到 grounded collective reasoning。其核心主张是：多模态理解必须落到工件和执行验证上，否则“听懂讨论”不等于“改对工作区”。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与用户画像中的 agent 方向直接相关（权重 0.10）：论文关注智能体如何从非显式讨论中恢复意图并执行工作区编辑，属于 agentic multimodal understanding 与工具使用交叉问题。

## 基本信息

- 作者：Hongcheng Liu, Donghua Cai, Yuxin Liu, Yunfei Chu, Xun Gong, Yiheng Chen, Yuhao Wang, Yusheng Liao, Qize Yang, Jin Xu, Yu Wang
- 机构：元数据未披露作者单位；Introduction 脚注显示部分作者的工作完成于阿里巴巴（Alibaba）实习期间，完整机构信息需回原文确认。
- 来源：arxiv
- 主题/分类：cs.CL
- 日期：2026-12-21
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.33997v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了 PDF 语义检索证据（Introduction 与 References 片段），并优先采用检索片段；由于给定 PDF 文本的 Method/Results 正文为空，部分细节依据摘要与检索片段归纳，并已在相关字段标注证据缺口。
