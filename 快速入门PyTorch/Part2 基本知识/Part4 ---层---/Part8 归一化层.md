归一化层通过对每层输入进行 "标准化 (归一化) "

来缓解内部协变量偏移问题

可以加速训练、稳定收敛、允许更大学习率

  

# 一. torch.nn 中提供了多种归一化层

## 1）BatchNorm（批归一化）

### 1.1 分类
- 1维： nn.BatchNorm1d ( num_features )
- 2维： nn.BatchNorm2d ( num_features )
- 3维： nn.BatchNorm3d ( num_features )

### 1.2 原理
对每个通道 c （ 保留通道维度独立 ）

计算当前 batch 中“所有样本”

在该通道上的“均值”和“方差”

  
### 1.3 适用对象
适用于 CNN 图像分类、目标检测等

（ BatchNorm 需要较大 batch size 才能获得稳定统计量

若 batch size 较小（<8），可能统计量不可靠，从而性能下降 ）

### 1.4 参数

**num_features**（必需） ：输入通道数

**eps** ：分母加的小常数，默认 1e-5

**momentum** ：全局统计量的更新动量，默认 0.1

**affine**：是否包含可学习的 γ,  β，默认 True

**track_running_stats**：是否跟踪全局统计量，默认 True（推理时使用）

### 1.5 代码示例

```python
import torch.nn as nn
# 输入 (N, C, H, W)
bn = nn.BatchNorm2d(64)
```


## 2）LayerNorm（层归一化）

### 2.1 分类
nn.LayerNorm(normalized_shape)

  
### 2.2 原理
对每个样本

计算所有特征的“均值”和“方差”

对单个样本的“所有特征”进行标准化（跨通道、跨空间位置）

优势是不依赖 batch size

### 2.3 适用对象
适用于“小 batch” 和“变长序列”

适用于 RNN、LSTM、Transformer

（ 尤其是序列任务，因为 batch 内长度可能不同 ）

### 2.4 参数

**normalized_shape** ：要归一化的最后几个维度

**eps** ：分母加的小常数，默认 1e-5

**elementwise_affine**：是否包含可学习的的仿射参数 weight 和 bias
决定是否让模型自己学习归一化后的“缩放”和“平移”，默认 True

## 2.5 代码示例：

```python
import torch.nn as nn
# 输入 (N, seq_len, d_model)
ln = nn.LayerNorm(d_model)   # 对最后维度做归一化
# 或对 (seq_len, d_model) 都做归一化：normalized_shape=(seq_len, d_model)
```

# 三. 批归一化 Batch normalization vs 层归一化 Layer normalization

eg）

| 学生/学科 | 语文 | 数学 | 英语 |
| --------- | ---- | ---- | ---- |
| **张三**  | 8    | 9    | 7    |
| **李四**  | 5    | 6    | 4    |
| **王五**  | 9    | 8    | 9    |

## 1）批归一化 Batch normalization 

把所有学生的“语文成绩”[8,5,9] 拿出来

计算均值、标准差，进行归一化

数学、英语同理

（ 对“不同对象”的“同一特征”，进行归一化 ）

## 2）层归一化 Layer normalization ：

把一个学生的所有科目成绩拿出来，进行归一化

先拿张三的成绩 [8,9,7] ，进行归一化

李四、王五同理

（ 对“同一对象”的“不同特征”，进行归一化 ）

## 3）为什么序列任务用 “归一化 Layer Norm”：

因为“序列任务”处理的是“变长的句子”

### 如果用“批归一化”

“不同对象”的特征长度不同，对齐困难

有些长，有些短，导致归一化效果不好

（ 理解：有人考 3 个科目，有人考 100 个科目

不好对齐，不好归一化 ）

### 如果用“层归一化”，则没有这个问题

每次对“同一对象”进行归一化，特征长度不同不影响

（ 理解：有人考 3 个科目，有人考 100 个科目

但分别独立进行归一化，长度不同互不影响 ）

## 4）实践示例：

### CNN + BatchNorm 结构

```python
import torch
import torch.nn as nn

class ConvBlock(nn.Module):
    def __init__(self, in_ch, out_ch):
        super().__init__()
        self.conv = nn.Conv2d(in_ch, out_ch, 3, padding=1)

        # 归一化层 BatchNorm
        self.bn = nn.BatchNorm2d(out_ch) 

        self.relu = nn.ReLU(inplace=True)

    def forward(self, x):
        return self.relu(self.bn(self.conv(x)))
```

### Transformer + LayerNorm 结构

```python
class TransformerEncoderLayer(nn.Module):
    def __init__(self, d_model, nhead):
        super().__init__()
        self.self_attn = nn.MultiheadAttention(d_model, nhead)

        # 残差后归一化 LayerNorm 
        self.norm1 = nn.LayerNorm(d_model)  
        self.norm2 = nn.LayerNorm(d_model)

        self.ffn = nn.Sequential(
            nn.Linear(d_model, 4*d_model),
            nn.ReLU(),
            nn.Linear(4*d_model, d_model)
        )

    def forward(self, x):
        x = x + self.self_attn(x, x, x)[0]
        x = self.norm1(x)
        x = x + self.ffn(x)
        x = self.norm2(x)
        return x
```