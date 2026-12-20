---
user_id: "cheng tan"
paper_id: 24865
arxiv_id: "2612.22238v1"
title: "Sumeru-4B: Pushing the Frontier of Scientific Reasoning at 4B Scale"
publish_date: "2026-12-14"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.22238v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.22238v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-19T22:59:53"
---
# Sumeru-4B: Pushing the Frontier of Scientific Reasoning at 4B Scale

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：scientific reasoning · compact language models · on-policy distillation · entropy regularization

## 一句话总结

Sumeru-4B 是一个 4B 稠密科学推理模型：它把数学证明 SFT 得到的低熵模型冻结为教师，用带 top-k-plus-tail 熵正则的 on-policy distillation（ER-OPD）将证明推理先验回灌到基座以保留后续 RL 探索所需的预测不确定性，再从共享初始化训练数学、物理、化生和科学编程四个领域 RL 教师，并通过按教师经验强项配对 prompt 的 MOPD 合并为统一模型，在多个科学和通用推理基准上超过九个紧凑基线。

## 摘要

> Frontier scientific reasoning in large language models (LLMs) remains concentrated in models with more than ten billion parameters, while compact models struggle with long-chain deduction and cross-disciplinary problem solving. Standard post-training pipelines that combine supervised fine-tuning (SFT), domain-specific reinforcement learning (RL), and multi-teacher on-policy distillation (MOPD) face two obstacles when scaled down to compact LLMs: 1) enhancing complex reasoning capability with SFT sharply concentrates the output distribution and limits subsequent RL exploration; 2) MOPD with domain-specialized teachers harms other disciplines. Considering these bottlenecks, we present Sumeru-4B, a 4B model trained to push the upper bound of compact scientific reasoning. We obtain the proof-SFT model by fine-tuning on mathematical proofs. Instead of starting RL from this low-entropy model, we freeze it as a teacher and redistill it into the base model through entropy-regularized on-policy distillation (ER-OPD). ER-OPD regularizes the student's top-k-plus-tail entropy and transfers rigorous deductive behaviors while retaining predictive uncertainty for downstream exploration. From the shared initialization, we specialize mathematics, physics, chemistry-biology, and scientific-coding teachers at the 4B scale using domain-specific RL, which leaves all disciplines with a common architecture and vocabulary. When consolidating these teachers with MOPD, we pair each teacher with prompts matched to its empirical strengths to combine their complementary expertise while limiting the transfer of off-domain weaknesses.

Q1: 这篇论文试图解决什么问题？

1. 核心问题：论文试图回答，能否在 4B 参数量级上把科学推理推到接近甚至超过更大模型的上界，尤其是需要长链演绎、多步计算和跨学科知识整合的奥林匹克级/研究级问题，而不是只做单学科短程问答。
2. 应用场景约束：作者强调科学研究工作流会反复调用模型检查推导、验证计算、调试科学代码，因此需要低延迟、低单次成本和可本地部署；当算力有限或数据不能外送时，紧凑模型比大模型更有吸引力。
3. 现状差距：在 FrontierScience-Olympiad 上，Qwen3.5-4B 只有 42.0%，VibeThinker-3B 为 38.0%，DASD-4B-Thinking 为 34.0%，均未解决一半以上问题；作者据此论证当前紧凑模型在跨学科长链科学推理上仍有明显空档。
4. 后训练瓶颈一：SFT 在数学证明等强推理数据上能提升能力，但会急剧集中输出分布、压低熵；若直接从这个低熵模型启动领域 RL，后续探索空间受限，容易早熟收敛。
5. 后训练瓶颈二：MOPD 用多个领域专门化教师合并能力时，教师在自己领域外的弱行为会迁移给学生，造成“修一门、伤一门”的跨学科干扰；同时，教师在一个领域内的平均分可能掩盖它对具体题目的强项和弱项，简单按领域分配教师会错配。
6. 关键张力：论文要同时满足“严格演绎/可验证推理”与“保留探索不确定性”、“领域专门化”与“跨领域通用性”、“4B 低成本”与“前沿科学推理上界”三组冲突。其隐含假设包括：熵可以作为后续探索能力的有效代理；证明 SFT 的演绎先验可被蒸馏；按经验强项做 prompt-教师配对能泛化到未见问题；以及在无工具、无检索条件下测得的分数能代表科学推理能力。
7. 证据边界：提供的片段支持上述问题设定和两个瓶颈，但没有给出完整 Related Work 或数据污染分析；因此“前沿能力集中在 >10B”是论文的领域判断，而非本文独立验证的结论。

Q2: 有哪些相关研究？

1. 大型科学推理模型：引言把 P1、P1-VL、Intern-S1-Pro、Agents-A1、Sage-A1.5 等列为代表，称其已从数学/物理奥赛金牌水平扩展到开放数学和理论物理研究问题；这些能力仍集中在十亿级以上、尤其是百亿级大模型。
2. 紧凑模型基线：论文对比 Qwen3.5-2B、Qwen3.5-4B、MiniCPM5-2B、Spark-X2.5-4B、gemma-4-E2B-it、gemma-4-E4B-it、VibeThinker-3B、DASD-4B-Thinking、Ministral-3-3B-R 等九个紧凑模型，并指出它们在前沿科学基准上仍有明显不足；其中 Qwen3.5-4B 作为本文基座。
3. 后训练与蒸馏传统：相关工作围绕 SFT、领域 RL、on-policy distillation（OPD）和多教师 OPD（MOPD）展开；片段还提到 GOPD（按 KL 正则调整教师奖励）、EOPD（在教师熵高的前缀上增加 forward-KL 监督）以及教师软化（temperature 1+β）等变体。本文的 ER-OPD 与这些方法处于同一方法谱系，但强调同时对 top-k 主桶和 tail 桶做熵正则，以兼顾演绎迁移与探索不确定性。
4. 科学评测生态：论文使用 FrontierScience-Olympiad、FrontierScience-Research、Humanity’s Last Exam（HLE）、13 场 HiPhO 考试均值、IMO-ProofBench、AIME 2025、AMO-Bench、SciCode 等科学/数学基准，并用 ZebraLogic、BBEH Mini、FinanceReasoning Hard、MedXpertQA、MuSR、LEXam 等六个更广泛推理基准检验迁移。
5. 本文定位：与单纯扩大参数或只做领域 RL 的路线不同，Sumeru-4B 把“证明先验注入”和“领域专家合并”拆成两个阶段：ER-OPD 解决 SFT 后的熵坍缩，强项匹配的 MOPD 解决多教师合并时的跨领域干扰。片段未提供完整 Related Work 章节，以上按 Introduction、Method 和 Results 中出现的引用与基线归纳；具体引用编号和作者对相邻工作的批评需回原文核对。

Q3: 论文如何解决这个问题？

1. 基座与证明教师：以 Qwen3.5-4B 为基座，先在数学证明数据上做 SFT，得到 proof-SFT 模型。这个模型推理强但熵低，论文不把它直接作为 RL 起点，而是冻结为教师。
2. ER-OPD：从基座学生出发，在 on-policy 采样上向证明教师蒸馏；损失中对学生 top-k 主桶和 tail 桶的熵做正则，β 控制正则强度。其目标是双重的：既传递证明教师的严格演绎行为，又保留学生的预测不确定性，为后续领域 RL 留出探索空间。片段还给出一个理论观察：在固定前缀优化下，把教师软化到温度 1+β 与 ER-OPD 在 loss scaling 后具有相同初始梯度，但在冻结 advantage 时两者行为不同，说明 ER-OPD 不只是简单的温度缩放。
3. 共享初始化与领域教师：ER-OPD 后的学生作为共享初始化，分别做数学、物理、化生（chemistry-biology）和科学编程（scientific-coding）四个领域的 RL，得到四个 4B 教师。它们共享同一架构和词表，便于后续概率层面的蒸馏，不需要跨 tokenizer 对齐。化生教师使用内部化生语料上的 rubric-based RL：题目带参考答案和 10 分制单准则或分析型 rubric，语料还用 π_exp 过滤（片段未解释 π_exp 的完整定义）。
4. MOPD 合并：用多教师 on-policy distillation 把这些教师合并回一个学生。关键不是简单按领域分配教师，而是先测量教师在具体问题上的经验强项，再把 prompt 配对到更擅长的教师；这样组合互补专长，同时减少教师域外弱行为向学生迁移。片段提到 Vanilla MOPD 直接使用分配教师的 OPD advantage，RelativeADV 按教师对 advantage 重加权等变体；论文结论是“匹配 prompt 到教师强项”比“切换蒸馏目标”带来更大收益。
5. 设计逻辑：整条管线把“证明先验注入”和“领域能力扩展”解耦：先用 ER-OPD 解决 SFT 熵坍缩，再用领域 RL 建立专家，最后用强项匹配的 MOPD 解决专家合并冲突。最终产物是单一稠密 4B 模型，而不是 MoE 或多模型路由。

Q4: 论文做了哪些实验？

1. 评测范围：论文报告 8 个科学基准与 6 个更广泛推理基准。科学侧包括 FrontierScience-Olympiad、FrontierScience-Research、Humanity’s Last Exam（HLE）、13 场 HiPhO 考试平均分、IMO-ProofBench、AIME 2025、AMO-Bench 和 SciCode；更广泛推理侧包括 ZebraLogic、BBEH Mini、FinanceReasoning Hard、MedXpertQA、MuSR、LEXam。
2. 对比模型：作者重新评测全部基线，包括 7 个 8B 到 40B 的较大参考模型，以及 9 个紧凑模型（Qwen3.5-2B、Qwen3.5-4B、MiniCPM5-2B、Spark-X2.5-4B、gemma-4-E2B-it、gemma-4-E4B-it、VibeThinker-3B、DASD-4B-Thinking、Ministral-3-3B-R）。
3. 解码协议：每个问题生成 4 个回答，无工具、无检索，按 avg@4 聚合；默认 top-p 0.95、温度 0.6，默认生成上限 250,000 token（受模型上下文窗口限制）；HLE 使用温度 1.0 和 240,000 token 上限；SciCode 每步 250,000 token，用单元测试评估 65 道题的 288 个步骤。
4. ER-OPD 消融：比较 Standard OPD 与 ER-OPD 在 β∈{0.05,0.1,0.5} 下训练 400 个优化器更新的表现，每个设置一次训练；Figure 7 报告四个评测套件的均值，对归一化 HiPhO 分数、各 FrontierScience track 准确率和 HLE 子集准确率等权，并在每个 checkpoint 做四次解码重复；训练面板同时记录 top-20 token 与 tail 桶的学生熵以及熵正则前的 OPD 损失。
5. 规模与替代目标：在 4B 和 35B 两个规模上比较 ER-OPD 与 Standard OPD 的证明先验迁移；Figure 10 进一步比较 Standard OPD、ER-OPD（β=0.5）、GOPD 和 EOPD 等目标（片段中 Figure 10 的完整结果被截断）。
6. MOPD 开发实验：作者构造教师-prompt 配对，做四组开发运行；所有运行使用相同四个教师并从 π_exp 起步。Vanilla MOPD 直接使用被分配教师的 OPD advantage，RelativeADV 按教师重加权 advantage；结论强调按教师经验强项匹配 prompt 比切换蒸馏目标更有效。
7. 教师对比：结果部分把 Sumeru-4B 与“五个教师”比较，并指出三数学基准、FrontierScience-Research、SciCode 和 HLE 上不同教师各有领先；片段未给出五个教师的完整清单，也未给出所有核心科学基准的 Sumeru-4B 精确数值。片段还出现“18.28 for Muse-Glimmer-30B”，但未标明对应基准，无法可靠归属，需回原文核对。

Q5: 发现了什么实验现象？

1. ER-OPD 同时抬升熵与准确率：片段显示，在证明先验迁移实验中，综合推理准确率从 25.29% 升到 29.19%（4B），从 29.37% 升到 31.60%（35B）；最后 50 个更新窗口内，平均学生熵从 0.190 升到 0.512 nats（4B），从 0.126 升到 0.288 nats（35B）。这与“ER-OPD 保留更多预测不确定性、避免 SFT 后分布坍缩”的动机一致。
2. 机制不是简单温度软化：片段指出，在固定前缀优化下，教师温度软化为 1+β 与 ER-OPD 在 loss scaling 后初始梯度相同，但在冻结 advantage 后行为不同；这提示 ER-OPD 的收益可能来自对 advantage/熵的联合处理，而不只是把教师分布变软。
3. 领域教师出现清晰的专长分化：三个数学基准上数学教师表现最好；FrontierScience-Research 上化生教师最强；SciCode 上科学编程教师领先；HLE 上 π_exp（片段称 self-teacher）领先。Sumeru-4B 合并后在 FrontierScience-Olympiad 上追平物理教师、在 SciCode 上超过编码教师，说明合并并非简单平均，而能部分组合专长。
4. 合并策略的对比揭示“路由比目标更重要”：先测量教师在单题层面的强项、再把 prompt 匹配给更擅长的教师，比 Vanilla MOPD 直接按领域分配教师或切换蒸馏目标带来更大收益；原因是教师的领域平均分掩盖了具体问题上的强弱差异，且域外弱行为会随蒸馏迁移。
5. 总体科学结果：13 场 HiPhO 平均分从 31.00 提升到 34.60，超过 Qwen3.5-9B 的 31.30；数学上最大增益出现在 AMO-Bench 和 IMO-ProofBench。片段没有给出 Sumeru-4B 在 FrontierScience-Olympiad 上的精确数值，只称其匹配物理教师。
6. 更广泛推理基准的增益不均：相对 Qwen3.5-4B，ZebraLogic 从 79.06 升到 96.25（+17.19），BBEH Mini 从 34.35 升到 48.21（+13.86），提升最大；FinanceReasoning Hard 从 78.38 升到 82.23（+3.85），MedXpertQA 从 30.18 升到 32.11（+1.93），MuSR 从 63.07 升到 64.54（+1.47），LEXam 从 50.87 升到 52.30（+1.43），增益较小。合理推断是逻辑约束和广泛推理任务更受益于证明式长链推理，而金融、医学、常识、法律基准与训练分布距离更远或接近饱和；这需要原论文的分任务分析确认。
7. 张力与负结果：HLE 上 self-teacher π_exp 领先，说明合并模型并非在所有维度都超过教师，跨领域 consolidation 仍存在“通用性—专长”权衡；此外，论文以低延迟为动机，但评测允许最高 250k token 生成预算，片段未报告实际延迟或平均 token 消耗，低延迟优势不能仅由基准分数推出。

Q6: 有什么可以进一步探索的点？

1. 论文结论明确提出的下一步：把“推导预测—实现模拟—将数值结果与推导 reconciled”放在同一研究问题中联合评测，而不是分开测数学、物理、代码和 HLE；这指向长程、多阶段科学工作流。
2. 工具与检索增强：当前评测无工具、无检索，未来可测试模型在科学计算工具、代码执行器、文献检索和外部仿真器中的表现，以及 ER-OPD 保留的熵是否转化为更好的工具调用探索。
3. 更严格的统计与污染审计：ER-OPD 的 β 消融每个设置只训练一次，片段未显示多次种子方差；未来应报告多种子、置信区间、judge 敏感性和训练/评测数据重叠检查。
4. 熵正则的理论与校准：需要验证“更高学生熵”是否真的提高 pass@k/探索成功率，而非只提高输出多样性；还应研究 β 自适应、top-k 与 tail 桶的权重、以及熵与校准误差、幻觉率之间的关系。
5. 教师-提示路由的泛化：按经验强项配对 prompt 目前依赖开发集测量；未来可研究学习式路由器、不确定性感知路由、跨更多领域扩展，以及如何避免路由过拟合开发集或迁移教师域外弱点。
6. 领域教师与数据构建：化生教师依赖内部语料与 10 分制 rubric，未来可研究 rubric 自动生成与验证、跨机构数据可复现性、以及 rubric-based RL 在其他实验科学领域的迁移。
7. 规模与模型族：片段已在 4B 和 35B 上验证 ER-OPD，未来可扩展到更大规模、MoE、不同基座模型族和其他 tokenizer，检验“证明先验回灌”是否普遍成立。
8. 合并税与通用能力保持：HLE 上 self-teacher 领先提示 consolidation 可能损失部分通用知识；未来可研究在 MOPD 中加入通用自教师、回放数据或正则项，减少跨领域合并的负迁移。
9. 部署与 agent 场景：论文动机强调低延迟、本地部署和反复调用，但片段未报告延迟、吞吐、显存和平均生成长度；未来应在真实 scientific agent 循环中测量端到端成本，并研究长思考预算下的早停策略。
10. 跨领域与开放研究问题：当前基准仍以竞赛题和选择题/短答题为主，未来应在开放数学、理论物理、化学发现和生物信息学任务上评估；这些任务更依赖假设生成、实验设计和失败恢复，可能与现有 benchmark 排序不一致。

Q7: 总结一下论文的主要内容

一、研究问题与动机：论文从“前沿科学推理仍集中在百亿参数以上模型”切入，指出 4B 级紧凑模型在长链演绎和跨学科问题上明显落后；但科学研究工作流会反复调用模型检查推导、验证计算、调试科学代码，需要低延迟、低单次成本和本地部署能力，因此紧凑模型的技术上界本身值得推进。作者给出的现状证据是：在 FrontierScience-Olympiad 上，Qwen3.5-4B 仅 42.0%，VibeThinker-3B 为 38.0%，DASD-4B-Thinking 为 34.0%。
二、两个后训练瓶颈：第一，标准管线先用 SFT 建立推理先验，但强推理数据会让输出分布急剧集中、熵下降，随后从低熵模型启动领域 RL 时探索受限；第二，用领域专门化教师做多教师 on-policy distillation（MOPD）时，教师的域外弱行为会迁移给学生，损害其他学科。论文还指出，教师在一个领域内的平均分可能掩盖它对具体题目的强项，因此简单按领域分配教师并不够。
三、方法主线：作者先对数学证明做 SFT，得到推理强但低熵的 proof-SFT 模型；不直接在这个模型上做 RL，而是把它冻结为教师，从 Qwen3.5-4B 基座出发做 entropy-regularized on-policy distillation（ER-OPD）。ER-OPD 在学生 on-policy 采样上同时做教师蒸馏和对 top-k 主桶、tail 桶的熵正则，目标是在传递严格演绎行为的同时保留预测不确定性。ER-OPD 后的学生作为共享初始化，分别训练数学、物理、化生和科学编程四个 4B 领域 RL 教师；四个教师共享架构和词表。化生教师使用内部化生语料上的 rubric-based RL，每题带参考答案和 10 分制单准则或分析型 rubric，语料用 π_exp 过滤。最后，作者用 MOPD 把这些教师合并成一个稠密 4B 学生，并在合并前测量教师对具体问题的经验强项，把 prompt 匹配给更擅长的教师，以组合互补专长、限制域外弱点迁移。
四、实验主线：评测覆盖 8 个科学基准（FrontierScience-Olympiad、FrontierScience-Research、HLE、13 场 HiPhO 均值、IMO-ProofBench、AIME 2025、AMO-Bench、SciCode）和 6 个更广泛推理基准（ZebraLogic、BBEH Mini、FinanceReasoning Hard、MedXpertQA、MuSR、LEXam）。对比对象包括 7 个 8B–40B 较大模型和 9 个紧凑基线；所有模型无工具、无检索，每题生成 4 个回答取 avg@4，默认 top-p 0.95、温度 0.6、250k token 生成上限，HLE 用温度 1.0 和 240k token，SciCode 用单元测试评估 288 个步骤。核心消融比较 Standard OPD 与 ER-OPD 在 β∈{0.05,0.1,0.5}、400 个更新下的表现，并在 4B 与 35B 两个规模验证证明先验迁移；合并侧比较 Vanilla MOPD、RelativeADV 与按教师强项匹配 prompt 等策略。
五、主要结果：Sumeru-4B 在 13 场 HiPhO 上把平均分从 31.00 提升到 34.60，超过 Qwen3.5-9B 的 31.30；数学增益集中在 AMO-Bench 和 IMO-ProofBench；在 FrontierScience-Olympiad 上追平物理教师，在 SciCode 上超过科学编程教师。更广泛推理侧，相对 Qwen3.5-4B，ZebraLogic 79.06→96.25、BBEH Mini 34.35→48.21 提升最大，FinanceReasoning Hard 78.38→82.23、MedXpertQA 30.18→32.11、MuSR 63.07→64.54、LEXam 50.87→52.30 提升较小。结论称同一个 checkpoint 在 8 个科学和 6 个更广泛推理基准上优于全部九个紧凑基线。
六、机制与张力：ER-OPD 在 4B 上把综合推理准确率从 25.29% 提升到 29.19%，在 35B 上从 29.37% 提升到 31.60%；最后 50 个更新窗口内，平均学生熵从 0.190 升到 0.512 nats（4B），从 0.126 升到 0.288 nats（35B）。这说明“保留熵”与“提升推理”可以同时发生。合并实验的核心观察是：匹配 prompt 到教师经验强项比切换蒸馏目标更有效，说明教师路由和 prompt 分配是 MOPD 的关键变量。但 HLE 上 self-teacher π_exp 领先，说明合并模型并非在所有维度都超过教师；且论文以低延迟为动机，却使用最高 250k token 的评测预算，实际延迟与平均成本在片段中未报告。
七、证据缺口：提供的片段没有给出 Sumeru-4B 在 FrontierScience-Olympiad、HLE、SciCode 等基准上的全部精确数字，也没有完整说明“五个教师”的构成、π_exp 与 proof-SFT 教师的命名关系，以及 β 消融的多次运行方差；这些地方需要回原文核对。总体而言，论文的主线是“用 ER-OPD 解决 SFT 熵坍缩，用领域 RL 建立专家，用强项匹配的 MOPD 合并专家”，并在 4B 规模上用多基准评测支撑这一路线。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：AI for Science：论文直接研究 4B 紧凑模型的跨学科科学推理，覆盖 FrontierScience、HiPhO、IMO-ProofBench、SciCode 和 HLE，和 AI-for-Science 方向高度相关。

## 基本信息

- 作者：Shengji Tang, Haonan He, Yichen Jiang, Weihao Lin, Fangchen Yu, Wenlong Zhang, Shufei Zhang, Wanli Ouyang, Bo Zhang, Peng Ye
- 机构：未提供
- 来源：arxiv
- 主题/分类：cs.LG, cs.AI
- 日期：2026-12-14
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.22238v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了提供的 PDF 语义检索片段（Introduction/Method/Results/Conclusion）并用其校正 heuristic_draft；由于片段存在断行和上下文缺口，若干数值、教师命名和图表结论已标注需回原文核对。
