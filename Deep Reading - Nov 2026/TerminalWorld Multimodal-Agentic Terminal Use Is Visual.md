---
user_id: "cheng tan"
paper_id: 23281
arxiv_id: "2612.00173v1"
title: "TerminalWorld Multimodal: Agentic Terminal Use Is Visual"
publish_date: "2026-11-30"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Nov 2026/2612.00173v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.00173v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Nov 2026.md"
saved_at: "2026-12-05T03:06:18"
---
# TerminalWorld Multimodal: Agentic Terminal Use Is Visual

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：terminal user interface · multimodal agents · computer-use benchmark · gui agents

## 一句话总结

论文提出 TerminalWorld Multimodal——覆盖 60 个 TUI 应用、12 个类别、365 个任务的像素级终端智能体基准，主张终端交互本质上是视觉丰富的，并通过 12 个前沿多模态模型在 200 个困难任务上的评测揭示当前智能体在科学、跨应用和实时控制场景中的显著短板。

## 摘要

> Terminals play a central role in computer use, yet they have been largely overlooked by existing multimodal research. One might assume that terminal interaction is simply a textual sequence-to-sequence problem, naturally suited to a language model issuing shell commands and reading character streams. Yet we argue that the terminal is inherently a visually rich environment: modern Terminal User Interface (TUI) applications render complex two-dimensional displays and animations, supporting tasks across 3D modeling (e.g., CAD design, mesh segmentation), scientific research (e.g., protein structure analysis, gene sequence alignment), and real-time control (e.g., strategy gaming, cluster monitoring).
> In this work, we introduce TerminalWorld Multimodal, a benchmark of 365 tasks across 60 TUI applications in 12 categories, in which an agent must accomplish a terminal goal by observing the rendered screen and acting through keystrokes and mouse input. Comprehensive experiments across 12 frontier multimodal models on the hard subset of 200 tasks show that current agents still struggle: the strongest proprietary model, GPT-6 Astra, solves only 45.5% overall, and open-weight models reach at most 12.0%. Although most models already handle routine software and system tasks well (up to 70.0%), even the best model solves fewer than half of the scientific tasks (47.8%), and its success rate drops further when tasks span multiple applications (31.8%) or require real-time control (23.3%). Project page: https://terminalworld.ai/multimodal. Code and benchmark data are available at https://github.com/terminalworld/TerminalWorld-Multimodal.

Q1: 这篇论文试图解决什么问题？

一、被挑战的默认假设
终端长期被当作文本接口：智能体发出 shell 命令，读取字符流，任务被建模为 sequence-to-sequence。论文明确反对这一默认假设，指出现代 TUI 应用会渲染二维布局、颜色与样式、边框、图表、进度条、动画和鼠标命中区域；如果只把屏幕转成纯文本，空间关系、视觉强调和动态反馈会丢失。因此论文要问的不是「终端任务是否可以用语言模型做」，而是「当观察被限制为渲染后的屏幕像素、动作被限制为键鼠输入时，多模态智能体能否完成真实终端工作」。

二、现有评测的缺口
1. 多模态 computer-use 研究主要集中在网页、桌面 GUI 和移动端，terminal/TUI 被明显低估；2. 终端 agent 评测多关注命令正确性、最终文件状态或文本输出，缺少对屏幕感知、鼠标操作、长程状态跟踪的测量；3. 专业 TUI（蛋白结构、基因比对、CAD、集群监控）把领域知识、视觉编码和交互合在一起，单靠 shell 命令生成无法覆盖；4. 跨应用工作流和实时控制需要记忆、切换和低延迟反馈，现有静态问答或单轮命令基准难以测试。

三、评测设计难点
要让「视觉终端」成为可复现实验，需要同时解决：真实 TUI 应用的可控沙箱、屏幕截图与字符网格的对应、键鼠动作的归一化、隐藏验证器、跨应用状态传递、实时任务的时序，以及不同模型官方 harness 的可比性。论文用 60 个开源 TUI 应用、365 个任务和 200 个困难任务子集来覆盖这些维度，但构建细节在检索片段中不足。

四、隐含假设与可争议点
论文的核心因果主张是「终端使用本质上是视觉的」。要成立，至少需要证明：像素观察比文本序列化带来额外信息；失败主要来自视觉感知而非规划或工具调用；官方 harness 的差异不会主导排名。摘要和结论片段支持「视觉感知是共同瓶颈」的方向，但没有给出 text-only 对照、人类基线或 harness 消融的完整证据。另一个风险是 hard subset 的选取与二元成功判定可能放大或掩盖类别差异。这些是阅读全文时应重点核对的地方。

Q2: 有哪些相关研究？

一、GUI/computer-use agent 基准
论文所在的直接脉络是多模态 computer-use 与 GUI agent 评测。检索到的参考文献片段明确出现 UINavBench（ICCV 2025）与 ProSoftArena，前者关注交互式数字代理的综合评测，后者从名称看偏向软件或专业任务 arena；这说明本文与「真实软件环境 + 多模态观察 + 可验证任务」的基准传统相邻。更广的领域常识还包括 WebArena、OSWorld、VisualWebArena、Mind2Web、AndroidWorld 等网页、桌面或移动 GUI 基准，但这些是否被本文引用需回原文核对，不能当作已确认的参考文献。

二、终端/CLI agent
另一条脉络是以命令行终端为中心的 agent 评测：任务通常要求模型生成 shell 命令、编辑文件、完成系统管理或软件工程目标，评价看最终文件或命令结果。这类工作证明了终端任务的重要性，但观察往往是文本化的命令输出，动作是命令级而非键鼠级。本文的差异在于强制像素观察和低层交互，把「终端」从文本环境改造成视觉环境。

三、多模态 UI 理解与 grounding
第三类相关工作是屏幕解析、OCR、图标与控件定位、坐标预测和视觉链式推理。TUI 的特殊性在于字符网格、颜色与样式、边框和动画共同编码状态；这与网页 DOM 或桌面截图都不同，可能既需要 OCR，也需要布局和时序理解。

四、专业科学工作流
论文把 bioinformatics、chemistry、astronomy、biophysics、CAD 与 mesh segmentation、gene alignment、protein structure 等纳入任务，这把它与 AI-for-Science 的 agent 评测连接起来。相关研究通常关注领域工具调用或数据流程，本文关注的是「专家级 TUI 的视觉操作」这一更窄但更可验证的层面。

五、本文的相对位置
本文的差异化主张是：终端不是纯文本 seq2seq，而是视觉丰富的交互环境；因此需要 60 个真实 TUI 应用、12 个类别、365 个任务、键鼠动作和隐藏验证器。与既有 GUI 基准相比，它补的是 terminal/TUI 这一被忽略的模态；与文本终端基准相比，它补的是像素感知和鼠标交互。具体引用覆盖与基线选择仍需以全文 Related Work 为准。

Q3: 论文如何解决这个问题？

一、基准规模与任务空间
TerminalWorld Multimodal 由 365 个任务、60 个开源 TUI 应用、12 个类别构成。摘要给出的任务示例覆盖 3D 建模（CAD 设计、mesh segmentation）、科学研究（protein structure analysis、gene sequence alignment）、实时控制（strategy gaming、cluster monitoring）；结论片段还可见 Bioinformatics、Chemistry、Astronomy、Biophysics、Graphic Design、SWE & SysAdmin、Productivity 等类别标签，以及 lynx、NeoMutt 等具体应用。完整的 12 类清单与每类任务数在检索片段中不完整。

二、交互协议
1. 观察：智能体只看渲染后的终端屏幕，而不是直接读取 shell 文本或应用内部状态；这使颜色、布局、边框、图表、动画和光标位置都成为可用或必须处理的信号。
2. 动作：键盘输入与鼠标输入并用。结论片段显示动作规格包含 click、drag，并在两个端点之间做 interpolated motion，带 duration_ms 等参数；这说明 benchmark 不是只支持离散命令，而是支持连续的指针操作。
3. 终止与验证：片段出现 finish 动作，用于结束 episode 并把 sandbox 交给 hidden verifier；这暗示评分不是靠模型自报成功，而是靠隐藏检查器验证最终状态或产物。
4. 运行约束：片段还出现 per-task 的 model turn cutoff 或 token cutoff、per-turn cap、system/developer instructions，以及 grid_video_stop、grid_video_status、artifact_id 等工具痕迹；这些可能是屏幕记录或产物提交接口，但片段不完整，不能确定其完整 API。

三、评测协议
论文在 200 个 hard tasks 上评测 12 个 frontier multimodal models，并使用各模型的 official agent harness。评价指标是任务成功率，并按总体、常规软件与系统、科学、跨应用、实时控制等切片报告。按片段中的 2,400 次运行推断，应为 12 个模型 × 200 个任务的全因子评测；423 次成功对应 17.6% 的跨模型总体成功率。

四、设计权衡
1. 真实应用 vs 可复现性：用 60 个开源 TUI 应用提高生态效度，但版本、终端渲染、字体和窗口大小会影响截图，需要固定环境。
2. 像素观察 vs 文本序列化：像素更贴近真实使用，也更能检验论文主张，但会引入分辨率或 OCR 瓶颈，且缺少 text-only 对照时难以归因。
3. 隐藏验证器 vs 透明度：隐藏验证器减少 reward hacking，但外部复现和错误分析需要公开验证逻辑或至少公开失败案例。
4. hard subset vs 全覆盖：200 个困难任务能拉开模型差距，但可能改变类别比例，不能直接外推到 365 个任务。
5. official harness vs 纯模型比较：使用官方 harness 更接近产品形态，但模型与脚手架混杂，排名不能完全归因于基础模型能力。

五、待核对缺口
任务如何编写、验证器如何实现、截图分辨率与采样频率、动作空间是否包含滚轮、组合键、剪贴板、成功是否二元、是否有部分分、是否有重试、12 个类别的具体定义与任务分布，均需回原文和附录确认。

Q4: 论文做了哪些实验？

一、实验设置
1. 评测对象：12 个 frontier multimodal models。摘要点名最强闭源模型 GPT-6 Astra；结论片段可见的模型还包括 GPT-6.1 Sol、Claude Opus 5、Gemini 4 Argon、Grok 4.7、Muse Wonder、Muse Spark 1.3、Kimi K3、DeepSeek-V4.1-Flash、MiniMax-M3.1-Flash 等，非完整名单。
2. 数据：365 个任务中的 200 个 hard tasks；60 个开源 TUI 应用、12 个类别。
3. 协议：像素观察、键鼠动作、official agent harness、per-task turn 或 token cutoff、hidden verifier、finish 终止。
4. 规模：结论片段报告 2,400 次运行，423 次成功（17.6%）、1,977 次失败（82.4%）；若按 12×200 推断，2,400 与全因子设置一致。

二、主结果
1. 最强闭源 GPT-6 Astra 总体成功率 45.5%，仍未过半数。
2. 开放权重模型最高 12.0%，与闭源最强相差约 3.8 倍；但这一差距混合了模型能力、工具调用和官方 harness 差异。
3. 跨 12 个模型的总体平均为 17.6%（由 423/2,400 推断），说明分布明显偏向低成功率，不能只看最强模型。

三、分场景结果
1. 常规软件与系统任务：上限 70.0%，说明部分日常 TUI 操作已可被较好处理。摘要没有说明 70.0% 是单模型最佳还是类别平均，引用时需注意口径。
2. 科学任务：最佳模型 47.8%，未过半数；但该数字高于其总体 45.5%，所以不能简单说「科学任务是最低类别」，更准确的说法是「科学任务仍未解决，且接近总体瓶颈」。
3. 跨应用任务：最佳模型 31.8%，相比常规任务明显下降，指向状态传递、应用切换和长程记忆问题。
4. 实时控制：最佳模型 23.3%，是最明显的低点之一，可能与 turn-based harness、延迟、连续反馈和动作时序有关。

四、失败分析
结论片段以「Fine-Grained Visual Perception Remains a Shared Bottleneck」为小标题，指出细粒度视觉感知错误同时影响强模型和弱模型；这支持论文的视觉主张。片段还出现「73.6% 的失败运行……」的统计，但关键谓语被截断，无法判断是主动结束、超时、未完成还是其他失败模式，需回原文。

五、证据缺口
检索片段没有给出完整的分模型与分类别表格、置信区间、人类基线、text-only 对照、harness 消融、动作错误与感知错误的分解。因此目前能确认的是「结果数字与总体趋势」，不能确认「视觉感知是唯一或最主要因果因素」。此外，摘要称 GPT-6 Astra 为最强闭源，结论片段又列出 GPT-6.1 Sol，模型代际与最终排名存在不一致，需以原表为准。

Q5: 发现了什么实验现象？

一、能力断层是结构性的，不是均匀难度
常规软件与系统任务可达 70.0%，但总体最强只有 45.5%、跨模型平均 17.6%。这说明 benchmark 内部存在明显的任务簇：一类是模式化、短程、以文本或表单为主的 TUI 操作；另一类是科学可视化、跨应用、实时控制等高难任务。把 365 个任务压成一个总分，会掩盖这种结构性差异。

二、科学任务「未过半数」但并非相对最低
最佳模型科学任务 47.8%，低于 50%，却略高于其总体 45.5%。因此更稳妥的解读是：科学 TUI 仍是瓶颈之一，但不能据此说科学类别比跨应用或实时控制更难；跨应用 31.8% 和实时 23.3% 才是更明显的悬崖。这个细节对论文叙事很重要，避免把「科学任务难」过度戏剧化。

三、跨应用与实时控制暴露了协议级问题
1. 跨应用 31.8%：失败可能来自状态记忆、窗口或会话切换、剪贴板或文件 handoff、不同应用键位不一致，而不只是视觉感知。
2. 实时 23.3%：如果 harness 是 turn-based、每步等待模型推理，那么实时游戏或监控任务天然受延迟限制；这可能低估模型能力，也可能说明现有 agent 架构不适合连续控制。
3. 这两类结果提示：terminal agent 的瓶颈不只是「看懂屏幕」，还包括时序、动作延迟、长程记忆和跨工具状态管理。

四、视觉感知是共同瓶颈，但归因需谨慎
结论片段明确把「细粒度视觉感知」列为 shared bottleneck，且错误同时影响强模型与弱模型。这支持「终端使用是视觉的」这一核心主张。但共同瓶颈也可能来自统一的截图分辨率、终端字体渲染、OCR 失败或图像压缩；若所有模型共享同一观察 pipeline，感知瓶颈会被系统性放大。需要看是否有高分辨率或文本化屏幕的对照实验。

五、失败统计的启示与缺口
2,400 次运行中 82.4% 失败，说明 hard subset 确实很难；423 次成功（17.6%）与最强模型 45.5% 的差距，反映模型间方差很大。片段中「73.6% 的失败运行……」被截断，不能据此断言「大多数失败是主动放弃」或「大多数失败是超时」。这类失败分类是理解 benchmark 构念效度的关键，必须回原文表格。

六、可能的反例与负结果
1. 若 text-only 的终端屏幕序列化在常规任务上接近像素模型，则「视觉本质论」只在科学可视化和鼠标密集型任务上成立，而非整个终端。
2. 若 open-weight 模型在相同 harness 下差距缩小，则 12.0% 与 45.5% 更多是工具或脚手架差距，而非多模态能力差距。
3. 若实时任务在异步或低频推理下显著提升，则 23.3% 反映的是评测协议与架构错配，而不是模型不会实时控制。
这些反例在检索片段中尚无法验证，是后续阅读最值得找的消融。

Q6: 有什么可以进一步探索的点？

一、把「视觉贡献」做成可识别实验
最直接的方向是同一任务、同一 harness 下比较：像素截图、终端字符网格序列化、OCR 与布局文本、以及像素加文本混合观察。若像素观察只在科学可视化和鼠标任务上带来增益，就能把论文的「视觉本质论」细化为条件性主张；若常规任务文本化后不掉点，则 benchmark 的视觉约束主要是生态效度而非能力瓶颈。

二、提升细粒度视觉感知
包括高分辨率截图、终端 cell-grid 解析、颜色与样式、边框、光标建模、图表与动画的时序编码、OCR 与图标 grounding，以及把感知结果显式写入工作记忆。还可以研究「看哪里」：让 agent 主动缩放、滚动、截取区域，而不是每步压缩整屏。

三、动作精度与连续控制
鼠标拖拽的 interpolated motion、双击、右键、滚轮、组合键、长按、焦点切换都值得系统评测。实时任务需要异步执行、动作排队、延迟补偿和帧率自适应；否则 turn-based 推理会成为上限。

四、跨应用状态与记忆
跨应用 31.8% 的低分指向持久记忆、任务分解、窗口与会话管理、剪贴板或文件 handoff、以及不同 TUI 的键位迁移。可以研究显式状态图、应用级工具抽象、以及「先探索再执行」的课程。

五、科学 TUI 的领域适配
protein structure、gene alignment、CAD 与 mesh、astronomy、chemistry 等任务需要领域视觉素养。方向包括专家轨迹、领域工具调用、可视化标注，以及把领域知识注入感知与规划。对 AI-for-Science 来说，这类「专家界面操作」比纯问答更接近真实科研工作流。

六、benchmark 与评测协议
1. 公开完整 365 任务结果、类别分布、置信区间和失败分类；2. 增加人类专家基线、text-only 基线、harness 消融；3. 控制 TUI 版本、终端尺寸、字体、颜色主题；4. 引入部分分或过程奖励，避免二元成功掩盖接近完成的行为；5. 建立 contamination 与版本更新机制；6. 公开 hidden verifier 的规范或至少公开验证接口，提升可复现性。

七、训练与数据
可用成功轨迹做 imitation learning、用 verifier 做 RL、从常规任务课程化迁移到科学、跨应用和实时任务；也可以合成 TUI 状态-动作数据，但需防止只在合成渲染上过拟合。

八、安全与部署
终端 agent 具有高权限：rm、权限修改、网络访问、集群操作都可能造成真实损害。未来工作需要沙箱逃逸检测、危险命令约束、可中断执行、审计日志和人类确认机制；这些应与能力评测同步，而不是事后补丁。

Q7: 总结一下论文的主要内容

一、论文定位与核心主张
从标题、摘要和结论片段看，这是一篇以 benchmark 为中心的论文，而不是提出新的多模态模型架构。它要纠正一个默认假设：终端交互不是单纯的文本 sequence-to-sequence，不能只让语言模型发 shell 命令、读字符流。现代 TUI 会渲染二维布局、颜色、边框、图表、进度条、动画和鼠标命中区域，因此终端使用本质上是视觉的。论文把问题重述为：agent 只观察渲染屏幕，只用键盘和鼠标，能否完成真实终端目标。

二、基准规模与任务空间
TerminalWorld Multimodal 包含 365 个任务、60 个开源 TUI 应用、12 个类别。摘要给出的场景包括 3D 建模（CAD 设计、mesh segmentation）、科学研究（protein structure analysis、gene sequence alignment）、实时控制（strategy gaming、cluster monitoring）。结论片段还可见 Bioinformatics、Chemistry、Astronomy、Biophysics、Graphic Design、SWE & SysAdmin、Productivity 等类别，以及 lynx、NeoMutt 等应用。完整类别清单和每类任务数在检索片段中不完整，不能据此复原 12 类的精确分布。

三、交互协议与验证
agent 的观察是渲染后的终端屏幕，而不是应用内部状态或纯文本输出；动作包括键盘和鼠标，片段显示 click、drag 以及带 duration_ms 的 interpolated motion。episode 通过 finish 动作结束，sandbox 交给 hidden verifier 判断成功。片段还出现 per-task turn 或 token cutoff、per-turn cap、system/developer instructions，以及 grid_video_stop、grid_video_status、artifact_id 等工具痕迹，说明 harness 可能支持屏幕记录和产物提交，但完整 API 需回原文确认。

四、实验设计
论文在 200 个 hard tasks 上评测 12 个 frontier multimodal models，使用各自 official agent harness。摘要报告：最强闭源 GPT-6 Astra 总体 45.5%，开放权重最高 12.0%；常规软件与系统任务上限 70.0%，最佳模型科学任务 47.8%，跨应用 31.8%，实时控制 23.3%。结论片段补充：2,400 次运行中 423 次成功（17.6%）、1,977 次失败（82.4%），并把「细粒度视觉感知」列为强模型与弱模型共同的瓶颈。

五、论证主线
论文的论证可以概括为三步：1. 终端被多模态研究忽视，且被错误地文本化；2. 真实 TUI 的视觉复杂度和专业场景足以构成独立评测维度；3. 12 个前沿模型在 200 个困难任务上的低成功率，以及科学、跨应用、实时控制的进一步下降，证明现有 agent 仍不能胜任视觉终端使用。这个论证的说服力主要取决于 benchmark 的构念效度：任务是否真的需要视觉、失败是否真的来自感知、harness 是否可比。

六、关键发现与机制解释
1. 常规任务与困难任务之间存在明显能力断层，说明 terminal agent 不是全面失败，而是「日常可做、专业或长程或实时不行」。
2. 科学任务 47.8% 未过半数，但略高于总体 45.5%，因此更准确的表述是「科学 TUI 仍是瓶颈」，而不是「科学类别最低」。
3. 跨应用 31.8% 与实时 23.3% 是更明显的悬崖，分别指向状态记忆、应用切换和时序、延迟、连续控制。
4. 失败分析把细粒度视觉感知列为共同瓶颈，支持「视觉终端」主张；但共享截图 pipeline、OCR 分辨率、harness 差异都可能放大这一瓶颈，需对照实验才能定因。

七、贡献
1. 提出并开源一个覆盖 60 个 TUI 应用、12 类、365 任务的像素级终端 agent benchmark；2. 把 terminal interaction 从文本命令生成重述为视觉观察加键鼠动作问题；3. 在 200 个困难任务上系统评测 12 个前沿多模态模型；4. 给出常规、科学、跨应用、实时的分层结果，揭示能力断层；5. 通过 hidden verifier、sandbox、finish 协议提高评测可验证性；6. 提供 failure analysis，指出视觉感知是 shared bottleneck。

八、边界与待核对
1. 论文只报告 hard subset 200 的结果，完整 365 任务的分布与难度未知；2. 60 个开源 TUI 的版本、渲染环境、字体和颜色主题可能影响可复现性；3. official harness 使模型能力与脚手架混杂；4. 至少在检索片段中未见 text-only 对照、人类基线、harness 消融和置信区间；5. 二元成功判定可能掩盖部分完成；6. 模型命名与日期呈现为 2026 年与 GPT-6 等未来设定，和当前公开生态不一致，引用具体排名前必须核对版本；7. 摘要称 GPT-6 Astra 最强，结论片段又出现 GPT-6.1 Sol，代际关系需以原表为准。

九、阅读判断
如果关注 agent 评测、computer-use、多模态 UI grounding 或 AI-for-Science 的专家工作流，这篇论文值得读：它的价值主要不在新算法，而在把 terminal/TUI 这一被忽略的视觉交互面做成可评测对象。阅读时应优先核对 benchmark 构建、验证器、text-only 对照和失败分类，而不是只看 45.5% 这个总分。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与 agent 方向直接重合：terminal/TUI 是 agent 的高价值真实环境，涉及像素观察、键鼠动作、长程状态和验证器。

## 基本信息

- 作者：Zhaoyang Chu, Tianyi Zhao, Shuaiting Li, Peter O'Hearn, Mark Harman, Earl T. Barr, Federica Sarro, He Ye
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CV, cs.AI, cs.SE
- 日期：2026-11-30
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.00173v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了 PDF 语义检索命中的摘要与结论片段，并按字段锚点区分背景、方法与结果；但片段存在断行、截断和表格残片，benchmark 构建、验证器与完整实验表需回原文核对，且元数据中的 2026 年与 GPT-6 等命名与当前公开模型生态不一致，引用具体排名前应确认版本。
