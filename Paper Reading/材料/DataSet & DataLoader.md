**Dataset：定义单个样本怎么读**
**DataLoader：把 Dataset 打包成 batch，负责批量、打乱、多进程加载，给模型训练用**

## 1. Dataset（torch.utils.data.Dataset）

> 数据集抽象基类，**管理单样本**，只需要实现两个魔法函数

- `__len__(self)`：返回数据集总样本数量，`len(dataset)`会调用
- `__getitem__(self, idx)`：输入索引`idx`，返回**单个样本**（特征、标签），支持`dataset[idx]`取一条数据

✅ 适合：图片、csv 文件，按需读取，不用一次性全部载入内存。

> 每次只读取 1 个样本，**没有 batch，没有 shuffle，没有多线程**

### 自定义 Dataset 示例

```python
import torch
from torch.utils.data import Dataset

class MyDataset(Dataset):
    def __init__(self, data, label):
        self.data = data
        self.label = label

    def __len__(self):
        return len(self.data)

    def __getitem__(self, idx):
        x = torch.tensor(self.data[idx], dtype=torch.float32)
        y = torch.tensor(self.label[idx], dtype=torch.long)
        return x, y

# 使用
ds = MyDataset([[1],[2],[3]], [0,1,0])
print(len(ds))
print(ds[0]) # 取第0号样本
```

## 2. DataLoader（torch.utils.data.DataLoader）

> 包装 Dataset 的**迭代器**，负责把多个单样本拼成一个 batch，是训练循环直接遍历的对象PyTorch

### 常用参数

```python
from torch.utils.data import DataLoader

dl = DataLoader(
    dataset=ds,        # 传入上面定义好的Dataset实例
    batch_size=2,      # 每个批次样本数量
    shuffle=True,      # 每个epoch打乱顺序（训练集True，验证集False）
    num_workers=2,     # 多进程预加载，IO瓶颈时加速；windows下建议0
    pin_memory=True,   # GPU训练推荐，锁页内存，加快CPU→GPU拷贝
    drop_last=False,   # 是否丢掉最后不足batch_size的残缺批次
)
```

- `collate_fn`：可选，自定义如何把一组单样本堆叠成 batch tensor；默认`default_collate`自动 stack
- 遍历：`for x_batch, y_batch in dl:`，每次拿到一整个批次张量

## 3. 两者关系

```
原始文件 → Dataset.__getitem__ → 单个样本
→ DataLoader采样多个索引 → 取出多个单样本 → collate_fn拼接 → batch张量 → 送入模型
```

## 4. 核心对比
|Dataset|DataLoader|
|---|---|
|读取**单个样本**|输出**批量 batch**|
|负责：读文件、单样本预处理、数据增强|负责：打乱、多进程加载、样本堆叠、内存优化|
|是可索引对象 `ds[idx]`|是迭代器，不能索引，只能 for 循环|
|必须实现`__len__`、`__getitem__`|直接传入 dataset 实例即可|

## 5. 完整最小 demo

```python
import torch
from torch.utils.data import Dataset, DataLoader

# 1.定义Dataset
class SimpleDS(Dataset):
    def __init__(self):
        self.x = list(range(10))
        self.y = [i%2 for i in self.x]
    def __len__(self):
        return len(self.x)
    def __getitem__(self, idx):
        return torch.tensor(self.x[idx]), torch.tensor(self.y[idx])

ds = SimpleDS()
# 2.封装DataLoader
dl = DataLoader(ds, batch_size=3, shuffle=True)

# 3.训练循环遍历
for batch_x, batch_y in dl:
    print("batch_x:", batch_x, "batch_y:", batch_y)
```

## 6. 常见坑

1. `num_workers>0` Windows 会报错：改成`num_workers=0`
2. `shuffle=True`只在训练集开，验证 / 测试集不要打乱
3. 样本长度不一样（文本变长序列）：需要自己写`collate_fn`做 padding
4. `pin_memory=True`仅 GPU 训练有用，CPU 训练无效