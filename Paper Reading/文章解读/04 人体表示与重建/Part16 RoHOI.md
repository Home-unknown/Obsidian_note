# 一. 原文 (RoHOI)

[[RoHOI.pdf]] ( _Robustness Benchmark for Human-Object Interaction Detection_ )

- 作者：Di Wen、Kunyu Peng*（通讯）、Kailun Yang、Yufan Chen、Ruiping Liu、Junwei Zheng、Alina Roitberg、Rainer Stiefelhagen
- 单位：Karlsruhe Institute of Technology（KIT）、Hunan University、University of Stuttgart
- 发表：arXiv:2507.09111v1 [cs.CV]，2025-07-12
- 代码/数据：https://github.com/Kratos-Wen/RoHOI

# 二. 一句话概要

RoHOI 是第一个针对 HOI 检测的鲁棒性 benchmark：在 HICO-DET / V-COCO 测试集上施加 4 大类共 **20 种 corruption**、每种 **5 个 severity**（合计 100 种腐蚀设置），用 **MRI**（平均鲁棒性指数）与自创的 **CRI**（对 severity 间方差做惩罚的复合指数）评测 10 个代表性检测器；结论是最强模型也掉三成以上（RLIPv2 的 HICO-DET mAP 38.60 → 腐蚀均值 24.58），随后提出 **SAMPL**（SAM 语义掩码 + 分数引导渐进课程）作为缓解方案。

# 三. 背景与动机

## 3.1 HOI 检测比分类更"脆"

HOI 检测输出三元组 $\langle human, verb, object \rangle$，是助老机器人、自动驾驶、监控、AR 的基础。它比纯分类更容易被腐蚀击穿：一次预测同时依赖**人的框**、**物体的框**、**两者的相对空间关系**和**动作语义**，任一环被破坏都会沿 pipeline 级联放大——这是 ImageNet-C 式结论无法直接迁移的根本原因。

## 3.2 现有评测的空白

- 主流 HOI 方法（QPIC、GEN-VLKT、RLIPv2、MUREN 等）几乎只在**干净条件**报 mAP，不报鲁棒性；
- 已有鲁棒 benchmark 覆盖分类（ImageNet-C、ARES-Bench、ImageNet-E）、VQA、文档版面（RoDLA）、姿态（PoseBench）、骨架动作识别等，**没有一个是 HOI**；少数鲁棒性工作（UAHOI 用不确定性估计）只是局部改进，无统一协议；
- 作者明确不照抄 ImageNet-C：亮度/对比度扰动早被标准增强"抹平"，合成的雪、霜又抓不住真实光学复杂度，因此**重新设计腐蚀集**，补上 packet loss、屏幕裂纹、摩尔纹、玻璃模糊等"成像链路故障"。

**贡献（原文三条）**：①首个 HOI 检测鲁棒性 benchmark（20 种腐蚀 + MRI/CRI 两个指标）；②SAMPL（SAM 语义掩码 + 分数引导课程调度）；③干净集与腐蚀集同时 SOTA，建立可复用的评测框架。

# 四. 方法

本文方法含两块：**benchmark 构造协议**（第 3 节）与 **SAMPL 训练策略**（第 4 节）。

## 4.1 Benchmark 构造

- 直接在两个数据集的**测试图像**上做算法化腐蚀（不改标注、不重训，GT 可复用），20 corruption × 5 severity 共 **100 种腐蚀设置**，离线生成、按 (corruption, level) 逐组评测，可做"随严重程度单调退化"的细粒度分析；

## 4.2 20 种 corruption（4 大类，按论文全列）

| 大类 | 类型（缩写 + 生成方式） |
| --- | --- |
| 光学系统伪影 OS | 运动模糊 MB（增大线性模糊核）；失焦模糊 DB（变化圆形 PSF 半径）；高斯模糊 GauB（增大高斯核 σ）；玻璃模糊 GB（迭代小位移 + 局部模糊，重做以更像划痕玻璃） |
| 传感器/压缩/传输 SCT | 高斯噪声 GauN（增大噪声 σ）；散粒噪声 ShN（泊松尺度）；椒盐 S&P（增大像素腐蚀概率）；JPEG（逐级降 quality）；斑点噪声 SN；**丢包 PL**（增加损坏/复制区域，本文新增） |
| 环境诱因 EI | 曝光异常 EXP（过曝/欠曝）；彩虹效应 RE（色轮与 sensor 交互的色偏）；遮挡 OCC（随机黑矩形，逐级移除上下文）；暗角 VE（边缘逐级变暗） |
| 几何与场景 G&S | 摩尔纹 MP；屏幕裂纹 SC（透过碎屏拍摄）；弹性形变 ET；透视畸变 PD（桶形/枕形）；像素化 PIX（低分辨率/数码变焦）；变焦模糊 ZB（迭代缩放叠加的径向模糊） |

## 4.3 数据与指标

- **HICO-DET**：47,776 图、600 类交互（117 动作 × 80 物体），报 IoU=0.5 的 mAP（Full / Rare<10 / Non-Rare≥10）；
- **V-COCO**：10,346 图、16,199 人体实例、81 物体类、29 动词类，报 AProle（AP#1 role 只判动作，AP#2 role 要求动作 + 物体定位）。

**MRI**——各 corruption 在各级 severity 上的平均：
$$\mathrm{MRI}=\frac{1}{C}\sum_{c=1}^{C}\left(\frac{1}{L_c}\sum_{l=1}^{L_c} mAP_{c,l}\right)$$

它的缺陷是只看均值、**不看 severity 间的波动**："一直平庸"可能赢过"轻腐蚀很好、重腐蚀崩掉"。

**CRI（本文提出）**——用干净集归一化，并对 severity 间标准差 $\sigma_c$ 做惩罚：
$$\mathrm{CRI}=\frac{1}{C}\sum_{c=1}^{C}\left(\frac{\overline{mAP}_c}{mAP_{clean}}\cdot\frac{1}{\log(1+\sigma_c)+1}\right)$$

$mAP_{clean}$ 对 HICO-DET 取 mAP(Full)、对 V-COCO 取 AP#2 role，值域大致 0.1–0.3。

## 4.4 SAMPL：语义感知掩码 + 渐进学习

**动机**：干净训练集里人-物线索是"完整"的，模型因此依赖物体外观与完整轮廓；一旦被遮挡/模糊就无从推理。训练时主动制造"局部缺失但仍可推理"的样本，可迫使模型利用上下文。

**(1) SAM 引导的 HOI 语义掩码（SAMSM）**：GT 框喂 SAM 得实例掩码 $M_b$ → 二值膨胀 → 取矩形凸包 → 按覆盖比例 $[r^w_\omega,r^h_\omega]$ 缩放：

$$M^\omega_b=\Phi\big(\mathrm{ConvHull}(\mathrm{Dilation}(M_b)),\,[r^w_\omega,r^h_\omega]\big)$$

两个关键细节：**随机边缘扩张**（避免遮挡严格贴轮廓，否则模型学到"轮廓被切=被遮挡"的捷径）；**只遮 $M_b$ 内部、保留周边上下文**，被遮像素置 0。severity 集合 $\Omega=\{\omega_1,\dots,\omega_4\}$ 对应 clean/low/middle/high，$\omega_1$ 即原图，用来保住 holistic 特征。

**(2) 分数引导的渐进课程**：训练从最低 severity 开始，用**频率记忆库** $N(\omega)$ 记录各 level 被选中次数；每 epoch 算验证集相对变化 $\Delta Q(t)=\frac{Q_\omega(t)-Q_\omega(t-1)}{Q_\omega(t-1)}$ 与动态阈值 $\tau(t)=\tau_{init}\cdot\frac{\Delta Q_{max}}{|\Delta Q(t)|+\epsilon}$（$\tau_{init}=0.15$、$\epsilon=10^{-6}$）；当 $|\Delta Q(t)|<\tau(t)$（当前强度已"学不动"）且 $p<4$ 时升级到 $\omega_{p+1}$；每步在 $\{\omega_1,\omega_p\}$ 间按 $S_\omega(t)=N(\omega)\cdot Q_\omega(t)$ 取 **argmin** 选择训练强度——"练得少、当前差"的优先，避免在单一 level 过拟合。伪代码见原文 Alg.1。

**被评测的基线（10 个）**：两阶段：QPIC（R50/R101）、UPT（R50/R101，非配对 transformer）、CDN-B/L（级联解耦）、DiffHOI（扩散先验）。一阶段：FGAHOI、QAHOI（均 Swin-T）、MUREN（多层关系上下文）、SOV-STG-S、GEN-VLKT-S/L、RLIPv2-ParSeDA（Swin-T，原 SOTA，也是 SAMPL 的底座）。

# 五. 实验

## 5.1 实现细节

- SAMPL = RLIPv2 + Swin-Tiny，可训参数 **214M**；backbone 在 Visual Genome / MS-COCO / Object365 预训练，再在 HICO-DET 或 V-COCO 微调；
- 4×A100 40GB，PyTorch 1.10.0 + CUDA 11.3；AdamW，主 lr $1\times10^{-4}$、backbone/text encoder $1\times10^{-5}$，10k 步 warmup + cosine，wd $1\times10^{-4}$；
- batch 2/GPU + 2 步梯度累积，100 epochs；损失沿用 RLIPv2（分类 CE、动词 focal、框 L1+GIoU、KL 正则），encoder 6 层 / decoder 3 层。

## 5.2 HICO-DET 主结果（Table 1，mAP@IoU0.5）

| 方法 | Backbone | Full | Rare | Non-Rare | MRI↑ | CRI↑ |
| --- | --- | --- | --- | --- | --- | --- |
| QPIC | R50 | 29.07 | 21.85 | 31.23 | 13.13 | 0.21 |
| UPT | R101 | 32.31 | 28.55 | 33.44 | 17.44 | 0.24 |
| CDN-L | R101 | 32.07 | 27.19 | 33.53 | 17.05 | 0.24 |
| DiffHOI | R50 | 34.41 | 31.07 | 35.40 | 21.09 | 0.23 |
| GEN-VLKT-L | R101 | 34.95 | 31.18 | 36.08 | 18.93 | 0.23 |
| MUREN | R50 | 32.88 | 28.70 | 34.13 | 16.32 | 0.23 |
| RLIPv2-ParSeDA | Swin-T | 38.60 | 33.66 | 40.07 | 24.58 | 0.28 |
| **SAMPL (ours)** | Swin-T | **39.16** | **33.89** | **40.73** | 24.25 | **0.29** |

**mAP 与 MRI 的落差就是鲁棒性缺口**：QPIC 29.07 → 13.13（掉 55%），RLIPv2 38.60 → 24.58（掉 36%）。SAMPL 干净集 +0.56 mAP，MRI 与 RLIPv2 基本持平（24.25 vs 24.58），但 **CRI 0.28 → 0.29（+3.6%）**——收益主要在"level 间更稳"而非"平均更高"。

## 5.3 V-COCO 结果

| 方法 | AP#2 role（干净） | CRI↑ |
| --- | --- | --- |
| RLIPv2-ParSeDA | 45.05 | 0.24 |
| **SAMPL (ours)** | **48.83** | **0.27** |

AP#2 role **+3.78**、CRI **+12.5%**，是全文最实在的提升。注意原文正文写"improving MRI by 3.78"，但按 Table 1，+3.78 实际对应 AP#2 role、MRI 只从 68.83 到 69.04——**这是论文的一处笔误**。

## 5.4 逐 corruption 分析（Table 4，V-COCO，同一行内比较）

| Corruption | RLIPv2 | SAMPL | 相对提升 |
| --- | --- | --- | --- |
| GB 玻璃模糊 | 12.99 | 13.87 | +6.8% |
| DB 失焦模糊 | 17.84 | 19.03 | +6.7% |
| PIX 像素化 | 26.12 | **29.90** | **+14.5%** |
| PL 丢包 | 38.34 | **46.69** | **+21.8%** |

①**模糊族（GB/DB/MB/ZB）与像素化最致命**，它们摧毁物体边界与细粒度纹理，而 HOI 恰恰靠"手-物体接触区"这类高频细节判动作；噪声类反而伤害最小（ShN 66.72、VE 69.82、EXP 68.39）。②SAMPL 的增益集中在 **PIX 与 PL** 这类"结构性信息缺失"，与"掩码训练 = 模拟局部缺失"的假设吻合。

## 5.5 论文的四条 Observation

1. **大规模视觉-语言预训练显著提升鲁棒性**：RLIPv2 明显优于 GEN-VLKT、SOV-STG；只借预训练检测 backbone 的两阶段方法（UPT）提升有限 → 关系型监督比物体中心监督更重要。
2. **两阶段的鲁棒性由定位策略决定**：region-proposal 类（CDN）干净集高但腐蚀下因定位误差传播掉得多；query 类（UPT）在 HICO-DET 更稳，但在交互多样性有限的 V-COCO 上优势消失。
3. **交互表示耦合越紧，退化越严重**：MUREN 掉幅最大，GEN-VLKT-L 的全局 self-attention 比 CDN-L 的解耦分类更脆 → "精度 vs 鲁棒"存在 trade-off。
4. **数据集交互多样性决定鲁棒性泛化**：HICO-DET 训练的模型 MRI/CRI 普遍高于 V-COCO；但 SAMPL 在 V-COCO 上**相对**增益更大，说明渐进课程能补偿小数据集的多样性不足。

## 5.6 消融与定性（V-COCO）

- **扰动类型**（Table 2）：SAMSM > AGNP（自适应高斯噪声）> RPP（随机像素化）。讽刺的是像素化是腐蚀测试中最致命的类型，用它做增强却最差——随机像素化无差别破坏关键与冗余信息，SAMSM 只遮"该看的区域"，提供的是**有结构的挑战**。
- **掩码强度**（Table 3，遮挡框高宽的 40%–80%）：`40%/50%/60%` 最优（MRI 69.04、AP#1 71.13、AP#2 48.83、CRI 0.27 全线最好），`50%/70%/80%` 明显变差（AP#2 掉到 45.72）→ **中等遮挡有益，>70% 破坏空间结构**。
- **定性**：Screen Crack 下 SAMPL 仍能检出被裂纹遮挡的小目标及其 "ride"，Pixelation 下正确识别 "work on computer"（RLIPv2 误判 "cut"）；但高 severity 的 Glass Blur 与 Moire 两者都错且错法相似（都预测 "surf"/"talk on phone"），作者归因于 V-COCO 动作类少、极端退化下退回数据集先验。

# 六. 评价

## 6.1 优点

1. **补上真实空白**：HOI 此前没有统一鲁棒性协议，20×5 网格 + 两个指标可直接当后续工作的评测标准，工程价值大于方法创新。
2. **腐蚀设计有针对性**：补了 packet loss、screen crack、glass blur、moire 这些"成像链路故障"，附录 C 逐类写明物理成因与 severity 生成方式，可复现。
3. **CRI 有洞察**：只用 MRI 会奖励"平均还行但重腐蚀崩溃"的模型，$\log(1+\sigma)$ 惩罚更贴近部署需求，干净集归一化也让跨数据集可比。
4. **提升手段便宜通用**：不改检测器结构、不加外部数据，只改训练时的遮挡与课程调度，接在任意 HOI 模型上都能试。

## 6.2 局限

**作者自述（附录 A）**：只有合成腐蚀，覆盖不了真实域偏移（场景特异遮挡、对抗攻击）；SAMPL 在强退化（摩尔纹、玻璃模糊）下仍吃力，需架构层面改进；存在类别偏置与类别间不均衡，公平性/域适应留作 future work。

**我的判断**：
- **只覆盖 2D 图像域**：没有视频时序腐蚀（帧间抖动、压缩漂移），而真实部署（监控、机器人）大多是视频，单帧腐蚀会低估误差累积。
- **腐蚀是"全图同质"的**：缺少"只腐蚀人""只腐蚀物体/接触区"这种**部件级**扰动——而这最能暴露模型到底在看人还是在看物体。
- **提升幅度有限**：HICO-DET 上 MRI 甚至略降（24.58 → 24.25），卖点是 CRI 的 0.01 与 V-COCO 的 +3.78；相对 GB 只有 13 分的整体崩坏，这只是"缓解"而非"解决"。
- **CRI 可解释性弱**：值域 0.1–0.3，差异常在小数点后两位，读者难判断 0.24 与 0.27 差多少；$\sigma$ 未归一化，对高精度模型可能惩罚过重；且只用 IoU=0.5，未反映腐蚀对框紧致度的影响。

## 6.3 与已有笔记的关系

| 相关笔记 | 关系 |
| --- | --- |
| [[Part15 CONTHO]] | 同属人-物交互理解，但 CONTHO 做**组合泛化**（未见动词-物体组合），RoHOI 做**成像退化下的稳定性**——两个互补的"泛化"维度，可合成一张 HOI 泛化版图 |
| [[Part29 FiGMo]] | 都问"输入质量下降时性能如何"：FiGMo 用时间戳解决降采样下的时序尺度，RoHOI 用腐蚀+课程解决空间退化，可对照写"表示层 vs 训练策略层"的鲁棒性 |
| [[Part12 HMR]] | 人体框/姿态是 HOI 第一环，其在模糊、遮挡下的退化会直接传导到 HOI，可作"上游误差传播"的实验对象 |
| [[Part06 GLIP]] | GLIP 式开放词汇检测是 RLIPv2/GEN-VLKT 的语义基础；Observation 1 说明"大规模视觉-语言预训练 = 鲁棒性来源"，给这条线一个量化证据 |

# 七. 结论与可延伸的点

**结论**：HOI 的"干净集 SOTA"具有欺骗性——统一到腐蚀协议下，最好的模型也掉三成以上，模糊与像素化是头号杀手。RoHOI 的价值在于把缺口**量化并公开**；SAMPL 证明"训练时模拟结构化缺失"是便宜有效的缓解路径，但离真正鲁棒还远。

**可延伸的方向**：

1. **部件级 / 关系级腐蚀**：设计"只遮手部""只模糊物体""只破坏人-物相对位置"的扰动，直接测模型是否真在用交互线索，而非靠物体共现走捷径。
2. **视频版 RoHOI**：加入时序抖动、压缩漂移、目标突然消失/重现，考察跟踪式 HOI 的鲁棒性——2D 图像 benchmark 覆盖不到的最大盲区。
3. **把腐蚀当自监督信号**：SAMPL 只在输入层遮挡，可进一步做"腐蚀一致性"（同图不同腐蚀的预测应一致）或腐蚀感知对比学习，学对退化不变的交互表示。
4. **与组合泛化合并评测**：真实部署同时面对"没见过的交互组合"与"没见过的成像条件"，把 CONTHO 式 zero-shot 划分与 RoHOI 腐蚀网格做笛卡尔积，才是完整的 HOI 可靠性画像。