# 一. 索引 & 切片 (类似Numpy)

```python
import torch
x = torch.tensor([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
print(x)

print("----------------------")
print(x[0, 1])      # 第0行第1列 → 2

print("----------------------")
print(x[:, 1])      # 所有行的第1列 → tensor([2, 5, 8])

print("----------------------")
print(x[1:, :2])    # 第1行到最后，前两列
```

# 二. 形状变换
- **view()**：改变形状，要求总元素个数不变，且**内存连续** (多数情况满足)
- **reshape()**：更通用，会自动处理内存不连续的请看
```python
import torch
x = torch.arange(12)          # 1维，长度12
# tensor([0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11])
print(x)                      

print("----------------------")
x_3x4 = x.view(3, 4)          # 变成 3×4 的矩阵
print(x_3x4)

print("----------------------")
x_2x2x3 = x.reshape(2, 2, 3) # 变成 3 维张量
print(x_2x2x3)
```

> [!NOTE] 两者区别
> 1. **view()**: 
> 	- 只对"连续张量"有效，不复制数据，速度快 (**浅拷贝**)
> 	-  在深度学习的训练代码中，大多数代码是连续的 (尤其是 DataLoader 出来的 batch)，所以 view() 用的多
> 2. **reshape()**：
> 	- 通用版本，不要求"连续张量"，自动处理连续性问题，但可能复制数据 (**深拷贝**)
> 	- 但是在写通用函数时，reshape() 更健壮
> 3. **检查连续性的方法**：**`tensor.is_contiguous()`**

```python
import torch
"""
1. 连续张量：view 和 reshape 都有效，且都不复制数据
"""
x = torch.randn(3, 4)
print(x.is_contiguous())  # True

x_view = x.view(4, 3)
x_reshape = x.reshape(4, 3)
print(x_view.data_ptr() == x.data_ptr())   # True，共享内存，不复制数据
print(x_reshape.data_ptr() == x.data_ptr()) # True，共享内存，不复制数据

"""
2. 非连续张量：view 会报错，reshape 自动处理
"""
y = x.t()  # 转置，产生非连续张量
print(y.is_contiguous())  # False

y_reshape = y.reshape(3, 4)   # 正常工作
print(y_reshape.data_ptr() == y.data_ptr())  
# False，说明返回了副本，发生了“复制”
```

# 三. 逐元素算术运算（Element-wise）

这些运算对张量中的每个元素“独立”进行，要求两个张量形状相同（ 或可广播 ）

1. **加法：** torch.add(a, b) 或 a + b
2. **减法：** torch.sub(a, b) 或 a - b
3. **乘法：** torch.mul(a, b)  或 a * b
4. **除法：** torch.div(a, b) 或 a / b
5. **幂：** torch.pow(a, b) 或 a ** b
6. **平方根：** torch.sqrt(a)
7. **指数：** torch.exp(a)
8. **对数：** torch.log(a)

```python
import torch

a = torch.tensor([1, 2, 3])
b = torch.tensor([4, 5, 6])

# 逐元素运算
print(a + b)           # 逐元素相加 tensor([5, 7, 9])

print(a - b)           # 逐元素相减 tensor([-3, -3, -3])

print(a * b)           # 逐元素相乘 tensor([4, 10, 18])

print(a / b)           
# 逐元素相除 tensor([0.2500, 0.4000, 0.5000])

print(a ** 2)    
# 逐元素幂运算 tensor([1, 4, 9])

print(a ** b)  
# 逐元素幂运算 tensor([  1,  32, 729])

print(torch.sqrt(a))
# 逐元素幂开平方 tensor([1.0000, 1.4142, 1.7321])

print(torch.exp(a))
# 逐元素求指数 tensor([ 2.7183,  7.3891, 20.0855])

print(torch.log(a))
# 逐元素求对数 tensor([0.0000, 0.6931, 1.0986])
```

# 四. 矩阵运算

## 4.1 点积：torch.dot(v, w)

```python
import torch
# 向量点积 ( 逐位相乘再相积 )
v = torch.tensor([1, 2, 3])
w = torch.tensor([4, 5, 6])
print(torch.dot(v, w))
```

## 4.2 矩阵乘法：torch.mm(a, b) 或 a @ b
```python
import torch
A = torch.tensor([[1, 2], 
                  [3, 4]])

B = torch.tensor([[5, 6],
                  [7, 8]])

C = torch.mm(A, B)
print(C)
```

## 4.3 批量矩阵乘法：torch.bmm(a, b) 多个矩阵，分别独立相乘
```python
import torch
x = torch.arange(8) 
x_2x2x2 = x.reshape(2, 2, 2)
print(x_2x2x2)

y = torch.arange(8) 
y_2x2x2 = x.reshape(2, 2, 2)
print(y_2x2x2)

r = torch.bmm(x_2x2x2, y_2x2x2)
print(r)
```
- x，y 分别有 2 个二维矩阵，分别进行“矩阵相乘”运算，得到的运算结果也是“2 个二维矩阵”

## 4.4 矩阵转置： a.T 或 a.t( )
```python
import torch
A = torch.tensor([[1,2],[3,4]])
print(A)

print(A.T)
```

## 4.5 方阵求逆： torch.linalg.inv(a)
## 4.6 方阵求行列式： torch.det(a)
```python
import torch
# 求行列式、求逆要求元素必须是“浮点数”
k = torch.tensor([[1, 0], 
                  [0, 2]], dtype=torch.float32)

# 求行列式
print(torch.det(k))

# 求逆
print(torch.linalg.inv(k))
```

  

## 4.7 求特征值、特征向量： torch.linalg.eig(a) 特征值和特征向量
```python
import torch

# 创建一个实数方阵
A = torch.tensor([[1.0, 0.0], 
                  [0.0, 2.0]])

# 计算特征值和特征向量
eigenvalues, eigenvectors = torch.linalg.eig(A)

print("特征值:", eigenvalues)
# 输出: tensor([1.+2.j, 1.-2.j])

print("特征向量:\n", eigenvectors)
# 输出: tensor([[0.7071+0.0000j, 0.7071-0.0000j],
#         [0.0000-0.7071j, 0.0000+0.7071j]])
```

#  五. 比较运算

- 返回布尔类型张量（torch.bool），元素为 True / False

1. **大于：** > torch.gt(a, b)
2. **小于：** < torch.lt(a, b)
3. **等于：** == torch.eq(a, b)
4. **大于等于：** >= torch.ge(a, b)
5. **小于等于：** <= torch.le(a, b)
6. **不等于：** != torch.ne(a, b)

```python
import torch
a = torch.tensor([1, 2, 3])
b = torch.tensor([2, 2, 2])

print(a > b)   # tensor([False, False,  True])
print(a < b)   # tensor([ True, False, False])
print(a == b)  # tensor([False,  True, False])
print(a >= b)  # tensor([False,  True,  True])
print(a <= b)  # tensor([ True,  True, False])
print(a != b)  # tensor([ True, False,  True])
```

# 六. 聚合运算
- 将张量沿着某个维度（或全部）缩减成一个或少量数值

1. **求和：** torch.sum(a)
2. **平均值：** torch.mean(a)
3. **最大值：** torch.max(a)
4. **最小值：** torch.min(a)
5. **乘积：** torch.prod(a)
6. **标准差：** torch.std(a)
```python
import torch

# 创建一个 3 行 4 列的矩阵
matrix = torch.tensor([
    [1, 2, 3, 4],
    [5, 6, 7, 8],
    [9,10,11,12]
])
print("原始矩阵:\n", matrix)  

# dim=0：行方向
print("\ndim=0 求和结果（每列求和）:", torch.sum(matrix, dim=0))         # tensor([15, 18, 21, 24])
print("\ndim=0 求最大值结果（每列求大值）:\n", torch.max(matrix, dim=0)) 

#  torch.return_types.max(
# values=tensor([ 9, 10, 11, 12]),
# indices=tensor([2, 2, 2, 2]))

# dim=1：列方向
print("\ndim=1 求和结果（每行求和）:", torch.sum(matrix, dim=1))        #  tensor([10, 26, 42])
print("\ndim=0 求最大值结果（每行求大值）:\n", torch.max(matrix, dim=1))     
# torch.return_types.max(
# values=tensor([ 4,  8, 12]),
# indices=tensor([3, 3, 3]))
```

7. **任意维度规约：** 通过 dim 参数，指定维度

- **dim=0 ：**“行” 方向（ 变成 1 行，列数不变 ）
	结果会去掉“行”这个维度
	每一列内的所有行元素被规约成一个值
	最终得到一个“行向量”

- **dim=1 ：**“列”方向（ 行数不变，变成 1 列 ）
	结果会去掉“列”这个维度
	每一行内的所有列元素被规约成一个值
	最终得到一个“列向量”

```python
import torch
x = torch.tensor([[1.0, 2.0], [3.0, 4.0]])

print(torch.max(x, dim=0))   # 按列求最大值和对应索引 
# torch.return_types.max(
# values=tensor([3., 4.]),
# indices=tensor([1, 1]))

print("------------------------")

print(torch.sum(x, dim=1))   # tensor([3., 7.])
```

# 七. 广播机制 (Broadcasting)

- 当两个张量形状不同时, PyTorch 会尝试自动扩展其中一个, 使它们形状兼容
 （ 与 NumPy 相同 ）

## 7.1 为什么需要广播机制？

你有一个 3 x 3 矩阵 A

$A=\begin{bmatrix}
1 & 2 & 3 \\
4 & 5 & 6 \\
7 & 8 & 9
\end{bmatrix}$

如果你想把每个元素都 + 1

#### 一. 如果没有广播机制：
	则你需要另外定义一个 3 x 3 的矩阵进行运算，很麻烦

$\mathbf{1}_{3\times3}=
\begin{bmatrix}
1 & 1 & 1 \\
1 & 1 & 1 \\
1 & 1 & 1
\end{bmatrix}$

$A+\mathbf{1}_{3\times3}=
\begin{bmatrix}
1+1 & 2+1 & 3+1 \\
4+1 & 5+1 & 6+1 \\
7+1 & 8+1 & 9+1
\end{bmatrix}
=
\begin{bmatrix}
2 & 3 & 4 \\
5 & 6 & 7 \\
8 & 9 & 10
\end{bmatrix}$

#### 二. 如果有广播机制：
	则不需要定义新矩阵
	直接加常量 1 ，PyTorch 会理解你的意图

$A+1=\begin{bmatrix}
1+1 & 2+1 & 3+1 \\
4+1 & 5+1 & 6+1 \\
7+1 & 8+1 & 9+1
\end{bmatrix}
=
\begin{bmatrix}
2 & 3 & 4 \\
5 & 6 & 7 \\
8 & 9 & 10
\end{bmatrix}$

### 7.1.1 **矩阵 + 行向量**

A 的维度是（2，3）
b 的维度是（3），比 A 少一维
则 b 先变为 (1, 3)，第一维复制 2 次变为（2，3）
然后运算

```python
# 广播机制
import torch

# 矩阵 + 行向量
A = torch.tensor([[1,2,3],
                  [4,5,6]])   # shape (2, 3)

b = torch.tensor([10,20,30])  # shape (3)

C = A + b
print(C)
```

### 7.1.2 **矩阵 + 列向量**

A 的维度是（2，3）

c 的维度是（2，1），第二维度复制 2 次为（2，3）

然后运算

```python
import torch
# 矩阵 + 列向量
A = torch.tensor([[1,2,3],
                  [4,5,6]])   # (2, 3)
c = torch.tensor([[10],
                  [20]])      # (2, 1)

C = A + c
print(C)
```

### 7.1.3 **标量 + 任意张量**

A 的维度是（2，3）
标量 s 按 A 的维度复制，复制为 （2，3）维度
然后运算

```python
import torch
# 标量 + 任意张量
A = torch.tensor([[1,2,3],
                  [4,5,6]] )
s = torch.tensor(5)   # 标量，shape ()
B = A + s
print(B)
```

### 7.1.4 **更高维度的广播**

X 的维度是（2，2，3）
Y 的维度是（2，3），先拓展为（1，2，3）
第一维复制 2 次变为（2，2，3）
然后运算

```python
import torch
X = torch.tensor([[[1,2,3],
                  [4,5,6]],

                  [[7,8,9],
                  [10,11,12]]] )   # 3维

Y = torch.tensor([[1,2,3],
                  [4,5,6]] )   # 3维
Z = X + Y 
print(Z)
```

  


## 7.2 广播逻辑总结：

### 7.2.1 维度数对齐
若“维度数”不一致，则低维向高维看齐，新增的维度设为 1
eg）A.shape =（2，3），B.shape =（3）
则 B -> （1，3）->（2，3）

### 7.2.3 从右向左，逐个维度对应
若相同，则不管;
若不相同，则必须其中一个为 1
此时将 1 扩展为另一个维度的值；
eg）A.shape =（2，2，3），B.shape =（1，2，3）
则 B -> （2，2，3）

### 7.2.4 无法广播的情况
若有维度的值不相同，但都不为 1 ，否则无法广播
eg）A.shape =（2，3），B.shape =（3，3）
则无法广播

# 八. 原地运算（In-place）(浅拷贝)

- 原地运算会直接修改原张量，不分配新内存
	通常以 " _ "结尾（ 如 add_、mul_ ）
	谨慎使用，因为会破坏计算图（影响自动微分）

```python
import torch
x = torch.tensor([1, 2, 3])
x.add_(5)      # 等价于 x = x + 5，但直接修改 x
print(x)       # tensor([6, 7, 8])
```

# 九. 张量 <--> 标量 转换

## 9.1 \*.item()

- item() 从 "只包含单个元素的张量" 中（ 只能用于 "只包含一个元素" 的张量 ）
	提取 Python 数值（int 或 float），是连接 "张量" 和 "标量" 的桥梁

- 直接打印张量会显示 tensor(1.2345)，而 .item() 只输出 1.2345，
	输出时更好看，而且可以用“格式化输出”，
	（ "{}".format() 的形式 ）

```python
import torch

# 标量张量 (0维)
x = torch.tensor(3.14)
print("x.item() = ", x.item())        
print("type(x.item() = ", type(x.item())) 

# 一维张量，包含一个元素
y = torch.tensor([42])
print("\ny.item() = ", y.item())        
print("type(y.item() = ", type(y.item()))  

# 二维张量，包含一个元素
z = torch.tensor([[5.0]])
print("\nz.item() = ", z.item())       
```


不管什么维度，只要满足 "只有一个元素"，则 .item() 就能提取出来，
并且支持 int 和 float 两种数据类型

> [!NOTE] 常用场景：
> 1）日志输出 print、logger.info
> 2）记录指标 train_loss += loss.item() * batch_size
> 3）条件判断，用标量进行比较
> 4）保存结果，用于后续绘图和分析

  

## 9.2 \*.tolist()

item() 只能用于 "单元素" 张量，如果需要将 "多元素" 张量转为 Python 列表，应使用 .tolist()

```python
import torch
x = torch.tensor([1, 2, 3])
print("x : ",x)
print("x.tolist() : ",x.tolist())   
```


> [!NOTE] 为什么需要 "张量 <--> 标量"
>  张量不仅仅是一个数字，它还包含：
> 1. 梯度信息（.grad）
> 2. 计算图历史（.grad_fn）
> 3. 设备信息（CPU/GPU）
> 4. 数据类型（float32/int64 等）
> - 而 Python 的 int 或 float 只是一个单纯的值，没有任何附加信息
> - 对于模型训练，必须使用张量，才能支持梯度计算、GPU 自动微分等
> - 对于其他场景，用回普通的数值才是更好的，比如 if 条件判断、matplotlib 画图等场景，必须用回常量
> - 对于如打印日志 print、logger.info 等场景，张量、标量其实都可以，但是标量会更好看一点

# 十. 其他常用运算
## 10.1 绝对值：torch.abs(a)

```python
import torch

# 创建一个包含正负浮点数的张量
a = torch.tensor([-2.3, -1.8, 0.0, 1.5, 2.7, 3.2])
print("原始张量 a:", a)

# 1. 绝对值
abs_a = torch.abs(a)
print("\n取绝对值 torch.abs(a):", abs_a)   # 所有负数变正
```

## 10.2 取整：

- **向上取整** torch.floor(a),
- **向下取整** torch.ceil(a),
- **四舍五入** torch.round(a)

```python
import torch

# 创建一个包含正负浮点数的张量
a = torch.tensor([-2.3, -1.8, 0.0, 1.5, 2.7, 3.2])
print("原始张量 a:", a)

# 2. 取整
floor_a = torch.floor(a)   # 向下取整
ceil_a  = torch.ceil(a)    # 向上取整
round_a = torch.round(a)   # 四舍五入
print("\n取整函数:")
print("向下取整 floor(a):", floor_a)
print("向上取整 ceil(a): ", ceil_a)
print("四舍五入 round(a):", round_a)
```

## 10.3 裁剪： torch.clamp(a, min, max) 
- 将值限制在 [min, max] 内，也可以只限制“最大值 or 最小值”
```python
import torch

# 创建一个包含正负浮点数的张量
a = torch.tensor([-2.3, -1.8, 0.0, 1.5, 2.7, 3.2])
print("原始张量 a:", a)

# 3. 裁剪（限制范围）
# 将 a 中所有元素限制在 [-1.5, 2.0] 区间内
clamped = torch.clamp(a, min=-1.5, max=2.0)

print("\ntorch.clamp(a, min=-1.5, max=2.0):", clamped)

# 也可以只限制最小值或最大值
clamp_min = torch.clamp(a, min=1.0)
print("\ntorch.clamp(a, min=1.0):", clamp_min)   # 小于1.0的都变成1.0
```

## 10.4 三角函数：
- **sin 函数**：torch.sin(a)
- **cos 函数**：torch.cos(a)
```python
import torch

# 4. 三角函数（输入为弧度）
# 创建一个角度为 0, π/2, π 的弧度张量
angles = torch.tensor([0, 3.14159/2, 3.14159])   # 近似 0, π/2, π

print("\n4. 三角函数:")
print("\n角度(弧度):", angles)
print("\nsin:", torch.sin(angles))   # 期望近似 [0, 1, 0]
print("\ncos:", torch.cos(angles))   # 期望近似 [1, 0, -1]
```

  
  




