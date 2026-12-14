# 一. 
## 1. model.py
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

if __name__ == '__main__':  
    my_net = Net()  
    my_input = torch.ones((64, 3, 32, 32))  
    my_output = my_net(my_input)  
    print(my_output.shape) #torch.Size([64, 10])
```

## 2. test.py
```python
import torch  
import torchvision  
from torch.utils.tensorboard import SummaryWriter  
  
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
  
#添加 TensorBoard
writer = SummaryWriter(log_dir='./logs')  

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
  
        if total_train_step % 100 == 0:  
            print("训练次数: {}， loss: {}".format(total_train_step, loss.item())) #使用item输出标量  
            writer.add_scalar('train_loss', loss.item(), total_train_step)  
  
    # 测试步骤开始  
    total_test_loss = 0  
    total_accuracy = 0  
    with torch.no_grad():  
        for data in test_loader:  
            imgs, targets = data  
            outputs = home_unknown(imgs)  
            loss = loss_func(outputs, targets)  
            total_test_loss += loss.item()  
  
            accuracy = (outputs.argmax(1) == targets).sum()  
            total_accuracy += accuracy.item()  
  
    print("整体测试集上的Loss: {}".format(total_test_loss))  
    print("整体测试集上的正确率:{}".format(total_accuracy/test_data_size))  
    writer.add_scalar('test_loss', total_test_loss, total_test_step)  
    writer.add_scalar('test_accuracy', total_accuracy/test_data_size, total_test_step)  
    
    total_test_loss += 1  
  
    torch.save(home_unknown, './model/home_unknown_{}.pth'.format(i))  
    print("模型已保存")  
  
writer.close()
```

# 二. 注意

- **\*.train()**:
	- [Pytorch 文档 -> train](https://docs.pytorch.org/docs/2.14/generated/torch.nn.Module.html#torch.nn.Module.train)
	- > This has an effect only on certain modules. See the documentation of particular modules for details of their behaviors in training/evaluation mode, i.e., whether they are affected, e.g. `Dropout`, `BatchNorm`, etc.

- **\*.eval()**:
	- [Pytorch 文档 -> eval](https://docs.pytorch.org/docs/2.14/generated/torch.nn.Module.html#torch.nn.Module.eval)
	- > This has an effect only on certain modules.......


> [!NOTE] 基本搭建步骤
> 搭建网模型，准备数据集，dataloader加载数据集，创建网络模型实例，定义损失函数，定义优化器，定义必要的一些参数，训练模型、测试模型、保存模型，计算测试准确率，用tensorboard来可视化


# 三. 网络
```python
import torch  
import torchvision  
from torch.utils.tensorboard import SummaryWriter  
  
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
  
#添加 TensorBoardwriter = SummaryWriter(log_dir='./logs')  
  
#数据集分成3部分，  
# 训练集训练神将网络，  
# 验证集用来查看网络效果，修改参数等，  
# 测试集是最后一步，用来看网络怎么样  
for i in range(epoch):  
    print("-----------第 {} 训练开始----------".format(i+1))  
  
    #训练步骤开始  
    """
    开始训练
    """home_unknown.train()  
    
    for data in data_loader:  
        #安全顺序为：梯度清零 - 前向传播 - 损失计算 - 反向传播 - 参数更新 - 误差累积  
        imgs, targets = data  
        outputs = home_unknown(imgs)  
        loss = loss_func(outputs, targets)  
  
        #优化器优化模型  
        my_optimizer.zero_grad()  
        loss.backward()  
        my_optimizer.step()  
  
        total_train_step += 1  
  
        if total_train_step % 100 == 0:  
            print("训练次数: {}， loss: {}".format(total_train_step, loss.item())) #使用item输出标量  
            writer.add_scalar('train_loss', loss.item(), total_train_step)  
  
    # 测试步骤开始  
    """
    开始测试
    """ home_unknown.eval()  
    
    total_test_loss = 0  
    total_accuracy = 0  
    with torch.no_grad():  
        for data in test_loader:  
            imgs, targets = data  
            outputs = home_unknown(imgs)  
            loss = loss_func(outputs, targets)  
            total_test_loss += loss.item()  
  
            # argmax = 0 列读取  
            # argmax = 1 行读取  
            accuracy = (outputs.argmax(1) == targets).sum()  
            total_accuracy += accuracy.item()  
  
    print("整体测试集上的Loss: {}".format(total_test_loss))  
    print("整体测试集上的正确率:{}".format(total_accuracy/test_data_size))  
    writer.add_scalar('test_loss', total_test_loss, total_test_step)  
    writer.add_scalar('test_accuracy', total_accuracy/test_data_size, total_test_step)  
    total_test_loss += 1  
  
    torch.save(home_unknown, './model/home_unknown_{}.pth'.format(i))  
    #torch.save(home_unknown.state_dict(), './model/home_unknown.pth')  
  
    print("模型已保存")  
  
writer.close()
```



