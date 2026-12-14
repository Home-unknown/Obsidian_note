# 一. 空洞卷积 (膨胀卷积)：
在标准卷积核的元素之间插入空洞，使卷积核在不增加参数量的情况下扩大感受野

![](https://pic3.zhimg.com/v2-0e40a305e185347a38b86a3de280f18e_1440w.jpg)

- 代码中通过设置 dilation 实现
	- **dilation：空洞率（膨胀率）**
	- 默认 dilation = 1，代表每 1 个像素取 1 个值，即标准卷积
	- dilation=2：代表每 2 个像素取 1 个值 （ 上图就是 dilation=2 ）
	- dilation=3：每隔 2 个像素取一个值

```python
import torch.nn as nn

# dilation=2，3x3 卷积核的感受野相当于 5x5
conv = nn.Conv2d(64, 128, kernel_size=3, dilation=2)
```  

# 二. 分组卷积（Grouped Convolution）：
将输入和输出通道分成多组，每组独立卷积，可以有效减少参数量

#  三. 标准卷积：所有输入通道与所有输出通道相连，全连接式

# 四. 分组卷积：通道分组，组内独立卷积，稀疏连接

# 五. 深度卷积：groups = in_channels，每个通道独立卷积
（ "深度卷积" 为 "分组卷积" 的特例 ）

![](https://pic4.zhimg.com/v2-c94cf66b3dbcbdb2278836596b558d61_1440w.jpg)

```python
# 标准卷积 (groups = 1)
conv_std = nn.Conv2d(16, 32, kernel_size=3, padding=1, groups=1)

# 分组卷积 (groups = 4)
conv_group = nn.Conv2d(16, 32, kernel_size=3, padding=1, groups=4)

# 深度卷积 (groups = in_channels = out_channels = 16)
conv = nn.Conv2d(16, 16, kernel_size=3, groups=16)  
```

>对比参数量
```python
import torch
import torch.nn as nn

def count_parameters(model):
    """计算模型参数量"""
    return sum(p.numel() for p in model.parameters())

def format_number(num):
    """格式化数字显示"""
    if num >= 1e6:
        return f"{num/1e6:.2f}M"
    elif num >= 1e3:
        return f"{num/1e3:.1f}K"
    else:
        return str(num)


# 统一配置
in_channels = 64
out_channels = 128
kernel_size = 3
stride = 1
padding = 1
input_size = (1, in_channels, 32, 32)

print(f"\n配置参数:")
print(f"  输入通道数: {in_channels}")
print(f"  输出通道数: {out_channels}")
print(f"  卷积核大小: {kernel_size}×{kernel_size}")
print(f"  特征图尺寸: 32×32")

# ========== 1. 标准卷积 (groups=1) ==========
conv_standard = nn.Conv2d(
    in_channels, out_channels, kernel_size, 
    stride=stride, padding=padding, 
    groups=1, bias=False
)
params_standard = count_parameters(conv_standard)
print(f"\n【标准卷积】")
print(f"  配置: groups=1")
print(f"  参数量: {format_number(params_standard)}")
print(f"  计算公式: {in_channels} × {out_channels} × {kernel_size}² = {params_standard:,}")

# ========== 2. 分组卷积 (groups=4) ==========
groups = 4
conv_group = nn.Conv2d(
    in_channels, out_channels, kernel_size, 
    stride=stride, padding=padding, 
    groups=groups, bias=False
)
params_group = count_parameters(conv_group)
print(f"\n【分组卷积】")
print(f"  配置: groups={groups}")
print(f"  参数量: {format_number(params_group)}")
print(f"  计算公式: {in_channels//groups} × {out_channels//groups} × {kernel_size}² × {groups}")
print(f"          = {in_channels//groups} × {out_channels//groups} × {kernel_size**2} × {groups} = {params_group:,}")
print(f"  相比标准卷积: {params_standard/params_group:.1f} 倍减少")


# ========== 3. 深度卷积 (groups = in_channels) ==========
depthwise_conv = nn.Conv2d(
    in_channels, in_channels, kernel_size, 
    stride=stride, padding=padding, 
    groups=in_channels, bias=False
)
params_depthwise = count_parameters(depthwise_conv)
print(f"\n【深度卷积】")
print(f"  配置: groups={in_channels}")
print(f"  参数量: {format_number(params_depthwise)}")
print(f"  计算公式: {in_channels} × 1 × {kernel_size}² = {params_depthwise:,}")
print(f"  相比标准卷积: {params_standard/params_depthwise:.1f} 倍减少")


```

可以看到分组卷积、深度卷积，可以有效减少卷积的参数量  

# 六. 转置卷积（Transposed Convolution）

- **转置卷积**，也称为**反卷积**
	- 是一种用于 "上采样" 的卷积操作
	- 可以将小尺寸的特征图放大到大尺寸
- **常用于**:
	- 语义分割（将特征图恢复到原图尺寸）
	- 生成对抗网络（GAN）中的生成器
	- 自动编码器（Autoencoder）的解码器
  
```python
torch.nn.ConvTranspose2d(
	in_channels, 
	out_channels, 
	kernel_size, 
	stride=1,
	padding=0, 
	output_padding=0, 
	groups=1, 
	bias=True,
	dilation=1, 
	padding_mode='zeros')  
```
**in_channels：** 输入通道数
**out_channels：** 输出通道数
**kernel_size：** 卷积核大小
**stride：** 步长（控制上采样倍数）
**padding：** 输入填充
**output_padding：** 输出额外填充


	标准卷积 (3x3, stride=2, padding=1)
	输入 32 x 32 → 输出 16 x 16
	转置卷积 (3x3, stride=2, padding=1)
	输入 16x16 → 输出 32x32（恢复尺寸）
```python
import torch
import torch.nn as nn

# ========== 1. 标准卷积（下采样）==========
conv = nn.Conv2d(3, 64, kernel_size=3, stride=2, padding=1)
x = torch.randn(1, 3, 32, 32)
y = conv(x)
print(f"标准卷积: {x.shape} → {y.shape}")

# ========== 2. 转置卷积（上采样，恢复尺寸）==========
conv_transpose = nn.ConvTranspose2d(64, 3, kernel_size=3, stride=2, padding=1, output_padding=1)
z = conv_transpose(y)
print(f"转置卷积: {y.shape} → {z.shape}")
print(f"是否恢复到原尺寸: {z.shape == x.shape}")
```

