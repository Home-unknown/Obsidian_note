- Convolution Layers
	- nn.conv1d -> 一维
	- nn.conv2d -> 二维

#
- **[[Tensor]]**

- [你管这破玩意叫张量？](https://www.bilibili.com/video/BV1SB2gBFEyu)

>** 一些专业术语:**
>`张量、鲁棒、冗余、递归、迭代、套接字、使能、缺省、多路复用、泛型、宏、上下文、堆栈、巨集、句柄、并发、并行、钩子、元数据、中间件`

# 一. stride 参数
- 卷积核滑动的时候，每次移动多少格
	- stride=1, 每次向右/向下移动 **1格**
	- stride=2, 每次向右/向下移动 **2格**
```python
import torch  
import torch.nn.functional as F  
  
my_input = torch.Tensor([[1, 2, 0, 3, 1],  
                         [0, 1, 2, 3, 1],  
                         [1, 2, 1, 0, 0],  
                         [5, 2, 3, 1, 1],  
                         [2, 1, 0, 1, 1]])  
  
# 卷积核 
weightkernel = torch.Tensor([[1, 2, 1],  
		                     [0, 1, 0],  
                             [2, 1, 0]])  
  
print(my_input.shape)  # torch.Size([5, 5])  
print(kernel.shape) # torch.Size([3, 3])  
# 不满足 input(minibatch, in_channels, iH, iW) 所需要的参数  
  
re_input = torch.reshape(my_input, (1, 1, 5, 5))  
re_kernel = torch.reshape(kernel, (1, 1, 3, 3))  
  
print(re_input.shape)  # torch.Size([1, 1, 5, 5])  
print(re_kernel.shape) # torch.Size([1, 1, 3, 3])  
  
my_output = F.conv2d(re_input, re_kernel, stride=1)  
print(my_output)  
"""  
tensor([[[[10., 12., 12.],  
          [18., 16., 16.],          
          [13.,  9.,  3.]]]])
"""  
  
my_output_2 = F.conv2d(re_input, re_kernel, stride=2)  
print(my_output_2)  
"""  
tensor([[[[10., 12.],  
          [13.,  3.]]]])
"""  
```

> [!NOTE] Q: 输出为什么是四维张量？
> 最外层\[ ] ->  batch ---> B = 1
> 第二层\[ ] -> channel  -> C_out = 1  
> 第三层\[ ] -> Height  --> H = 3
> 第四层\[ ] -> Width  ---> W = 3

# 二. padding 参数
- 在 **特征图(my_input)** 周围四周填充0，扩大输入图片尺寸，**保留边缘信息**

```python
import torch  
import torch.nn.functional as F  
  
my_input = torch.Tensor([[1, 2, 0, 3, 1],  
                         [0, 1, 2, 3, 1],  
                         [1, 2, 1, 0, 0],  
                         [5, 2, 3, 1, 1],  
                         [2, 1, 0, 1, 1]])  
  
# 卷积核 weight
kernel = torch.Tensor([[1, 2, 1],  
		                     [0, 1, 0],  
                             [2, 1, 0]])  

my_output_3 = F.conv2d(re_input, re_kernel, stride=1, padding=1)  
print(my_output_3)  
"""  
tensor([[[[ 1.,  3.,  4., 10.,  8.],  
          [ 5., 10., 12., 12.,  6.],          
          [ 7., 18., 16., 16.,  8.],         
          [11., 13.,  9.,  3.,  4.],         
          [14., 13.,  9.,  7.,  4.]]]])
"""
```