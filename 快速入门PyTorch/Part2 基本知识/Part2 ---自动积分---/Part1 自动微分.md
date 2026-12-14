# 一. 自动微分的原理

基于“计算图”和“链式法则”，会根据计算式子，动态构建一张“有向无环图”，用于理解多个运算符号之间的“运算顺序”

eg）z = (a + b) * c ，有效无环图为：
```
a --\
	 + -- y --\
b --/          * -- z
c ------------/
```
然后通过“链式法则”，逐层进行求导，（ 没看懂，下面用示例讲解 ）

# 二. 什么是自动微分
- **微分**：就是“求导”嘛，（不严谨的情况下，微分 ≈ 求导），
- **自动**：意味着你不需要写任何导数公式，写出运算式子，就能自动帮你计算导数

## 2.1 从最简单的例子入手：
eg）$y = x^2$，我们知道求导 $dy/dx=2xdy/dx = 2x$
当代入具体的 x = 2.0
就能计算出具体的 $dy/dx|_{x=2}=2×2=4dy/dx|_{x=2} = 2 \times 2 = 4$

```python
import torch

# 1. 定义一个变量 x=2
# 通过 requires_grad=True 告诉 PyTorch：需要跟踪它的梯度
x = torch.tensor(2.0, requires_grad=True)

# 2. 定义 y = x²
y = x ** 2

# 3. 让 PyTorch 自动计算梯度（导数）
y.backward()

# 4. 查看 x 的梯度，即 dy/dx 在 x=2 时的值
print(x.grad)   # 输出: tensor(4.)
```
- 导数结果 = 4，正确。
- 可以看到这段代码中，我们只是列出了 y 的表达式，
- 再加一句“ y.backward() ”，就自动算出来“导数”，
- 无需我们做任何手工运算，
- 这就是“自动微分”的本质！

## 2.2 稍微复杂一点：

- 具有两个变量的式子 $z=x2+y2z=x^2+y^2$
- 求导: $dz=2xdx+2ydydz = 2x dx + 2y dy$
- 代入具体的值 x=2 ，y = 3 ，可以求出具体的值
- $dz/dx|x=2=2x|x=2=2×2=4dz/dx|_{x=2} = 2x|_{x=2} = 2\times 2 = 4$
- $dz/dy|y=3=2y|y=3=2×3=6dz/dy|_{y=3} = 2y|_{y=3} = 2\times 3 = 6$

```python
import torch
x = torch.tensor(2.0, requires_grad=True)
y = torch.tensor(3.0, requires_grad=True)

z = x**2 + y**2

z.backward()   # 计算 dz/dx 和 dz/dy

print(x.grad)  # 2*x = 4.0
print(y.grad)  # 2*y = 6.0
```

## 2.4 用一个最简单的深度学习例子：
- 做最简单的“线性回归”的“一次梯度计算”
- 线性回归，即拟合一个 “ y = w * x ”（“+b”都省略了 ）
- 损失函数是“ $loss=(y|pred−y|true)2=(wx−y|true)2loss = ( y|_{pred} - y|_{true} )^2 = ( wx - y|_{true} )^2$ ”
- (   $(预测 - 真实)^2$   )
- 对 loss 求导： $dloss/dw=2×(wx−y|true)×xdloss/dw = 2\times( wx - y|_{true} ) \times x$

## 2.5 拟合的过程：
1. 随机初始化：$w=1，x=1，ytrue=2w=1，x=1，y_{true}=2$
2. 计算 $y|pred=w∗x=1∗1=1y|_{pred} = w \ast x = 1 \ast 1 = 1$
3. 然后计算 $loss=(y|pred−y|true)2=(1−2)2loss = ( y|_{pred} - y|_{true} )^2 = ( 1 - 2 )^2$
4. 然后对 loss 求导，即为“梯度”
	$dloss/dw=2×(wx−y|true)×x=2×(1−2)×1=−2dloss/dw = 2\times( wx - y|_{true} ) \times x = 2\times(1-2)\times 1 = -2$
5. 通过“梯度”更新 $w$

```python
import torch
# 数据
x = torch.tensor(1.0)
true = torch.tensor(2.0)

# 参数 w，需要梯度
w = torch.tensor(1.0, requires_grad=True)

# 前向传播
pred = w * x
loss = (pred - true) ** 2

# 反向传播，自动计算 d(loss)/dw
loss.backward()

# 打印梯度
print(w.grad)
```

- 计算正确
- 这么就算完成“一次梯度下降”了
- 真实的机器学习、深度学习场景
- 只需要加上 for 循环，反复重复这个过程 n 轮即可