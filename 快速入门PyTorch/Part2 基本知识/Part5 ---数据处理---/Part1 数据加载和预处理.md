# Dataset & DataLoader

数据加载与预处理的两大核心组件

负责将原始数据（图像、表格、文本等）

转换为模型可以使用的批量张量

并提供多线程加速、自动打乱等功能

# 一. Dataset
数据集的“抽象表示”（定义“数据长啥样”）

定义了“如何获取一个样本”（数据 + 标签）

## 1.1）具体实现：
1）封装原始数据 __init__

2）实现 __len__ 方法：返回数据集大小

3）实现 __getitem__ 方法：根据索引 idx 返回一个样本

（ 通常是一个元组 ( data, label ) ）

## 1.2）结合示例进行讲解：
### 1.2.1）最简单的示例：
数据本身就是“数值”

无需预处理，直接可以“放入”
```python
from torch.utils.data import Dataset

class MyDataset(Dataset):

    # 封装原始数据
    def __init__(self, data, labels):

        # 最简单的“数值数据”
        # 无需任何处理，直接放入
        self.data = data          
        self.labels = labels      
    
    # 返回数据集大小
    def __len__(self):
        return len(self.data)

    # 根据索引 idx 返回一个样本
    def __getitem__(self, idx):
        sample = self.data[idx]
        label = self.labels[idx]
        return sample, label


# 随便定义一些数据（ 真实场景下，可能是从某个地方读进来 ）
data = torch.randn(1000, 784)   # 1000 个样本，每个 784 维
labels = torch.randint(0, 10, (1000,))

# 放入 DataSet 对象中，初始化
dataset = MyDataset(data, labels)

# 可以通过“len( )”获取长度
print(len(dataset))           # 1000

# 可以通过“[ i ]”获取指定下标的数据
sample, label = dataset[0]    # 取第一个样本
print(sample.shape)           # torch.Size([784])
```

# 二. 自定义简单数据集 Dataset
使用 torch.tensor() 和 TensorDataset

将现有的数据 （ 数组、列表 等）

构造成 Pytorch 的 Dataset 对象

--------

需要用到两个函数：

torch.tensor(data) ：

将列表转换为 PyTorch 张量

--------

TensorDataset(n_samples, n_features)：

将 “张量” 打包成一个 “数据集”

要求输入的是 “张量”

--------  

## 代码示例：

假设有一批“现有的数据”

（ 示例中是随机生成的，现实中可能是外界读入的 ）

将其封装成 Dataset 对象，完成后续的标准流程

```python
import torch
from torch.utils.data import TensorDataset, DataLoader
import numpy as np

# ========== 1. 随机生成 "现有数据"（用 NumPy 格式） ==========
n_samples = 1000
n_features = 5

# 随机生成 1000 个样本，（ 特征、标签 ）
X_np = np.random.randn(n_samples, n_features).astype(np.float32)
y_np = np.random.randn(n_samples).astype(np.float32)

print(f"原始特征形状: {X_np.shape}")   # 特征矩阵 X 的形状为 (1000, 5)
print(f"原始标签形状: {y_np.shape}")   # 标签的形状为 (1000,)


# ========== 2. 构造 Dataset ==========
# （1）torch.tensor 转为张量
# （2）TensorDataset 将张量封装为数据集
dataset = TensorDataset(
    torch.tensor(X_np, dtype=torch.float32), 
    torch.tensor(y_np, dtype=torch.float32).reshape(-1, 1)
)


# ========== 3. 创建 DataLoader 进行批量加载 ==========
dataloader = DataLoader(
    dataset, 
    batch_size=32, 
    shuffle=True
)

for batch_X, batch_y in dataloader:
    print(f"批次特征形状: {batch_X.shape}")   # torch.Size([32, 5])
    print(f"批次标签形状: {batch_y.shape}")   # torch.Size([32, 1])
    break
```

![](https://pic1.zhimg.com/v2-5f499c4fd831df30db5f32ae7ea1c1a6_1440w.jpg)

# 三. 自定义复杂数据集 Dataset

对于更复杂的自定义数据集

也许不仅仅是 "数值列表"

可能涉及 CSV 数据读取、图像数据读取等

需要按标准流程，书写自定义 Dataset 对象


## 代码示例：自定义 CSV 数据集

首先要用 pandas 读入

（ 现实场景下，可能还需要进行一部分预处理 ）

```python
import pandas as pd
from torch.utils.data import Dataset

class CSVData(Dataset):

    # 封装原始数据
    #  transform 参数是一个可选的“预处理函数”
    # 你可以写一个预处理函数，传进来，会自动进行调用
    def __init__(self, csv_file, transform=None):

        # 先用 pandas 从 CSV 中读出
        self.data_frame = pd.read_csv(csv_file)
        self.transform = transform
    
    def __len__(self):
        return len(self.data_frame)
    
    def __getitem__(self, idx):

        # 通过下标取出，然后设置数据类型
        sample = self.data_frame.iloc[idx, :-1].values.astype('float32')
        label = self.data_frame.iloc[idx, -1].astype('int64')

        # 然后再转成 tensor 类型
        sample = torch.tensor(sample)
        label = torch.tensor(label)

        # 如果有预处理函数 transform，则进行调用预处理
        if self.transform:
            sample = self.transform(sample)

        return sample, label
```

  
## 代码示例：自定义读取图像数据集

补：todo



# 四. DataLoader

基于 Dataset 的数据加载器

数据使用时

往往是“一批一批”地用的，而不是“一个一个”地用

DataLoader 负责“打包”成“后续网络所需的数据形式”

-------

DataLoader 提供批量迭代、打乱顺序、多线程加载等功能

（ 实现简洁、高效、批量地取数据 ）

--------

eg）当 batch_size = 4

dataloader\[0] = \[ dataset[0],dataset[1],dataset[2],dataset[3] ]

（ 只是辅助理解，实际代码不能这么用 ）

  

## 代码示例：

```python
import torch
from torch.utils.data import DataLoader, TensorDataset

# ========== 1. 创建简单数据集：8 个样本，每个样本是 [样本索引] ==========
# 特征：形状 (8, 1)，值 0,1,2,...,7
data = torch.tensor([[i] for i in range(8)], dtype=torch.float32)
# 标签：形状 (8,)，值 0,1,2,...,7
labels = torch.tensor([i for i in range(8)], dtype=torch.long)

dataset = TensorDataset(
    data, 
    labels
)

print("数据集中的样本（特征, 标签）：")
for i in range(len(dataset)):
    print(f"dataset[{i}] = (特征: {dataset[i][0].item()}, 标签: {dataset[i][1].item()})")

# ========== 2. 创建 DataLoader，batch_size = 4 ==========
batch_size = 4
dataloader = DataLoader(dataset, batch_size=batch_size, shuffle=False)

# ========== 3. 正确获取第一个 batch 的方式 ==========
# 方法一：使用 next(iter(dataloader))
first_batch = next(iter(dataloader))
data_batch, label_batch = first_batch

print("\n=== 第一个 batch (batch_size=4) ===")
print(f"data_batch 形状: {data_batch.shape}")      # torch.Size([4, 1])
print(f"label_batch 形状: {label_batch.shape}")    # torch.Size([4])
print(f"data_batch 内容: {data_batch.squeeze().tolist()}")
print(f"label_batch 内容: {label_batch.tolist()}")
```

![](https://picx.zhimg.com/v2-43e9b92f78aaa639b9de5c925fd5ee5f_1440w.jpg)

可以看到，第一个 batch 的数据就是 dataset[0, 1, 2, 3]

（ 这是 “ shuffle=False 不打乱 ” 的前提下，如果设置打乱，则是任意 4 个样本）

  

## 4.1）作用：
**1）批量化：** 将多个样本打包成一个 batch

**2）打乱顺序：** 每个 epoch 随机打乱数据顺序，增加随机性

**3）多进程加载：** 使用 num_workers 并行读取数据，加速数据预处理

**4）自动处理内存/显存转移：** 可通过 pin_memory 加速数据拷贝至 GPU



## 4.2）DataLoader 关键参数：
**1）dataset：** 要加载的数据集，定义的 Dataset 对象

**2）batch_size：** 每个 batch 的样本数（默认 1）

**3）shuffle：** 每个 epoch 前是否打乱数据
	（训练集为 True，验证集为 False）

**4）num_workers：** 加载数据的 “多进程数” ，用于加速
	0 表示主进程加载，通常设为等于 CPU 核心数或 4/8

**5）pin_memory：** 是否将数据放在“页锁定内存”（Pinned Memory）
	能加快 CPU→GPU 传输速度

**6）drop_last：** 整除
>如果样本总数不能被 batch_size 整除
>是否丢弃最后一个不完整的 batch
>eg）如果有 10 个样本，batch_size = 3，10/3 余 1 ，这个 1 要不要舍去

代码示例：
```python
import torch
from torch.utils.data import DataLoader, TensorDataset

# ========== 创建最简单的数据集：10 个样本，每个样本是一个数字 ==========
dataset = TensorDataset(
    torch.tensor([[i] for i in range(10)]), 
    torch.tensor([[i] for i in range(10)])
)

# ========== 2. 设置 batch_size = 3 ==========
batch_size = 3

# ========== 3. drop_last = False（默认）==========
loader_false = DataLoader(
    dataset, 
    batch_size=batch_size, 
    shuffle=False, 
    drop_last=False
)

print("=== drop_last = False (保留不完整 batch) ===")
for batch_idx, (x, y) in enumerate(loader_false):
    print(f"Batch {batch_idx}: 样本数 = {x.shape[0]}, 数据 = {x.squeeze().tolist()}")

# ========== 4. drop_last = True ==========
loader_true = DataLoader(
    dataset, 
    batch_size=batch_size, 
    shuffle=False, 
    drop_last=True
)

print("\n=== drop_last = True (丢弃不完整 batch) ===")
for batch_idx, (x, y) in enumerate(loader_true):
    print(f"Batch {batch_idx}: 样本数 = {x.shape[0]}, 数据 = {x.squeeze().tolist()}")
```

![](https://pic3.zhimg.com/v2-147da886a5bf36991b1b3b9985595432_1440w.jpg)

当 drop_last = False ，则不丢弃最后 1 个样本，单独放 1 个 batch

当 drop_last = True ，则丢弃最后 1 个样本，只保留前面的 batch

  
**7）collate_fn：** 自定义如何将多个样本组合为一个 batch
	用于处理“变长数据”（如序列）
	
> **理解：**
>默认情况下
>DataLoader 会把 Dataset 返回的一批样本
>自动堆叠成一个 batch 张量
>它要求每个样本的 data 形状完全相同
>否则无法直接堆叠
>
>但现实中常遇到 **“变长数据”**：
>自然语言句子：长度不同。
>目标检测：每张图片的边界框数量不同。
>图数据：每个图的节点数可能不同。
>
>在这个函数里做：
>填充（padding）：将不同长度的序列填充到统一长度。
>打包（packing）：生成长度信息供 RNN 使用。
>自定义数据类型组合（例如把图片和边界框分别组织）
>（ 用法较进阶，等遇到再结合实际案例进行讲解 ）

## 4.3）基本用法

```python
from torch.utils.data import DataLoader

dataloader = DataLoader(
    dataset,           # 上面定义的 Dataset 实例
    batch_size=32,     # 每批样本数
    shuffle=True,      # 是否打乱顺序
    num_workers=4,     # 使用 4 个子进程加载数据
    pin_memory=True    # 将数据锁定在页锁定内存，加速 GPU 传输
)
```

**实际使用：**

```python
import torch
from torch.utils.data import Dataset, DataLoader


class MyAwesomeDataset(Dataset):

    # 定义一个简单的数据类，无需预处理，直接放入
    def __init__(self, data_list, label_list, transform=None):
        self.data = data_list
        self.labels = label_list
        self.transform = transform

    def __len__(self):
        return len(self.data)

    def __getitem__(self, idx):
        x = self.data[idx]
        y = self.labels[idx]
        if self.transform:
            x = self.transform(x)
        return x, y

# 创建数据集对象
dataset = MyAwesomeDataset(X_tensor, y_tensor)

# 创建数据加载器
dataloader = DataLoader(
   dataset, 
   batch_size=32, 
   shuffle=True, 
   num_workers=4
)

# 使用
for x_batch, y_batch in dataloader:
    # 训练循环...
    pass
```


# 五. 预处理与数据增强 transforms
## 5.1）介绍
transforms 模块是 torchvision 库的核心组件

常用于“预处理”和“数据增强”

负责在数据送入模型前

进行统一的“格式转换”、“尺寸调整”等一系列操作

## 5.2）常见功能可分为两类：
**1）预处理：** 尺寸调整、格式转换等

**2）数据增强：** 随机裁剪、翻转、色彩抖动等

## 5.3）操作 
如果想经过“多个预处理操作函数” -> 通过 transforms.Compose

它将一系列独立换操作组合成一个“流水线”

输入数据会依次通过列表中的每个变换函数

输出处理后的结果

## 5.4）代码示例

训练集，包含预处理 + 数据增强

```python
from torchvision import transforms

train_transform = transforms.Compose([
    transforms.RandomResizedCrop(224),      # 1. 随机裁剪并缩放
    transforms.RandomHorizontalFlip(p=0.5), # 2. 随机水平翻转
    transforms.ToTensor(),                  # 3. 转换为张量
    transforms.Normalize(                   # 4. 归一化（使用ImageNet统计值）
        mean=[0.485, 0.456, 0.406], 
        std=[0.229, 0.224, 0.225]
    )
])
```

测试集，只包含预处理

（测试集不用数据增强）

```python
from torchvision import transforms

val_transform = transforms.Compose([
    transforms.Resize(256),
    transforms.CenterCrop(224),
    transforms.ToTensor(),
    transforms.Normalize(
        mean=[0.485, 0.456, 0.406], 
        std=[0.229, 0.224, 0.225]
    )
])
```


# 六. 常用的基础变化方法：

## 1）尺寸与裁剪

**transforms.Resize(size)**：将输入图像调整为指定尺寸

**transforms.CenterCrop(size)**：从图像中心裁剪指定大小的区域

**transforms.RandomCrop(size)**：在图像随机位置进行裁剪

**transforms.RandomResizedCrop(size)**：先随机裁剪，再缩放至指定大小

**transforms.Pad(padding)**：对图像进行填充

  

## 2）翻转与旋转

**transforms.RandomHorizontalFlip(p=0.5)**：以概率 p 随机水平翻转图像

**transforms.RandomVerticalFlip(p=0.5)**：以概率 p 随机垂直翻转图像

**transforms.RandomRotation(degrees)**：将图像随机旋转一个在 degrees 范围内的角度

  

## 3）色彩与质量

**transforms.ColorJitter(brightness, contrast, saturation, hue)**：
随机调整亮度、对比度、饱和度和色相

**transforms.GaussianBlur(kernel_size, sigma)**：对图像进行高斯模糊

**transforms.RandomGrayscale(p=0.1)**：以概率 p 将图像随机转换为灰度图

  

## 4）张量操作 ( ==超级常用== )

**transforms.ToTensor()**：
>将 PIL Image 或 NumPy ndarray 转换为 FloatTensor
>并将像素值从 \[0,255] 缩放到 \[0.0,1.0]
>（ PIL.image.open( ) 函数打开图片的形式为 PIL Image 类型
>cv2.imread( ) 函数打开图像的形式为 ndarray ）

**transforms.Normalize(mean, std)**：
对 FloatTensor 图像进行标准化、归一化

  

