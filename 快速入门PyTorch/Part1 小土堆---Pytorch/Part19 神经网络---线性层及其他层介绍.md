# 一. Normalization Layers (归一化)

[Pytorch 文档 -> Normalization Layers](https://docs.pytorch.org/docs/2.14/nn.html#normalization-layers)

# 二. Regularization (正则化)

# 三. Recurrent Layers (循环层, 循环神经网络)

# 四. Transformer Layers (变换器层)

# 五. Linear Layers (线性层)
 

## 5.1 torch.flattren
```python
import torch  
import torchvision  
  
dataset = torchvision.datasets.CIFAR10(root='./dataset', train=False, transform=torchvision.transforms.ToTensor(), download=False)  

dataloader = torch.utils.data.DataLoader(dataset, batch_size=64)  
class Net(torch.nn.Module):  
    def __init__(self):  
        super(Net, self).__init__()  
        self.linear1 = torch.nn.Linear(196608, 10)  
        
    def forward(self, my_input):  
        forward_output = self.linear1(my_input)  
        return forward_output  
  
home_unknown = Net()  
  
for data in dataloader:  
    imgs, targets = data #shape -> torch.Size([64, 3, 32, 32])  
    
    #my_output = torch.reshape(imgs, (1, 1, 1, -1)) 
    #shape -> torch.Size([1, 1, 1, 196608]) 64*3*32*32=196608    
    my_output = torch.flatten(imgs)  
    
    my_output = home_unknown(my_output)  
    print(my_output.shape)
```

# 六. Dropout Layers (丢弃层)
- 训练的时候**随机把一部分神经元临时置0丢弃**，阻止神经元过度相互依赖，**防止过度拟合**

# 七. Sparse Layers (稀疏层)
