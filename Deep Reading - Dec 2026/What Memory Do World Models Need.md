---
user_id: "cheng tan"
paper_id: 24536
arxiv_id: "2612.13504v2"
title: "What Memory Do World Models Need?"
publish_date: "2026-12-08"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.13504v2.pdf"
pdf_url: "https://arxiv.org/pdf/2612.13504v2"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-14T00:18:02"
---
# What Memory Do World Models Need?

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：video world model · kv cache · memory compression · history selection

## 一句话总结

论文提出 AptMem，在冻结的交互式视频世界模型骨干上按注意力头分配原始 KV 样本、学习式长程 KV 摘要或二者联合的记忆，并在 WBench 上以低于全历史 KV 的延迟与峰值显存取得优于所评估记忆压缩基线、接近全历史 KV 的聚合质量。

## 摘要

> Interactive video world models must preserve a scene's appearance and spatial layout on revisits. This requires earlier visual information, but retaining the growing history as memory is increasingly costly. To reduce this cost, learned memory compression condenses long-range context into compact states but can lose fine detail and spatial consistency. Training-free history selection retains detailed observations, yet may discard information needed on a later revisit. These strategies offer complementary strengths: long-term summarization and detailed observation, respectively. However, combining them uniformly increases computational cost and can create competition for attention between overlapping representations of the same history. We therefore propose AptMem, an Adaptive Memory scheme that tailors each attention head's history using long-range summaries, visual detail, or both. In AptMem, the Summary Codec learns a compact key-value (KV) summary of long-range context, while the Exemplar Selector retains representative original KV entries for visual detail. At each attention computation, each head reads its assigned memory: exemplars, summaries, or both. To select the memory structure for each attention head, we also propose Response-based Head Allocation alongside Summary Codec training. For each head, we measure how exemplar-only, summary-only, and joint memory change its attention response relative to full history. These response errors and each memory form's KV storage guide candidate assignments, which we evaluate using whole-model response error and video quality while keeping the backbone frozen. On WBench, AptMem achieves higher aggregate quality than the evaluated memory-reduction baselines and comparable quality to full-history KV. Separate profiling shows lower latency and peak GPU memory than full-history KV. Our project page is https://aswhalefall.github.io/AptMem/

Q1: 这篇论文试图解决什么问题？

1. 问题场景：论文关注交互式视频世界模型的长程视觉记忆。模型在生成过程中不断看到新视角，相机离开某个房间或场景后，过一段时间还可能回到同一区域；此时模型必须恢复此前的场景外观、物体布局和空间关系，否则会出现回访漂移、物体消失、几何错乱或风格突变。摘要明确指出，这类模型要在回访时保持场景外观与空间布局，因此需要早期视觉信息。从 DiT 逐帧生成并维护 KV 历史这一设定看（合理推断），历史会随 rollout 持续增长，形成不断扩大的 KV cache，读取和存储成本随生成长度上升。
2. 两条现有路线的互补与失败模式：第一条是学习式记忆压缩，把长程上下文压成紧凑状态，优点是长期概括、存储可控，缺点是可能丢失细粒度视觉证据与空间一致性；第二条是训练无关的历史选择，保留原始 KV 条目或代表性观测，优点是细节真实，缺点是可能丢掉未来回访才需要的信息。论文把二者概括为“长程概括”与“细节观测”的互补需求，而不是简单的压缩率竞争。
3. 直接统一叠加为何不是免费：如果把摘要记忆与样本记忆在所有头、所有层统一供给，模型确实同时拥有两种表示，但存储和计算都会增加；更关键的是，同一段历史被两种表示重复编码，注意力会在重叠表示之间竞争，softmax 分配被稀释，既可能降低有效读取，也可能让无关表示占用预算。论文摘要明确把这一点列为统一组合的代价。
4. 核心问题可以拆成三层：第一，记忆形式问题——世界模型到底需要压缩摘要、原始细节，还是二者？第二，分配问题——不同注意力头是否应该读取不同记忆？第三，预算与评价问题——在给定 KV 存储预算下，如何选择每个头的记忆结构，并使全模型响应与视频质量尽量接近全历史 KV？论文的标题“What Memory Do World Models Need?”实际上把问题从“如何压缩”推进到“何种记忆被哪个计算单元需要”。
5. 隐含假设：其一，注意力头在功能上具有异质性，有的头更依赖全局布局，有的头更依赖局部纹理，因此逐头分配有意义；其二，在校准历史上测得的注意力响应误差，能够预测完整生成过程中的视频质量；其三，校准历史与测试场景的分布足够接近，固定分配可以跨 rollout 复用；其四，存储预算可以用 KV 字节数刻画，且与延迟、显存有稳定的单调关系。这些假设在论文中是否被充分验证，仅凭当前检索片段不能完全确认，需要回原文核对。
6. 评价难点与边界：视频世界模型的质量不是单一指标，几何一致性、感知质量、空间相似度、片段连续性之间可能互相牵制；论文片段已经显示 All E 与 All S 在不同指标上各有优势，说明“记忆形式”没有绝对优劣，存在指标间的张力。另一个边界是评测目前集中在 WBench 的导航场景与 14B 级骨干，是否能外推到其他世界模型、其他交互任务和更长回访间隔，证据仍有限。
7. 证据边界：当前可见片段覆盖了摘要、Introduction、部分方法、部分结果和案例，但没有完整实验表和所有消融数值；因此本文对具体机制和结论的复述会区分“论文明确支持”“合理推断”“推测”，不补造数据集、基线或数值。

Q2: 有哪些相关研究？

1. 交互式视频世界模型与 DiT 历史缓存：论文处在“生成式视频世界模型”这条线上，模型需要根据相机运动或交互动作生成连续视频，并在回访时保持场景一致。方法片段显示其骨干是 DiT 结构，生成过程中维护不断增长的 KV 历史；这与长视频生成中的 KV cache、自回归 rollout 和上下文扩展问题直接相关。论文的 Figure 2 把 full history KV 作为参照，说明其基本设定是：当前查询读取过去生成的键值对，历史越长，读取成本越高。
2. 学习式长程记忆压缩：相关研究把长程上下文压缩为紧凑状态，例如循环记忆、压缩 KV、摘要 token 或可学习的记忆槽。论文摘要将其概括为 learned memory compression，并指出其风险是丢失细粒度细节与空间一致性。AptMem 的 Summary Codec 属于这一路线，但它不是替代全部历史，而是与原始样本记忆并存，并按头分配。片段中出现的循环状态、初始槽、输入投影与解码共享等信息，说明该 codec 可能采用轻量循环式摘要结构；具体结构需回原文核对。
3. 训练无关的历史选择与 KV 稀疏化：另一条相关路线是直接保留原始 KV 中的代表性子集，或按重要性淘汰、检索历史条目。论文将其称为 training-free history selection，强调其保留真实细节的优势，以及在后续回访中可能丢信息的风险。Exemplar Selector 属于这一路线，但论文没有在可见片段中完整给出选择准则；可以确认的是它保留“representative original KV entries”，而不是学习生成新的 KV。
4. 注意力头异质性与自适应分配：论文的核心相关概念是 per-head memory。已有研究常观察到不同注意力头关注不同模式，例如局部纹理、全局布局、运动或对象；AptMem 把这种异质性用于记忆结构选择，而不是所有头共享同一种记忆。需要说明的是，论文是否引用了具体的“头功能分化”文献，当前片段没有显示；这里的“头异质性”是论文方法设计的直接前提，也是合理推断的相关背景。
5. 响应校准与蒸馏式分配：Response-based Head Allocation 与“用响应误差选择结构”的模型压缩、蒸馏和校准思路相关。论文对每个头比较 exemplar-only、summary-only、joint memory 与 full history 的注意力响应差异，再结合 KV 存储量做候选分配；这与逐层敏感度分析、结构化剪枝、混合精度分配有方法上的亲缘关系。片段中出现的 cg(E)−cg(S)、cg(ES)−cg(E) 校准图，说明作者用成对响应差异来判断某个头更适合哪种记忆。
6. 视频质量与记忆效率评测：相关评测通常同时看感知质量、时序一致性、几何/空间一致性和长程回访。论文使用 WBench 的 Navigation158 子集，片段提到五个维度，并出现 geometry、perceptual、spatial-similarity、segment continuity 等指标名；这说明作者试图把“记忆是否有效”拆成多个可观测维度，而不是只看 FVD 或单帧画质。片段还提到 Full KV、Relax Forcing、WorldKV 等对比项，其中 Relax Forcing 与 WorldKV 属于记忆缩减/长视频一致性基线，Full KV 是上界参照。
7. 与系统效率研究的交叉：论文不仅报告质量，还报告 381 帧生成时的延迟与峰值 GPU 显存；这与 KV cache 管理、长上下文推理系统、显存分层（GPU/CPU backing）等系统研究交叉。片段显示质量评测与效率剖析使用了不同的历史放置协议，这一点会影响对“延迟优势”的解读，属于相关实验设计问题。
8. 证据说明：论文的完整 Related Work 章节没有被检索到，以上按摘要、Introduction、方法片段和结果片段中出现的概念组织；具体引用清单、与 H2O/稀疏注意力/循环记忆等方法的逐项对比，需要回原文核对。

Q3: 论文如何解决这个问题？

1. 总体框架：AptMem 保持视频世界模型骨干冻结，只在注意力读取历史的方式上做文章。它把每个注意力头（或头组）的记忆分配定义为三种候选：E，即 exemplar 原始 KV 样本；S，即 summary 学习式紧凑 KV 摘要；ES，即二者联合。生成时每个头读取被分配的记忆，分配在生成过程中固定。这样做的目标不是让所有头都同时拥有全部记忆，而是在 KV 存储预算内，把“长程概括”和“细节证据”放到最需要它们的头上。
2. Summary Codec：学习长程上下文的紧凑 KV 摘要。摘要不是简单池化，而是可学习的键值表示；片段中出现“successive history bank updates train the codec to retain information for later queries”，说明 codec 通过连续历史库更新来学习保留未来查询所需的信息。片段还显示每组十个头共享投影参数，但保留头专属的初始槽和循环状态；输入投影与解码可能共享仿射变换。方法中出现带门控的注意力残差形式，S 与 ES 各自对应参数集合 θS 与 θES；这暗示摘要记忆通过门控注入注意力计算，而不是直接替换原始 KV。具体公式的完整含义需回原文核对。
3. Exemplar Selector：训练无关地保留代表性原始 KV 条目。它的作用是保留真实视觉证据，避免学习压缩造成的细节丢失。论文没有在可见片段中完整披露选择准则；可以确认的是它保留原始 KV，而不是生成新的键值。Exemplar 记忆的优点是空间布局和外观细节更可靠，缺点是如果选错或选少，未来回访需要的信息可能已被丢弃。
4. Response-based Head Allocation：这是把“每个头需要什么记忆”变成可计算分配问题的关键。作者在 calibration histories 上，对每个头比较三种候选记忆相对于 full history 的注意力响应误差：仅 E、仅 S、E 与 S 联合。片段中的 cg(E)−cg(S) 与 cg(ES)−cg(E) 是成对响应差异图，蓝色偏向目标模式、红色偏向来源模式；这说明作者不是只看绝对误差，也用相对差异来判断某个头更适合哪种记忆。候选分配同时受 KV 存储量约束，片段给出 CKV(m) ≤ BKV 的预算形式，其中 CKV 按字节计数。
5. 分配求解与全模型评估：单个头的响应误差只是局部代理，作者进一步用 whole-model response error 与 video quality 评估候选分配，并在骨干冻结的条件下选择最终分配。也就是说，流程大致是：训练 Summary Codec；固定 codec；在 calibration histories 上计算各头各候选的响应误差与存储代价；生成候选分配；用全模型响应误差和视频质量做验证；选定后固定用于生成。片段还提到“calibrated placement”比统一 All-E、All-S、All-ES 进一步提升几何与片段连续性，说明分配不是简单的逐头独立贪心，可能包含全局校准。
6. 为什么按头分配：论文的动机是避免统一叠加带来的存储、计算和注意力竞争。不同头对长程摘要与细节样本的敏感度不同，把两种表示都塞给所有头，会让同一段历史出现重复表示，softmax 在重叠项之间分配概率，反而降低有效读取。逐头分配允许一部分头只看摘要、一部分头只看样本、少数头同时看两者，从而在相同预算下更接近全历史响应。
7. 训练与推理的分离：Summary Codec 需要训练，Exemplar Selector 与分配选择不需要改骨干；训练完成后 codec 固定，分配也固定。这样的设计降低了部署时反复训练的成本，但也带来一个限制：分配不能根据当前场景或查询动态调整。片段中“Gradients through successive history bank updates”提示训练时梯度会穿过连续历史更新，说明 codec 的学习目标与“未来查询能否取到信息”有关，而不是只重建当前帧。
8. 代价模型：论文用 KV 字节数作为存储预算，同时报告延迟与峰值 GPU 显存。AptMem 的代价包括摘要 codec 的额外参数与前向、exemplar 的存储、以及分配校准的一次性成本；收益是避免全历史 KV 的持续读取。是否在所有序列长度上都占优，取决于摘要与样本的配比、硬件和实现；当前片段只能支持“在所剖析序列上低于全历史 KV”的结论。

Q4: 论文做了哪些实验？

1. 评测基准与模型：论文在 WBench 的 Navigation158 上评测，片段明确出现“158 navigation cases”“seed 42”和“14B LingBot-”这一被截断的骨干名。可以确认的是评测对象是交互式导航场景中的视频世界模型，任务是相机移动、离开、再回访时的场景保持。片段还出现 381 帧的生成剖析，说明作者既做质量评测，也做较长序列的效率剖析。
2. 对比方法：片段提到 Full KV、Relax Forcing、WorldKV，以及 All-E、All-S、All-ES 三种统一记忆分配。Full KV 是使用完整历史的参照上界；Relax Forcing 与 WorldKV 是记忆缩减/长视频一致性方向的基线；All-E、All-S、All-ES 是作者自己的消融，用来比较“所有头都用样本”“所有头都用摘要”“所有头都用联合”三种统一策略。论文摘要说 AptMem 的聚合质量高于所评估的记忆压缩基线，并与 full-history KV 可比。
3. 质量指标：片段提到 WBench Navigation158 的五个维度，并出现 geometry、perceptual、spatial-similarity、segment continuity 等指标。可以确认作者不是只看单一分数，而是把几何保持、感知质量、空间相似度和片段连续性分开报告。具体五个维度的完整名称、聚合方式与数值，当前证据不足，不能补造。
4. 统一分配的消融现象：片段明确说 All E better preserves geometry than All S，而 All S gives stronger perceptual and spatial-similarity scores；All ES improves segment continuity over either alone。也就是说，样本记忆更利于几何，摘要记忆更利于感知与空间相似度，联合记忆更利于片段连续性。作者的 calibrated placement 在此基础上进一步改善 geometry 与 segment 连续性。这个消融是理解论文主张的关键：两种记忆不是冗余，而是各有指标偏好。
5. 分配统计：片段出现“E: 782 S: 800 ES: 18”以及 E/S/ES mask 的描述。若这些数字对应头或头组的分配计数（需回原文确认统计口径），则说明绝大多数头只需要单一记忆形式，只有少数头需要联合记忆；这与“统一 ES 会增加竞争”的动机一致。该统计如果成立，是论文最有信息量的现象之一，但当前片段不足以确认计数单位。
6. 效率剖析：摘要说 AptMem 的延迟与峰值 GPU 显存低于 full-history KV；片段还出现“381-frame”以及“our implementation runs 1.41× as fast as...”的截断句。比较对象在片段中被截断，不能确定是相对 Full KV 还是某个基线，也不能确定硬件与批设置。可以确认的是作者做了独立 profiling，而不是只报告质量。
7. 评测协议的一个重要细节：片段说 quality evaluation uses lossless CPU backing for Full KV and Relax Forcing，而 WorldKV retrieves eight frames from a CPU archive；profiling 则把所有 retained history 放在 GPU 上。这意味着质量评测与效率剖析的历史放置策略不同，延迟/显存数字不能直接与质量评测中的实现细节混用。作者显然意识到这一点，但读者在比较不同方法的效率时需要回原文核对协议。
8. 定性案例：片段给出 Case 29“Temple courtyard: hall, trees, and guardian lion”，要求比较回访时的正面庙顶、两侧树木和右侧狮子；帧号包括 f1 turning away、f96 turnaround、f191 return。这个案例说明作者关注的是回访时的具体物体与布局是否保持，而不是只看整体画质。片段没有给出该案例的胜负结论，不能推断 AptMem 在该案例上一定更好。
9. 证据缺口：当前没有完整的实验表、没有各指标的具体数值、没有不同存储预算下的曲线、没有更多骨干或更多 benchmark 的结果。因此只能确认“作者报告了更优聚合质量与更低成本”，不能确认优势幅度、统计显著性和跨场景稳定性。

Q5: 发现了什么实验现象？

1. 互补性而非冗余性：最核心的实验现象是 All-E 与 All-S 在不同指标上各有优势。All-E 更好地保持几何，说明原始样本记忆对空间布局和结构证据更可靠；All-S 在感知质量与空间相似度上更强，说明学习摘要能提供更平滑、更整体的长程上下文。二者不是谁全面替代谁，而是对应不同的信息需求。
2. 联合记忆的收益集中在连续性：All-ES 相对 All-E 或 All-S 提升了 segment continuity，但没有证据表明它在所有指标上都最好。这提示“同时给两种记忆”主要改善片段之间的衔接，而不是无条件提升几何或感知。结合摘要中“统一叠加会增加计算并造成注意力竞争”的论述，可以合理推断：联合记忆的价值是局部的，应该只分配给需要的头。
3. 头级异质性是主要解释变量：校准图 cg(E)−cg(S) 与 cg(ES)−cg(E) 显示不同头对记忆形式的偏好方向不同，蓝色与红色分别偏向不同模式。若 E:782、S:800、ES:18 的计数确实对应头分配，则绝大多数头只需要一种记忆，只有极少数头需要联合；这会强烈支持“统一 ES 是浪费且可能有害”的论点。但该计数的统计单位与总头数当前不确定，需要回原文确认。
4. 校准分配带来额外收益：片段说 calibrated placement 在 All-ES 的基础上进一步改善 geometry 与 segment 连续性。这说明“按头分配”不只是节省存储，也能提升质量；可能的机制是减少了重叠表示之间的注意力竞争，让每个头读取更匹配的记忆。该现象是论文方法主张的关键证据，但当前片段没有给出提升幅度。
5. 指标之间存在张力：几何保持、感知质量、空间相似度、片段连续性不是同向指标。All-S 的感知/空间相似度更强但几何较弱；All-E 几何更强但感知较弱。AptMem 的目标不是在所有维度上碾压，而是在聚合质量上取得更好的折中。读者应关注论文是否报告了各维度的完整数值，以及聚合权重是否会影响结论。
6. 成本-质量前沿：AptMem 在聚合质量上优于所评估的记忆压缩基线，并与 full-history KV 可比；同时延迟与峰值显存低于 full-history KV。这呈现出一个“接近上界但更便宜”的前沿点。不过，“可比”不是“等同”，片段没有给出差距；而且效率剖析的协议与质量评测不同，不能把两个结论简单相乘。
7. 统一策略的失败模式：All-ES 在所有头都叠加两种记忆，理论上信息最全，但片段没有说它全面最优；结合注意力竞争的论述，可以推测统一 ES 的失败模式是：重复表示占用注意力预算、增加读取成本，且对不需要联合记忆的头造成干扰。这是一个“更多记忆不等于更好”的反直觉现象，值得在原文中核对消融数值。
8. 长序列回访的案例现象：Case 29 要求在回访时比较庙顶、树木和狮子，说明评测关注具体物体与空间关系的保持，而不是只看全局风格。片段没有给出该案例的对比结果；如果原文显示 AptMem 在回访帧上保持更多细节，那会是对“样本记忆保几何”的定性支持。
9. 效率现象的解读边界：1.41× 加速的句子被截断，比较对象不明；片段还显示质量评测使用 CPU backing、profiling 使用 GPU resident history。不同方法在 CPU/GPU 分层上的实现差异会显著影响延迟与峰值显存，因此效率结论应视为“在该实现与协议下”的结论，而不是硬件无关的定律。
10. 负结果与未验证项：当前片段没有报告 AptMem 失败的具体案例，也没有报告在更长回访、更多场景或更小骨干上的退化；这不等于不存在。相反，固定分配、校准分布偏移、摘要 codec 的细节丢失都是潜在的失败来源，应作为阅读原文时的核对重点。

Q6: 有什么可以进一步探索的点？

1. 从固定分配走向动态分配：AptMem 在当前生成过程中固定每个头的记忆结构。一个直接方向是根据当前查询、相机运动或场景不确定性，在线选择 E/S/ES，甚至按 token 或按层动态调整。难点是动态选择本身会引入额外计算与不稳定性，需要设计低开销的控制器。
2. 端到端学习分配策略：当前分配依赖校准响应误差与存储预算，属于两阶段流程。可以探索把分配决策与视频生成目标联合优化，或用可微松弛、强化学习、直通估计器来学习“哪个头需要哪种记忆”。需要解决的是全模型视频质量的非可微性与训练成本。
3. 改进响应代理：论文用注意力响应误差近似“记忆是否够用”。未来可以研究更贴近最终质量的代理，例如回访帧的几何误差、物体身份保持、光流一致性，或结合不确定性估计。也可以分析响应误差与视频质量之间的相关性，找出代理失效的头与场景。
4. 更强的摘要 codec：当前摘要 codec 是紧凑 KV 表示，仍有细节丢失风险。可以探索分层摘要、对象级记忆、3D/几何感知记忆、事件边界记忆，或把语义标签与视觉 KV 结合。关键问题是摘要容量如何在长程布局与局部纹理之间分配。
5. 跨层与跨头共享的预算优化：片段显示每组十个头共享投影但保留头专属状态。未来可以研究更细或更粗的共享粒度，把存储预算建模成全局优化问题，联合决定层间、头间、时间上的记忆分配。也可以引入非均匀预算，让关键层获得更多原始样本。
6. 与稀疏/线性注意力结合：AptMem 目前针对 KV 历史读取。若能结合稀疏注意力、线性注意力、状态空间模型或检索式记忆，可能进一步降低长序列成本。需要比较不同注意力机制下“样本 vs 摘要”的互补关系是否仍然成立。
7. 跨模型与跨基准泛化：当前证据集中在 WBench Navigation158 与 14B 级骨干。未来应在更多世界模型、更多交互任务（机器人导航、 embodied manipulation、游戏、科学仿真）和更长回访间隔上验证。尤其要测试校准场景与测试场景分布偏移时的退化。
8. 记忆的编辑、遗忘与不确定性：世界模型不仅需要记住，还需要忘记过时信息、处理遮挡与动态物体、避免错误记忆固化。可以研究可编辑记忆、置信度加权记忆、冲突检测与回滚机制。这对长时交互 agent 尤其重要。
9. 系统与硬件协同：论文报告了延迟与峰值显存，但 CPU/GPU 分层、批处理、并行生成都会影响结论。未来可以做硬件感知的分配，把 KV 存储预算、带宽、缓存层级纳入优化；也可以研究多请求共享记忆的调度。
10. 理论与评价方法：目前“为什么某些头需要摘要、某些头需要样本”仍主要是经验观察。未来可以分析头功能与记忆形式之间的因果关系，建立可预测的分配准则；同时需要更标准的长程回访 benchmark，报告多维度指标、置信区间与失败案例，避免单一聚合分数掩盖指标间张力。
11. 与 agent 和科学应用的连接：交互式世界模型的记忆机制可迁移到具身 agent 的场景记忆、任务记忆和科学仿真中的长时状态保持。一个开放问题是：视觉 KV 记忆、语义记忆、动作记忆应该如何分层组合，AptMem 的“按头分配”是否能扩展到多模态记忆。

Q7: 总结一下论文的主要内容

论文围绕一个看似简单但很关键的问题展开：交互式视频世界模型到底需要什么样的记忆？在相机离开又回到同一区域时，模型必须保持场景外观与空间布局，因此不能只依赖当前帧；但把所有历史都保留为 KV cache，会让存储与读取成本随生成长度持续增长。现有两条路线各有短板：学习式记忆压缩把长程上下文压成紧凑状态，能控制成本，却可能丢失细节与空间一致性；训练无关的历史选择保留原始观测，能保住细节，却可能丢掉未来回访才需要的信息。论文的出发点不是二选一，而是承认二者互补：长程摘要提供全局概括，原始样本提供细节证据。
论文进一步指出，把两种记忆统一供给所有注意力头并不是免费午餐。它增加存储与计算，而且同一段历史被两种表示重复编码，注意力会在重叠表示之间竞争，降低有效读取。于是论文提出 AptMem，把“记忆形式”变成每个注意力头可以独立选择的结构：E 为原始 KV 样本，S 为学习式紧凑 KV 摘要，ES 为二者联合。AptMem 由两个核心组件构成：Summary Codec 学习长程上下文的紧凑键值摘要，Exemplar Selector 训练无关地保留代表性原始 KV 条目；每次注意力计算时，每个头读取分配给自己的记忆。片段显示 codec 训练涉及连续历史库更新、门控注意力残差、以及每组十个头共享投影但保留头专属初始槽与循环状态；这些细节说明摘要不是简单池化，而是面向未来查询的可学习记忆。
关键挑战是：如何知道哪个头需要哪种记忆？论文提出 Response-based Head Allocation。它在校准历史上，对每个头比较仅 E、仅 S、E 与 S 联合相对于 full history 的注意力响应误差，得到类似 cg(E)−cg(S)、cg(ES)−cg(E) 的成对差异图；再结合各记忆形式的 KV 存储量，在预算 CKV(m) ≤ BKV 下生成候选分配。候选分配不是仅按局部误差贪心，而是用全模型响应误差与视频质量做进一步评估；骨干全程冻结，最终分配在生成时固定。这个设计把“记忆选择”从手工规则变成可校准的分配问题，同时避免训练整个视频模型。
实验主要在 WBench 的 Navigation158 上进行，包含 158 个导航案例，使用 14B 级 LingBot 骨干（片段中的模型名被截断），并报告五个质量维度。对比项包括 full-history KV、Relax Forcing、WorldKV，以及 All-E、All-S、All-ES 三种统一分配。结果方面，摘要明确说 AptMem 的聚合质量高于所评估的记忆压缩基线，并与 full-history KV 可比；独立剖析显示其延迟与峰值 GPU 显存低于 full-history KV。消融揭示了重要现象：All-E 比 All-S 更好地保持几何，All-S 在感知质量与空间相似度上更强，All-ES 相对二者提升片段连续性；calibrated placement 又在 All-ES 基础上改善几何与片段连续性。片段中 E:782、S:800、ES:18 的计数若对应头分配，则说明大多数头只需要单一记忆，只有少数头需要联合记忆，这与“统一叠加会造成竞争”的动机一致，但统计口径需回原文确认。
论文的贡献可以概括为：提出逐头记忆分配的问题形式；设计 Summary Codec 与 Exemplar Selector 两种互补记忆；提出基于响应误差与存储预算的分配方法；在 WBench 上给出质量与效率证据；并通过消融展示 E/S/ES 的指标偏好与联合记忆的局部价值。局限也很明显：分配是固定的，依赖校准分布；响应误差只是最终质量的代理；评测集中在单一基准与单一量级骨干；效率剖析与质量评测的历史放置协议不同；摘要 codec 仍可能丢细节；没有理论保证。整体上，这篇论文的价值不在于发明某个孤立的压缩模块，而在于把“世界模型需要何种记忆、由谁读取、在什么预算下读取”組織成一个可实验、可分配、可评估的问题。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与生成方向直接相关：论文讨论交互式视频世界模型的长程记忆、KV cache 压缩与回访一致性，属于长视频生成与世界模型的前沿问题。

## 基本信息

- 作者：Mingxuan Cui, Shihua Zhang, Haiquan Lu, Xinchao Wang
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.CV, cs.AI
- 日期：2026-12-08
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.13504v2`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 PDF 语义检索命中的摘要、Introduction、方法、结果与案例片段；对片段截断、统计口径和未出现的实验数值均作了显式标注，未据空白补造数据。
