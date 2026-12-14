# 一. 原文 (LLaVA)

[[LLava.pdf]] ( _Visual Instruction Tuning_ )


# 二. 一句话概要



# 三. 背景与动机

## 3.1 两条路线：桥接越轻，越依赖数据

| 路线 | 代表 | 视觉→语言桥接 | 训练信号 | 交互性 |
| --- | --- | --- | --- | --- |
| 冻结 ViT + 重桥接 | Flamingo | gated cross-attention 插进 LLM 各层 | 图文对 / 交错图文 | 少样本强，但没显式跟指令训练 |
| 冻结 ViT + 可学习 query | BLIP-2 | Q-Former（32 query）+ 冻结 LLM，两阶段 | 图文对 | 参数效率高，回答偏"描述"而非"执行指令" |
| **视觉指令微调（本文）** | LLaVA | 冻结 ViT + **单个线性层**，无桥接预训练 | 595K 图文对（仅对齐）+ 158K GPT-4 指令数据 | 多轮对话、按指令推理，可复现 |
| 闭源助手 | GPT-4V | 未公开 | 未公开 | 最强，但不可复现 |

共同点是**视觉编码器都冻结**，分歧在"桥接多复杂"与"第二阶段拿什么信号训"。Flamingo/BLIP-2 把力气花在结构上（cross-attention、Q-Former 都要单独预训练），LLaVA 把桥接压到极限、力气全押数据——这是全文的方法论主张。

## 3.2 为什么"视觉指令数据"是瓶颈

- **NLP 已解决**：InstructGPT / Vicuna 证明机器生成的指令数据能大幅提升零样本泛化，成本远低于人工标注。
- **多模态几乎空白**：图文对（CC3M、LAION、COCO）海量，但"图像 + 指令 + 回答"三元组几乎不存在；人工逐图写多轮问答耗时，任务定义也不清楚。
- **已有 LMM 没被指令调过**：Flamingo、BLIP-2、KOSMOS-1 只在图文对上预训练，作者观察到它们多模态任务的表现普遍弱于同模型的纯语言任务。
- **可行性**：把图像符号化成 5 条 caption + 检测框喂给**纯文本 GPT-4**，它就能写出"像看过图"的问答。教师不必看图，数据即可近零成本放大；代价是其编造的空间关系、计数会被蒸馏进学生。

## 3.3 四条贡献

1. **数据**：图文对 → 指令格式的 pipeline 与 158K 开源数据。
2. **模型**：CLIP 编码器 + Vicuna 端到端指令微调；与 GPT-4 集成刷新 ScienceQA SOTA。
3. **基准**：LLaVA-Bench（COCO、In-the-Wild）。
4. **开源**：数据、代码、权重、demo。

# 四. 方法

## 4.1 架构：把图像变成"外语词"

$$H_v = W\cdot Z_v,\qquad Z_v=g(X_v)$$

| 符号 | 形状 | 含义 |
| --- | --- | --- |
| $Z_v$ | $N\times 1024$ | CLIP ViT-L/14 的 patch 级网格特征，取**最后一个 Transformer 层之前**的输出 |
| $W$ | $d\times 1024$ | **唯一新增的可训练参数**，线性投影矩阵 |
| $H_v$ | $N\times d$ | 视觉 token 序列，$d=5120$（Vicuna-13B 词嵌入维度） |

- 不用 `[CLS]`：保留 patch 二维网格，每个位置一个 token，与文本 token 同构才能直接拼进 LLM。
- 取最后一层**之前**：消融显示最后一层低 0.96 分——最后一层偏全局抽象语义，前一层保留更多局部细节。
- 视觉 token 在前、文本指令在后，不改 LLM 结构。论文正文**未报告视觉 token 数**（按 14 px patch、224² 输入推算为 16×16，属架构推算而非论文数字）。

> [!NOTE] 为什么敢只用线性层
> 假设 LLM 足够强，只要把视觉特征"翻译"到词嵌入空间，对齐与推理可自学。线性层的好处不是更强而是**轻**——迭代快才做得起数据对照；作者也把更强的桥接列为 future work，并未声称线性层最优。

## 4.2 序列格式与训练目标

每张图构造多轮对话 $(X_q^1,X_a^1,\dots,X_q^T,X_a^T)$，第 $t$ 轮指令为

$$X^t_{instruct}=\begin{cases}\text{随机取 }[X_q^1,X_v]\text{ 或 }[X_v,X_q^1], & t=1\\[4pt] X_q^t, & t>1\end{cases}$$

第一轮随机决定"图在前还是问题在前"，避免模型依赖固定位置。序列形如 `系统消息 <STOP> Human: 指令 <STOP> Assistant: 回答 <STOP> ...`，`<STOP>` 取 `###`，系统消息沿用 Vicuna-v0。训练用标准自回归似然：

$$p(X_a\mid X_v,X_{instruct})=\prod_{i=1}^{L}p_\theta\big(x_i\mid X_v,X_{instruct,<i},X_{a,<i}\big)$$

损失**只在回答 token 上计算**：

$$\mathcal{L}(\theta)=-\sum_{i=1}^{L}\mathbf{1}\big[x_i\in X_a\big]\log p_\theta\big(x_i\mid X_v,X_{instruct,<i},X_{a,<i}\big)$$

条件里**始终保留 $X_v$**，强调所有回答以图为条件；指令与 `<STOP>` 不计损失，模型只学"怎么答"与"何时停"。

## 4.3 两阶段训练

| 阶段 | 数据 | 规模 | 可训练参数 | 超参 | 目的 |
| --- | --- | --- | --- | --- | --- |
| Stage 1 特征对齐 | CC3M 过滤后的图文对 | **595K** | 仅 $W$（ViT、LLM 全冻） | 1 epoch，lr $2\times10^{-3}$，bs 128 | 把 $H_v$ 对齐到冻结 LLM 的词嵌入空间，相当于"训一个视觉 tokenizer" |
| Stage 2 指令微调 | LLaVA-Instruct-158K（或 ScienceQA） | **158K** | $W$ + Vicuna 参数 $\phi$（ViT 仍冻） | 3 epochs，lr $2\times10^{-5}$，bs 32 | 学会按指令看图推理、多轮对话 |

- 硬件：8×A100；CC-595K <4 h，Instruct-158K <10 h，ScienceQA <4 h。Adam、无 weight decay、cosine、warmup 3%，FSDP + 梯度检查点，BF16。
- Stage 2 两个用例：chatbot 用 158K，三类回答均匀采样；ScienceQA 把"问题 + 上下文"当指令、"推理 + 答案"当回答，单轮训 12 epochs。
- Stage 1 不能省：$W$ 随机初始化，直接放开 LLM 等于把噪声灌进已很强的模型。先只训 $W$ 让视觉 token"说人话"，再放开 LLM 学推理。消融：跳过 Stage 1 掉到 85.81%（-5.11）。

## 4.4 GPT-4 怎么"凭空"造数据

| 回答类型 | 数量 | 形式 | 内容侧重 |
| --- | --- | --- | --- |
| Conversation | 58K | 多轮问答 | 物体类别、计数、动作、位置、相对关系；只问有确定答案的 |
| Detailed description | 23K | 单轮长描述 | 从 16 条同义指令随机抽一条，要求覆盖全部视觉细节 |
| Complex reasoning | 77K | 单轮问答 | 需要背景知识与分步逻辑，如"这些人面临什么困难" |
| 合计 | **158K**（约 80K 张唯一图像） | | |

1. 取 COCO 图像，抽出 **5 条 caption** + **检测框**（类别 + 归一化 $[x_1,y_1,x_2,y_2]$）。
2. 把符号拼成文本作为 context，**原图不给 GPT-4**——数据能规模化的关键。
3. 每类手写几个种子样例做 few-shot（**全数据集唯一的人工标注**），再让 GPT-4 按同样口吻生成；用 GPT-4 而非 ChatGPT，因前者空间推理质量 consistently 更好。

问题必须"图上能确定"或"能确定图上没有"，避免教师编造；描述类用同义指令轮换，防止模型把某句 prompt 记成触发词。