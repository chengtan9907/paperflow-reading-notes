---
user_id: "cheng tan"
paper_id: 25542
arxiv_id: "2612.33762v1"
title: "Plato's Key: The Shared Geometry of Language Models"
institution: "Stanford University（依据通讯作者邮箱 vicheng@stanford.edu 与 HazyResearch 代码仓库推断；给定元数据未列出，其他作者单位未在片段中出现）"
publish_date: "2026-12-21"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.33762v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.33762v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-26T14:32:14"
---
# Plato's Key: The Shared Geometry of Language Models

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：platonic representation hypothesis · hidden-state transfer · cross-model alignment · affine map

## 一句话总结

论文提出闭式仿射映射 Plato’s Key，仅通过中心化、正交对齐和统一缩放把供体 LLM 的隐藏状态映射到冻结受体 LLM 的空间；在 12 个跨 8 个家族、1.5B–27B 参数的基座模型上，它在留出事实上保留中位 72.5% 的模型内迁移准确率，能以 97.9% 的直达准确率进行三元传递组合，并恢复 24.5% 的 dark memories，从而为跨 LLM 的共享事实几何提供功能性证据。

## 摘要

> 论文从 Platonic Representation Hypothesis（PRH）出发，追问如果独立训练的神经网络会收敛到对现实的共享表示，那么一个冻结 LLM 能否在推理时通过简单仿射映射使用另一个 LLM 的隐藏状态。作者提出 Plato’s Key：由中心化、正交对齐和统一缩放构成的闭式仿射映射，不依赖梯度训练。实验覆盖 8 个家族、1.5B–27B 参数的 12 个开源基座 LLM 和 132 个有向 donor–recipient 对，在留出事实上迁移表示，保留中位 72.5% 的模型内迁移准确率，并与 ridge regression、MLP 等更 expressive 的映射相当。该映射还可在三元组 A→B→C 上传递组合，达到直接 A→C 准确率的 97.9%，且无需运行 B；它也能恢复受体在 zero-shot prompt 上未能回忆的事实，作者称为 dark memories。结果被定位为跨 LLM 共享事实几何的功能性证据，并指向 latent space 中的直接模型间通信。

Q1: 这篇论文试图解决什么问题？

1. 核心问题不是泛泛地问模型表示是否相似，而是问这种相似性是否足以支撑功能性迁移：一个冻结的 donor LLM 的单个隐藏状态，经映射后能否被另一个冻结 recipient LLM 在当前前向计算中当作自己的状态使用。论文用具体例子说明：能否把 donor 对 France 的实体状态映射到 recipient 空间，并 patch 到 Germany 的位置，使 recipient 的首都预测从 Berlin 翻转为 Paris。2. 已有 PRH 相关证据主要停留在 representational similarity：局部邻域、全局关系、CKA、mKNN 等可以显示模型间结构相似，但这些指标通常跨输入比较表示，对下游计算不敏感；表示相似不等于目标输出可被因果地驱动。论文据此把空白定位为 functional transfer，而不是又一组相似性相关系数。3. 论文要求映射尽量简单且几何保持：只用中心化、正交对齐和统一缩放，而不是用梯度训练 adapter 或高容量 MLP 去记忆配对；这样才能把成功迁移更多归因于共享几何。4. 次级检验围绕三个问题展开：成对映射是否把多个模型放进一个共同空间；独立拟合的 A→B、B→C 能否传递组合为 A→C；受体 zero-shot 失败的事实能否被 donor 状态恢复，即 dark memories。5. 方法依赖若干隐含假设：单跳事实召回可由实体最终 token 在 early-to-middle layer 的 residual-stream 状态作为 factual key 承载；配对 prompt 用相同 relation、不同 entity 可以测量 donor 答案对 recipient 的翻转；训练和测试都限定在两模型均 zero-shot 答对的已知事实上；共享几何主要由仿射结构捕捉。6. 评价边界很窄：single-hop factual recall、English prompt、基座 LLM、单一实体 token、重叠 web 语料。论文因此不能直接回答多跳推理、开放生成、后训练模型、跨模态、未知知识注入，也不能完全区分共享世界结构与共享训练数据。

Q2: 有哪些相关研究？

1. PRH 与表示相似性：论文承接 Platonic Representation Hypothesis，即独立训练的网络会收敛到对现实的共享表示；已有工作从局部邻域和全局关系等角度发现不同模型表示结构相似。2. 相似性指标的局限：CKA、mKNN 等比较同一组输入在不同模型中的表示，关注表示之间的统计对应，并不检验映射后的状态能否在下游计算中产生目标输出；论文强调 shared structure alone does not imply functional transfer across frozen models。3. 功能性迁移路线：已有工作用 gradient-trained adapter 实现跨模型功能迁移，但这类 adapter 引入可训练参数，难以单独检验几何结构本身是否足够；论文将 Plato’s Key 定位为闭式、几何保持的轻量替代方案。检索片段在 prior work 的 and… 处截断，因此其他并列路线无法从当前证据补全，应回原文 Related Work 核对。4. 事实召回机制：论文沿用 factual recall 研究传统，将实体最终 token 的 residual-stream 状态视为 factual key，通过早中层状态 patch 并依赖下游层检索答案；这使跨模型迁移可以被设计成单一状态的因果干预。5. 系统应用背景：论文把潜在价值放在跨模型 KV-cache reuse、component swapping、training-free knowledge porting 与 latent-space communication。6. 本文的差异：不是提出更复杂的对齐器，也不是只报告 CKA/mKNN 相似度，而是用 held-out fact 的答案翻转、三元传递组合和 dark memory recovery 来提供功能性证据。

Q3: 论文如何解决这个问题？

1. 映射形式：Plato’s Key 是 donor 状态 z_A 到 recipient 状态 zB_hat 的闭式仿射变换，写作 zB_hat = μB + s R(zA − μA)。按摘要与图示，μA/μB 是中心化项，R 是正交对齐矩阵，s 是统一缩放系数；与 ridge regression、MLP 相比，它只允许平移、旋转或反射以及统一缩放，因而保持状态之间的相对几何。正交 Procrustes/SVD 的具体求解和 s 的闭式拟合细节在检索片段中未完整出现，需回方法节核对。2. 状态提取：对每个 (entity, relation, answer) 事实，提取实体最终 token 的残差流状态作为 factual key；在 early-to-middle layer 取 donor 状态，并 patch 到 recipient 的对应层，让 recipient 的下游层完成答案检索，而不是读取 late-layer prediction。3. 层对选择：对每个模型对 (A, B)，在验证集上选择迁移层对 (ℓA, ℓB)。4. 拟合数据：只用训练集中 A 与 B 都 zero-shot 答对的 prompt 拟合 Plato’s Key；测试时也使用两模型都答对的 held-out prompts，因此迁移测量的是共享已知事实的状态复用，而非向 recipient 注入未知知识。5. 迁移协议：将相同 relation、不同 entity 的两个 prompt 配对，把 A 的实体状态映射后 patch 到 B 的 prompt，greedy decoding 检查 B 是否输出 A 的答案；transfer accuracy 是成功翻转的比例，并以 within-model transfer accuracy 作为对照。6. 组合检验：独立拟合 A→B 与 B→C 两张图，计算 f_BC(f_AB(z_A))，与直接 A→C 的准确率比较；该操作只做状态映射，不运行中间模型 B。7. 共享空间与低秩分析：对对齐后的表示做主成分截断，比较 top r 个 principal components 与 full-rank 的迁移准确率，以检验共同空间是否紧凑。8. Dark memory：先在 recipient 的 zero-shot 失败样本中检查至少一种 probe 能否召回，把可召回的失败定义为 dark memories；再将 mapped donor state patch 到失败 prompt，测量恢复比例。

Q4: 论文做了哪些实验？

1. 模型：12 个开源基座 LLM，覆盖 8 个家族，参数规模 1.5B–27B；正文举出的家族包括 Llama、Qwen、Gemma、Mistral、DeepSeek，形成 132 个有向 donor–recipient 对。2. 事实数据：8,800 条 single-hop (entity, relation, answer) facts，覆盖 16 个 relation，包括 capitals、authors、birth years、chemical symbols 等；例如 (France, capital, Paris)。数据按 entity 以 70/15/15% 划分为 train/validation/test，同一 entity 不跨 split，但 countries、years 等常见 answer 可以重复出现。3. 训练与测试条件：对每对 (A, B)，只用训练集中两模型都 zero-shot 答对的 prompt 拟合；测试也用两模型都答对的 held-out prompts。4. 主实验：Section 4.1 在不同模型家族和替代映射间测试 held-out fact transfer，baseline 包括 ridge regression 与 MLP；以 within-model transfer accuracy 为对照，并选择验证集层对。5. 共享空间与传递性：Section 4.2 用 top principal components 检验共享空间紧凑性；用 1,320 个 ordered triples 检验 independently fit maps 的组合，将 composed A→B→C 与 direct A→C 比较，并给出链长 1–11 的分析。6. Dark memory：Section 4.3 分析 recipient zero-shot failures，统计至少一种 probe 可召回的 dark memories 与 other failures；然后把 mapped donor state patch 到失败 prompt，测量恢复率。7. 附录：Appendix A 提供模型清单、关系表、数据构造与实现细节；Figure 1 为 single-state patch 示意，Figure 6 与 Appendix A 涉及 dark memory 统计。

Q5: 发现了什么实验现象？

1. 最简单的仿射映射已经相当有效：Plato’s Key 保留中位 72.5% 的 within-model transfer accuracy，且检索片段显示它与 ridge regression、MLP 的差距约在 1.2 个百分点内；具体谁高谁低需回图表核对。这暗示跨模型事实状态的主要差异可由中心化、旋转和统一缩放解释，非线性容量带来的额外收益有限。2. 仍有明显残差：72.5% 意味着相对模型内迁移还有约 27.5% 的差距，不能理解为跨模型状态已经完全等价。3. 共同空间呈现低秩紧凑性：top 256 principal components 保留 88.6% 的 full-rank accuracy；这支持多个模型可被放进一个较紧凑的共享表示空间，但图 5 也提示主成分截断与准确率之间的权衡需要按 r 细看。4. 三元传递性很强：在全部 1,320 个 ordered triples 上，f_BC(f_AB(z_A)) 保留 direct A→C 准确率的 97.9%，且无需运行 B。这是超出 pairwise accuracy 的结构性证据，说明独立拟合的映射在坐标和尺度上较一致，组合误差累积很小。5. Dark memory 显示 zero-shot 失败不等于内部没有可用信息：在 recipient 的失败案例中，47.7% 可由至少一种 probe 召回并被标为 dark memories，另 10,316 条为 other failures；把 mapped donor state patch 进失败 prompt 可恢复 24.5% 的 dark memories。这个恢复率是部分性的，说明大部分 dark memories 仍无法被当前 donor-state patch 路线激活。6. 解释上的张力：donor patch 成功可能表示 recipient 下游层能解码来自 donor 的正确信号，也可能只是 donor 状态把答案携带给了 recipient；把它称为 recipient 的 stored fact recovery 需要更严格的因果分离，当前片段不足以完全排除前一种解释。7. 评价条件筛选了两模型都答对的事实，因此高迁移率主要证明共享已知事实的状态可复用；它不直接证明可以把 donor 的未知知识注入 recipient。8. 跨家族结果整体支持共享事实几何，但当前检索片段没有给出逐家族、逐规模或逐关系的结果，无法判断哪些架构距离或尺度差异最影响迁移。

Q6: 有什么可以进一步探索的点？

1. 任务扩展：从 single-hop factual recall 扩展到 multi-hop reasoning、开放生成、多 token 事实、关系组合、否定/不确定事实、时间变化事实与多语言 prompt；当前只测单实体 token 的中间层状态。2. 模型扩展：测试 post-trained、instruction-tuned、RLHF、reasoning、MoE 模型以及超过 27B 的更大模型，观察对齐是否被后训练改变；也测试不同 tokenizer、隐藏维度和架构家族。3. 数据与因果分离：在 disjoint training data、受控合成世界、跨模态模型上重复实验，区分共享世界结构、共享语言统计和共享 web 训练语料；当前 English、autoregressive、重叠语料使三者难以分离。4. 映射理论：分析为什么中心化、正交对齐、统一缩放足够，以及在什么条件下需要非线性或自适应映射；研究跨层映射、多层状态、动态 layer routing、低秩约束与尺度不变性。5. 组合与鲁棒性：扩展到更长链、循环、含噪声映射和分布偏移，测量 error accumulation；进一步解释 97.9% 传递性是否依赖训练数据重叠、层对选择或模型家族相似性。6. Dark memory 机制：对未恢复的 75.5% 做因果与 probe 分析，区分 donor 携带答案、recipient 内部可解码信息和 failure 的其他原因；同时评估隐私、安全和知识泄漏风险。7. 系统落地：验证 lightweight alignment maps 是否能用于 training-free knowledge porting、cross-model KV-cache reuse、component swapping 与 latent-space communication，并量化延迟、内存、安全性以及跨模型版本漂移。8. 评价严谨性：固定层对、完全不重叠答案、未见 relation、跨语言与对抗性事实测试；检查当前按 entity split 但 answer 可重复带来的评估偏差。

Q7: 总结一下论文的主要内容

一、问题与论点：论文把 Platonic Representation Hypothesis 从表示相似性推进到功能性迁移。PRH 认为独立训练的网络会收敛到对现实的共享表示，已有 CKA、mKNN、局部邻域和全局关系等证据；但这些证据主要说明表示相似，不说明一个冻结模型能把另一个模型的隐藏状态用于自己的前向计算。作者提出更严格的问题：能否用简单的几何保持映射，把 donor LLM 的单个实体状态 patch 到 recipient LLM，使其输出从自己的答案翻转为 donor 的答案。论文的答案是肯定但有限定的：在 single-hop factual recall 和基座 LLM 上，确实存在可组合、可恢复部分失败事实的共享事实几何。二、方法主线：Plato’s Key 是闭式仿射映射 zB_hat = μB + s R(zA − μA)，只包含中心化、正交对齐和统一缩放。它不依赖梯度训练，因而比 MLP 或 gradient-trained adapter 更接近对几何结构本身的检验。实验提取实体最终 token 在 early-to-middle layer 的残差流状态作为 factual key，pad 到 recipient 对应层，依赖 recipient 下游层完成答案检索。每对模型只用训练集中两模型都答对的 prompt 拟合，并在验证集上选择层对；测试也用两模型都答对的 held-out prompts。迁移准确率通过同 relation、不同 entity 的 prompt 配对，检查 recipient 是否在 greedy decoding 下输出 donor 的答案；同时以 within-model transfer accuracy 作为对照。三、实验主线：作者覆盖 12 个开源基座 LLM、8 个家族、1.5B–27B 参数和 132 个有向模型对，使用 8,800 条 single-hop facts、16 个 relation，按 entity 做 70/15/15% 划分。实验分三块：成对跨家族迁移与替代映射比较；共享空间的 principal-component 低秩分析及 A→B→C 传递组合；recipient zero-shot 失败中的 dark memory 恢复。四、关键结果：Plato’s Key 保留中位 72.5% 的 within-model transfer accuracy，并与 ridge regression、MLP 等更 expressive 映射大致相当，检索片段显示差距在约 1.2 个百分点内；top 256 principal components 保留 88.6% 的 full-rank accuracy；1,320 个 ordered triples 的 composed maps 保留 direct A→C 准确率的 97.9%，且无需运行 B；在 recipient 失败中，47.7% 可由至少一种 probe 召回并被定义为 dark memories，patch mapped donor state 可恢复其中 24.5%。五、解释与边界：作者把这些结果解释为跨 LLM 共享事实几何的功能性证据，并指向跨模型 latent-space communication、cross-model KV-cache reuse、component swapping、training-free knowledge porting。主要边界是 single-hop factual recall、单个实体 token、English prompt、基座 LLM、重叠 web 语料；因此不能将结果直接外推为多跳推理、开放生成、后训练模型或跨模态能力，也不能严格区分共享世界结构与共享训练数据。评价还需注意：训练与测试都筛选两模型答对的事实，可能高估对未知知识的迁移；dark memory 的 stored fact 解释需要因果验证；层对在验证集上逐对选择可能带来选择乐观性；entity split 虽避免实体重叠，但 answer 仍可重复。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：对 PRH 与跨模型表示研究：这篇论文把相似性分析推进到目标输出层面的 functional transfer，适合关注表示几何、model alignment 和跨模型可解释性的读者。

## 基本信息

- 作者：Vivien Cheng, Jerry Liu, Stuart H. Sul, Yasa Baig, Morris Yau, Christopher Ré
- 机构：Stanford University（依据通讯作者邮箱 vicheng@stanford.edu 与 HazyResearch 代码仓库推断；给定元数据未列出，其他作者单位未在片段中出现）
- 来源：arxiv
- 主题/分类：cs.LG, cs.AI, cs.CL
- 日期：2026-12-21
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.33762v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了 PDF 语义检索证据（33 个 chunk，覆盖 Introduction / Results / Conclusion 等锚点），并对截断片段和未在片段中出现的方法细节做了需回原文核对的标注。
