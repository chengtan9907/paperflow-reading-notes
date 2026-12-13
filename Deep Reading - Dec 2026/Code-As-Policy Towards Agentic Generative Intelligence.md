---
user_id: "cheng tan"
paper_id: 23848
arxiv_id: "2612.06940"
title: "Code-As-Policy Towards Agentic Generative Intelligence"
publish_date: "2026-12-07"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.06940.pdf"
pdf_url: "https://arxiv.org/pdf/2612.06940"
abs_url: "https://arxiv.org/abs/2612.06940"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-08T00:53:55"
---
# Code-As-Policy Towards Agentic Generative Intelligence

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：code-as-policy · visual generation · agentic generative intelligence · spatial reasoning

## 一句话总结

论文提出 training-free 的 CAP 框架，用 coding MLLM 将视觉状态及其转移编译为可执行代码并渲染草稿来引导冻结的视觉生成器，在四个生成/编辑 benchmark 上以单次生成调用比文本规划提升 7.1 个百分点宏平均 strict accuracy，并以更少调用匹配迭代像素反思，同时系统诊断 visual-to-code grounding、visual critic 与 iterative refiner 三类瓶颈，并将该范式扩展到机器人视频的无 caption 训练。

## 摘要

> Visual generative models produce realistic images but often struggle with precise spatial and quantitative reasoning. Executable code offers complementary structural control but remains less suited to rendering photorealistic details. We investigate the potential and limitations of the code-as-policy paradigm for visual generation, instantiating a training-free framework (CAP) that uses coding MLLMs to compile state and its transitions into executable code and renders visual drafts to guide visual generators. Across four generation and editing benchmarks, CAP improves macro-average strict accuracy by 7.1 percentage points over text planning with a single visual-generator call, while matching iterative pixel reflection with fewer generation calls. We further systematically examine the bottlenecks of current models across the pipeline: coding MLLMs struggle with visual-to-code spatial grounding, visual critics misjudge abstract drafts, and iterative refiners fail to predict the effects of code modifications, often stalling in ineffective loops. These findings reveal a gap between the precision of executable representations and current models' ability to exploit them. Finally, to overcome this bottleneck, we extend CAP to a training framework for video generation, enabling caption-free training through programmatic trajectories distilled from raw robotic videos.

Q1: 这篇论文试图解决什么问题？

1. 核心错配：视觉生成器在 photorealistic lighting、texture 和自然外观上很强，但论文关注的任务要求精确数值比例、多对象几何、严格视觉状态保持，例如生成数据准确的报告图表、编辑 CAD 装配体与 UI 布局。这些任务的失败不是“画得不够真”，而是结构、计数、角度、比例和状态转移不可控。
2. 现有文本路线的局限：把 prompt 扩写成更长的自然语言，仍然无法约束 bar length、perspective angle、object count 等连续或离散结构量；自然语言描述稠密结构时模态效率低，长 prompt 也可能引入冲突约束。
3. 现有像素反思路线的局限：多轮生成加视觉批评再重生成，计算成本高，且受自然语言反馈的低带宽限制；批评器若只看像素，很难把“第三根柱子高了 8%”这类误差转成稳定修正信号。
4. 纯代码路线的局限：MLLM 已经能用 Python 或 Three.js 表达精确几何与状态转移，但完全用代码渲染最终图像时，程序化编写自然纹理和复杂细节需要不成比例的工作量，视觉收益有限。
5. 论文的机会判断：把 structure 与 appearance 解耦。coding MLLM 负责精确空间推理并输出可执行代码，视觉生成模型负责照片级纹理合成；草稿成为两者之间的结构接口。这个判断的隐含假设是：结构可以被程序化表示，草稿能被冻结生成器正确解读，视觉批评器能判断抽象草图，迭代修改代码的效果可预测。
6. 真正要回答的问题不只是“CAP 是否比 text planning 好”，还包括：code-as-policy 的收益来自哪里；瓶颈在代码生成、草稿渲染、生成器条件化还是验证/迭代；training-free 方案对开放权重生成器是否成立；以及 code execution 是否等于 visual grounding。论文的结论是后者不成立：代码执行本身不解决视觉 grounding，当前模型在 visual-to-code 空间定位、抽象草稿判断和修改效果预测上都有明显缺口。
7. 评价设计上的难点：结构精度、外观一致性、视觉合理性和任务完成率之间存在张力。论文使用多个 benchmark 与多 judge 协议，但片段中可见某些配置在 strict accuracy 提升的同时另一子指标明显下降，说明单一总分可能掩盖失败模式。

Q2: 有哪些相关研究？

根据 Introduction 的引用线索，论文把相关工作至少归为以下几条线；由于 Related Work 章节在给定文本中为空，以下归纳基于 Introduction 的引用语境，具体论断需回原文核对。
1. 高保真视觉生成：Brooks et al. 2023、Esser et al. 2024、Rombach et al. 2022 代表扩散/生成模型在 photorealistic lighting 与 texture 上的能力。论文承认这条线的强项，但指出其不擅长精确数值比例、多对象几何和状态保持。
2. 精确空间/数量/状态任务与 benchmark：Chen et al. 2025、Han et al. 2025、Tang et al. 2026、Zhao et al. 2025 对应论文使用的 R2I-Bench、UniREditBench、IGenBench、RISEBench 等评价场景。论文的定位不是提出新生成器，而是用这些 benchmark 检验 code-as-policy 的结构控制能力。
3. 文本规划/提示扩展：Feng et al. 2023、Yang et al. 2024a 代表把 prompt 扩写、分解或规划成更详细文本的路线。论文认为这类方法仍留下 bar length、perspective angle、object count 等未约束量，因此只能提供弱结构控制。
4. 像素级反思/多轮编辑：Wang et al. 2026, 2024、Wu et al. 2024 代表生成-批评-重生成的迭代路线。论文承认其有效性，但强调计算成本和自然语言反馈的 modality efficiency 问题；CAP 试图用一次结构草稿替代多轮像素反思。
5. 程序化可视化与代码生成：Ellis et al. 2018、Yang et al. 2024b 对应 Python/Three.js 等可执行可视化。论文借这条线说明 MLLM 已能把精确几何和状态转移写成代码，但纯代码渲染自然纹理不划算。
6. 结构-外观解耦与 draft-conditioned generation：Fang et al. 2026、Li et al. 2026b、Li et al. 2026a、Ye et al. 2026 出现在草稿条件化、编辑条件化的讨论中。论文与这类工作的区别在于把 coding MLLM 作为 policy/compiler，把 frozen generator 作为 renderer，并系统评估整条 pipeline 的瓶颈。
7. code-as-policy 原范式：Liang et al. 2023 是论文明确援引的范式来源。论文将其从“代码即策略”扩展到视觉生成与编辑，强调 executable representation 的结构精度，同时指出当前模型尚不能充分利用这种精度。
8. 视频/机器人轨迹：视频扩展部分涉及 Wan2.1-VACE-14B、raw robotic videos、programmatic trajectories 与 caption-free training。论文把 CAP 的逆过程用于从视频蒸馏轨迹，和 embodied video generation、可控视频生成相关；具体文献谱系在给定片段中不完整。

Q3: 论文如何解决这个问题？

1. 总体框架：CAP 是 training-free 框架，目标不是训练新的生成器，而是把 coding MLLM 当作 policy/compiler，把 frozen visual generator 当作 renderer。输入是目标状态 S_target 与条件 c_target；编辑任务还额外有初始图像 I_init。Mθ 将状态及其转移编译成可执行代码，代码执行后渲染成 visual draft，再由 Gφ 在草稿的结构条件下合成照片级输出。
2. 角色分离：论文主配置用 Gemini 3.7 Flash 同时充当 reasoner、verifier 和 router（Mθ），用 Gemini 3.1 Flash-Image 作为冻结生成器 Gφ。reasoner 负责把任务分解为状态与转移；verifier 负责检查代码执行/结果；router 决定走文本计划、草稿条件化还是其他路径。片段中出现 CAP-Text、CAP-Draft、CAP-Route 等配置，说明路由是方法的一部分，但具体路由规则在给定文本中被截断，需回原文核对。
3. 草稿渲染：2D 草稿在受限 Python sandbox 中渲染，工具包括 Matplotlib、PIL、CairoSVG；3D 草稿通过 headless Three.js（WebGL）渲染，并使用 locked perspective camera。受限 sandbox 既是为了安全，也是为了限制代码执行环境、让草稿更可控。默认 reconstruction 流程的细节在片段中被截断，不能确定其完整步骤。
4. 生成器条件化：对于 from-scratch generation，Gφ 在草稿布局的 grounding 下合成自然纹理；对于 image editing，条件不能只有 I_init 与 S_target，因为片段明确指出仅用这两者条件化冻结生成器往往困难，草稿提供额外的结构约束。论文的核心设计是让草稿承载几何/布局/状态，让生成器只负责外观细节。
5. Training-free 的含义：主实验不微调 Gφ，也不训练 Mθ，直接调用现成模型；因此 CAP 的收益应归因于 inference-time 的代码编译、草稿渲染与条件化，而不是新训练数据或新参数。这个设计使方法易于复现，但也把上限绑定在现有 coding MLLM 与 frozen generator 的能力上。
6. 验证与路由：Results 中出现 Code Verification Executions (% Share) 的统计，说明 pipeline 会执行代码验证并统计其分布；CAP-Route 片段提到“保留大部分逻辑增益并提升 Spatial 子项”。合理推断：router 根据任务类型或验证结果选择是否画草稿、画 2D 还是 3D、是否退回文本计划，以避免对所有编辑无差别使用草稿带来的退化。
7. 视频扩展：CAP 从 inference-time 框架扩展为视频生成训练框架。作者从原始机器人视频中蒸馏 programmatic trajectories，用这些轨迹做 caption-free training，让视频生成器学会解读程序化草稿。具体实现包括 fine-tune Wan2.1-VACE-14B on 3,000 pairs，把 F0 放在 VACE 的 inactive stream 的 t=0，把 4 FPS 的 draft keyframes 放在 reactive stream 供后续帧使用。片段报告 draft-conditioned fine-tuning 改善 motion 与 task fidelity，但也显示开放权重生成器需要 draft-to-visual supervision 才能读草稿。

Q4: 论文做了哪些实验？

1. 主配置：Mθ 为 Gemini 3.7 Flash，Gφ 为 Gemini 3.1 Flash-Image；2D 草稿在受限 Python sandbox（Matplotlib、PIL、CairoSVG）渲染，3D 草稿通过 headless Three.js/WebGL 与 locked perspective camera 渲染。主实验先固定该配置评估 effectiveness、compute efficiency 与 architectural components，再在 Section 4 变化 pipeline 各角色。
2. Benchmark 与指标：
 - R2I-Bench：from-scratch generation（I_init = ∅），覆盖 10 个 numerical、symbolic、compositional、causal 类别，报告官方 weighted score（Score %）与 pass rate（Pass %）。
 - IGenBench：from-scratch generation，覆盖 30 种 chart type，报告 overall question accuracy（Overall %）与 strict chart accuracy（Strict i_acc %）。
 - UniREditBench：instruction-based editing（I_init ≠ ∅），使用 three-judge protocol（reasoning、appearance consistency without ground-truth exposure、visual plausibility），报告 weighted score（Score %）与 task completion rate（Comp %）。
 - RISEBench：instruction-based editing，针对 temporal、causal、spatial、logical edits，报告 weighted score（Score %）与 strict accuracy（Strict Acc %）。
3. 对比与消融：片段中出现 Direct、Text-Plan、CAP-Text、CAP-Draft、CAP-Route 等配置；Text-Plan 对应文本规划加单次生成器调用，Direct 可能是直接生成，CAP-Text 可能是 CAP 但使用文本计划，CAP-Draft 使用草稿，CAP-Route 使用路由。论文还提到 oracle bounds 在 Appendix Table 17，用于界定上界。具体方法定义与公平性设置需回原文核对。
4. 计算效率：摘要明确 CAP 以更少 generation calls 匹配 iterative pixel reflection；主实验评估 compute efficiency。但给定片段没有完整 latency、token 成本或渲染时间表，无法做成本核算。
5. 视频实验：从原始机器人视频蒸馏 programmatic trajectories，构造 3,000 pairs；fine-tune Wan2.1-VACE-14B；F0 放在 inactive stream 的 t=0，4 FPS draft keyframes 放在 reactive stream。报告 draft-conditioned fine-tuning 改善 motion 与 task fidelity。片段还提到 Table 18 的失败案例：生成结果未保持初始帧 F0 中机器人的精确起始 pose，造成外观与姿态 mismatch。
6. 分析实验：Results 包含 Code Verification Executions (% Share) 统计图，片段中可见 84.2%、7.6%、8.2%、86.9%、5.8%、7.3%、91.9%、3.1%、5.0% 等比例；分组含义不完整，推测用于分析 verifier 的触发/执行分布，需回原文核对。论文还系统检查 visual-to-code grounding、visual critic、iterative refiner 三类瓶颈，但片段没有给出完整的实验协议。
7. 证据缺口：给定文本缺少 Method 与 Discussion 全文，无法确认所有 baseline 的超参数、judge 校准、随机种子、失败率统计和统计显著性；表格列名与部分数值上下文不完整，不能把片段数字直接外推为论文主结论。

Q5: 发现了什么实验现象？

1. 单次 CAP 的结构优势：摘要明确，CAP 在四个 benchmark 上相比 text planning 加单次视觉生成调用，宏平均 strict accuracy 提高 7.1 个百分点；同时以更少 generation calls 达到与 iterative pixel reflection 相当的宏平均 strict accuracy。这说明草稿条件化提供了比长文本更强的结构归纳偏置，而且不需要多轮像素反思。
2. 草稿并非无条件有效：片段报告“Draft gains 8.3 points over Text-Plan”，但同一片段又指出“对每个 Spatial、Temporal、Causal 编辑都画 2D 草稿”会使 consistency 从 4.85 降到 4.69，strict accuracy 降到 65.17%。这是一个重要的负结果/边界条件：草稿可能帮助结构定位，也可能引入与编辑目标无关的约束，干扰外观一致性。
3. 路由的价值：片段提到 CAP-Route“保留大部分逻辑增益并提升 Spatial 子项”，说明按任务或验证结果路由比一刀切画草稿更稳。具体提升幅度被截断，不能量化。
4. 指标间张力：结果表格片段显示 Direct、Text-Plan、CAP-Text、CAP-Draft 四组在四个子指标上的数值。CAP-Draft 在第 1、2 列为 75.17、58.67，高于 Text-Plan 的 74.15、44.70；但在第 3 列仅为 25.57，显著低于 Text-Plan 的 42.46 与 CAP-Text 的 43.71。由于列名缺失，不能确定第 3 列是 consistency、strict accuracy 还是其他子项，但这提示 strict 结构指标提升可能伴随另一维度退化，评价不能只看宏平均。
5. Visual-to-code grounding 是瓶颈：结论明确指出 coding models misplace geometry。也就是说，MLLM 能写代码不等于能把图像中的空间关系正确翻译成代码；错误可能发生在“看”到“写”的环节，而不是代码执行本身。
6. Visual critic 不可靠：结论指出 critics misjudge schematic drafts。抽象草稿与最终照片之间存在域差，批评器可能把结构正确的草稿判坏，或把结构错误的草稿判好；这会直接破坏迭代修复的选择信号。
7. Iterative refiner 会停滞：结论指出 iterative repair often stalls，refiner 无法预测 code modifications 的效果，常在无效循环中打转。这说明“代码可编辑”并不自动带来“可有效搜索”的修复过程；缺少修改效果的前向模型时，迭代可能不如单次草稿。
8. 开放权重生成器的差距：结论指出 open-weights generators also need draft-to-visual supervision。training-free CAP 在主配置的闭源生成器上有效，但开放模型难以直接读草稿；视频扩展的 draft-conditioned fine-tuning 改善 motion 与 task fidelity，说明监督可以部分弥合这个 gap，但也意味着 training-free 优势不普遍。
9. 视频保真度问题：片段报告生成结果未保持初始帧 F0 中机器人的精确起始 pose，造成外观与姿态 mismatch（Table 18）。这提示 programmatic draft 条件化在 embodied video 中仍可能丢失细粒度初始状态，长期一致性和身份保持是边界条件。
10. 代码验证分布：Code Verification Executions (% Share) 的统计图显示不同配置的验证执行占比差异很大（片段可见 84.2%、7.6%、8.2% 等），但分组语义不完整；合理推测 router/verifier 的行为随任务变化，不能假定固定 pipeline 对所有任务都最优。

Q6: 有什么可以进一步探索的点？

1. 更 tightly grounded in image space 的场景表示：论文结论明确需要“scene representations that are more tightly grounded in image space”。可探索把符号代码与视觉 latent、depth、segmentation、3D 场景图结合，减少 visual-to-code 空间定位错误，而不是只依赖文本到代码的编译。
2. 更可靠、校准的 visual feedback：visual critic 对 abstract drafts 误判，说明需要训练或校准批评器，使其能区分结构错误与外观缺失。可探索多模态 critic 的 calibration、uncertainty estimation、以及把代码执行结果作为额外证据输入。
3. 修改效果的前向模型：iterative refiner 常停滞，因为它无法预测代码修改对最终图像的影响。可探索 learned forward model、differentiable rendering、或小规模仿真器，让 refiner 在修改前评估效果，避免无效循环。
4. 学习型 router：CAP-Route 的片段显示路由能保留逻辑增益并提升 Spatial 子项。可进一步学习“何时画 2D 草稿、何时用 3D、何时退回文本、何时直接生成”的策略，把任务类型、验证置信度、生成器能力作为路由输入。
5. 开放权重生成器的 draft conditioning：结论指出开放模型需要 draft-to-visual supervision。可探索更轻量的 adapter、LoRA、或者合成 draft-图像对的自监督训练，降低对 3,000 对机器人视频的依赖。
6. 视频与 embodied 扩展：把 caption-free trajectory distillation 扩展到更多机器人平台、更多任务和更长时程；研究如何保持初始帧 F0 的精确 pose、身份与外观一致性；探索 3D draft、多视角 draft 与视频生成器的结合。
7. 评价体系：当前 strict accuracy、consistency、visual plausibility 之间存在张力。可探索诊断型 benchmark，分别测量结构正确性、外观保真度、状态保持、critic 校准和迭代效率；报告失败模式分布，而不只是宏平均。
8. 跨领域应用：论文的图表、CAD、UI 布局例子可扩展到科学可视化、实验装置图、工程制图、数据故事生成。对 AI-for-science 而言，可探索把实验协议或统计分析计划编译成可执行代码，再渲染成图，但需要领域特定的正确性验证。
9. 与 agentic 系统结合：CAP 把 coding MLLM 当 reasoner/verifier/router，天然适合 agentic generative intelligence。可探索多工具调用、代码库检索、执行反馈闭环、长期任务记忆，以及生成器与代码解释器的联合规划。
10. 理论边界：可研究“可执行表示的精度”与“生成器可解读性”之间的信息论/表示学习边界，解释为什么代码执行不等于 visual grounding，以及何种场景表示能同时满足精确性与可渲染性。

Q7: 总结一下论文的主要内容

论文的主线可以概括为：视觉生成器擅长照片级外观，却不擅长精确结构；可执行代码擅长结构，却不擅长自然纹理；于是作者尝试把两者解耦，并系统检验 code-as-policy 范式能否成为 agentic generative intelligence 的一个可行接口。
第一节，问题设定。论文指出实际任务常要求精确数值比例、多对象几何和严格状态保持，例如数据准确的报告图表、CAD 装配体编辑、UI 布局生成。把 prompt 扩写成冗长文本，仍不能约束 bar length、perspective angle、object count；多轮像素反思计算成本高，且自然语言对稠密结构的描述效率低；纯代码渲染虽然精确，但程序化编写自然纹理和复杂细节的成本过高。因此论文主张：让 coding MLLM 负责空间推理并输出可执行代码，让视觉生成模型负责外观合成，草稿作为结构与外观之间的接口。
第二节，CAP 框架。CAP 是 training-free 框架：输入目标状态 S_target 与条件 c_target，编辑任务再加初始图像 I_init；Mθ 将状态及其转移编译成可执行代码，代码在受限 sandbox 中渲染为 2D 或 3D visual draft；冻结生成器 Gφ 以草稿为结构条件合成最终图像。主配置用 Gemini 3.7 Flash 同时充当 reasoner、verifier 和 router，用 Gemini 3.1 Flash-Image 作为 frozen generator。2D 草稿用 Matplotlib、PIL、CairoSVG 渲染，3D 草稿用 headless Three.js/WebGL 与 locked perspective camera 渲染。论文还设置 CAP-Text、CAP-Draft、CAP-Route 等配置，用路由决定是否使用草稿，以避免无差别草稿条件化带来的退化。
第三节，实验设计。论文在四个 benchmark 上评估：R2I-Bench 覆盖 10 个 numerical、symbolic、compositional、causal 类别，报告 weighted score 与 pass rate；IGenBench 覆盖 30 种 chart type，报告 overall question accuracy 与 strict chart accuracy；UniREditBench 用 three-judge protocol 评估 reasoning、appearance consistency、visual plausibility，报告 weighted score 与 completion rate；RISEBench 针对 temporal、causal、spatial、logical edits，报告 weighted score 与 strict accuracy。主实验固定 Gemini 配置，随后在 Section 4 变化 pipeline 各角色。论文还报告 oracle bounds（Appendix Table 17）与 Code Verification Executions 分布。
第四节，主要结果。摘要给出的核心数字是：CAP 在四个 benchmark 上相比 text planning 加单次视觉生成调用，宏平均 strict accuracy 提高 7.1 个百分点；同时以更少 generation calls 达到与 iterative pixel reflection 相当的宏平均 strict accuracy。片段还报告“Draft gains 8.3 points over Text-Plan”，说明草稿在某些设置下有明显增益。但草稿不是万能：对每个 Spatial、Temporal、Causal 编辑都画 2D 草稿，会使 consistency 从 4.85 降到 4.69，strict accuracy 降到 65.17%；CAP-Route 则保留大部分逻辑增益并提升 Spatial 子项。结果表格片段还显示 CAP-Draft 在第 1、2 列高于 Text-Plan，但在第 3 列仅 25.57，远低于 Text-Plan 的 42.46 与 CAP-Text 的 43.71，提示 strict 结构指标与另一维度之间存在张力；由于列名缺失，不能确定具体指标。
第五节，瓶颈诊断。论文没有把“代码执行”等同于“视觉正确”，而是系统检查 pipeline：coding MLLM 在 visual-to-code 空间 grounding 上会放错几何；visual critic 会误判抽象草稿；iterative refiner 无法预测代码修改的效果，常在无效循环中停滞。结论进一步指出，代码执行本身不解决 visual grounding，当前模型利用可执行表示的能力与表示本身的精度之间存在 gap。开放权重生成器也不会自动读草稿，需要 draft-to-visual supervision。
第六节，视频扩展。作者把 CAP 从 inference-time 框架扩展为视频生成训练框架：从原始机器人视频蒸馏 programmatic trajectories，用这些轨迹做 caption-free training；具体 fine-tune Wan2.1-VACE-14B on 3,000 pairs，把 F0 放在 inactive stream 的 t=0，把 4 FPS draft keyframes 放在 reactive stream 供后续帧使用。片段报告 draft-conditioned fine-tuning 改善 motion 与 task fidelity，但也显示初始帧 pose mismatch 等保真度问题（Table 18）。
第七节，结论与边界。论文的贡献不是宣称代码可以替代生成器，而是证明结构/外观解耦在单次生成调用下能带来 strict accuracy 增益，同时诚实地暴露三个瓶颈：grounding、critic、refinement。作者给出的下一步方向是更 tightly grounded in image space 的场景表示，以及更可靠、校准的视觉反馈。对读者而言，这篇论文的价值在于把 code-as-policy 从口号变成可测 pipeline，并用负结果划出当前模型的能力边界。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与 agent 方向直接相关：CAP 把 coding MLLM 当作 reasoner、verifier 和 router，形成“代码生成-执行-验证-生成器调用”的 agentic pipeline；可借鉴其工具调用、路由与验证设计。

## 基本信息

- 作者：Chengzu Li, Shasha Li, Seokhwan Kim, Hejie Cui, Ziyu Guo, Ivan Vulić, Igor Shelvinskyi, Anna Korhonen, Sercan O Arik
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CV, cs.CL
- 日期：2026-12-07
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.06940`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 PDF 语义检索命中的 Introduction、Results 与 Conclusion 片段；heuristic_draft 的 core_method、limitations 等字段存在片段错位或前提不足，已按证据重写，表格列名与部分数值上下文不完整处已标注需回原文核对。
