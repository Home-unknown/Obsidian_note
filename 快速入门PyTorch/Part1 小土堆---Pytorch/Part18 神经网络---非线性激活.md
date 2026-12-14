# 一. Non-linear Activations (weighted sum, nonlinearity)
[Pytorch 文档 -> Non-linear Activations -> ReLU](https://docs.pytorch.org/docs/2.14/generated/torch.nn.ReLU.html)

# 二. InPlace (原地修改)
- 一般为 **False**，防止原始数据丢失
```python
my_input = -1
ReLU(my_input, inplace=True)
my_input = 0

""""""""""""""""""""""""""""""""""""""""""""""""""""""

my_input = -1
my_output = ReLU(my_input, inplace=False)
my_input = -1 # input值不变
my_output = 0
```

# 三. nn.ReLU 的使用
```python
import torch  
  
my_input = torch.tensor([[1, -0.5],  
                        [-1, 3]])  
  
my_input_torch = torch.reshape(my_input, (-1, 1, 2, 2))  
print(my_input_torch.shape)  
"""  
torch.Size([1, 1, 2, 2])  
"""  
  
class my_net(torch.nn.Module):  
    def __init__(self):  
        super(my_net, self).__init__()  
        self.ReLU = torch.nn.ReLU()  
  
    def forward(self, nn_input):  
        my_output = self.ReLU(nn_input)  
        return my_output  
  
home_unknown = my_net()  
my_output = home_unknown(my_input_torch)  
print(my_output)  
"""截断  
-0.5 -> 0    -1 -> 0  
tensor([[[[1., 0.],  
          [0., 3.]]]])"""                
```

# 四. nn.Sigmoid 的使用
```python
import torch  
import torchvision  
from torch.utils.tensorboard import SummaryWriter  
  
my_input = torch.tensor([[1, -0.5],  
                        [-1, 3]])  
  
my_input_torch = torch.reshape(my_input, (-1, 1, 2, 2))  
print(my_input_torch.shape)  
"""  
torch.Size([1, 1, 2, 2])  
"""  
  
dataset = torchvision.datasets.CIFAR10("./dataset", train=False, transform=torchvision.transforms.ToTensor(), download=False)  
dataloader = torch.utils.data.DataLoader(dataset, batch_size=64)  
  
class my_net(torch.nn.Module):  
    def __init__(self):  
        super(my_net, self).__init__()  
        self.ReLU = torch.nn.ReLU()  
        self.sigmoid = torch.nn.Sigmoid()  
		
    def forward(self, nn_input):  
        my_output = self.ReLU(nn_input)  
        return my_output  
  
home_unknown = my_net()  
my_output = home_unknown(my_input_torch)  
print(my_output)  
"""截断  
-0.5 -> 0    -1 -> 0  
tensor([[[[1., 0.],  
          [0., 3.]]]])
"""  
  
writer = SummaryWriter("logs_nonlinearity")  
  
step = 0  
for data in dataloader:  
    imgs, targets = data  
    writer.add_images("my_input", imgs, global_step=step) 
    #注意 s    
    my_output_2 = home_unknown(imgs)  
    writer.add_images("my_output", my_output_2, global_step=step)  
    step += 1  
  
writer.close()
```