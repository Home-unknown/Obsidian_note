## DataLoader 文档
- [Pytorch官网](https://pytorch.org/) 
	- Docs栏
		- DataLoader

- **dataset**: 选定指定数据集  
- **batch_size=4**: 每4个数据集进行一次打包  
- **drop_last**: 最后一次只有 16 张图片，如果是 True ，最后一次数据将会舍去  
- **shuffle**: 第一次循环完，第二次是否随机 True是随机，默认 False  

```python
import torchvision  
from torch.utils.data import DataLoader  
from torch.utils.tensorboard import SummaryWriter  
  
test_data = torchvision.datasets.CIFAR10("./dataset", train=False, transform=torchvision.transforms.ToTensor())  
  
test_loader = DataLoader(dataset=test_data, batch_size=64, shuffle=True, num_workers=0,drop_last=True)  

img, target = test_data[0]  
writer = SummaryWriter("dataloader")  
  
for epoch in range(2):  # epoch 轮次  
    step = 0  
	
    for data in test_loader:  
        imgs, targets = data  
        writer.add_images("Epoch: {}".format(epoch), imgs, step) 
		#[注]: add_image 后面有 s        step += 1  
  
writer.close()
```

