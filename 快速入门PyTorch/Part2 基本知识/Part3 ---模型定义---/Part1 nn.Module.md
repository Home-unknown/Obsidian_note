# 一.  简介
PyTorch 中的 nn.Module 是一个“万能积木底板”，可以在上面搭各种层，如全连接层、卷积层等（ nn 是 “ Neural Network 神经网络 ” 的缩写 ）

nn.Module 自带
“自动管理参数”、“处理设备转移（CPU/GPU）”、“支持训练模式切换”等“基础通用功能”

因此所有神经网络模型都必须 **继承 nn.Module**

只需要手动实现两个方法：

## 1. \_\_init\_\_：定义网络中的“层”（定义“层”）
如全连接层、卷积层等

## 2. forward：（定义“数据流向”）
定义数据如何“经过这些层”得到输出

## 3. 通用格式如下：

```python
import torch.nn as nn

class MyModel(nn.Module):   # 继承 nn.Module
    def __init__(self):
        super().__init__()  # 初始化 "父类"
        pass
 
    def forward(self, x):
        pass
```

  
# 二. 实例讲解：
干说没感觉，用示例进行学习，以下为“从易到难”的实际示例

## 1. 最简单的线性模型（单层）
```python
import torch
import torch.nn as nn

# 定义一个线性回归模型：y = w*x + b
class LinearModel(nn.Module):

    # 定义“层”
    def __init__(self):
        super().__init__()             # 标准的调用父类初始化，初始化内部状态

        # nn.Linear(in_features, out_features)
        # 就是一个“线性层（全连接层）”
        # 含两个可训练参数：权重矩阵 weight 和 偏置向量 bias
        # in_features=1，out_features=1，输入1维，输出1维
        self.linear = nn.Linear(1, 1)  

    # 定义“数据流向”，描述输入 x 后，如何经过各个层，最终得到输出
    def forward(self, x):

        # 最简单的线性层
        # x 进来则传给 self.linear ，得到输出
        out = self.linear(x)
        return out

# 实例化一个模型，然后可以进行训练、推理等
model = LinearModel()
x = torch.tensor([[1.0], [2.0]])
y = model(x)          # 自动调用 forward
print(y)              # 输出两个预测值
```

## 2. 带激活函数的多层模型（非线性）
**网络结构：**
线性层（全连接层）-> ReLU 激活函数 -> 线性层

```python
import torch
import torch.nn as nn

class TwoLayerNet(nn.Module):

     # 定义“层”
     # 需要传入的三个参数：输入层维度、隐藏层维度、输出层维度 
    def __init__(self, input_size, hidden_size, output_size):

        super().__init__()  # 标准的调用父类初始化

        # 分别定义 3 个网络层：线性层 fc1、ReLU 层、线性层 fc2
        # 需要正确指定不同线性层的维度参数
        self.fc1 = nn.Linear(input_size, hidden_size)
        self.relu = nn.ReLU()
        self.fc2 = nn.Linear(hidden_size, output_size)

    # 定义“数据流向”
    def forward(self, x):

        # 数据流向：线性层（全连接层）-> ReLU 激活函数 -> 线性层
        # x 逐个通过每个层，得到最终输出
        out = self.fc1(x)
        out = self.relu(out)
        out = self.fc2(out)

        return out

# 使用
model = TwoLayerNet(28*28, 128, 10)   # 比如 MNIST 图片展平后 784 维
x = torch.randn(16, 784)              # 16 个样本
out = model(x)
print(out.shape) 
```

## 3. 带可学习参数的自定义层（手动定义参数）
上面用的层，都是封装好的 nn.linear、nn.ReLU

Q:   如果你想用的结构没有封装好的怎么办？
A:   init 中定义“参数”，在 forward 中手动实现运算

```python
class MyLinear(nn.Module):
    def __init__(self, in_features, out_features):

        super().__init__()   # 标准的调用父类初始化

        # init中定义所需的权重和偏置，并标记为可学习参数
        self.weight = nn.Parameter(torch.randn(in_features, out_features))
        self.bias = nn.Parameter(torch.zeros(out_features))

    def forward(self, x):

        # forward 中实现具体运算
        out = x @ self.weight + self.bias
        return out

# 使用
layer = MyLinear(3, 2)
x = torch.randn(5, 3)
out = layer(x)
print(out.shape)      # (5, 2)
```

## 4. NOTES：nn.Parameter 将“张量”标记为模型“可学习参数”
如果希望某个“张量”在训练过程中
能被优化器自动更新（即需要计算梯度并参与参数更新）
就把它包装成 nn.Parameter

当一个张量被包装成 nn.Parameter 并赋值给 nn.Module 的属性后
它会自动被注册到模型的参数列表中
可以通过 `model.parameters()` 访问
并且默认 `requires_grad=True`

eg）`self.bias = nn.Parameter(torch.zeros(out_features))`
偏执 bias，初始化为全 0 矩阵 torch.zeros( )
然后通过 nn.Parameter，标记为“可学习参数”
在后续的流程中进行更新

# 三. 神经网络
## 3.1 神经网络简单的卷积（CNN）
**网络结构：**
卷积层 -> 池化层 -> 卷积层 -> 全连接层
```python
class SimpleCNN(nn.Module):
    def __init__(self):
        super().__init__()    # 标准的调用父类初始化
        
        # 分别定义卷积层、池化层、全连接层
        self.conv1 = nn.Conv2d(1, 16, 3, padding=1)   # 输入通道1，输出16，3x3卷积
        self.pool = nn.MaxPool2d(2, 2)                # 2x2 池化，尺寸减半
        self.conv2 = nn.Conv2d(16, 32, 3, padding=1)

        # 计算全连接层输入维度：原始 28x28，两次池化后变为 7x7，通道数32
        self.fc = nn.Linear(32 * 7 * 7, 10)

    def forward(self, x):

        # 数据流向：卷积层 -> 池化层 -> 卷积层 -> 池化层
        #           -> 二维展平为一维 -> 全连接层
        x = self.pool(torch.relu(self.conv1(x)))   # (N,16,14,14)
        x = self.pool(torch.relu(self.conv2(x)))   # (N,32,7,7)
        x = x.view(x.size(0), -1)                  # 展平
        x = self.fc(x)

        return x

model = SimpleCNN()
x = torch.randn(8, 1, 28, 28)   # batch=8, 1通道, 28x28
out = model(x)
print(out.shape)                 # (8, 10)
```

## 3.2 更复杂的卷积神经网络（CNN）

**网络结构：**
卷积层 -> ReLU -> 池化层 -> 卷积层 -> ReLU -> 池化层 -> 全连接层 -> ReLU -> 全连接

```python
class SimpleCNN(nn.Module):
    def __init__(self):
        super().__init__()  # 标准的调用父类初始化
       
    # 输入1通道，输出32通道，3x3卷积
        self.conv1 = nn.Conv2d(1, 32, kernel_size=3, padding=1)   
        self.relu1 = nn.ReLU()
        self.pool1 = nn.MaxPool2d(2, 2)                         
    # 2x2 池化，尺寸减半

        self.conv2 = nn.Conv2d(32, 64, kernel_size=3, padding=1)
        self.relu2 = nn.ReLU()
        self.pool2 = nn.MaxPool2d(2, 2)

    # 全连接层：需要计算展平后的维度，下面假设输入是 28x28，经过两次池化后变为 7x7
        self.fc1 = nn.Linear(64 * 7 * 7, 128)
        self.relu3 = nn.ReLU()
        self.fc2 = nn.Linear(128, 10)          # 输出10类

    def forward(self, x):
        x = self.pool1(self.relu1(self.conv1(x)))
        x = self.pool2(self.relu2(self.conv2(x)))
        x = x.view(x.size(0), -1) 
                   
	# 展平：保留 batch 维度，其余合并
        x = self.relu3(self.fc1(x))
        x = self.fc2(x)
        return x
```