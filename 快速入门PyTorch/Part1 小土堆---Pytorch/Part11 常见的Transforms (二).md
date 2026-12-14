# 一. Resize() 的使用
- 改变图片的高和宽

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
  
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""  
  
# Resize -> PIL Image  
#print(img.size)           # (896, 1184)  
trans_resize = transforms.Resize((512, 512))     # 参数传 "元组"  
img_resize = trans_resize(img)  
# print(img_resize)        # <PIL.Image.Image image size=512x512>  
  
# PIL (img_resize) -> Tensor (img_tensor_resize)  
img_tensor_resize = trans_ToTensor(img_resize)   
# print(type(img_tensor_resize))        # <class 'torch.Tensor'>  
  
writer.add_image("Resize", img_tensor_resize, 0)  
  
writer.close()
```

- 接着打开 **Terminal**
- 输入 `tensorboard --logdir=logs` 

# 二. Compose - Resize() 

## 2.1 Compose() 用法
### 2.1.1 语法
- Compose() 中的参数需要的是一个 **列表**
- 在Python中，列表的表达形式为 \[data1,  data2,  .....]
- 在Compose中，数据需要的是 transforms数据类型，
	- 所以得到：**Compose(\[transforms参数1,  transforms参数2,   ......])**

### 2.1.2 语法原理
- 将多个transforms变换组合在一起，并按照顺序执行它们
- 在Compose第一个参数输入transforms的函数列表，然后Compose会依次执行这个列表中的所有变换

## 2.2 使用

- 进行等比缩放   (改变最长边和最小边的比值)

```python
from PIL import Image  
from torchvision import transforms  
from torch.utils.tensorboard import SummaryWriter  
  
writer = SummaryWriter("logs")  
img = Image.open("dataset/image/Pytorch_test.png")  
print(img)  #<PIL.PngImagePlugin.PngImageFile image size=689x402>  
  
""" ToTensor """  
trans_ToTensor = transforms.ToTensor()  
img_tensor = trans_ToTensor(img)  
print(type(img_tensor))     #<class 'torch.Tensor'>  
  
writer.add_image("image", img_tensor, 0)  

""" Compose - Resize """  
Trans_resize_2 = transforms.Resize((512, 512))  
trans_compose = transforms.Compose([Trans_resize_2, transforms.ToTensor()])  # 参数传 "列表"  
  
# PIL (trans_compose) -> PIL -> Tensor (img_compose_resize)  
img_compose_resize = trans_compose(img)  
print(type(img_compose_resize))         # <class 'torch.Tensor'>  
  
writer.add_image("Compose_Resize", img_compose_resize, 0)
```

- 接着打开 **Terminal**
- 输入 `tensorboard --logdir=logs` 

# 三. Normalize() 和 Resize()

|                | Resize()                 | Normalize()              |
| -------------- | ------------------------ | ------------------------ |
| **作用**       | 修改图像**分辨率(高宽)** | 修改**像素数值**         |
| **输入**       | PIL图片(ToTensor之前)[^1]    | Tensor张量(ToTensor之后) |
| **张量/Shape** | 发生变化                 | shape完全不变            |
| **像素值域**   | 不变                     | 发生缩放偏移             |

- 建议顺序：**ToTensor() -> Resize() -> Normalize()**

[^1]: Resize() 现在也支持输入Tensor数据类型

# 四. RandomCrop 的使用
```python
from PIL import Image  
from torchvision import transforms  
from torch.utils.tensorboard import SummaryWriter  
  
writer = SummaryWriter("logs")  
img = Image.open("dataset/image/Pytorch_test.png")  
print(img)  #<PIL.PngImagePlugin.PngImageFile image size=689x402>  
  
""" ToTensor """  
trans_ToTensor = transforms.ToTensor()  
img_tensor = trans_ToTensor(img)  
print(type(img_tensor))     #<class 'torch.Tensor'>  
  
writer.add_image("image", img_tensor, 0)  

""" RandomCrop """  
trans_random = transforms.RandomCrop((512, 512))  
trans_compose_2 = transforms.Compose([trans_random, transforms.ToTensor()])  
for i in range(1, 10):  
    img_compose_2 = trans_compose_2(img)  
    writer.add_image("RandomCrop", img_compose_2, i)  
  
writer.close()
```

