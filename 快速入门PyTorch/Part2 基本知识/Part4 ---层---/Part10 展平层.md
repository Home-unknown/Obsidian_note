## nn.Flatten()

展平层将“多维张量”拉直为“一维向量”

主要用于连接“卷积层 or 特征提取模块”与“全连接分类器”

---------

在 CNN 中，卷积和池化层输出的特征图通常是“多维”的

全连接层（nn.Linear）要求输入是“一维特征向量”

因此，在将特征图送入分类器之前，必须将其展平为一维

（ 常用于卷积层 -> 全连接层之间 ）

它不改变 batch 维度，只合并空间和通道维度

----------

## 参数：

**start_dim**：开始展平的维度，默认为 1（0 是 batch 维，通常保留）

**end_dim**：结束展平的维度，默认为 -1

（-1 表示保留最后一个维度，展开前面的维度）

## 代码示例：
```python
import torch.nn as nn
model = nn.Sequential(
    nn.Conv2d(3, 16, 3),
    nn.ReLU(),

    # 送入全连接层前，展开
    nn.Flatten(),               
    nn.Linear(16 * 26 * 26, 10) # 假设输入 28x28，卷积无 padding 后 26x26
)
```

```python
import torch.nn as nn

class CNNClassifier(nn.Module):
    def __init__(self):
        super().__init__()

        self.conv_layers = nn.Sequential(
            nn.Conv2d(3, 16, 3, padding=1),
            nn.ReLU(),
            nn.MaxPool2d(2),
            nn.Conv2d(16, 32, 3, padding=1),
            nn.ReLU(),
            nn.MaxPool2d(2)
        )

        # 送入全连接层前，展开
        self.flatten = nn.Flatten()   
 
        # 分类器              
        self.fc = nn.Linear(32 * 8 * 8, 10)      

    def forward(self, x):
        x = self.conv_layers(x)        # 假设输入 32x32，经过两次池化后为 8x8
        x = self.flatten(x)            # 展平
        x = self.fc(x)
        return x
```