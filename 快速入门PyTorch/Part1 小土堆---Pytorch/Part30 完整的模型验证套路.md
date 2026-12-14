- (**Demo**)
	- 利用已经训练好的模型，然后给它提供输入

## 简单模型
- [[home_unknown_99.pth]] (正确率：60%)

## 图片格式
>png格式是 4 通道，除了RGB三通道外，还有一个透明度通道  
>调用 **image = image.convert('RGB')** 保留其颜色通道，如果本来就是三通道则不变  
>加上这一步之后，可以适应不同png，jpg等格式文件  
>不同截图软件保存格式略有不同 

## 设备调用
```
model = torch.load
("home_unknown_99.pth", weights_only=False, map_location=device)
```
>图片加载的位置，和模型训练的位置要相同。都是CPU或者GPU  
>**map_location = 'CPU'**  
>**map_location = 'GPU'**  
>将数据映射到指定设备  

## CFAR10
```
classes = {
    0: 'airplane',
    1: 'automobile',
    2: 'bird',
    3: 'cat',
    4: 'deer',
    5: 'dog',
    6: 'frog',
    7: 'horse',
    8: 'ship',
    9: 'truck'
}
```

# 完整代码

[[plane.png]]

```python
import torch  
import torchvision  
from PIL import Image  
  
image_path = "dataset/image/plane.png"  
  
image = Image.open(image_path)  
print(image) #PIL  
  
#png格式是 4 通道，除了RGB三通道外，还有一个透明度通道  
#调用 image = image.convert('RGB') 保留其颜色通道，如果本来就是三通道则不变  
#加上这一步之后，可以适应不同png，jpg等格式文件  
#不同截图软件保存格式略有不同  
image = image.convert("RGB")  
  
transform = torchvision.transforms.Compose([torchvision.transforms.Resize((32, 32)), torchvision.transforms.ToTensor()])  
  
image = transform(image)  
print(image.shape) #torch.Size([3, 32, 32])  
  
class Net(torch.nn.Module):  
    def __init__(self):  
        super(Net, self).__init__()  
        self.model = torch.nn.Sequential(  
            torch.nn.Conv2d(3, 32, kernel_size=5, stride=1, padding=2),  
            torch.nn.MaxPool2d(kernel_size=5, stride=2),  
            torch.nn.Conv2d(32, 32, kernel_size=5, stride=1, padding=2),  
            torch.nn.MaxPool2d(kernel_size=5, stride=2),  
            torch.nn.Conv2d(32, 64, kernel_size=5, stride=1, padding=2),  
            torch.nn.MaxPool2d(kernel_size=5, stride=2),  
            torch.nn.Flatten(),  
            torch.nn.Linear(in_features=64 * 4 * 4, out_features=64),  
            torch.nn.Linear(in_features=64, out_features=10),  
        )  
  
    def forward(self, x):  
        x = self.model(x)  
        return x  
  
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")  
  
#图片加载的位置，和模型训练的位置要相同。都是CPU或者GPU  
#map_location = 'CPU'  
#map_location = 'GPU'  
#将数据映射到指定设备  
model = torch.load("home_unknown_99.pth", weights_only=False, map_location=device)  
print(model)  
  
image = torch.reshape(image, (1 ,3, 32, 32))  
image = image.to(device)  
  
model.eval()  
  
with torch.no_grad():  
    my_output = model(image)  
    print(my_output)  
  
print(my_output.argmax(1))
```