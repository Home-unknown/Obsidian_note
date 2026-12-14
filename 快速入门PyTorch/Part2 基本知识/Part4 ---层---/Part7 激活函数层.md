# 一. 介绍
激活函数是引入“非线性”的核心组件
没有它，无论堆叠多少层
整个网络都等同于一个简单的线性模型

通过将神经元的加权输入进行“**非线性转换**”（引入“非线性”）
使网络能够学习和拟合各种复杂的数据模式（ 如曲线、超平面等 ）

# 二. torch.nn 模块提供了丰富的激活函数
## 1）ReLU
### 1.1) ReLU ： nn.ReLU( )
$\text{ReLU}(x)=\max(0,x)$

- 优点：适用于“隐藏层”, 计算简单，正区间梯度恒定，缓解梯度消失
- 缺点：**神经元死亡（Dead ReLU）**：输入一直负，梯度永远 0，不再更新

![[ReLU.png]]

### 1.2) LeakyReLU ：nn.LeakyReLU(negative_slope=0.01)
$\text{LeakyReLU}(x)= \begin{cases} x, & x>0 \\ \alpha x, & x\le0 \end{cases}$ 

- $\alpha$ 一般取很小的常数，比如 0.01
- ReLU 的平滑版，适用于“隐藏层”，给负值一个小梯度

## 2）Softmax ：nn.Softmax(dim=1)
使用于“多分类输出层”

![](https://pic3.zhimg.com/v2-190164ce982ac237be6a7036c372d9b0_1440w.jpg)


## 3）Sigmoid ：nn.Sigmoid()
适用于“二分类输出层”，生成概率，不推荐用于“隐藏层”，易梯度消失

![](https://pic3.zhimg.com/v2-178066d69fd80cd0b7c58c9431497ac0_1440w.jpg)

![[Sigmoid.png]]

## 4）Tanh ：nn.Tanh( )
适用于“隐藏层”，不推荐用于“隐藏层”，易梯度消失

![](https://pic1.zhimg.com/v2-feb77cc5df0d1f7f40fccdb311529fb8_1440w.jpg)

![](https://pic3.zhimg.com/v2-d07e782090e90832c1cc2eb269486c4e_1440w.jpg)


# 三. 代码示例：

## 1) 在 nn.Sequential 中使用

```python
import torch
import torch.nn as nn

model = nn.Sequential(
    nn.Linear(784, 256),
    nn.ReLU(inplace=True),  # 在隐藏层使用 ReLU
    nn.Linear(256, 128),
    nn.ReLU(inplace=True),
    nn.Linear(128, 10),
    nn.Softmax(dim=1)       # 在输出层使用 Softmax
)
```


## 2) 在 nn.Module 中使用

```python
class CustomNetwork(nn.Module):
    def __init__(self, input_dim, hidden_dim, output_dim):
        super(CustomNetwork, self).__init__()
        self.fc1 = nn.Linear(input_dim, hidden_dim)

        # 将 ReLU 激活函数作为一层
        self.relu = nn.ReLU()            
        self.fc2 = nn.Linear(hidden_dim, output_dim)

    def forward(self, x):
        x = self.fc1(x)
        x = self.relu(x)                 # 应用 ReLU 激活函数
        x = self.fc2(x)
        return x
```