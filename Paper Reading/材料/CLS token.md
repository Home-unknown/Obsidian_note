> CLS = **class token**，分类 token，就是一个**专门用来存整张图片全局信息的向量**

## 1. 长什么样

它是**一个可学习的向量**，维度和 patch embedding 一样（MAE 里是 768 维），形状 `[1, 1, 768]`。 不是从图片切出来的 patch，是模型自己学出来的参数，**和网络权重一起训练更新**。

## 2. 在输入里放哪里

把它插到所有 patch token**最前面**： `[CLS token, patch1, patch2, patch3 ... patch196]`

- patch token：图片切成一块块得到，代表局部图像信息
- CLS token：单独加的，**不对应图像任何一块像素**

## 3. Transformer 怎么处理

所有 token（CLS + patch）一起进多头注意力： 注意力机制会让 CLS 这个位置，**和所有 patch 互相做注意力计算**。 经过多层 Transformer 之后，**CLS 位置的输出，就整合了整张图全部 patch 的信息**，变成一张图的全局表征。

> ✅ 一句话： 各个 patch 存图片局部；CLS 向量专门收集**整张图片的全局信息**。

## 4. 在 MAE 里的特殊规则（重点！）

MAE 做掩码的时候，**只 mask patch，永远不动 CLS**：

- 75% 的图像 patch 被 mask 删掉，不进 encoder
- CLS token 一定会保留，送入 Encoder 训练结束后： 取 Encoder 输出的第 0 个位置：`x[:,0,:]`，这个就是 CLS 向量，代表整张图片。

## 5. 用途（预训练 → 下游任务）

1. MAE 预训练阶段：CLS 跟着一起训练，但**预训练 loss 不用它**，预训练只重建像素 patch
2. 微调分类任务：直接拿这个 CLS 向量，后面接一层 Linear，输出类别，用来图像分类。

## 6. 对比：CLS vs 全局平均池化

- CLS：单独一个 token，由注意力主动汇总全局信息；ViT 原版方案
- AvgPool：把所有 patch 输出求平均，得到全局向量；不需要额外 CLS token

## 7. 举个直观例子

输入一张猫的图片，切成 196 个 patch（耳朵、眼睛、身子、尾巴…）

- patch1：耳朵
- patch2：眼睛
- patch3：身体
- …
- **CLS 向量：把耳朵、眼睛、身子、尾巴全部信息汇总，代表【这是一只猫】**