> 输入 --- PIL       --- Image.open()
> 输出 --- Tensor  --- ToTensor()
> 作用 --- narrays --- cv.imread()

# 一.  Python 中 \_\_call\_\_() 方法的用法
- Ctrl + P 查看是否需要参数
## 1.1 \_\_call\_\_()  和 \_\_init\_\_() 
- **\_\_init\_\_()**: 实例化的时候被调用，只执行1次 (造对象)
- **\_\_call\_\_()**: 对象像函数一样被调用时触发 (对象(), 用对象干活)
```python
class Person:
	def __init__(self, first_name)
		self.first_name = first_name
	def __call__(self, name):
		print("__call__" + "hello" + name)
		
	def hello(self, name):
		print("hello" + name)
		
p = Person("AHU") # 调用__init__()
p("ZhangSan") # 调用 __call__()
p.hello("LiSi") # 调用 hello()
```

## 1.2 ToTensor 的 \_\_call\_\_() 
```python
from PIL import Image  
from torchvision import transforms  
from torch.utils.tensorboard import SummaryWriter  
  
img = Image.open("dataset/image/pytorch.png")  
#print(img)  #<PIL.PngImagePlugin.PngImageFile image size=689x402>  
  
writer = SummaryWriter("logs")  
  
trans_ToTensor = transforms.ToTensor()  
img_tensor = trans_ToTensor(img)  
#print(type(img_tensor))     #<class 'torch.Tensor'>  
  
writer.add_image("image", img_tensor, 0)  
writer.close()
```

# 二. Normalize (归一化) 的使用

- 归一化的目的就是为了让不同的特征在数值上保持一致，避免某些特征对模型的影响过大，从而更好地学习到数据中的模式和关系

> Formula: output[channel] = (input[channel] - mean[channel]) / std[channel])

```python
from PIL import Image  
from torchvision import transforms  
from torch.utils.tensorboard import SummaryWriter  
  
writer = SummaryWriter("logs")  
img = Image.open("dataset/image/Pytorch_test.png")  
#print(img)  #<PIL.PngImagePlugin.PngImageFile image size=689x402>  
  
# ToTensor  
trans_ToTensor = transforms.ToTensor()  
img_tensor = trans_ToTensor(img)  
#print(type(img_tensor))     #<class 'torch.Tensor'>  
  
writer.add_image("image", img_tensor, 0)  
  
# Normalize  
"""
 Formula: 
 output[channel] = (input[channel] - mean[channel]) / std[channel] 
"""  
print(img_tensor[0][0][0])  # z-score标准化，这里的[0][0][0]分别表示通道数、高度、宽度  
  
trans_norm = transforms.Normalize(mean=[0.5, 0.5, 0.5], std=[0.5, 0.5, 0.5])  
img_norm = trans_norm(img_tensor)  
print(img_norm[0][0][0])  
  
writer.add_image("Normalize", img_norm, 0)  
  
writer.close()
```
