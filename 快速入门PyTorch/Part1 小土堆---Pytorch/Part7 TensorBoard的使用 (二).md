# 一. add_image() 函数
```python
image_path = "E:\\code\\python\\learn_pytorch\\dataset\\data\\train\\ants_image\\0013035.jpg"
from PIL import Image
img = Image.open(image_path)

print(type(img))
```

# 二. 利用 Opencv 读取图片，获得numpy型图片数据

- 在 **Terminal** 输入：`pip install opencv-python`
- [[Part9 Transforms 的使用 (二)#一. OpenCV 的使用]]

# 三. 利用 numpy.array()，对PIL图片进行转换

## 3.1 Python Console
```python
import numpy as np
img_array = np.array(img)

print(type(img))
```

# 四. 使用
## 4.1 基本使用
- 先注释下方路径，步长改为 1 ；再注释上方路径，步长改为 2  
```python
from torch.utils.tensorboard import SummaryWriter  
import numpy as np  
from PIL import Image  
writer = SummaryWriter("logs")  
  
#image_path = "E:\\code\\python\\learn_pytorch\\dataset\\data\\train\\ants_image\\0013035.jpg"  
image_path = "E:\\code\\python\\learn_pytorch\\dataset\\data\\train\\ants_image\\5650366_e22b7e1065.jpg"  
img_PIL = Image.open(image_path)  
img_array = np.array(img_PIL)  
print(img_array.shape)  
  
writer.add_image("test", img_array, 2, dataformats='HWC')  
#global_step: 是一个"步骤计数器"，0通常代表初始状态或第0次记录  
#dataformats='HWC': 是指按照 H W C 的方式读取数据  
  
# y = 2x  
for i in range(100):  
	writer.add_scalar("y = 2x", 3*i, i)
#scalar_value -> x轴     global_step -> y轴  
  
writer.close()
```

`dataformats='HWC'`[^1]

## 4.2 分开显示
- 只是将 add_image()函数中："test"改为"train"，可以实现分开显示
```python
image_path = "E:\\code\\python\\learn_pytorch\\dataset\\data\\train\\ants_image\\0013035.jpg"  

img_PIL = Image.open(image_path)  
img_array = np.array(img_PIL)  
print(img_array.shape)  

writer.add_image("test", img_array, 1, dataformats='HWC')  

""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""
#我是分割线
""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""""

image_path = "E:\\code\\python\\learn_pytorch\\dataset\\data\\train\\bees_image\\16838648_415acd9e3f.jpg"  

img_PIL = Image.open(image_path)  
img_array = np.array(img_PIL)  
print(img_array.shape)  

writer.add_image("train", img_array, 1, dataformats='HWC')  
```

[^1]:Add image data to summary.  
	Note that this requires the ``pillow`` package.  
	
	Args:  
    tag (str): Data identifier    img_tensor (torch.Tensor, numpy.ndarray, or string/blobname): Image data    global_step (int): Global step value to record    walltime (float): Optional override default walltime (time.time())      seconds after epoch of event    dataformats (str): Image data format specification of the form      CHW, HWC, HW, WH, etc.Shape:  
    img_tensor: Default is :math:`(3, H, W)`. 
    You can use ``torchvision.utils.make_grid()`` to    convert a batch of tensor into 3xHxW format or call ``add_images`` and let us do the job.    Tensor with :math:`(1, H, W)`, :math:`(H, W)`, :math:`(H, W, 3)` is also suitable as long as    corresponding ``dataformats`` argument is passed, e.g. ``CHW``, ``HWC``, ``HW``.  
    
	Examples::  
    from torch.utils.tensorboard import SummaryWriter    import numpy as np    img = np.zeros((3, 100, 100))    img[0] = np.arange(0, 10000).reshape(100, 100) / 10000    img[1] = 1 - np.arange(0, 10000).reshape(100, 100) / 10000  
    img_HWC = np.zeros((100, 100, 3))    img_HWC[:, :, 0] = np.arange(0, 10000).reshape(100, 100) / 10000    img_HWC[:, :, 1] = 1 - np.arange(0, 10000).reshape(100, 100) / 10000
 