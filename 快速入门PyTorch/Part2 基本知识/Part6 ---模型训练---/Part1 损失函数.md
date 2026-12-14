我们的损失函数 loss 都是自己定义的

eg）
```python
loss = (pred - true) ** 2
```

但其实深度学习常用的“损失函数”，都已经封装好了
可以直接调用，不用自己实现

**常用损失函数：**

==回归问题==
# 一. 均方误差 MSE： nn.MSELoss
计算预测值和真实值的“差的平方”的“平均值”

标准“回归”问题最常用的

## L1Loss（L1 损失，平均绝对误差 MAE）

> [!NOTE] 公式
> $\text{MSELoss} = \frac{1}{n}\sum_{i=1}^{n} \left( y_i - \hat{y}_i \right)^2$
>
>参数说明:
>n：样本总数（所有元素个数，而非 batch 大小）
>$y_i$：第 i 个样本的真实值（目标值）
>$\hat{y}_i$：第 i 个样本的预测值

```python
import torch
import torch.nn as nn

# 多个样本的预测值和真实值
pred = torch.tensor([2.5, 0.0, 2.0, 8.0])
target = torch.tensor([3.0, -0.5, 2.0, 7.0])

criterion = nn.MSELoss()
loss = criterion(pred, target)
print(f"批量样本的 MSE 误差: {loss.item()}")  

# 计算过程：
# ( (2.5-3)^2 + (0-(-0.5))^2 + (2-2)^2 + (8-7)^2 ) / 4 
# = (0.25 + 0.25 + 0 + 1) / 4 
# = 1.5 / 4 = 0.375
```

# 二. 平均绝对误差 L1：nn.L1Loss
计算预测值和真实值“差的绝对值”的“平均值”

> [!NOTE] 公式
> $\text{L1Loss} = \frac{1}{n}\sum_{i=1}^{n} \left| y_i - \hat{y}_i \right|$
> 
>参数说明:
>n：样本总数（所有元素个数，而非 batch 大小）
>$y_i$：第 i 个样本的真实值（目标值）
>$\hat{y}_i$：第 i 个样本的预测值

```python
import torch
import torch.nn as nn

# 随便写一组 "预测值" 和 "真实值"  ( 必须是 "浮点型" )
pred = torch.tensor([2.5, 0.0, 2.0, 8.0])
target = torch.tensor([3.0, -0.5, 2.0, 7.0])

# L1Loss（默认 reduction='mean'）
criterion = nn.L1Loss()
loss = criterion(pred, target)
print(f"L1Loss (mean): {loss.item()}")  

# (|2.5-3| + |0-(-0.5)| + |2-2| + |8-7|) / 4 
# = (0.5+0.5+0+1)/4 
# = 0.5
```

nn.L1Loss 还支持 reduction 参数
reduction = 'sum'
则不求 "平均" 了，改成 "求和"

$\sum_{i=1}^{n} \left| y_i - \hat{y}_i \right|$

```python
import torch
import torch.nn as nn

# 随便写一组 "预测值" 和 "真实值"  ( 必须是 "浮点型" )
pred = torch.tensor([2.5, 0.0, 2.0, 8.0])
target = torch.tensor([3.0, -0.5, 2.0, 7.0])

# L1Loss（ reduction='sum' 求和 ）
criterion = nn.L1Loss(reduction='sum')
loss = criterion(pred, target)
print(f"L1Loss (sum): {loss.item()}")  

# (|2.5-3| + |0-(-0.5)| + |2-2| + |8-7|) 
# = (0.5+0.5+0+1)
# = 2
```

# 三. L1 损失：nn.SmoothL1Loss
结合了 L1 和 MSE 的优点
在误差小时表现为平滑的MSE，在误差大时表现为L1

==分类问题==
## 1）交叉熵损失函数：nn.CrossEntropyLoss
多分类任务首选！

> [!NOTE] 公式
> $\text{Loss}=-\log\left( \frac{e^{z_y}}{\sum_{j=1}^{C} e^{z_j}} \right)$
>
>**参数说明:**
>C：类别总数
>z：模型原始输出 (logits)，形状为`(batch_size, C)`
>$z_y$：真实类别 y 对应的 logit 值
>括号内部是 softmax，把 logits 转为概率分布
> 
>**等价化简形式**
>$\text{Loss}= -z_y + \log\left( \sum_{j=1}^{C} e^{z_j} \right)$
>> PyTorch 中`nn.CrossEntropyLoss`，内部**先做 softmax 再计算负对数似然**，输入直接传 logits，不要自己提前 softmax。 一批样本时对所有样本 loss 求平均。

```python
import torch
import torch.nn as nn

# ========== 1. 定义模型输出（logits）和真实标签 ==========
# 假设有 3 个类别（0, 1, 2），batch_size = 2
logits = torch.tensor([[2.0, 1.0, 0.5],   # 样本 1 的输出
                       [0.5, 2.0, 1.0]])  # 样本 2 的输出
labels = torch.tensor([0, 1])  # 真实类别：样本1是类别0，样本2是类别1

# ========== 2. 使用 nn.CrossEntropyLoss ==========
criterion = nn.CrossEntropyLoss()
loss = criterion(logits, labels)

print(f"CrossEntropyLoss 计算结果: {loss.item():.4f}")


# ========== 3. 手动计算验证（样本1） ==========
# 样本1：logits = [2.0, 1.0, 0.5]，真实类别 = 0
# Step 1: 计算 softmax
exp_logits = torch.exp(torch.tensor([2.0, 1.0, 0.5]))
softmax_probs = exp_logits / exp_logits.sum()
print(f"\n样本1 softmax 概率: {softmax_probs}")
print(f"样本1 真实类别 (类别0) 的概率: {softmax_probs[0]:.4f}")

# Step 2: 计算负对数损失
loss_sample1 = -torch.log(softmax_probs[0])
print(f"样本1 的损失: {loss_sample1:.4f}")

# 样本2 手动计算（真实类别=1，logits=[0.5,2.0,1.0]）
exp_logits2 = torch.exp(torch.tensor([0.5, 2.0, 1.0]))
softmax_probs2 = exp_logits2 / exp_logits2.sum()
loss_sample2 = -torch.log(softmax_probs2[1])
print(f"样本2 的损失: {loss_sample2:.4f}")

# 最终平均损失
manual_loss = (loss_sample1 + loss_sample2) / 2
print(f"\n手动计算的平均损失: {manual_loss:.4f}")
print(f"PyTorch 计算结果: {loss.item():.4f}")
```


## 2）二元交叉熵损失：nn.BCELoss
二分类的基础损失，基本被 nn.BCEWithLogitsLoss 替代

## 3）二元交叉熵损失 (结合 Sigmoid)： nn.BCEWithLogitsLoss
二分类任务首选，在处理数值稳定性上做了优化

## 4）负对数似然损失：nn.NLLLoss

```python
import torch.nn as nn

# 定义模型，最后一层加 LogSoftmax
model = nn.Sequential(
    nn.Linear(784, 128),
    nn.ReLU(),
    nn.Linear(128, 10),
    nn.LogSoftmax(dim=1)   # 输出 Log 概率
)

# 损失函数
criterion = nn.NLLLoss()

# 训练时
for images, labels in dataloader:
    outputs = model(images)   # 形状: (batch, 10)
    loss = criterion(outputs, labels)  # 用损失函数，计算 loss
```