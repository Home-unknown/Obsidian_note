nn.Module 带来的具体功能：

（ 非全部，仅包括一些“常用的”，用于辅助理解 ）

# 一. 自动管理可学习参数

不用自己维护参数列表
nn.Module 会自动收集所有“ nn.Parameter ” 或“带参数的层”

```python
import torch.nn as nn

class MyModel(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc1 = nn.Linear(10, 5)   # 内部有 weight 和 bias，都是 Parameter
        self.fc2 = nn.Linear(5, 2)

    def forward(self, x):
        x = self.fc1(x)
        x = self.fc2(x)
        return x

model = MyModel()
# 查看所有参数（包括 fc1.weight, fc1.bias, fc2.weight, fc2.bias）
for name, param in model.named_parameters():
    print(name, param.shape)
```

建立了两个“线性层” fc1、fc2
可以看到通过 model.named_parameters( )
可以自动看到每个层的权重 weight 和偏置值 bias

# 二. 一键迁移到 GPU/CPU： 

- **\*.to(device)**:
	- 只需调用 .to(device)，所有参数和缓冲区都会被递归地移动到指定设备
	- 如果没有 nn.Module，你需要手动把每个 w1, b1, w2, b2 都 .cuda()，非常繁琐

```python
model = MyModel()
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
model.to(device)   # 所有参数自动搬到 GPU
# 输入数据也需要搬到同一设备
x = torch.randn(3, 10).to(device)
y = model(x)
```

# 三. 保存模型、加载模型：
**\*.state_dict()**
**\*.load_state_dict()**

```python
# 保存
torch.save(model.state_dict(), 'model.pth')

# 加载（先创建相同结构的模型）
new_model = MyModel()
new_model.load_state_dict(torch.load('model.pth'))
new_model.eval()
```

# 四. 归访问所有子模块：
**\*.modules()**
**\*.children()**

方便统一操作，比如对每一层做初始化、打印结构、冻结某些层

```python
def init_weights(m):
    if isinstance(m, nn.Linear):
        nn.init.xavier_uniform_(m.weight)
        m.bias.data.fill_(0.01)

model.apply(init_weights)   # 递归地对所有子模块应用函数
```

或者打印模型结构

```text
for name, layer in model.named_modules():
    print(name, layer)
```

# 五. 梯度清零 ：
**\*.zero_grad()**

等价于遍历所有参数,   并逐个调用 **\*.grad.zero_()**

```python
model.zero_grad()   # 等价于遍历所有参数并调用 .grad.zero_()
```

# 六. 训练、评估功能：
**\*.train()** 
**\*.eval()**

nn.Module 提供了一个全局开关
```python
model = nn.Sequential(
    nn.Linear(10, 20),
    nn.Dropout(p=0.5),   # 训练时随机失活，推理时什么都不做
    nn.Linear(20, 2)
)

# ========== 训练模式 ==========
model.train()   # 开启训练模式（Dropout 生效）
out_train = model(x)
print("训练模式下输出:\n", out_train)

# ========== 评估模式 ==========
model.eval()
with torch.no_grad():          # 评估时通常不计算梯度
    out_eval = model(x)
print("\n评估模式下输出:\n", out_eval)
```