# 一. nn.Linear (全连接层)

线性层是神经网络中最基础的层之一，执行线性变换 $y=W^Tx+b$
适用于全连接网络（MLP）、分类器的最后一层、特征投影

- **torch.nn.Linear( in_features, out_features, bias=True )**
	- in_features ：输入特征数 （ 输入维度 ）
	- out_features ：输出特征数（ 输出维度 ）
	- bias ：是否添加可学习的偏置项，默认为 True

  
# 二. 单层线性层（全连接层）
现实场景中的神经网络，常为“多层”线性层的组合

![](https://pic4.zhimg.com/v2-09590a9d588a01a2bc73f06fa2fcdbe7_1440w.jpg)

可通过 torch.nn.Parameter，维护两个线性层内部参数 ：
weight：权重
bias：偏执
会在训练过程中通过反向传播自动更新

```python
import torch
import torch.nn as nn

# 初始化一个线性层，输入维度是 5，输出维度是 3
linear = nn.Linear(in_features=5, out_features=3)

# 传入 5 个样本，每个样本的维度是 5
x1 = torch.randn(5, 5)            # (batch, in_features)

y1 = linear(x1)

print("\nx1.shape : ", x1.shape)
print("\ny1.shape : ", y1.shape)

print("\nx1 : ", x1)
print("\ny1 : ", y1)
```

![](https://pic3.zhimg.com/v2-c8b69053e809a7221f503363867154c4_1440w.jpg)

- 线性层，
	- 输入维度是 5，输出维度是 3
	- 传入 5 个样本，每个样本的维度是 5
- 经过线性层后
	- 依然是 5 个样本，每个样本的维度是 3

#  二. 更标准的写法：用 nn.module 进行定义

（现实场景中还可以加入其他层）
（ 逻辑上面的代码完全一致，仅修改写法 ）

```python
import torch
import torch.nn as nn


# 定义模型类
class LinearModel(nn.Module):
    def __init__(self, in_features, out_features):
        super(LinearModel, self).__init__()

        # 将线性层作为模块的一个子层
        self.linear = nn.Linear(in_features, out_features)

        # 还可以加入更多其他层

    def forward(self, x):
        # 前向传播：直接调用子层
        return self.linear(x)


# 创建模型实例：输入维度 5，输出维度 3
model = LinearModel(in_features=5, out_features=3)

# 创建随机输入：5 个样本，每个样本 5 个特征
x1 = torch.randn(5, 5)
y1 = model(x1)

print("x1.shape :", x1.shape)
print("\ny1.shape :", y1.shape)

print("\nx1 :\n", x1)
print("\ny1 :\n", y1)
```

![](https://pic2.zhimg.com/v2-b259ac34b925866b29e14c7eed931ff9_1440w.jpg)

# 三. 现实场景的常用形式：

```python
model = nn.Sequential(
    nn.Linear(784, 256),   # 加入线性层
    nn.ReLU(),
    nn.Linear(256, 10)    # 加入线性层
)
```