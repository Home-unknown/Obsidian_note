1. **requires_grad=True**：告诉 PyTorch 这个张量需要求导
2. **\*.backward()**：从某个值（通常是 loss）开始反向计算所有梯度
3. **\*.grad** ：存放计算好的梯度

# 一. 真实应用场景

## 1.1 梯度清零： \*.zero_grad()
> 默认情况下，.backward() 会累加梯度到 .grad 属性中
> 这在需要梯度累积（大 batch 训练）时有用
> 但通常需要在每次迭代前清零

## 1.2 tensor 取值： \*.item( )
>直接打印张量会显示 tensor(1.2345)
>而 .item() 只输出 1.2345
> 输出时更好看间接，而且可以用“格式化输出”
> \*.item() 只能用于**标量张量**
>loss、w、b 都是张量，但它们只有一个标量值
>所以可以用 .item() 取出这个值

## 1.3 临时禁用梯度：with torch.no_grad( )
>这是一个上下文管理器，用来临时“禁用梯度追踪”
>在它的作用域内，所有计算都不会被记录到计算图中
>也就无法调用 .backward() 求导

# 二. 两个主要用途：
>（深度学习的资源很紧张，要尽最大可能优化资源分配）

## 2.1 推理/验证阶段：不需要梯度，节省内存和计算
```python
import torch

model = torch.nn.Linear(10, 2)  # 一个简单的线性层

# 假设有输入数据
x = torch.randn(5, 10)

# 正常前向传播（会构建计算图，占用内存）
out = model(x)
print(out.requires_grad)   # True（因为模型参数需要梯度，输出默认也会追踪）

# 使用 no_grad 进行推理
with torch.no_grad():
    out_no_grad = model(x)
    print(out_no_grad.requires_grad)   # False
```

## 2.2 手动更新参数：
- 在优化器内部更新参数时
- 并不需要对这个更新过程求导
- 避免把更新操作也记入计算图
- 导致计算图无限膨胀
```python
import torch
w = torch.tensor(1.0, requires_grad=True)
b = torch.tensor(0.0, requires_grad=True)
lr = 0.01

# 假设已经计算了 loss 并调用了 loss.backward()
# w.grad 和 b.grad 已经有了梯度值

# 更新参数（千万不能追踪梯度）
with torch.no_grad():
    w -= lr * w.grad
    b -= lr * b.grad
```

## 2.3 完整地进行“拟合线性回归”训练：
- 假设进行 200 次更新，即 epochs = 200
- 假设只有 4 个样本，每个样本只有 1 个特征

#### **具体实现思路**：
1. 随机初始化 $x、y、w、b$
2. 定义训练参数，学习率 lr=0.01，训练轮次 epochs=200（这里随便设，只是学习，现实场景中需要“调参”）
3. 计算 $y_pred = wx + b$
4. 计算误差 $loss = （y_pred - y)^2$
5. 求导 loss.backward( ) （求“梯度”）
6. 根据梯度，更新参数 $w、b$
7. 梯度清零
8. 完成 1 轮，进行下一轮
```python
import torch

# 数据：一维向量（4个样本，每个样本 1 个特征）
X = torch.tensor([1.0, 2.0, 3.0, 4.0])   # shape (4,)
y = torch.tensor([2.0, 4.0, 6.0, 8.0])   # shape (4,)

# 参数：标量（而不是 1x1 矩阵）
w = torch.tensor(1.0, requires_grad=True)   # 标量
b = torch.tensor(0.0, requires_grad=True)   # 标量

lr = 0.01
epochs = 200

for epoch in range(epochs):

    # 前向传播：逐元素乘再加偏置（广播）
    y_pred = w * X + b       
    
    # 共有 4 个样本，会算的 4 个误差，最终误差为它们的 “平均值”
    # 用 “ .mean() 求平均值” 进行更新
    loss = ((y_pred - y) ** 2).mean()
    
    loss.backward()
    
    # 根据 d_loss 更新权重
    with torch.no_grad():
        w -= lr * w.grad   # 根据 d_loss/dw 更新 w
        b -= lr * b.grad   # 根据 d_loss/db 更新 b
    
    # 梯度清零
    w.grad.zero_()
    b.grad.zero_()
    
    # 每隔 20 轮打印一次中间状态
    # .item() 取值 （ 张量-> 普通数值）
    if (epoch+1) % 20 == 0:
        print(f"Epoch {epoch+1}, loss={loss.item():.4f}, w={w.item():.4f}, b={b.item():.4f}")
```

## 2.4 更复杂一点：
- 多个样本，每个样本多个特征
- 假设有 3 个特征，有 100 个样本
- 迭代 500 轮，即 epochs = 500

#### **具体操作思路：**
1. 先人工生成一批“真实”参数、样本，即 x、y_true、w_true、b_true
2. 随机初始化各种参数，即 w、b、学习率 ls、轮次 epochs
3. for 循环，计算每轮的误差、梯度
4. 反向更新每个参数，进入下一轮循环

#### **矩阵运算关系：**
> 输入样本 100 个，每个样本特征为 3，所以 x 为 (100, 3)
> 权重 w 应该和特征个数对应，所以 w 为（3，1）
> 结果 y 为 y=wx + b ，b 是常数，不影响矩阵维度
> 所以 y 为（100，1）

![](https://pic3.zhimg.com/v2-335e92f796eff3b78dbb3ca1a25ef5ac_1440w.jpg)

```python
import torch

# ========== 1. 人工生成“真实”数据 ==========
# 生成 “真实” 的 x、y、w、b
# 并根据真实的参数，生成一批 “真实” 的样本，用于训练
# 最终比较 “拟合结果 vs 真实结果”

torch.manual_seed(42)  # 固定随机种子，结果可复现

n_samples = 100        # 样本数量
n_features = 3         # 每个样本的特征数

# 真实的权重和偏置（用于生成数据，实际训练中未知）
true_w = torch.tensor([[2.0], [-3.5], [1.2]])   # shape (3, 1)
true_b = torch.tensor([[0.5]])                  # shape (1, 1)

# 随机生成特征矩阵 X (n_samples, n_features)
X = torch.randn(n_samples, n_features)
print("X.shape=", X.shape)

# 生成标签 y = X @ true_w + true_b + 噪声（模拟真实数据）
noise = 0.1 * torch.randn(n_samples, 1)
y = X @ true_w + true_b + noise
print("y.shape=", y.shape)

# ========== 2. 初始化模型参数 ==========
w = torch.randn(n_features, 1, requires_grad=True)  # 随机初始化权重 (3,1)
b = torch.randn(1, 1, requires_grad=True)           # 随机初始化偏置 (1,1)
print("w.shape=", w.shape)
print("\n")

# ========== 3. 超参数 ==========
lr = 0.01
epochs = 500

# ========== 4. 训练循环 ==========
for epoch in range(epochs):
    # 前向传播
    y_pred = X @ w + b          # 形状 (100, 1)
    
    # 均方误差损失
    loss = ((y_pred - y) ** 2).mean()
    
    # 反向传播
    loss.backward()
    
    # 更新参数（禁用梯度追踪）
    with torch.no_grad():
        w -= lr * w.grad
        b -= lr * b.grad
    
    # 清零梯度
    w.grad.zero_()
    b.grad.zero_()
    
    # 每 100 轮打印一次损失
    if (epoch+1) % 100 == 0:
        print(f"Epoch {epoch+1:3d}, loss = {loss.item():.6f}")

# ========== 5. 输出最终参数 ==========
print("\n训练后的参数：")
print(f"w = {w.view(-1).tolist()}")   # 展平为列表方便查看
print(f"b = {b.item():.4f}")
print("\n真实参数（用于对比）：")
print(f"true_w = {true_w.view(-1).tolist()}")
print(f"true_b = {true_b.item():.4f}")
```

可以看到，epochs 到达 400 时，就基本不下降了，基本可以认为“拟合完成”了

#### **对比“拟合结果 vs 真实结果”**
1. **拟合结果：**
w = \[1.9996153116226196, -3.478121519088745, 1.2001742124557495]
b = 0.5183

2. **真实参数（用于对比）：**
true_w = \[2.0, -3.5, 1.2000000476837158]
true_b = 0.5000

可以看到效果非常好！
已经把真实的参数给拟合出来了！

# 三. 实用的内建函数
## 3.1 dir( ) 函数
> dir( ) 返回一个“字符串列表”
> 包含对象的所有“属性名”和“方法名”
> 可以清晰地知道“这个对象能做什么？”
> 或“它有哪些可用的函数/变量？”
```python
import torch
print(dir(torch))
```

> 输出很长，这里只是部分展示
> 通过这个列表，可以快速了解 torch 的模块
> 有 nn、optim、tensor 函数等

```python
import torch

# 创建一个张量实例
x = torch.randn(3, 3)

# 查看张量对象的所有属性和方法
print(dir(x))
```
> 能看张量的方法
> 比如 view（改变形状）、transpose（转置）等

## 3.2 help( ) 函数
> help() 会获取详细的帮助文档
> 显示函数/方法的参数信息、使用说明等
> 当你已经知道某个函数或类的名字
> 但忘记了参数顺序或具体作用时
> 可以使用 help( )
```python
import torch
help(torch.cat)
```

- 查看 torch.cat 函数的帮助文档
```python
import torch
help(torch.cuda.is_available)
```

## 3.3 总结：先 dir( ) 再 help( )
> 当你对一个模块不太了解时
> 先用 dir( ) 列出名称
> 然后看到感兴趣的函数
> 再用 help( ) 去深入了解细节

```python
import torch.optim
print(dir(torch.optim))          # 查看 optim 下有哪些优化器
help(torch.optim.Adam)           # 详细了解 Adam 优化器的参数和使用
```