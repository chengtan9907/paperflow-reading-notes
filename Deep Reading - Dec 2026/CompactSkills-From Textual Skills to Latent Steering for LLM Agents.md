---
user_id: "cheng tan"
paper_id: 24116
arxiv_id: "2612.07134"
title: "CompactSkills: From Textual Skills to Latent Steering for LLM Agents"
institution: "Ant International Research（依据 PDF 页眉“ANT INTERNATIONAL RESEARCH”推断；作者个人所属机构在提供片段中未完整展开，暂不编造具体大学或实验室）"
publish_date: "2026-12-07"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.07134.pdf"
pdf_url: "https://arxiv.org/pdf/2612.07134"
abs_url: "https://arxiv.org/abs/2612.07134"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-08T00:55:39"
---
# CompactSkills: From Textual Skills to Latent Steering for LLM Agents

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：llm agents · skill compression · activation steering · latent skill representation

## 一句话总结

CompactSkills 将自然语言技能压缩为固定数量的连续向量，并通过在冻结 LLM 的层间注入基于当前隐状态的 cross-attention steering，使技能文本不再进入输入上下文，在六个基准和三个主干上以约 50× 压缩取得高于无技能与所评估压缩/内化方法的平均准确率，但平均仍略低于完整技能文本。

## 摘要

> 论文关注 LLM agent 使用自然语言技能时的上下文开销：完整技能描述会在每个查询和多轮交互中反复进入输入，导致 token 消耗、首 token 延迟和处理成本随轮次增长。CompactSkills 把技能文本编码为固定数量的连续向量，并在冻结 LLM 的若干层通过 Skill Infusers 以当前隐状态为 query 做 cross-attention，检索技能信息并以残差方式注入，从而在不把技能文本放进上下文的情况下实现上下文相关的行为引导。Skill Compressor 与 Skill Infusers 共享参数、联合训练，训练信号来自同一冻结 LLM 在完整技能文本下生成的回答，而不是 ground truth 答案；推理时技能向量可预先计算并跨查询、跨交互步复用。六个基准、三个主干上的实验显示，其平均准确率高于无技能基线和所评估的技能压缩/内化方法；每个技能用 32 个向量时平均约 50× 压缩，并显著降低总 token 与首 token 延迟，但平均准确率仍略低于完整技能文本。

Q1: 这篇论文试图解决什么问题？

1. 核心痛点：自然语言技能通常以系统提示、技能文档或任务说明的形式常驻输入。对 LLM agent 而言，同一技能会在每个 query 和每个 interaction step 被重复编码，输入 token、KV cache 占用、首 token 延迟和 API 成本随轮次累积；技能库扩大后，上下文窗口和推理成本进一步成为瓶颈。
2. 现有路线的不足：文本截断、摘要、检索式技能选择或 token 剪枝可能丢掉工具名、参数约束、异常处理、验证步骤等程序性细节；软提示/prefix tuning 需要为技能保留输入位置或训练额外参数，且通常是静态的；把技能内化进 LLM 参数需要更新模型，存在灾难遗忘、部署成本和技能隔离问题；activation steering 虽能在推理时干预，但常见做法依赖手工方向或固定向量，难以从自然语言技能自动提取，也难以随当前输入动态调用。
3. 关键科学问题：固定数量的连续向量能否承载足够的程序性知识；如何让技能注入依赖当前上下文而不是无条件偏置；在没有 ground truth 答案时，如何训练压缩器和注入器；如何让同一压缩技能跨查询、跨轮次、跨任务复用；如何定义并测量压缩保真度与效率的 Pareto 前沿。
4. 隐含假设：同一冻结 LLM 在完整技能文本下生成的回答可以作为行为监督的上限；仅匹配输出行为就足以保留技能中真正有用的程序知识；测试任务能够代表技能使用场景；部署环境允许访问 LLM 的隐状态和层结构；平均准确率是衡量技能保持的主要指标。
5. 评价难点：压缩率与准确率存在天然张力；不同技能长度差异很大，固定 32 个向量的压缩比和损失并不均匀；TTFT 受实现、批处理和缓存策略影响；完整技能文本是强上限，但并非所有任务都真正需要全部技能文本；论文片段未展示逐技能失败案例、统计显著性和跨分布泛化，因此对“保留程序知识”的强结论仍需谨慎。

Q2: 有哪些相关研究？

1. Agent skills 与程序性知识：自然语言技能把工具使用、任务约束、反馈处理等过程知识写成可读、可编辑、可迁移的指令，是 agent 从通用能力走向任务专长的重要接口。相关研究通常围绕技能库、技能选择、工具调用和多轮反馈展开；本文的差异在于不把技能文本放进上下文，而是将其转成外部 latent skill，再在推理时注入。
2. 上下文与提示压缩：已有路线包括 token 剪枝、摘要、gist token、软提示、KV cache 压缩和检索式上下文管理。它们大多仍以文本或输入位置的 soft prompt 为载体；CompactSkills 则是离线压缩技能、在线通过层间 cross-attention 使用，不占用技能文本 token。
3. 激活干预与表示工程：activation steering、representation engineering、inference-time intervention 通过修改隐状态引导模型行为；近期工作也探索 contextual gates、跨语言/跨行为的组合 steering。本文把 steering 的来源从手工方向扩展为“从技能文本压缩得到的向量”，并让注入强度随当前隐状态变化。
4. 技能内化与蒸馏：技能内化通常把技能知识蒸馏进模型参数或回答分布；本文冻结 LLM，只训练小型 Skill Compressor 和 Skill Infusers，用同一 LLM 在完整技能文本下的响应做 teacher supervision，更接近模块化行为蒸馏而非参数内化。
5. Agent memory 与 RAG：记忆/RAG 路线在需要时检索技能文本或经验片段，可解释性和可编辑性较好，但每次仍要处理文本；CompactSkills 追求预计算、低延迟和跨查询复用，代价是 latent 的可读性、可审计性和编辑性下降。
6. 定位：本文不是提出全新的学习范式，而是把技能压缩、层间激活注入和响应蒸馏组合成一个面向部署效率的系统框架；其贡献主要在问题 framing、模块设计和多基准实证，需与软提示、技能内化和文本压缩基线仔细对照。

Q3: 论文如何解决这个问题？

1. 总体框架：离线用 Skill Compressor 把技能文本变成固定长度的连续向量 Z_s；在线由插入在 LLM 若干层的 Skill Infusers 读取 Z_s，并以当前隐状态为 query 做 cross-attention，生成残差更新注入模型。LLM 本身冻结，技能文本不进入输入上下文。
2. 技能压缩：输入技能文本的 token 表示，压缩器将其映射为 L 个连续向量，主实验 L=32。压缩器跨技能、跨任务共享参数，因此技能库扩大时新增技能只需一次前向预计算。检索片段提到模块具有 8 个 attention heads、4096 维前馈、GELU、末端 LayerNorm 和投影；这些细节可能对应压缩器或注入器，因片段噪声较强，具体归属需回原文核对。
3. 层间注入：Skill Infuser 位于选定 LLM 层，以当前 hidden state h_t 为 query，对 Z_s 做 cross-attention，得到与输入相关的技能检索结果，再通过 residual connection 加回 hidden states；可理解为对冻结模型做轻量、上下文条件化的 activation steering。与把 soft prompt 拼在输入前相比，这种方式不占输入位置，且能随 query 和多轮状态动态变化。
4. 联合训练：教师是同一冻结 LLM 加完整技能文本，生成回答 y；学生是同一冻结 LLM 加 Z_s 和 infusers，生成回答；训练目标是最小化学生与教师响应之间的差异，具体可能是 token-level cross-entropy、KL 或序列蒸馏损失，片段未给出公式。训练不使用 ground truth 答案，只更新 compressor 和 infusers。
5. 推理复用：每个技能的 Z_s 可离线预计算并缓存，跨 query、跨 interaction step 复用；在线只做 cross-attention 注入，不重复编码技能文本，因此总 token 和 TTFT 下降。固定 32 个向量也带来可控的每技能存储和计算预算。
6. 设计权衡：固定预算控制成本但可能损失长技能细节；共享参数提升复用性但降低每技能容量；外部 latent 保持 LLM 不变、支持技能切换，但牺牲可读性和可编辑性；响应蒸馏避免标注，但监督信号只约束行为，不保证技能内容被忠实保留。

Q4: 论文做了哪些实验？

1. 实验矩阵：论文在六个基准和三个 LLM 主干上评估。可确认的基准包括 ALFWorld 与 Spreadsheet；其余四个在提供的片段中未完整出现。可确认的主干包括 Qwen3.5-9b 与 Qwen3.6-35B-A3B（MoE），第三个主干未在片段中明确。
2. 对比基线：至少包括 No Skill、完整技能文本的 LLM Skill，以及所评估的技能压缩和技能内化方法；检索片段称共有六类基线，但仅 No Skill 可确认，其余名称和实现需回原文核对。
3. 指标：平均准确率、技能长度/压缩比、总 token 消耗、首 token 延迟 TTFT；压缩比按原始技能 token 数与 compact latent 向量数计算，主实验每技能 32 个向量。
4. 训练设置：教师响应由对应主干在完整技能文本下生成，提供 model-specific supervision；学生使用同一冻结 LLM 加 compact skill；不使用 ground truth 答案。片段还提到 MoE 主干和多技能一起压缩的分析。
5. 分析实验：检索片段暗示论文分析了表示预算（向量数量）、提取/压缩方式、多技能联合压缩以及不同主干的影响；具体消融配置、层选择、注入位置和损失函数未在片段中完整给出。
6. 证据缺口：缺少每个基准的完整表格、随机种子、方差/显著性、技能长度分布、TTFT 测量环境和失败案例；因此当前只能确认主结论方向，不能复核细粒度差异。

Q5: 发现了什么实验现象？

1. 准确率方向明确：CompactSkills 在三个主干上均高于 No Skill，并优于所评估的技能压缩/内化方法；检索片段给出 Qwen3.5-9b 上平均准确率从 38.29 提升到 45.58。这说明压缩后的 latent skill 并非只是正则化或提示效应，而是确实传递了可用的任务引导。
2. 但仍未追平完整技能文本：论文摘要明确说，相对 full skill text 的平均准确率略低。这揭示了核心张力——固定 32 个向量能保留大部分行为引导，但不是无损压缩；技能中的长尾约束、工具参数或异常处理可能被稀释。
3. 效率收益显著：32 个向量对应平均约 50× 技能长度压缩；检索片段给出平均 1,616 个技能 token 压缩到 32 个向量、50.50× 的例子。TTFT 在所有基准上下降，ALFWorld 和 Spreadsheet 的相对降幅最大，说明技能文本越长、交互越多，收益越明显。
4. 压缩比随技能长度变化：固定向量预算下，原始技能越长，压缩比越高；短技能可能只有较小的压缩收益，却同样承受 latent 表达瓶颈。这意味着“平均 50×”不能直接外推到每个技能，部署时应关注技能长度分布。
5. 预算存在权衡：片段提到“向量太少可能限制保留的技能信息，增加向量又可能提高成本”，暗示存在类似倒 U 形或收益递减的趋势；最优预算可能随任务复杂度、技能长度和主干变化。
6. 任务异质性：片段提到某变体在 ALFWorld 上相对原始技能反而降低准确率，并指出不同变换对任务的帮助程度不同。这提示不同技能注入方式、层位置或压缩策略并非对每个任务都同向有效；具体指代需核对原文，不能直接当作 CompactSkills 主模型的失败结论。
7. 主干与训练信号：MoE 主干也能工作，且教师响应由对应 LLM 生成，说明方法不依赖单一稠密模型；但这也意味着 compressor/infusers 可能是 model-specific 的，跨模型迁移尚未被证明。
8. 多技能场景：片段暗示多技能可一起压缩、并在 MoE 主干上分析；如果成立，技能间干扰、路由和冲突消解会成为下一层问题，但当前证据不足以判断其规模扩展性。
9. 测量边界：TTFT 和总 token 的收益依赖预计算是否摊销、批处理、KV cache 和实现方式；论文片段未给出这些工程细节，效率结论应理解为在该实现下的系统级观察。

Q6: 有什么可以进一步探索的点？

1. 自适应技能预算：不再对所有技能固定 32 个向量，而是根据技能长度、任务复杂度、交互历史或不确定性动态分配向量数；可学习停止、gating 或变长 latent，形成每技能的 rate-distortion 曲线。
2. 更强的压缩目标：除响应蒸馏外，加入技能文本重建、程序步骤/工具参数/约束的结构化监督、对比学习或因果干预目标，避免只匹配教师输出而丢失技能中未被当前训练 query 触发的内容。
3. 跨模型与黑盒迁移：当前方法需要 hidden states 和层访问；可探索 model-agnostic latent skill、跨主干适配器、仅 API 场景下的软提示或输出级 steering，以及 compressor 与 infusers 的解耦迁移。
4. 多技能组合与路由：研究技能冲突检测、组合式 steering、层级技能库、技能选择与切换；当多个技能同时激活时，cross-attention 是否会产生干扰，如何做稀疏化或正交化。
5. 终身技能库：技能版本管理、增量压缩、遗忘/更新、技能溯源与缓存失效；预计算 latent 如何随技能编辑而更新，如何避免旧 latent 污染新任务。
6. 可解释性与安全：latent skill 不可读，可能被用于隐藏偏见、越权工具调用或 prompt injection；需要审计工具、技能来源认证、注入强度监控、可回退到文本技能的人机接口。
7. 评测扩展：长程多轮任务、真实工具环境、多 agent 协作、跨分布技能、低资源技能、以及逐技能失败分析；报告方差、显著性、技能长度分层和效率-精度 Pareto 前沿。
8. 理论分析：固定 latent 预算下的信息瓶颈、技能复杂度与所需向量数的 scaling law、层选择与注入强度的因果效应；这些分析可解释为何某些任务接近 full text、某些任务掉点。
9. 与记忆/规划/RL 结合：把 compact skill 作为可调用记忆单元，与检索、规划器和任务奖励结合；用环境反馈或偏好优化替代纯教师蒸馏，减少对 full-text teacher 的依赖。

Q7: 总结一下论文的主要内容

一、问题与论证主线。论文的出发点是：自然语言技能是 LLM agent 获取程序性知识的主要接口，但完整技能描述会在每个 query 和多轮交互中反复进入上下文，造成 token、延迟和成本随轮次增长。现有文本压缩、软提示、技能内化和 activation steering 各有局限：文本压缩可能丢失程序细节，软提示占输入位置且静态，内化需要更新 LLM 参数，手工 steering 难以从技能文本自动构建。论文因此提出一个核心命题：能否把技能压缩成固定数量的连续向量，并在冻结 LLM 的层间按当前上下文注入，从而在不输入技能文本的情况下保留大部分行为引导。
二、技术主线。CompactSkills 由两个模块组成：Skill Compressor 将技能 token 表示映射为固定长度 latent Z_s，主实验每技能 32 个向量；Skill Infusers 插入 LLM 若干层，以当前 hidden state 为 query 对 Z_s 做 cross-attention，生成残差更新注入模型。LLM 保持冻结，技能文本不进入上下文；压缩器和注入器跨技能、跨任务共享参数。训练采用教师-学生响应蒸馏：教师是同一冻结 LLM 加完整技能文本，学生是同一 LLM 加 compact skill，只最小化两者响应差异，不使用 ground truth 答案。推理时 Z_s 可离线预计算并跨查询、跨轮次复用，因而降低总 token 和首 token 延迟。
三、实验主线。论文在六个基准和三个主干上评估，可确认的基准包括 ALFWorld 与 Spreadsheet，可确认的主干包括 Qwen3.5-9b 与 Qwen3.6-35B-A3B MoE。对比对象包括 No Skill、完整技能文本 LLM Skill，以及所评估的技能压缩和技能内化方法。指标覆盖平均准确率、技能压缩比、总 token 消耗和 TTFT；检索片段还显示论文分析了表示预算、多技能联合压缩和 MoE 主干。
四、关键发现。第一，CompactSkills 在三个主干上均优于 No Skill 和所评估的压缩/内化方法；Qwen3.5-9b 上平均准确率由 38.29 提升到 45.58。第二，相对完整技能文本，平均准确率仍略低，说明固定 latent 预算不是无损压缩，技能中的长尾细节可能丢失。第三，效率收益明确：32 个向量对应平均约 50× 压缩，片段给出 1,616 token 到 32 向量、50.50× 的例子；TTFT 在所有基准下降，ALFWorld 和 Spreadsheet 降幅最大。第四，固定预算下压缩比随技能长度增加，短技能的收益较小而表达瓶颈相同；向量太少可能限制信息保留，向量太多则抬高成本，存在预算权衡。第五，任务和注入方式存在异质性，片段提到某变体在 ALFWorld 上相对原始技能掉点，提示不同变换对任务的帮助并不一致。
五、贡献与边界。论文的主要贡献是把“技能压缩”和“推理时激活注入”组合成一个可部署框架：不更新 LLM、不占技能文本上下文、支持预计算复用，并在多基准多主干上给出准确率与效率的实证。边界也很清楚：需要白盒 hidden states 和层访问，不能直接用于纯 API 黑盒；平均准确率仍低于 full text；latent 不可读、不可编辑，审计和安全性弱；训练仍依赖 full-text teacher 的推理成本；评测覆盖、统计显著性和跨模型迁移尚未充分展示。
六、阅读判断。这是一篇面向 agent 推理效率的系统性工作，适合关注技能复用、上下文成本、激活 steering 和响应蒸馏的读者。阅读时应重点核对压缩器/注入器的具体结构、训练损失、层选择、32 向量的预算消融、六个基准的完整结果，以及 full-text gap 在不同任务上的分布；不要只记住“50× 压缩”，而要判断压缩损失落在哪些技能成分上。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与画像中的 agent 方向直接相关：论文处理的是 agent 技能复用、多轮上下文成本和程序性知识注入，属于 agent 基础设施层的问题。

## 基本信息

- 作者：Weixuan Wang, Minghao Wu, Wei Wu
- 机构：Ant International Research（依据 PDF 页眉“ANT INTERNATIONAL RESEARCH”推断；作者个人所属机构在提供片段中未完整展开，暂不编造具体大学或实验室）
- 来源：arxiv
- 主题/分类：cs.CL
- 日期：2026-12-07
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.07134`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 PDF 语义检索命中的片段，并剔除了页眉、参考文献和断行噪声；由于片段对方法公式、完整基准名和统计细节覆盖有限，相关判断已在对应字段标注为推断或待核对。
