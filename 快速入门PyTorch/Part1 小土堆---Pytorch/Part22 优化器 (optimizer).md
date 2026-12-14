[Pytorch 文档 -> torch.optim](https://docs.pytorch.org/docs/2.14/optim.html)

- **lr**：Learn Rate (学习速率) -> (步长)
	- 一般速率不能太大：_0.001_
		- 太大不一定收敛
		- 太小

# 一. 简单使用
```python
import torch  
import torchvision  
from torch import nn  
from torch.utils.tensorboard import SummaryWriter  
  
dataset = torchvision.datasets.CIFAR10(root='./dataset', train=False, transform=torchvision.transforms.ToTensor(), download=False)  

dataloader = torch.utils.data.DataLoader(dataset, batch_size=64)  
  
class Net(nn.Module):  
    def __init__(self):  
        super(Net, self).__init__()  
  
        self.model = nn.Sequential(  
            nn.Conv2d(in_channels=3, out_channels=32, kernel_size=5, stride=1, padding=2),  
            nn.MaxPool2d(kernel_size=2, stride=2),  
            nn.Conv2d(in_channels=32, out_channels=32, kernel_size=5, stride=1, padding=2),  
            nn.MaxPool2d(kernel_size=2, stride=2),  
            nn.Conv2d(in_channels=32, out_channels=64, kernel_size=5, stride=1, padding=2),  
            nn.MaxPool2d(kernel_size=2, stride=2),  
            nn.Flatten(),  
            nn.Linear(in_features=1024, out_features=64),  
            nn.Linear(in_features=64, out_features=10),  
        )  
  
    def forward(self, x):  
  
        x = self.model(x)  
        return x  
  
  
  
loss = nn.CrossEntropyLoss()  
home_unknown = Net()  
optim = torch.optim.SGD(home_unknown.parameters(), lr=0.001)  

for data in dataloader:  
    imgs, targets = data  
    my_output = home_unknown(imgs)  
    result_loss = loss(my_output, targets)  
  
    optim.zero_grad() #对grad = 0  
    result_loss.backward()  
    optim.step() #进行优化
```

# 二. 加入循环
```python
import torch  
import torchvision  
from torch import nn  
from torch.utils.tensorboard import SummaryWriter  
  
dataset = torchvision.datasets.CIFAR10(root='./dataset', train=False, transform=torchvision.transforms.ToTensor(), download=False)  
dataloader = torch.utils.data.DataLoader(dataset, batch_size=64)  
  
class Net(nn.Module):  
    def __init__(self):  
        super(Net, self).__init__()  
  
        self.model = nn.Sequential(  
            nn.Conv2d(in_channels=3, out_channels=32, kernel_size=5, stride=1, padding=2),  
            nn.MaxPool2d(kernel_size=2, stride=2),  
            nn.Conv2d(in_channels=32, out_channels=32, kernel_size=5, stride=1, padding=2),  
            nn.MaxPool2d(kernel_size=2, stride=2),  
            nn.Conv2d(in_channels=32, out_channels=64, kernel_size=5, stride=1, padding=2),  
            nn.MaxPool2d(kernel_size=2, stride=2),  
            nn.Flatten(),  
            nn.Linear(in_features=1024, out_features=64),  
            nn.Linear(in_features=64, out_features=10),  
        )  
  
    def forward(self, x):  
  
        x = self.model(x)  
        return x  
  
  
  
loss = nn.CrossEntropyLoss()  
home_unknown = Net()  
optim = torch.optim.SGD(home_unknown.parameters(), lr=0.001, )  
  
for epoch in range(20): #进行多轮学习  
    running_loss = 0.0  
    for data in dataloader: #进行一轮学习  
        imgs, targets = data  
        my_output = home_unknown(imgs)  
        result_loss = loss(my_output, targets)  
  
        optim.zero_grad() #对grad = 0  
        result_loss.backward()  
        optim.step() #进行优化  
  
        running_loss += result_loss  
    print(running_loss) #总共误差
```

> 每轮循环，误差都会减少