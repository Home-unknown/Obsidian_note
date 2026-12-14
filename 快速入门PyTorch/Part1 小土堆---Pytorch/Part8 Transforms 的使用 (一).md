# 一. PyCharm Structure (结构窗口)
- 左上角 图标
- 视图 -> 工具窗口 -> structure
- Alt + 7

# 二. Transforms 的结构及用法

## 1.1 结构及用法
- transforms.py 工具箱
	- ToTensor() 
	- resize ()

- python 的用法 -> tensor
- 通过 Transforms.ToTensor 去看两个问题
	1. transforms 该如何使用 (python)
	2. 为什么我们需要 tensor 数据类型

```python
from PIL import Image  
from torchvision.transforms import transforms  
  
# 绝对路径 E:\\code\\python\\learn_pytorch\\dataset\\data\\train\\ants_image\\0013035.jpg
# 相对路径 dataset//data//train//ants_image//0013035.jpg

img_path = "dataset/data/train/ants_image/0013035.jpg"  
img = Image.open(img_path)  #Image库
  
#open(img_path).show()  
#print(type(img))  
```

### 1.1.1 transforms 该如何使用 (python)
```python
tensor_trans = transforms.ToTensor()  
tensor_img = tensor_trans(img)  #ctrl + P -> 查看函数缺少的参数
  
#print(type(tensor_img))
```

![[Transform.png]]

### 1.1.2 为什么我们需要 tensor 数据类型 
```python

```