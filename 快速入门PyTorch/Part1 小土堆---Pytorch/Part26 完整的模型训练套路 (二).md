- 数据集分成3部分：
	- **训练集 (train_dataset)** 训练神将网络，
	- **验证集 (validation_dataset)** 用来查看网络效果，修改参数等
	- **测试集 (test_dataset)** 是最后一步，用来看网络怎么样

# 一. 简单使用
## 1. 部分前提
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
```

## 2. 加上 "测试数据集"
```python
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
		  
		#加上判断，避免无用信息
        if total_train_step % 100 == 0:  
            print("训练次数: {}， loss: {}"
            .format(total_train_step, loss.item())) #使用item输出标量  
  
    # 测试步骤开始  
    total_test_loss = 0  
    with torch.no_grad():  
        for data in test_loader:  
            imgs, targets = data  
            outputs = home_unknown(imgs)  
            loss = loss_func(outputs, targets)  
            total_test_loss += loss.item()  
    print("整体测试集上的Loss: {}".format(total_test_loss))
```

## 3. 加上 "TensorBoard"
- **terminal**：
	- **深色线**：平滑处理；
	- **浅色线**：真实曲线

```python
writer = SummaryWriter(log_dir='./logs')  

for i in range(epoch):  
    print("-----------第 {} 训练开始----------".format(i+1))  
  
    #训练步骤开始  
    for data in data_loader:  
        imgs, targets = data  
        outputs = home_unknown(imgs)  
        loss = loss_func(outputs, targets)  
  
        my_optimizer.zero_grad()  
        loss.backward()  
        my_optimizer.step()  
  
        total_train_step += 1  
  
        if total_train_step % 100 == 0:  
            print("训练次数: {}， loss: {}"
            .format(total_train_step, loss.item()))
            
            writer.add_scalar('train_loss', loss.item(), total_train_step)  
  
    # 测试步骤开始  
    total_test_loss = 0  
    with torch.no_grad():  
        for data in test_loader:  
            imgs, targets = data  
            outputs = home_unknown(imgs)  
            loss = loss_func(outputs, targets)  
            total_test_loss += loss.item()  
    print("整体测试集上的Loss: {}".format(total_test_loss))  
    
    writer.add_scalar('test_loss', total_test_loss, total_test_step)  
    total_test_loss += 1  
  
writer.close()
```

## 4. 加上保存模型
- 加上 **\*.format()** 用于区分
	-  `torch.save(home_unknown, './model/home_unknown_{}.pth'.format(i))`

```python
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
    with torch.no_grad():  
        for data in test_loader:  
            imgs, targets = data  
            outputs = home_unknown(imgs)  
            loss = loss_func(outputs, targets)  
            total_test_loss += loss.item()  
    print("整体测试集上的Loss: {}".format(total_test_loss))  
    writer.add_scalar('test_loss', total_test_loss, total_test_step)  
    total_test_loss += 1  
  
    torch.save(home_unknown, './model/home_unknown_{}.pth'.format(i))  
    print("模型已保存")  
  
writer.close()
```

# 二. 交叉数据集 (分类问题)
- **ACC (Accuracy)**：准确率 ---> $ACC = \frac{\text{预测正确样本数量}}{\text{总样本数量}}$
- **\*.argmax()**:
	- argmax = 0 -> 列读取  
	- argmax = 1 -> 行读取  
	- argmax里面的参数x可以理解为“把第x个维度压缩成1”。
		- (e.g.) 比如一个2行2列的tensor，第0维就是“行”；所以把行压成1，也就是压成一个1行2列的tensor；所以要去“每一列的最大值”

```python
Boardwriter = SummaryWriter(log_dir='./logs')  
  
for i in range(epoch):  
    print("-----------第 {} 训练开始----------".format(i+1))  
  
    for data in data_loader:  
        imgs, targets = data  
        outputs = home_unknown(imgs)  
        loss = loss_func(outputs, targets)  
  
        my_optimizer.zero_grad()  
        loss.backward()  
        my_optimizer.step()  
  
        total_train_step += 1  
  
        if total_train_step % 100 == 0:  
            print("训练次数: {}， loss: {}"
            .format(total_train_step, loss.item())) 
            
            writer.add_scalar('train_loss', loss.item(), total_train_step)  
  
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
    print("模型已保存")  
  
writer.close()
```
