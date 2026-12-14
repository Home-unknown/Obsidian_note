### 1.1.1 transforms 该如何使用 (python)
```python
from PIL import Image  
from torchvision.transforms import transforms  

img_path = "dataset/data/train/ants_image/0013035.jpg"  
img = Image.open(img_path)  
  
tensor_trans = transforms.ToTensor()  
tensor_img = tensor_trans(img)       
```

### 1.1.2 为什么我们需要 tensor 数据类型 
```python		

```

# 一. OpenCV 的使用
## Python Console
```python
from PIL import Image  
from torchvision.transforms import transforms  

"""
Python中导入OpenCV的名字叫: cv2    
"""
import cv2 


img_path = "dataset/data/train/ants_image/0013035.jpg"  
img = Image.open(img_path)  
  
tensor_trans = transforms.ToTensor()  
tensor_img = tensor_trans(img)


cv_img = cv2.imread(img_path) #image_read
#print(type(cv_img)) #cv2 的数据类型是 numpy
```

# 二. PyCharm
## 2.1 PyCharm
```python
from PIL import Image  
from torchvision.transforms import transforms  
import cv2 
from torch.utils.tensorboard import SummaryWriter

img_path = "dataset/data/train/ants_image/0013035.jpg"  
img = Image.open(img_path)  

writer = SummaryWriter("logs")

tensor_trans = transforms.ToTensor()  
tensor_img = tensor_trans(img)

writer.add_img("Tensor_img", tensor_img, 0)
writer.close()
```

- 接着打开 **Terminal**
- 输入 `tensorboard --logdir=logs` 

