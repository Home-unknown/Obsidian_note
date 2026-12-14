[Pytorch(改成0.9版本) 文档](https://docs.pytorch.org/vision/stable/models/vgg.html)

# 一. vgg16 & vgg19

## 1.1 安装 scipy 包
> [!NOTE] **Terminal**:
> **pip list** -> 寻找 **scipy** -> 没有, 则：**pip install scipy**

## 1.2 使用

1. 参数为**False**时，调用代码中默认的模型参数 
	- `vgg16_false = torchvision.models.vgg16(pretrained=False)` 
2. 参数为**True**时，需要下载训练好的模型
	- `vgg16_true = torchvision.models.vgg16(pretrained=True)`

# 二. 修改现有 vgg 模型
1. 添加额外层
2. 修改现有层

## 2.1 添加 add_module()
> vgg16最后线性层输出 1000 张照片
> 添加一个层，将：`in_features = 1000，out_feature = 10`
> 使其适配 CIFAR10

```python
import torch  
import torchvision  
#参数为False时，调用代码中默认的模型参数  
vgg16_false = torchvision.models.vgg16(pretrained=False)  
  
#参数为True时，需要下载训练好的模型  
vgg16_true = torchvision.models.vgg16(pretrained=True)  
  
train_data = torchvision.datasets.CIFAR10(root='../dataset', train=True, transform=torchvision.transforms.ToTensor(), download=False)  
  
#在feature下
vgg16_true.add_module(name='add_linear', module=torch.nn.Linear(1000, 10))  
print(vgg16_true)  

#在classifier下
vgg16_true.classifier.add_module(name='add_linear',module=torch.nn.Linear(1000,10))  
print(vgg16_true)
```

## 1.4 修改 
> vgg16最后线性层输出 1000 张照片
> 修改最后一个层，将：`in_features = 1000，out_feature = 10`
> 使其适配 CIFAR10

```python
import torch  
import torchvision  
#参数为False时，调用代码中默认的模型参数  
vgg16_false = torchvision.models.vgg16(pretrained=False)  
  
#参数为True时，需要下载训练好的模型  
vgg16_true = torchvision.models.vgg16(pretrained=True)  
  
train_data = torchvision.datasets.CIFAR10(root='../dataset', train=True, transform=torchvision.transforms.ToTensor(), download=False)  
  
vgg16_true.classifier[6] = torch.nn.Linear(4096, 10)
print(vgg16_true)
```

