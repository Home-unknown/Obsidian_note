## nn.Embedding

将“离散的类别/索引”映射为“连续稠密向量”

是处理自然语言（词、子词）、类别特征（用户ID、商品ID）等

非数值型数据的核心工具

----------

 `nn.Embedding(num_embeddings, embedding_dim)`

**num_embeddings**：类别总数（词表大小，或用户 ID 总数）

**embedding_dim**：类别向量的维度（通常 50~512）

----------

## 代码示例
```python
import torch
import torch.nn as nn

# 词表大小 10000 (可输入数值为 0 到 9999)
# 嵌入维度 256 （生成的向量维度是 256 ）
embedding = nn.Embedding(10000, 256)

# 输入：一批整数
# （形状任意，但元素范围在 [0, 9999] 之间）
input_ids = torch.tensor(
    [1, 2, 4, 5]
)

# 输出：每个整数被替换为对应的向量
output = embedding(input_ids)

print("input_ids.shape:", input_ids.shape)
print("\noutput.shape:", output.shape)

print("\ninput_ids\n", input_ids)
print("\noutput\n", output)
```

![](https://pic1.zhimg.com/v2-cc4d01f0363d28cb5ee4a1e048ae997c_1440w.jpg)

输入一个一维列表，形状为 shape = （4）

列表中每个元素是一个“整数”

经过 embedding 之后

每个元素变成了一个 256 维的“向量”

输出的形状 shape = （4，256）

## 实际使用案例：

自然语言处理常见下，进行“==词嵌入（向量化）==”

```python
import torch.nn as nn

class SimpleLM(nn.Module):

    def __init__(self, vocab_size, embed_dim, hidden_dim, num_classes):
        super().__init__()

        # 在进入序列模式 LSTM 之前，进行 embedding 向量化
        self.embedding = nn.Embedding(vocab_size, embed_dim)
        self.lstm = nn.LSTM(embed_dim, hidden_dim, batch_first=True)
        self.fc = nn.Linear(hidden_dim, num_classes)

    def forward(self, x):
        # x shape: (batch, seq_len)
        x = self.embedding(x)          # (batch, seq_len, embed_dim)
        x, _ = self.lstm(x)
        x = x[:, -1, :]                # 取最后一个时刻
        return self.fc(x)
```