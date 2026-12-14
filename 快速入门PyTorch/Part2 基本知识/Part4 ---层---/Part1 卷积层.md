# 一. 卷积操作的简单理解：

- 卷积本质上一个 "特征提取" 的过程
- 卷积核本质上是一个“权重矩阵”
- 卷积核在数据上滑动，计算对应元素的"加权和"
- 生成输出特征图

eg）
输入图像是大小是 4 x 4
卷积核大小为 3 x 3

![](https://pic4.zhimg.com/v2-8ebe5b389dbb6a8c239a7eccf6f3f477_1440w.jpg)

代码实现上述卷积过程：
（ 不必在意代码细节， 仅用于辅助理解 ，下面会详细讲代码 ）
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

可以看到输出矩阵和图片一致

![](https://pic3.zhimg.com/v2-1d2303ad87d9c925ef465d316b048350_1440w.jpg)

  
上面用的是 torch.nn.functional.conv2d

是 "手工的卷积操作"

传入 "输入矩阵"、"卷积核"，输出 "卷积输出矩阵"

（ 在下面【补充】进行讲解 ）

  

但现实场景中

我们一般用的是 torch.nn.conv2d ，是 "卷积层"

这里的 "卷积核" 无需人工指定

根据数据分布 "初始化" 得到的

而是通过学习、训练获得

在卷积神经网络的训练中

本质工作就是训练 "卷积核的参数"

- **一维卷积 nn.Conv1d ：** 用于序列数据（文本、时间序列）

- **二维卷积 nn.Conv2d ：** 用于图像、特征图的空间特征提取

- **三维卷积 nn.Conv3d：** 用于视频、3D 医学图像
```
torch.nn.Conv2d(
	in_channels, 
	out_channels, 
	kernel_size, 
	stride=1, 
	padding=0,
	dilation=1, 
	groups=1, 
	bias=True, 
	padding_mode='zeros')
```

# 二. 参数

## 2.1 in_channels：输入通道数（RGB图像为3，灰度为1）

## 2.2 out_channels：输出通道数（ 卷积核个数 ）

每个卷积核会生成一个输出 （一个通道）

eg）卷积和个数为 10，则会生成 10 个输出，10 个通道

（以 CIFAR10数据集 为例)
```python
import torch.nn as nn
import torchvision
from torchvision import transforms

# 1. 加载一张图片并预处理
cifar = torchvision.datasets.CIFAR10(root='./data', train=True, download=True)
image, label = cifar[0]

transform = transforms.Compose([
    transforms.ToTensor(),
    transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))
])

input_tensor = transform(image).unsqueeze(0)  # (1, 3, 32, 32)

# 2. 定义卷积层（3通道 → 64通道）
conv = nn.Conv2d(3, 64, kernel_size=3, padding=1)

# 3. 执行卷积
output = conv(input_tensor)

print(f"输入形状: {input_tensor.shape}")   # (1, 3, 32, 32)
print(f"输出形状: {output.shape}")         # (1, 64, 32, 32)
print(f"输出通道数: {output.shape[1]}")    # 64
```

![](https://pic1.zhimg.com/v2-1af8e16562a909f0adc8f2a36210e574_1440w.jpg)

可以看到输入是 3 通道 （ RGB ），输出是 64 通道

## 3. kernel_size：卷积核大小，int 或 tuple
单个 int 则代表“正方形”

eg）3 等价于 (3×3)，长方形如 (5,3)

  
## 4. stride：控制卷积核 "每次滑动的步长"
它直接影响输出特征图的尺寸，以及模型捕捉信息的粒度

默认 stride = 1 ，每次走 1 格
eg）stride = 2 ，每次走 2 格

![](https://pic2.zhimg.com/v2-a781b63e780939376310f3d3ea37e99d_1440w.jpg)

eg）stride=(2, 1)，高和宽的步长可以不同，高度方向步长 2，宽度方向步长 1（ 在矩形特征图中有用 ）

## 5. padding：指定在输入数据的四周，各添加多少"行/列"的额外像素，默认值是 0（不填充）

eg)
padding=1 ：在上下左右四个方向都填充 1 行/列
padding=(1, 2) ：高度方向填充 1，宽度方向填充 2
padding=(1, 2, 1, 2) ：(左, 右, 上, 下) 分别指定（仅 Conv2d 支持）

### 作用：
1. **控制输出尺寸：** 
	- 不加填充，卷积会使输出变小 （ 越卷越小 ）
	- 加入合适填充，可使输出尺寸与输入相同（same padding）
2. **避免丢失边缘信息：**
	- 不填充时
	- 边缘像素参与计算的次数远少于中心像素，会丢失重要信息
3. **保持网络深度：**
	- 多层卷积后，特征图不至于缩得太快
4. **padding_mode：**
	- 控制填充像素的 "具体数值" 是多少
	- 默认值是 'zeros'，代表填充像素的值是 " 0 " （不引入额外信息）
5. 其他可选模式（不常用，仅作了解）
	- **'reflect'**：以边缘为对称轴镜像反射
	- **'replicate'**：复制边缘像素的值
	- **'circular'**：循环填充

eg）padding=1 ，padding_mode = 'zeros'
在上下左右四个方向都填充 1 行/列，填充像素的值是 " 0 " （不引入额外信息）

![](https://pic4.zhimg.com/v2-aef690d69408b06fb7827aa621311b5f_1440w.jpg)

## 6. **bias：** 是否添加偏置

## 7. **dilation：** 用于 "空洞卷积" ，可以扩大感受野

## 8. **groups：** 用于 "分组卷积" ，将输入输出通道分组

# 现实场景的场景用法——自定义卷积神经网络 CNN
```python
import torch.nn as nn

class SimpleCNN(nn.Module):
    def __init__(self, num_classes=10):
        super().__init__()

        # 卷积层块（特征提取）
        self.conv1 = nn.Conv2d(3, 32, kernel_size=3, padding=1)
        self.bn1 = nn.BatchNorm2d(32)
        self.relu1 = nn.ReLU()
        self.pool1 = nn.MaxPool2d(2, 2)  # 下采样
        
        self.conv2 = nn.Conv2d(32, 64, kernel_size=3, padding=1)
        self.bn2 = nn.BatchNorm2d(64)
        self.relu2 = nn.ReLU()
        self.pool2 = nn.MaxPool2d(2, 2)
        
        # 分类头
        self.fc = nn.Linear(64 * 8 * 8, num_classes)
    
    def forward(self, x):
        x = self.pool1(self.relu1(self.bn1(self.conv1(x))))  # 32x32 -> 16x16
        x = self.pool2(self.relu2(self.bn2(self.conv2(x))))  # 16x16 -> 8x8
        x = x.view(x.size(0), -1)  # 展平
        return self.fc(x)
```