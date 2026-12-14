用于对特征图进行下采样（降维），降低空间分辨率，同时保留重要特征

# 一. 常以两个方面进行分类
## 1 按维度分类
- 1维（1d，序列），例如 MaxPool1d、AvgPool1d
- 2维（2d，图像），例如 MaxPool2d、AvgPool2d
- 3维（3d，视频），例如 MaxPool3d、AvgPool3d

## 2 按池化方式
（非全部，但够用了，基本就用“最大池化、平均池化、全局池化”）

**最大池化 MaxPool2d ：**
- 取窗口内最大值，保留最显著特征，纹理信息
- 降低空间尺寸，增强平移不变性

**平均池化 AvgPool2d ：**
- 取窗口内平均值，保留背景信息，更平滑

**自适应池化 AdaptiveMaxPool2d, AdaptiveAvgPool2d：**
- 忽略输入尺寸，输出指定尺寸

**全局池化 AdaptiveAvgPool2d(1)：**
- 全局平均池化，将整个特征图压缩为一个点

# 二. 池化层参数（大部分都相同）
### 1. **kernel_size ：** 池化窗口的大小
- 元组代表矩形窗口，单个整数代表“正方形窗口”
	- eg）（2，3）为 2 x 3 的窗口
	- eg） 3 等价于（3，3）

### 2. **strider：** 窗口移动步长

默认等于 kernel_size，即窗口不重叠

### 3. **padding：** 在输入四周填充的 0 的行/列数

### 4. **return_indices：** 是否返回最大值的位置索引

（用于反向的过程“反池化 nn.MaxUnpool2d（上采样）”）

### 5. **ceil_mode：** 向上取整开关

- 当输入尺寸不能被“步长”整除时
	- 是否向上取整（保留边缘）
	- 默认向下取整（丢弃边缘）


eg）长宽 k = 3，步长为 2

向下取整，则池化结果形状为 1 x 1

向上取整，则池化结果形状为 2 x 2

![](https://pic1.zhimg.com/v2-107e7a8e53afc89c0776230a37cc1836_1440w.jpg)

### 6. **dilation：** 窗口内元素之间的间隔

用于空洞池化（较少用），窗口内，元素之间可以是非连续的

eg）dialation=1

![](https://pic2.zhimg.com/v2-90daf7002ef57dddc6301d87afe2bff9_1440w.jpg)

### 演示1: 如图，池化结果和预期一致
```python
import torch
import torch.nn as nn

# 输入: (batch=1, channel=1, height=4, width=4)
x = torch.tensor([[[[2, 5, 4, 4],
                    [2, 3, 9, 7],
                    [4, 1, 0, 0],
                    [3, 4, 0, 8]]]], dtype=torch.float32)

# 平均池化，窗口为(2 x 2)，步长为 2 （不重叠）
avg_pool = nn.AvgPool2d(kernel_size=2, stride=2)
out_avg = avg_pool(x)
print("\n======== 平均池化 ========")
print(out_avg)

# 平均池化，窗口为(2 x 2)，步长为 2 （不重叠）
pool = nn.MaxPool2d(kernel_size=2, stride=2)
out = pool(x)
print("\n\n======== 最大池化 ========")
print(out)
```

![](https://pic4.zhimg.com/v2-abbf4ba598e28e8e636d120d7761aea7_1440w.jpg)

![](https://pic1.zhimg.com/v2-3b9e633a85a5eeb77461796f282b4f96_1440w.jpg)

### 演示2: 对图像进行卷积

```python
import torch
import torch.nn as nn
import torchvision.transforms as transforms
from PIL import Image
import requests
from io import BytesIO
import matplotlib.pyplot as plt
import numpy as np


# 1. 从网络下载几张图像(随便找的)
urls = [
   "https://ts2.tc.mm.bing.net/th/id/OIP-C.lt8sC7FhWZHxq2kqn-650QHaE7?r=0&rs=1&pid=ImgDetMain&o=7&rm=3" # 孔雀
]


# 下载图片函数
def load_image_from_url(url, size=(224, 224)):
    
    # requests.get 根据 url 进行下载
    response = requests.get(url, timeout=10)
    
    # 用 Image 进行打开
    img = Image.open(BytesIO(response.content)).convert('RGB')
    transform = transforms.Compose([
        transforms.Resize(size),
        transforms.ToTensor()
    ])
    return transform(img).unsqueeze(0)  # shape: [1, C, H, W]


# 加载图像
images = []
for i, url in enumerate(urls):
    try:
        img_tensor = load_image_from_url(url)
        images.append(img_tensor)
        print(f"成功加载图像")
    except Exception as e:
        print(f"加载失败 {url}: {e}")

        
# 2. 定义池化层
# 使用 3x3 窗口，步长 3（不重叠）
max_pool = nn.MaxPool2d(kernel_size=3, stride=3)
avg_pool = nn.AvgPool2d(kernel_size=3, stride=3)


# 3. 对每张图进行池化
pooled_max_list = []
pooled_avg_list = []

for img in images:
    pooled_max = max_pool(img)
    pooled_avg = avg_pool(img)
    pooled_max_list.append(pooled_max)
    pooled_avg_list.append(pooled_avg)


# 4. 可视化对比
def tensor_to_disp(tensor):
    """将形状 [1, C, H, W] 的张量转为 matplotlib 可显示的 numpy 数组 (H, W, C)，并适当裁剪范围"""
    img = tensor.squeeze(0).permute(1, 2, 0).numpy()
    # 有些网络图片的值可能超出 [0,1]，但 ToTensor 已归一化到 [0,1]，无需再处理
    return np.clip(img, 0, 1)


num_images = len(images)
fig, axes = plt.subplots(num_images, 3, figsize=(12, 4*num_images))

if num_images == 1:
    axes = axes.reshape(1, -1)

for i in range(num_images):
    # 原图
    axes[i, 0].imshow(tensor_to_disp(images[i]))
    axes[i, 0].set_title(f"Origin {i+1}")
    axes[i, 0].axis('off')
    
    # 最大池化结果
    axes[i, 1].imshow(tensor_to_disp(pooled_max_list[i]))
    axes[i, 1].set_title("MaxPool")
    axes[i, 1].axis('off')
    
    # 平均池化结果
    axes[i, 2].imshow(tensor_to_disp(pooled_avg_list[i]))
    axes[i, 2].set_title("AvgPool")
    axes[i, 2].axis('off')

plt.tight_layout()
plt.show()

# 附加：打印尺寸变化信息
print("\n图像尺寸变化（H x W）:")
for i, img in enumerate(images):
    h, w = img.shape[2], img.shape[3]
    h_pool, w_pool = pooled_max_list[i].shape[2], pooled_max_list[i].shape[3]
    print(f"图像 {i+1}: {h}x{w}  -> 最大/平均池化后: {h_pool}x{w_pool}")
```

![](https://pic3.zhimg.com/v2-930e437638fc4dfa7d99805321bb771c_1440w.jpg)

可以看到，相比原图（Origin）

分辨率都有明显的下降（ 224 x 224 变为 74 x 74）

# 三. 总结
## 最大池化（MaxPool） 后：的图像会显得“块状感更强”

突出纹理、边缘等显著特征，画面更“锐利”

纹理丰富区域（如羽毛）更为“锐利”

（ 尾羽中的图案更“锐利”了（像眼睛一样的图案））

## 平均池化 后：的图像更模糊，像是经过轻度模糊和下采样的结果

效果更自然，图像更平滑，细节丢失更多

但保留整体亮度信息

## notes：
1）池化层不改变通道数

>eg）输入 3 通道图片，输入依然是 3 通道

2）池化层没有可学习参数，不参与反向传播

3）全局池化可替代全连接层