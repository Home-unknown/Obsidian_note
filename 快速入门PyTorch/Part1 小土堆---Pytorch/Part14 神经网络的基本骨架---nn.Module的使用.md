## DataLoader 文档
- [Pytorch官网](https://pytorch.org/) 
	- Docs栏
		- torch.nn (Neural Network)

# 一. Container* -> Module

> **Module (模块)**: Base class for ==all== neural network modules.
```python
import torch.nn as.nn
import torch.nn.functional as F

class Model(nn.Module): # nn.Module 父类继承
	def __init__(self):
		super(Model, self).__init__()
		self.conv1 = nn.Conv2d(1, 20, 5)
		self.conv2 = nn.Conv2d(20, 20, 5)
		
	def forward(self, x):
		x = F.relu(self.conv1(x)) # relu 激活函数
		return F.relu(self.conv2(x))
```

- 输入: x
	- 卷积 conv1(x)
	- 非线性 relu()
	- 卷积 conv2(x)
	- 非线性 relu()
- 输出: return

# 二. 使用
- 不要用 Python 内置的 **input** 和 **output** 做变量名
- `x = torch.tensor(1.0)` 小写tensor可以直接传**单个数值**
- `x = torch.Tensor([Sequence])` 大写Tensor需要传入**序列(列表/元组)**

```python
import torch  
from torch import nn  
  
  
class Net(nn.Module):  
    def __init__(self):  
        super().__init__()  
  
    def forward(self, my_input):  
        my_output = my_input + 1  
        return my_output  
  
My_Net = Net()  
x = torch.tensor(1.0)  
My_Value = My_Net(x)  
print(My_Value)
```