标准的流程中

每个 Epoch 训练完成后

需要用 "验证集" 计算损失 Loss

  

# 标准流程
每个 Epoch： 训练阶段:
```python
for batch in train_loader: 
	loss = train_step(batch) # 更新模型参数 验证阶段: 
	with torch.no_grad(): # 不计算梯度，不更新参数 
	for batch in val_loader: 
		al_loss = validate_step(batch) # 仅计算损失和指标
```
  

# 代码实例
（ 这段代码无法实际运行，去掉了很多东西，仅用作学习、辅助理解 ）

```python
# 模式切换 : 将模型设置为 "训练模式" 
# 启用 "Dropout 随机失活"
# 调整 "BatchNorm" 的模式，使用当前 batch 的统计量
model.train()

# 从 DataLoader 中取数据
for batch_x, batch_y in train_loader:

    # 训练缓解
    output = model(batch_x)             # 前向传播（推理）
    loss = criterion(output, batch_y)   # 计算损失
    loss.backward()                     # 反向传播
    optimizer.step()                    # 更新参数

# 模式切换 : 将模型设置为 "验证模式"
# 禁用 Dropout 随机失活
# 调整 "BatchNorm" 的模式，BatchNorm 使用训练阶段积累的全局统计量
model.eval()

# 禁用梯度计算
# （不会构建计算图、不会计算梯度 -> 节省内存、计算 ）
with torch.no_grad():

    # 从 DataLoader 中取数据    
    for batch_x, batch_y in val_loader:
        output = model(batch_x)             # 前向传播（推理）
        loss = criterion(output, batch_y)   # 计算损失
        
        # 验证集没有 "反向传播backward()" 和 "更新参数step()"
```