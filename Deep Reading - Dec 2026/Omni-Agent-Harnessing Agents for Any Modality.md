---
user_id: "cheng tan"
paper_id: 25598
arxiv_id: "2612.35524v1"
title: "Omni-Agent: Harnessing Agents for Any Modality"
publish_date: "2026-12-21"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.35524v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.35524v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-26T14:39:35"
---
# Omni-Agent: Harnessing Agents for Any Modality

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：omni-modal agent · tool-use agent · data forms · multimodal perception

## 一句话总结

Omni-Agent 是一个无需训练底模的开源智能体外壳：它用绑定到 11 种封闭数据形态的 Sense 感知层，在字节层面验证并读取开放集合模态，再用独立轨迹与分歧复测的 Mind 层交叉检查，从而让任意 LLM 处理真实数字文件/流；在 126 模态 atlas 和 OmniSense-Bench 的 10 个骨干模型上，它在 21 个 hard 任务上比 tools-only agent 感知高 10.1 分、总体答案准确率高 8.8 分，GPT-6.2-sol 达到 98.1% 感知准确率并在 hard 任务上超过 Claude Code + Claude Opus 5 12.5 分。

## 摘要

> 论文针对一个被现有两条路线共同忽略的缺口：现实文件和仪器产生的模态远不止文本、图像、音频和视频，还包括医学体数据、生理信号、地震信号、雷达、3D 扫描及其组合；作者整理的 126 模态 atlas 中，原生全模态模型只能摄入 15 种多媒体模态，而 coding agent 虽能打开几乎任何文件，却常在内容感知上误读。Omni-Agent 被定义为一个开源 agent harness，目标是在不训练底模的前提下让任意 LLM 感知、理解并推理任意数字模态。其核心立论是：模态构成开放集合，而承载模态的数据形态（data forms）构成封闭集合。Sense 层把感知算子绑定到 11 种数据形态，在字节层面验证文件如何被解码，并从粗到细读取内容；同时为文件附上声明字段卡，字段示例包括流、采样率、数组形状、单位、体素间距和朝向，对未声明字段则进行估计并在字节上检验。Mind 层沿独立轨迹求解同一问题，在轨迹或答案不一致时重新测量文件，并以 replica 与 judge 机制处理争议，甚至在主答案弃权而副本给出结论时触发争议。作者在 10 个 backbone 上把 perception 与 answer 分开评分，覆盖 3 个 GPT 模型和 7 个 9B–552B 的开源权重模型；在 21 个 hard 任务上，相较 tools-only agent，Omni-Agent 的感知提高 10.1 分，总体答案准确率平均提高 8.8 分，且每个 backbone 都有增益；GPT-6.2-sol 达到 98.1% 感知准确率，并在 hard 任务上比 Claude Code + Claude Opus 5 高 12.5 分。项目页和代码链接在论文中给出。

Q1: 这篇论文试图解决什么问题？

1. 论文真正要解决的是“任意模态的文件级感知与推理”问题，而不是简单扩大模型 API 的输入类型。输入被限定为数字文件或数据流，例如实验室流程手机视频、立体声野外录音、DICOM 序列、整夜 EDF 脑电、LiDAR 扫描和 miniSEED 地震波形；论文还明确把气味本身排除在范围外，但电子鼻产生的读数在范围内，情绪和注意力被视为由其他信号推断的状态，相关问卷、对话和行为日志若以数字文件出现则可能纳入。这个边界设计使问题落在可计算的文件与流上，而不是无限扩张的物理世界信号。
2. 现有两条路线都不能可靠完成该任务。第一条是原生 omni-modal foundation model：它把图像、音频、视频等扩展到模型输入空间，但模型只接收 API 接受的模态；在作者整理的 126 种模态 atlas 中只有 15 种多媒体模态能被这类模型摄入，摘要还报告 GPT-5.5 只能打开 38% 测试任务的输入，感知准确率只有 33%。第二条是 coding agent：Claude Code、Codex、OpenHands 一类系统用程序打开文件、运行分析并检查结果，但“打开文件”和“感知内容”是两种能力；典型失败案例是两分钟农场录音中，tools-only agent 能从文件头报告声道数，却从能量包络推断动物，把羊误判为牛，并进一步得出错误时间区间。
3. 作者把困难归因于三个相互叠加的层面。其一是格式长尾：读取二进制布局、时间基准和单位需要格式专属知识，错误猜测仍可能产生看似合理的数值；其二是内容感知：文件虽然能被代码打开，但真正的语义内容可能需要看到或听到，不能只靠通用统计量；其三是组合与开放集合：模态数量持续增长，不能把每一种模态都做成模型输入头或训练目标。检索片段在“Second, content perception, such as…”处截断，第三个性质未在可见文本中完整展开，但结合摘要中“模态开放、数据形态封闭”的观察，合理推断其核心是把问题从无限模态转移到有限数据形态。
4. 因此，论文要回答的关键研究问题是：能否不改模型、不训练模型，仅通过一个开放的 agent harness，把格式验证、感知算子、工具调用和跨轨迹复核组织起来，使任意 LLM 在任意数字文件上获得可靠证据？这同时带来评价问题：仅用 end-to-end answer accuracy 会混淆“能否打开文件”“能否正确感知内容”和“能否基于感知作答”，所以论文必须把 support、perception 和 answer 分开报告，并在 hard 任务上检验。

Q2: 有哪些相关研究？

论文没有在可见片段中给出独立的 Related Work 章节，但 Introduction 明确把相关工作归为两条主线。
1. Omni-modal foundation models：这一路线通过扩展模型本身输入空间来处理图像、音频、视频等多模态内容，优势是端到端、模态对齐由预训练完成；局限是输入空间受 API 和训练模态约束。作者特别指出，在 126 模态 atlas 中只有 15 种多媒体模态能被原生 omni-modal 模型摄入，因此该路线无法覆盖医学体数据、生理信号、地震、雷达、3D 扫描、LiDAR 等长尾科学/工业数据。
2. LLM agents 与 coding agents：这一路线保持 LLM 不变，给它工具和代码执行环境；Claude Code、Codex、OpenHands 是论文点名的代表。它们几乎可以打开任何文件，并可以运行分析脚本、检查输出，在格式开放性上明显强于原生模型；但论文强调“open a file”与“perceive its content”不同，通用代码擅长读头信息、统计量和表格，却可能把能量包络误当动物声学证据，产生 plausible but wrong 的结论。
3. 两条路线的交叉空白：原生模型缺格式与工具开放性，coding agent 缺格式专属感知和可验证的内容读取。Omni-Agent 因而定位为第三条路线：不训练底模、不替换现有 agent，而是在 harness 中增加 Sense 与 Mind 两层，把数据形态知识、字节级验证、感知算子和交叉复核注入任意 LLM 的工作流。
4. 与一般 tool-use agent 的关系：Omni-Agent 的 tools-only 版本本身就是 Omni-Agent 的基础预设，使用五个通用工具、Python 科学库与 ffmpeg，因此论文的比较不是“agent vs 非 agent”的粗糙对比，而是“通用工具 agent”与“增加格式感知和复核的 agent”的消融式比较。外部参照 Claude Code + Claude Opus 5 则用于检验该系统在相近任务目录上的相对位置。
5. 相关工作片段没有列出数据格式解析库、科学数据互操作标准或其他 omni-modal agent 的完整谱系，因此不能据此判断作者是否遗漏了某类文件解析系统；可见文本只支持上述两条主线和工具智能体的对比框架。

Q3: 论文如何解决这个问题？

1. 总体原则：不训练模型，不改 LLM 的 API，把“感知任意模态”实现为一个外部 agent harness。作者的关键观察是模态开放而数据形态封闭，因此不必为 126 种模态各训练一个编码器，而应为少数可复用的数据形态提供感知算子。
2. Sense 层：把 perception operators 附加到 11 种数据形态上。对于每个文件，Sense 从字节出发验证文件究竟如何被解码，而不是仅依赖扩展名或文件头；随后从粗到细读取内容，先确认容器、流、数组形状、采样率、单位、体素间距、朝向等结构信息，再进入具体内容。检索片段显示 Sense 会给文件附上一张 card，记录该文件声明的字段 θ，例如 streams、sampling rates、array shapes、units、voxel spacing 和 orientation；当 θ 未被声明时，Sense 会估计这些字段并在字节上测试估计是否成立。θ 的正式定义在片段中未出现，但从字段列举看，合理推断它指数据形态/物理语义参数集合。实验设置还说明 Sense 由四个组件构成，但片段未给出四个组件的名称，不能补写。
3. Mind 层：对每个问题沿独立轨迹求解，而不是只让主 agent 走一条链。抽象说明指出，当这些轨迹或答案不一致时，系统会重新测量文件；检索片段进一步显示了 replica 与 judge 机制：主答案若弃权（∅），只要某个 replica 达到结论，也会被视为争议；对于非空争议集合 D，judge 在全新上下文中启动。片段还显示 judge 会比较版本、时间（在要求的精度内）、计数、标签和顺序是否一致。D 的严格定义以及 judge 的完整评分规则在可见文本中缺失，但可以确认 Mind 不是简单的多数投票，而是把“重新测量文件”和“上下文隔离的仲裁”结合起来。
4. 工具与范围：tools-only 基线是 Omni-Agent 的基础预设，带五个通用工具，并配有常见科学 Python 库和 ffmpeg；Sense 增加四个组件；Sense+Mind 再加入跨轨迹复核。所有 agent 共享同一系统提示。系统范围仍是数字文件或流，气味本身不在范围，电子鼻读数在范围；流式输入被列为未来工作，说明当前实现更偏向文件级批处理。
5. 设计含义：Sense 负责生产“通用代码无法直接产生的证据”，Mind 负责在证据冲突时再次测量，而不是让 LLM 纯靠语言推理裁决。该方案的代价是更多模型步骤、更多 token 和更复杂的 judge 流程；实验协议把主 agent 限制为 40 个模型步骤，并明确 token 统计包含 replica 与 judge。

Q4: 论文做了哪些实验？

1. 数据与任务：使用作者整理的 126 模态 atlas，以及 OmniSense-Bench 测试集 150 个任务；摘要与结果片段重点报告 21 个 hard 任务。任务输入是真实数字文件/流，评分同时看 support、perception 和 answer，其中 answer 在 M1–M3 等 scored items 上按任务求平均。测试集按模态分组，片段中可见 Industrial, lab & network（31 个任务）和 Image & document（9 个任务）等组，其他组名在截断表格中未完整出现。
2. 四个系统：Native LLM 只接收 API 允许的输入——文本文件以内联方式最多 300k 字符/文件，图像作为 image input，其他文件只给文件名和大小；Tools-only agent 是 Omni-Agent 的基础预设，含五个通用工具、常见科学 Python 库与 ffmpeg；Omni-Agent（Sense）增加四个 Sense 组件；Omni-Agent（Sense+Mind）再加入跨轨迹复核。四者共享同一系统提示。外部参照是 Claude Code + Claude Opus 5，在同一任务目录上运行，每任务限时 25 分钟。
3. Backbone：闭源侧为 GPT-5.4-mini、GPT-5.5 和 GPT-6.2-sol，经 Azure OpenAI 调用，采用 medium reasoning effort；开源侧为 DeepSeek-V4.1-Flash（552B）、Qwen3.5-122B-A10B（122B）、Qwen3.5-9B（9B）、Qwen4-35B-A3B（35B）、GLM-4.6V（106B）、GLM-4.6V-Flash（9B）和 Gemma-4-31B（31B），用 vLLM 从官方 checkpoint 服务。开源栈中 listen 使用 Qwen3-Omni-30B-A3B，transcribe 使用 Whisper large-v3，作者称整套栈可保持开放。
4. 协议与成本：主 agent 最多 40 个模型步骤；token 指标是每任务输入 token 的中位数，且包含 replica 与 judge；结果按任务求均值。Table 4 是闭源 backbone 在 150 任务测试集上的主结果，表头定义 support 为系统能打开输入的任务比例，perception 与 answer 按任务在 scored items 上平均。
5. 分模态分析：结果片段按模态组报告感知表现，并另外讨论“Where perception fails”；可见的表格残片包含多组数值，以及 Industrial, lab & network（31）与 Image & document（9）的组规模。由于表头在检索片段中缺失，不能把残片中的每一列安全映射到具体系统或 backbone。
6. 外部比较和消融：论文比较 native、tools-only、Sense、Sense+Mind 四种系统，并报告 Sense 与 Mind 两个层都贡献；外部参照 Claude Code + Claude Opus 5 用于 hard 任务比较。检索片段没有呈现完整置信区间、随机种子或显著性检验细节，相关数值应按主结果口径理解。

Q5: 发现了什么实验现象？

1. “能打开”与“能感知”明显脱钩：GPT-5.5 的 native 系统只能打开 38% 测试任务输入，感知准确率为 33%；tools-only agent 虽然几乎都能打开文件，但农场录音案例显示它会从能量包络错误推断动物种类，进而在时间区间上继续出错。这说明 support 提高不会自动带来 perception，必须单独评分。
2. Harness 增益跨 backbone 稳定：相较 tools-only agent，Omni-Agent 在 21 个 hard 任务上把 perception 提高 10.1 分，把总体 answer accuracy 平均提高 8.8 分，并且在每个 backbone 上都有增益；GPT-6.2-sol 达到 98.1% 感知准确率，并在 hard 任务上比 Claude Code + Claude Opus 5 高 12.5 分。摘要没有明确 98.1% 对应全体还是 hard 切分，且 12.5 分对应 perception 还是 answer 在可见文本中也未完全指明，需回原文表 4 核对。
3. 模型规模排序会被 harness 改变：结果片段称 DeepSeek-V4.1-Flash 以 82.3% 对 76.4% 的 perception、78.1% 对 66.7% 的 answer 超过 tools-only GPT-5.5；该片段未完整展示 DeepSeek 侧是否启用了 Sense/Mind，但对照头明确是 tools-only agent，合理推断这是 agent harness 下的比较。另一方面，Qwen4-35B-A3B 每 token 只激活 3B 参数，却被报告把 hard-tier perception 差距缩小 63%（原文为 to the same agent，具体参照对象需回表确认），提示 harness 可能部分弥补参数规模差距。
4. 两层都有贡献，但成本不同：十个 backbone 平均，Sense 单独增加 4.9 分（片段未完整显示指标口径）；作者称 Sense 与 Mind 都贡献。表残片中同时出现 48k 与 147k 的 token 数，以及 Omni-Agent（Sense+Mind）一行，合理推断 Mind 的复核会显著增加 token；由于表头缺失，不能把 48k/147k 的对应关系当成已确认事实。
5. 模态异质性很强：可由代码直接读取内容的组，如 geospatial rasters、weather and ocean data、industrial and laboratory signals，在 GPT-5.5 及以上的 agent 上达到 99–100%；GPT-6.2-sol 在通用工具条件下每个组至少读到 90%。相对地，作者称 Omni-Agent 的增益主要在内容必须被看到或听到的任务上。这揭示了一个重要现象：结构化数值读取已趋饱和，真正的瓶颈转向视觉/听觉内容感知和格式语义。
6. 分模态组的样本量不均：片段显示 Industrial, lab & network 有 31 个任务，而 Image & document 只有 9 个任务；小组均值更容易波动，不能只看组内高准确率而忽略样本量。表格残片还出现多列数值，但因表头缺失，不宜据此推断具体组间显著性。
7. 失败模式仍然存在：作者在方法动机中强调格式长尾、二进制布局、时间基准和单位知识，错误猜测会产生看似合理的数值；农场录音案例是典型失败链。Sense 通过字节验证和 card 减少这类错误，但论文没有声称完全消除长尾格式误读。
8. 评价设计本身揭示了一个张力：perception 与 answer 分开后，可以看到系统即使打开文件也未必读对内容；而 answer 只按 M1–M3 的 scored items 评分，可能掩盖感知错误在多步推理中的传播。该点属于基于评价设计的合理分析，不是论文明确结论。

Q6: 有什么可以进一步探索的点？

1. 作者明确提出的方向：把 Mind 的跨轨迹复核蒸馏为更少 token 的流程；把 Sense 扩展到 streaming inputs。前者直接回应复核成本，后者说明当前 Sense 更偏文件级处理，尚未覆盖连续传感器流。
2. 数据形态覆盖与开放集鲁棒性：当前 Sense 绑定到 11 种数据形态，而模态是开放集合。可进一步研究自动发现新数据形态、自动生成/组合 perception operators、检测未知格式，以及当文件头声明与字节内容冲突时如何报警，而不是只依赖人工维护的算子库。
3. 自适应 Mind：可研究只在低置信度或高分歧时启动 replica，按任务难度和模态选择 judge，缓存已验证的格式卡，减少 40 步限制下的 token 与延迟；同时评估“更多 replica 是否总带来更好答案”的 scaling 曲线。
4. 基准扩展：当前 OmniSense-Bench 可见 150 个任务、21 个 hard 任务，模态组样本量不均（如 31 对 9）。可扩展到更多任务、更多长尾格式、多文件与跨模态组合、时间序列与空间数据联合任务，并报告置信区间、随机种子和显著性检验。
5. 公平比较：外部 Claude Code + Claude Opus 5 与 Omni-Agent 使用不同 harness、提示和 25 分钟时限；未来需要在相同步骤预算、token 预算、工具集和系统提示下做对照，并区分“模型能力差”与“harness 能力差”。
6. 科学应用验证：DICOM 体数据、EDF 脑电、miniSEED 地震、雷达、3D 扫描、LiDAR、气象与海洋栅格等场景可进一步引入领域专家复核，测量感知错误如何传播到科学结论，而不仅是 benchmark answer accuracy。
7. 安全与隐私：任意文件解析会面对恶意构造文件、超大文件、路径穿越、元数据提示注入和隐私泄漏；可研究沙箱、权限隔离、来源验证和可审计的 Sense 证据链。
8. 理论与范式问题：Omni-Agent 表明 harness 可以部分替代模型侧模态扩展，但何时应训练原生 omni-modal 模型、何时应使用外部 harness，仍缺少理论刻画；可沿 9B–552B 的模型规模与工具能力做更细的交互分析。
9. 生成方向的连接：论文本身不聚焦生成，但 Sense 的格式卡和内容证据可用于多模态生成的数据管线、生成结果的文件级验证，以及让生成模型消费长尾科学数据；这是跨领域延伸而非论文已做实验。

Q7: 总结一下论文的主要内容

这篇论文的主线是：面对真实世界中海量、长尾、开放集合的数字模态，现有 LLM 既不能靠原生 API 全部接收，也不能靠 coding agent 保证读懂；作者提出一个免训练的开源 agent harness，把“感知”和“复核”外置到模型周围，从而让任意 LLM 处理任意数字文件或流。
1. 问题设定：论文把研究对象限定为数字文件/流，而不是气味等非数字信号；气味本身不在范围，但电子鼻读数在范围，情绪与注意力被视为由其他信号推断的状态。现实输入包括医学体数据、生理信号、地震波形、雷达、3D 扫描、LiDAR、实验室视频和立体声录音等。作者整理了一个 126 模态 atlas，指出原生 omni-modal 模型只能摄入其中 15 种多媒体模态；GPT-5.5 的 native 设置只能打开 38% 测试任务输入，感知准确率 33%。另一方面，Claude Code、Codex、OpenHands 等 coding agent 能打开几乎任何文件，却可能在内容层面误读。论文用农场录音案例说明这种失败：agent 能从文件头报告声道数，却从能量包络把羊误判为牛，并继续推出错误时间区间。
2. 核心观察：模态是开放集合，承载模态的数据形态是封闭集合。因此，论文不去训练 126 个模态编码器，而是把感知算子绑定到 11 种数据形态，再用 agent 组织感知与验证。Sense 层从字节验证文件如何被解码，从粗到细读取内容，并生成包含 streams、sampling rates、array shapes、units、voxel spacing、orientation 等字段的 card；当字段未声明时，Sense 估计并在字节上测试。Mind 层让同一问题沿独立轨迹求解，发生分歧时重新测量文件；检索片段显示其包含 replica 与 judge，主答案弃权而 replica 得出答案也会触发争议，非空争议集合 D 由全新上下文中的 judge 仲裁，并比较版本、时间、计数、标签和顺序。
3. 实验设计：论文比较 native LLM、tools-only agent、Omni-Agent（Sense）和 Omni-Agent（Sense+Mind），所有 agent 共享同一系统提示；外部参照为 Claude Code + Claude Opus 5。测试集是 OmniSense-Bench 的 150 个任务，重点报告 21 个 hard 任务。Backbone 覆盖 GPT-5.4-mini、GPT-5.5、GPT-6.2-sol，以及 DeepSeek-V4.1-Flash 552B、Qwen3.5-122B-A10B、Qwen3.5-9B、Qwen4-35B-A3B、GLM-4.6V 106B、GLM-4.6V-Flash 9B、Gemma-4-31B。评分把 support、perception 和 answer 分开；token 统计包含 replica 与 judge，主 agent 限 40 个模型步骤，Claude Code 参照每任务限 25 分钟。
4. 主要结果：相较 tools-only agent，Omni-Agent 在 21 个 hard 任务上把 perception 提高 10.1 分，把总体 answer accuracy 平均提高 8.8 分，所有十个 backbone 都有增益；GPT-6.2-sol 达到 98.1% 感知准确率，并在 hard 任务上比 Claude Code + Claude Opus 5 高 12.5 分。结果片段还显示，DeepSeek-V4.1-Flash 在 hard tier 以 82.3% 对 76.4% 的 perception、78.1% 对 66.7% 的 answer 超过 tools-only GPT-5.5；Qwen4-35B-A3B 每 token 只激活 3B 参数，却把 hard-tier perception 差距缩小 63%。十个 backbone 平均，Sense 增加 4.9 分，Sense 与 Mind 都被报告为有贡献；Sense+Mind 附近出现 147k token，而另一处出现 48k，提示复核有成本。
5. 分模态现象：可由代码直接读取的 geospatial rasters、weather and ocean data、industrial and laboratory signals 等组在 GPT-5.5 及以上达到 99–100%；GPT-6.2-sol 在通用工具条件下每组至少 90%。Omni-Agent 的主要增益集中在内容必须被看到或听到的任务上，说明真正的瓶颈是内容感知而不是单纯文件打开。
6. 意义与边界：论文把“任意模态”从一个模型架构问题转化为 agent harness 问题，强调不用训练、可接任意 LLM、开源和可复核证据链。这一路线对 AI for science 的文件型数据工作流尤其有吸引力，因为它直接面对 DICOM、EDF、miniSEED、LiDAR、雷达和工业信号等长尾格式。但当前范围仍是数字文件/流，Sense 仍绑定 11 种数据形态，Mind 复核耗费 token，流式输入尚属未来工作；150 个任务和 21 个 hard 任务也限制了统计分辨率。外部 Claude Code 比较的提示、时间预算和 harness 差异仍需在原文中核对。
7. 阅读判断：如果把它当作“agent 如何弥补模型模态覆盖不足”的系统性案例，价值主要在 Sense 的格式验证思想、Mind 的分歧复测机制、support/perception/answer 分离评价，以及十 backbone 的消融矩阵；如果目标是生成模型本身，论文直接相关性较弱，但其格式卡和文件级验证可作为多模态生成数据管线与生成结果审计的参考。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与 agent 方向直接相关：论文把 agent harness 作为模态扩展的核心机制，结合五个通用工具、Sense 感知算子、Mind 分歧复测和 judge，对 tool-use agent 的系统设计有较高参考价值。

## 基本信息

- 作者：Hao Fei, Mingyang Hao, Tianjie Ju, Bobo Li, Shengqiong Wu
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CV
- 日期：2026-12-21
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.35524v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 PDF 语义检索命中的 Introduction、Results 与 Conclusion 片段，并辅以摘要和元数据；由于缺少完整 Method/Related Work 分节且部分表格片段截断，涉及 98.1%、12.5 分、48k/147k token 对应关系及 reference 细节之处已标注为合理推断或需回原文核对。
