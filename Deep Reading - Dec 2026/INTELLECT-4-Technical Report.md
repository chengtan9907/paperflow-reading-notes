---
user_id: "cheng tan"
paper_id: 25518
arxiv_id: "2612.35428v2"
title: "INTELLECT-4: Technical Report"
institution: "Prime Intellect（作者署名；元数据未提供更细机构）"
publish_date: "2026-12-21"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.35428v2.pdf"
pdf_url: "https://arxiv.org/pdf/2612.35428v2"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-26T14:30:14"
---
# INTELLECT-4: Technical Report

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：agentic post-training · mixture-of-experts · asynchronous reinforcement learning · recursive language model

## 一句话总结

INTELLECT-4 是从 DeepSeek-V4-Flash-Base 后训练得到的 284B 总参数/13B 激活参数 MoE 智能体模型，在统一的数据生成、SFT、异步 RL 与评测栈上训练，并以原生递归语言模型（RLM）方式运行于 prime-agent，从而在 14 个 agentic 基准上以 13/14 优于同基座对照并在成本-通过率前沿上取得领先。

## 摘要

> How well open-weight models handle long-running agentic work depends on co-designing post-training data, environments, agent harnesses, and reinforcement learning (RL) infrastructure. We present INTELLECT-4, a 284B-parameter Mixture-of-Experts model post-trained from DeepSeek-V4-Flash-Base on a single unified stack spanning data generation, supervised fine-tuning, asynchronous RL (1,130 steps, 9.5 days on 456 B200 GPUs), and evaluation. We open-source the model weights on Hugging Face alongside the core stack: prime-rl, verifiers, and prime-agent. We train INTELLECT-4 in prime-agent, so it operates natively as a recursive language model (RLM): writing Python in a persistent kernel, calling tools from code, compacting context beyond the context window, and delegating subtasks to sub-agents. Across 14 agentic benchmarks covering coding, knowledge work, and frontier environments, INTELLECT-4 outperforms DeepSeek-V4-Flash-0731 (post-trained from the same base model) on 13 of 14 suites, ranks first overall and on seven individual suites among six evaluated open-weight models, and defines the overall score-versus-inference-cost Pareto frontier. In cross-harness evaluations holding INTELLECT-4 weights fixed, model-harness co-training pays off directly: running natively as an RLM inside prime-agent places INTELLECT-4 at the top of the pass-rate versus cost frontier over external harnesses.

Q1: 这篇论文试图解决什么问题？

论文试图解决的不是单一 benchmark 提升，而是“开放权重模型如何可靠完成长时程智能体工作”这一系统问题。可拆为八层：（1）后训练系统不透明：开放权重模型增多，但产生这些权重的数据管线、verifier、环境、RL 基础设施与 agent harness 通常不开放，导致 agentic post-training 难以复现；作者将 INTELLECT-4 定位为“权重 + 技术栈”的开放发布。（2）组件协同问题：论文认为 agentic capabilities 主要来自 post-training，而长时程任务需要 realistic tasks、reliable verifiers、effective execution harness 与能支撑长 rollout 的 RL infrastructure 四者配合，单点优化不足以解决。（3）模型-harness 失配：传统 chat/completion 训练与长时程 agent 工作不匹配；模型需要原生 RLM 能力，包括在持久 Python kernel 中写代码、从代码调用工具、压缩超出上下文窗口的历史、把子任务委派给子 agent。（4）大规模异步 RL 的工程问题：如何在约 21,400 个可验证任务、超过 20,000 个并发 rollout、1M 上下文与 456 块 B200 的资源条件下维持吞吐、控制过载并完成 1,130 步训练。（5）多 reasoning effort 与 token 经济：同一模型需支持 low/high/max 三档 effort；若在一个 RL run 中训练三档，奖励必须表达“一个 token 在各 effort 下值多少”，并让短解在 low 比在 max 更有价值，这带来 effort 间干扰与奖励塑形难题。（6）跨 harness 归因与成本：需要固定模型权重比较原生 harness 与外部 harness，区分模型能力、harness 效应与推理成本，而不是只在单一 harness 上报告分数。（7）安全与工具执行：长时程 agent 会读取工具输出、执行代码与调用外部环境，需评估 prompt injection、攻击成功率与任务效用之间的权衡。（8）隐含假设与边界：14 个 benchmark 是否代表真实长时程工作、verifier 是否可靠、环境是否真实、评测协议是否公平、模型-harness 协同是否可迁移到外部 harness，都是论文需要成立但片段中未完全展开的前提。论文的难点因此集中在长 rollout 稳定性、verifier 可扩展性、任务饱和/未解任务动态、奖励黑客、上下文压缩质量、子代理协调、并发吞吐与成本控制。

Q2: 有哪些相关研究？

提供的 sections 未包含完整 Related Work；以下根据 Introduction、Results、Figure 2 与 References 片段归类，属合理推断，具体引用脉络需回原文核对。（1）开放权重智能体模型与后训练透明度：INTELLECT-4 是 INTELLECT 系列 [39,78,79] 的第四代，基座为 DeepSeek-V4-Flash-Base [23]；作者指出许多开放权重模型的后训练系统与数据管线仍为专有 [23,81,45,29,71,69,97,82,63]，并以开放 prime-rl、verifiers、prime-agent 作为差异化贡献。对照模型包括 GLM-5.3 Flash [30]、DeepSeek-V4-Flash-0731 [23]、Inkling 2 Small [96]、Inkling 2 Mini [95] 与 Beam 1.0 [82]。（2）可验证环境与 agentic RL：论文围绕 verifiable agentic tasks、verifiers environments、Prime Sandboxes 与异步 RL 构建训练闭环；任务覆盖软件工程、终端、知识工作、企业运营、经济与 frontier 环境，benchmark 包括 DeepSWE 1.1、SWE-sweep、ProgramBench、Terminal-Bench 2.1、AutomationBench、PI-AutomationBench、EnterpriseOps-Gym、APEX-Agents、GDP.pdf、PI-OfficeQA、HLE-Diamond、RuneScapeBench 等。片段还提到 verifier 设计、任务有效性、奖励质量与一次性过滤，说明数据/验证器质量被视为核心变量。（3）Harness 与递归语言模型：prime-agent 与 nano-rlm 是作者栈的一部分；RLM 被描述为在持久 Python kernel 中写代码、从代码调用工具、压缩上下文、委派子任务。相关思想可放在“agent harness 与模型共同训练”的脉络中，而不是单纯 prompt 工程。（4）推理 effort 与长度控制：片段提到已有工作用 RL 让推理模型“spend”更多或更少 token，以及作者在一个 RL run 中同时训练 low/high/max 三档 effort，并用 token penalty 表达不同 effort 下 token 的价值；具体引用与公式被截断。（5）长时程评测与安全：14 个 agentic benchmark 覆盖 coding、knowledge work、search 与 frontier 环境；安全评测使用 AgentDojo [18]（在工具输出中嵌入 prompt injection）、Agent-SafetyBench [106] 与 ToolEmu [85]（模拟环境中的安全工具执行）。片段还提到 Prime Agent at max reasoning effort 与 GLM-5.3 Flash judge，说明安全/评测协议包含模型裁判。（6）自主 AI 研究：Introduction 片段提到 LLM agents 可从想法到实验自主开展研究，并对开放式研究任务使用 soft verification；这使论文与 autonomous AI research、开放式任务验证和 ai-for-science 方向产生联系。

Q3: 论文如何解决这个问题？

论文的总体思路是把数据、环境、harness、RL 与评测放入同一栈共同设计，而不是在单一后训练算法上做增量。具体包括：（1）模型与基座：INTELLECT-4 为 284B 总参数、13B 激活参数的 MoE，从 DeepSeek-V4-Flash-Base 后训练，支持 1M token 上下文与 low/high/max 三档 reasoning effort；这使同一权重可服务不同推理预算。（2）Data Factory：Figure 2 将其描述为“build tasks, filters traces”，即生成 SFT 轨迹与 RL 任务并做过滤。片段显示数据管线优先保证任务有效性与奖励/验证器质量；采用一次性过滤，同时作者意识到策略提升后原困难任务会饱和、原未解任务可能变得可解。终端任务约 3,300 个；数据清理包括过滤坏掉或过严的测试、丢弃预装包或构建缓存会在仓库外泄露 ground truth 的容器镜像；对开放式研究任务使用 soft verification。（3）SFT：在 136B tokens 上做监督微调，为后续 RL 提供初始策略与 agent 行为格式。（4）异步 RL：在约 21,400 个可验证 agentic 任务上训练，支持超过 20,000 个并发 rollout，共 1,130 步、9.5 天、456 块 B200 GPU。片段提到一个 RL run 同时训练三档 reasoning effort，奖励需说明 token 在各 effort 下的价值，并让短解在 low 比在 max 更有价值；该 token penalty 的具体公式在提供的 sections 中缺失。（5）prime-agent 与原生 RLM：模型在 prime-agent 中训练，因此运行时可直接写 Python、在持久 kernel 中保持状态、从代码调用工具、压缩超出上下文窗口的历史、把子任务委派给子 agent。片段中可见 role-based chat completions renderer、<|environment|> 通道、system/tools 字段，以及“You are a research agent. Tools: bash, search”一类系统提示，说明 agent 协议被显式纳入输入结构。（6）RL 基础设施：采用分离式 prefill/decode，13 个 prefill 节点与 20 个 decode 节点，共 264 GPU；并发控制器根据吞吐变化调整并发上限，片段可见“吞吐下降幅度小于相对缩减的 30% 时下调步长，否则回到基线并用更小步长”以及“队列占比超过 15% 时降低上限”等过载控制逻辑。Table 1 还报告逐项加入优化后的每 GPU 吞吐，但片段单位被截断。（7）推理 effort 与成本：三档 effort 在同一 RL run 中训练，配合 token 价值塑形与推理成本评测，目标是形成 score-vs-inference-cost 的 Pareto 前沿。（8）评测与开放：14 个 agentic benchmark、五个开放权重对照、跨 harness 固定权重评测、安全评测；作者开源模型权重与 prime-rl、verifiers、prime-agent 核心栈。需要说明：提供的 sections 中 method 为空，上述细节来自摘要、Introduction、Results、Figure 2 与 References 片段；完整 RL 算法、奖励公式、任务配比、超参与 verifier 实现仍需回原文核对。

Q4: 论文做了哪些实验？

论文在 14 个 agentic benchmark 上评测，覆盖软件工程、知识工作、搜索与长时程 frontier 任务；片段中可见的 suite 包括 DeepSWE 1.1、SWE-sweep、ProgramBench (alm. res.)、Terminal-Bench 2.1、AutomationBench v1.0.6、PI-AutomationBench、EnterpriseOps-Gym、APEX-Agents 1.1 (pass@1)、GDP.pdf 1.0、PI-OfficeQA v2、HLE-Diamond (text only)、RuneScapeBench (30m log-skill)，其余 suite 被截断。对照为五个开放权重模型：GLM-5.3 Flash、DeepSeek-V4-Flash-0731、Inkling 2 Small、Inkling 2 Mini、Beam 1.0，加上 INTELLECT-4 共六个；其中 DeepSeek-V4-Flash-0731 与 INTELLECT-4 同基座，构成直接控制。参数规模片段显示 GLM-5.3 Flash 为 18B/320B、DS-V4-Flash-0731 为 13B/284B、Inkling 2 Small 为 17B/594B、Inkling 2 Mini 为 3.4B/26.4B、Beam 1.0 为 23.4B/501B、INTELLECT-4 为 13B/284B。评测协议是：每个 benchmark 报告模型或 benchmark 作者发布分与作者自评分中的较高者；表 6 用加粗/下划线标出每行最好与次好；片段注明 “Scores in % unless noted otherwise (higher is better)”。表 6 片段（按 GLM-5.3 Flash / DS-V4-Flash-0731 / Inkling 2 Small / Inkling 2 Mini / Beam 1.0 / INTELLECT-4 的列序，该列序由 PDF 文本抽取推断，需回原表核对）显示：DeepSWE 1.1 为 63.7/54.4/72.1/48.2/44.4/58.0；ProgramBench (alm. res.) 为 16.0/6.5/14.5/1.0/2.0/16.5；Terminal-Bench 2.1 为 84.3/82.7/81.3/71.6/80.2/81.0；AutomationBench v1.0.6 为 70.0/65.3/64.1/60.0/64.9/74.5；PI-AutomationBench 为 87.6/86.9/85.8/83.9/82.8/89.5；APEX-Agents 1.1 (pass@1) 为 52.8/55.3/56.2/51.9/48.8/64.3；GDP.pdf 1.0 为 15.4/11.0/25.2/10.5/11.6/16.3；PI-OfficeQA v2 为 73.1/70.8/76.3/49.0/58.7/76.3；HLE-Diamond (text only) 为 42.9/63.9/64.3/42.9/40.3/68.3；SWE-sweep 为 0.76/0.47/2.24/0.54/0.47/2.35；RuneScapeBench (30m log-skill) 为 3.83/4.20/5.01…（截断）。跨 harness 实验固定 INTELLECT-4 权重，比较原生 RLM 在 prime-agent 中运行与外部 harness 的 pass-rate vs cost；安全评测使用 AgentDojo、Agent-SafetyBench、ToolEmu，片段提到 Prime Agent at max reasoning effort 与 GLM-5.3 Flash 作为 judge model。训练系统侧，Table 1 报告逐项加入优化后的每 GPU 吞吐，片段可见“second per GPU”但单位不完整。证据限制：提供的 sections 不含完整实验章节与附录，表 6 的列序在文本抽取中可能错位，部分行被截断；此外“报告发布分与自评分较高者”意味着结果包含自评成分，需独立复现与置信区间/显著性检验。

Q5: 发现了什么实验现象？

主要实验现象可归纳为七组。（1）总体结果：INTELLECT-4 在 14 个 agentic suite 中 13 个优于同基座对照 DeepSeek-V4-Flash-0731；在六个开放权重模型中总体排名第一，并在七个单项 suite 排名第一；同时被描述为定义 score-vs-inference-cost 的 Pareto 前沿。由 13/14 可反推至少一个 suite 未超过 DS；表 6 片段中 Terminal-Bench 2.1 的 INTELLECT-4 为 81.0、DS-V4-Flash-0731 为 82.7，若列序无误，这是该单一失利的候选。（2）不是全面第一：DeepSWE 1.1 中 INTELLECT-4 为 58.0，高于 DS 的 54.4，但低于 Inkling 2 Small 的 72.1；GDP.pdf 1.0 中 INTELLECT-4 为 16.3，高于 DS 的 11.0，但低于 Inkling 2 Small 的 25.2；EnterpriseOps-Gym 中 INTELLECT-4 为 45.0，低于 Inkling 2 Small 的 46.8。这些是论文“总体第一/七项第一”之下的重要反例，说明不同基准间存在明显强弱分布。（3）多个单项领先：APEX-Agents 1.1 中 INTELLECT-4 为 64.3，高于 DS 的 55.3、Inkling 2 Small 的 56.2；HLE-Diamond 中为 68.3，高于 DS 的 63.9、Inkling 2 Small 的 64.3；AutomationBench 中为 74.5，高于 GLM-5.3 Flash 的 70.0 与 DS 的 65.3；PI-AutomationBench 中为 89.5，高于 GLM 的 87.6 与 DS 的 86.9；ProgramBench 中为 16.5，高于 GLM 的 16.0 与 DS 的 6.5。SWE-sweep 中 INTELLECT-4 与 Beam 1.0 同为 2.35；PI-OfficeQA v2 中与 DS 同为 76.3；这些并列第一/并列领先会影响“七个单项第一”的计数方式。（4）成本-通过率与 harness 协同：固定权重跨 harness 评测显示，INTELLECT-4 以原生 RLM 在 prime-agent 中运行时位于 pass-rate vs cost 前沿顶部，优于外部 harness；作者据此认为模型-harness 协同训练有直接收益，而非仅模型规模或基座能力的结果。需要注意，这一比较固定了 INTELLECT-4 权重，但没有对称地说明外部 harness 是否经过同等强度调优，因此 harness 效应与训练协同效应可能存在混杂。（5）安全现象：AgentDojo 上 INTELLECT-4 记录到第二低攻击成功率，同时在攻击下保持较高任务效用；ToolEmu 上与另一模型并列最高安全分，但片段后半句被截断，无法确认其伴随的低指标是成本、误拒还是其他。该结果说明安全与效用并非完全对立，但“第二低”也意味着并非最低风险。（6）数据与验证器动态：片段提到数据管线使用一次性过滤，并观察到策略提升后原困难任务会饱和、原未解任务可能变得可解；终端环境约 3,300 个；数据清理过滤坏测试与过严测试，并移除预装包/构建缓存泄露 ground truth 的容器。这些现象支持“任务课程与 verifier 质量是动态变量”，但也意味着静态一次性过滤可能跟不上策略演化。（7）RL 基础设施现象：并发控制器根据吞吐变化调整并发上限，队列占比超过 15% 时降低上限；分离式 prefill/decode（13 个 prefill 节点、20 个 decode 节点、264 GPU）被用于支撑长 rollout 与高并发；Table 1 报告逐项优化后的每 GPU 吞吐。负结果/失败模式方面：13/14 不是全胜，部分 suite 落后于其他开放权重模型；安全不是最低攻击成功率；评测含自评与 max(published, own) 协议；跨 harness 结果可能受 harness 适配影响；计算与复现门槛极高。

Q6: 有什么可以进一步探索的点？

可进一步探索的方向包括：（1）动态 verifier 与课程学习：论文已观察到策略提升会导致任务饱和与未解任务变化，但片段显示过滤主要是一次性的；可研究在线难度校准、自动重生成任务、动态 verifier 更新、奖励黑客检测与人工审计比例。（2）多 effort 统一 RL 的奖励设计：在一个 RL run 中训练 low/high/max 三档 effort，需要解决 token penalty、effort 间干扰与预算感知策略；可探索按任务难度自适应选择 effort、显式预算约束 RL、以及各档 effort 的独立消融。（3）RLM 与 harness 协同：持久 Python kernel、代码内工具调用、上下文压缩、子代理委派是论文的核心执行方式；可研究这些能力各自的贡献、在外部 harness 上的迁移、以及“模型-harness 共同训练”是否会过拟合到单一 harness。（4）子代理委派与信用分配：把子任务交给子 agent 后的奖励如何回传、何时委派优于单 agent、如何避免错误累积与上下文丢失，都是开放问题。（5）长上下文与上下文压缩：1M 上下文与“超出窗口时压缩”是核心卖点，但压缩质量、信息损失、检索/记忆机制、压缩策略与任务成功率的因果关系值得系统研究。（6）异步 RL 基础设施：超过 20,000 并发 rollout、分离式 prefill/decode、并发控制与过载阈值都需要更多故障恢复、长尾延迟、成本分解与可复现性研究；可探索更便宜的异步 RL 配方。（7）跨 harness 标准化评测：固定权重比较原生 harness 与外部 harness 是重要方向，但需要对称调优、统一工具协议与独立复现；可建立报告模型能力、harness 效应与推理成本的标准化协议。（8）安全与工具执行：AgentDojo 上第二低攻击成功率不是最低；可研究工具输出注入、权限隔离、最小权限执行、攻击下效用保持、以及 judge 模型偏差。（9）评测与污染控制：14 个 suite 的聚合权重、统计显著性、置信区间、失败案例、长时程 30m+ 任务与真实工作迁移都需补充；container 泄露检查是好的开始，但动态环境与公开 benchmark 的分布重叠仍需审计。（10）开放数据与复现：权重与核心栈已开放，但完整任务集、verifier、环境镜像与数据生成配方是否全部开放仍不明确；可探索在较低算力下复现关键结论的配方。（11）ai-for-science 方向：论文提到自主 AI 研究与开放式研究任务的 soft verification；可进一步研究科学领域专用 verifier、实验可复现性、长时程研究任务的安全边界与专家审计。（12）基座迁移：当前结论只基于 DeepSeek-V4-Flash-Base；可将同一后训练栈迁移到其他基座，检验结论的基座依赖性。

Q7: 总结一下论文的主要内容

（一）定位与问题。INTELLECT-4 是 Prime Intellect 的第四代开放权重模型，284B 总参数、13B 激活参数，基座为 DeepSeek-V4-Flash-Base，目标是长时程 agentic work。作者的核心判断是：开放权重模型在长时程智能体任务上的表现，取决于后训练数据、环境、agent harness 与 RL 基础设施的协同设计；而当前许多开放权重模型只开放权重，不开放产生这些权重的数据管线、验证器与 RL 系统，导致难以复现。论文因此把“开放权重 + 开放核心栈 + 技术报告”作为整体贡献，而不仅是报告一个模型分数。
（二）技术主线。模型支持 1M token 上下文与 low/high/max 三档 reasoning effort。训练分两阶段：先用 Data Factory 生成并筛选 SFT 轨迹与 RL 任务，在 136B tokens 上做 SFT；再在约 21,400 个可验证 agentic 任务上做异步 RL，支持超过 20,000 个并发 rollout，共 1,130 步，在 456 块 B200 GPU 上耗时 9.5 天。Data Factory 的片段显示其强调任务有效性、verifier 质量、一次性过滤、终端任务约 3,300 个，并过滤坏测试/过严测试与会通过预装包或构建缓存泄露 ground truth 的容器镜像；开放式研究任务使用 soft verification。模型在 prime-agent 中训练，因此原生以递归语言模型（RLM）方式运行：在持久 Python kernel 中写代码、从代码调用工具、在超出上下文窗口时压缩上下文、把子任务委派给子 agent。RL 基础设施采用分离式 prefill/decode（13 个 prefill 节点、20 个 decode 节点、264 GPU）与并发控制逻辑；片段可见吞吐下降阈值与队列占比超过 15% 时降低并发上限等过载控制。三档 reasoning effort 在同一个 RL run 中训练，奖励需要表达 token 在不同 effort 下的价值，并让短解在 low 比在 max 更有价值；具体 penalty 公式在提供的 sections 中缺失。
（三）评测主线。作者在 14 个 agentic benchmark 上评测，覆盖软件工程、知识工作、搜索与长时程 frontier 任务；片段可见 DeepSWE 1.1、SWE-sweep、ProgramBench、Terminal-Bench 2.1、AutomationBench、PI-AutomationBench、EnterpriseOps-Gym、APEX-Agents 1.1、GDP.pdf 1.0、PI-OfficeQA v2、HLE-Diamond、RuneScapeBench 等。对照为 GLM-5.3 Flash、DeepSeek-V4-Flash-0731、Inkling 2 Small、Inkling 2 Mini、Beam 1.0 五个开放权重模型；其中 DeepSeek-V4-Flash-0731 与 INTELLECT-4 同基座，是直接控制。评测协议取模型/benchmark 作者发布分与作者自评分中的较高者，并在表 6 标出每行最好与次好。跨 harness 实验固定 INTELLECT-4 权重，比较原生 RLM 在 prime-agent 中运行与外部 harness 的 pass-rate vs cost；安全评测使用 AgentDojo、Agent-SafetyBench、ToolEmu，片段提到 max reasoning effort 与 GLM-5.3 Flash 作为 judge。
（四）关键发现与论证。作者报告 INTELLECT-4 在 13/14 个 suite 上优于 DeepSeek-V4-Flash-0731，在六个开放权重模型中总体第一并在七个单项 suite 第一，并界定 score-vs-inference-cost 的 Pareto 前沿；跨 harness 固定权重结果显示原生 RLM 位于 pass-rate vs cost 前沿顶部，作者据此论证模型-harness 协同训练有直接收益。表 6 片段显示多项领先（如 APEX-Agents 1.1 为 64.3，高于 DS 的 55.3；HLE-Diamond 为 68.3，高于 DS 的 63.9；AutomationBench 为 74.5，高于 GLM 的 70.0），但也存在明显非全胜：Terminal-Bench 2.1 为 81.0，低于 DS 的 82.7，可能是 13/14 中的单一失利；DeepSWE 1.1 为 58.0，低于 Inkling 2 Small 的 72.1；GDP.pdf 为 16.3，低于 Inkling 2 Small 的 25.2；EnterpriseOps-Gym 为 45.0，低于 Inkling 2 Small 的 46.8；SWE-sweep 与 Beam 同为 2.35，PI-OfficeQA 与 DS 同为 76.3。安全方面，AgentDojo 上为第二低攻击成功率且在攻击下保持较高任务效用；ToolEmu 上并列最高安全分，但片段后半句截断。
（五）边界与证据缺口。第一，提供的 sections 不含 method、discussion、conclusion，关键 RL 算法、奖励公式、任务配比、超参与 verifier 实现无法完整还原。第二，评测含自评与 max(published, own) 协议，缺少独立复现、置信区间与显著性检验；总体第一依赖 14 个 suite 的聚合权重。第三，模型-harness 协同优势主要来自 prime-agent 原生 RLM，跨 harness 比较只固定模型权重，未对称调优外部 harness，存在混杂。第四，安全评测限于模拟/基准环境，AgentDojo 为第二低而非最低，真实工具链风险未覆盖。第五，计算门槛极高（456 B200、9.5 天、20,000+ 并发 rollout），开源栈不等于低成本复现。第六，结论依赖 DeepSeek-V4-Flash-Base，不能直接外推到其他基座；数据污染、环境泄漏与静态过滤的长期有效性也需审计。总体而言，这是一篇以系统协同为核心的 agentic 后训练技术报告：其最大价值不在单一算法，而在把数据工厂、SFT、异步 RL、原生 RLM harness、跨 harness 评测与开放基础设施放在同一条工程链路中；阅读时应把“总体第一/13-of-14”与表 6 的失败/并列案例、评测协议和 harness 混杂一起看，才能判断结论的适用边界。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与 agent 方向直接重合：论文聚焦长时程 agentic work、异步 RL、20,000+ 并发 rollout、原生 RLM 与 agent harness 协同，是当前 agentic post-training 的系统性案例。

## 基本信息

- 作者：Prime Intellect, :, Konstantin Dunas, Mika Senghaas, Daniel Auras, Xuan-Phi Nguyen, Fares Obeid, Garrett Goon, Florian Brand, Seth Karten, Sebastian Müller, Elie Bakouch, Mario Sieg, Alex Zhang, Radhika Gaonkar, Eli Gottlieb, Kyle Wong, Parker Pettit, Anirudh Ravichandran, Brendan Rappazzo, Ilija Lichkovski, Hubert Pyskło, Christian Reetz, Will Brown, Damian Barabonkov, Stu Cao, Andrew Kirillov, Simon Kirsten, Aiman Ismail, Sai Krishna, Scott Cabrinha, Minh Hoang, Kevin Thomas, Chi McIsaac, Jannik Straube, Johannes Hagemann, Vincent Weisser, Sami Jaghouar
- 机构：Prime Intellect（作者署名；元数据未提供更细机构）
- 来源：arxiv
- 主题/分类：cs.LG, cs.CL
- 日期：2026-12-21
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.35428v2`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成参考了提供的 PDF 语义检索证据片段（Introduction、Results、References 等）与 heuristic_draft，但 heuristic_draft 多处字段错位（如把并发控制片段放入核心方法、把渲染器结构放入局限），已按 field_evidence_map 重排；表 6 列序与截断内容需回原 PDF 核对，作者自述局限在提供的 sections 中缺失。
