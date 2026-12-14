Tensor：==**张量**==
> PyTorch里的张量，简单理解：多维数组，可以看成升级版的numpy数组。

# 一. 维度理解（从简单到复杂）
1. **0维张量**（标量 scalar）：一个数字
	5 → 只有一个数值，没有维度
2. **1维张量**（向量 vector）：一行/一列，一维数组
	[1,2,3,4]，形状：[4]
3. **2维张量**（矩阵 matrix）：二维表格，行×列
	`[[1,2],[3,4]]`
	形状：[2,2]
4. **3维张量**：比如一张彩色图片：[通道,高,宽] → [3, H, W]
>	 3个通道(R/G/B)，每个通道是一个二维矩阵。
5. **4维张量**（深度学习最常用）：一批图片，[batch_size, C, H, W]
>	 batch：一次性喂给神经网络多张图片。

# 二. 和 numpy数组对比
- **numpy数组**：普通计算，CPU运行
- **Tensor张量**：PyTorch专用，可以**放到GPU加速运算**，支持自动求导（训练神经网络的核心）

> 转换
```python
import torch
import numpy as np

arr = np.array([1,2,3])
t = torch.from_numpy(arr)  # numpy → tensor
arr2 = t.numpy()           # tensor → numpy
```

# 三. 结合你刚才的代码
```python
from torchvision import transforms
img = Image.open("xxx.png")
img_tensor = transforms.ToTensor()(img)
```

- PIL图片：(H, W, C) 高、宽、通道（HWC）
- ToTensor()：把图片变成**3维张量**，格式变为 (C, H, W)（CHW），像素从0‑255转为0.0~1.0浮点数。
>	TensorBoard图片发黑，就是因为这个浮点张量渲染问题。

# 四. 张量两个关键属性
## 4.1 shape（形状）：看每个维度多大
```python
print(img_tensor.shape)
# 输出 torch.Size([3, 689, 402])
# 代表：3通道，高689，宽402
```

## 4.2 dtype（数据类型）
- torch.float32：浮点（ToTensor出来默认就是这个）
- torch.uint8：0‑255整数，图片原始格式，TensorBoard显示图片更稳定。

# 五. 通俗比喻
- 标量：一个数字
- 向量：一行数字
- 矩阵：表格
- 张量：任意维度的数组，支持GPU、自动求导。

# 六. 总结
## 6.1 概述
- 张量是多维数组，是PyTorch的数据基本单元，可以在GPU运算，支持自动求导，用来存储图片、模型参数等数据。

## 6.2 区别
- 张量≠数组，numpy数组不能直接放进神经网络；必须转成tensor。
- 张量可以做加减乘除、矩阵运算，神经网络所有计算都是对张量操作。
