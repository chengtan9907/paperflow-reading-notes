---
user_id: "cheng tan"
paper_id: 23368
arxiv_id: "2611.41580v1"
title: "OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-Modal Agent Memory"
institution: "阿里巴巴集团通义实验室（Tongyi Lab, Alibaba Group）；依据正文脚注“Work done during internship at Tongyi Lab, Alibaba Group”推断，作者列表中亦包含阿里巴巴相关人员。"
publish_date: "2026-11-30"
pdf_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/arXiv - Nov 2026/2611.41580v1.pdf"
pdf_url: "https://arxiv.org/pdf/2611.41580v1"
generation_provider: "openai-compatible"
generation_model: "deepseek-v4-flash"
response_language: "zh"
report_version: "2026-06-17-v6"
daily_note_path: "/Users/mario/Downloads/Projects/PaperFlow/data/exports/Daily Note 2026/Daily Note - Nov 2026.md"
saved_at: "2026-12-05T03:12:44"
---
# OmniMemBench: Towards Scalable Evaluation of Long-Term Omni-Modal Agent Memory

> ★★★★☆ 推荐阅读 · 模型 openai-compatible/deepseek-v4-flash

🏷 关键词：long-term memory · multimodal agents · benchmark · retrieval-augmented generation

## 一句话总结

OmniMemBench 是一个同时覆盖图像、音频与视频的多会话长期记忆基准（103 个角色、6,655 个 QA、8 类任务、128K–1M 四档上下文），它通过防泄漏题目构建、基于内容的检索诊断指标和可控干扰会话扩展，在完全相同输入上横向比较长上下文、RAG 与记忆系统三类范式共 13 种流水线配置与 7 个全上下文模型。

## 摘要

> Multimodal agents that interact with users over days or months must remember not only what was said, but also what was shown, heard, and played. Current memory benchmarks offer limited modality coverage and often rely on aggregate scores that conflate retrieval and answer-generation errors. We introduce OmniMemBench, a long-term memory benchmark of multi-session dialogues that interleave images, audio, and video, with 103 characters and 6,655 QAs across eight task types and four context tiers. An anti-leakage pipeline filters out questions that a text-only model can answer from the dialogue alone. Two LLM-judged retrieval metrics, Clue Coverage and Entry Relevance, score the retrieved content rather than entry IDs, so RAG and memory systems can be diagnosed on the same scale. Injecting unrelated distractor sessions scales the context from 128K to 1M tokens while keeping the evidence and answers fixed. We evaluate 13 pipeline configurations and seven full-context models with GLM-5.2 as the judge, and validate its answer and retrieval scores against independent human annotations. The strongest full-context models score highest overall, while simple retrieval remains better at single-hop fact lookup. Converting media to captions works better than indexing raw media in all four methods that support both, yet case studies show that captions can drop perceptual details, raw-media retrieval can miss the required entry, and the QA model can misread correctly retrieved media. Retrieving more entries improves QA, whereas a larger model for memory construction brings no consistent gain. OmniMemBench provides a common testbed for studying how multimodal agents retain, retrieve, and use past information. The evaluation code (https://github.com/jshmshijh/OmniMemBench) and benchmark dataset (https://huggingface.co/datasets/jshmsjh/OmniMemBench) are publicly available.

Q1: 这篇论文试图解决什么问题？

论文试图解决的问题可以拆成四层。

1）模态覆盖不完整且未验证“媒体依赖性”。现有长期记忆基准普遍缺模态：LongMemEval 与 BEAM 是纯文本；Mem-Gallery 加入图像但缺音频与视频；ATM-Bench 覆盖图像、视频与邮件但缺音频，且运作文本之外；因此没有一个基准能同时考察“说过什么、展示过什么、播放过什么”。更关键的是，即使题目配了媒体，也往往没有验证模型是否真的必须看媒体才能作答，纯文本捷径会让多模态能力被高估。

2）聚合分数混淆了“检索错误”与“答案生成错误”。论文明确指出，传统检索指标依赖“被检索条目保留原始对话的 ID”这一前提，这对 RAG 分块成立，但对会把信息重写、压缩、合并成新条目的记忆系统不成立；于是不同范式的检索质量无法直接比较，而一个偏低的 QA 分数也无法判断系统是存不住、取不到还是读不懂。这是一个典型的“诊断不可分”问题，也是本文最核心的方法论动机之一。

3）上下文规模与可扩展性没有被系统考察。真实智能体的交互历史会跨天、跨月增长，但多数基准固定在单一上下文长度上；论文希望在证据与答案完全固定、只注入无关干扰会话的前提下，把上下文从 128K 推到 1M token，从而把“上下文变长”变成一个受控自变量，而不是随数据集一起变化的混杂因素。

4）三类技术路线缺一个共同试验台。RAG、认知启发的结构化记忆、插件式记忆层以及直接把整段历史喂给长上下文模型的路线，各自在自己的设定下被评估，输入不同、度量不同，结论不可比。论文的立场是：把同一份多会话多模态数据以不同方式交给不同范式，才能回答“在什么任务上谁更强”。

隐含假设方面有两点值得指出：其一，论文假设“证据闭包”（每个推理跳都能从对话历史中验证）可以作为题目可解性的充分条件，这在合成数据中可以保证，但真实交互里可解性往往本身是模糊的；其二，论文把“纯文本模型能答对”直接等同于“题目存在泄漏”，这是合理但偏保守的判定，可能同时剔除掉一部分文本线索本就合法的题目。

Q2: 有哪些相关研究？

论文把相关工作分成四条线，并在表 1 上做模态与能力的对齐比较。

1）检索增强生成（RAG）路线。以 Lewis et al., 2020 为代表，把对话历史切块索引，按查询按需召回。其优点是条目保留原始对话 ID、可追溯性强；缺点是检索粒度固定、对跨会话聚合与改写不友好。本文把 NaiveRAG、MultimodalRAG 以及 UniversalRAG（Yeo et al., 2025）纳入这一范式，其中后两者原生支持多模态。

2）认知启发的记忆系统。以 Generative Agents（Park et al., 2023）与 Packer et al., 2023 为代表，把经验压缩、重组为结构化记忆条目（如观察—反思—计划），模拟人类记忆的抽象化。本文将其视为“会重写条目”的一类，并据此论证 ID 型检索指标的失效。

3）插件式长期记忆框架。包括 Mem0（Chhikara et al., 2025）、A-Mem/AMem（Xu et al., 2025b），以及 NeuralGraph（Fisher, 2025）与 AUGUSTUS（Jain et al., 2025）。这类方法提供可插拔的长期记忆层，通常自带抽取、更新、去重与图结构组织；本文对 NeuralGraph 与 AUGUSTUS 同时测试 caption 与 raw 两种媒体处理模式。

4）长上下文模型直接读取全史。以滑动窗口（SlidingWindow）作为受控基线，并与七个全上下文模型在相同输入上比较。论文的主张是：只有把所有范式放在同一份输入上，才能区分“范式优势”与“输入/预处理差异”。

基准侧的对标对象有四个：LongMemEval（Wu et al., 2025）与 BEAM（Tavakoli et al., 2025）为纯文本；Mem-Gallery（Bei et al., 2026）加入图像但无音频与视频；ATM-Bench（Mei et al., 2026）覆盖图像、视频与邮件但缺音频。论文据此把自身定位为“首个同时覆盖图像/音频/视频、且带媒体依赖验证与内容级检索诊断的长期记忆基准”。

评估方法学上，本文与 LLM-as-a-judge 传统直接相关：用 GLM-5.2 同时担任答案判分与检索判分，并用 650 条独立人工标注做一致性验证；同时对生成模型族偏差做了补充实验（用 GPT-5.5 重新生成子集，检验范式排序是否保持）。这一线索与近期“评判器可靠性”研究呼应，但论文把它们作为附录级证据而非主贡献。

Q3: 论文如何解决这个问题？

论文的解法是一套“数据构建 + 度量设计 + 受控扩展 + 统一评测”的四段式方案。

1）分层生成的多会话对话。数据由层级化流水线产出：先构造角色与多模态素材，再规划跨会话的叙事与事件演化，最后生成问答。每个多模态文件都挂有两类附属信息：一是 caption（完整感知描述），生成流水线用它来规划对话与问题，但从不写入对话本身，从而保证媒体内容不能从文本中被直接读到；二是 context hint（非感知性线索），用于在不泄漏感知细节的前提下维持对话连贯。这一“双轨媒体表示”是防泄漏与可诊断性的共同基础。

2）任务类型与证据闭包。基准包含 8 类任务，检索片段中明确出现的缩写至少有 SH（单跳）、MH（多跳）、REF（证据缺失时应拒答）、SUM（总结）、ADV（应拒绝虚假前提）；其中 REF 在证据缺失时给分给“拒答”，SUM 也可部分依赖对话文本，ADV 则对识破错误前提并拒绝作答给分。题目构造时对每个问题生成多个候选，并选择在“证据闭包”约束下难度最大的版本——即推理链的每一跳都必须能从对话历史中被验证。

3）防泄漏过滤。凡纯文本模型仅凭对话文本即可答对的题目会被剔除，从机制上保证“答对”需要真正使用媒体。这是本文相对于只做模态堆叠的基准最实质的差别之一。

4）内容级检索指标。提出 Clue Coverage 与 Entry Relevance 两个 LLM 判分指标，直接评判“召回内容是否覆盖了回答所需的线索”“召回条目是否与问题相关”，而不依赖条目 ID 是否命中。这样 RAG 的原始分块与记忆系统的重写条目可以放到同一把尺子上量，并且可以与答案分数并列，形成“存储—检索—生成”的三段诊断。

5）受控上下文扩展。通过注入与证据无关的干扰会话，把上下文从 128K 逐级扩到 1M token，同时保持证据位置与答案不变；这使得“上下文变长”成为单一变量，而不是随数据规模一起漂移的混杂项。

6）统一评测协议。共 9 种方法、3 类范式：长上下文（SlidingWindow）、RAG（NaiveRAG、MultimodalRAG、UniversalRAG）、记忆（GenerativeAgents、NeuralGraph、AUGUSTUS、AMem、Mem0）；其中四种原生支持多模态的方法（MultimodalRAG、UniversalRAG、NeuralGraph、AUGUSTUS）各测 caption 与 raw 两种模式，得到 9+4=13 种配置。默认设置：记忆构建用 Qwen3.5-35B-A3B，答题用 Gemini-3-Flash，每次查询取 K=10 条，主实验跑 128K 档（103 个角色、2,719 个 QA），GLM-5.2 担任评判；跨主干与跨档比较时，只使用在所有被比较设置下都有效的问题子集，以控制题目层面的选择偏差。

Q4: 论文做了哪些实验？

论文围绕五个研究问题组织实验。

RQ1（范式对比）：在相同输入上比较长上下文、RAG、记忆三类共 9 种方法、13 种配置，考察多模态长期记忆任务上的整体表现与任务类型差异。

RQ2（媒体处理方式）：对 MultimodalRAG、UniversalRAG、NeuralGraph、AUGUSTUS 这四种原生多模态方法，分别测试 caption 模式（先把媒体转成文本再存储）与 raw 模式（用多模态嵌入直接索引原始媒体），比较同一方法在两种模式下的差异，并用案例研究定位失败机理。

RQ3（检索数量与质量）：改变每次查询召回的条目数 K，并分析检索质量（Clue Coverage / Entry Relevance）与最终 QA 表现之间的关系，回答“多召回是否总是更好”“检索分高是否必然带来答案分高”。

RQ4（上下文扩展鲁棒性）：在 128K 到 1M 的四档上下文上，通过注入无关干扰会话扩展历史长度而固定证据与答案，观察各方法随上下文增长的退化曲线。

RQ5（精度—计算权衡）：比较各方法在准确率与计算开销之间的取舍，为实际部署提供参考。

实验配置方面：默认记忆构建主干为 Qwen3.5-35B-A3B，QA 主干为 Gemini-3-Flash，K=10，主实验在 128K 档（103 个角色、2,719 个 QA）上运行，评判器为 GLM-5.2；跨主干与跨档比较时采用“在所有被比较设置下均有有效结果”的问题子集（附录 D.2）。

验证实验有三类：其一，评判器人工校验——抽取 650 条样本由人工标注，与 GLM-5.2 及另一模型（Kimi）的判分做逐项一致率比较，并按任务类型（如 SH、MH）分列，结论是答案与检索分数与人工判断总体一致，但不同任务难度下一致率有差异；其二，生成模型族偏差检验——用 GPT-5.5 重新生成一部分对话与问题，检验范式排序是否保持（附录 B.7）；其三，证据分布分析——对 128K 档下 2,412 个非 SUM 题目的 10,455 个线索轮次统计其会话内相对位置，考察证据是否集中在会话前段或后段（附录 B.9），并单独报告视频覆盖情况。

Q5: 发现了什么实验现象？

1）范式之间是“分工”而非“碾压”。最强的全上下文模型总体得分最高，但简单检索在单跳事实查找上反而更好。这暗示长上下文模型擅长跨会话整合与抽象，而定向检索在“定位单点事实”上更精准；两类方法的失败模式不同，不能用一个总分互相替代。

2）媒体处理方式存在清晰且一致的方向性结论。在四种同时支持 caption 与 raw 的方法中，caption 模式全面优于索引原始媒体。这是一个跨方法一致的趋势，而不是个别实现的偶然。

3）但 caption 的优势伴随可解释的代价，且案例研究给出了三类失败模式：其一，caption 把媒体转成文字时会保留粗粒度描述却丢掉后续问题所需的细节——例如存储的音频描述对音乐给出了概括性说法，却丢失了问题真正要问的听觉属性；其二，raw 模式虽然保住了原始感知信息，但检索端要用文本 query 去匹配媒体嵌入，精确匹配能力弱，可能根本召回不到目标条目；其三，即使检索正确，QA 模型也可能误读已经拿到手的媒体。这三类失败分别对应“存储有损”“检索不准”“生成误读”，正好验证了内容级检索指标的必要性。

4）一个反直觉的细粒度结果：raw 模式并非全面落后，它在 REF（证据缺失需拒答）任务上得分更高。合理推断是：保留原始媒体让系统更难“编造出文本证据”，从而在需要判断“证据不存在”时更保守、更准确；而 caption 可能把不存在的信息以文字形式补全，诱发过度作答。

5）检索数量呈单调正向趋势。增大每次查询的召回条目数 K 对每一个被测配置都有帮助，说明在这些任务上瓶颈更多在“召回不全”而非“上下文被稀释”。这与长上下文场景下“噪声干扰”常见的负面结论形成张力，值得注意其成立条件是 K 从较小值增大、且证据分布相对分散。

6）记忆构建模型的规模没有带来一致收益。换用更大的 LLM 来做记忆抽取与组织，并未稳定提升下游表现，说明当前记忆系统的瓶颈可能不在“抽取模型的智力”，而在索引结构、检索匹配与信息保真度上。

7）评判器可靠性呈现任务难度依赖。人工校验显示答案与检索判分总体与人工一致，但按任务分列后，不同任务的一致率差异明显（多跳类任务的参考一致率显著低于单跳类），说明多跳与主观性较强的任务上 LLM 判分噪声更大，相关结论应打折看待。

8）关于上下文扩展（RQ4）与成本（RQ5），检索片段只披露了研究设计而未给出具体趋势数值，此处存在信息缺口，不宜推断具体斜率或拐点。

Q6: 有什么可以进一步探索的点？

1）紧凑索引 + 原始媒体回访。作者在结论中明确提出，未来系统可能受益于“紧凑索引但仍保留对原始媒体的访问”的混合结构——即用文本摘要做粗检索、再回到原始音视频做细验证。这直接对应 caption 丢细节与 raw 匹配差这一对矛盾，是一个有明确抓手的方向。

2）更强的答案生成端。案例研究表明存在“检索正确但读错”的失败，这意味着在检索之外单独优化多模态阅读理解（尤其是音频属性的细粒度理解）可能带来独立收益，而不必都归咎于记忆结构。

3）从合成走向真实长期交互。作者自陈对话是合成的，生态效度待验证；用真实用户跨天跨月的多模态历史（含噪声、重复、指代漂移、话题漂移）重建基准是自然的下一步。

4）解耦式评估。当前分数是端到端指标，混合了保持、检索与推理；把三者拆成可独立度量并交叉验证的指标组（例如固定检索结果只测生成、固定生成只测检索）可以让失败归因更清晰。

5）跨模型族生成以消除偏差。Gemini 生成对话与问题、Gemini 系统得分最高，虽然 GPT-5.5 子集保持了范式排序，但仍不能完全排除模型族偏差；系统性做法是每个模型族各生成一份平行数据并做交叉评测。

6）把检索诊断指标用作训练信号。Clue Coverage 与 Entry Relevance 目前只是评估量，若可作为奖励或过滤器用于记忆构建与检索器训练，可能形成闭环改进。

7）检索深度与上下文长度的联合最优。K 增大普遍有益、上下文增长带来退化，两者存在成本约束下的联合调参问题，可研究自适应 K 与分层召回策略。

8）扩展到更多模态与更多语言。当前覆盖图像、音频、视频，尚未涉及屏幕操作、文档版面、传感器流等智能体常见输入；跨语言、跨文化的记忆一致性也是空白。

9）记忆的“更新与遗忘”。真实交互中信息会被更正与过期，基准若要考察“记忆是否被正确更新”，需要专门设计冲突证据与时间衰减场景。

Q7: 总结一下论文的主要内容

论文的主线可以概括为：先指出长期多模态智能体记忆评估的三个结构性缺陷，再针对每个缺陷给出一个设计，最后用一次大规模横向评测把结论落回“不同范式各有短板”。

第一段是问题定位。多模态智能体需要在数天到数月的交互中记住用户说过什么、展示过什么、播放过什么。现有工作沿四条线推进：RAG 按需检索历史、认知启发系统把经验压缩重组为结构化记忆、插件式记忆框架提供通用长期记忆层、长上下文模型直接吞下整段历史。但评估侧跟不上：LongMemEval 与 BEAM 只有文本，Mem-Gallery 有图像但缺音频与视频，ATM-Bench 有图像、视频与邮件但缺音频且不在对话设定内——没有一个基准同时覆盖三种媒体，也没有一个基准验证“题目是否真的必须看媒体”。此外，聚合分数把检索失败与生成失败混在一起，而传统检索指标又依赖条目 ID，一旦记忆系统重写或合并条目就失效，导致跨范式不可比。

第二段是基准构建。OmniMemBench 由层级化流水线生成多会话对话，媒体（图像、音频、视频）与对话交织出现。每个媒体文件带两份附属信息：一份完整感知描述（caption），只用于规划对话与问题、从不写进对话；一份非感知性上下文提示（context hint），用于维持对话连贯而不泄漏感知细节。这一设计让题目既自然又不可被纯文本捷径攻破。数据规模为 103 个角色、6,655 个 QA、8 类任务、四档上下文。任务构造时对每题生成多个候选，在“证据闭包”约束下选择最难版本——推理链每一跳都可从历史中被验证。随后用防泄漏流水线剔除纯文本模型仅凭对话即可答对的题目。检索片段中明确出现的任务类型包括 SH（单跳）、MH（多跳）、REF（证据不足需拒答）、SUM（总结）、ADV（拒绝虚假前提），且 REF/SUM/ADV 的给分规则分别对“正确拒答”“允许使用对话文本”“识破错误前提”做了差异化处理。

第三段是度量设计。论文提出 Clue Coverage 与 Entry Relevance 两个 LLM 判分指标，直接评判被召回内容对回答所需线索的覆盖程度与条目相关性，而不是判断条目 ID 是否命中。这样 RAG 的原始分块与记忆系统重写后的条目可以放在同一尺度上比较，并且与答案分数并列，形成“存储—检索—生成”的分段诊断。上下文扩展通过注入无关干扰会话实现，证据与答案保持不变，长度从 128K 扩到 1M token，使“上下文变长”成为单一自变量。

第四段是评测执行。共 9 种方法、3 类范式：长上下文（SlidingWindow）、RAG（NaiveRAG、MultimodalRAG、UniversalRAG）、记忆（GenerativeAgents、NeuralGraph、AUGUSTUS、AMem、Mem0）。四种原生多模态方法各测 caption 与 raw 两种模式，合计 13 种配置；另加 7 个全上下文模型。默认记忆构建用 Qwen3.5-35B-A3B、答题用 Gemini-3-Flash、K=10、主实验在 128K 档（2,719 个 QA）、GLM-5.2 评判；跨主干与跨档比较采用在所有设置下均有效的问题子集。实验围绕五个研究问题展开：范式对比、媒体处理方式、检索数量与质量、上下文扩展鲁棒性、精度—计算权衡。作者用 650 条人工标注验证评判器，并用 GPT-5.5 重新生成子集检验范式排序是否受生成模型族影响；附录还统计了 128K 档下 2,412 个非 SUM 题目的 10,455 个线索轮次的会话内位置分布与视频覆盖情况。

第五段是结论与边界。主要发现是：最强的全上下文模型总体得分最高，但简单检索在单跳事实查找上更优；caption 模式在四种同时支持两种模式的方法中全面优于 raw，但案例研究揭示了三类失败——caption 丢感知细节、raw 检索漏目标条目、QA 模型误读正确检索到的媒体；增大 K 对每个配置都有帮助，而更大的记忆构建模型没有一致收益。作者由此建议未来系统采用“紧凑索引 + 原始媒体可回访”的混合结构，并配合更强的答案生成。局限包括：对话为合成、分数是端到端的混合能力度量而非记忆能力的孤立测量、Gemini 生成且 Gemini 得分最高带来的模型族偏差（虽有 GPT-5.5 子集证据但未完全排除）、人工验证只覆盖采样输出。

## 推荐指数

★★★★☆（4/5）
- 推荐理由：与画像中的“agent”方向直接相关：论文讨论的正是长期记忆型智能体如何存储、检索与使用跨会话的多模态历史，可作为记忆模块选型与评估设计的参考。

## 基本信息

- 作者：Junhan Shi, Qiyi Wang, Zhenning Shi, Xiongwei Wu, Ming Ma, Baoqi Pei, Yong Jiang, Qing Li, Weigao Sun, Yiran Zhong, Steven Hoi
- 机构：阿里巴巴集团通义实验室（Tongyi Lab, Alibaba Group）；依据正文脚注“Work done during internship at Tongyi Lab, Alibaba Group”推断，作者列表中亦包含阿里巴巴相关人员。
- 来源：arxiv
- 主题/分类：cs.AI
- 日期：2026-11-30
- 推荐级别：**推荐阅读**
- 解析来源：PDF 全文
- 生成模型：openai-compatible / deepseek-v4-flash
- arXiv ID：`2611.41580v1`
- 解析说明：本报告已结合 PDF 全文结构做自动提炼。 已结合全文切块语义检索证据生成。 当前精读正文已将用户兴趣 embedding 检索链路作为主要证据排序信号之一。 本次生成优先参考了 PDF 语义检索命中的 96 个片段（主要落在 Introduction、Results、Conclusion），并按 field_evidence_map 将各字段锚定到对应证据；heuristic_draft 中若干被错置于 core_method/main_contributions 的片段（实为参考文献区的判分规则与附录统计）已按语义重新归位到 solution_approach 与 experiments；同时提示该稿件元数据与模型命名（NeurIPS 2026、GLM-5.2、Gemini-3 等）表明其为较新预印本，具体数值与结论应以最终版本为准。
