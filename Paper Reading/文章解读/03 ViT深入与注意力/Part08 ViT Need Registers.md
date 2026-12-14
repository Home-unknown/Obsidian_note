# 一. 原文 (Registers)

[[Registers ViT.pdf]] ( _Vision Transformers Need Registers_ )

- 作者：Timothée Darcet、Maxime Oquab、Julien Mairal、Piotr Bojanowski（FAIR, Meta；Univ. Grenoble Alpes / Inria / CNRS / Grenoble INP / LJK）；ICLR 2024（arXiv:2309.16588v2）
- 项目页：论文**未给出**；代码基于 facebookresearch/deit、open_clip、dinov2

-----------------------------------------
# ------------------------- 我是分割线 --------------------------
-----------------------------------------

# 二. 一句话概要

ViT（标签监督、图文监督、自监督皆然）的特征图里会自发出现约 **2%** 的"高范数 token"，范数约为常规 patch token 的 **10 倍**；它们长在信息冗余的背景 patch 上，**丢掉局部信息、改存全局信息**，像一块被征用的草稿纸。作者加 $N=4$ 个可学习、无图像含义、输出即丢弃的 **register token**，给模型一块专用草稿纸——伪影消失，ImageNet 不掉点，ADE20k / NYUd 与 LOST 目标发现变好。

# 三. 背景与动机

## 3.1 现象：注意力图上的孤立尖峰

DINOv2 稠密特征很强，但套上基于 DINO 注意力图的 LOST 后只与有监督 backbone 相当。根因不是特征差，而是**特征图里有异常 token**：注意力图出现孤立亮斑，落在背景，与内容无关；这不是某个 recipe 的 bug，而是现代 ViT 的默认行为，第一代 DINO 才是例外。

| 模型 | 监督 | 规模 | 高范数伪影 | 依据 |
| --- | --- | --- | --- | --- |
| DeiT-III | 标签（IN-22k） | B、L | 是 | 图 2 |
| OpenCLIP | 图文对齐 | B/16、L | 是 | 图 2 |
| DINO | 自蒸馏 | B/16 | **否** | 图 2、图 3 |
| DINOv2 | 自蒸馏 | g/14（40 层） | 是，范数 >150 占 **2.37%** | 图 3 |

## 3.2 伪影的四个可测性质（ViT-g/14，输出层）

| 性质 | 度量 | 正常 token | 高范数 token |
| --- | --- | --- | --- |
| 范数 / 占比 | $\ell_2$，阈值 $\tau=150$；全序列占比 | 0–100 | 约 10×，双峰；约 2%（实测 **2.37%**） |
| 局部信息 | 线性探针：位置 top-1 / 重建 L2 | 41.7 / 18.38 | **22.8 / 25.23** |
| 全局信息 | 线性探针：ImageNet top-1 | 65.8 | **69.0** |

后两行是关键：**局部信息更少、全局信息更多**（14 个数据集一致；Aircraft：17.1 / 79.1 / [CLS] 87.3）。它们已经不是 patch，而是第二、第三个 [CLS]。

出现条件：**从 ViT-Large 起**才有（Tiny/Small/Base 都没有，图 4c）；DINOv2 在**约 1/3 训练之后**出现（图 4b）；DeiT-III、OpenCLIP 在 B 规模就有；作者承认"**未能完全确定**是训练中哪些方面导致伪影"。

## 3.3 为什么必须修

token 扔了局部信息，等于在特征图上挖盲点，分割/深度直接吃亏；注意力峰值被占据，LOST 会把伪影当物体种子。分类不受影响、定位受损，正是"通用特征"最不该有的偏科。作者判断克制：行为**本身不算错**，错的是它**发生在 patch token 身上**，修法不是禁止全局计算，而是给它专门的房间。

# 四. 方法

## 4.1 结构改动：往序列里塞 $N$ 个空 token

在 patch embedding 之后、第一个 block 之前拼接 $N$ 个**可学习** token（初始化同 [CLS]），位置编码照常加：

$$\mathbf{z}^{(0)}=\left[\mathbf{x}_{\mathrm{cls}};\ \mathbf{r}_1;\ \dots;\ \mathbf{r}_N;\ \mathbf{x}_1;\ \dots;\ \mathbf{x}_M\right]+\mathbf{E}_{\mathrm{pos}},\qquad N=4$$

前向与普通 ViT 相同，**输出端只取 [CLS] 与 $M$ 个 patch token**，register 输出训练/推理中都丢弃：不加监督、不新增损失、不改优化器/数据/augmentation；$N=4$ 时 FLOPs 增加 **< 2%**（$N=16$ 最多约 6%）。

$$\mathcal{L}=\mathcal{L}_{\text{task}}\!\left(f_\theta(\mathbf{z}^{(L)}_{\mathrm{cls}}),\,y\right)\quad\text{或}\quad \mathcal{L}_{\text{SSL}}\!\left(\{\mathbf{z}^{(L)}_{j}\}_{j\in\mathcal{P}}\right),\qquad \mathbf{z}^{(L)}_{r}\ \text{不进入损失}$$

register 没有指定存什么，只是在 softmax 里多出几个**可被写入的位置**，写什么由任务损失倒逼——不同于 Memory Transformer、DETR query，register 无输入也无输出。

## 4.2 为什么"多给几个空位"就能把伪影吸走

**（1）现象层：高范数整体转移。** 加 register 后 patch 范数分布回到单峰，**高范数全集中到 register 上**（附录 D.1）。探针支持"角色转移"：Aircraft 上原 outlier patch 分类 73.3，加 1 个后 outlier 消失、register 达 71.1，[CLS] 84.6→85.2（表 4）；普通 patch 几乎不变（位置 66.3→65.8，重建 15.9→16.0，表 5）——**只吸走异常，没改正常特征**。

**（2）机制层：注意力是归一化预算，多一个可写槽位就少一次"征用"。**

$$\mathbf{A}^{(h)}=\mathrm{softmax}\!\left(\frac{\mathbf{Q}^{(h)}\mathbf{K}^{(h)\top}}{\sqrt{d_h}}\right),\qquad A^{(h)}_{ij}=\frac{\exp\!\left(\mathbf{q}_i^{(h)\top}\mathbf{k}_j^{(h)}/\sqrt{d_h}\right)}{\sum_{j'}\exp\!\left(\mathbf{q}_i^{(h)\top}\mathbf{k}_{j'}^{(h)}/\sqrt{d_h}\right)}$$

没有 register 时，模型要让某 token 承担"全局广播"，只能把 patch 写成大范数：$\lVert\mathbf{k}\rVert$ 一大，$\mathbf{q}^\top\mathbf{k}$ 方差随之变大，softmax 更易饱和。有了 register，最优解变成"写进本就无信息可保的槽位"，**改它不损失任何局部信息**。

**（3）假设层：这是一种"回收"。** 高范数 token 落在与邻居高度相似、局部信息可丢的 patch 上，作者据此认为模型学会了"识别冗余 patch → 征用 token → 改成全局工作区"；register 不创造机制，只把它**隔离**出来（not to create but to isolate）。对照（附录 E）：MAE 无伪影，因其损失只作用于被 mask patch 的局部重建。

## 4.3 度量：范数判据 + 注意力份额

主判据是**输出范数阈值**，粗糙但任何 checkpoint 能跑：

$$\mathcal{O}=\left\{j:\ \lVert \mathbf{z}_j^{(L)}\rVert_2>\tau\right\},\qquad \tau=150$$

阈值 150 是**手工挑的**（依据双峰分布），跨模型会变；记高范数占比为 $\rho$，ViT-g/14 上 $\rho=2.37\%$。想更细地看"注意力去了哪"，可补一个论文未用但互补的量——**每个 register 从 patch query 分到的平均注意力比例**：

$$\bar{m}_r=\frac{1}{H}\sum_{h=1}^{H}\frac{1}{M}\sum_{i\in\mathcal{P}}A^{(h)}_{i,\,r},\qquad \sum_{c\in\{\mathrm{cls}\}\cup\mathcal{R}\cup\mathcal{P}}\bar{m}_c=1$$

**$\bar m_r$ 是笔记补充的度量，论文只用了范数与线性探针。**

# 五. 实验

## 5.1 设置

三套 recipe 各训一对（有/无 register），**冻结 backbone 做线性探针**：DeiT-III（ViT-B）、OpenCLIP（ViT-B/16）、DINOv2（ViT-L/14），均 $N=4$；下游 ImageNet / ADE20k / NYUd / LOST。

## 5.2 主结果：不掉点，稠密任务小幅变好（表 2a）

| 模型 | ImageNet top-1 | ADE20k mIoU | NYUd rmse ↓ |
| --- | --- | --- | --- |
| DeiT-III | 84.7 | 38.9 | 0.511 |
| DeiT-III + reg | 84.7 | **39.1** | 0.512 |
| OpenCLIP | 78.2 | 26.6 | 0.702 |
| OpenCLIP + reg | 78.1 | **26.7** | **0.661** |
| DINOv2 | 84.3 | 46.6 | 0.378 |
| DINOv2 + reg | **84.8** | **47.9** | **0.366** |

ImageNet 基本不动，不是"用分类换分割"；稠密任务一致变好：ADE20k +0.2 / +0.1 / **+1.3**，NYUd −0.012 / −0.041 / −0.012；DINOv2 增益最大，恰好它伪影最重。其余多在噪声边缘——**卖点是伪影被清除、特征图变平滑，精度是副产品。**

## 5.3 目标发现：提升最大的一项（表 3，LOST，corloc）

| backbone | VOC 2007 | VOC 2012 | COCO 20k |
| --- | --- | --- | --- |
| DeiT-III | 11.7 | 13.1 | 10.7 |
| DeiT-III + reg | **27.1** | **32.7** | **25.1** |
| OpenCLIP | 38.8 | 44.3 | 31.0 |
| OpenCLIP + reg | 37.1 | 42.0 | 27.9 |
| DINOv2 | 35.3 | 40.2 | 26.9 |
| DINOv2 + reg | **55.4** | **60.0** | **42.0** |

- DINOv2 + reg 在 VOC07 **+20.1**，但仍低于原始 DINO 的 61.9：修好了，没追平第一代；DeiT-III 几乎翻倍（11.7→27.1），有监督 ViT 的注意力图原本"不可用"。
- **OpenCLIP 反而略降**（38.8→37.1）：附录 C 说其 outlier 活在 **value 投影的零空间**里，LOST 用 value 时本就被滤掉——"伪影伤害下游"取决于下游读哪一路特征。

## 5.4 register 数量消融（图 8，DINOv2 ViT-L/14，$N\in\{0,1,2,4,8,16\}$）

论文**只给曲线、没有逐点数值表**：$N=0$ 可见尖峰；**$N=1$ 伪影即消失**；ImageNet 随 $N$ **单调上升**；分割/深度在很小 $N$ 就拿到大部分增益、之后**很早饱和**。全部实验固定 $N=4$。

## 5.5 附录细节

register 会**自发分化**（图 9、16）：不同 register 的注意力落在场景不同区域，类似 slot attention，且**无损失项要求**；伪影出现在**所有 head**，位置偏边框。

# 六. 评价

## 6.1 优点

1. **把玄学伪影变成一个标量**：$\lVert z\rVert_2>150$ 粗糙但有效，配位置/重建/分类三个探针，把"这些 token 是什么"拆成可证伪的问题。
2. **修法性价比极高**：4 个 token、<2% FLOPs、零新超参、零新损失，三套 recipe 全部生效——说明触到了真机制。
3. **叙事干净且诚实**：附录 D 证明高范数整体转移、普通 patch 不变；并主动报告反例（OpenCLIP 上 LOST 变差）。

## 6.2 局限

- **解释停在功能主义层面**：只说"需要全局工作区"，没回答为什么范数变大、为什么第 15 层、为什么 1/3 训练后、为什么 DINO 没有——是描述，不是推导。
- **判据依赖手工阈值**：$\tau=150$ 跨模型要重标定；2.37%、10× 都是经验值。
- **$N$ 无原则**：1 个够去伪影、4 个是拍的，ImageNet 还想要更多。
- **覆盖面与增益有限**：3 个 recipe、ViT-B/L/g、分类预训练，未涉及混合架构、专用 backbone、视频 ViT；多数提升在噪声内；必须从头重训。

## 6.3 与已有笔记的关系

| 相关笔记 | 关系 |
| --- | --- |
| [[Part03 ViT]] | 前置：$\mathbf{z}^{(0)}=[\mathrm{cls};\mathbf{r};\mathbf{x}]+\mathbf{E}_{\mathrm{pos}}$ 就是 ViT 序列再加几个槽位；不懂 [CLS] 如何聚合全局，就看不懂"高范数 token 是第二个 CLS" |
| [[Part04 MAE]] | 关键对照：MAE 是**局部像素重建**，无全局聚合激励，附录 E 无伪影，反向印证"伪影来自全局目标" |
| [[Part09 ViT Need More Than Registers]] | 直接反驳：register 只是把症状**搬家**，根因是"惰性聚合"（背景 patch 数量占优 → 用来编码全局语义 → 前景语义扩散）；本文给现象，该文给机制 |
| [[Part10 NSA]] | 远邻：NSA 在**序列维**做块级压缩 + Top-n 选择 + 滑窗，回答"预算怎么花"；本文回答"多出的预算放哪个 token"，可组合 |

# 七. 结论与可延伸的点

**结论**：ViT 会在中层把"信息冗余的背景 patch"自发征用为全局计算的工作区，表现为约 2%、范数约 10× 的 outlier token；既是可解释性问题（注意力尖峰），也是密集预测问题（局部信息被丢弃）。解法不必动目标函数——预留几个无输入、无输出用途的 register，让"征用"有合法去处。

**与 [[Part09 ViT Need More Than Registers]] 的对照（重点）**

| 维度 | 本文（Registers, ICLR 2024） | Part09（LaSt-ViT） |
| --- | --- | --- |
| 伪影是什么 | 高范数 token，是"模型需要全局工作区"的**表现** | high-norm 只是**表象** |
| 根因 | 全局聚合目标 + 全局注意力下，模型挑冗余 patch 当草稿纸（功能解释） | lazy aggregation：图像级监督 + 全局注意力下走最省力路径，**数量占优的背景 patch** 编码全局语义，前景语义扩散 |
| 干预 | 加 $N$ 个空槽位，把行为**隔离**出去 | 改聚合方式：通道维低通 + 逐通道挑最稳定 K 个 patch 聚合 CLS |
| 对彼此 | — | 加 register 只是"把症状搬到别的 token 上"，属事后擦屁股 |
| 共同点 | 都承认模型需要全局聚合、高范数本身不是 bug；都用"特征图是否平滑 / 定位是否准"作判据 | 同左 |

**可延伸**

1. **训练动力学 + 探针**：伪影在第 15/40 层、1/3 进度出现，像一次相变；可用 checkpoint 插值 + 探针看"何时开始丢局部信息"，并把 $\bar m_r$ 当"全局信息路由"指标测 lr / EMA 是否移动相变点。
2. **判决性实验**：同一 checkpoint 上同时测 (a) 高范数占比、(b) 前景-背景可分性（Patch Score / Point-in-Box）、(c) 加 register 前后的变化。若 (a) 归零而 (b) 不变，则"隔离"叙事与 Part09"掩盖"批评可以同时为真。

### 附：作者原有笔记（原文保留，未改动）

### 一. Title (Vision Transformers Need Registers)
**ViT**: 将NLP的Transformer迁移到CV
patch -> Word Embedding -> Position Embedding ->
\[cls] token -> Transformer -> MLP -> ...

**Register**: 寄存器
Register Token：
一组额外、可学习、没有图像空间含义的虚拟Token，
在推理结束之后会被抛弃，不用来做预测

### 二. Abstract
#### 2.1）ViT 遗留的问题
### 1. 前景 & 背景
ViT 把图片切成很多**patch（图块）**：

- **前景 patch**：你关心的主体目标
	- 落在目标物体上的图块，包含目标的特征，模型需要重点关注
- **背景 patch**：图片里剩下的无关区域
	- 落在环境上的图块，大多是无关噪声

> 前景：物体、人、动物（模型要识别 / 重建的核心）
> 背景：草地、墙面、天空、地板（环境、杂物）

### 2. 原始 ViT（Vanilla ViT）问题
原生 ViT 的自注意力**平等对待所有 patch**。背景patch 会和 前景patch 做注意力交互：

- 背景里杂乱纹理会干扰主体特征
- 模型容易把背景的特征学进去，泛化变差

#### 在不同任务下的理解
1. **图像分类** 前景：图片里的类别主体（猫）；背景：猫后面的墙。模型要区分，不要被背景干扰。
2. **目标检测 / HOI** 前景：人 + 交互物体；背景：场景。需要把前景框出来。
3. **CLIP 对比学习** CLIP 容易**shortcut 捷径学习**：模型不去学前景物体，而是学习背景纹理来匹配文本，导致泛化差。

> 例：
> 训练集 “在沙滩上的狗”，模型学到沙滩特征，而不是狗本身；换草地图片就识别失败。

#### 2.2）Register token 就是用来缓解这个问题
原始 ViT，背景 patch 之间、背景对前景乱做 attention；

加入 register 之后，**杂乱背景信息尽量吸收到 register token 里**，
减少背景 patch 直接和前景目标 patch 做注意力，保护前景特征。

### 三. Introduction
三种监督方式下训练，前两者在注意力图上均有异常峰值问题
- 标签监督 (DeiT-Ⅲ)
- 文本监督 (OpenCLIP)
- 自监督 (DINO DINOv2)

### 四. Conclusion

### 五. Related Work

### 六. 正文

### 七. Experiment

### 八. ReFlection