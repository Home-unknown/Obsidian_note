
> [!NOTE] 每个张量都有三个基本属性：
> 1. **shape**：形状
> 2. **dtype**：数据类型，默认 **`dtype = torch.float32`**
> 3. **device**:  所在设备

```python
import torch
x = torch.rand(3, 4)
print(x.shape)   #形状 torch.Size([3, 4])
print(x.dtype)   #数据类型，默认 torch.float32
print(x.device)  #所在设备，默认 CPU

"""
人工指定数据类型
"""
x_int = torch.tensor([1, 2, 3], dtype = torch.in64)
print(x_int)      #torch.int_64
```


