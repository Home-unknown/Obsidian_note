# 一. 原文 (ViT)

[[ViT.pdf]] ( _An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale_ )

[[ViT.drawio]]

# 二. 概要

# 三. 背景与动机
## 3.1 NLP 已经证明"规模"，视觉还停在 CNN

## 3.2 直接把像素喂给注意力为什么不行
若每个像素是一个 token，序列长 $N=H\times W$，自注意力代价 $O(N^2)$；
$224\times224$ 就是 50176 个 token，注意力矩阵约 $2.5\times10^9$ 项，无法承受。

此前工作都在"改注意力"：局部窗口、稀疏模式、轴向分解、$2\times2$ patch 等。

本文的观察是：**也可以改输入**——把 $16\times16$ patch 当成"词"，序列长度降到 196，标准全局注意力就可行。

## 3.3 归纳偏置：CNN 的强先验 vs Transformer 的弱先验

**Inductive Bias（归纳偏置）**：模型见数据前就带有的假设，即"先验知识"；CNN 把它硬编码进每一层：

1. **locality（局部性）**：相邻像素/区域的特征相关，卷积核只看一个小窗口；
2. **translation equivariance（平移等变性）**：$f(g(x))=g(f(x))$，把 $f$ 理解为卷积、$g$ 理解为平移——先平移再卷积等于先卷积再平移，权重共享使同一模式出现在任何位置都被同样检测；
3. **2D 邻域结构**：卷积核天然知道上下左右。

ViT 里只有 MLP 是逐 token 的（因此局部、平移等变），自注意力层从开始就是全局的；2D 结构只在两处被手工注入：**切 patch** 和**微调时对位置编码做 2D 插值**。位置编码初始化时不携带 2D 位置信息，patch 间的空间关系必须从数据里学。

| 维度 | CNN（ResNet / BiT） | ViT |
| --- | --- | --- |
| 局部性 | 每层硬编码 | 无，需从数据学 |
| 平移等变 | 卷积 + 权重共享 | 仅 MLP 逐 token 成立，注意力全局 |
| 2D 邻域 | 卷积核结构 | 只在切 patch / 位置编码插值时注入 |
| 感受野 | 逐层扩大 | 第一层即全局 |
| 小数据参数效率 | 高 | 低，易过拟合 |
| 大数据 scaling | 会饱和 | 持续受益，scaling 更好 |

原文的措辞是 "large scale training trumps inductive bias"：
数据足够大时，与其把先验写进结构，不如让模型自己学。

# 四. 方法

## 4.1 整体流程（五步）

1. 图像 $224\times224$ → 切成 **16×16** 的 patch，共 $14\times14=196$ 个；
2. 每个 patch 展平成 $16\times16\times3=768$ 维，**线性投影**成 $D$ 维 token（等价于 kernel=stride=16 的卷积）；
3. 在最前面拼一个 **[CLS] token**（分类用），并加**位置编码**（1D、可学习）；
4. 送入**标准 Transformer Encoder**（Base 12 层 / Large 24 层 / Huge 32 层），不做任何图像特化；
5. 取 [CLS] 的输出接 MLP head 做分类。

