---
user_id: "cheng tan"
paper_id: 23913
arxiv_id: "2612.07890"
title: "CodeV: Taming Video Generation via Agentic Coding"
publish_date: "2026-12-07"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.07890.pdf"
pdf_url: "https://arxiv.org/pdf/2612.07890"
abs_url: "https://arxiv.org/abs/2612.07890"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-08T00:54:11"
---
# CodeV: Taming Video Generation via Agentic Coding

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：video generation · agentic coding · spatiotemporal control · proxy rendering

## 一句话总结

CodeV 把复杂视频生成约束先编译为可执行 Three.js 程序并渲染为时空 proxy，再由经过跨粒度 proxy 训练和 proxy-prompt 对齐的扩散渲染器生成写实视频，用代码的可验证性换取细粒度导演控制。

## 摘要

> Recent advances in video generation are shifting the paradigm from coarse-
> grained synthesis toward fine-grained directorial control. However, existingarXiv:2612.07890v1 models still struggle to satisfy complex, compositional constraints, particularly in
> achieving fine-grained intent alignment, accurate and expressive motion dynam-
> ics, and persistent scene–state consistency across shots and viewpoints. To address
> these challenges, we propose CodeV, a framework that couples code-driven spa-
> tiotemporal proxy generation with diffusion-based photorealistic video synthesis.
> Rather than relying on implicit text prompts, CodeV leverages executable code as
> a verifiable symbolic bridge to explicitly decompose intricate instructions, enforce
> deterministic motion rules, and maintain persistent scene states, while delegating
> realistic appearance rendering to video diffusion models. To construct accurate
> proxies under intricate constraints, we develop Hierarchical Agent Orchestration
> for coordinated constraint interpretation, spatiotemporal planning, adaptive mo-
> tion modeling, and code generation, together with Constraint-Aware Adaptive
> Refinement for execution-based verification and targeted iterative correction. We
> further introduce a Generalized Proxy Renderer that combines Cross-Granularity
> Proxy Training with proxy-prompt alignment, enabling precise spatiotemporal
> control and robust generalization across proxies of varying geometric complexity.
> 1
> Prompt: ... side ﬂip
> backﬂip
> Figure 2: Limitations of existing video generation models in handling complex constraints. Top:
> Given a reference image and a specified camera trajectory, Seedance 2.5 [39] deviates from the
> intended camera path, whereas CodeV follows the prescribed trajectory more accurately. Bottom:
> Given an instruction to perform a side flip followed by a backflip, MiniMax H3 [32] instead
> generates three front flips, violating both the specified action types and the required sequence. In
> contrast, CodeV faithfully executes the requested actions in the correct order.
> Its versatility extends beyond agentic coding to broader 3D content creation and
> animation workflows. Furthermore, we introduce CodeVid-Bench, a comprehen-
> sive benchmark featuring intertwined action, camera, and scene-state constraints.
> Extensive experiments on CodeVid-Bench and a public benchmark demonstrate
> that CodeV substantially outperforms state-of-the-art open-source video gener-
> ation models and achieves performance comparable to leading closed-source
> models in constraint satisfaction, motion quality, and scene-state consistency.

Q1: 这篇论文试图解决什么问题？

一、问题定义。给定用户输入 U=(T,R)，其中 T 为文本指令、R 为可选视觉参考，目标是生成视频 V，使其同时满足主体交互、动作序列、相机轨迹、跨镜头场景状态等复杂时空约束，并保持写实外观与自然运动。关键难点不是单条件控制，而是多个约束同时成立且彼此耦合。
二、论文明确归纳的三类失败模式。（1）细粒度意图对齐：现有模型难以精确满足复杂文本指令与隐式视觉参考，尤其是多条件同时生效时。（2）准确且有表现力的运动动态：主体运动与相机轨迹难以精确控制，常见轨迹漂移、时间错位、主体-相机交互不协调。（3）持久场景状态一致性：跨镜头、跨视角、跨时间步难以保持空间布局与底层场景状态。
三、根因诊断。论文的核心判断是：自然语言 prompt 是隐式、不可验证、不可执行的接口；端到端视频扩散把外观与时空结构纠缠在同一映射中，缺少显式中间表示；长时程跨镜头状态也缺少持久记忆。代码则被视为结构化、可验证、可执行的符号桥，可把“要什么结构”与“长什么样”拆开。这一判断与摘要和引言一致；“扩散模型纠缠外观与结构”是对其论点的机制化表述，属于合理推断。
四、为什么现有路线不够。参考条件生成提升了主体与参考一致性，但没有解决组合约束；轨迹或相机控制方法通常只覆盖单类控制信号；端到端视频扩散在长时程上容易出现累积误差。论文用 Fig.2 给出两个 motivating failure：Seedance 2.5 在给定参考图和相机轨迹时偏离预设路径；MiniMax H3 把“侧空翻后接后空翻”生成成三次前空翻，既违反动作类型也违反顺序。这些是定性示例，不是系统评测。
五、隐含假设与边界。方法假设关键约束可被程序化表达，例如 Three.js 可建模的物体、关键帧或骨骼运动、相机路径、镜头时序；假设 agent 能把自然语言可靠翻译为可执行代码；假设 proxy 与真实视频之间存在可学习对应；假设执行验证器覆盖用户真正关心的约束。对非刚性形变、布料或毛发或流体、复杂光照与材质、精细人脸、物理因果、开放世界语义，代码 proxy 的表达力可能不足；对模糊指令、资产缺失、长链代码错误，agent 可能失败。
六、评价难点。约束满足需要可判定的约束分解，否则指标可能奖励“容易验证的约束”；可控性与视觉质量可能此消彼长；跨镜头一致性既取决于程序状态，也取决于渲染器是否忠实保留状态。论文用分阶段指标缓解这一点，但没有在提供片段中给出完整效度分析。

Q2: 有哪些相关研究？

证据说明：提供的 PDF 片段没有 Related Work 章节，以下按 Introduction 的引用群、Method 的技术依赖和 Conclusion 的定位重建相关脉络；具体文献名与逐项对比需回原文核对。
一、高保真视频生成。引言用 [53,17,40,37,44,57,13] 代表近年视频生成模型的主线，重点是视觉真实感、时序一致性和生成质量。CodeV 不直接与这类模型在“纯生成质量”上竞争，而是把扩散视频模型作为写实外观渲染器的基础。
二、参考条件视频生成。引言用 [33,3,25,24,14,18,32,27,36,39] 代表参考图或主体条件生成路线，提升了主体一致性与参考遵循。Fig.2 中的 Seedance 2.5 [39] 与 MiniMax H3 [32] 是这一路线的代表模型，也被用作复杂约束失败的对照。这类工作解决“像不像参考”，但不保证动作序列、相机轨迹和跨镜头状态。
三、可控视频生成。常见路线包括文本或属性控制、结构化条件控制（姿态、深度、光流、轨迹、相机参数）以及可渲染中间表示控制。CodeV 属于第三类：先用程序化 proxy 显式确定时空结构，再让扩散模型渲染外观。与其最接近的邻居是 layout-to-video、pose-guided video、camera-controlled video 和 video-to-video 渲染；但提供的片段没有展开这些具体引用，属于合理推断。
四、代码与 LLM agent。LLM 生成可执行程序、工具调用、执行反馈与迭代修复，是 CodeV 的方法学基础。与“让 LLM 直接写视频脚本”不同，CodeV 把代码执行结果变成可视 proxy 和可核查元数据，形成可验证闭环。Hierarchical Agent Orchestration 与 Constraint-Aware Adaptive Refinement 分别对应任务分解与执行反馈修正。
五、3D 内容创建与动画。Three.js 是轻量 Web 3D 渲染，适合程序化场景、相机路径和关键帧动画。CodeV 的 proxy 不是最终资产，而是视频生成的控制中间层；Conclusion 也把方法外延到更广泛的 3D 内容创建和动画工作流。
六、评测与 benchmark。论文新建 CodeVid-Bench，并配合一个未具名的公开 benchmark；评测同时覆盖端到端视频和分阶段 proxy。相关 benchmark 通常关注文本-视频对齐、运动质量、时序一致性和组合约束，但提供的片段没有给出与现有 benchmark 的逐项差异。
七、定位差异。CodeV 不是单一控制模块，而是“代码 agent + 可执行 proxy + 扩散渲染器”的系统级 pipeline。相对端到端控制，它的优势是可验证、可重放、可持久化状态；代价是表达力受程序与渲染器限制，且引入多阶段误差传播。

Q3: 论文如何解决这个问题？

一、总体架构。CodeV 把问题拆成两阶段：第一阶段把用户约束编译成可执行程序 C，执行后得到 proxy 视频 P 与执行元数据 M，即 (P,M)=E(C)，其中 E 是 Three.js-based 执行过程；第二阶段用 Generalized Proxy Renderer 从 P、M 和用户输入生成写实视频 V。核心思想是“显式时空建模”与“真实感外观合成”解耦：代码负责结构、运动、状态和可验证性，扩散模型负责纹理、光照、材质和真实感。
二、阶段一：Proxy Generation via Agentic Coding。Hierarchical Agent Orchestration 被拆成四类协调能力：约束解释、时空规划、自适应运动建模、代码生成。其作用不是让一个 LLM 一次性写完整个场景，而是把复杂指令分解为可管理的子问题，再落到可执行程序。论文强调这套编排能处理复杂时空约束，并声称其收益超出底层 LLM 的原始能力；但提供的片段没有给出完整的 agent 角色表、消息协议、工具接口和重试预算，需回原文核对。
三、Constraint-Aware Adaptive Refinement。程序执行后，系统同时获得两类信号：执行元数据 M 记录主体轨迹、相机状态、镜头时序，能覆盖相机视野之外的事件与时间关系；渲染预览 P 提供视觉证据，用于判断构图、主体可见性和交互。两者互补，使验证不只看“代码是否跑通”，而能检查“约束是否真的实现”。发现偏差后，系统做 targeted iterative correction，而不是盲目重采样。这是 CodeV 区别于“一次性 text-to-code”的关键。
四、阶段二：Generalized Proxy Rendering。CodeV-Renderer 需要把不同几何复杂度的 proxy 转成写实视频，并保持 proxy 规定的时空结构。论文提出 Cross-Granularity Proxy Training，让渲染器见过不同粒度或复杂度的 proxy，从而在推理时对粗糙或精细 proxy 都能工作；同时用 proxy-prompt alignment 把 proxy 的结构条件与文本或参考提示对齐，避免渲染器只复制 proxy 外观或忽略提示。Method 还提到 dedicated renderer training，说明渲染器不是完全冻结的通用视频模型，而是经过专门微调。
五、训练与推理细节。片段可见训练使用 128（上下文疑似批量大小）和学习率 1×10^-5，随后在 20k 样本上用 distribution matching distillation（DMD）[54] 蒸馏为 8 步生成器。底座视频扩散模型的身份、渲染器数据规模、proxy 类型分布、对齐损失形式在提供片段中未完整给出，不能编造。
六、设计权衡。（1）代码 vs 文本：代码提供可验证性和状态持久性，但表达力受 DSL 或引擎限制；自然语言更灵活但不可验证。（2）显式 proxy vs 端到端扩散：proxy 把时空结构与外观解耦，降低控制难度，但引入 synthetic-to-real 域间隙和误差传播。（3）模块化 vs 联合优化：agent、verifier、renderer 可独立迭代，但各模块的错误会累积；论文用 refinement 和 cross-granularity training 缓解，未完全消除。（4）质量 vs 可控性：renderer 可能在 proxy 低质量时“自由发挥”，导致控制漂移；proxy 太强又可能泄漏合成感。
七、关键假设。用户约束可程序化；代码执行足够确定；agent 能自我检查；proxy 与真实视频的对应可学习；验证器能代表用户意图。这些假设决定了方法的适用边界。

Q4: 论文做了哪些实验？

证据说明：提供的 sections.results 为空，以下依据摘要、Method 片段、表格残片和 Conclusion 重建；精确数值、完整表格和统计显著性需回原文核对。
一、Benchmark。论文新建 CodeVid-Bench，并另用一个公开 benchmark（片段未给出名称）。CodeVid-Bench 覆盖多样单镜头与多镜头场景；Fig.4 展示目标视频时长、主体数量、prompt 长度、参考图数量的分布；构建时强调对 compound constraints 的覆盖。片段还提到 subjects 与 diverse single-shot and multi-shot scenarios，说明评测不是只测单主体短片段。
二、评测协议。论文区分端到端视频评测与分阶段评测。分阶段评测在 text-to-proxy 阶段报告 Intent Realization Accuracy，并拆出 Action Accuracy 与 Camera Accuracy；每条约束独立地对照 proxy 视频和执行元数据验证，准确率定义为满足约束的比例。端到端侧可见的指标名包括 Proxy Quality、Motion Quality、Visual Quality、Consistency、Satisfaction 等；由于 PDF 表格抽取错位，列名与数值的对应关系不能安全还原。
三、主对比。Fig.2 用 Seedance 2.5 [39] 与 MiniMax H3 [32] 做定性对照：前者偏离指定相机轨迹，后者把“side flip 后接 backflip”生成为三次 front flip。表格残片还出现 Video Model [28] 与 CodeV 的对比，baseline 侧可见 0.592、0.527、0.652、0.622 四个数值，但列标题被抽取打乱，不能据此断言 CodeV 在每个指标上的具体提升幅度。
四、消融。Table 7 对 Hierarchical Agent Orchestration 与 Constraint-Aware Adaptive Refinement 做移除实验；片段明确说移除任一组件都会同时降低 Action Accuracy 与 Camera Accuracy，说明两者不是冗余。Table 9 对 CodeV-Renderer 做 gate 实验，分别考察 renderer fine-tuning 与 proxy-prompt alignment 的贡献；片段标题显示这是 renderer 消融，具体数值未完整给出。作者还声称 agent orchestration 与 refinement 的收益超出底层 LLM 自身能力。
五、训练配置。片段可见 128（疑似批量大小）、学习率 1×10^-5，以及用 DMD 在 20k 样本上蒸馏为 8 步生成器。底座模型、训练数据规模、硬件、推理延迟未在提供片段中说明。
六、证据缺口。缺少完整 results 表、人类评估、置信区间或显著性检验、失败案例统计、计算成本、公开 benchmark 名称与数据协议。因而可以判断论文做了系统性的分阶段评测与消融，但不能在本次材料中复核其 SOTA 声明。

Q5: 发现了什么实验现象？

一、双通道验证是重要设计现象。执行元数据能记录相机视野之外的事件与精确时序，渲染预览能判断画面内的构图、主体可见性和交互；单看代码日志会漏掉视觉是否合理，单看预览会漏掉视野外事件。论文把两者作为互补信号，这解释了为什么 Constraint-Aware Adaptive Refinement 不是简单的“重跑代码”。
二、两个 agent 组件呈现互补消融趋势。Table 7 显示移除 Hierarchical Agent Orchestration 或 Constraint-Aware Adaptive Refinement 都会同时拉低 Action Accuracy 与 Camera Accuracy。合理推断：前者负责把复杂指令分解成可执行计划，后者负责执行后的局部纠偏；计划错了，纠偏只能在局部救火；执行漂移了，好计划也不能自动变成正确轨迹。两者同时存在才形成闭环。
三、renderer 的两个训练组件也呈互补趋势。Table 9 的 gate 实验把 renderer fine-tuning 与 proxy-prompt alignment 分开考察，说明“能读懂 proxy 结构”和“能把结构对齐到文本或参考外观”是两种能力。合理推断：没有 fine-tuning，通用视频模型可能忽略 proxy 的精确结构；没有 alignment，微调后的渲染器可能过度复制 proxy 的合成外观而丢失提示语义。具体数值需回原表。
四、定性失败案例揭示了约束类型。Seedance 2.5 的失败是相机轨迹遵循失败；MiniMax H3 的失败是动作类型与动作顺序同时失败。这说明“组合约束”不是把多个单条件控制简单相加：模型可能满足“有动作”但违反“动作类别”，也可能满足“有相机运动”但违反“指定路径”。CodeV 的代码 proxy 天然适合表达这种离散序列与连续轨迹的混合约束。
五、benchmark 设计呈现“覆盖 compound constraints”的倾向。Fig.4 的分布覆盖时长、主体数、prompt 长度、参考图数量，并包含单镜头与多镜头；这说明作者意识到复杂约束与长时程、多主体、多参考有关。但片段没有给出各难度级别的样本量和失败率，无法判断 benchmark 是否在难度上偏置。
六、指标间存在潜在张力。约束满足率、运动质量、视觉质量、一致性不一定同向：更强的 proxy 控制可能带来更明显的合成感；renderer 为了真实感可能偏离 proxy；agent 为了通过验证器可能生成“可验证但不自然”的运动。论文的 ablation 显示组件有效，但没有在提供片段中展示这些 trade-off 的完整曲线，属于待验证的观察。
七、负结果与失败模式缺口。提供的材料没有报告负结果、失败案例集、长尾 prompt 表现或 agent 崩溃率；这使得“鲁棒泛化”的声明目前只有定性或消融支持，缺少边界条件刻画。

Q6: 有什么可以进一步探索的点？

一、物理与因果约束。当前 proxy 主要编码几何、关键帧和相机路径，若要支持碰撞、重力、流体、布料、毛发、可变形物体和因果事件，需要接入物理引擎或可微分模拟，并让 agent 生成“物理上可执行”的程序，而不只是“视觉上像”的轨迹。这是最直接的扩展方向，也是论文未覆盖的边界。
二、可学习与可校准的验证器。Constraint-Aware Adaptive Refinement 依赖执行验证；未来可把规则验证器扩展为学习型 verifier，结合人类偏好、不确定性估计和反 reward hacking 机制，避免 agent 只优化容易通过的约束。还可以研究“约束覆盖度”与“验证成本”的权衡。
三、renderer-in-the-loop 的联合优化。当前是 agent 生成 proxy、renderer 再渲染的两阶段；可探索把 renderer 的反馈回传给 agent，让代码生成考虑“这个 proxy 是否容易被渲染器忠实还原”，甚至联合训练 agent 与 renderer。这样可以缓解 synthetic-to-real 域间隙，但会增加计算与信用分配难度。
四、更丰富的 proxy 表示。除 Three.js 程序化场景外，可接入 3D Gaussian Splatting、神经隐式场、articulated mesh、骨骼动画、深度或法线或光流等多模态 proxy；Cross-Granularity Proxy Training 可以进一步扩展到跨表示、跨分辨率、跨拓扑的泛化。关键问题是“结构控制”与“外观自由度”的粒度如何匹配。
五、长时程与多镜头状态。需要持久场景记忆、场景图或状态数据库、跨镜头 re-identification、loop closure 和镜头间因果一致性；仅靠单次代码执行难以覆盖数分钟级视频。可研究分层状态机、事件图和可回滚的执行日志。
六、agent 系统与工具生态。多 agent 分工、资产检索、单元测试、形式化约束、代码沙箱、安全执行、失败恢复和成本控制都是工程化重点；还可以把“导演意图”做成可交互的中间脚本，让用户在 proxy 阶段编辑，而不是只给最终视频。
七、benchmark 与评价科学。需要更细的约束分类（动作类型、顺序、时序、相机路径、遮挡、跨镜头身份、物理合理性）、难度分级、对抗 prompt、人类评估和可复现协议；还应报告失败率、置信区间、计算成本和不同底座模型的影响。
八、效率与部署。多 agent 调用、代码执行、proxy 渲染、扩散采样和 8 步蒸馏共同决定延迟；可研究 test-time compute 的自适应分配、缓存、并行渲染、少步蒸馏和边缘部署。
九、跨领域迁移。CodeV 的“可执行中间层 + 可验证渲染”范式可迁移到电影预可视化、动画、游戏、机器人或具身智能、科学模拟视频等场景；在 AI-for-science 中，代码 proxy 可能对应模拟器输出，验证器对应物理或统计约束，但需要领域专用的资产与评价。
十、理论问题。何时代码中间层比端到端条件生成更有信息效率？程序表达力、验证器完备性与渲染器保真度之间是否存在可刻画的三难？这些是论文尚未回答、但值得形式化研究的问题。

Q7: 总结一下论文的主要内容

一、论证主线。论文从视频生成范式迁移切入：模型已能生成高保真视频，参考条件生成也提升了主体或参考一致性，但“导演式控制”要求同时满足多个复杂约束。作者把失败归纳为三类：细粒度意图对齐不足、运动动态不准确且缺乏表现力、跨镜头或视角场景状态不持久。其核心诊断是自然语言 prompt 太隐式、不可验证，端到端扩散把外观与时空结构纠缠在一起；因此需要一个显式、可执行、可验证的符号中间层。代码被选为这个中间层：它能分解复杂指令、执行确定性运动规则、持久保存场景状态，同时把真实感外观交给视频扩散模型。
二、技术主线。CodeV 是两阶段框架。给定 U=(T,R)，第一阶段由 agentic coding pipeline 把约束翻译成可执行程序 C，经 Three.js-based 执行器 E 得到 proxy 视频 P 与元数据 M，即 (P,M)=E(C)；M 记录主体轨迹、相机状态和镜头时序。第二阶段由 Generalized Proxy Renderer 从 proxy 和提示生成写实视频 V。为构建准确 proxy，作者设计 Hierarchical Agent Orchestration，协调约束解释、时空规划、自适应运动建模和代码生成；并用 Constraint-Aware Adaptive Refinement 做基于执行的验证和定向迭代修正。验证同时使用 M 与 P：M 能覆盖相机视野外的事件与时序，P 能检查构图、主体可见性和交互。为提升渲染器，作者提出 Cross-Granularity Proxy Training，让模型适应不同几何复杂度的 proxy，并用 proxy-prompt alignment 对齐结构条件与文本或参考语义；训练片段还显示用 DMD 将模型蒸馏为 8 步生成器。
三、实验主线。论文新建 CodeVid-Bench，并配合一个公开 benchmark；benchmark 覆盖单镜头与多镜头、不同时长、主体数、prompt 长度和参考图数量，强调 compound constraints。评测分端到端视频和分阶段 proxy：分阶段报告 Intent Realization Accuracy，并拆成 Action Accuracy 与 Camera Accuracy；每条约束独立对照 proxy 视频和执行元数据验证。端到端侧评估 Satisfaction、Motion Quality、Visual Quality、Consistency、Proxy Quality 等。定性上，Fig.2 展示 Seedance 2.5 偏离相机轨迹、MiniMax H3 把侧空翻加后空翻生成为三次前空翻；定量上，表格残片显示与 Video Model [28] 的对比，但列名与数值在 PDF 抽取中错位，无法安全给出具体提升。消融方面，Table 7 显示移除 agent orchestration 或 refinement 都会降低 Action 与 Camera Accuracy；Table 9 显示 renderer fine-tuning 与 proxy-prompt alignment 各自有贡献。
四、结论与边界。作者结论是 CodeV 在约束满足、运动质量和场景状态一致性上有效且可泛化，并把 renderer 的外延扩展到更广泛的 3D 内容创建与动画工作流。需要保留的判断是：提供的 Results 章节为空，具体 SOTA 数值、人类评估、统计显著性和公开 benchmark 名称无法复核；方法表达力受程序化 proxy 限制，agent 可靠性、renderer 域间隙、长时程状态一致性和计算成本仍是关键风险。总体而言，这是一篇系统级、问题定义清晰、技术路线有辨识度的 arXiv 工作，适合从“agent + 可控生成 + 分阶段验证”角度精读，但不宜在未核对原文表格前引用其具体性能结论。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：Agent 方向（画像权重 0.10）：Hierarchical Agent Orchestration 加执行验证加迭代修正，是一个可迁移的 tool-using agent 系统模板；其“生成代码—执行—验证—纠偏”闭环可类比科学工作流中的模拟代码生成与结果核查。

## 基本信息

- 作者：Longbin Ji, Wenxue Li, Kaifei Wang, Yujia Zhang, Jiaqi Xu, Songlian Li, Xiaodi Li, Le Wang, Quande Liu, Xi Chen
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CV
- 日期：2026-12-07
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.07890`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 PDF 语义检索命中的 Introduction、Method、Conclusion 片段，并对 Results 章节缺失、表格列错位和机构信息缺失做了显式标注。
