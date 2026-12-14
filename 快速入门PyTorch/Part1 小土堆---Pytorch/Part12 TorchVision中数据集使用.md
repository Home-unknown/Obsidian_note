# 一. CIFAR-10 dataset 

## 1.1 数据集下载
- [Pytorch官网](https://pytorch.org/) 
	- Docs栏
		- TorchVision
### 方法一: download=True
```python
import torchvision  
  
trian_set = torchvision.datasets.CIFAR10(root="./dataset", train=True, download=True)  
test_set = torchvision.datasets.CIFAR10(root="./dataset", train=False, download=True)
```

### 方法二: download=False
- **神秘压缩包**： [[cifar-10-python.tar.gz]]
- **文件夹路径**必须这样：**`dataset/cifar-10-batches-py`**
	- 解压 **cifar-10-python.tar.gz** ，
	- 取出 **cifar-10-batches-py文件夹** ，
	- 删除 **cifar-10-python文件夹**

## 1.2 使用
```python
import torchvision  
  
trian_set = torchvision.datasets.CIFAR10(root="./dataset", train=True)  
test_set = torchvision.datasets.CIFAR10(root="./dataset", train=False)  
  
print(test_set[0])      # <PIL.Image.Image size=32x32>  
print(test_set.classes)  
  
img, target = test_set[0]  
print(img)     # <PIL.Image.Image size=32x32>  
print(target)  # 3
print(test_set.classes[target])  # cat
img.show()
```

# 二. Dataset 结合 Transform
```python
import torchvision  
from torch.utils.tensorboard import SummaryWriter  
  
from torchvision.transforms import transforms  
dataset_transform = transforms.Compose([transforms.ToTensor()])  
  
trian_set = torchvision.datasets.CIFAR10(root="./dataset", train=True, transform=dataset_transform)  
test_set = torchvision.datasets.CIFAR10(root="./dataset", train=False, transform=dataset_transform)  
  
writer = SummaryWriter("logs")  
for i in range(10):  
    img, target = trian_set[i]  
    writer.add_image("test_set_image", img, i)  
  
writer.close()
```
