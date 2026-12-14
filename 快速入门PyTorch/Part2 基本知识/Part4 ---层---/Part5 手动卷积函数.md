手工卷积操作用得较少，一般用的还是卷积层

# 一. 手工卷积操作 ：

提供 "输入" + "卷积核"
给你返回 "卷积的结果输出"

**一维：** torch.nn.functional.conv1d

常用于文本、音频、时序信号等

输入张量形状为 (N, C_in, L)

（ batch_size ，通道数，长 ）

**二维：** torch.nn.functional.conv2d

常用于图像

输入张量形状为 (N, C_in, H, W)

（ batch_size ，通道数，高，宽 ）

**三维：** torch.nn.functional.conv3d

常用于视频

输入张量形状为 (N, C_in, D, H, W)

（ batch_size ，通道数，深度，高，宽 ）


# 二. 参数：（和卷积层类似）

**input:** 输入张量

**weight:** 卷积核张量（ 这里需要手工输入 "卷积核" ）

**bias:** (可选) 偏置张量。

**stride:** 卷积步长。

**padding:** 填充大小。

**dilation:** 空洞卷积的核间距。

**groups:** 分组卷积

```python
import torch
import torch.nn.functional as F
import matplotlib.pyplot as plt
import numpy as np

# 1. 模拟的单通道 4x4 图像
# conv2d 需要输入形状为 （batch_size, channels, height, width） 
# 所以需要 reshape 
input_img = torch.tensor([
    [1, 1, 1, 0],
    [0, 1, 1, 1],
    [0, 0, 1, 1],
    [0, 0, 1, 0,]
], dtype=torch.float32).reshape(1, 1, 4, 4)  
print("输入矩阵:\n" ,input_img)
print(f"输入矩阵形状: {input_img.shape}") 

# 2. 定义一个 3x3 的卷积核（随便定义的）
# 卷积核的形状: (Output_Channels=1, Input_Channels=1, kernel_H=3, kernel_W=3)
# 因此也需要 reshape
kernel = torch.tensor([
    [1, 0, 1],
    [0, 1, 0],
    [1, 0, 1]
], dtype=torch.float32).reshape(1, 1, 3, 3)
print("="*40)
print("卷积核:\n" ,kernel)
print(f"卷积核形状: {kernel.shape}") # torch.Size([1, 1, 3, 3])

# 3. 执行卷积操作
# padding=0 (默认), stride=1 (默认)
output = F.conv2d(input_img, kernel)
print("="*40)
print("输出矩阵:\n" ,output)
print(f"输出矩阵形状: {output.shape}") # torch.Size([1, 1, 4, 4])
```

![](https://pic1.zhimg.com/v2-034931847854ff018da6f9ea1c7ffc42_1440w.jpg)

输出矩阵和图片一致

![](https://pic3.zhimg.com/v2-1d2303ad87d9c925ef465d316b048350_1440w.jpg)