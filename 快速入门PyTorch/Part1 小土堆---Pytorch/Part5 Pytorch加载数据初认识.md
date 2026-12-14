**Dataset**：提供一种方式去获取数据及其 label[^1]
	- 如何获取每一个数据及其label
	- 告诉我们总共有多少的数据
**Dataloader**：为后面的网络提供不同的数据形式

# 一. 基本使用
## 1.1 安装 cv2 安装包
- 打开 **Termial**
	- 输入 `conda install opencv-python`
	- 输入 `pip install opencv-python`[^2]

## 1.2 使用 PIL (Python Image Library)包
- 输入 `from PIL import Image`[^3]

## 1.3 基本使用
```python
from torch.utils.data import Dataset
import cv2
import os ##operating system

class MyDataset(Dataset):
	def __init__(self, root_dir, label_dir):
		self.root_dir = root_dir  
		self.label_dir = label_dir  
		self.path = os.path.join(self.root_dir, self.label_dir)
		self.img_path = os.listdir(self.path)
		
	def __getitem__(self, index): ##self index
		img_name = self.img_path[index]
		img_item_path = os.path.join(self.root_dir, self.label_dir, img_name)
		img = Image.open(img_item_path)
		label = self.label_dir
		return img, label
	
	def __len__(self):  
	    return len(self.img_path)
	    
rootdir = "E:\\code\\python\\learn_pytorch\\dataset\\train"  
labeldir = "ants_image"  
  
ants_label_dir = "ants_image"  
ant_dataset = MyData(root_dir, ants_label_dir)  
  
bees_label_dir = "bees_image"  
bees_dataset = MyData(root_dir, bees_label_dir)

train_dataset = ant_dataset + bees_dataset
```

## 1.4
### 1.4.1**Python Console**
```python
img_path = 
"E:\\code\\python\\learn_pytorch\\dataset\\train\\ants_image\\0013035.jpg"
##记得双 \\ 来转译
img = Image.open(img_path)
img.show() ##打开图片
dir_path = "dataset/train/ants_image"
import os
img_path_list = os.listdir(dir_path)

root_dir = "dataset/train"
label_dir = "ants"
path = os.path.join(root_dir, label_dir) ##将两个路径拼接起来
```

### 1.4.2**Python Console**
```python
from torch.utils.data import Dataset
import cv2
import os 
class MyDataset(Dataset):
	def __init__(self, root_dir, label_dir):
		self.root_dir = root_dir  
		self.label_dir = label_dir  
		self.path = os.path.join(self.root_dir, self.label_dir)
		self.img_path = os.listdir(self.path)
		
	def __getitem__(self, index): ##self index
		img_name = self.img_path[index]
		img_item_path = os.path.join(self.root_dir, self.label_dir, img_name)
		img = Image.open(img_item_path)
		label = self.label_dir
		return img, label
	
	def __len__(self):  
	    return len(self.img_path)
	    
rootdir = "E:\\code\\python\\learn_pytorch\\dataset\\train"  
labeldir = "ants_image"  
ant_dataset = MyData(rootdir, labeldir)

ant_dataset[0]
img.show()
```

### 1.4.3**Python Console**
```python
from torch.utils.data import Dataset
import cv2
import os 
class MyDataset(Dataset):
	def __init__(self, root_dir, label_dir):
		self.root_dir = root_dir  
		self.label_dir = label_dir  
		self.path = os.path.join(self.root_dir, self.label_dir)
		self.img_path = os.listdir(self.path)
		
	def __getitem__(self, index): ##self index
		img_name = self.img_path[index]
		img_item_path = os.path.join(self.root_dir, self.label_dir, img_name)
		img = Image.open(img_item_path)
		label = self.label_dir
		return img, label
	
	def __len__(self):  
	    return len(self.img_path)
	    
rootdir = "E:\\code\\python\\learn_pytorch\\dataset\\train"  
labeldir = "ants_image"  
ants_label_dir = "ants_image"  
ant_dataset = MyData(root_dir, ants_label_dir)  
  
bees_label_dir = "bees_image"  
bees_dataset = MyData(root_dir, bees_label_dir)

train_dataset = ant_dataset + bees_dataset

img, label = train_dataset[123]
img.show()

img, label = train_dataset[124]
img.show()
```

## 1.5 将数据集 label 保存在 \*.txt 文件中
```python
import os

root_dir = '练手数据集/train'
target_dir = 'ants_image'
img_path = os.listdir(os.path.join(root_dir, target_dir))
label = target_dir.split('_')[0]
out_dir = 'ants_label'

for i in img_path:
    file_name = i.split('.jpg')[0]
    
    with open(os.path.join(root_dir, out_dir,"{}.txt".format(file_name)),'w') as f:
    
        f.write(label)
```

[^1]: **label**：数据集一般是excel表，label就是列头，比如“成本”，“预测值”，“真实值”

[^2]:[[OpenCV]]

[^3]: **PIL**：[[PIL]]
