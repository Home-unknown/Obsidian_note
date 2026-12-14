# 一. 常见的张量
1. **标量**：单个数字，可以看作 0 维张量
2. **向量**：一维数组， 1 维张量结果
3. **矩阵**：二维数组， 2 维张量
4. **三维及以上**：仍然叫做张量

> e.g. 彩色图片 ( 高 × 宽 × 通道 ) 就是一个三维张量

# 二. 几种创建方式
## 2.1 从列表创建 `torch.tensor([])`
`print(scalar.dim())`:   cah

```python
import torch

"""标量(scalar)：单个数字，可以视为 0 维张量"""
scalar = torch.tensor(3.14) 
print(scalar)   
print(scalar.shape)  

"""向量(vector) (一维)"""
vector = torch.tensor([1, 2, 3])
print(vector)   
print(vector.shape)   

""""矩阵(matrix) (二维)"""
matrix = torch.tensor([[1, 2], [3, 4]])
print(matrix)
print(matrix.shape)   

"""三维以上"""
three_d = torch.tensor([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])
print(three_d)
print(three_d.shape) 
```

## 2.2 内置函数创建
1. **全零**：torch.zeros(行数,   列数)
2. **全一**：torch.ones( 行数,   列数)
3. **随机初始化 (均匀分布\[0, 1))**:  torch.rand(行数,   列数)
4. **随机初始化 (标准正态分布)**:    torch.randn(行数,   列数)
5. **等差数列**:   torch.arrange(起点,   终点,    步长)     (不含"终点本身")

```python
import torch
"""全零矩阵"""
zeros = torch.zeros(2, 3)
print(zeros)

"""全一矩阵"""
ones = torch.ones(2, 3)
print(ones)

"""随机初始化 (均匀分布[0, 1))"""
rand = torch.rand(2, 3)
print(rand)
"""随机初始化 (标准正态分布)"""
randn = torch.randn(2, 3)
print(randn)

"""等差数列"""
arrange = torch.arange(0, 10, 2) #不含"终点本身"
print(arrange)
```