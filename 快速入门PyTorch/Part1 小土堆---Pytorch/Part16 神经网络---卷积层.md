# 一. vgg16
![[vgg16.png]]

# 二. Input & Output
[Pytorch 文档 -> Convolution Layer -> Conv2d](https://docs.pytorch.org/docs/2.14/generated/torch.nn.Conv2d.html)

## 输入, 输出公式
![[In_and_Out.png]]

# 三. 使用
```python
import torchvision  
import torch  
from torch.utils.tensorboard import SummaryWriter  
  
dataset = torchvision.datasets.CIFAR10("./dataset", train=False, transform=torchvision.transforms.ToTensor(), download=False)  
dataloader = torch.utils.data.DataLoader(dataset, batch_size=64)  
  
class my_net(torch.nn.Module):  
    def __init__(self):  
        super(my_net, self).__init__()  
        self.conv1 = torch.nn.Conv2d(in_channels=3, out_channels=6, kernel_size=3, stride=1, padding=0)  
  
    def forward(self, x):  
        x = self.conv1(x)  
        return x  
  
home_known = my_net()  
print(home_known)  
"""  
My_Net(  
  (conv1): Conv2d(3, 6, kernel_size=(3, 3), stride=(1, 1))
)  
"""  
  
writer = SummaryWriter("./logs")  
step = 0  
for data in dataloader:  
    imgs, targets = data  
    my_outputs = home_known(imgs)  
    #print(imgs.shape)  
    #print(my_outputs.shape)  
    
    #输入 torch.Size([64, 3, 32, 32])    
    writer.add_images("my_inputs", imgs, step) # 注意 add_images() 的 s  
    #输出 torch.Size([64, 6, 30, 30])    
    
    #torch.size([xx, 6, xx, xx]) -> [xx, 3, xx, xx]  
    # -1 是一个占位符，表示让 pytorch 自动计算该维度大小  
    my_outputs = torch.reshape(my_outputs, (-1, 3, 30, 30))  
  
    writer.add_images("my_outputs", my_outputs, step)  
    step += 1  
  
writer.close()
```