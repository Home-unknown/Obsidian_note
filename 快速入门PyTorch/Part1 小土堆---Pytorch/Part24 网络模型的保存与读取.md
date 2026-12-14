# 一. 模型结构 + 模型参数 
```python
import torchvision  
import torch  
  
vgg16 = torchvision.models.vgg16(pretrained=False)  

# 方式1 -> 保存方式1，
torch.save(vgg16, 'vgg16_method1.pth')  
  
# 加载方式1  
model = torch.load('vgg16_method1.pth')  
print(model)  
```

> [!danger] 注意
> 1. 模型保存过一次后，再保存会报错：
> 	- `torch.save(home_unknown, 'home_unknown.pth')` 
> 	- 然后点击 “运行”，成功在同级目录下保存文件：`home_unkonwn.pth`
> 	- 再接着添加代码：`model = torch.load('home_unknown.pth', weights_only=False)  `
> 	- 点击“运行”，报错
> 2. 解决方式：
> 	1. 成功保存后，删除保存代码`torch.save(home_unknown, 'home_unknown.pth')`
> 	2. 实际工程中保存和加载一般是**两个文件夹**，不会出现这种情况
> 		- `from model_save import *`

```python
class Net(torch.nn.Module):  
    def __init__(self):  
        super(Net, self).__init__()  
        self.conv1 = torch.nn.Conv2d(in_channels=3, out_channels=64, kernel_size=3)  
  
    def forward(self, x):  
        x = self.conv1(x)  
        return x  
  
home_unknown = Net()  
torch.save(home_unknown, 'home_unknown.pth')  
  

# weights_only 是 pytorch2.6+ 新规则，不允许加载自定义类对象，默认为True  
print(model)
```

# 二. 模型参数 (推荐, 占地小) 
## 仅打印参数
```python
import torchvision  
import torch  
  
vgg16 = torchvision.models.vgg16(pretrained=False)  

# 方式2 -> 保存方式2
torch.save(vgg16.state_dict(), 'vgg16_method2.pth')  
  
# 加载方式2  
model = torch.load('vgg16_method2.pth')  
print(model) # 以字典格式  
```

## 正确加载模型
```python
"""
先搭建加载模型结构填入保存的参数  
"""
vgg16 = torchvision.models.vgg16(pretrained=False)  
vgg16.load_state_dict(torch.load('vgg16_method2.pth'))  
print(vgg16)
```