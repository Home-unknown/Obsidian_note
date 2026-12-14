[Pytorch 文档 -> Loss Function](https://docs.pytorch.org/docs/2.14/nn.html#loss-functions)

1. 计算实际输出和目标之间的差距
2. 为我们更新输出提供一定的依据  (反向传播)

# 一. nn.L1Loss
```python
import torch  
  
my_input = torch.tensor(data=[1, 2, 3], dtype=torch.float) 
#接受 float 和 Complexmy_output = torch.tensor([1, 2, 3])  
  
inputs = torch.reshape(my_input, shape=(1, 1, 1, 3))  
targets = torch.reshape(my_output, shape=(1, 1, 1, 3))  
  
loss = torch.nn.L1Loss(reduction='sum')  
result = loss(inputs, targets)  
  
print(result) #tensor(0.)
```

# 二. nn.MSELoss (均方差)

- MSE = $\frac{1}{N}\sum_{i=1}^N(\hat y_i - y_i)^2$
- $\hat y_i：模型预测输出；y_i：真实标签$

```python
loss_mse = torch.nn.MSELoss()  
result_mse = loss_mse(inputs, targets)  
print(result_mse) #tensor(1.3333)
```

# 三. nn.CrossEntropyLoss (交叉熵)

## 3.1 CELoss
### 3.1.1公式:
$CE = -\frac1N\sum_{i=1}^N \sum_{k=1}^K y_{ik}\log(\hat y_{ik})$

### 3.1.2 符号解释:
- N：样本数量
- K：类别总数（CIFAR10就是K=10）
- log: 计算器默认是自然常数为底 (ln)
- $y_{ik}$：真实标签，one-hot编码，只有真实类别位置是1，其余全0
- $\hat y_{ik}$：模型预测每个类别的概率（0~1）

### 3.1.3 公式可以简化：
因为one-hot只有一项为1，

$CE = -\frac1N\sum_{i=1}^N \log(\hat y_{i,\text{真实类别}})$

只关心真实类别对应的预测概率，概率越接近1，loss越小。

## 3.2 使用
```python
x = torch.tensor([0.1, 0.2, 0.3])  
y = torch.tensor([1])  
x = torch.reshape(x, shape=(1, 3))  
loss_cross = nn.CrossEntropyLoss()  
result_cross = loss_cross(x, y)  
print(result_cross) #tensor(1.1019)
```

## 3.3 结合神经网络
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
  
for data in dataloader:  
    imgs, targets = data  
    my_output = home_unknown(imgs)  
    result_loss = loss(my_output, targets)  
    print(result_loss)
```

## 3.4 grad 梯度
```python
for data in dataloader:  
    imgs, targets = data  
    my_output = home_unknown(imgs)  
    result_loss = loss(my_output, targets)  
    result_loss.backward()
```
