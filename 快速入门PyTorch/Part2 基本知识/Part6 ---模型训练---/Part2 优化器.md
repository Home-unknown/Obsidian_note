优化器（Optimizer）就像一个经验丰富的“领航员”
它根据损失函数计算出的“梯度”
指引模型参数更新的“方向和大小”
最终帮模型找到最优的参数组合

torch.optimizer模块包含了主流的各种优化算法
在“如何调整学习率”这一点上
算法之间的想法有所不同

# 一. 主要可以分为两类：
1）**固定学习率算法：**
典型代表是**随机梯度下降**(SGD)
它简单直接，使用一个固定的学习率去更新参数
对所有参数都一视同仁

2）**自适应学习率算法：**
以 Adam 为代表，它能根据参数自身的梯度情况
为每个参数“量身定制”动态的学习率
通常收敛速度更快，也更好上手


# 二. 常用优化器：（非全部）
### 1）**SGD**：最基础的“随机梯度下降”
实现简单，是理解其他优化器的基础
通常与动量（Momentum）配合使用

### 2）**ASGD**：平均随机梯度下降，是 SGD 的变体
通过对“多次迭代的梯度取平均”来稳定收敛过程
适用于需要更平稳收敛过程的场景

### 3）**Adagrad**：自适应梯度算法
为每个参数提供独立的学习率

### 4）**Adadelta**：自适应学习率调整
是 Adagrad 的改进版，解决其学习率单调下降过快的问题

### 5）**RMSprop**：通过“均方根”传递来调整学习率
对 RNN 这类非平稳目标效果不错

### 6）**Adam**：结合了 AdaGrad 和 RMSprop 的优点
是目前最流行和稳健的优化器之一，适用性极广

### 7）**Adamax**：Adam 的一种变体
使用无穷范数（infinity norm）替代了 Adam 中的 L2 范数
在某些任务上更稳定，可以看作是 Adam 的备选方案

### 8）**AdamW**：Adam的改进版，将权重衰减和梯度更新解耦
通常是 Adam 更好的替代品，能有效提升模型泛化能力
适用于大部分需要 Adam 的场景
尤其是 Transformer 类模型（如 BERT、GPT ）

### 9）**RAdam**：在 Adam 基础上引入了“整流项”
以解决其训练初期可能不稳定的问题

### 10）**NAdam**：Adam 与 Nesterov 加速梯度（NAG）思想的结合体
通常比标准 Adam 有更快的收敛速度
希望在 Adam 基础上进一步加速收敛的场景

### 11）**Adafactor**：
专为大模型设计的节省内存的优化器，不存储完整的二阶矩
训练非常大的模型（ 巨型 Transformer ）时
可以替代 AdamW 来节省显存

### 12）**LBFGS**：拟牛顿法的一种，属于二阶优化算法
它计算量很大，但收敛所需的迭代次数更少
适用于参数规模较小、对精度要求高的任务 (如逻辑回归、函数极小值优化)

### 13）**Rprop**：一种弹性反向传播算法，主要用于全批量学习
在小批量随机梯度下降（SGD）场景下很少使用
适用于传统的全批量学习任务

# 三. 如何选择
**1）AdamW 是最推荐的起点**
通常情况下，从一个较为“通用”的优化器开始是明智的
而 AdamW 是最推荐的起点

**2）稀疏数据可以考虑 Adagrad**
如果需要处理稀疏数据（如文本），Adagrad 是一个不错的选择

**3）动态网络可以考虑 RMSprop**
对于 RNN 这类动态网络，RMSprop 效果不错


# 四. 梯度清零
> [!NOTE] 优化器梯度清零
> **optimizer.zero_grad()**
> 梯度默认会累加（因为某些场景需要梯度求和）
> 所以每次反向传播前必须手动清零 optimizer.zero_grad()
> 否则新梯度会加到旧梯度上，导致参数更新错误

**标准用法：**

**1）创建：** optimizer = optim.XXX( model.parameters( ) ... )
然后进入循环迭代

**2）每轮先梯度清零：**  optimizer.zero_grad()

**3）损失函数自动求梯度：** loss.backward( )

**4）优化器更新参数：** optimizer.step()

```python
import torch
import torch.nn as nn
import torch.optim as optim


# 定义一个简单的模型
model = nn.Linear(10, 2)


# 模拟输入
inputs = torch.randn(32, 10)
labels = torch.randint(0, 2, (32,))


# 创建优化器（二选一，都行）
#  通过 model.parameters() 传入模型的所有参数
# optimizer = optim.SGD(model.parameters(), lr=0.01)
optimizer = optim.Adam(
   model.parameters(), 
   lr=0.001, 
   betas=(0.9, 0.999), 
   weight_decay=1e-5
)

# 指定损失函数
criterion = nn.CrossEntropyLoss()


# 训练循环
for epoch in range(100):

    # 前向传播，计算损失
    outputs = model(inputs)
    loss = criterion(outputs, labels)
    
    # 关键三步：清零梯度 -> 反向传播 -> 更新参数
    optimizer.zero_grad()   # 梯度清零，否则梯度会累加
    loss.backward()         # 自动求导求梯度
    optimizer.step()        # 根据梯度更新参数
```