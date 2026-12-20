---
user_id: "cheng tan"
paper_id: 25041
arxiv_id: "2612.22951v1"
title: "Just-in-Time Worlds: An Agentic World Model That Grows Where You Go"
institution: "元数据未提供作者机构（institution 字段为 null）。据作者名单可作如下推断（需回原文核对，不作为事实）：Chunhua Shen 通常隶属浙江大学，Ying Shan 通常隶属腾讯 ARC Lab，因此本工作可能是浙江大学与腾讯 ARC Lab 的合作；其余作者的具体单位无法从现有证据确定。"
publish_date: "2026-12-14"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.22951v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.22951v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-19T23:04:54"
---
# Just-in-Time Worlds: An Agentic World Model That Grows Where You Go

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：world model · agentic generation · video generation · d box interface

## 一句话总结

JiT-World 提出一个「即时世界」框架：让 coding agents 只按需给出物体级空间意图（3D box 布局 + NPC 行为程序），由一个 world engine 执行并投影成 2D boxes，再由流式视频模型以 2D boxes + 按相机位姿检索的历史 clip 为条件生成画面，从而在用户走到哪就生成到哪的前提下，同时实现按需建世界、用户与 NPC 的持久交互以及视野之外的持续演化。

## 摘要

> and a streaming video model through 2D boxes. Agents
> build 3D box layouts and programs for non-player char-
> We aim for a world that is not authored in advance but acters (NPCs) on demand, and a world engine executes
> grows wherever the user goes. Such a just-in-time world them and projects the boxes into 2D under the user’s cam-
> must create new regions before the user arrives, respond era. The video model generates each clip from these 2D
> to interactions, and keep evolving outside the current view. boxes together with past clips retrieved by camera pose. Be-
> Video models generate realistic detail but keep no ex- cause 2D boxes can be tracked from in-the-wild videos, the
> plicit world state to preserve such changes, whereas cod- video model learns this interface without expensive pairedarXiv:2612.22951v1 ing agents can build and update explicit worlds but can- 3D annotations or scene reconstruction. Experiments show
> not practically model every surface and motion in real time. that JiT-World brings on-demand world construction, per-
> Combining the two requires an interface that agents can sistent user and NPC interaction, and out-of-sight dynam-
> construct fast enough to stay ahead of the user and video ics into one continuously explorable world, which neither
> models can learn from, yet existing proxies such as coarse video models nor coding agents achieve alone. By delegat-
> meshes are slow to build online and costly to pair with ing world construction and behavior to coding agents and
> real videos for training. Our key insight is that agents visual realization to video models, JiT-World can directly
> only need to specify object-level spatial intent, leaving de- benefit from future progress in both, with stronger agents
> tailed geometry, appearance, and motion to video priors. building richer and more interactive worlds and stronger
> Based on this insight, we propose Just-in-Time Worlds (JiT- video models rendering them more realistically. Homepage:
> World), an agentic world model that connects coding agents https://volcverse.github.io/JiT-World.

Q1: 这篇论文试图解决什么问题？

## 1. 论文试图解决的问题

论文瞄准的是「可探索世界生成」这个范式问题：如何得到一个**不是预先设计好、而是沿用户行进路线即时生长**的世界。作者把它拆成三条硬性需求，这三条正是现有路线各自失败的地方：

1. **到达前构建（before the user arrives）**：用户走向某方向之前，那个方向的内容就必须已经存在，而不是走到再补——这要求系统具备前瞻性的世界构建能力，是一个延迟预算问题（构建/生成时间 < 用户移动时间，属合理推断）。
2. **响应交互（respond to interactions）**：用户对世界的操作必须产生持久后果，即交互结果要写入某种状态。
3. **视野外演化（out-of-sight dynamics）**：离开当前视野的区域不能冻结，NPC/事件要继续推进，用户回头时世界已经变了。

## 2. 论文认定的核心矛盾：两种范式各有致命短板

| 范式 | 强项 | 论文指出的短板 |
|---|---|---|
| 视频生成模型 | 细节逼真、外观/运动先验强 | 「没有显式世界状态」→ 无法保存/传递变化；无法保证长时程是「同一个世界」；无法前瞻式地在未见区域按意图放置内容 |
| coding agents | 能构建并更新显式世界（结构化状态、可编程行为） | 「无法实时地建模每一个表面与运动」→ 视觉真实度与实时性都不够 |

因此论文要的不是「更强的视频模型」或「更强的 agent」，而是**二者之间的接口（interface）**。接口必须同时满足两个约束：(i) **构建速度约束**——agent 必须构造得足够快，以领先于用户；(ii) **可学习性约束**——视频模型必须能从这个接口上学到条件控制。作者明确指出，现有代理表示（如 coarse meshes）两条都不满足：在线构建太慢，且要与真实视频配对（paired 3D annotations / scene reconstruction）代价过高。

## 3. 关键洞察与其代价

关键洞察是「agents 只需指定 **object-level spatial intent**」，把细粒度几何、外观和运动交给 video priors。这实质上是一个**信息压缩假设**：世界状态可以被压缩为「哪些物体在什么 3D 空间位置（3D box layout）+ NPC 行为程序 + 相机位姿」，而像素级细节由生成模型补全。

配套的设计选择是**训练-推理表示解耦**（属基于摘要的合理推断）：agent 与 world engine 在 3D box 层工作，但视频模型在 2D box 层被条件化（3D box 由 world engine 按相机投影成 2D）；这样训练数据可以直接来自 in-the-wild 视频的 2D box 跟踪，回避 3D 标注。代价是：像素级的 3D 一致性不再被 world engine 保证，只能靠视频先验隐式维持（推测）。

## 4. 其中隐含的关键假设（均需回原文核对）

- **空间意图充分性**：物体级 3D box + 相机位姿足以决定画面语义与布局；这对细粒度形变、手-物接触、布料/流体、透明与反光、非刚体行为的适用边界是什么？
- **相机位姿可得**：用户相机轨迹需已知或可估计（投影与 clip 检索都依赖它）。
- **2D box 可稳定跟踪**：in-the-wild 视频中的跟踪噪声、遮挡、长尾类别是否足以支撑训练信号。
- **检索即可记忆**：以相机位姿检索历史 clip 能替代显式记忆（记忆粒度、检索冲突如何解决未在摘要中给出）。
- **NPC 行为可程序化**：行为由 agent 生成程序并被 world engine 执行——程序正确性、可见性裁剪、以及「用户破坏世界后 NPC 状态如何回滚」都需原文说明。

## 5. 评价口径上的缺口

摘要声称验证了三项能力（按需构建、持久交互、视野外动态），但**没有给出任何量化指标、数据集、baseline 名称或延迟数字**。这三项能力本身需要操作化定义：例如「按需构建」是测生成延迟 vs 用户位移速度，还是测新区域与意图的符合度？「持久交互」是测跨 clip 的状态保持率还是人类偏好？「视野外动态」与「检索历史 clip」之间存在天然张力（离开视野后的变化会与旧 clip 冲突），如何评测其一致性是一个尚未回答的方法论问题（推测）。

Q2: 有哪些相关研究？

## 0. 证据说明

本次可用的全文证据**仅限 Abstract**（sections 为空，未检索到 Related Work 正文）。因此以下研究脉络是**基于摘要关键词与领域常识的推测性定位**，用于在读原文时快速对照，不代表论文实际引用的工作。

## 1. 生成式可探索世界 / 视频世界模型（推测关联）

- 一类工作把世界模型等同于「可交互的长视频生成器」（用生成模型隐式表示世界），其共同短板正是论文点名的：无显式状态、长时程漂移、无法按意图在未见区域布置内容。
- 另一类强调流式/自回归式长视频生成（streaming / autoregressive video generation），与本论文的 streaming video model 直接相关：clip 逐段生成、依赖历史上下文。
- 与可控视频生成（camera-controlled video generation）的关系：论文的「按相机位姿检索历史 clip + 相机投影 2D boxes」本质上是把相机控制与记忆检索结合起来，这一点值得核对论文的 baseline 是否包含这类条件生成方法。

## 2. 条件控制接口的表示之争（本论文最直接的方法论谱系）

论文的核心贡献可读成「接口选择」的论证：为什么不选 mesh、点云、深度、轨迹、keypoint，而选 2D box？理由链条是「agent 构建快 + 视频模型能学 + 标注便宜（可从 in-the-wild 视频跟踪）」。据此推测相关工作涵盖：
- 几何条件控制视频生成（mesh / depth / point cloud / trajectory / 3D box 作为条件）；
- box 级视觉控制的跟踪与标注来源（开放词汇检测与分割跟踪、box track 作为廉价监督）；
- 显式 3D 场景图 / 布局（3D scene layout、scene graph）作为生成中间表示。

## 3. 显式世界构建与程序化行为（agent 一侧的相关研究）

- 游戏引擎式 world engine：执行状态、裁剪可见性、投影相机——论文的 world engine 可视为把「游戏引擎」的功能压缩到 box 与事件这一低维层（推测）。
- 程序化内容生成与 NPC 行为程序（脚本/状态机/代码生成）：论文把 NPC 交给 agent 写程序，意味着行为是**可解释、可执行、可修改**的，这与纯神经策略路线形成对照。
- LLM/coding agent 驱动的世界构建（agent 生成代码以构建与更新世界）：论文的「delegating world construction and behavior to coding agents」直接承接这一路线，并把它与生成式渲染结合。

## 4. 显式 3D 重建路线及其成本问题

论文把「paired 3D annotations 或 scene reconstruction」列为要规避的对象，因此相关工作必然涉及 3D 重建/重建驱动的场景生成（NeRF/3DGS 类）以及与之配对的数据标注流程。这里的论证是：这类路线成本高，且（推测）难以产生开放世界的新内容与动态行为。

## 5. 「世界模型」定义之争

论文的立场可概括为：**显式状态 + 生成式渲染 = 世界模型**；单靠视频模型不算（无状态），单靠 coding agent 不算（无实时感知）。这一立场在概念层与「world model 是否需要显式 state」「游戏模拟器 vs 生成模型」的既有讨论直接相关，值得回原文确认作者如何论证、以及如何划分与既有仿真器工作的边界。

Q3: 论文如何解决这个问题？

## 1. 整体架构：三件套 + 一个接口

```
[用户相机轨迹 / 交互事件]
 ↓
(1) Coding agents ── 按需写 3D box 布局 + NPC 行为程序（object-level spatial intent）
 ↓ 3D box layouts + programs
(2) World engine ── 执行世界状态；把 3D boxes 按用户相机投影为 2D boxes；按 camera pose 检索历史 clip
 ↓ 2D boxes（当前 clip）+ 检索到的 past clips
(3) Streaming video model ── 逐 clip 生成像素（细节几何/外观/运动交给 video priors）
```

三个部件各自承担不同职责：agents 负责「意图与行为」，world engine 负责「状态、执行、投影、记忆检索」，视频模型负责「视觉实现」。

## 2. 关键设计选择：为什么是 2D box

- **agent cepat 够快**：写 3D box 与短程序，比在线建 mesh、重建几何便宜得多，目标是「领先于用户」。
- **可学**：2D box 是视频模型容易条件化的稀疏信号；并且 2D box 可以**从 in-the-wild 视频中跟踪得到**，从而避开昂贵的配对 3D 标注或场景重建——这是论文最核心的数据获取论证。
- **桥接 3D↔2D**：3D 只存在于 agent/engine 一侧（保证意图在空间上自洽），2D 存在于 video model 一侧（保证训练数据可得）。world engine 的投影步骤是这个桥。

## 3. 三个能力分别由机制中的哪一部分支撑（基于摘要的合理推断）

| 能力 | 机制来源 | 说明 |
|---|---|---|
| 按需世界构建 | agent 按需写 3D box 布局 + world engine 投影 | 世界是「按需生成」的，而非预 authored；真正实现「用户走向哪、世界先长到哪」（延迟预算是否达标需回原文） |
| 持久的用户与 NPC 交互 | world engine 的显式状态执行 + NPC 程序 | 交互结果写入显式状态，由 engine 在后续 clip 里重新投影，故可跨 clip 留存 |
| 视野外动态 | world engine 持续执行（不看也在跑）+ agents 按需补写 | 视频模型只在视野内渲染；视野外由 engine 推进，回到视野时再投影/生成 |
| 长时程一致性与记忆 | 按 camera pose 检索 past clips | 用检索而非「无限上下文」来维持视觉一致性 |

## 4. 训练路径（摘要给出的部分）

视频模型学习「2D boxes + 检索 clip → 下一 clip」的条件生成；训练信号来自 in-the-wild 视频的 box 跟踪，**不需要** 3D 配对标注与重建。这使数据规模可以随视频数据扩张（推测作者会以此论证 scaling 优势）。

## 5. 证据缺口清单（必须回原文 Method 核对）

1. Coding agent 的具体形态：是单次 LLM 调用、还是「生成代码-执行-失败重试」的循环？如何验证生成的 3D box 布局与程序合理性？
2. NPC 程序的表示（脚本、状态机、DSL 还是通用代码）与执行语义；agent 生成程序出错的失败模式与恢复机制。
3. World engine 的具体实现：状态存储结构、时间步推进方式、遮挡/可见性处理、3D box 如何定义（轴对齐 vs 有朝向）、如何把多 box 场景投影为不冲突的 2D box。
4. 视频模型 backbone：是否为 diffusion、是否自回归、clip 长度、条件注入方式、是否联合条件于当前 2D boxes 与检索 clip。
5. 检索机制细节：相机位姿相似度定义、检索数量、冲突与遮挡处理、检索到的旧 clip 与新状态不一致时如何仲裁（这是「视野外动态」的核心难点）。
6. 相机位姿来源：真实用户输入、SLAM、还是估计位姿。
7. 延迟与吞吐：agent 构建、engine 投影、视频生成各阶段耗时，以及是否满足「领先用户」这一自设条件。
8. 训练数据：2D box 跟踪所用的 detector/tracker、过滤策略、数据规模。

Q4: 论文做了哪些实验？

## 0. 证据说明

摘要只给出了一句结论式描述：「Experiments show that JiT-World brings on-demand world construction, persistent user and NPC interaction, and out-of-sight dynamics into one continuously explorable world, which neither video models nor coding agents achieve alone.」——**没有给出数据集、指标、数值、baseline 名称、消融设置**。sections.results 为空。以下为基于该句的合理推断，并附上读原文时必须核对的实验清单。

## 1. 从摘要声明可推断的实验维度

| 实验维度 | 推测的验证形式 | 对应声明 |
|---|---|---|
| 按需世界构建（on-demand construction） | 演示用户沿轨迹移动、进入此前未生成区域；可能统计构建延迟或新区域与意图符合度 | on-demand world construction |
| 持久交互（persistent interaction） | 用户与 NPC 交互后再查看，状态/后果是否仍存在；跨 clip 状态保持测试 | persistent user and NPC interaction |
| 视野外动态（out-of-sight dynamics） | 移开视角一段时间后回看，视野外区域是否已演化；NPC 是否在无人观察时继续行为 | out-of-sight dynamics |
| 连续可探索性（continuously explorable） | 长时程行走的连贯性、漂移、回访一致性 | one continuously explorable world |
| 范式对照（标题级声明） | 「neither video models nor coding agents achieve alone」暗示至少有两个范式级对照：「纯视频模型」与「纯 coding agent」 | 对比性结论 |

## 2. 推测的对比与消融（需核对）

- **范式级对照**：去掉 agent（世界只由视频模型续写）、去掉视频模型（只有 agent/engine 输出低多边形或纯 box 可视化）、去掉 world engine 的投影/检索。
- **接口消融**：2D box 条件 vs 无条件 vs 更强条件（如深度/点云/mesh）；这将是论文最核心的消融，因为它直接检验「object-level spatial intent 足够」这一洞察。
- **检索消融**：有无 camera-pose 检索、检索数量、仅用最近 clip 的对比。
- **NPC 程序消融**：程序化 NPC vs 视频模型自己编造 NPC 行为。

## 3. 实验设计上必须核对的关键项（当前完全缺失）

1. 是否**量化**（数值表、人类评测、FVD/VBench 类视觉指标、状态一致性指标），还是以案例演示为主。
2. 「持久的用户与 NPC 交互」如何量化：是状态回归成功率、问答式检查，还是人类偏好判断。
3. 「视野外动态」如何量化：回访一致性、事件顺序正确性、与旧 clip 的冲突率。
4. 长时程实验的长度：行走时长、生成 clip 数、世界覆盖范围。
5. 延迟指标：agent 构建时间、视频生成时间、是否满足「到达前生成」这一自设约束——这是论文成立与否的关键实验，摘要未提及。
6. 硬件与推理成本（GPU 数量、每 clip 秒数）。
7. Baseline 是否被公平地赋予同等工具与预算（例如给视频模型同样多的 agent 辅助），否则「neither ... alone」的结论强度有限（属于合理推断的方法论质疑）。
8. 失败案例与边界：跟踪失败、程序错误、检索冲突、超长时程漂移。

## 4. 一句话结论

现有证据只足以确认「作者声明做了实验来验证三项能力并做了范式级对照」，**不足以确认任何具体数值或评测协议**；在精读实验前，需先补齐上述清单中的第 1–7 项。

Q5: 发现了什么实验现象？

## 0. 证据强度提示

可用证据仅为摘要一句话，因此**没有任何可引用的具体现象、数值、趋势或消融曲线**。以下将「摘要可直接读出」与「合理推断/推测」严格分离，并列出应重点寻找的现象类型。

## 1. 摘要可直接读出的现象级主张

- 单独的视频模型**无法**完成三项能力（按需构建、持久交互、视野外动态）——隐含的现象描述是：纯视频模型会丢失状态、无法按意图在未到达区域新建内容、视野外不演化。
- 单独的 coding agents **无法**完成——隐含的现象描述是：只有显式世界但没有实时且逼真的表面与运动建模。
- 二者结合后，三项能力可同时出现在**同一个连续世界**里（而非三个独立 demo）。

## 2. 可合理推断的、值得在原文验证的现象

- **瓶颈在接口而非模型规模**：如果 box 消融显示「换成更强条件（深度/点云）几乎无提升」，说明 object-level intent 足够，论文核心洞察成立；反之则暴露洞察的边界。
- **视野外动态与检索记忆之间的张力**：用户离开区域期间世界发生变化，回看时等价于「检索到的旧 clip 与新状态冲突」。若论文展示的是回看后世界正确演变，则说明 engine 重投影能在相当程度上覆盖旧 clip 的影响；若出现闪烁/身份跳变，即为该机制的失败模式（推测）。
- **NPC 程序化的收益与代价**：程序化 NPC 可能带来行为可解释性和精准的跨 clip 状态一致性，但可能在视觉自然度上弱于模型即兴生成的行为（推测）。
- **延迟现象**：agent 的按需构建是否真的「跑得比用户快到」；峰值延迟是否出现于新区域首次进入视野。
- **长时程漂移**：随行走距离增长的视觉退化、颜色/光照漂移，是这类检索条件生成方法的典型失败模式（推测，需原文证实）。

## 3. 必须回原文查找的负面/张力证据

- 任何报告失败案例的图（错误 box 投影、跟踪丢失、NPC 卡死、程序异常、检索到错误历史 clip）。
- 消融表的单调性：2D box 条件强度 vs 视觉质量 vs 状态一致性的指标间张力（很可能是「状态一致性提升、视觉多样性下降」这一类此消彼长）。
- 「到达前生成」的延迟与质量的权衡（提前生成会更模糊/更不确定）。
- 是否有负结果被报告（例如把 3D box 直接作为条件反而更差，或检索 clip 数量增加后收益饱和/变差）。

## 4. 诚实结论

目前**无法给出任何实验现象的具体陈述**。本字段的价值在于给出一个「读到实验章节时该验证什么」的检查表；所有标为推测的项目都必须以原文为准。

Q6: 有什么可以进一步探索的点？

## 1. 接口层：2D box 之后是什么

- **接口升级的受控研究**：box 之外加入朝向/速度/关键点/稀疏深度、遮挡先后关系（depth ordering）、材质标签等，检验「多给信息是否真的增益」以及增益是否值得 agent 的构建成本。特别是：把 3D box 直接作为视频模型条件（而非投影成 2D）能否提升 3D 一致性，代价是数据可得性下降——这是一个明确的 trade-off 实验（合理推断）。
- **box 之外的对象类型**：可变形物、布料/流体、透明与反光表面、手-物接触等无法被 box 很好表示的类别，是「object-level spatial intent」洞察的边界条件，值得做成系统性的负结果分析。
- **接口的可验证性**：让 agent 生成的 box 布局与程序带有可检查的约束（物理可行性、碰撞、可达性），在生成前做自动校验（推测性建议）。

## 2. Agent 一侧：更强的构建者

- 从「写 box 与 NPC 程序」升级到「写可测试的世界规则」：物理规则、社会/剧情规则、任务系统、与玩家的对话与记忆（合理推断）。
- **前瞻式构建（prefetch）**：预测用户轨迹以提前生成，值得研究延迟预算下的最优提前量；这本身是一个可以用排队论/预测控制的框架来形式化的问题（推测）。
- **多 agent 分工**：架构/布局 agent、NPC 行为 agent、校验 agent、记忆一致性 agent。
- **世界一致性维护**：用户破坏世界后的状态回滚、版本化世界状态、跨会话持久化。
- **Agent 即插即用**：论文声称「更强的 agent 带来更丰富的世界」，可设计的实验是：固定视频模型、替换 agent 强度，验证性能单调性。

## 3. 视频模型一侧：更强的渲染者

- 更强视频先验带来的细节/物理提升（固定 agent，替换视频模型，验证另一端单调性）。
- **长时程记忆机制**：camera-pose 检索之外的结构化记忆（物体级记忆、特征缓存、3D 缓存），以及检索冲突的仲裁策略。
- **流式系统的工程指标**：首帧延迟、clip 边界处的时间一致性、可变帧率与算力自适应。
- **几何一致性**：与 3DGS/NeRF 类显式表示做混合（关键物体用显式重建、背景用生成），这是「接口 + 混合表示」的自然延伸（推测）。

## 4. 评测与基准

- 目前缺少针对「按需构建 / 持久交互 / 视野外动态」的标准化指标。可探索：状态回归一致性指标、事件因果一致性指标、回访一致率、延迟-质量曲线、人类评测协议（盲测、长时程任务）、以及对抗式评测（故意走向未生成区域、故意离开再回来）。
- 需要设计「不可作弊」的基准：确保 box 跟踪信号在测试时也以同样方式给出，避免评测泄漏（合理推断）。

## 5. 跨领域与相邻问题

- **具身智能 / 机器人**：把 JiT-World 式「显式状态 + 生成渲染」用作闭环仿真器与数据源（world model as simulator），这是与 ai-for-science/具身方向最直接的接口（推测）。
- **AI-for-science**：如果世界引擎替换为科学仿真器（物理/化学/生物动力学），box 接口替换为结构化状态变量，则可探索「agent 写程序 + 生成/仿真后端」的通用范式是否能迁移到科学仿真与假设检验；但需注意生成模型对科学保真度的风险（推测）。
- **游戏/VR/教育**：按需世界直接对应开放的探索式内容生产；难点是可控性、安全性与内容审核。
- **多用户共享世界**：多相机、多个用户的并发交互与状态合并。
- **语言驱动的世界编辑**：导演式镜头、剧情事件、脚本化演出。

## 6. 理论性问题

- 「object-level spatial intent」的信息论边界：给定 box 级意图后，视频先验能恢复多少自由度，哪些自由度不可恢复（需显式给定）。
- 显式世界状态与生成先验之间的不一致如何度量，以及是否存在可证明的稳定性条件（推测，属开放问题）。

Q7: 总结一下论文的主要内容

【证据说明】本次可用证据仅为 arXiv 摘要，且原文双栏排版导致摘要文本严重交错断行；sections（introduction/method/results/discussion/conclusion）均为空。以下总结以复原后的摘要为唯一事实基础，凡超出摘要的内容均显式标为「合理推断」或「推测」。

## 一、论证主线

论文的出发点是提出一种新的世界形态：**不是一个预先 authored 的世界，而是一个「用户走到哪就长到哪」的世界（grows wherever the user goes）**。作者指出这种 just-in-time world 必须同时满足三个要求：在用户到达前创建新区域；响应交互；在当前视野之外继续演化。

随后作者用两分法指出既有范式的结构性缺陷：**视频模型**生成细节逼真，但**不保留显式世界状态**，因此无法保存和传递世界中的变化；**coding agents** 可以构建并更新显式世界，但**无法实时建模每一个表面与运动**。因此问题不是「把某一端做强」，而是「设计一个两端都能工作的接口」。

接口必须同时满足两个被作者明确写出的约束：**agent 构建接口的速度要快到足以领先于用户**；**视频模型要能从该接口学得动**。作者指出 proxy 表示（如 coarse meshes）两条都不满足：在线构建慢，且与真实视频配对昂贵（需要 paired 3D annotations 或 scene reconstruction）。

由此得到论文的**关键洞察**：agents 只需要指定 **object-level spatial intent（物体级空间意图）**，把细粒度几何、外观与运动留给 video priors。这是一个明显的信息压缩策略：显式状态只保留「哪个物体在哪个 3D 位置、行为规则是什么、相机在哪」，其余交给生成模型。

## 二、技术主线

基于上述洞察，作者提出 **Just-in-Time Worlds（JiT-World）**，一个 agentic world model，其核心是**用 2D boxes 作为 coding agents 与 streaming video model 之间的接口**：

1. **Coding agents 一侧**：按需构建 **3D box 布局**，并为 **NPC（non-player characters）编写程序（programs）**。即世界的内容与行为都是「按需写出来」的，而非离线资产库。
2. **World engine 一侧**：执行 agents 产出（状态推进、NPC 程序执行），并在用户相机视角下**把 3D boxes 投影成 2D**。
3. **Streaming video model 一侧**：每个 clip 的生成条件是「当前 2D boxes + 按**相机位姿（camera pose）**检索到的历史 clips」。

这一设计有一个值得强调的结构性优点：**训练与推理的表示被解耦但相互桥接**。3D 存在于 agent/engine 一侧（保证空间自洽），2D 存在于视频模型一侧；而因为 2D boxes **可以从 in-the-wild 视频中跟踪得到**，视频模型可以**在没有昂贵配对 3D 标注或场景重建的情况下**学会这个接口。这既是数据可得性论证，也是可扩展性论证。

## 三、实验主线（摘要级）

作者声明实验表明 JiT-World 把三项能力放进**同一个连续可探索的世界**：按需世界构建（on-demand world construction）、持久的用户与 NPC 交互（persistent user and NPC interaction）、视野外动态（out-of-sight dynamics）。并给出一个范式级对照结论：**单独的视频模型与单独的 coding agents 都做不到这些**。摘要中**没有**给出数据集、指标、数值、baseline 或消融设置——这是当前最大的证据缺口。

## 四、可扩展性论证

论文最后给出一个「组件化收益」的论证：把世界构建与行为委托给 coding agents、把视觉实现委托给视频模型之后，JiT-World 可以直接受益于两端的未来进展——**更强的 agent → 更丰富、更可交互的世界；更强的视频模型 → 更真实的渲染**。这一论证隐含了两个可被实验检验的单调性主张（固定一端替换另一端），是后续最自然的验证实验（合理推断）。

## 五、隐含假设与质疑点（精读时应核对）

- **空间意图充分性**：3D box 级意图是否足以覆盖细粒度形变、接触、透明/反光、非刚体？这是核心洞察的边界条件。
- **训练-推理接口一致性**：训练时用 2D box 跟踪（in-the-wild，带跟踪噪声），推理时用 world engine 投影（几何干净）——两者分布是否一致，是这条路线能否成立的关键（推测为论文可能展开讨论的要点）。
- **相机位姿依赖**：投影与检索都依赖位姿可得性。
- **检索即记忆**：用相机位姿检索历史 clip 作为记忆，如何仲裁「视野外已演化」与「旧 clip」的冲突。
- **延迟约束未量化**：「领先于用户」是论文自设的硬约束，但摘要未给任何延迟数字。
- **对照公平性**：「neither video models nor coding agents achieve alone」需要一个公平的范式级对照设计，否则结论强度受限（合理推断的方法论质疑）。
- **评价口径缺失**：三项能力缺少标准化指标，容易被演示案例主导。

## 六、整体判断

JiT-World 的贡献更接近**范式/接口层面的系统设计**（把显式状态交给 agent、把视觉实现交给生成模型、用 2D box 作为低成本可学习的桥），而非某个单点模型创新；其说服力高度依赖于（a）box 接口的消融证据，（b）延迟是否满足自设的 just-in-time 条件，（c）视野外动态与检索记忆冲突的实证处理。这三项在本报告的现有证据中全部缺失，须回原文 Method 与 Experiments 核对。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与你画像中的 agent 方向（权重 0.10）直接重合：论文把「coding agents」当作世界构建器与行为作者（写 3D box 布局 + NPC 程序），是 agent-as-builder 的典型系统形态，值得看它如何划分 agent 与执行引擎的职责边界。

## 基本信息

- 作者：Canyu Zhao, Xunzhi Xiang, Zhu Yu, Wenbo Hu, Kunhao Liu, Hao Chen, Mingyu Liu, Weijie Wang, Hua Geng, Duochao Shi, Liyang Li, Ying Shan, Chunhua Shen
- 机构：元数据未提供作者机构（institution 字段为 null）。据作者名单可作如下推断（需回原文核对，不作为事实）：Chunhua Shen 通常隶属浙江大学，Ying Shan 通常隶属腾讯 ARC Lab，因此本工作可能是浙江大学与腾讯 ARC Lab 的合作；其余作者的具体单位无法从现有证据确定。
- 来源：arxiv
- 主题/分类：cs.CV, cs.AI
- 日期：2026-12-14
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.22951v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了 PDF 语义检索证据，但命中的 3 个片段全部来自 Abstract（且原文双栏交错导致严重断行噪声），sections 为空，所有 Method/Experiments 细节均标注为「合理推断」或「推测」并列出回原文核对清单。
