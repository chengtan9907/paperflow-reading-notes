---
user_id: "cheng tan"
paper_id: 25784
arxiv_id: "2612.35454v1"
title: "Martel: A Persistent 3D World Generator"
publish_date: "2026-12-21"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.35454v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.35454v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-26T14:43:23"
---
# Martel: A Persistent 3D World Generator

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：d world generation · single-image 3d generation · persistent 3d scene · autoregressive diffusion

## 一句话总结

Martel 是一个把单张图像变成显式、持久 3D 世界的原生生成模型：它扩展 Atlas 的自回归扩散框架，使其直接生成 3D blocks，并通过 3D 资产与 posed RGB-D 的统一体素化、由粗到细的分层 block 生成，输出可渲染、可编辑、可拼接到 80 m 级乃至更大范围的 3D Gaussians 或带 PBR 材质的 mesh。

## 摘要

> In 3D world generation, a conditioning image can be consistent with many possible 3D worlds. Generating a persistent world requires committing to just one of them, so that unseen views are correctly resolved. We introduce Martel, a generative model that turns a single image into an explicit, persistent 3D world. Starting from Atlas, an autoregressive diffusion model trained to generate posed images, we extend the same generative framework to directly model 3D geometry and appearance. A central challenge in scaling native 3D generation is the scarcity of 3D training data. We address this limitation by bringing both 3D assets and RGB-D captures into a common volumetric representation, granting us access to a larger training set than with explicit 3D assets alone. Martel generates worlds hierarchically by first laying out their large-scale structure and then filling in fine-scale detail. From a single image, we demonstrate the generation of scenes spanning 80 m blocks, represented as 3D Gaussians or meshes with physically based rendering (PBR) materials. We also demonstrate layout block tiling allowing us to extend our generations indefinitely. We further demonstrate how these worlds can be controlled, edited, and extended through top-down maps and 3D outpainting.

Q1: 这篇论文试图解决什么问题？

1. 任务定义与“持久性”门槛：论文研究从单张图像生成持久 3D 世界。输入图像只显示场景的一部分，例如雪街图中建筑正面可见而背后不可见；相机绕行后，原先被遮挡的表面会进入视野。论文把 persistence 定义为：无论相机沿哪条路径到达，任意两个视角在共视表面上的几何与材质必须一致。这个定义比“单图生成一张新视角”更强，它要求模型在长距离漫游、遮挡消除和自由视角下保持同一个 3D 实体，而不是逐帧生成互相矛盾的图像。
2. 核心困难是欠定条件下的“承诺”：一张条件图像可以对应许多可能的 3D 世界，模型必须选择其中一个具体世界，并让不可见视角按这个选择正确解析。这里既有几何歧义（建筑背面、地形、遮挡物），也有材质/光照歧义（反光、阴影、材质参数）。因此任务不是传统单视图重建，而是带生成选择的 3D 补全；评价重点应是多视角几何一致性、材质一致性和不可见区域的可信度，而不仅是输入视角的像素对齐。
3. 现有三类路线的缺口：view-based 方法建模视角分布，能利用丰富图像/视频数据，Atlas 即生成 posed images 的自回归扩散模型；但长序列 rollout 的 view consistency 难以保证，且从生成视图恢复一致 3D 需要额外融合，误差会在推理时累积。agentic 方法用 LLM 规划并调用程序化建模工具、现有 3D 资产等，代码适合表达结构化关系和重复结构；但程序紧凑性依赖可用几何 primitives，像树枝这类有机几何往往需要复杂过程，且难以直接保证照片级 PBR 外观。native 3D generators 直接建模 3D 场景分布，避免视图融合，但受限于 3D 训练数据稀缺，规模、细节和可控性都难扩展。
4. 数据瓶颈与表示问题：显式 3D 资产数量有限；posed RGB-D captures 更丰富但格式、噪声、覆盖和坐标系不统一。论文把 3D assets 与 RGB-D captures 带入公共 volumetric representation，并将 posed color+depth 离线融合为 3D 训练目标，而不是像 Atlas 那样在推理时融合生成的视图。这引出一个关键权衡：统一表示能扩大数据，但融合质量、深度噪声、资产与真实捕获的分布偏差会传导到生成结果；摘录没有给出数据规模和融合误差分析，需要读全文核对。
5. 尺度、层级与拼接：目标跨度达到 80 m blocks，室外由 10 m detail blocks refine 80 m layout block，室内由 2.5 m detail blocks refine 10 m layout block；layout block tiling 号称可无限扩展。这要求同时解决全局布局、局部细节、跨 block 一致性和接缝问题。分层生成是合理路线，但粗阶段误差可能被细阶段放大，block 拼接处的几何/材质漂移需要定量检验。
6. 控制、编辑与输出表示：论文不只做无条件生成，还展示 top-down maps 控制、3D outpainting 扩展，以及通过俯视高度图进行对象移动、增删等编辑；输出同时支持 3D Gaussians 和带 PBR 材质的 mesh，后者面向重光照。这里的关键问题是控制信号（语义图、高度图）与输入图像冲突时如何取舍，以及编辑后的世界是否仍与原始图像一致；摘录只给出例子，未给量化协议。
7. 隐含假设与评价缺口：方法隐含假设显式 3D 表示是持久性的合适载体、统一体素表示足以保留训练所需的几何/外观、层级 block 能兼顾规模与细节、单图条件加俯视图足以约束大尺度布局。摘录主要展示定性结果，未见定量 benchmark、baseline、消融、训练/推理成本、失败案例或用户研究；因此不能据此判断它相对 Atlas、agentic 方法或既有 native 3D generators 的绝对优势，也不能确认 80 m 拼接和 PBR 重光照在压力测试下的稳健性。

Q2: 有哪些相关研究？

1. View-based 3D world generation：论文把“生成场景的视角”作为第一类路线。这类方法建模视角分布，受益于大量图像和视频数据；Atlas 是代表，按自回归方式生成 posed images，并以先前视角为条件。其优势是数据丰富、图像先验强；缺口是长序列生成中的 view consistency，以及从多视角恢复一致 3D 的额外融合成本与误差累积。Martel 明确从 Atlas 出发，但把输出单元改为 3D blocks，因此与这类工作形成“同框架、不同生成目标”的关系。
2. Agentic / 程序化场景构建：第二类路线用 LLM 规划并调用程序化建模工具、已有 3D 资产或其他工具来搭建场景。代码适合表达结构化关系、重复结构和可编辑逻辑；但程序的紧凑性取决于 primitive 集合。对树枝等有机几何，基础 primitive 往往需要复杂过程。论文借此指出：agentic 方法强于符号化控制，弱于开放几何与照片级外观的直接生成，而 Martel 选择直接生成 3D 场景来绕开这一瓶颈。
3. Native 3D generators：第三类路线直接建模 3D 场景分布，渲染视角是生成的派生结果，而不是生成目标本身。其潜在优势是视角一致、无需推理时融合；核心瓶颈是 3D 训练数据稀缺。Martel 将自己定位为 native 3D world generator，并以数据统一、分层 block 生成和输出表示来应对该瓶颈。
4. 3D 表示与数据融合：论文把 3D assets 与 posed RGB-D captures 统一到 volumetric representation；几何采用 truncated unsigned distance field；与提取 unsigned field 的零水平集不同，Martel 提取距表面一个体素的 level set，形成薄的双面 shell。相关工作通常只在显式 3D 资产上训练，或依赖多视角图像融合；论文的差异点在于离线融合 posed color+depth 构造 3D training targets，从而扩大训练集。
5. 自回归扩散与分层 block 生成：Atlas 的自回归扩散在视角序列上展开；Martel 将同一框架扩展到 3D blocks，并以“大尺度布局—细尺度细节”的层级组织生成。室外 10 m detail blocks refine 80 m layout block，室内 2.5 m detail blocks refine 10 m layout block；layout block tiling 进一步支持无限扩展。这一思路与场景布局/细节分离、coarse-to-fine 生成和分块拼接相关。
6. 定位总结：Martel 不是 view-based 方法，也不是让 LLM 输出建模指令的 agentic 方法，而是保留 Atlas 的自回归扩散范式、把目标改为显式 3D block 的 native 3D generator；其新意集中在数据统一、层级 block、薄壳几何提取、PBR/3DGS 输出以及 top-down/3D outpainting 控制接口。

Q3: 论文如何解决这个问题？

1. 总体框架：Martel 是 native 3D world generator，不是先生成多视角再融合。它从 Atlas 的自回归扩散框架出发，把 Atlas 中“由目标相机位姿指定生成哪个视角”的 posed-image 生成，扩展为直接生成 3D blocks。换言之，同一生成范式被保留，但输出单元从 posed image 变为显式 3D 场景块。
2. 统一数据与训练目标：论文把 3D assets 与 posed RGB-D captures 统一到公共 volumetric representation，以获得比显式 3D 资产更大的训练集。对 RGB-D 数据，输入不是单张图，而是相机位姿已知的 color 与 depth；作者离线融合这些 posed color+depth 来构造 3D training targets，而不是像 Atlas 那样在推理时把生成的视图融合成 3D。几何用 truncated unsigned distance field 表示；原文片段还提到，与提取 unsigned field 的零水平集不同，Martel 提取离表面一个体素的 level set，得到薄的双面 shell，从而减少孔洞和松散碎片（Figure 4），每个 block 只对自己分配到的体素做 mesh。
3. 几何生成与 coarse-to-fine：原文提到 geometry pretraining 分两阶段，coarse tokens 与 fine VAE 配合；fine VAE 来自阈值化 coarse grid，fine stage 只在 active cells 内生成表面，active set 比 occupied cells 更大，用于覆盖候选/邻域单元。具体分辨率、token 数和第二阶段设置需查正文/附录，摘录未完整给出。可以确认的是：模型不是在单一分辨率上一次性生成全部 3D，而是粗到细地先生成占据/结构，再在活跃区域生成更高分辨率表面。
4. 分层 block 生成：Martel 以 block 为基本单元构建世界。室外场景由 10 m detail blocks refine 一个 80 m layout block；室内场景由 2.5 m detail blocks refine 一个 10 m layout block。生成顺序是先大尺度布局，再填细尺度细节；这种层级使大范围布局与局部高保真细节可以分开建模。layout block tiling 进一步允许在布局层重复/拼接块，从而把生成范围无限扩展。
5. 外观、材质与输出：输出可以是 3D Gaussians，也可以是带 PBR 材质的 textured mesh。论文说明 material model 从输入 perspective image 为几何贴图；在 top-down 设置中，几何可由语义图和高度图单独生成，材质模型再用输入透视图像上色。室内结果显示，在 2.5 m indoor blocks 上生成后，可由 semantic map、color map 和一张或多张图像生成外观；从输入相机看，家具和墙面装饰跟随输入图像。
6. 条件与训练技巧：模型可使用输入图像、俯视语义图、高度图、颜色图等条件。原文明确提到“对部分训练样本丢弃图像”可启用 image guidance；这与常见的条件 dropout/无分类器引导思路相近，但摘录只给出这一句，具体机制和引导强度需查 Section A.2 与 [39]。
7. 控制与编辑接口：top-down maps 用于控制布局；3D outpainting 用于扩展场景；高度图还可用于对象级编辑，例如移动建筑、增加/移除树木或建筑、移除停放车辆并在原处种树。整体设计把“生成几何”和“生成外观/材质”部分解耦，便于用地图和图像分别控制结构与材质。
8. 为什么这样设计：显式 3D 输出避免推理时视图融合，天然支持一致渲染；统一 volumetric 数据缓解 3D 资产稀缺；层级 block 兼顾 80 m 规模与细尺度细节；3D Gaussians 便于实时渲染，mesh+PBR 便于重光照和下游编辑；top-down 接口提供比纯图像条件更直接的空间控制。

Q4: 论文做了哪些实验？

1. 实验范围与可见证据：提供的摘录来自 Results 和 Introduction，展示的是定性结果和系统能力演示，而非完整定量表格。论文报告从单张图像生成单个 10 m blocks 和 80 m worlds，先以 3D Gaussians 展示，再以带 PBR 材质的 textured meshes 展示；还展示从 top-down maps 生成的世界。渲染包括输入视角和 novel views：输入视角检查与图像的 alignment，novel views 检查遮挡区域生成。
2. 单 block 实验：Figure 6 展示三个 10 m blocks，每个由一张图像生成。从输入视角看，图像与生成场景对齐；从 novel views 看，生成具有合理的几何和外观，且栏杆、楼梯、细树枝等细节得到保留。作者据此说明 Martel 能把部分视图变成完整、细节充分且与输入图像对齐的 block。
3. 80 m worlds：Figure 7 把规模扩展到 80 m worlds，以 3D Gaussians 表示。每组展示输入图像和生成的 80 m world；从输入相机渲染时，建筑和地面与图像一致；从上方和后方观察时，世界扩展到图像之外，街道、建筑和地形保持同一风格。雪街示例扩展成带城堡主楼和城墙的小镇。
4. mesh 与重光照：Figure 8 展示带 PBR 材质的 textured meshes，用于说明输出不仅可作 Gaussian 渲染，还可进入材质/重光照流程；摘录在“Figure 8 presents…”处截断，重光照的定量效果在可见片段中不足。
5. Top-down 控制：Section 6.1 的 top-down 模型可以从 semantic map 和 height map 单独生成几何，再由 material model 根据输入 perspective image 贴图。室内实验提到先在 2.5 m indoor blocks 上生成，然后由 semantic map、color map 和一张或多张图像生成外观；从输入相机看，家具和墙面装饰跟随图像，从上方看可见整栋房屋。
6. 编辑与扩展：高度图示例展示了几类编辑：把建筑移动约 3.5–10 m、增加一排树、移除建筑以打开通往街道的通道、移除停放的汽车并在原处种树；图中还展示高度图与街景等不同视图的对照。3D outpainting 和 layout block tiling 在摘要中被明确提到，但摘录未给出其完整实验表格。
7. 缺失的评测信息：训练数据规模与配比、训练/推理算力、运行时间、定量指标、baseline、消融、用户研究、失败案例均未在摘录中出现。因此本字段只能归纳实验设计和定性展示，不能报告数值提升或统计显著性。

Q5: 发现了什么实验现象？

1. 输入视角对齐与 novel view 补全可以同时成立（定性）：从输入相机渲染时，生成场景与输入图像在建筑、地面等主要结构上对齐；从 novel views 看，遮挡区域也能生成合理几何与外观。这里的原文措辞是 reasonable geometry and appearance，而不是几何精确或材质精确；说明作者展示的是可信补全，不是可测量的重建误差。
2. 细结构保留是可见的优势现象：10 m block 示例中栏杆、楼梯和细树枝被保留。对显式 3D 生成而言，这类薄结构很容易在体素化、mesh 提取或分块边界处丢失；该现象支持“细尺度 detail block + 薄壳提取”的设计，但仍缺少跨样本统计。
3. 大尺度风格连贯：80 m world 示例中，输入图像之外的街道、建筑和地形延续同一风格；雪街扩展成带城堡主楼和城墙的小镇。这是对“单图只覆盖局部、世界需向远处扩展”的直接展示，说明布局层级和 block 拼接能够产生超出输入视野的结构；但接缝、重复模式和长期漂移没有定量压力测试。
4. 几何提取的薄壳策略减少孔洞与松散碎片：论文提到与提取 unsigned field 零水平集的方法相比，提取距表面一个体素的 level set 可得到薄的双面 shell，留下更少孔洞和 loose fragments（Figure 4）。这是一个与表示选择直接相关的实验现象，说明表面提取偏移会显著影响 mesh 质量；不过该现象来自方法描述与图示，摘录未给出孔洞率等指标。
5. 几何与外观可以部分解耦：top-down 模型仅凭 semantic map 和 height map 生成几何，material model 再从输入 perspective image 贴图；室内结果中，输入相机下的家具和墙面装饰跟随图像，而从上方可见整栋房屋。这揭示了一个有用的控制现象：布局可由俯视图决定，外观可由图像决定。潜在张力是当俯视布局与输入图像不一致时，材质如何重投影、是否会出现纹理错位，摘录未回答。
6. 高度图编辑具有对象级可控性：可见示例包括把建筑移动约 3.5–10 m、增加树列、移除建筑打开通道、移除停放汽车并种树。这说明控制信号不仅是全局条件，也能驱动局部几何增删；但编辑后的遮挡一致性、材质保持和输入视图对齐没有量化。
7. 多表示输出拓展下游用途：同一生成能力可输出 3D Gaussians 或带 PBR 材质的 mesh，后者支持重光照。该现象的意义在于世界不只是可渲染，还具备材质编辑潜力；但可见摘录未展示重光照误差、材质分解质量或不同光照下的稳定性。
8. 训练侧的 image guidance 现象：原文提到对部分训练样本丢弃图像可启用 image guidance。这属于训练设计观察，说明模型可在有图/无图条件下工作；其具体引导行为和失败模式需查附录。
9. 反直觉与张力：单图条件本应对应多解，模型却要在未见区域“承诺”一个世界；分层 block 能扩展到 80 m，但粗布局误差可能被细节阶段放大；top-down 控制可改变布局，却可能与输入图像外观冲突。摘录没有给出这些张力的失败案例、消融趋势或 scaling trend，因此只能将其列为需要全文核对的评价点，不能当作已被解决的问题。

Q6: 有什么可以进一步探索的点？

1. 建立持久性评测协议：需要定量衡量跨视角几何一致性和材质一致性，例如多视角深度/法线一致性、共视表面重投影误差、跨 block 接缝误差、长距离漫游漂移、材质 BRDF 稳定性；并区分输入视角对齐与不可见区域可信度，避免只报渲染图感知分数。
2. 压力测试层级生成与 block tiling：系统改变 80 m layout、10 m detail、室内 2.5 m/10 m 的尺度组合，统计接缝、重复模式、风格漂移和粗阶段误差传播；研究自适应 block 大小、跨块全局记忆、布局重规划以及在更大范围（街区、城市）上的扩展。
3. 扩充与清洗 3D 训练数据：量化 3D assets 与 RGB-D captures 的分布偏差、深度噪声、位姿误差和融合伪影对生成的影响；探索更稳健的 volumetric 融合、传感器噪声建模、真实捕获与合成资产的配比，以及数据规模扩大后的 scaling 行为。
4. 改进几何表示与 mesh 提取：进一步比较 truncated unsigned distance、one-voxel shell、零水平集和其他隐式/显式表示对薄结构、透明物体、孔洞和松散碎片的影响；研究更 watertight 的 mesh、可变 shell 厚度和分块 mesh 的无缝融合。
5. 增强 PBR 与重光照：需要定量评估材质分解、粗糙度/金属度估计、不同光照下的外观一致性和阴影重渲染；探索在 top-down 新布局下如何避免透视纹理重投影错位，以及多图像材质融合和光照解耦。
6. 更丰富的控制与编辑：把 top-down semantic/height map 扩展到文本、场景图、对象级属性和物理约束；研究编辑操作（移动建筑、增删树木和车辆）对遮挡区域、材质保持和原始图像一致性的影响；发展交互式 3D outpainting 和局部重生成。
7. 与 agentic 工作流结合：让 LLM agent 将 Martel 作为 3D 世界生成工具，与程序化建模、资产检索和布局规划混合；研究代码/语言控制与生成式几何如何互补，以及 agent 如何检查持久性和接缝质量。
8. 走向动态、物理与具身场景：当前证据指向静态世界（推测），后续可探索动态对象、物理可交互性、机器人与 embodied AI 仿真、数字孪生和游戏/AR/VR 资产管线；需要同时解决时间一致性、碰撞体和仿真可用性。
9. 提升效率与可扩展性：报告并优化训练成本、推理延迟、active cell 选择、分块并行和内存占用；研究蒸馏、流式生成、缓存复用和更高分辨率细节，避免 80 m 生成依赖不可承受的计算。
10. 系统收集失败模式：包括不可见区域幻觉、细结构断裂、跨块接缝、材质错位、俯视图与输入图像冲突、极端光照/反光、遮挡关系错误和重复纹理；建立 failure case 集合并与 Atlas、agentic 方法及 native 3D baselines 做公平比较。

Q7: 总结一下论文的主要内容

一、问题与动机。论文研究从单张图像生成持久 3D 世界。所谓持久，不是生成一张与输入相似的新视角，而是要求任意相机路径到达共视表面时，几何与材质保持一致；输入图像没有显示的背面、遮挡区域和远处结构必须被模型“承诺”为一个具体世界。论文指出单图条件可以对应多个 3D 世界，生成模型必须选择其中一个，并让不可见视角按该选择解析。围绕这一点，作者把现有方法分为三类：生成视角的 view-based 方法、用 LLM 和工具输出建模指令的 agentic 方法、以及直接生成 3D 场景的 native 3D generators。Atlas 属于第一类，能利用图像/视频数据但长序列 view consistency 困难；agentic 方法代码紧凑但受几何 primitive 限制，像树枝这类有机几何需要复杂过程；native 3D 方法避免视图融合但面临 3D 训练数据稀缺。
二、技术主线。Martel 的核心是把 Atlas 的自回归扩散框架从 posed images 扩展到 3D blocks。它保留 Atlas 的生成范式，但把输出从视角改为显式 3D 场景块，从而成为 native 3D world generator。为缓解数据稀缺，作者把 3D assets 与 posed RGB-D captures 统一到公共 volumetric representation；对 RGB-D 数据，离线融合相机位姿已知的 color 和 depth，构造 3D 训练目标，而不是像 Atlas 那样在推理时融合生成的视图。几何采用 truncated unsigned distance field；与提取零水平集不同，Martel 提取距表面一个体素的 level set，形成薄的双面 shell，减少孔洞和松散碎片，并让每个 block 只对分配到的体素做 mesh。生成采用由粗到细的层级：先大尺度布局，再细尺度细节；室外由 10 m detail blocks refine 80 m layout block，室内由 2.5 m detail blocks refine 10 m layout block。layout block tiling 允许继续拼接布局块以扩展范围。输出可以是 3D Gaussians，也可以是带 PBR 材质的 textured mesh；material model 从输入 perspective image 为几何贴图。模型还支持 top-down semantic map、height map、color map 和图像条件；训练时对部分样本丢弃图像可启用 image guidance。
三、实验主线。论文展示单张图像生成 10 m blocks 和 80 m worlds：输入视角用于检查与图像的 alignment，novel views 用于检查遮挡区域生成。Figure 6 的三个 10 m blocks 显示输入视角对齐、novel views 几何外观合理，并保留栏杆、楼梯、细树枝等细节。Figure 7 以 3D Gaussians 展示 80 m worlds：从输入相机看建筑和地面与图像一致，从上方和后方看场景远超图像范围，雪街扩展成带城堡主楼和城墙的小镇。Figure 8 展示带 PBR 材质的 textured meshes，指向重光照用途。Top-down 模型可从 semantic map 和 height map 单独生成几何，再由输入图像贴图；室内在 2.5 m blocks 上生成外观，家具和墙面装饰在输入相机下跟随图像，从上方可见整栋房屋。编辑示例包括把建筑移动约 3.5–10 m、增加树列、移除建筑打开通道、移除停放汽车并种树。摘要还明确给出 layout block tiling 的无限扩展、top-down maps 控制与 3D outpainting。
四、评价与边界。论文的主论证是：显式 3D 表示加分层 block 生成，可以在单图条件下同时实现输入视角对齐、遮挡区域补全、80 m 规模扩展、3DGS/mesh PBR 输出和地图控制；统一 3D assets 与 RGB-D 的 volumetric representation 是扩大训练数据的关键。需要保留的判断是：可见摘录主要是定性展示，缺少定量 benchmark、baseline、消融、训练/推理成本、用户研究和失败案例；persistence 是否在跨 block 接缝、长距离漫游、材质重光照和布局编辑下稳定，仍需读全文表格与补充材料确认。总体而言，这是一篇系统性强、方向明确的 native 3D world generation 工作，适合与 Atlas、agentic 3D construction 和既有 native 3D generators 对照阅读。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与 generation 方向直接重合：论文处理单图 3D 世界生成、显式持久场景、3D Gaussians、PBR mesh、分层 block 生成和 3D outpainting，属于世界模型/3D 生成前沿问题。

## 基本信息

- 作者：Martel Team, Zixuan Huang, Shreya Sharma, Mandy Xia, Paul Zhang, Jerry Chen, Nikunj Gupta, Eetu Martola, Chongjie Ye, Li Fei-Fei, Justin Johnson
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CV, cs.AI
- 日期：2026-12-21
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.35454v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了 PDF 语义检索命中的 Introduction、Results 与 References 片段，并在关键处区分了原文明确支持、合理推断与证据缺口。
