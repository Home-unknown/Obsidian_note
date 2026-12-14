# 一. Pooling Layer
[Pytorch 文档 -> Pooling -> MaxPool2d](https://docs.pytorch.org/docs/2.14/generated/torch.nn.MaxPool2d.html)

- **dilation**: 空洞卷积
- **ceiling and floor function**: 向上/向下取整
	- Floor 地板
	- Ceiling 天花板
![[ceil_mode.png]]

# 二. 使用

>**目的**: 
> 保留重要特征，减小计算量(减少数据量)，减少维度，同时也可以减少过拟合的发生概率，只保留重要特征，防止模型学习过多细节发生 **过拟合**
> 
> **举例**:
> 1080P -> 720P  降低画质，但不影响画面内容

```python
import torch  
  
my_input = torch.Tensor([[1, 2, 0, 3, 1],  
                         [0, 1, 2, 3, 1],  
                         [1, 2, 1, 0, 0],  
                         [5, 2, 3, 1, 1],  
                         [2, 1, 0, 1, 1]]) # 3.8版本之后不用加 dtype=torch.float32# 四维 -> 三维  
# 但是现在 input 可以接受四维数据了  
my_input = torch.reshape(my_input, (-1, 1, 5, 5))  
print(my_input.shape) # torch.Size([1, 1, 5, 5])  
  
# 卷积核 
weightkernel = torch.Tensor([[1, 2, 1],  
		                     [0, 1, 0],  
			                 [2, 1, 0]])  
  
class Net(torch.nn.Module):  
    def __init__(self):  
        super(Net, self).__init__()  
        self.conv1 = torch.nn.Conv2d( in_channels=1, out_channels=6, kernel_size=5)  
        self.max_pool1 = torch.nn.MaxPool2d(kernel_size=3, ceil_mode=True)  
  
    def forward(self, nn_input):  
        nn_output = self.max_pool1(nn_input)  
        return nn_output  
  
  
home_unknown = Net()  
my_output = home_unknown(my_input)  
print(my_output)  
"""  
ceil_mode = True  
tensor([[[[2., 3.],  
          [5., 1.]]]])          
          
ceil_mode = False  
tensor([[[[2.]]]])  
"""
```

# 三. 结合 CIFAR10 数据集
```python
import torch  
import torchvision  
from torch.utils.tensorboard import SummaryWriter  
  
dataset = torchvision.datasets.CIFAR10("./dataset", train=False, transform=torchvision.transforms.ToTensor(), download=False)  

dataloader = torch.utils.data.DataLoader(dataset, batch_size=64)  
  
class Net(torch.nn.Module):  
    def __init__(self):  
        super(Net, self).__init__()  
        self.max_pool1 = torch.nn.MaxPool2d(kernel_size=3, ceil_mode=True)  
	
    def forward(self, nn_input):  
        nn_output = self.max_pool1(nn_input)  
        return nn_output  
  
  
home_unknown = Net()  
  
writer = SummaryWriter("logs_max_pool")  
step = 0  
for data in dataloader:  
    imgs, targets = data  
	writer.add_images("input", imgs, step)  # 注意 s   
	my_output = home_unknown(imgs)  
    writer.add_images("output", my_output, step)  
    step += 1  
  
writer.close()
```