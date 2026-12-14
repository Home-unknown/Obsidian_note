# 一. 正则化层（Regularization Layer）

## 1）作用
用于防止过拟合、提高模型泛化能力

通过对“网络结构”或“参数”施加额外的约束或随机扰动

使模型不能过度依赖训练数据中的特定模式

从而在未知数据上表现更好

---------

正则化与归一化层（如 BatchNorm）不同

正则化层的主要目标是抑制过拟合

而非加速训练收敛

两者可以协同使用

---------

我们常说的 L1、L2 正则化也属于“正则化技术”

但这些不通过 PyTorch 中的“层”实现

而是通过

“优化器的 weight_decay 参数”or “手动添加惩罚项”实现

---------  

eg）L2 正则化（权重衰减，Weight Decay）

```text
optimizer = torch.optim.SGD(model.parameters(), lr=0.01, weight_decay=1e-5)
```

  
# 二. torch.nn 提供了几种正则化层：

## 1）Dropout 层
### 1.1 语法
nn.Dropout(p=0.5)

### 1.2 原理
训练时，以概率 p 将输入张量的每个元素独立地置为 0

推理时（评估时）

调用 model.eval() 自动禁用 Dropout

Dropout 层不进行任何操作

### 1.3 作用
Dropout 能迫使网络学习冗余表示

避免神经元之间复杂的共适应关系，增强泛化能力

通常放在全连接层或卷积层之后、激活函数之后

### 1.4 参数：
**p**：元素被置零的概率，典型值 0.2 ~ 0.5

**inplace**：是否原地修改输入（ 节省内存，但可能影响梯度 ）

### 1.5 代码示例：
经典结构 Linear → ReLU → Dropout

```python
import torch.nn as nn

model = nn.Sequential(
    nn.Linear(256, 128),
    nn.ReLU(),

    # 丢弃一半神经元
    nn.Dropout(p=0.5),   
    nn.Linear(128, 10)
)
```

实际模型中

正则化层和归一化层常常一起使用

```python
class ConvBlock(nn.Module):
    def __init__(self, in_ch, out_ch):
        super().__init__()
        self.conv = nn.Conv2d(in_ch, out_ch, 3, padding=1)

        # 归一化：稳定训练
        self.bn = nn.BatchNorm2d(out_ch)   
        self.relu = nn.ReLU(inplace=True)

        # 正则化：防止过拟合
        self.drop = nn.Dropout2d(0.2)   

    def forward(self, x):
        return self.drop(self.relu(self.bn(self.conv(x))))
```