# 一. 张量的意义 - GPU 加速
- 相比“ Python 列表”和 “NumPy 数组”，PyTorch 的张量具备的独特能力 ：

1. **GPU 加速（刚需）：** 数据可以搬到显卡上，并行计算
2. **自动微分：** 记录操作，用于反向传播（这是深度学习的核心）
3. **统一的计算图和内存管理：** 张量不仅存储数据，还保存运算历史，使得框架能够优化内存和计算
4. **生态兼容：** 几乎所有预训练模型、损失函数、优化器都基于张量接口，使用列表或 NumPy 会导致无法接入这些基础设施

## 1. 查看 GPU 详细的信息
### 1.1 检查是否有 GPU 可用：
```python
import torch

print("torch.cuda.is_available()=", torch.cuda.is_available())
```

- **有 GPU 的情况下：**
	torch.cuda.is_available() = True
- **没有 GPU 的情况下：**
	torch.cuda.is_available() = False

### 1.2 查看可用 GPU 个数：torch.cuda.device_count()

```python
import torch

"""
查看 CUDA 的版本
"""

print(f"CUDA version: {torch.version.cuda}")
print(torch.cuda.device_count())
```

### 1.3 获取 GPU 的 详细属性：torch.cuda.get_device_properties(i)
- 通过 GPU 的编号获取，从 0 开始
```python
import torch
props = torch.cuda.get_device_properties(0)
print(props)

# 输出：
# _CudaDeviceProperties(
#   name='NVIDIA A10', 
#   major=8, 
#   minor=6, 
#   total_memory=22716MB, 
#   multi_processor_count=72, 
#   uuid=08a6fc9f-ee00-0cac-fbde-425a9a3c91a4, 
#   pci_bus_id=0, pci_device_id=3, 
#   pci_domain_id=0, 
#   L2_cache_size=6MB)
```

### 1.4 GPU 型号名称： props.name
- eg）"NVIDIA A10"
```python
import torch
props = torch.cuda.get_device_properties(0)
print(f"GPU {0}:\t{props.name}")

# 输出：GPU 0:	NVIDIA A10
```

### 1.5 总显存大小： props.total_memory （以“字节”为单位）
eg）23800000000（约 22.18 GB）

- 以“字节 B”为单位:
	- 转为 KB -> props.total_memory / (1024)
	- 转为 MB -> props.total_memory / (1024\*\*2)
	- 转为 GB -> props.total_memory / (1024\*\*3)

```python
import torch
props = torch.cuda.get_device_properties(0)

print(f"\tMemory(B): {props.total_memory} 字节")
print(f"\tMemory(KB): {props.total_memory / (1024):.2f} KB")
print(f"\tMemory(MB): {props.total_memory / (1024**2):.2f} MB")
print(f"\tMemory(GB): {props.total_memory / (1024**3):.2f} GB")
```

### 1.6 实际分配的显存：torch.cuda.memory_allocated( i )
i 号 GPU 实际分配给当前进程的显存，以“字节”为单位

### 1.7 预留的显存：torch.cuda.memory_reserved(i)
i 号 GPU “预留”给当前进程的显存
```python
import torch
props = torch.cuda.get_device_properties(0)
allocated = torch.cuda.memory_allocated(0) / (1024**3)
reserved = torch.cuda.memory_reserved(0) / (1024**3)

print(f"\tMemory Allocated: {allocated:.2f} GB")
print(f"\tMemory Reserved: {reserved:.2f} GB")
```


> [!NOTE] **为什么需要区分 allocated（分配） 和 reserved（预留）**
> - 分配显存，不是“要一点，分一点”，因为这样会导致频繁的“请求”，而是“多分配一点”，这一整个部分称为“ reserved（预留）”
> - 进程真正在使用的显存，是“allocated（分配）”，每当进程需要“申请 or 归还”，会先和“ reserved（预留）”交互，只有“ reserved（预留）”不够用了，才会向总显存申请

### 1.8 流式多处理器（SM）数量：props.multi_processor_count
- 类似 CPU 的“核心”
	- 一个 CPU 核心 可以独立执行一个线程，现代 CPU 有 4~16 个核心
	- 一个 SM 比 CPU 核心复杂得多，它可以同时管理数百个线程
	- SM 数量越多，GPU 能并行处理的任务块就越多
```python
import torch
props = torch.cuda.get_device_properties(0)
print(f"\tMultiprocessors (SM) : {props.multi_processor_count}")
```

# 二. 整合上面的内容：
```python
import torch
# 检查 GPU 是否可用
print("torch.cuda.is_available()=", torch.cuda.is_available())

# 指定 device，为增强代码的鲁棒性
# 一般用 if-else 语句同时考虑“有GPU”和“无GPU”的情况
# 若 GPU 可用 device = torch.device("cuda")
# 若 GPU 不可用 device = torch.device("cpu")
if torch.cuda.is_available():
    device = torch.device("cuda")
    print("可以使用 GPU")
else:
    device = torch.device("cpu")
    print("不可使用 GPU，使用 CPU")

# 查看 CUDA 的版本
print(f"CUDA version: {torch.version.cuda}")

# 查看 GPU 的个数
print(f"Number of GPUs: {torch.cuda.device_count()}\n")

# 遍历 GPU，逐个输出每个 GPU 的详细参数
for i in range(torch.cuda.device_count()):

        # 获取GPU的属性对象
        props = torch.cuda.get_device_properties(i)

        print(f"GPU {i}:\t{props.name}")
        print(f"\tMemory: {props.total_memory / (1024**3):.2f} GB")
        print(f"\tMultiprocessors: {props.multi_processor_count}")
        
        # 计算当前GPU的已分配和可用内存 (估算)
        allocated = torch.cuda.memory_allocated(i) / (1024**3)
        reserved = torch.cuda.memory_reserved(i) / (1024**3)

        print(f"\tMemory Allocated: {allocated:.2f} GB")
        print(f"\tMemory Reserved: {reserved:.2f} GB")
```

## 2.1 生成张量时，指定 GPU、CPU
- 直接指定 CPU ：
```python
import torch
device = torch.device("cpu")
a = torch.randn((2,3), device=device)
print("device =", a.device)
```

- 直接指定 GPU ：
```python
import torch
device = torch.device("cuda")
a = torch.randn((2,3), device=device)
print("device =", a.device)
```

## 2.2 CPU <-> GPU 相互转移
- **CPU -> GPU ：**x.to("cuda") 或 x.cuda()
- **GPU -> CPU ：**x.to("cpu") 或 x.cpu()
```python
import torch
x = torch.randn(2, 2)
print("原始设备: x.device=", x.device)      # cpu

# 转移到 GPU
if torch.cuda.is_available():
    x_gpu = x.cuda()
    print("转为 GPU 设备: x_gpu.device=", x_gpu.device)   # cuda:0

    # 转移回 CPU
    x_cpu_again = x_gpu.cpu()
    print("回 CPU 设备: x_cpu_again.device=", x_cpu_again.device)  # cpu
```

## 2.3 列表 <-> 张量
### 2.3.1 张量 → 列表：\*.tolist()
- 只能对“CPU 的张量”使用 .tolist()，如果在 GPU 中，则要先转移回 CPU
```python
import torch
# CPU 张量转列表
tensor_cpu = torch.tensor([1, 2, 3])
list_cpu = tensor_cpu.tolist()      # [1, 2, 3]

# GPU 张量转列表（必须先移到 CPU）
if torch.cuda.is_available():
    tensor_gpu = torch.tensor([4, 5, 6]).cuda()
    list_gpu = tensor_gpu.cpu().tolist()   # [4, 5, 6]
```

### 2.3.2列表 -> 张量：torch.tensor()
```python
my_list = [[1, 2], [3, 4]]

# 默认在 CPU 上创建张量
tensor_from_list = torch.tensor(my_list)

# 直接在 GPU 上创建（需要先有 CUDA）
if torch.cuda.is_available():
    tensor_gpu = torch.tensor(my_list, device="cuda")
    # 或
    tensor_gpu = torch.tensor(my_list).cuda()
```

# 三. 速度对比
- PyTorch 的张量比 Python 列表和 NumPy 数组速度更快！
	并且可以利用 GPU 加速，即把数据可以搬到显卡上，进行并行计算

## 3.1 对比 “ 列表运算 vs CPU 张量运算 vs GPU 张量运输 ” ：
```python
import torch
import time

# -----------------------------
# 1. 准备数据
# -----------------------------
shape = (10000, 1000)   # 1000万个元素

# 生成两个随机张量（CPU 上）
device_cpu = torch.device("cpu")
a_tensor = torch.randn(shape, device=device_cpu)
b_tensor = torch.randn(shape, device=device_cpu)

# 生成两个等长的 Python 列表（张量转换为列表，保证数据相同）
a_list = a_tensor.flatten().tolist()
b_list = b_tensor.flatten().tolist()

# -----------------------------
# 2. CPU 张量运算
# -----------------------------
start = time.time()
c_cpu = a_tensor + b_tensor
end = time.time()
cpu_time = end - start
print(f"CPU 张量运算耗时: {cpu_time:.4f} 秒")

# -----------------------------
# 3. GPU 张量运算（包括数据传输 + 运算）
# -----------------------------
if torch.cuda.is_available():
    device = torch.device("cuda")

    # 将张量移动到 GPU
    a_gpu = a_tensor.to(device)
    b_gpu = b_tensor.to(device)

    # 确保 GPU 上的运算不会包含数据传输时间
    torch.cuda.synchronize()   # 等待所有 GPU 操作完成

    start = time.time()
    c_gpu = a_gpu + b_gpu
    torch.cuda.synchronize()   # 等待运算完成
    end = time.time()
    gpu_time = end - start
    print(f"GPU 张量运算耗时: {gpu_time:.4f} 秒")

    # 可选：将结果移回 CPU 验证
    c_gpu_cpu = c_gpu.cpu()
else:
    print("CUDA 不可用，跳过 GPU 测试")
    gpu_time = None

# -----------------------------
# 4. Python 列表运算（逐元素加法，列表推导式）
# -----------------------------
start = time.time()
c_list = [a_list[i] + b_list[i] for i in range(len(a_list))]
end = time.time()
list_time = end - start
print(f"Python 列表运算耗时: {list_time:.4f} 秒")


# -----------------------------
# 5. 速度对比
# -----------------------------
print("\n速度对比:")
if gpu_time is not None:
    print(f"GPU 比 CPU 快: {cpu_time / gpu_time:.2f} 倍")
    print(f"GPU 比列表快: {list_time / gpu_time:.2f} 倍")
print(f"CPU 比列表快: {list_time / cpu_time:.2f} 倍")


# -----------------------------
# 6. 简单结果验证（避免被优化掉）
# -----------------------------
print("\n结果验证（各结果前5个元素）:")
print(f"CPU 张量结果前5项: {c_cpu.flatten()[:5].tolist()}")
if torch.cuda.is_available():
    print(f"GPU 张量结果前5项: {c_gpu_cpu.flatten()[:5].tolist()}")
print(f"列表结果前5项: {c_list[:5]}")
```

可以看到即使是用 CPU，“张量”的计算速度也比“列表”快很多
如果用上 GPU，更是快了“上千倍”！
效果非常显著！

## 3.2 原理：
- Python 列表的运算（比如逐元素相加）需要写循环，本质是 Python 级别的循环，非常慢。
- “张量”的运算由底层的 C/C++ 和 CUDA 实现，一次调用就能对整个数组进行批量计算，速度可以快几十到上百倍，且“列表”永远只存在于 CPU 内存中，无法被显卡利用，“张量”可以一键迁移到 GPU

## 3.3 思路：
临时的“存储”，依然可以用“列表”，如果涉及大量的“数值运算”，尤其是矩阵乘法、卷积、梯度计算等，必须用“张量”

学习 Pytorch，最关键的点在于“转变思维”
把“ **循环计算-> 矩阵运算（ 张量运算 ）** ”

## 3.4 补充：科学技术法的代码表示
- e 或 E 表示“乘以10的次方”，（ e 和 E 完全等价 ）
- 整数可以省略小数部分，但至少保留一位整数
- 指数必须是整数，不能是浮点数，可以带正负号（正号可省略）

```text
1.23e4     # 1.23 × 10⁴ = 12300.0
1.23e-4    # 1.23 × 10⁻⁴ = 0.000123
5e6        # 5 × 10⁶ = 5000000
```