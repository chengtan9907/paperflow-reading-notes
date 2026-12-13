---
user_id: "cheng tan"
paper_id: 24572
arxiv_id: "2612.13552v1"
title: "Training Language Models to Orchestrate Their Own Exploration"
institution: "卡内基梅隆大学（Carnegie Mellon University，CMU）；依据通讯作者邮箱 ianwu@andrew.cmu.edu 与项目主页 cmu-aire.github.io 推断，片段未完整披露所有作者单位。"
publish_date: "2026-12-08"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Dec 2026/2612.13552v1.pdf"
pdf_url: "https://arxiv.org/pdf/2612.13552v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Dec 2026.md"
saved_at: "2026-12-14T00:20:14"
---
# Training Language Models to Orchestrate Their Own Exploration

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：multi-agent orchestration · exploration contraction · test-time compute · reinforcement learning

## 一句话总结

论文发现长链式思维（CoT）会因“探索收缩”而把越来越多算力用于反复打磨既有方向，而现成 LLM 的多智能体调度又受自解题、重复提案和过早终止困扰；为此提出两阶段 LOrE，用合成轨迹中训练加带探索奖励的多轮 RL 训练 orchestrator，使 9B/27B 模型在 CS、数学与自然科学的研究级基准上把测试时计算扩展到 100 万 token 以上仍持续受益。

## 摘要

> LLMs have become increasingly capable of solving difficult problems, with much of this progress driven by scaling test-time compute through chain-of-thought (CoT) reasoning. However, we find that as generated CoT grows longer, an increasing fraction of computation is spent developing and refining approaches already pursued earlier in the same CoT, rather than exploring new directions. We call this phenomenon exploration contraction. Multi-agent orchestration offers a promising way to sustain further exploration: an orchestrator explicitly reasons about which directions to explore, while separate agents execute these directions in parallel. However, we find that existing LLMs struggle to orchestrate exploration effectively. They often spend substantial compute solving problems themselves, propose redundant directions, and terminate exploration prematurely, and these pathologies do not reduce as we scale model size. Consequently, multi-agent orchestration with existing LLMs yields only minor improvements over simple CoTs. To address this, we introduce LOrE (Learning to Orchestrate Exploration), a two-stage procedure for training an orchestrator LLM to coordinate multi-agent exploration. We first midtrain the model on synthetic rollouts designed to instill effective orchestration behaviors. We then optimize the orchestrator via multi-turn RL, combining downstream task rewards with an exploration bonus. Our 9B and 27B orchestrators trained with LOrE sustain broader exploration and continue improving performance as test-time compute scales beyond 1M tokens on research-level benchmarks in computer science, mathematics, and the natural sciences.

Q1: 这篇论文试图解决什么问题？

【论文试图解决的问题】
1. 核心不是“如何让模型生成更长 CoT”，而是“在基座模型固定时，如何通过训练让模型把额外测试时计算用于真正的新方向探索，而不是重复已有方向”。论文把推理进步拆成两条轴：其一是预训练带来更强抽象与知识，其二是中训练/后训练教模型如何分配测试时计算；本文聚焦第二条轴。
2. 现实中的困难问题搜索空间巨大，正确路径常需要尝试多种策略、排除错误方向，并从失败中迁移信息。CoT 原则上可以实现任意长的搜索，但结果监督只约束最终答案，对“中间如何分配算力”缺乏显式控制。
3. 作者发现 exploration contraction：CoT 越长，越多计算被用于开发、修补、精炼同一 CoT 早先已经提出的方法，而不是开辟新方向。这使“更多 token”不一定带来更广搜索，甚至可能在错误路径上越陷越深。
4. 多智能体 orchestration 被视为解药：orchestrator 显式推理应探索哪些方向，worker agents 并行执行。但现有 LLM 作为 orchestrator 会出现三类病态：自己花大量计算解题、提出冗余方向、过早终止探索；且这些病态不随模型规模扩大而缓解，导致相对简单 CoT 只有有限提升。
5. 因此论文要回答：能否通过训练把 orchestrator 变成一个会分配探索、维持多样性、决定何时停止的元策略？这种训练能否让性能随测试时计算持续扩展，而不是饱和？
【隐含假设与评价难点】
6. 隐含假设是“探索广度”与“解题成功率”存在因果联系，且最终答案奖励能够为探索行为提供足够学习信号；但稀疏结果奖励下的信用分配很难，需要探索奖励或中训练冷启动。
7. 评价上必须区分“有用新方向”和“表面新颖但冗余的方向”，还要控制 token、agent 数、延迟等成本；仅看最终准确率可能高估 orchestration 的贡献。片段未给出完整成本核算，需回原文核对。

Q2: 有哪些相关研究？

【证据边界】当前只能看到 Introduction/References 的部分片段，无法完整还原论文的引用列表；以下按主题梳理其研究位置，并对推断处作标注。
1. 测试时计算扩展与长 CoT：论文把 CoT 视为一种顺序搜索过程，包含提出方法、发展方法、回溯与验证；相关工作包括通过更长 CoT、更多采样或搜索来提升推理。本文的差异在于指出“更长”不等于“更广”，并把问题定位为探索分配而非单纯生成长度。
2. LLM 推理中的探索研究：片段提到与 Aghajohari 等人的相关观察一致，并用 token NLL 复核预测熵趋势；这说明论文会把不确定性/熵/NLL 作为诊断探索行为的工具。与只分析单条 CoT 的工作相比，本文进一步做 direction-level 分析，区分“新方向”与“旧方向再精炼”。
3. 结果监督与 RL 后训练：经典做法是用最终答案正确性做 RL，但论文指出结果监督对中间算力分配控制很弱；因此需要多轮 RL、过程信号或探索奖励。本文的探索奖励是加在 orchestrator 的多轮决策上，而不是只给单步 token 奖励，这是其与常规 RLHF/RLVR 的关键区别。
4. 多智能体编排：相关范式包括 orchestrator-worker、并行采样、多 agent 辩论/协作、工具调用与任务分解。本文强调“显式学习一个 orchestrator 策略”，而不是手工 prompt 多 agent 框架；其竞争基线是简单 CoT 与现成 LLM 的 orchestration。
5. 中训练与合成数据：用合成 rollout 灌输行为，介于预训练与 RL 后训练之间；这与“先 SFT 冷启动、再 RL”的范式相近，但论文的合成数据针对 orchestration 行为，如提出多样方向、派发 agent、汇总结果、决定停止。
6. 上下文管理与笔记：检索片段出现 RC Summarization Prompt，要求维护简洁笔记、保留已验证事实与候选方案；这表明系统涉及长上下文压缩。但它究竟是 LOrE 的固定组件还是某条基线/附录提示，片段不足以确认，需回原文核对。
7. 研究级基准：论文在计算机科学、数学与自然科学的研究级问题上评测，强调测试时计算超过 1M token 的扩展行为；这与只在竞赛数学或短答案 QA 上评测的工作不同，更关注长程探索是否持续有效。
【与最接近工作的区别】本文既不是单纯“更长 CoT”，也不是“更多并行采样”，也不是“手工多 agent prompt”；它试图训练一个会决定探索方向、调度 worker、判断终止的 orchestrator，并用探索奖励直接对抗 exploration contraction。

Q3: 论文如何解决这个问题？

【总体框架】LOrE 是两阶段训练流程，目标是把一个通用 LLM 变成多智能体探索的 orchestrator：它不亲自把大部分 token 花在解题上，而是决定“往哪里探索、派谁去、何时继续、何时停止”。
1. 第一阶段：合成 rollout 中训练。论文构造合成轨迹，让模型学习有效 orchestration 行为。合理推断，这些行为包括：把问题拆成多个可探索方向；为每个方向生成清晰的指令；调用/模拟多个 agent 并行执行；读取返回的候选解或部分结果；把已验证事实、失败原因和仍未解决的问题写入累积上下文；决定下一轮方向或终止。中训练的作用是提供冷启动，避免模型在 RL 初期根本不会产生可用的多轮 orchestration 轨迹。
2. 第二阶段：多轮 RL。orchestrator 在多个回合中与环境交互：每回合提出方向、派发 agent、接收结果、更新上下文；奖励由下游任务奖励与 exploration bonus 组合。下游奖励保证最终答案正确；探索奖励鼓励模型提出新的、非冗余的方向，并抑制过早终止。这样做的逻辑是：仅靠最终正确性奖励，稀疏且长程，模型很难知道“哪一次探索决策”带来了成功；探索奖励提供更密集的中间信号。
3. 推理循环。根据摘要与片段，可将循环概括为：orchestrator 读取原问题与累积上下文 → 显式推理当前还缺什么 → 写出若干 direction → 独立 agent 并行执行 → 结果被汇总/压缩进上下文 → orchestrator 判断继续或停止 → 若停止则写最终答案。片段还提到 turn limit，说明存在最大回合约束，防止无限探索。
4. 关键设计权衡。其一是“自己解”与“派出去”的权衡：如果 orchestrator 自己消耗大量 token 解题，就退化成单模型 CoT；其二是“多样性”与“冗余”的权衡：探索奖励太弱会重复，太强会奖励表面新颖；其三是“继续”与“停止”的权衡：过早停止会错过解，过晚停止会浪费算力。LOrE 的两阶段训练本质上是在学这些权衡。
5. 规模设置。论文训练了 9B 与 27B 的 orchestrator，说明方法不是只在一个小模型上验证；但更大规模、不同架构、不同 agent 池的泛化仍需看原文实验。
6. 证据缺口。当前片段没有给出合成 rollout 的具体生成方式、探索奖励的数学形式、RL 算法、agent 的具体实现、上下文摘要的归属；这些是精读方法部分时要重点补齐的细节。

Q4: 论文做了哪些实验？

【实验版图】根据摘要与可见片段，论文的实验至少包含以下层次；具体 benchmark 名称、数值和显著性在当前证据中不完整。
1. 现象诊断实验：对模型生成的 CoT 做 direction-level 分析，测量随 CoT 变长，计算中有多大比例用于“新方向”与“旧方向再精炼”。论文报告 exploration contraction：越到后面，越多计算花在已有方向上。片段还指出，这种收缩即使在错误轨迹中也会出现，说明模型不是“因为接近正确”才继续精炼，而可能是被既有方向锚定。
2. 机制探测实验：比较“不干预继续”与“给 oracle hint 指出当前方向不可靠但不给正确方向”两种条件。Figure 14 被片段提及：oracle hint 能提高模型放弃不可靠方向的比例。这个实验不是方法本身，而是诊断模型是否具备识别错误方向的能力，以及这种能力是否需要外部提示才能被调用。
3. 不确定性分析：片段提到用预测熵与 token NLL 观察趋势，并与 Aghajohari 等人的观察对照。合理推断，论文想说明探索收缩/方向切换与模型不确定性信号有关，但具体因果解释需看 Appendix C。
4. 现成 LLM 的 orchestration 评测：让现有模型充当 orchestrator，多 agent 并行执行，观察其失败模式：orchestrator 自己花大量计算解题、提出冗余方向、过早终止。论文还比较不同模型规模，发现没有明显趋势表明模型越大 orchestration 越好；因此现成 LLM 的多 agent 系统相对简单 CoT 只有有限提升。
5. LOrE 训练实验：先做合成 rollout 中训练，再做多轮 RL；训练 9B 与 27B orchestrator；奖励为下游任务奖励加 exploration bonus。需要核对中训练数据规模、RL 回合数、探索奖励权重、agent 数量与并行度。
6. 主评测：在计算机科学、数学与自然科学的研究级基准上评估；重点不是单点准确率，而是测试时计算扩展曲线，尤其是超过 1M token 后是否继续提升。片段还提到用累积上下文控制探索深度，从而“按探索深度”而非仅按模型自然终止来测量性能，并比较 RL 训练模型与中训练模型。
7. 消融与对照：从论文主张看，至少需要验证中训练、RL、探索奖励、orchestration 结构各自的贡献；但当前片段未给出完整消融表，不能编造具体结论。
【证据缺口】当前材料没有给出 benchmark 名称、baseline 列表、具体分数、方差、算力预算和人类评估；这些是判断论文实际增益时必须回原文核对的。

Q5: 发现了什么实验现象？

【关键实验现象】
1. 探索收缩是稳定现象：随着 CoT 变长，模型把越来越大的计算比例用于发展、精炼同一轨迹早先提出的方法，而不是提出新方向。换句话说，token 增长带来的边际探索收益在下降。
2. 收缩不只发生在“接近正确”的轨迹：片段明确指出，即使最终答案是错误的，模型也会继续在既有方向上投入。这排除了“模型只是理性地深耕正确方向”的简单解释，更像是搜索策略被早期承诺锚定。
3. 外部提示能改变行为：给 oracle hint 指出当前方向不可靠但不揭示正确答案，会提高模型放弃该方向的比例。合理推断，模型内部并非完全不能识别不可靠方向，而是缺少自发切换/重新分配的机制；这为“训练 orchestrator 学会触发重新探索”提供了动机。
4. 现成 orchestrator 的失败模式：它们会自己消耗大量计算解题、提出重复方向、过早停止探索。更关键的是，这些病态没有随模型规模扩大而缓解；规模 scaling 不能自动产生好的 orchestration。
5. 因此现成多 agent orchestration 相对简单 CoT 只有有限提升：这不是因为并行 agent 没算力，而是因为 orchestrator 的分配策略差，导致新增算力被浪费在自解题、冗余方向或过早终止上。
6. LOrE 的效果趋势：9B 与 27B orchestrator 能维持更广探索，并在测试时计算超过 1M token 后性能继续提升；这说明训练后的 orchestrator 能把额外算力转化为有效探索，而不是重复。
7. RL 与中训练的对比：片段提到在累积上下文下按探索深度比较 RL 训练模型与中训练模型；可推断 RL 阶段在更深探索下带来进一步收益，但具体幅度未在可见证据中给出。
8. 指标之间的张力：探索奖励提高方向多样性，但也可能奖励“表面新颖”；最终准确率提高不一定意味着过程更可解释。论文需要用 direction-level 指标与最终任务指标共同支撑主张，阅读时应检查两者是否一致。

Q6: 有什么可以进一步探索的点？

【可进一步探索的方向】
1. 理论刻画 exploration contraction：把它形式化为一个在有限计算预算下的探索-利用问题，分析为什么结果监督会偏好“继续精炼”而非“切换方向”，以及什么奖励结构能恢复最优探索。
2. 更好的探索奖励：当前奖励鼓励新方向，但“新”不等于“有用”。可研究基于 verifier、可达性、信息增益、失败原因覆盖度的奖励，减少对冗余新颖性的奖励黑客。
3. 长程信用分配：多轮 orchestration 中，最终正确性很难归因到某一轮方向选择。可探索 turn-level advantage、过程奖励模型、反事实基线、树搜索回传等。
4. 停止策略与成本感知：学习何时停止不应只看答案置信度，还要看剩余预算、方向边际收益、agent 延迟与成本。可研究成本约束下的最优终止，避免过早终止与过度探索。
5. orchestrator 与 worker 联合训练：本文主要训练 orchestrator；若 worker agents 也能被训练，可能出现协同适应、通信协议涌现，也可能出现共谋式冗余，需要新的稳定训练方法。
6. 异构 agent 与工具：把不同模型、检索器、代码执行器、科学计算工具纳入动作空间，研究 orchestrator 如何按方向选择工具，而不是统一派发。
7. scaling law：9B/27B 之外，orchestrator 规模、agent 数量、回合数、并行度、token 预算如何共同影响性能；是否存在最优 orchestration 规模而非越大越好。
8. 跨领域迁移：从 CS/数学/自然科学推广到法律、医学、工程、多模态、开放式研究；不同领域的“方向”定义与验证成本差异很大。
9. 合成数据与课程：合成 rollout 可能灌输模板行为；可研究如何生成覆盖稀有失败模式、难度递进、反事实分支的合成数据，以及中训练到 RL 的课程衔接。
10. 上下文与记忆：长程多轮探索会产生大量候选与失败记录，需要压缩、检索、结构化笔记与遗忘机制；可研究什么样的记忆结构最利于方向去重与迁移。
11. 评测协议：需要等 token、等成本、等延迟比较；除最终准确率外，还应报告探索覆盖率、重复率、首次找到正确方向的时间、终止校准、失败恢复率。
12. 安全与部署：orchestrator 可能调用外部工具、并行产生多个行动；需研究权限控制、可审计性、错误传播、恶意方向注入与资源耗尽。
13. 多 orchestrator/层次化编排：把单层 orchestrator 扩展为层次化或去中心化系统，研究通信开销、信用分配与全局终止。
14. 与搜索算法结合：把 MCTS、beam search、best-of-N 等作为 agent 内部策略，orchestrator 学习何时调用哪种搜索，而不是把所有探索都压在自然语言方向生成上。
15. 反例与失败模式：专门研究探索奖励导致“方向刷分”、orchestrator 学会看起来多样但实际重复、worker 返回不可验证内容等失败案例。

Q7: 总结一下论文的主要内容

【一、问题主线】论文从 LLM 推理的一个现实矛盾出发：测试时计算扩展与长 CoT 让模型能解决更难问题，但“更长的 CoT”并不自动等于“更广的搜索”。作者发现，随着 CoT 变长，越来越大的计算比例被用于开发、修补、精炼同一 CoT 早先已经提出的方法，而不是探索新方向；他们把这称为 exploration contraction。这个现象在错误轨迹中也会出现，说明模型可能被早期方向锚定，而不是理性地深耕正确路径。
【二、为什么多智能体编排不是现成解】一个自然的解法是 multi-agent orchestration：让 orchestrator 显式推理应探索哪些方向，让多个 agent 并行执行。但论文发现，现有 LLM 作为 orchestrator 存在系统性病态：它们常花大量计算自己解题，提出冗余方向，过早终止探索。更关键的是，这些病态不随模型规模扩大而缓解；因此现成 LLM 的多 agent 系统相对简单 CoT 只有有限提升。论文由此把问题从“模型能力不足”转为“探索分配策略没有被训练”。
【三、方法主线】作者提出 LOrE（Learning to Orchestrate Exploration），两阶段训练 orchestrator。第一阶段用合成 rollout 做中训练，让模型学会 orchestration 的基本行为：拆解方向、派发 agent、读取结果、维护上下文、决定继续或停止。第二阶段用多轮 RL 优化 orchestrator，奖励由下游任务奖励与 exploration bonus 组成；下游奖励保证解题正确，探索奖励鼓励提出新方向、抑制冗余与过早终止。推理时，orchestrator 在多轮循环中提出方向、并行执行 agent、把结果累积进上下文，直到停止或达到回合上限，再写最终答案。
【四、实验主线】论文先做诊断实验：direction-level 分析显示 CoT 越长，新方向占比越低；oracle hint 实验表明，外部指出当前方向不可靠能提高模型放弃该方向的比例，暗示模型并非完全不能识别错误，而是缺少自发切换机制；预测熵与 token NLL 被用作辅助分析。随后论文评测现成 LLM 的 orchestration，确认自解题、冗余、过早终止与规模不改善。最后训练 9B 与 27B orchestrator，在计算机科学、数学、自然科学的研究级基准上测试，重点看测试时计算超过 1M token 后性能是否继续提升，并用累积上下文控制探索深度，比较 RL 训练与中训练模型。
【五、主要发现】LOrE 训练的 orchestrator 能维持更广探索，并在超过 1M token 的测试时计算下继续提升；而现成 LLM 的 orchestration 相对简单 CoT 只有有限收益，且模型规模本身不会自动修复 orchestration 病态。论文的论证因此形成闭环：先证明“长 CoT 会收缩”，再证明“现成多 agent 编排也收缩/失败”，最后证明“通过中训练加多轮 RL 训练 orchestrator 可以恢复探索并让 scaling 继续”。
【六、边界与批判性判断】论文的强主张是“训练 orchestrator 比单纯加长 CoT 或堆模型规模更有效”。但当前可见证据没有给出具体 benchmark 名称、数值、方差、baseline 细节与成本核算；因此无法独立判断增益幅度、是否等 token 公平比较、探索奖励是否奖励了表面新颖。另一个需要核对的点是合成 rollout 的多样性与真实性：如果中训练数据模板化，RL 可能只是学会更精细地模仿模板。总体上，这篇论文把“探索收缩”从直觉观察提升为可训练问题，并给出中训练加 RL 的系统方案，适合作为多智能体推理与测试时计算扩展的重要参考。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与用户画像中的 agent 方向直接重合：论文研究多智能体编排、orchestrator 策略学习与探索分配，是 agent 系统训练方法的核心问题。

## 基本信息

- 作者：Ian Wu, Yuxiao Qu, Amrith Setlur, Shilun Li, Xuandi Ren, Satyaki Chakraborty, Venkatesan Guruswami, Aviral Kumar
- 机构：卡内基梅隆大学（Carnegie Mellon University，CMU）；依据通讯作者邮箱 ianwu@andrew.cmu.edu 与项目主页 cmu-aire.github.io 推断，片段未完整披露所有作者单位。
- 来源：arxiv
- 主题/分类：cs.LG, cs.AI, cs.CL
- 日期：2026-12-08
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2612.13552v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 field_evidence_map 指向的 Introduction/References 检索片段，并在证据不足处标注了合理推断与缺口。
