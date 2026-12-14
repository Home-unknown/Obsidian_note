**model.train() vs model.eval()**

.train() 和 .eval() 是 PyTorch 中用于切换 "模型运行模式"
它们和 "是否训练" 没有直接关联

它们不影响梯度计算 backward() 的执行,  影响模型中某些层的"行为方式"
（主要是 Dropout、BatchNorm 两个层）

**原理：**
本质上 .train() 和 .eval() 只是设置
模型内部的 " training 标志"（一个布尔属性）,   不改变任何参数值

当你调用 model.train() 时
PyTorch 会递归地遍历模型的所有子模块
将每个模块的 training 属性设置为 True
调用 model.eval() 则设置为 False

理解它们的原理和用法, 才能避免训练与推理阶段结果不一致的问题

**受影响的层其实只有 2 个：**
（ 其他层，如 Linear, Conv2d, ReLU, Softmax 等层, 在两种模式下行为完全相同 ）

作者：程序源  
链接：https://zhuanlan.zhihu.com/p/2022984026122625680  
来源：知乎  
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。  
  

# 一. Dropout（随机失活）
**训练模式：**
	以概率 p 随机将部分神经元输出置为 0
	同时将保留的神经元输出乘以 1/(1-p)
	防止激活值期望变化
	这引入随机性，防止过拟合

**评估模式：**
	Dropout 层不进行任何失活
	所有神经元全部参与计算，相当于恒等映射

**效果差别：**
	同一输入在训练模式前后两次输出不同
	在评估模式下输出确定

**为什么需要不同的行为：**
	训练时引入随机性防止过拟合		
	评估时需要确定性输出来获得稳定、可复现的结果

# 二. BatchNorm（批归一化）
**训练模式：**
使用 "当前的 batch 的均值与方差 " 对输入进行归一化
同时更新全局运行均值和方差（通过动量参数）

**评估模式：**
使用训练过程中"累积的全局均值和方差"进行归一化
不再依赖当前 batch 的统计量

**效果差别：**
如果评估时不小心留在训练模式，且 batch size 很小
BatchNorm 会使用不稳定的小 batch 统计量，导致评估结果剧烈波动且不准确。

**为什么需要不同的行为：**
推理时可能 batch size=1 或数据分布会有变化
用 batch 统计量会导致不稳定
用训练期间学到的 "全局统计量" 更可靠

**总结：**
模型训练时，开启“训练模式”，执行 model.train()
其他情况，如验证机、测试集、推理
都用“评估模式”，执行 model.eval()
（ 配合 with torch.no_grad(): 使用，禁用梯度，节省内存 ）

# 三. 代码示例
（ 这个代码只是一部分，无法直接运行，仅用于辅助理解 ）

```python
# 训练循环
for epoch in range(10):
    # 训练阶段, 切换训练模式 model.train()
    model.train()
    for batch_x, batch_y in train_loader:
        optimizer.zero_grad()
        out = model(batch_x)
        loss = criterion(out, batch_y)
        loss.backward()
        optimizer.step()
    
    # 验证阶段, 切换评估模式 model.eval()
    model.eval()
    correct = 0
    total = 0

    # 配合 torch.no_grad() 使用，禁用梯度，节省内存 
    with torch.no_grad():
        for batch_x, batch_y in val_loader:
            out = model(batch_x)
            pred = torch.argmax(out, dim=1)
            correct += (pred == batch_y).sum().item()
            total += batch_y.size(0)
    print(f"Epoch {epoch+1}, Val Acc: {correct/total:.4f}")
```
  
