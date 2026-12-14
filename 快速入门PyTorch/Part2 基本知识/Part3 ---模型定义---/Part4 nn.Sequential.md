nn.Sequential 是一个“顺序”容器
它继承自 nn.Module，因此具备 nn.Module 的所有能力
（ 本质是一个简化版的 nn.Module ）

功能是将多个“子模块（层）”按“顺序”组合在一起，数据会依次通过每个子模块
即不用写 nn.Module 的 forward 函数了，
默认就是“顺序逐个通过每个模块”
因此只能用于实现一些较“简单”的网络结构

如果网络中存在“分支、跳跃、额外操作”等，则必须用回 nn.Module

# nn.Sequential vs nn.Module

以下两段代码是“完全等价”的

## nn.Sequential 实现：

```python
import torch.nn as nn

model = nn.Sequential(
    nn.Linear(784, 256),
    nn.ReLU(),
    nn.Linear(256, 128),
    nn.ReLU(),
    nn.Linear(128, 10)
)

x = torch.randn(16, 784)
out = model(x)   # 自动按顺序调用
```

## nn.Module 实现：
用 nn.Sequential 相当于只用写 init ，不用写 foward 了,  本质是一个东西
```python
class MyModel(nn.Module):

    def __init__(self):

        super().__init__()
        self.fc1 = nn.Linear(784, 256)
        self.relu1 = nn.ReLU()
        self.fc2 = nn.Linear(256, 128)
        self.relu2 = nn.ReLU()
        self.fc3 = nn.Linear(128, 10)

    def forward(self, x):
        x = self.fc1(x)
        x = self.relu1(x)
        x = self.fc2(x)
        x = self.relu2(x)
        x = self.fc3(x)
        return x
```



# 总结：
1）对于简单的网络，用 nn.Sequential 可能更简洁、快速
2）对于复杂的网络（如包含额外操作、非顺序结构），则可能必须用 nn.Module

# notes：可以混合使用
可以在 nn.Module 中使用 nn.Sequential,  以实现简化代码

```python
class ComplexModel(nn.Module):
    def __init__(self):
        super().__init__()
        self.features = nn.Sequential(
            nn.Conv2d(3, 64, 3),
            nn.ReLU(),
            nn.MaxPool2d(2)
        )
        self.classifier = nn.Sequential(
            nn.Linear(64 * 14 * 14, 128),
            nn.ReLU(),
            nn.Linear(128, 10)
        )
    def forward(self, x):
        x = self.features(x)
        x = x.view(x.size(0), -1)
        x = self.classifier(x)
        return x
```

>如果直接写 nn.Module，该网络共包含 6 个层，写起来会繁杂一点
>通过使用 nn.Sequential 封装，封装成了“2 个层”，简化了代码
>Pytorch 中已经封装了许多常用的层，可以直接进行调用