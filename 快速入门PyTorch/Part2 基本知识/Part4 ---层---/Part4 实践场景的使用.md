# 一. 编码器-解码器架构

```python
import torch
import torch.nn as nn

# ========== 1. 简单的自动编码器（使用转置卷积解码）==========
class SimpleAutoencoder(nn.Module):
    def __init__(self):
        super().__init__()

        # 编码器（标准卷积，下采样）
        self.encoder = nn.Sequential(
            nn.Conv2d(3, 16, 3, stride=2, padding=1),  
            # 32x32 → 16x16
            nn.ReLU(),
            
            nn.Conv2d(16, 32, 3, stride=2, padding=1), 
            # 16x16 → 8x8
            nn.ReLU(),
            
            nn.Conv2d(32, 64, 3, stride=2, padding=1), 
            # 8x8 → 4x4
            nn.ReLU()
        )
        
        # 解码器（转置卷积，上采样）
        self.decoder = nn.Sequential(
            nn.ConvTranspose2d(64, 32, 4, stride=2, padding=1),  
            # 4x4 → 8x8
            nn.ReLU(),
            
            nn.ConvTranspose2d(32, 16, 4, stride=2, padding=1),  
            # 8x8 → 16x16
            nn.ReLU(),
            
            nn.ConvTranspose2d(16, 3, 4, stride=2, padding=1),    
            # 16x16 → 32x32
            nn.Sigmoid()  # 输出范围 [0,1]
        )
    
    def forward(self, x):
        encoded = self.encoder(x)
        decoded = self.decoder(encoded)
        return decoded

# 测试自动编码器
model = SimpleAutoencoder()
x = torch.randn(4, 3, 32, 32)  # batch=4, 32x32 RGB 图
out = model(x)

print(f"输入形状: {x.shape}")
print(f"编码后形状: {model.encoder(x).shape}")
print(f"解码后形状: {out.shape}")
print(f"输入输出尺寸是否一致: {x.shape == out.shape}")
```

![](https://pic1.zhimg.com/v2-e4e3603410264f999b1d23e178eef2bc_1440w.jpg)

32 x 32 -> 4 x 4 -> 32 x 32

  
# 二. 卷积输出尺寸计算公式推导

卷积输出尺寸受 stride、padding 等参数的影响
许多论文中，只告诉你不同层的尺寸分别是多少
没告诉你 strider 和 padding 参数，你需要自己计算出来
（ 这一部分不感兴趣可以先跳过，纯数学推导 ）

## 2.1 vgg 的网络结构图 ：
输入图片是 224 x 224 x 3

第一层卷积后的尺寸为 224 x 224 x 64

只有通道增多了，但图片的尺寸大小没变

![](https://pica.zhimg.com/v2-ceb53d4836b773ee00479c922fc1ba1e_1440w.jpg)

**通用计算公式为：**

![](https://pic2.zhimg.com/v2-0986c301e7af89f119be5af4ddac9fdf_1440w.jpg)

**假设不用空洞卷积，即 diliation = 1，则公式变为：**

![](https://pica.zhimg.com/v2-6187aa7f27256284042499e2bdc5e468_1440w.jpg)

**再化简一下，最终得到：**

![](https://pica.zhimg.com/v2-11ec5cea02d33ce70ac3a727537c0772_1440w.jpg)

**理解：**

假设 padding = 0，stride = 1

$H_{out} = H_{in} - kernel\_size + 1$

卷积核在最左边，代表 "输出的 1 格像素"

![](https://pica.zhimg.com/v2-21ef6294d5c8fb493e40c0379ffb6fb6_1440w.jpg)

此时卷积核可以右移的次数为 $Hin−kernel\_size$

（ 以卷积核右边的边界为依据，可以右移 5-3 = 2 次 ）

![](https://pic3.zhimg.com/v2-b839895bde23ac63c7aca6e05aa88838_1440w.jpg)

所以输出尺寸为 $Hout=Hin−kernel\_size+1$

因此， $Hin=5 ，kernel\_size=3$，$H_{out} = 5-3+1 = 3$


我们加上 padding ，令 padding = 1
因为 padding 是在上下左右都加一 "行/列"，所以 padding = 1，实际上是加了 2 行 2 列

![](https://pic2.zhimg.com/v2-94b1730ac7a5158cc410eb6e04972163_1440w.jpg)

所以输出公式变为：
$H_{out} = H_{in} +2\times padding- kernel\_size + 1$

就只是加了 2×$padding$行和列，其他处理过程没有区别

因此，  $H_{in}=5$，$kernel\_size=3$，$padding=1$

$H_{out} = 5 + 2\times 1-3+1 = 5$

![](https://pic3.zhimg.com/v2-e48942cf074e8e01c269618ed0994706_1440w.jpg)

我们加上 stride，令 stride = 2

则卷积核在右移时，可以走的步数变少了

如下图，最开始卷积核位置不变，依旧在最右端

右移过程中，当 stride = 1 时，可以走两步

但当 stride = 2 时，则只能走 1 步了

![](https://pic1.zhimg.com/v2-1a4ed2e27cdf041641f0405ec0649dd6_1440w.jpg)

所以输出的尺寸变为

$H_{out} = \frac{H_{in} +2\times padding- kernel\_size }{stride}+ 1$

（ + 1 代表最开始卷积核位置不受影响，依然代表 1 格输出

$\frac{H_{in} +2\times padding- kernel\_size }{stride}$代表 "卷积核可以右移的步数" ）

如果除不尽怎么办呢？

不够下一个卷积核尺寸的时候

丢弃，因此 "向下取整"

eg）当 $H_{in} = 5$，$kernel\_size=3$，$stride=2$

右移需要走 2 格，不足 2 格，则丢弃 -> "向下取整"

![](https://pic4.zhimg.com/v2-8a89b74e52179853699200c13bf31a8b_1440w.jpg)

综上所述，加上向下取证

**公式变为：**

![](https://pic3.zhimg.com/v2-56c023b2ab4ae3af02ccc8766dc238a0_1440w.jpg)

推导完成，回到一开始的示例

eg）vgg 的网络结构图 ：

输入图片是 224 x 224 x 3

第一层卷积后的尺寸为 224 x 224 x 64

已知卷积核是 3 x 3 大小的，步长 strider = 1 （ 文章中有说 ）

可以求得 padding = 1

![](https://picx.zhimg.com/v2-c486aa4dc1df6b17c20c061fdd181581_1440w.jpg)

![](https://pica.zhimg.com/v2-ceb53d4836b773ee00479c922fc1ba1e_1440w.jpg)

通过 padding = 1 ，实现了 " 空间尺寸不变 "

使得 VGG 的网络可以不断加深

无需担心尺寸匹配问题