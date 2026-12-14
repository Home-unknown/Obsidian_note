# 一. 原文 (WiLoR)

[[WiLoR.pdf]] ( _End-to-end 3D Hand Localization and Reconstruction in-the-wild_ )

- 作者：Rolandos Alexandros Potamias、Jinglei Zhang、Jiankang Deng、Stefanos Zafeiriou
- 单位：Imperial College London、Shanghai Jiao Tong University
- 会议：CVPR 2025（CVF Open Access 版，正文 pp. 12242–12254）
- 项目页 / 代码：https://rolpotamias.github.io/WiLoR/ 、https://github.com/rolpotamias/WiLoR （PDF 里只写 "available on our project page"，未印 URL）
- 数据集：WHIM —— 作者自采的 in-the-wild 手部数据集，**超过 200 万张**图像，含 2D 框、左右手标签、2D 关键点与拟合出的 MANO 3D 标注

# 二. 一句话概要

把"手部 3D 重建"补成一个**完整栈**：先用跑 130+ FPS 的单阶段 anchor-free 检测器在原图里找出所有手（同时判左右手），再把每只手裁成 tight crop 送进 ViT 回归 MANO 参数，并用一个**把粗估 mesh 投影回特征图采样**的 refine 模块修正对齐误差；因为检测足够稳，逐帧重建在视频上就已经不抖，不需要任何时序模块。

# 三. 背景与动机

## 3.1 被落下的环节：手部检测

人体（SMPL 系）与人脸（RetinaFace 系）都有高性能检测器，下游重建直接建在检测之上，所以能泛化到 in-the-wild；手部却相反：

- 主流 3D 手部重建（HaMeR、MobRecon、SimpleHand…）都**假设输入是裁好的单手图**，放到整图/多手场景就失效；老检测器（MediaPipe、OpenPose）在多手、遮挡、小尺度下崩得厉害，新检测器（ContactHands 819 Mb / 3 FPS、ViTDet 1400 Mb / 1 FPS）**没法接在实时 pipeline 前面**；
- 根因被归到**数据**：缺少带多手、多尺度、强遮挡、运动模糊标注的大规模 in-the-wild 检测数据集。

## 3.2 重建端：单图直接回归 MANO 的对齐问题

ViT 大模型（HaMeR 一类，>0.5B 参数）证明了"大数据 + 大容量"有效，但**一次性从图像 token 回归 MANO** 有系统性缺陷：参数空间与像素空间不对齐，回归出的是"看上去合理但没贴住手"的姿态。已有补救是走 heatmap 之类中间表示（MobRecon、SimpleHand），代价是结构复杂。WiLoR 的答案是 **coarse-to-fine**：先粗回归，再把粗 mesh 投回特征图采特征、回归残差。

## 3.3 4D 抖动：抖动很大一部分来自检测框

逐帧独立估计在视频上会抖，常规解法是加时序模块，代价是要视频训练数据、要缓冲、要延迟。作者的主张是：**框一跳，crop 一变，重建就跳**。所以把检测做稳，逐帧方法也能拿到平滑的 4D。

## 3.4 贡献（原文三条）

1. **WHIM 数据集**：>2M in-the-wild 手部图像 + 多手检测 benchmark，2D/3D 标注一并公开；
2. **实时手部检测器**：单阶段、anchor-free，比此前 SOTA 快 45×、小 32×，mAP 平均高 26%；
3. **高保真重建器**：ViT + 多尺度 refine，FreiHAND / HO3D 全面 SOTA，不接时序模块就有很好的时序一致性。

# 四. 方法

## 4.1 总体结构：所谓 "end-to-end" 到底是什么

必须说清楚，因为标题容易误读：**WiLoR 不是"检测与重建联合训练"的端到端网络**，而是两个**分别训练**的模块串起来：

```
原图 I ─► 检测器(FCN: DarkNet+PANet) ─► {框 b_j, 左右手 y_j, 关键点}
                                        │ 按框 tight crop 到统一分辨率
                                        ▼
          重建器(ViT) ─► 粗 MANO(θ,β) + 弱透视相机(t,s) ─► 粗 mesh 投回多尺度特征图采样 ─► refine(Δθ,Δβ) ─► mesh
```

"end-to-end" 在这里指 **full-stack**：输入一张原图，输出图里**所有手**的 3D mesh，中间不需要人给框、也不假设手有几只。这个区分很重要，6.2 会拿它当批评点。与两条常见路线相比：纯重建方法（HaMeR / MobRecon / SimpleHand）靠外部给框，整图上不可用且框一抖就跟着抖；传统 pipeline（MediaPipe/OpenPose + 重建）在遮挡、小尺度处漏检，误差沿链条放大；WiLoR 把检测做成 138 FPS、自带左右手分类的一环，多手与遮挡场景下才能出稳定的 4D。

## 4.2 WHIM：自动标注 200 万张手

1. 从 **1400+ 个 YouTube 视频**抽帧，覆盖手语、做饭、日常活动、体育、游戏，ego/exo 视角都有；
2. **ViTPose + AlphaPose** 检测人，保留置信度 > 0.65 的人框；
3. 人框内跑 **MediaPipe + OpenPose + ContactHands** ensemble，框坐标按置信度加权平均：$\hat{y}=\frac{\sum_i P(b_i\mid d_i)b_i}{\sum_i P(b_i\mid d_i)}$；
4. 用三个检测器给的 2D 关键点**拟合 MANO**，优化重投影 $\mathcal{L}_{proj}=\lVert J_M-\pi(\hat{J}_s,K)\rVert_1$；
5. 手部自由度太高，纯重投影会拟出解剖学上不可能的姿势，于是加两类先验：**生物力学损失** $\mathcal{L}_{BMC}=\mathcal{L}_{BL}+\mathcal{L}_{A}$（骨长、关节角限幅，沿用 [76]），以及**在 ARCTIC 上训的 PCA 姿势先验** $\mathcal{L}_{prior}=\lVert X-[((X-\mu)U^{T})U+\mu]\rVert_2$。

## 4.3 检测器：单阶段、anchor-free、多任务

- 骨干 **DarkNet**（取 C3/C4/C5），neck 用 **PANet**（FPN + 自底向上增强，利于小目标），三个检测头对应三个尺度；
- **anchor-free**：直接回归框坐标，不依赖预设 anchor（CenterNet 式）；每个头同时输出框、**左右手分类**、手部关键点；
- 损失 $\mathcal{L}=\lambda_0\mathcal{L}_{BCE}+\lambda_1\mathcal{L}_{DFL}+\lambda_2\mathcal{L}_{CIoU}+\lambda_3\mathcal{L}_{kpts}$（分类 + 分布焦点损失 + CIoU + 关键点 L2）；
- **关键点监督为什么有用**：手是"高 articulation、低纹理一致性"的目标，纯框监督学到的特征对"手指怎么摆"不敏感，加关键点 L2 等于强迫特征编码关节位置（消融里去掉后 OxfordHands AP0.5 从 82.64 掉到 72.57）；
- **尺度与遮挡**：mosaic + mixup 增广（专治手的大小变化）、随机旋转 ±60°、平移 ±0.1、随机遮挡与裁剪；COCO-WholeBody 上手只占整图一小块，是检验小尺度检测的关键场景。

## 4.4 重建器：ViT 粗估 + 多尺度 mesh 对齐 refine

- 输入统一分辨率的 tight crop，patch embedding 成 $T_{img}$ 加位置编码；另加三个**可学习模态 token** $T_{pose}$、$T_{shape}$、$T_{cam}$，一起过 ViT encoder（初始化自 **ViTPose** 预训练权重）；
- 用 MLP 回归**粗** $\theta_c\in\mathbb{R}^{48}$、$\beta_c\in\mathbb{R}^{10}$ 与弱透视相机 $K_{cam}=\{t_{cam},s_{cam}\}$；
- **refine 模块**（本文核心）：① 把 image token reshape 成低分辨率特征图 $F_0$，用反卷积上采样出多尺度 $\{F_0,\dots,F_n\}$；② 用 $K_{cam}$ 把**粗估 mesh 的全部顶点**（不只是 21 个关节）投影到各层特征图、双线性采样 $f_0^{v}=\pi(v,K_{cam})$；③ 聚合（mean/max/sum）成全局向量，回归残差 $\Delta\theta=MLP_\theta(\square_{v\in M_l}f_0^{v})$、$\Delta\beta=MLP_\beta(\cdot)$；
- **为什么要投整个 mesh**：目标是"mesh 与图像对齐"而非"关节点对"；低分辨率图给整体形状/结构的残差，高分辨率图给手指细节的残差。

**左右手、尺度、遮挡分别在哪里解决**：左右手在**检测头**直接多分类输出 $y_j$（不靠重建后的启发式）；尺度靠 PANet 多尺度 + mosaic/mixup，重建端用固定裁剪分辨率做归一化；遮挡靠 WHIM 的遮挡样本 + 2D 重投影项 + 判别器（遮挡时退化为"先验合理"的解）。

## 4.5 损失

$$\mathcal{L}=\mathcal{L}_{3D}+\mathcal{L}_{2D}+\mathcal{L}_{mano}+\mathcal{L}_{adv}$$

- $\mathcal{L}_{3D}=\lVert V_{3D}-\hat{V}_{3D}\rVert_1$（顶点，有 3D 标注时）；$\mathcal{L}_{2D}=\lVert\pi(J_{3D},K_{cam})-\hat{J}_{2D}\rVert_1$（重投影，2D 标注也能用）
- $\mathcal{L}_{mano}=\lVert\theta-\hat{\theta}\rVert_2^2+\lVert\beta-\hat{\beta}\rVert_2^2$；$\mathcal{L}_{adv}=\lVert D(\theta,\beta)-1\rVert_2$ 用判别器逼 MANO 参数落在"像人的手"的流形上，压掉不自然的手指反折

# 五. 实验

## 5.1 手部检测（表 1，RTX 4090）

| 方法 | 模型(Mb)↓ | FPS↑ | COCO-Whole AP0.5 / mAP | Oxford AP0.5 / mAP | WHIM AP0.5 / mAP |
| --- | --- | --- | --- | --- | --- |
| MediaPipe | 25 | 25 | 15.43 / 3.72 | 8.72 / 1.80 | 53.09 / 12.01 |
| OpenPose | 141 | 29 | 37.05 / 9.06 | 20.74 / 4.41 | 76.80 / 34.25 |
| ContactHands | 819 | 3 | 50.29 / 16.67 | 70.02 / 36.41 | 93.42 / 49.44 |
| ViTDet | 1400 | 1 | 41.64 / 13.21 | 67.56 / 29.77 | 84.76 / 35.42 |
| Proposed-S | 7 | 175 | 46.96 / 18.56 | 75.21 / 38.16 | 91.80 / 46.50 |
| **Proposed-M** | 25 | 138 | **62.48 / 25.97** | **82.64 / 48.98** | **96.06 / 53.79** |

- 相对 ContactHands **45× 快、32× 小**，相对 ViTDet 模型小 56×、快 138×；
- ContactHands 在 WHIM 上 AP0.5 有 93.42（它自己就在 WHIM 标注 pipeline 里），mAP 却只有 49.44 —— **框得着但框不准**；WiLoR 的 mAP 53.79 与 Oxford 的 48.98 才是紧框能力的体现。

## 5.2 消融：数据量 > 骨干

- 训练数据 0.25M → 0.5M → 1M → 2M（WHIM），OxfordHands AP0.5 依次 49.15 / 58.32 / 69.21 / 82.64，**数据规模是第一主因**；
- 只用 OxfordHands 训练：68.15 / 70.14 AP0.5，换到 WHIM 掉 26 点 → in-the-wild 多样性不可替代；
- 骨干：ResNet50 74.13（118 Mb / 34 FPS）、**HRNet 84.82（132 Mb / 30 FPS）**——HRNet 在 OxfordHands AP0.5 上其实略高于 Proposed-M 的 82.64，作者没藏，用"25 Mb / 138 FPS"换掉了它；
- 去掉增广：mAP 掉约 14%（OxfordHands 42.17 vs 48.98）；去掉关键点损失：AP0.5 82.64 → 72.57。

## 5.3 3D 重建：FreiHAND（表 3）与 HO3Dv2（表 4）

FreiHAND（PA-MPJPE / PA-MPVPE，mm）：

| 方法 | PA-MPJPE↓ | PA-MPVPE↓ | F@5↑ | F@15↑ |
| --- | --- | --- | --- | --- |
| METRO | 6.5 | 6.3 | 0.731 | 0.984 |
| Mesh Graphormer | 5.9 | 6.0 | 0.764 | 0.986 |
| MobRecon | 5.7 | 5.8 | 0.784 | 0.986 |
| HaMeR | 6.0 | 5.7 | 0.785 | 0.990 |
| **WiLoR** | **5.5** | **5.1** | **0.825** | **0.993** |

HO3Dv2（带物体强遮挡）：

| 方法 | AUC_J↑ | PA-MPJPE↓ | AUC_V↑ | PA-MPVPE↓ | F@5↑ | F@15↑ |
| --- | --- | --- | --- | --- | --- | --- |
| AMVUR | 0.835 | 8.3 | 0.836 | 8.2 | 0.608 | 0.965 |
| HaMeR | 0.846 | 7.7 | 0.841 | 7.9 | 0.635 | 0.980 |
| **WiLoR** | **0.851** | **7.5** | **0.846** | **7.7** | **0.646** | **0.983** |

HO3D 增益（相对 HaMeR：MPJPE −0.2 mm、F@5 +1.1）远小于 FreiHAND。说明 refine 模块主要修"对齐"，遮挡下的**物体先验**它没有——那要交给 HOI 那一支工作。

## 5.4 动态重建：没有时序模块也能不抖（表 6，HO3D 逐帧重建设列，×100）

| 方法 | MPFVE↓ | MPFJE↓ | Jitter↓ | RTE↓ |
| --- | --- | --- | --- | --- |
| MeshGraphormer | 21.86 | 4.99 | 41.16 | 7.92 |
| SimpleHand | 19.72 | 5.12 | 38.53 | 6.04 |
| HaMeR | 10.60 | 1.768 | 20.43 | 2.92 |
| **WiLoR** | **4.43** | **0.762** | **5.92** | **0.07** |

**这是全文最有说服力的实验**：RTE（手腕帧间位移误差）从 HaMeR 的 2.92 降到 **0.07**（近 40×），Jitter 从 20.43 降到 5.92。作者把功劳归给"检测稳 → crop 稳 → 重建稳"，而非任何时序建模。方法论价值：**先怀疑输入，再怀疑模型**。

## 5.5 重建消融（表 5，FreiHAND）

- **多尺度 vs 单尺度 refine**：PA-MPVPE 5.9 → 5.1，证明"高分辨率特征给手指细节"是真的在起作用；去掉 refine 模块则 5.8；
- **数据规模**：只用 FreiHAND（约 13 万张合成）6.1，用 HaMeR 的数据集 5.9，用本文 4.2M 混合数据 **5.5** —— 这 0.6 mm 全来自数据；
- **预训练与骨干**：去掉 ViTPose 初始化掉到 5.9，换 FastViT 掉到 6.3，ViT 从头训在小数据上确实不行。

# 六. 评价

## 6.1 优点

1. **把"检测"当一等公民**。这是最大贡献也最易被忽略：社区一直在卷重建网络，作者指出"框不对，后面都白搭"，并用 RTE 0.07 把论点钉死。
2. **工程取舍极其克制**。25 Mb / 138 FPS 检测器 + 单 crop 重建器，整栈实时、能上移动端；没有堆时序模块、没有堆扩散、没有堆大模型。
3. **refine 模块干净可迁移**。不引入 heatmap 中间表示，直接把粗 mesh 投回 ViT 自己的特征图采多尺度特征，全可微、可插拔，对任何"参数回归不贴图"的任务（人体、物体、脸）都适用。
4. **数据与 benchmark 一起开源**，WHIM 补上"多手检测"这块空白；消融把数据规模、骨干、预训练、单/多尺度、增广、关键点损失各给了一条曲线，且**没藏 HRNet 的反例**。

## 6.2 局限

### 作者自述

- 检测与重建**没有联合优化**：检测器只优化框/左右手/关键点，重建器看不到检测的不确定性，检测错了也无法回传梯度纠正。
- **没有时序模块**，用不了未来帧；作者把它说成优点（无需缓冲、无延迟），但快速运动、长遮挡下逐帧仍会失效。
- 未涉及**手-物交互的物理约束**——HO3D 增益明显小于 FreiHAND 就是证据。

### 我的判断

- **"end-to-end" 是营销词**：链路是两个独立训练的模型 + 一次 crop，严格说是 full-stack pipeline。论文也没做"联合训练 vs 分开训练"的对照实验，所以"为什么联合更好"**其实没被回答**（它回答的是"为什么好检测器更好"）。
- **crop 是信息瓶颈**：tight crop 丢掉手与身体、手与物体的相对位置，天生做不了"手在干什么"这类交互理解，也拿不到绝对空间位置（只有相对相机的弱透视）。
- **WHIM 标注噪声未量化**：200 万张全靠 ensemble + 拟合自动生成，既没报标注精度也没做人标子集校验。检测器在 WHIM 上 96.06 的 AP0.5 有"自己测自己"的成分（ContactHands 同理）。
- **表 2 的 HRNet 一行削弱了"轻量也最强"的叙事**：OxfordHands 上 84.82 > 82.64，用 FPS 辩护合理，但标题里的 SOTA 应限定为"实时方法中的 SOTA"。
- **缺推理耗时分解**：只给检测器 FPS（138/175），重建端单帧耗时没报，"real-time full stack" 的整栈数字缺失；左右手只在检测头分类，双手交叠、前置镜像自拍等情形也无专门分析。

## 6.3 与已有笔记的关系

| 相关笔记 | 关系 |
| --- | --- |
| [[Part11 SMPL]] | MANO 是 SMPL 的手部特化版：同样的 PCA 形状空间 + 线性混合蒙皮 + 关节树，只是 16 关节 / 778 顶点；WiLoR 回归的 $\theta\in\mathbb{R}^{48}$、$\beta\in\mathbb{R}^{10}$ 就是 MANO 参数 |
| [[Part12 HMR]] | **手部版的 HMR**：同一条"ViT 编码 → 回归参数 → 判别器保合理性"路线，HMR 做身体、WiLoR 做手；差别是 WiLoR 多了"检测 + crop"前端与 mesh 对齐的 refine 后端 |
| [[Part13 OnlineHMR]] | 正好**相反思路**：OnlineHMR 用在线时序优化换平滑，WiLoR 靠"检测稳"换平滑；两者可在同一系统里对照，看谁对 jitter 贡献更大 |
| [[Part15 CONTHO]] / [[Part16 RoHOI]] | WiLoR 缺的正是"手-物接触"这一层；CONTHO 估接触、RoHOI 做手-物交互重建，WiLoR 可作为它们的前端（给出每只手的 MANO 初始化） |
| [[Part29 FiGMo]] | FiGMo 的姿态编码器吃 2D/3D 骨架，WiLoR 正是"从原图拿到手部 3D 骨架"的那一环，输出可直接接进 FiGMo |

# 七. 结论与可延伸的点

**结论**：手部 3D 重建的瓶颈不只在重建网络，更在"框从哪来"。WiLoR 用 200 万张自采数据把检测做到 25 Mb / 138 FPS 且 mAP 超过前 SOTA，再用"把粗 mesh 投回特征图"的多尺度 refine 补回参数回归的对齐误差，于是在 FreiHAND（PA-MPJPE 5.5 / PA-MPVPE 5.1）、HO3D（AUC_J 0.851）与**无时序模块的动态重建**（RTE 0.07）三处都最好。它的方法论价值大于绝对值：**先修输入，再修模型**。

**可以延伸的三个方向**：

1. **检测-重建联合训练**：现在两者之间只传一个硬框。可把重建的 2D 重投影残差回传给检测头（类似 DETR 的 set loss），让框主动去"让重建更好"，这才是真正的 end-to-end，也正好补上论文没做的对照实验。
2. **把 crop 换成"手 + 上下文"**：若改成"手框按比例外扩 + 全身/物体 token 注入"，就能同时做重建与交互理解，直接对接 [[Part15 CONTHO]] / [[Part16 RoHOI]]。
3. **不确定度驱动的时序融合**：RTE 已经很低，剩余失效场景是快速运动与长遮挡。让检测头输出框的方差，在视频里做"按不确定度加权"的轻量融合（比全时序 transformer 便宜得多），可用 WiLoR 自己的输出当伪标签来训。