# 一. Sequential 函数

[Pytorch 文档 -> Sequential](https://docs.pytorch.org/docs/2.14/generated/torch.nn.modules.container.Sequential.html)

```python
model = nn.Sequential(
    OrderedDict(
        [
            ("conv1", nn.Conv2d(1, 20, 5)),
            ("relu1", nn.ReLU()),
            ("conv2", nn.Conv2d(20, 64, 5)),
            ("relu2", nn.ReLU()),
        ]
    )
)
```

# 二. 基本使用

> **CIFAR10-model-module**
> ![[CIFAR10-model.png]]

## 2.1 padding 的找法

### 2.1.1 公式
- 32 + 2\*padding - 4 - 1 = 27 + 2\*padding = 31
- stride = 1  
- -> 2\*padding = 4  
	- -> padding = 2

![[In_and_Out.png]]

### 2.1.2 图像
> 奇数卷积核把中心格子对准图片第一个格子 (**让卷积核中心对准边缘**)，
> 卷积核在格子外有两层就padding=2

## 2.2 无Sequential
```python
import torch  
from torch import nn  
  
class Net(nn.Module):  
    def __init__(self):  
        super(Net, self).__init__()  
        self.conv1 = nn.Conv2d(in_channels=3, out_channels=32, kernel_size=5, stride=1, padding=2)  
        
        self.max_pool1 = nn.MaxPool2d(kernel_size=2)  
        
        self.conv2 = nn.Conv2d(32, 32, 5, stride=1, padding=2)  
        
        self.max_pool2 = nn.MaxPool2d(kernel_size=2)  
	 
#如果前后尺寸不变的话，那么padding=（f-1）/2，f是卷积核的尺寸，也就是5，
#所以padding=(5-1)/2=2  
        self.conv3 = nn.Conv2d(32, 64, 5, stride=1, padding=2)  
        
        self.max_pool3 = nn.MaxPool2d(kernel_size=2)  
        
        self.flatten = nn.Flatten()  
    
        self.linear1 = nn.Linear(in_features=4*4*64, out_features=64)  
        
        self.linear2 = nn.Linear(in_features=64, out_features=10)  
        )  
  
    def forward(self, x):  
        x = self.conv1(x)  
        x = self.max_pool1(x)  
        x = self.conv2(x)  
        x = self.max_pool2(x)  
        x = self.conv3(x)  
        x = self.max_pool3(x)  
        x = self.flatten(x)  
        x = self.linear1(x)  
        x = self.linear2(x)  
        
        return x
```

## 2.3 有Sequential
```python
import torch  
from torch import nn  
  
class Net(nn.Module):  
    def __init__(self):  
        super(Net, self).__init__()  

        self.model = nn.Sequential(  
            nn.Conv2d(3, 32, 5, stride=1, padding=2),  
            nn.MaxPool2d(kernel_size=2, stride=2),
            nn.Conv2d(32, 32, 5, stride=1, padding=2),  
            nn.MaxPool2d(kernel_size=2, stride=2),  
            nn.Conv2d(32, 64, 5, stride=1, padding=2),  
            nn.MaxPool2d(kernel_size=2, stride=2),
            nn.Flatten(),  
            nn.Linear(in_features=1024, out_features=64),  
            nn.Linear(in_features=64, out_features=10),  
        )  
        
    def forward(self, x):  
          x = self.model(x)  
          
        return x
```

## 2.4 TensorBaord
- 对着图片双击可以打开/关闭

```python
class Net() (...)

home_unknown = Net()  
print(home_unknown)  
  
my_input = torch.ones((64, 3, 32, 32))  
print(my_input.shape) #torch.Size([64, 3, 32, 32])  
  
my_output = home_unknown(my_input)  
print(my_output.shape) #torch.Size([64, 10])  
  
writer = SummaryWriter("logs_sequential")  
writer.add_graph(home_unknown, my_input)  
writer.close()
```
