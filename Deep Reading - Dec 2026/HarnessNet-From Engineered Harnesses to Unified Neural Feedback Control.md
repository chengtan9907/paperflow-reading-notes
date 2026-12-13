---
user_id: "cheng tan"
paper_id: 24486
arxiv_id: "2612.12582v1"
title: "HarnessNet: From Engineered Harnesses to Unified Neural Feedback Control"
publish_date: "2026-12-08"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.12582v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.12582v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-14T00:16:09"
---
# HarnessNet: From Engineered Harnesses to Unified Neural Feedback Control

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：llm agent · harness learning · neural feedback control · behavior cloning

## 一句话总结

HarnessNet 把 LLM agent 的 harness 从部署后固定的手工或搜索控制程序，转化为围绕冻结 LLM 学习的神经反馈控制器：逐步读取历史并发出可执行控制，先模仿工程化 harness，再用任务结果做 group-relative 强化学习，在 AppWorld 上把模仿的 86.0% 提升到 91.2%。

## 摘要

> An LLM agent is shaped not only by its language model, but also by the harness that runs it: the control logic that decides what context the model sees, which proposed commands are executed, when to call the model again, and when to stop. These decisions are central to long-horizon agent performance, yet existing harnesses are typically hand-engineered or obtained through search over harness programs, and remain fixed after deployment. We introduce HarnessNet, a neural feedback controller that learns the harness while keeping the LLM frozen. At each step, HarnessNet reads the interaction history and emits one executable control: request the LLM, execute a previously proposed command, read an environment output, or finish. Controls can reference earlier replies or observations instead of regenerating them, allowing long outputs to be reused exactly. The controller is first trained to imitate an engineered harness, then improved from task success by comparing multiple attempts on the same task, without gradients through the LLM or environment. On AppWorld, HarnessNet matches and then surpasses engineered control. Imitation alone reaches 86.0% success on all 57 development tasks, matching the Meta-Harness baseline under the same budgets. Two reward-driven updates from only 48 training attempts raise success to 91.2%, outperforming both the imitation controller in the same evaluation and the engineered harness. The newly solved tasks mainly come from cases where imitation previously produced invalid controls or exhausted its interaction budget, showing that learning improves how the agent is run rather than the frozen LLM itself.

Q1: 这篇论文试图解决什么问题？

一、问题定位
LLM agent 的成败不只由底座模型决定，还由运行它的 harness 决定。harness 是围绕模型的控制程序：决定模型看到什么上下文、哪些模型提议的命令真正执行、失败后如何重试或恢复、何时再次调用模型、何时终止。长程任务（如跨应用结算共享账单）中，模型可能写得出正确 API 调用，但若 harness 选择错误的观察、执行了非法命令、在失败后不恢复或过早耗尽预算，任务仍会失败。论文的核心问题因此是：能否把 harness 本身学成一个控制策略，而保持 LLM 冻结？

二、现有做法的结构性问题
现有 harness 主要有两条路：人工工程化（prompts、rules、code）或把 harness 当作程序搜索空间做搜索。二者共同点是部署后固定：它们把“如何运行 agent”的知识编码在人类写的规则或搜索得到的代码里，不能从部署后的任务结果中继续学习。由此产生三个问题：（1）工程成本高且依赖专家先验；（2）搜索到的程序对训练分布外任务脆弱；（3）固定 harness 无法根据失败模式调整执行、重试和停止策略。

三、论文拆出的研究问题
（1）行为克隆能否从工程化 harness 继承一个可竞争的控制策略？（2）仅用任务级结果反馈、通过比较同一任务的多次尝试，能否在模仿之上改进控制，而不需要穿过 LLM 或环境的梯度？（3）学习到底改变了什么：是模型能力，还是控制层的操作选择、执行行为与预算使用？

四、问题设定中的关键约束
动作是离散、可执行的控制，不是自由文本；每步只发一个控制。控制可以引用更早的回复或观察，由运行时精确复制，避免让 LLM 重新生成。LLM 与环境都不可微，学习信号只有任务成功或失败；训练任务与评估任务按 family 分离，试图测试控制层泛化。任务有明确预算：40 次 LLM 请求、80 次环境执行、256 个控制、1800 秒；控制策略必须学会在预算内停止。

五、隐含假设与可能薄弱处
（1）假设 harness 可以建模为“历史→控制”的离散策略，且控制空间足够覆盖关键决策；若真实瓶颈在感知或工具语义，控制层学习可能不够。（2）假设工程化 harness 是合格教师；教师未覆盖的失败模式只能靠稀疏结果反馈，样本效率存疑。（3）假设任务级成功信号可靠；若评估器有噪声或可被 reward hacking，学习会偏离真实能力。（4）实验只覆盖 AppWorld 加一个冻结 LLM；86.0/91.2 的结论不能直接外推到开放网页、多模态、科学工作流或不同模型家族。（5）摘要称“matches and then surpasses engineered control”，但基线是 Meta-Harness 在同一 runtime、同一预算下的复现；这不是与所有 harness 工程方法的全面比较。

六、一句话问题定义
把 agent 的 harness 从“部署后固定的手工或搜索程序”转变为“围绕冻结 LLM 的、可从稀疏任务结果中学习的神经反馈控制器”，并用同预算的 AppWorld 实验检验它能否匹配并超过工程化控制。

Q2: 有哪些相关研究？

一、LLM agent 的 harness 或 control layer
论文把 harness 定义为围绕 LLM 的控制程序，负责上下文选择、命令执行、失败处理和终止。相关研究包括 agent 框架、工具调用、工作流编排、运行时 middleware。与多数工作不同，本文不把控制逻辑写在固定 prompt 或 rule 中，而是学习一个神经控制器。

二、Harness engineering 与 harness search
最直接的相关工作是 Meta-Harness（Lee et al., 2026）：通过人工工程化或程序搜索得到 harness，并在部署后保持不变。论文把 Meta-Harness artifact 同时当作教师和同预算基线。与搜索的区别是：搜索在程序空间找一次，部署后不更新；本文用神经控制器从任务结果中继续学习。

三、RL for LLM agents
传统路线训练 LLM 本身（RLHF、agent RL），需要梯度或权重更新；本文保持 LLM 冻结，只训练外围控制器。相关算法 RLOO、GRPO 属于 group-relative policy optimization，用同一任务多次 rollout 的相对结果做优势估计；本文把它们用于控制器，而不是 LLM。

四、Imitation learning 与 behavior cloning
先 BC 再 RL 是经典策略学习范式；本文用工程化 harness 生成示范，解决冷启动和稀疏奖励。相关挑战包括分布偏移、教师上限和复合错误；论文用少量结果反馈修补。

五、结构化动作与程序化控制
将控制分解为 operation 与 executable arguments，类似分层策略或结构化动作空间；控制可引用历史文本，类似变量绑定或内存引用。与程序合成、神经程序解释器、workflow orchestration 有概念联系。

六、基准与评价
AppWorld（Trivedi et al., 2024）提供可执行应用交互和任务族；本文用 57 个开发任务、19 个 families。相关评价问题包括同预算比较、任务族划分、失败模式分析。

七、相邻方向
层级 RL、稀疏奖励信用分配、agent safety 与 permissions、context 与 memory management、test-time control。论文没有在提供片段中展开这些文献；以上分类是根据摘要、引言、结果和讨论重建的，Related Work 原文未提供，具体引用需回原文核对。

Q3: 论文如何解决这个问题？

一、总体架构
HarnessNet 是围绕冻结 LLM 的神经反馈控制器。LLM 不更新；控制器读取交互历史，每步输出一个可执行控制。运行时执行控制、维护历史并执行预算检查。实验中的控制器是 Qwen3.5-4B 加 LoRA（rank 64），被控制的 LLM 是冻结的 deepseek-v4-flash，temperature 0，响应上限 8000 tokens。

二、控制动作空间
每步从四类控制中选一个：（1）request the LLM：请求模型生成或继续；（2）execute a previously proposed command：执行此前模型提出但尚未执行的命令；（3）read an environment output：读取环境返回；（4）finish：结束任务。控制是离散的且必须可执行；这使控制器可以直接决定“何时让模型想、何时执行、何时看结果、何时停”。

三、精确引用机制
控制可以引用更早的回复或观察，而不是让 LLM 重新生成。运行时按引用复制原文。这解决长输出重复生成的成本和保真问题：模型只生成一次，后续控制复用同一文本；控制器学会“引用”而不是“复述”。

四、结构化分解
论文把历史因子化为 control state，再把控制因子化为 operation 与其 executable arguments。直观上，先决定“做什么”（请求、执行、读取、结束），再决定“怎么做”（参数、引用哪个历史片段）。片段还显示 direct-text 与 hidden-state 两种控制器变体；hidden-state 变体冻结 BC 组件，加入带零输出投影的 Δρ 残差（具体实现需回原文核对）。

五、训练阶段一：行为克隆
用工程化 harness（Meta-Harness artifact）作为教师，收集示范，训练控制器模仿其控制序列。目标是继承基本能力：发出合法控制、引用合法历史、保持合理操作顺序。没有这一步，稀疏任务奖励很难探索到可用策略。

六、训练阶段二：结果驱动的 group-relative RL
从 BC checkpoint 出发，在 12 个与开发集 family 不相交的训练任务上，每个任务采样 4 条轨迹（temperature 1.0），共 48 条。RLOO 与 GRPO 共享这些 rollout、模仿数据、minibatch 顺序和 trust bounds，只差优势估计器。学习信号是任务成功，不需要穿过 LLM 或环境的梯度；通过比较同一任务的多次尝试，强化“跑赢组内平均”的控制选择。

七、运行时边界
权限、执行限制、以及“命令是否真的来自 LLM”的检查不在学习控制器内；这些由外部 runtime 负责。控制器学习的是运行策略，不是安全策略。

八、设计权衡
冻结 LLM 适合 API 模型、成本低、避免灾难性遗忘；但控制器与 LLM 能力解耦，控制器不能改变模型知识。离散控制加引用提高可执行性和复用性；但控制空间设计、引用解析、历史管理都增加工程复杂度。BC 加 RL 样本效率高；但受教师上限和奖励稀疏性限制。

Q4: 论文做了哪些实验？

一、基准与任务
AppWorld：agent 通过可执行交互操作应用完成日常任务。开发集 57 个任务，来自 19 个 task families，每个 family 3 个变体。指标是 evaluator task success。

二、模型与运行时
控制器：Qwen3.5-4B 加 LoRA rank 64。被控制 LLM：冻结的 deepseek-v4-flash，temperature 0，8000-token response limit。每任务预算：40 次 LLM 请求、80 次环境执行、256 个控制、1800 秒。基线：Meta-Harness artifact，在同一 runtime、同样预算下运行。

三、三个研究问题
（1）BC 能否继承一个有竞争力的工程化 harness？（2）任务级结果反馈能否在模仿之上改进控制器？（3）学习改变了控制器的哪些 operation choices、execution behavior 和 interaction budget use？

四、训练协议
任务级实验用 direct-text controller。RL 从 BC checkpoint 开始；12 个训练任务来自与开发集不相交的 families；每任务 4 条 rollout，temperature 1.0，共 48 条轨迹。RLOO 与 GRPO 共享 rollout、模仿数据、minibatch 顺序、trust bounds，仅 advantage estimator 不同。开发任务不参与梯度。所有控制器从初始任务状态评估（片段截断，需核对完整协议）。

五、消融与分析
（1）模仿 vs 结果反馈：86.0 vs 91.2。（2）算法比较：RLOO vs GRPO；片段称 RLOO 在同 rollouts 上达到 86.0%，与摘要的 91.2% 对应关系需核对。（3）控制器变体：direct-text vs hidden-state；hidden-state 变体冻结 BC 组件并加零输出投影残差。（4）operation 与 argument 温度：operation temperature 0.3 时，某些 states 没有两个不同合法 operation；提高到 3 和 5 后 coverage 扩大到 9 和 15（片段中的计数单位未完整给出）。argument temperature 固定 0.3，每 state 8 个样本。（5）失败模式：新解决任务主要来自无效控制与预算耗尽；片段提到 “Learning repairs all three”，从上下文看更可能指三个 task variants，而非三类失败模式，具体指代需回原文确认。（6）个案：图 2 展示一个新解决任务，但轨迹细节未提供。

六、评价设计的关键点
同预算比较是核心：所有控制器在 40/80/256/1800 限制下评估，避免“多试几次”带来的虚假提升。训练与评估 family 分离：12 个训练任务来自与 dev 不相交的 families，试图测试控制策略的跨 family 泛化；但 dev 仍只有 57 个任务。提供片段只提到 development set；是否有独立 test set、是否用 dev 做模型选择未说明。未提供多次种子、置信区间、每 family 细分；这些是复核 86.0 与 91.2 稳定性的关键。

七、与哪些基线比
主要基线是 Meta-Harness engineered artifact；还比较 imitation controller 本身。片段没有列出其他 agent scaffold、不同 LLM、不同 controller 规模的基线。因此“surpasses engineered control”是特定基线、特定预算下的结论。

Q5: 发现了什么实验现象？

一、主结果
（1）行为克隆单独达到 86.0%（57 个开发任务全量），与 Meta-Harness 在同预算下持平。说明工程化 harness 的控制行为可以被神经控制器模仿到不损失任务成功率。（2）从 48 条训练轨迹、两次 reward-driven updates 后达到 91.2%，高于同评估下的模仿控制器和工程化 harness；绝对提升约 5.2 个百分点。（3）提升不是来自 LLM：LLM 始终冻结；新解决任务主要来自模仿阶段产生 invalid controls 或耗尽 interaction budget 的情形。学习改变的是“如何运行 agent”。

二、机制性现象
失败模式迁移：学习后 invalid controls 减少、预算耗尽减少，说明控制器学会了更合法的控制、在预算内更早或更合理地停止或恢复。片段称 “Learning repairs all three”，并称这些 variants 共享 coordination structure；从上下文看更可能指同一 family 的三个 task variants，而不是三类失败模式，具体需核对。小样本有效性：仅 48 条 rollout、少量保守更新即可改变任务结果；讨论解释为模仿已提供基本能力，结果反馈只需调整区分成功与失败的关键决策，如被拒命令后的恢复、预算耗尽前的停止。

三、RLOO 与 GRPO 的口径张力
Results 片段写 “RLOO, trained on the same rollouts, reaches 86.0%”；摘要和结论则说两次 reward-driven updates 达到 91.2%。这不必然矛盾，但对应关系不清：86.0 可能是 RLOO 的某配置或某步数，91.2 可能是 GRPO 或额外更新后的最佳结果。仅凭现有片段不能断言 RLOO 本身达到 91.2，也不能断言 reward learning 只带来 0 提升。阅读时必须核对表格中的算法、更新步数、评估选择，避免把 86.0 当作 RL 的最终值，或把 91.2 无条件归给 RLOO 单次更新。

四、操作多样性或温度现象
片段显示：每 state 8 个样本、argument temperature 0.3；operation temperature 0.3 时没有 state 有两个不同合法 operation；提高到 3 和 5 后 coverage 扩大到 9 和 15（计数单位未完整给出）。这暗示低温控制器在 operation 选择上过于集中，提高温度可增加合法操作覆盖；但片段没有给出这些温度对任务成功率的完整曲线，不能推断“温度越高越好”。

五、个案与新任务
片段提到图 2 的一个新解决任务，但没有给出完整轨迹；不能复述具体是哪类任务、控制器改了哪一步。可以确认的是作者用个案说明学习改变了控制序列，而非模型输出能力。

六、需要保留的反例或负结果
（1）模仿已经很强（86.0），RL 的增益是 +5.2；若方差大，这个增益的统计显著性需要核对。（2）RLOO 的 86.0 与 91.2 的口径差异是潜在混淆点，不能排除某类 RL 配置没有超过 BC。（3）只在 57 个 dev 任务上评估，未看到跨模型、跨环境、隐藏测试集的结果；不能排除对 AppWorld 或 Meta-Harness 的过拟合。（4）权限与执行检查不在控制器内，学习到的“成功”可能依赖外部 runtime 的硬约束，这不是完全端到端学习。

Q6: 有什么可以进一步探索的点？

一、跨环境与跨模型泛化
把控制器迁移到 web navigation、OS 操作、科学工作流、多模态工具等；测试同一控制器在不同冻结 LLM（大小、家族、API）上的可移植性。当前只用一个 deepseek-v4-flash，跨模型泛化是最大未知。

二、学习安全与权限
论文明确权限、执行限制、命令来源检查仍在控制器外。未来可把安全约束纳入学习目标（constrained RL、shielded RL），学习“拒绝执行”“请求确认”“回滚”等控制，而不是依赖外部硬编码。

三、在线与持续学习
部署后 harness 目前仍是固定的；可以研究在线适应、非平稳应用变化、持续从失败中学习，同时避免灾难性遗忘和 reward hacking。

四、信用分配与奖励设计
任务级 0/1 成功信号很稀疏；可研究 process reward、step-level verifier、反事实比较、hierarchical credit assignment。比较 RLOO 与 GRPO 之外的优势估计器，分析方差与样本效率。

五、控制器架构与规模
direct-text 与 hidden-state、controller 参数量、LoRA rank、记忆机制、operation 与 argument 分解的消融；控制器是否需要显式世界模型；能否蒸馏成更小模型。

六、与 harness 工程或搜索的关系
论文把工程、搜索、学习定位为互补。未来可研究：搜索提供多样化教师、学习修正搜索程序、两者交替迭代；以及 teacher-free 的冷启动。

七、评价与基准
需要隐藏测试集、更多任务 family、多 seed、置信区间、每 family 细分；比较不同预算下的 success-cost Pareto；加入安全、延迟、成本指标。

八、多 agent 与层级控制
把 harness 学习扩展到多 agent 协调、层级控制器、长期记忆；研究控制层之间的通信与信用分配。

九、理论理解
为什么少量结果反馈足够？控制层可学习性的条件是什么？教师质量、控制空间、任务分布如何影响样本复杂度？这些目前只有经验解释。

十、风险
学习到的控制可能利用评估器漏洞、绕过权限或产生不可解释行为；需要可解释性、审计、沙箱和人类监督。

Q7: 总结一下论文的主要内容

一、论文定位
HarnessNet 关注 LLM agent 的“运行层”而非“模型层”。作者主张：一个 agent 的表现不仅取决于语言模型，还取决于 harness——决定模型看到什么、哪些命令执行、失败如何处理、何时停止的控制逻辑。现有 harness 要么人工工程化，要么通过程序搜索得到，部署后固定，不能从任务结果中继续改进。论文问：能否在冻结 LLM 的前提下，把 harness 学成一个神经反馈控制器？

二、方法主线
HarnessNet 每一步读取交互历史，输出一个可执行控制：请求 LLM、执行此前提议的命令、读取环境输出、结束。控制可以引用更早的回复或观察，运行时精确复制原文，避免长输出重新生成。作者把控制分解为 operation 与 executable arguments，使“做什么”和“怎么做”分离；实验中有 direct-text 与 hidden-state 两种控制器变体。控制器用 Qwen3.5-4B 加 LoRA（rank 64）实现，被控 LLM 是冻结的 deepseek-v4-flash。

三、训练主线
两阶段：先行为克隆工程化 harness（Meta-Harness artifact），继承合法控制、有效引用和合理操作顺序；再从任务成功中学习。RL 阶段用 12 个与开发集 family 不相交的训练任务，每任务 4 条 rollout（temperature 1.0），共 48 条轨迹；RLOO 与 GRPO 共享数据、minibatch 顺序和 trust bounds，只差优势估计器。学习不需要穿过 LLM 或环境的梯度，属于“冻结模型加小型控制器”的轻量路线。

四、实验主线
AppWorld 开发集 57 个任务、19 个 families、每 family 3 个变体；预算为 40 次 LLM 请求、80 次环境执行、256 个控制、1800 秒；指标为 evaluator task success；基线为同 runtime、同预算的 Meta-Harness。作者问三个问题：BC 能否继承竞争性 harness；结果反馈能否超越模仿；学习改变了哪些操作、执行与预算行为。

五、关键结果
模仿单独达到 86.0%，与 Meta-Harness 持平；两次 reward-driven updates 从 48 条训练轨迹达到 91.2%，超过模仿和工程 harness。新解决任务主要来自模仿阶段无效控制或预算耗尽的情形，说明提升来自控制层，而非冻结 LLM。讨论解释：模仿提供基本执行能力，结果反馈只需调整成功与失败的分界决策，如被拒命令后的恢复、预算耗尽前的停止。

六、论证的强点
（1）问题切分清晰：把“模型能力”和“运行能力”分开，用冻结 LLM 控制变量。（2）控制空间可执行、可引用，工程上可落地；同预算比较避免“多调用”混淆。（3）先用 BC 解决冷启动，再用 group-relative RL 解决稀疏结果反馈，样本效率高。（4）失败模式分析把增益归因到 invalid controls 和 budget exhaustion，机制解释较具体。

七、需要打折扣的地方
（1）只在一个 benchmark、一个冻结 LLM 上验证；跨环境与模型家族未知。（2）训练仅 12 个任务、48 条轨迹；86.0 到 91.2 的统计显著性、方差、每 family 细分未在片段中给出。（3）RLOO 86.0 与 91.2 的对应关系在片段中有歧义，必须核对原表。（4）权限、执行限制、命令来源检查不在学习控制器内；这不是完整的端到端安全 agent。（5）评估主要在 development set；是否有 held-out test、是否用 dev 选模，影响泛化结论。（6）教师是 Meta-Harness；模仿上限受教师覆盖影响，结果反馈能否突破教师未覆盖的状态仍有限。

八、意义
论文把 harness 从“实现细节”提升为可学习对象，提出了一条与“训练更强 LLM”互补的路线：不更新模型，而是学习如何请求模型、执行命令、复用观察和停止。对 API 模型、成本敏感场景、长程 agent runtime 都有直接启发；但当前证据只支持“AppWorld 上、特定预算和模型组合下”的结论，外推需谨慎。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与你标注的 agent 方向直接重合：论文讨论 LLM agent 的运行时控制、工具执行、长程任务与失败恢复，属于 agent system 层面的核心问题。

## 基本信息

- 作者：ZiYi Dong, Hao Li, Weijian Deng, Yunhe Su, Liang Lin, Pengxu Wei
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.LG, cs.AI, cs.CL
- 日期：2026-12-08
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.12582v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 PDF 语义检索片段（Introduction、Results、Discussion、Conclusion），但 heuristic_draft 中出现的 RLPrompt 作者列表、把参考文献片段当作方法证据等明显为误配或噪声，已不作为事实依据；对 86.0% 与 91.2% 的算法对应关系以及 “Learning repairs all three” 的指代保留了显式不确定性标注。
