# 一. 原文 (LLaMo)

[[LLaMo.pdf]] ( _LLaMo: Scaling Pretrained Language Models for Motion Understanding and Generation with Continuous Autoregressive Tokens_ )

- 作者：Zekun Li、Sizhe An、Chengcheng Tang、Chuan Guo、Ivan Shugurov、Linguang Zhang、Amy Zhao、Srinath Sridhar、Lingling Tao、Abhay Mittal
- 单位：Brown University + Meta（Zekun Li 的工作为在 Meta 实习期间完成）
- 会议：CVPR 2026（CVF Open Access 版，pp. 2209–2220；PDF 内未印 arXiv 编号）
- 项目页：https://kunkun0w0.github.io/project/LLaMo/ （PDF 只给了项目主页，未直接给出代码仓库地址）

# 二. 一句话概要

不改动 LLM 的文本参数（MoT 把文本/动作的 FFN、QKV、Norm 分开，只共享 self-attention），把 3D 人体动作压进**因果连续隐空间**（causal VAE，latent 32 维、时间下采样 4×），再用一个**轻量 flow-matching head** 在 decoder-only 主干上做"下一个连续 token"预测 —— 于是同一个模型既能做 text-to-motion 生成（支持任意长度、流式 ≥30 FPS），又能做 motion-to-text 描述，而 base LLM 的 MMLU/IFEval 一分不掉。

# 三. 背景与动机

## 3.1 两个卡点

作者把"统一的动作-语言大模型"难做归因于两件事：

| 卡点 | 具体表现 | 后果 |
| --- | --- | --- |
| 配对数据太少 | Mocap / 高质量 motion-text 对远少于图文、视频-文本对 | 只用 motion-text 微调 LLM 的文本参数 → **灾难性遗忘**，文本能力断崖式下降 |
| 动作 tokenization 二选一都有缺陷 | ① 量化成离散 codebook（VQ / FSQ）② 连续 token 但只能定长生成 | ① 量化误差 → 抖动（jitter）伪影、丢高频微动态；② 无法自回归生成任意长序列，只能一次前向吐固定长度 |

> 核心问题（原文）：能否在**不牺牲 LLM 前沿文本能力**的前提下，让它既理解又能自回归生成高保真人体动作？

## 3.2 已有统一动作模型的三种做法

| 路线 | 代表 | 局限 |
| --- | --- | --- |
| 全参微调 LLM + 离散动作码本 | MotionGPT、MotionGPT-2 | 文本能力被破坏；量化抖动 |
| 参数高效微调（LoRA 等）+ 离散码本 | MotionGPT-2 一类 | 同上，且码本容量限制时间下采样率 |
| MoT + 连续 latent，但**定长**生成 | MotionGPT3 | 用固定数量 `<motion out>` 占位符一次前向生成，非因果 VAE，**不支持流式/任意长度**，且仍微调了文本参数 |

LLaMo 的差异点就落在这三条上：**冻结文本分支** + **因果（causal）连续 latent** + **flow matching 做 next-token**。

# 四. 方法

## 4.1 动作表示：272 维

沿用 MotionMillion / MotionStreamer 的 272 维表示，避免 HumanML3D 格式里 IK 过程引入的误差，同时保留冗余信息（关节位置 + 速度）：

$$m_i = \{\dot r_x, \dot r_z, \dot r_a, p_i, v_i, r_i\}$$

其中 $(\dot r_x,\dot r_z)$ 为地面上的 root 线速度，$\dot r_a \in \mathbb{R}^6$ 为 root 角速度的 6D 旋转表示，$p_i \in \mathbb{R}^{3N}$ 局部关节位置，$v_i \in \mathbb{R}^{3N}$ 局部关节线速度，$r_i \in \mathbb{R}^{6N}$ 局部旋转，$N$ 为关节数。

## 4.2 连续动作 tokenizer：Causal VAE

- 用**因果 CNN** 结构的 causal VAE（沿用 MotionStreamer 的设计），编码器把序列压成 $N/l$ 组高斯参数 $\{(\mu_i,\sigma_i^2)\}$，$l$ 为时间下采样率；训练目标为重建损失 + KL + root 重建损失：

$$\mathcal{L}=\mathcal{L}_{recon}+D_{KL}\big(Enc_\phi(z|m)\,\|\,p(z)\big)+\lambda_{root}\mathcal{L}_{root}$$

- **关键工程细节（抗 posterior collapse）**：传统 VAE 会预测方差，但连续自回归里 flow matching 采样在稠密隐空间中对微小偏差极其敏感，误差会沿自回归链累积。所以作者**不预测方差**，而是从均匀分布里手工采样：

$$\mu=Enc_\phi(m),\quad z=\mu+\sigma\odot\epsilon,\ \epsilon\sim\mathcal{N}(0,I),\ \sigma\sim U(0,C_\sigma),\ C_\sigma=0.01$$

  即让 decoder 必须对"带噪 latent"鲁棒 —— 这直接决定生成端能不能稳。
- 隐维度选 **$z=32$**：更高的 latent 维会让基于 MLP 的 flow-matching head 训练不稳（作者明确说明这是取舍）。
- 与 SOTA 离散方案（MotionMillion 的 FSQ-VAE）的对比见 5.2：**FSQ 要 512 维 + 64k 码本，重建还不如 32 维连续 latent**，而且离散码本容量限制了时间下采样率（下采样越高，每个 token 要表示更长的片段，有限码本表达不了）。

## 4.3 架构：Modality-Specific Mixture-of-Transformers

- 每个 MoT block 里，**RMSNorm、QKV 投影、attention 输出投影 $O$、FFN 全部按模态分成文本组 / 动作组**，只有 **self-attention 本身是共享的**（跨模态信息只在这一处交互）。
- 文本相关模块**全部冻结**，只训练动作分支 + 投影层 + flow head → 语言能力天然保持（表 5 里 MMLU/IFEval 与 base 完全相同，一位不差）。
- 代价：参数量翻倍（等于"LLM + 一个动作专用 LLM"），但**推理时每 token 的激活计算量与 base LLM 相同**（因为每个 token 只走自己模态的那组参数）。
- 模态对齐：动作 adapter $P(\cdot)$ 把 VAE latent 投到词嵌入空间，序列按交错 QA 格式拼接：

```
[BOS] {Text} [BOM] {Motion} [EOM] {Text} ... [EOS]
```

- 训练/推理 gap：teacher forcing 时给输入 latent 加 $\eta\sim\mathcal{N}(0,0.01)$ 噪声（沿用连续自回归的 noise augmentation 做法）。

## 4.4 两个解码头

| 头 | 机制 | 作用 |
| --- | --- | --- |
| 离散语言头 | 原始 LM head + softmax，$\mathcal{L}_{NTP}=-\mathbb{E}\log P(x^{[i]}\mid x^{[<i]})$ | motion-to-text / 指令理解 |
| 连续动作头 | 轻量 flow-matching head $f_\theta$，rectified flow 插值 $x_t=(1-t)\epsilon+t x_0$，目标速度 $v_t=x_0-\epsilon$，$\mathcal{L}_{FM}=\mathbb{E}_{t}\|f(x_t,t,\hat h^{motion}_i)-v_t\|$ | 从自回归 hidden state 采样下一个连续 motion latent |
| 结束头（exit head） | 在 decoder 输出上加一个 FC 二分类器，BCE 损失 $\mathcal{L}_{End}$（借鉴 TransformerTTS / SpeechT5） | 没有离散 `[EOM]` 可数，必须**学"什么时候停"**，才能生成任意长度 |

- 总目标：$\mathcal{L}=\mathcal{L}_{FM}+\lambda_1\mathcal{L}_{NTP}+\lambda_2\mathcal{L}_{End}$。
- 稳定化：每个 motion token 的 flow-matching 时间步 $t$ **重采样 $k=4$ 次**（训练中条件分布在漂移）。

## 4.5 三阶段训练配方（表 1）

| 超参 | Stage 1 特征对齐 | Stage 2 AR+FM 联合 | Stage 3 动作头退火 |
| --- | --- | --- | --- |
| Base LR | 1e-4 | 1e-4 | 1e-5 |
| AR LR schedule | constant | cosine | – |
| Head LR schedule | constant | constant | cosine |
| CE 权重 $\lambda_1$ | 0.05 | 0.05 | 0 |
| BCE 权重 $\lambda_2$ | 1e-3 | 1e-3 | 1e-2 |
| 训练步数 | 100K | 200K | 50K |
| Text-to-Motion : Motion-to-Text | 0.5 : 0.5 | 0.8 : 0.2 | 1 : 0 |
| 可训练模块（不含 VAE） | Projector + Flow Head | 全模型（不含文本参数） | Flow Head + Exit Head |

- Stage 2 的两个不均衡修正很实用：理解任务（NTP）收敛远快于生成（FM），会**主导动作分支的优化**，所以 (i) 降采样 motion-to-text 数据比例，(ii) 不同模块用不同 LR schedule。
- Stage 3 只炼动作头 + 结束头，其余冻结；并过滤"表达力不足"的样本（主要来自 MotionGV 与内部数据）以提升大动态动作的 latent 稳定性。

## 4.6 数据：>3M 段、3076 小时

- 既有数据集重新聚合：HumanML3D、Motion-X、100-Style、CombatMotion、MotionGV、InterHuman、BABEL、FineDance、HI4D、HumanSC3D、Embody3d。
- 自建部分：内部 human-centric 视频 → **GVHMR** 估 3D 动作，表示按 MotionMillion 预处理。
- 文本标注：直接用 **Gemini-2.5-Pro** 生成多样化 motion prompt —— 原因是作者发现 MotionMillion 在 LLM rewrite 阶段存在**严重幻觉字幕**。
- 规模：**3,076 小时 / 超过 300 万段动作**；HumanML3D 在其中占比 **<1%**（这点是后面所有实验解读的前提）。

# 五. 实验

## 5.1 设置

- 基座：Llama-3.2-1B-Instruct 与 3B-Instruct（表 5 的 base 行即此二者）。
- 评测：HumanML3D 上按 MotionStreamer 的 text-to-motion 协议、按 TM2T 的 motion-to-text 协议；零样本用 MotionMillion-Eval 的 prompt。
- 训练成本 / GPU 型号 / 具体吞吐：**本文正文未给出**（附录不在本 PDF 内），只给了步数（100K+200K+50K）与"≥30 FPS"的推理结论。

## 5.2 动作 tokenizer 重建质量（表 2）

| 方法 | MPJPE ↓ | MPJRE ↓ | sJPE ↓ | 时间下采样 | 压缩率 ↓ |
| --- | --- | --- | --- | --- | --- |
| Real Motion | 0.0 | 0.0 | 0.0 | 1× | 100% |
| FSQ-z512-c64000（MotionMillion） | 41.9 | 6.31 | 0.710 | 2× | 94.1% |
| CausalTAE-z16 | 32.3 | 6.07 | 0.738 | 4× | 1.47% |
| **CausalTAE-z32（采用）** | **10.1** | **2.58** | **0.586** | **4×** | **2.94%** |
| CausalTAE-z64 | 3.86 | 0.68 | 0.389 | 4× | 5.88% |

- 32 维连续 latent 的 MPJPE 比 512 维 + 64k 码本的 FSQ **低 4 倍**（10.1 vs 41.9），存储只要 2.94%；
- 时间下采样 4× 意味着 token 序列长度直接砍到 1/4，这是"流式实时生成"的前提；
- z=64 重建更好但训练不稳，所以折中选 z=32。

## 5.3 Text-to-Motion（HumanML3D，表 3）

| 方法 | FID ↓ | R@1 ↑ | R@2 ↑ | R@3 ↑ | MM-D ↓ | Div → |
| --- | --- | --- | --- | --- | --- | --- |
| HumanML3D（真实数据） | – | 0.702 | 0.864 | 0.914 | 15.151 | 27.492 |
| MotionStreamer（专训 HumanML3D） | **11.790** | 0.631 | 0.802 | 0.859 | **16.081** | 27.284 |
| MotionMillion-3B（大规模） | 23.755 | 0.602 | 0.749 | 0.817 | 16.995 | 26.634 |
| MotionMillion-7B（大规模） | 23.582 | 0.616 | 0.752 | 0.819 | 16.938 | 26.829 |
| LLaMo-1B | 53.942 | 0.541 | 0.689 | 0.761 | 18.215 | 26.846 |
| **LLaMo-3B** | 22.491 | 0.606 | **0.766** | **0.839** | 17.057 | **27.582** |

- 只在 HumanML3D 上训的专家模型 FID 明显更好（11.79 vs 22.49）—— 作者的解释是：HumanML3D 规模小、泛化差，**FID 在大规模模型上已不可靠，更多反映数据集分布差而不是动作质量**；这一点读者应当自己打折看（见 6.2）。
- R-precision 上 LLaMo-3B（R@1 0.606 / R@3 0.839）**超过同为大规模训练的 MotionMillion-7B**（0.616 / 0.819），但仍略低于专训 HumanML3D 的 MotionStreamer（0.631 / 0.859）—— 即"大规模 + 少见过 HumanML3D"换来的语义对齐优势，只够追上大规模基线，还没超过分布内专家。
- 作者报告：从 1B → 3B 时生成质量显著提升（FID 53.9 → 22.5），与 MotionMillion 观察到的"scaling 生效"一致；1B 明显欠拟合。

## 5.4 Motion-to-Text（HumanML3D，表 4）

| 方法 | Bleu@1 ↑ | Bleu@4 ↑ | Rouge ↑ | Cider ↑ | BertScore ↑ |
| --- | --- | --- | --- | --- | --- |
| Real | 100 | 100 | 100 | 120 | 100 |
| TM2T | 48.9 | 7.00 | 38.1 | 16.8 | 32.2 |
| MotionGPT | 48.2 | 12.47 | 37.4 | 29.2 | 32.4 |
| LaMPM2T | 47.8 | 13.04 | 37.1 | 28.9 | 32.7 |
| MoTe | 46.7 | 11.15 | 37.4 | 31.5 | 30.3 |
| MotionGPT3 | **59.1** | **19.41** | **46.2** | 28.7 | **35.2** |
| LLaMo-1B | 36.7 | 10.68 | 38.4 | **104.7** | 33.3 |
| **LLaMo-3B** | 38.3 | 12.06 | 39.9 | 100.8 | 34.8 |

- CIDEr 100+ 远超所有基线（29 左右），说明**关键信息命中**与语料级一致性很强；
- BLEU@1 明显低（38 vs 48+）但 BLEU@4 / ROUGE / BERTScore 不差 —— 作者解释是 n-gram 指标对措辞敏感，而 LLaMo 用词更**多样自然**（大规模数据 + 语言能力未损的副作用），这是"指标惩罚正确行为"的典型例子；
- 与生成端相反：**理解任务从 1B 到 3B 几乎没有提升**（CIDEr 104.7 → 100.8 反而降），作者如实报告了这一点。

## 5.5 关键消融：MoT 与灾难性遗忘（表 5）

在大规模数据集自己的 test split（约 30K 样本）上，用按 SnapMoGen 协议训的 evaluator 评测：

| 模型 | MMLU ↑ | IFEval ↑ | M2T R@3 ↑ | M2T MM-D ↓ | T2M FID ↓ | T2M R@3 ↑ |
| --- | --- | --- | --- | --- | --- | --- |
| Llama3.2-1B-Instruct（base） | 49.3 | 59.5 | – | – | – | – |
| Llama3.2-3B-Instruct（base） | 63.4 | 77.4 | – | – | – | – |
| Real Motion（上界） | – | – | 0.9866 | 0.7016 | – | 0.9866 |
| LLaMo-1B **w/o MoT**（全参微调） | **26.6** | **23.9** | 0.9380 | 0.7241 | 63.215 | 0.8110 |
| LLaMo-3B **w/o MoT** | **24.9** | **22.3** | 0.9412 | 0.7148 | 46.174 | 0.8307 |
| LLaMo-1B（本文） | 49.3 | 59.5 | 0.9393 | 0.7136 | 27.361 | 0.9332 |
| **LLaMo-3B（本文）** | **63.4** | **77.4** | **0.9422** | **0.7132** | **19.893** | **0.9594** |

- **这是全文最有说服力的一张表**：去掉 MoT 直接全参微调，MMLU 从 49.3 掉到 26.6（3B：63.4 → 24.9），IFEval 从 59.5 掉到 23.9 —— 基本掉到随机水平，世界观知识与指令跟随几乎全毁；加 MoT 后**与 base 完全一致**（一分不差）。
- 意外收获：MoT 不只是"保住语言"，**还让动作任务本身更好** —— T2M FID 63.2 → 27.4（1B）、46.2 → 19.9（3B），R@3 0.811 → 0.933、0.831 → 0.959。作者的归因：在同一组参数上同时优化 flow matching 与离散 next-token 会互相干扰训练动力学（与统一视觉-语言模型里的观察一致）。
- M2T 的 R@3 各变体都在 0.94 附近，差别很小 → 理解任务对架构选择不敏感，生成任务才是 MoT 的主要受益方。

## 5.6 零样本与涌现行为

- 用 MotionMillion-Eval 的 prompt 做零样本生成，给的是**定性图**（Fig. 4，如 "a zombie slowly dragging its feet forward, arms outstretched…"），正文**没有零样本定量指标**（定量在附录，本 PDF 不含）。
- 作者报告了一个涌现现象：**从没在统一训练中见过非英文文本，模型却能接受非英文 prompt 生成动作**（语言能力来自被冻结的 base LLM，没有在动作训练中被冲掉）。这是"冻结文本分支"路线的一个侧证。

# 六. 评价

## 6.1 优点

1. **问题选得准**：动作-语言模型的真实瓶颈不是"再堆一个 adapter"，而是"文本能力被 motion 数据冲垮" + "离散 token 抖动/定长"两条。文章把这两条各自用一招（MoT 冻结 + 因果连续 latent）对上，因果链清楚。
2. **表 5 是硬证据**：MMLU/IFEval 掉到随机 vs 与 base 完全相同，且**动作指标同时变好**，这个"既保语言又涨动作"的结论比单纯的"我们没忘"强得多。
3. **tokenizer 对比做得实**：拿 SOTA 离散方案（512 维 + 64k 码本）直接比 MPJPE，10.1 vs 41.9，并把"码本容量限制时间下采样率"这个机制讲明白了 —— 这是连续 token 路线最需要的一句话。
4. **工程可复现性交代得好**：三阶段配方、每阶段的 LR/λ/步数/数据配比全给了；连"理解任务收敛快会压死生成任务，所以降采样 M2T"这种坑都写了。
5. **流式 ≥30 FPS** 让"动作 LLM"第一次接近可用（实时交互、游戏/VR 场景），这是相对定长方法的实际差异。

## 6.2 局限

**作者自述**：

- MoT 让参数量翻倍，虽然推理激活成本不变，但**训练成本明显高于同数据量下的全参微调**；
- 连续 token 自回归的训练动力学"需要仔细调"，比离散方案脆（这也是三阶段配方存在的原因）；
- 后续计划补 motion editing、motion QA 等指令任务（说明目前指令任务覆盖还很窄）。

**我的判断**：

- **FID 的辩解要打折**：作者说 FID 不可靠、反映数据集 gap，但 LLaMo-3B 的 FID（22.5）确实比专训 HumanML3D 的 MotionStreamer（11.8）差一倍，而 R-precision 的优势只有零点几。至少在"HumanML3D 分布内"的动作质量上，本文没有真正赢专家模型；"competitivo"是合理表述，"SOTA"不是。
- **参数量翻倍的代价被轻描淡写**：MoT 等于把 3B 变成 6B 的存储，部署侧（端侧、机器人）不友好；论文只提"每 token 激活相同"，没给显存占用与吞吐对比。
- **理解能力其实没被认真优化**：M2T 从 1B 到 3B 不涨，CIDEr 甚至下降；训练配比里 M2T 只占 20%（Stage 2）→ 0（Stage 3）。标题说"unified understanding and generation"，但**理解侧更像副产品**，只在 HumanML3D 一个数据集上评过，没有 BABEL-QA / HuMMan-QA 这类真正的动作问答基准。
- **数据不公开**：3M/3076h 主要来自内部 human-centric 视频 + GVHMR 估计 + Gemini 标注，社区无法复现这个规模；能复现的只有方法。
- **HMR 噪声进入训练**：用 GVHMR 从视频估的动作本身有脚滑、抖动、深度歧义，直接把这类数据当"真值"学会把估计误差当成动作风格；论文未做 HMR 噪声的消融。
- **字幕用 LLM 生成且以"另一个 LLM 的字幕有幻觉"为由**：这个理由成立，但也意味着训练字幕的风格被 Gemini 主导，评测用的又是 HumanML3D 人工标注 → 分布不匹配可能同时影响 BLEU 类指标与真实可用性。
- **"任意长度"缺定量证据**：exit head 的停止准确率、生成长度分布、长序列（分钟级）误差累积，正文都没给；30 FPS 是在什么硬件、什么长度上测的也没说。

## 6.3 与已有笔记的关系

| 相关笔记 | 关系 |
| --- | --- |
| [[Part29 FiGMo]] | **正好是镜像路线**：FiGMo 坚持"不压缩动作，逐帧骨架 + 时间戳"只做理解；LLaMo 把动作压进 32 维连续 latent 同时做理解与生成。两篇对读就是"动作表示：离散 / 连续 / 不压缩"的三方辩 |
| [[Part17 MotionMAR]] | 同样用**自回归**建模动作，但目标是稀疏观测下的**重建**；LLaMo 的因果 VAE + AR 生成可以看作"生成侧"的对应物 |
| [[Part19 InfiniteDance]] | 同为"任意长度/可扩展"的动作生成诉求：InfiniteDance 走的是数据与泛化 scaling，LLaMo 走的是**表示与架构**（连续 token + 流式）scaling |
| [[Part20 LLaHo]] / [[Part15 CONTHO]] | LLaMo 只有单人、无物体、无接触；人-物交互理解正是这两篇的主题 → "把 object/contact token 也做成一个模态分支"是自然的延伸 |
| [[Part11 SMPL]] | 272 维表示的底层是 SMPL 关节 + 6D 旋转；读懂 6D rotation 才能理解为什么 root 角速度要 6 维 |
| [[Part12 HMR]] | LLaMo 训练数据的一大来源就是 HMR（GVHMR）估出的动作 —— 上游 HMR 的质量直接决定它的数据上限 |
| [[Part07 LLava]] | 同样是"编码器 + 投影 + LLM"范式；差别是 LLaVA 微调 LLM、LLaMo 用 MoT **冻结** LLM，LLaMo 的表 5 其实是给这条范式的一个反例证据 |

# 七. 结论与可延伸的点

**结论**：LLaMo 的价值不在某个 benchmark 数字，而在**证明了一条架构性命题** —— 想让 LLM 获得新模态而不损伤语言，不必靠"少训一点/加正则/混文本数据"，可以直接在**参数层面按模态隔离**（MoT + 冻结），再让连续模态走 flow matching 而非量化。副作用是动作任务本身也变好（FID 63.2 → 27.4），说明"保护语言"与"学好动作"在这里不冲突，反而是同一件事。

**可以延伸的三个方向**：

1. **连续 token 的"停止"与长度控制**：exit head 现在只是一个二分类，若换成"剩余时长 / 节奏"的显式条件，就能做"指定时长/节拍的动作生成"，补上 FiGMo 那类工作指出的时间可控性缺口。
2. **多模态分支的加法**：MoT 的模态分组天然可扩展 —— 再加一个 object / contact / scene 分支（LLaHo、CONTHO 的方向），就能从"单人动作"走向"人-物-环境"的统一建模，且不必动语言分支。
3. **HMR 噪声 vs 生成保真度的权衡**：3M 数据里大部分是视频估出来的动作，需要回答"用带噪伪真值训生成模型，到底是在学动作还是在学 HMR 的偏差"——做一个"仅 Mocap / 混合 / 全量"的数据消融会很有价值。