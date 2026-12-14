# 一. 原文 (LLaHo)

[[LLaHo.pdf]] ( _Towards 3D Human-Object Interaction Understanding_ )

- 作者/单位：**匿名**（CVPR 2026 双盲投稿，Paper ID `xxxx`，PDF 中无作者、单位、致谢）
- 会议：CVPR 2026 投稿版（CONFIDENTIAL REVIEW COPY），全文 **4 页**（含 11 条参考文献）
- arXiv / 开源：投稿版未给出（无 arXiv 编号、无代码链接）
- 阅读说明：本笔记依据的是 239 KB / 4 页的**匿名投稿节选**，不是完整论文。该版本的状况：Figure 2、Figure 3 只有 "Enter Caption" 占位；Related Work 的 "3D represtantion learning" 与 "Large vision language model" 两小节**只有标题、没有正文**；**完全没有实验章节**（无表格、无 baseline、无一个结果数字）；参考文献仅 11 条，且正文多处是 `L[]`、`[?]` 这类空引用。下文凡文中没有的内容，一律标"投稿版未给出"，不做补写。
- 一个值得先记住的现象：同一篇稿子里模型被叫过 **LLaHo / HOI-VLM / LLaMMo**，数据集被叫过 **LLaHo-HOI / LLaHo Dataset / 3D-HOI-Lang**，benchmark 被叫过 **LLaHo-Bench / LLaMI-Bench**，第 4 节标题还写成 "LLaVerse with LLaMI-Bench"。这是投稿版未清洗的痕迹，读的时候以"人-物 3D 交互 + 语言"这条主线为准。

# 二. 一句话概要

LLaHo 想把"人 + 物体 + 3D 几何 + 语言"塞进同一个 LLM：用 SMPL-H 人体序列和物体 mesh 顶点做**双流编码**，用 Interaction-Aware Selector 按"人与物体特征的相关性"挑出交互关键帧，用 M3Former（TempFormer + SocFormer + TSTalker）建模"时间 × 人 × 物"的依赖，再经 Crosser 与 Language-Attention 把交互特征对齐到词嵌入空间，最后交给 LLM 做开放式的 HOI 理解；配套构造 1,000+ 段带文本的 3D HOI 数据和 LLaMI-Bench。但投稿版只写到方法与数据构造，**实验部分整章缺失**。

# 三. 背景与动机

## 3.1 3D HOI 理解要解决什么

输入是一段**物理落地的 3D 场景序列**：每帧包含若干人的 SMPL-H 参数和若干物体的 3D mesh 顶点；输出不再是"HICO-DET 里的 600 类三元组"，而是**开放语言**——描述、问答、因果推理。作者点明的应用：机器人抓取与操作、运动表现分析、人机协作、沉浸式虚拟训练、医疗与 AR/VR、监控。

关键区别在于"jointly reason about **geometry, semantics, and physical contact**"：不止认出"人在喝水"，还要知道手在杯子的哪个位置、杯子怎么随人移动。这正是 2D HOI 检测框给不出的东西。

## 3.2 为什么现有 HOI 检测 / 视频 HOI 不够

| 路线 | 代表 | 作者认为的不足 |
| --- | --- | --- |
| 图像 HOI 检测（closed-set 三元组） | HOTR、QPIC、GEN-VLKT（HICO-DET / V-COCO）、RLIP、HOICLIP、UniHOI、DiffusionHOI | 输出是 `<人, 动词, 物体>` 标签，**无 3D、无接触几何、无时序**，也不能回答开放问题 |
| 视频 HOI（含意图识别） | MUREN、HOI4ABOT | 引入了时序与动作意图，但仍**限定闭集**，缺 3D 感知，无法做开放问答与因果推理 |

所以作者的定位不是"把 HOI 检测做得更准"，而是**换任务**：从分类转向"几何接地的开放式交互理解"。这一点在 Related Work 里写得最清楚——整段 HOI 检测综述只是用来垫"这些方法解决不了本文的问题"。

## 3.3 为什么 motion-LLM 也不够

- MotionGPT、MotionLLM：先用 **VQ 向量量化**把动作序列变成离散 token 再喂 LLM；
- LLaMo：**去掉 VQ**，直接把动作序列连续嵌入 LLM，效果更强（本文的人体编码器就直接复用它）。

但这一整条线都是 **human-centric**：只有骨架/动作，没有物体、没有接触、没有场景。而现实里的"喝水""打篮球"本质上是**连续且有结构的人-物交互**。这就是本文的空位。

## 3.4 两个具体缺口（原文的 problem statement）

1. **数据缺口**：缺少同时标注**物体动力学**与**文本描述**的大规模 3D 动作数据集；现有数据集不显式建模物体轨迹与物理接触。
2. **建模缺口**：HOI 需要在人体运动与物体运动学之间做**结构化时空推理**，这比 HOI 检测/分类难得多（原文引 Cg-HOI 作对比）。

## 3.5 贡献（原文三条）

1. 一个带语言标注的大规模 3D HOI 数据集，支持"几何—语言"统一评测；
2. 一个**retrieval-augmented** 的动态交互建模 baseline，把语义推理与几何对齐接起来；
3. 一套多维评测：**三类任务、八项指标**，另加主观评分（fluency、accuracy、detail richness）。

# 四. 方法

## 4.1 总览：两套说法，需要分开读

- **Intro 的说法**：dual-branch + retrieval——global branch 从语言生成人体动作，local branch 从 **dynamic interaction memory bank** 检索"动作-物体"对，检索结果当细粒度监督，保证接触模式真实、时序一致。
- **Sec.3 的说法**：四个模块——3D Feature Encoder（提特征）→ Interaction-Aware Selector（去时间冗余）→ M3Former（建模交互）→ Crosser（对齐语言）。

**这两个描述在投稿版里没有接上**：memory bank、检索、global/local 分支在第 3 节之后再没出现，第 3 节也没有任何"生成动作"的输出头。我的判断是：intro 写的是完整系统的设想（可能来自另一版稿子），Sec.3 写的是实际实现的理解链路。下面的方法部分按 Sec.3 展开。

## 4.2 3D Feature Encoder：人体流与物体流

输入两种形态：视频，或"物体 mesh + SMPL-H 序列"。视频输入时先用预训练模型重建 3D 场景 $S=\{s_1,\dots,s_t\}$，每帧 $s_i=\{h^i_1,\dots,h^i_m,\ o^i_1,\dots,o^i_n\}$。

- **人体**：$h=(\theta,\beta,t)$，即 pose **72D**（轴角）+ shape **10D** + translation **3D**；编码器**直接复用 LLaMo 的预训练 motion encoder，不微调**，输出 $Z_h\in\mathbb{R}^{M\times T\times H}$（$M$ 人、$T$ 帧、$H$ 维）。
- **物体**：模板 mesh 经旋转（轴角转矩阵）+ 平移得到每帧 3D 顶点，交给预训练 **3D point encoder**，输出 $Z_O\in\mathbb{R}^{N\times T\times H}$。

要点：人体与物体**各用各的编码器、共享同一个特征维度 $H$**，后面所有融合都发生在 $H$ 维空间里——这是"两种 token 能进同一个 LLM"的前提。

## 4.3 Interaction-Aware Selector：把 $T$ 帧压成 $T'$ 帧

动机很直白：逐帧特征在时间上**稀疏冗余**（一段 5 秒的"拿杯子"，真正决定交互的只有接触前后的几帧），全送进 LLM 既贵又稀释信号。做法是先对所有物体特征取平均，再与人体特征做逐元素注意力，得到"每一帧对这个人有多重要"：

$$\hat{S}=\mathrm{Softmax}\{P[Z_h\odot P(Z_O)]\},\qquad
F^i_h=\mathrm{TopK}_{T\to T'}\big(Z^i_h,\ \mathrm{softmax}_T[\phi(P_p(\hat{S}^{\top}))]\big)$$

物体侧同理得 $F^i_o$，拼接成第 $i$ 个人的交互特征 $F^i_M=[F^i_h,F^i_o]$。$P(\cdot)$ 为平均池化，$P_p$ 为帧维池化，$\phi$ 为打分函数（原文未给具体形式）。

**注意两个含糊处**：一是 $\hat{S}$ 同时被当作"注意力矩阵"和"帧重要性向量"用，维度上说不圆；二是 TopK 的 $K$ 与 $T'$ 取值、以及"重要性"是否按人独立计算，投稿版都没给。

## 4.4 M3Former：时间、社会、融合三件事

### TempFormer（时间维）

三个并行的 multi-head attention 分支，**共享同一个 $Q$，只在 $K,V$ 的构造上不同**：

| 分支 | 作用 |
| --- | --- |
| Selective Attention | 稀疏时间注意力，压长序列冗余（对应 Selector 之后的 $T'$ 帧） |
| Global Attention | 保留全局上下文，兼作特征一致性约束 |
| Local Attention | 只看短时窗，抽细粒度动作细节 |

三支互补：一支防"漏关键帧"，一支防"丢全局节奏"，一支保局部精度。这是很典型的"多尺度时间 + 稀疏"组合，工程上合理但不算新。

### SocFormer（人-物、人-人维）

以每个人为交互中心做 cross-attention：$Q=F^i_h$，$K,V=F^i_o$——先让每个人的表示"吸收"他所操作的物体。然后把时间维与人维转置，对**每帧内的 $P$ 个人**做 self-attention，得到社会交互表示 $\hat{I}_S\in\mathbb{R}^{T'\times P\times H}$。

**这里有个概念混用**：小节开头说要建模"人-物交互"，但实际两步一步是人-物 cross-attention、一步是**同一帧内人与人**的 self-attention；对"多人 — 多物体"的对应关系（谁在拿哪个物体）没有显式建模，只靠 attention 隐式学。

### TSTalker（时间-社会融合）

$$\hat{I}_T,\hat{I}_S \;\to\; [Z_T,Z_S],\quad Z_{TS}=\mathrm{BiCrossAttn}(\hat{I}_T,\hat{I}_S),\quad Z_S+f(Z_T^{\top})$$

双向 cross-attention 让时间流与社会流互看，再把转置后的时间输出并回社会流；最后在每个时间步做 **person-aware aggregation**，得到一条融合 token 序列，作为进 LLM 的统一嵌入。

## 4.5 Crosser 与 Language-Attention：怎么变成 LLM 能吃的 token

- **Crosser**：两层双向 cross-attention 的轻量模块，在进 LLM 解码前先把聚合后的动作特征与**语言 embedding** 对齐——即"早期融合"，而不是等 LLM 内部再对齐。
- **Language-Attention**：把文本标签 $L\in\mathbb{R}^{H}$ 扩展成 $L'\in\mathbb{R}^{T\times H}$，以 $L'$ 为 $Q$、压缩特征 $E_c$ 为 $K,V$ 做 cross-attention，目的是**最小化特征到文本 embedding 的距离**，让特征"长得像词向量"，从而被 LLM 自然处理。

这条链路（人体 token ‖ 物体 token → 融合 token → 语言对齐 token → LLM）就是本文"人体与大模型怎么结合"的答案，也是全文最实质的部分：

| 环节 | 张量 | 进 LLM 的形态 |
| --- | --- | --- |
| 人体流 | $Z_h\in\mathbb{R}^{M\times T\times H}$ | 经 Selector 压成 $F_h\in\mathbb{R}^{M\times T'\times H}$ |
| 物体流 | $Z_O\in\mathbb{R}^{N\times T\times H}$ | 压成 $F_o\in\mathbb{R}^{N\times T'\times H}$ |
| 交互融合 | $\hat{I}_T,\hat{I}_S\to Z_{TS}$ | person-aware 聚合后成定长 token 序列 |
| 语言对齐 | $L'\in\mathbb{R}^{T\times H}$ 作 $Q$ | 与词嵌入同空间，直接拼进 prompt |

## 4.6 数据构造：3D-HOI-Lang

由三个已有数据集拼成（**没有自己采集**）：

| 来源 | 内容 | 本文的处理 |
| --- | --- | --- |
| **BEHAVE** | 自然环境下的 3D 人-物交互，带人体、物体、**接触**标注 | 沿用 HOI-DIFF 的处理流程，配多样化文本描述 |
| **HOI-M3** | 多人 — 多物体交互 | 切成短片段，用 **LLM 生成**文本标注 |
| **GRAB** | 抓取动作 | 沿用 TriDi 的做法，作补充 |

规模口径在稿子里不统一：摘要说 "first large-scale human-object 3D motion dataset"（名为 LLaHo-HOI），Intro 说 "over **1,000** 3D HOI sequences"（名为 LLaHo Dataset），第 4 节又叫 3D-HOI-Lang。**除"1,000+"外没有任何规模细节**（序列总时长、文本条数、train/val/test 划分均未给出）。

## 4.7 评测协议：LLaMI-Bench

作者的立场是：BLEU/CIDEr 这类指标只看表面匹配，测不出"交互推理"，所以自己定义维度。

| Track | 五个核心维度 | 场景 |
| --- | --- | --- |
| **LLaMI-Bench-Life** | Interactivity (IN)、Semantic Consistency (SC)、Causality Awareness (CA)、Role Modeling (RM)、Coordination (CO) | 日常群体交互；考关系结构、语义对齐、时序因果、角色推断、行为协同 |
| **LLaMI-Bench-Sports** | Temporal Accuracy (TA)、Action Recognition (AR)、Interaction Understanding (IU)、Spatial Awareness (SA)、Narrative Coherence (NC) | 足球、乒乓球、拳击；维度由"多个团队项目的职业教练"参与定义 |

Sports 还有一套**解说风格**的主观维度：Key Events (KE)、Technical Detail (TD)、Tactical Analysis (TA)、Emotional Expression (EE)、Style (SE)，因主观性强**只报总分**。

两处需要注意：Life 的五个维度号称"受认知科学原理启发"，但支撑引用全是 `[?]`；Sports 里 **TA 同时指 Temporal Accuracy 和 Tactical Analysis**，缩写冲突。此外贡献里说"三类任务八项指标"，但**八项指标具体是哪八个、怎么归到三类（motion generation / action recognition / multimodal retrieval），投稿版没有列出**。

# 五. 实验

**投稿版没有实验章节。** 第 4 节结束后直接是 References，全文 4 页。作者只在摘要与贡献里给了结论性表述：

- "consistently outperforms strong baselines and large vision models"——**无任何数字支撑**；
- "eight metrics across three categories" + 三项主观评分——**无指标定义、无结果**；
- 声称在 motion generation、action recognition、multimodal retrieval 三类任务上建立 baseline——**无 baseline 名单、无表格**。

| 应有的内容 | 投稿版状态 |
| --- | --- |
| 实现细节（LLM 主干、参数量、训练目标/损失、优化器） | 未给出（正文连一个损失函数都没写） |
| 与 SOTA 的定量对比 | 未给出 |
| 模块消融（Selector / TempFormer / SocFormer / TSTalker / Crosser） | 未给出 |
| 主观评分的打分方式与结果 | 只提"包含"，无结果 |
| 八项指标的名称与归属 | 只有数量 |
| 数据集统计与划分 | 只有 "over 1,000 sequences" |

因此这篇稿子目前**只能当方法草案读**，任何"SOTA""超过 LVM"的说法都不具备可验证性。

# 六. 评价

## 6.1 优点

1. **问题选得准**：把 HOI 从"闭集三元组检测"推到"3D 几何接地的开放语言理解"，并明确指出 motion-LLM 全线 human-centric 的空位，这个 gap 是真实且重要的。
2. **接口设计清楚**：人体流（SMPL-H，复用 LLaMo 编码器）+ 物体流（mesh 顶点，point encoder）共享 $H$ 维，再经 Selector 压时间、M3Former 融时空人、Crosser 对齐语言——"两种模态怎么变成 LLM 的 token"这条链在概念上是完整可实现的。
3. **Selector 的动机正确**：交互的关键信息集中在接触前后少数帧，用"人-物特征相关性"挑帧比均匀采样有道理，也确实省 token。
4. **评测维度有想法**：用 IN/SC/CA/RM/CO 这类社会认知维度替代 BLEU，思路比单纯刷 CIDEr 更贴近"交互理解"。
5. 数据全部复用 BEHAVE / HOI-M3 / GRAB 并补文本，**没有靠自采数据刷规模**，路线务实。

## 6.2 局限

**作者自述（或可从正文直接推出）**

- 数据集"缺少细粒度文本描述"是本文自己承认的起点困难，因此 BEHAVE 用 HOI-DIFF 流程、HOI-M3 直接**用 LLM 生成标注**——标注质量的上限就是那个 LLM。
- 视频输入依赖"预训练模型重建 3D 场景"，重建误差会一路传进理解（文中未讨论）。
- 人体编码器**冻结不微调**（沿用 LLaMo），意味着人体表示并未针对 HOI 任务适配。

**我的判断**

- **稿子本身不完整**：无实验、无损失函数、无 LLM 主干说明、图 2/3 是占位符、Related Work 两个小节空白、11 条参考文献里 LLaMo 是 `L[]`。以投稿版论，它还不构成一篇可评审的论文。
- **两套叙事没合上**：intro 的 retrieval + memory bank + 动作生成分支，与方法章节的 encoder→selector→M3Former→Crosser 完全对不上；名字在 LLaHo / HOI-VLM / LLaMMo / LLaVerse 之间反复漂移。要么是章节从不同稿子拼来，要么是大幅改写后没同步。
- **"人-物"其实弱于"人-人"**：SocFormer 真正做的是帧内多人 self-attention，多人多物体之间的**对应关系（谁拿哪个物体）**没有显式建模；物体只在 Selector 里以"全体物体平均特征"出现，多个物体时会被抹平。
- **生成与理解混在一起**：摘要与 intro 反复讲 motion generation（global branch 从语言生成动作），但方法章节没有任何生成头或生成损失。3D HOI **理解**与**生成**是两种任务，混着讲会让贡献边界模糊。
- **规模存疑**："over 1,000 sequences"对一个号称 "first large-scale" 的数据集偏小（BEHAVE 本身即有 300+ 段、GRAB 有 50 类抓取），且跨三个数据集拼接会带来**骨架参数化、物体模板、坐标基准**不一致的问题，正文未提任何统一处理。
- **评测维度未落地**：五个社会认知维度怎么算分（人工打分？LLM-as-judge？）完全没写，这类主观维度如果不给协议，复现无从谈起。

## 6.3 与已有笔记的关系

| 相关笔记 | 关系 |
| --- | --- |
| [[Part18 LLaMo]] | 直接的上游：LLaHo 的人体编码器**原样复用 LLaMo 的预训练 encoder 且不微调**；LLaMo 用连续自回归 token 替掉 VQ，LLaHo 则把这条表示线从"只有人"扩到"人 + 物" |
| [[Part11 SMPL]] | 人体侧的输入参数化：$(\theta,\beta,t)$ = 72D pose + 10D shape + 3D translation，就是 SMPL-H 的标准参数 |
| [[Part12 HMR]] | 视频输入时 SMPL-H 序列与物体位姿的来源；LLaHo 假定这些已被重建好，重建质量直接决定上限 |
| [[Part15 CONTHO]] | 同一问题的"重建侧"解法：CONTHO 联合重建人与物体并用接触精化；LLaHo 是"理解侧"，把重建结果当输入。两篇正好构成 pipeline 的上下游 |
| [[Part16 RoHOI]] | 对照物：RoHOI 做的是 HOI **检测**的鲁棒性 benchmark（2D、闭集），恰好是 LLaHo 明确要越过的范式 |
| [[Part29 FiGMo]] | 互补的两端：FiGMo 只做骨架、把"加物体/接触"列为 future work；LLaHo 正是那个"加物体"的方向。两篇对读可以写"motion-LLM 要不要物体"的对照 |
| [[Part19 InfiniteDance]] | 生成侧参照：LLaHo intro 的 global branch（语言→动作）与 InfiniteDance 的文本驱动 3D 舞蹈生成是同类问题，但 LLaHo 投稿版没实现它 |
| [[Part07 LLava]] | 同属"编码器 + 投影/对齐层 + LLM"范式，LLaHo 只是把图像换成"人体序列 + 物体 mesh"双流 |

# 七. 结论与可延伸的点

**结论**：LLaHo 提出了一条清晰的技术路线——**把 3D 人体运动与物体几何各自编码成 token，经"关键帧选择 → 时空-社会融合 → 语言对齐"后送进 LLM**，并配套一个复用现有 3D HOI 数据集的标注方案与一套社会认知导向的评测维度。它的价值目前主要在**问题定义与接口设计**上：明确指出 motion-LLM 的 human-centric 盲区，并给出了"物体怎么进 LLM"的一种具体接法。但投稿版缺实验、缺损失、缺实现细节，模型名与模块叙事都不统一，**尚不能据此判断方法是否真的有效**。

**可以延伸 / 值得讨论的点**：

1. **补上"谁拿哪个物体"**：现在是全体物体平均 + 帧内多人 self-attention，可换成显式的**人-物二分匹配**或 contact-aware 的 cross-attention（可直接借 CONTHO 的接触先验）。
2. **Selector 的可解释化**：挑出的 top-K 帧如果正好落在接触瞬间，就是很强的证据；这一条只需可视化就能验证，成本极低，是复现时第一个该做的实验。
3. **理解与生成分家**：把 intro 里那条"语言 → 动作"的生成分支单独做成一篇（对齐 InfiniteDance 那条线），理解侧只保留判定与问答，贡献会更干净。
4. **评测协议要落地**：IN/SC/CA/RM/CO 若用 LLM-as-judge，需要报与人工评分的一致性（如 Cohen's $\kappa$），否则"比 BLEU 更好"只是主张。
5. **跨数据集统一的隐患**：BEHAVE / HOI-M3 / GRAB 的物体模板与坐标系不同，拼在一起训练时物体 token 的语义是否一致，是这类"拼数据"工作最容易翻车的地方，值得单独做个 sanity check。
