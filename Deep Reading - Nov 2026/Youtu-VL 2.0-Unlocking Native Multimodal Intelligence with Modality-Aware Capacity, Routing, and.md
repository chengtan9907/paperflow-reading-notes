---
user_id: "cheng tan"
paper_id: 23371
arxiv_id: "2611.40926v1"
title: "Youtu-VL 2.0: Unlocking Native Multimodal Intelligence with Modality-Aware Capacity, Routing, and Memory"
institution: "腾讯优图实验室（Tencent Youtu Lab；依据论文标题中的“Youtu-VL”命名与作者信息合理推断，论文元数据未显式给出机构字段）"
publish_date: "2026-11-30"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Nov 2026/2611.40926v1.pdf"
pdf_url: "https://arxiv.org/pdf/2611.40926v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Nov 2026.md"
saved_at: "2026-12-05T03:13:33"
---
# Youtu-VL 2.0: Unlocking Native Multimodal Intelligence with Modality-Aware Capacity, Routing, and Memory

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：multimodal large language model · mixture-of-experts · hybrid attention · modality-aware routing

## 一句话总结

Youtu-VL 2.0 提出一种原生多模态 MoE 基座：以 3:1 交错的 KDA 与门控 DSA 混合解码器为核心，用 token 级模态标签协调模态分区共享专家、无辅助损失的分位数路由和文本选择性 Engram，并在 15.2T token、256K 上下文课程上预训练 32B 总参数/4B 激活参数的 Youtu-VL2.0-32B-A4B-Base，在文本、视觉语言、代码和长上下文评测上报告强性能。

## 摘要

> We introduce Youtu-VL 2.0, a native multimodal Mixture-of-Experts architecture, and pre-train Youtu-VL2.0-32B-A4B-Base on this design. Visual features from a Qwen3-VL vision transformer enter a shared autoregressive decoder that interleaves KDA and gated DSA layers at a 3:1 ratio. The backbone pairs fixed-size recurrent states with sparsely attended, latent-compressed key-value caches, and four-stream Gated Residual connections regulate information flow across depth. To balance cross-modal fusion with modality-specific specialization, a single token-level modality label coordinates three mechanisms. Specifically, MMoE partitions always-active shared experts by modality while preserving a common routed pool, modality-aware Quantile Balancing regulates routed capacity using independent text and vision bias states without auxiliary losses, and text-selective Engram provides lexical N-gram memory while zeroing lookup residuals at visual positions. We train the model on 15.2T tokens using a multi-stage curriculum that enforces exact per-step vision-language sample quotas per data-parallel rank, scaling to a 256K context window with square-root sample-length reweighting and a warm-up transition to sparse DSA. A co-designed training stack fuses routing, shared-expert packing, and node-local memory lookups, complemented by continuous telemetry and event-triggered loss-spike attribution. Across standard text protocols, continuation-based multimodal benchmarks, and 256K long-context evaluations, Youtu-VL2.0-32B-A4B-Base achieves strong performance.

Q1: 这篇论文试图解决什么问题？

论文试图解决的核心问题是：多模态大模型在“早期跨模态融合”与“模态特异性专业化”之间的架构张力。早期融合让文本和视觉在共享概念空间里交互，有利于 grounding 和跨模态推理；但两种模态在局部结构、token 统计、空间布局和优化动态上差异很大。完全共享一条计算路径会让不同模态的参数相互竞争，完全分离又会损失参数复用和跨模态交互。与此同时，高分辨率视觉输入显著拉长序列，进一步压迫 attention 计算和 KV cache 存储。

论文对既有效率路线的判断是：MoE 能把总参数容量与每 token 计算解耦，但不减少参数存储，并引入动态执行瓶颈；MLA 压缩 attention cache；DeltaNet/KDA 用固定大小递归状态总结历史；Kimi Linear、Kimi K3、Ling-3 把 KDA 与周期性 MLA 交错；Qwen3.8-Flash-Next、GLM-5.3-Flash 把递归层与稀疏 attention 结合。这些机制主要解决计算或存储成本，但不会自动解决“模态特异性容量、路由和记忆”问题。

因此论文要补的空白是：能否在同一个自回归解码器里，同时获得共享跨模态计算、按模态分配的专家容量、按模态校准的路由，以及文本/视觉选择性的记忆？这需要架构、训练目标和系统栈协同设计。隐含假设包括：token 级模态标签在训练和推理时可得；视觉 token 与文本 token 的边界可判定；固定 3:1 的 KDA:DSA 比例足够好；文本 N-gram 记忆不应污染视觉位置；分位数路由可以在不引入辅助损失的情况下稳定专家负载。这些假设在论文中更多是设计选择，检索片段没有给出系统性验证。

需要校准 heuristic_draft：其 research_background 引用的“Long-form English textbooks / human sample”片段更像数据构建章节的误检索，不能当作本文研究背景；其 core_method 引用的 causal attention 镜像分块是系统实现约束，不是核心方法；其 key_results 引用的 visual encoder 段落是消融设计，不是主要结果。

Q2: 有哪些相关研究？

1. 多模态大模型融合路线：论文把自身放在 early fusion 与 modality-specific specialization 的谱系中。连接器式 MLLM 通常用预训练视觉编码器加投影层接入 LLM，参数复用强但跨模态交互偏晚；原生多模态路线让视觉 token 与文本 token 进入同一解码器，利于早期 grounding，但要处理模态统计差异和视觉序列膨胀。
2. 稀疏专家模型：MoE、shared-expert 架构、aux-loss-free load balancing、expert choice 等工作证明总容量可以远大于激活容量；但专家路由在 multimodal 场景会遇到模态分布不匹配、视觉 token 挤占文本专家、跨 rank all-to-all 开销等问题。本文用模态标签划分共享专家，并用独立 bias 状态做分位数平衡，直接对应这条线。
3. 高效序列建模：MLA 的 latent KV 压缩、DeltaNet/KDA 的固定状态递归、Kimi Linear/Kimi K3/Ling-3 的 KDA+MLA 交错、Qwen3.8-Flash-Next/GLM-5.3-Flash 的 recurrent+sparse attention 组合，构成本文混合解码器的直接背景。本文的差异点是把 KDA 与门控 DSA 以 3:1 交错，并让 DSA 读取 latent-compressed、稀疏选择的 KV。
4. 长上下文训练：课程学习、长度重加权、稀疏 attention warm-up、256K 上下文扩展，是本文训练配方的主要相关方向。论文用平方根样本长度重加权和 warm-up 过渡来处理长序列训练稳定性。
5. 记忆增强模型：Engram/N-gram memory、product-key memory、RETRO 式检索记忆等，关注用外部或条件化记忆补充参数知识。本文的 text-selective Engram 把词法 N-gram 记忆限制在文本位置，避免视觉 token 被文本记忆污染。
6. 多模态训练系统：专家并行、sequence parallel、kernel fusion、通信重叠、node-local lookup、loss-spike 诊断，是本文系统贡献的邻近领域。检索片段显示本文强调 full-stack kernel 与 communication design，而不是只做模型结构。
7. 评测协议：标准文本 benchmark、continuation-based 多模态 benchmark、256K long-context evaluation，以及 serving latency/TTFT 曲线，构成论文的实验坐标系。检索片段未展开具体 baseline 列表和完整分数，因此相关工作的定量对比无法在此复核。

Q3: 论文如何解决这个问题？

总体方案可以拆成“骨干架构—模态机制—训练配方—系统栈”四层。

1. 骨干架构：视觉侧使用 Qwen3-VL ViT，视觉特征进入共享自回归解码器。解码器不是纯 Transformer，而是以 3:1 比例交错 KDA 层与门控 DSA 层。KDA 用固定大小递归状态承载长历史，DSA 用稀疏 attended、latent-compressed KV cache 做精确检索；两者互补，分别覆盖“便宜的历史摘要”和“按需读取的细节”。四条 Gated Residual 流跨深度调节信息流，具体分流维度和门控形式需要看 Method 图/公式。
2. 模态感知容量：每个 token 带一个模态标签，用这一标签协调三套机制。MMoE 把 always-active shared experts 按模态分区，同时保留一个公共 routed pool；文本 token 和视觉 token 可以走各自的共享专家，又都能路由到公共专家池，从而在“ specialization”和“跨模态融合”之间折中。
3. 路由平衡：modality-aware Quantile Balancing 为文本和视觉维护独立的 bias 状态，按分位数调节 routed capacity，不引入辅助 load-balancing loss。这样做的动机是避免文本与视觉的 token 分布差异导致专家负载统计被一方主导；具体分位数更新公式和容量目标需看原文。
4. 记忆：text-selective Engram 提供词法 N-gram 记忆，只在文本位置加 lookup residual，视觉位置置零。其系统实现 DistEngram 处理大词表无法全量驻留、稠密梯度会物化整表梯度的问题；检索片段只提到它“利用三项技术”，未展开三项技术细节，不能在此补写。
5. 训练配方：15.2T token 多阶段课程；每个 data-parallel rank 上强制精确的 vision-language 样本配额，而不是只保证全局平均比例；256K 上下文阶段使用平方根样本长度重加权，并以 warm-up 方式过渡到稀疏 DSA。配额和 warm-up 都是为训练稳定性与模态平衡服务。
6. 系统栈：融合 routing、shared-expert packing、node-local memory lookup；连续 telemetry 记录按模态归一化的 loss，事件触发 loss-spike attribution。检索片段指出，分布式训练中跨模态、跨专家、跨 pipeline stage 读取状态若实现朴素，会把每个 reader 变成同步屏障；因此系统 co-design 是方案的一部分，而不是附属工程。
7. 视觉编码器选择：论文还训练了 encoder-free visual embedder，用 raw RGB patch 直接投影、depthwise conv、2×2 merge、位置表和 gated SwiGLU 块替代预训练 ViT；但摘要明确最终模型使用 Qwen3-VL ViT，说明该 encoder-free 变体至少是消融或备选路线，不能据片段断言其胜负。

Q4: 论文做了哪些实验？

1. 预训练规模：15.2T token，多阶段 curriculum；模型为 32B 总参数、4B 激活参数；上下文扩展到 256K。训练中在每个 data-parallel rank 上强制精确的 vision-language 样本配额，并用平方根样本长度重加权、warm-up 过渡到稀疏 DSA。
2. 评测矩阵：摘要称覆盖标准文本协议、continuation-based 多模态 benchmark、256K long-context evaluation；结论额外提到 coding 和 serving latency。检索片段出现的评测维度包括 LongBench v2、Code、Hallucination、MRCR v2、Grounding，可作为论文评测表的一部分线索，但不能据此还原完整 benchmark 列表。
3. 消融：结论明确说 ablation 覆盖 training objectives 与 systems execution，并给出两个结论——平方根长度重加权提升 visual grounding；架构效率依赖 full-stack kernel 与 communication design。Discussion 7.1 还显示论文做了 visual encoder selection，比较预训练 ViT 与 encoder-free visual embedder。检索片段中的 Δ score 表出现 Grounding +3.93、LongBench v2 +0.93、Code -0.29、Hallucination -0.14、MRCR v2 +0.41、Overall 0.00 等数字，但表格上下文被截断，不能确定每个数字对应的确切实验臂。
4. 系统实验：检索片段提到 VL TTFT 曲线整体高于 text-only 对应曲线，原因是视觉编码与 prefill 的额外开销；还出现“3.8 ms at 4K”的片段，但被截断，无法确认是 TTFT、每 token 延迟还是某个子模块耗时。另有片段提到未优化实现会使训练吞吐下降 27%，说明系统实现会显著改变架构的实际收益。
5. 数据 recipe：检索片段出现“500B tokens of clean text in the selected voice”、persona randomization、用知识点 taxonomy 生成 retrieval queries、把 retrieved chunks 聚类成 topical units 等描述，像是预训练文本数据合成/筛选流程的一部分；这些片段不能直接等同于 15.2T 全量数据构成，但说明论文在数据侧也做了系统化构建。
6. 证据缺口：摘要只给“strong performance”，没有给具体分数、baseline 名称、few-shot 设置、统计显著性；因此本报告不能复现“强性能”的定量结论，也不能判断它相对同规模模型是否全面领先。

Q5: 发现了什么实验现象？

1. 模态路由的收益与聚合指标的掩盖效应：论文的核心主张是模态分区共享专家能在 specialization 与 fusion 之间取平衡。但检索片段中的 Δ score 表显示，某一训练干预可以让 Grounding 提升 +3.93，同时 Overall 为 0.00，Code 为 -0.29、Hallucination 为 -0.14；这说明“视觉 grounding 变好”不一定转化为总体平均分提升，聚合指标可能掩盖模态间或任务间的此消彼长。该表的确切实验臂被截断，只能作为趋势证据，不能当作定论。
2. 长度重加权的非均匀影响：结论明确说平方根长度重加权提升 visual grounding，这与 Grounding +3.93 的片段相吻合；但同一片段里 Code 和 Hallucination 略降，LongBench v2 与 MRCR v2 上升，Overall 在不同列出现 0.00、+0.46、+0.73 等不同值。合理推断是：长度重加权改变了长样本/短样本的梯度贡献，对长上下文检索和 grounding 有利，但对代码等依赖精确短程模式的任务未必中性。
3. 混合架构的系统瓶颈：检索片段指出，标准 causal attention 可以用镜像 two-chunk 布局沿序列维并行，但 recurrent token mixer 不能这么做，因为 hidden state 必须按 token 顺序传播。这意味着 KDA 层会限制 sequence parallel 的切分方式，训练系统必须为递归层设计专门的并行/流水策略；架构的“效率”不是免费得到的。
4. MoE 容量扩展的存储与动态执行代价：片段明确说，即使稀疏专家提升了存储容量而不成比例增加每 token 计算，它仍保留全参数存储，并引入动态执行瓶颈。这是对“MoE 等于高效”的负结果式提醒：专家越多，路由、all-to-all、专家负载不均和显存占用越可能成为瓶颈。
5. 全栈 co-design 决定实际效率：结论说架构效率依赖 full-stack kernel 与 communication design；片段提到未优化实现使训练吞吐下降 27%。这说明同一模型结构在不同 kernel/通信实现下可能有完全不同的吞吐，论文的“高效”主张必须和其训练栈一起理解。
6. 视觉编码器的路线选择：论文专门训练了 encoder-free visual embedder，说明作者认真评估了“去掉预训练 ViT、从 raw patch 直接投影”的路线；但摘要明确最终模型仍用 Qwen3-VL ViT。合理推断是预训练视觉先验在最终配置中仍被保留，但片段没有给直接对比数字，不能断言 encoder-free 一定更差。
7. 长上下文训练的稳定性：256K 阶段采用 warm-up 过渡到稀疏 DSA，而不是一开始就用稀疏 attention；合理推断是直接稀疏化可能造成训练不稳定或路由/attention 模式突变。该现象在片段中没有被明确解释，需要回原文看 warm-up 曲线和消融。
8. 多模态 serving 的固定开销：VL TTFT 曲线整体高于 text-only，说明即使解码器做了 KDA/DSA 混合和 KV 压缩，视觉编码与 prefill 仍是可观测的额外延迟；4K 处出现“3.8 ms”片段，但上下文不足，不能判断其量级意义。
9. 模态标签的隐含成本：所有模态机制都依赖 token 级标签，但片段没有展示标签错误、边界 token、OCR 文本混入图像等情形下的行为；这是实验观察的空白，不是已证实的失败模式。

Q6: 有什么可以进一步探索的点？

1. 更细粒度的模态与语义标签：当前是 token 级 text/vision 二值标签，未来可以扩展到 audio、video、table、chart、GUI element、code、tool observation 等更细粒度类型；并系统研究标签噪声、边界 token、图像内文字（OCR）该算文本还是视觉。
2. 动态 KDA:DSA 比例：3:1 是固定设计，未来可以按层、按模态、按任务学习递归层与稀疏 attention 的配比，甚至让路由器在“固定状态记忆”和“稀疏精确读取”之间做选择；需要配套的理论分析，说明何种序列结构下递归记忆足够、何时必须读 KV。
3. Engram 的多模态扩展：当前 Engram 是 text-selective，视觉位置 residual 置零；未来可以研究视觉 N-gram/场景实体记忆、跨模态实体链接、文档版面记忆，以及如何在不引入视觉污染的前提下让图像中的文字或图标也受益于词法记忆。
4. 路由理论：modality-aware Quantile Balancing 用独立 bias 状态避免辅助损失，但分位数目标、容量偏置的收敛性、分布漂移下的稳定性、专家数量 scaling 后的行为都值得分析；还可以比较 aux-loss-free 与辅助损失在多模态场景下的公平性和鲁棒性。
5. 长上下文继续扩展：256K 之后，1M 甚至更长的多图/视频/长文档场景需要新的长度重加权、数据课程和稀疏 attention warm-up 策略；应评估 needle-in-a-haystack、多图指代、跨文档推理、长视频时序 grounding 等任务，而不仅是平均分。
6. 系统与可复现性：DistEngram 的三项技术、routing 与 shared-expert packing 的 kernel 融合、node-local lookup 的通信模式、loss-spike attribution 的自动化，都值得单独展开；还需要报告不同硬件、不同并行配置下的吞吐-延迟-精度 Pareto，而不是单一配置。
7. 评测与失败模式：应补足 modality conflict（图像与文本矛盾）、幻觉、安全、偏见、低资源模态、长尾视觉概念、跨模态推理链等评测；当前摘要的“strong performance”不足以判断这些边界。
8. 与 agent/AI4Science 的结合：对 agent 方向，可把 256K 多模态 backbone、模态路由和 Engram 扩展为长程 GUI/embodied agent 的记忆系统；对 AI-for-Science，可研究科学图表、PDF、显微图像、实验记录等多模态长文档中的 modality-aware routing 与术语记忆。这些都是外推，论文本身没有给出 agent 或科学应用实验。
9. 生成方向的可迁移性：本文是理解/基础模型导向，不是视觉生成模型；但其 modality-aware capacity、routing 和 memory 设计可以迁移到多模态生成的条件分支、专家路由和长上下文记忆，前提是重新验证生成任务中的模态平衡与延迟约束。

Q7: 总结一下论文的主要内容

Youtu-VL 2.0 是一篇以架构与训练系统为核心的超大规模多模态基座论文。它的出发点不是单一 benchmark 的提升，而是多模态大模型的一个结构性矛盾：文本和视觉需要在共享空间里早期融合，才能做好 grounding 和跨模态推理；但两种模态的局部结构、token 统计、空间布局和优化动态差异很大，完全共享计算路径会让参数竞争，完全分离又会损失复用与交互。高分辨率视觉输入还让序列变长，进一步放大 attention 与 KV cache 的成本。论文认为，MoE、MLA、KDA、稀疏 attention 等既有机制分别解决了容量、缓存、递归状态和稀疏读取的一部分问题，但没有自动回答“模态特异性容量、路由和记忆如何在一个解码器里共存”。

模型层面，Youtu-VL2.0-32B-A4B-Base 采用 32B 总参数、4B 激活参数的 MoE 设计。视觉特征来自 Qwen3-VL ViT，进入共享自回归解码器；解码器以 3:1 比例交错 KDA 与门控 DSA。KDA 用固定大小递归状态压缩历史，DSA 用稀疏 attended、latent-compressed KV cache 做按需检索；四条 Gated Residual 流跨深度调节信息。这个设计的核心权衡是：递归状态便宜但有损，稀疏 attention 精确但昂贵，两者交错可以在长上下文下取得更细粒度的成本-精度折中。

模态机制是论文最有辨识度的部分。每个 token 带一个模态标签，标签协调三套机制：MMoE 把 always-active shared experts 按模态分区，同时保留公共 routed pool，让文本和视觉既有专属共享容量，又能通过公共专家融合；modality-aware Quantile Balancing 为文本和视觉维护独立 bias 状态，按分位数调节 routed capacity，不引入辅助 load-balancing loss；text-selective Engram 提供词法 N-gram 记忆，只在文本位置加 lookup residual，视觉位置置零，避免文本记忆污染视觉表示。配套的 DistEngram 解决大词表无法全量驻留、稠密梯度会物化整表梯度的问题，但检索片段没有展开其三项技术细节。

训练配方同样强调“模态平衡”和“长上下文稳定”。论文在 15.2T token 上做多阶段 curriculum，在每个 data-parallel rank 上强制精确的 vision-language 样本配额，而不是只保证全局平均比例；256K 阶段使用平方根样本长度重加权，并以 warm-up 过渡到稀疏 DSA。系统侧，训练栈融合 routing、shared-expert packing、node-local memory lookup，并用连续 telemetry 和事件触发 loss-spike attribution 监控按模态归一化的 loss。检索片段还指出，递归 token mixer 不能采用 causal attention 的镜像 two-chunk 序列并行，因为 hidden state 必须顺序传播；这说明混合架构的效率高度依赖专门的 kernel 与通信设计。

实验层面，摘要报告模型在标准文本协议、continuation-based 多模态 benchmark 和 256K long-context evaluation 上取得强性能；结论补充 coding 与 serving latency，并声称 ablation 表明平方根长度重加权提升 visual grounding、架构效率依赖 full-stack kernel 与 communication design。Discussion 7.1 还显示论文做了 visual encoder selection，比较预训练 ViT 与 encoder-free raw-patch embedder；最终模型仍采用 Qwen3-VL ViT，但片段没有给出两者胜负的具体数字。检索片段中的 Δ score 表出现 Grounding +3.93、Overall 0.00、Code -0.29、Hallucination -0.14、LongBench v2 +0.93、MRCR v2 +0.41 等值，提示长度重加权可能存在任务间权衡，但表格上下文被截断，不能确认对应实验臂。

从批判角度看，这篇论文的贡献更像“架构配方 + 训练系统”的系统性工作报告，而不是单一机制的孤立创新。它的关键隐含假设是 token 级模态标签可得且可靠、固定 3:1 的 KDA:DSA 比例足够好、文本 N-gram 记忆不应进入视觉位置、分位数路由可以无辅助损失稳定专家负载。这些假设在摘要和片段中没有被系统性证伪或边界测试。所谓“native multimodal”也仍依赖预训练 Qwen3-VL ViT，并非完全从 raw pixels 从零训练；encoder-free 变体只是被训练和讨论，最终配置仍回到 ViT。评测上，摘要只给“strong performance”，没有具体分数、baseline 设置和统计检验，因此无法据此判断它是否全面领先同规模模型。

尽管如此，论文的价值在于把多模态 MoE 的容量分配、路由平衡、条件记忆和长上下文训练放在同一个 32B-A4B 基座里做端到端 co-design，并明确报告了系统实现会吞掉架构收益（例如未优化实现吞吐下降 27%）。对关注原生多模态 backbone、长上下文、MoE 路由和训练系统的读者，这是一份信息密度较高的架构与工程参考；对关注具体下游能力（agent、科学应用、视觉生成）的读者，则需要额外寻找论文之外的评测证据。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：对 agent 方向：原生多模态 backbone、256K 上下文、模态感知路由和 Engram 记忆，与长程 GUI/embodied agent 的“截图+文本+工具输出”混合输入高度同构；但论文没有 agent 任务实验，属于可迁移架构而非直接证据。

## 基本信息

- 作者：Qinglong Zhang, Yun Liu, Yunjia Xi, Junru Lu, Lingfeng Qiao, Xinyi Dai, Qianwen Zhang, Haoyu Cao, Di Yin, Qiang Lin, Xing Sun, Yinghui Li, Jiarui Qin, Yinsong Liu, Deqiang Jiang, Yunhang Shen, Ke Li, Xin Li, Yongheng Zhang, Biao Liu, Daixian Liu, Ao Shen, Xianjie Liu, Qian Cao, Xueyan Wu, Guotao Liang, Yucheng Zhou, Hang Zheng, Renting Rui, Qingyao Li, Yanshu Li, Zhuoshi Pan, Yingqi Shi, Jiayi Kuang, Tianxiang Jiang, Yilin Long
- 机构：腾讯优图实验室（Tencent Youtu Lab；依据论文标题中的“Youtu-VL”命名与作者信息合理推断，论文元数据未显式给出机构字段）
- 来源：arxiv
- 主题/分类：cs.CV, cs.CL
- 日期：2026-11-30
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2611.40926v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成以摘要、Introduction、Discussion 7.1、Conclusion 及检索片段为主，优先修正了 heuristic_draft 中与论文主线错位的教材数据、视觉编码器和系统实现片段；对没有明确数值支持的结论均标注了推断或证据缺口。
