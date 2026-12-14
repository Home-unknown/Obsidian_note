调度器，是优化器（Optimizer）的“调节器”
其寄生于“优化器”之上
定期通过 scheduler.step() 方法修改优化器参数组中的 '**学习率 lr**' 值
从而实现对学习率的动态调控

# 一. 使用思想
训练初期，使用一个“较大的学习率”
能使模型快速接近最优解区域
随着训练深入，再通过调度器将“学习率逐渐降低”
让模型可以进行更精细的“微调”
防止在最优点附近过度震荡

# 二. 使用流程
**1）初始化：** 创建优化器（optimizer）之后，选择一个调度器并与之关联
**2）更新：** 每个训练 epoch 结束时，通过 scheduler.step() 更新学习率
**3）查验：** 通过 scheduler.get_last_lr() 查看当前学习率

```python
import torch
import torch.nn as nn
import torch.optim as optim
from torch.optim.lr_scheduler import StepLR

model = nn.Linear(10, 2)

optimizer = optim.SGD(model.parameters(), lr=0.1)

# 创建调度器并与优化器关联
scheduler = StepLR(optimizer, step_size=30, gamma=0.1)

for epoch in range(100):

    # 训练一个 epoch...
    # 模拟训练过程
    inputs = torch.randn(32, 10)
    labels = torch.randint(0, 2, (32,))
    optimizer.zero_grad()
    outputs = model(inputs)
    loss = nn.CrossEntropyLoss()(outputs, labels)
    loss.backward()

    optimizer.step()

    # 每个epoch结束后调用step方法
    scheduler.step()
    
    # 查验：打印当前学习率
    print(f'Epoch {epoch+1}: Learning Rate = {optimizer.param_groups[0]["lr"]}')
```

  
# 三. 常用“调度器”
**1）StepLR：**
每隔固定 step_size 个 epoch，学习率乘以 gamma 衰减

**2）MultiStepLR：**
在预先设定的 milestones 列表里的 epoch 点上
将学习率乘以 gamma 衰减

**3）ExponentialLR：**
每个 epoch，学习率乘以 gamma，实现指数级衰减。

**4）CosineAnnealingLR：**
学习率按照余弦曲线，从初始值下降到设定的最小值 eta_min

**5）LinearLR：**
学习率从初始值 start_factor “线性衰减”到 end_factor

**6）PolynomialLR：**
学习率按照“多项式曲线”
在 total_iters 步内从初始值衰减到终值

**7）ReduceLROnPlateau（动态调节）：**
依赖验证集指标
当监控的指标（如验证集损失）不再改善时
学习率乘以 factor 衰减。

**8）CyclicLR（周期性策略）：**
学习率在两个边界值（base_lr 和 max_lr）之间“周期性循环变化”

**9）CosineAnnealingWarmRestarts（周期性策略）：**
余弦退火的变体
学习率会在每个周期结束时“重启”到一个较高的值。

**10）SequentialLR（进阶编排）：**
一个容器，用于按顺序串联多个不同的调度器。

**11）ChainedScheduler（进阶编排）：**
将多个调度器链式组合，同时应用它们的更新规则。

**12）OneCycleLR（进阶编排）：**
实现“1周期”策略，学习率先线性增加到 max_lr，再余弦衰减到很小值

# 四. 选用思想
**1）经典情况：**
当训练步数固定，希望周期性降低学习率时
StepLR 或 MultiStepLR 是简便的选择（ 经典策略，适合实验基准 ）

**2）平滑下降：**
希望学习率平滑下降
则 PolynomialLR 或 LinearLR 是不错的备选方案

**3）动态调节：**
希望训练更自动化时
ReduceLROnPlateau 是首选
它会在损失（loss）不下降时自动执行“减速”操作

**4）组合使用：**
提供了 SequentialLR 与 ChainedScheduler 等工具
可以像搭积木一样自由组合多种调度策略