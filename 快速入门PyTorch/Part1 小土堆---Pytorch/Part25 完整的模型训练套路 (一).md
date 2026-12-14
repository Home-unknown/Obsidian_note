 - 一般将模型单独放在一个文件夹里

## model.py
- **if \_\_name\_\_ == 'main'**: 下的代码只有在文件作为脚本直接执行时才会被执行，
而该py脚本 import 到其他脚本中时，if\_\_name\_\_\==.....后的代码不会被执行。  
```python
import torch  
  
#搭建神经网络  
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
            torch.nn.Linear(in_features=64 * 1 * 1, out_features=64),  
            torch.nn.Linear(in_features=64, out_features=10),  
        )  
  
    def forward(self, x):  
        x = self.model(x)  
        return x  
  
#if __name__ == 'main': 下的代码只有在文件作为脚本直接执行时才会被执行，  
#而该py脚本 import 到其他脚本中时，if__name__==.....后的代码不会被执行。  
if __name__ == '__main__':  
    my_net = Net()  
    my_input = torch.ones((64, 3, 32, 32))  
    my_output = my_net(my_input)  
    print(my_output.shape) #torch.Size([64, 10])
```

## test.py
- **安全顺序为**：梯度清零 - 前向传播 - 损失计算 - 反向传播 - 参数更新 - 误差累积 
- **\*.item()**：使用item输出标量
```python
import torch  
import torchvision  
from model import Net  
  
#PIL (CFAR10) -> Tensor  
train_data = torchvision.datasets.CIFAR10(root='./dataset', train=True, download=False, transform=torchvision.transforms.ToTensor()) 
 
test_data = torchvision.datasets.CIFAR10(root='./dataset', train=False, download=False, transform=torchvision.transforms.ToTensor())  
  
train_data_size = len(train_data) #length 长度  
test_data_size = len(test_data)  
  
print("训练数据集的长度为：{}".format(train_data_size))  
print("测试数据集的长度为：{}".format(test_data_size))  
  
#利用 DataLoader 来加载数据集  
data_loader = torch.utils.data.DataLoader(train_data, batch_size=64, shuffle=True)  
test_loader = torch.utils.data.DataLoader(test_data, batch_size=64, shuffle=True)  
  
#创建网络模型  
home_unknown = Net()  
  
#创建损失函数  
loss_func = torch.nn.CrossEntropyLoss()  
  
#优化器  
learning_rate = 0.001  
my_optimizer = torch.optim.SGD(home_unknown.parameters(), learning_rate)  
  
#设置训练网络的一些参数  
#记录训练的次数  
total_train_step = 0  
  
#记录测试的次数  
total_test_step = 0  
  
#记录训练的轮数  
epoch = 10  
  
for i in range(epoch):  
    print("-----------第 {} 训练开始----------".format(i+1))  
  
    #训练步骤开始  
    for data in data_loader:  
#安全顺序为：梯度清零 - 前向传播 - 损失计算 - 反向传播 - 参数更新 - 误差累积  
        imgs, targets = data  
        outputs = home_unknown(imgs)  
        loss = loss_func(outputs, targets)  
  
        my_optimizer.zero_grad()  
        loss.backward()  
        my_optimizer.step()  
  
        total_train_step += 1  
        print("训练次数: {}， loss: {}"
        .format(total_train_step, loss.item())) #使用item输出标量
```