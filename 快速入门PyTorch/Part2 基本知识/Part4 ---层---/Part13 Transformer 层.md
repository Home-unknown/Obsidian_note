# Transformer 层

摒弃循环结构

基于自注意力（Self-Attention） 并行处理整个序列

通过位置编码注入顺序信息

----------

torch.nn 提供了直接可用的 Transformer 模块：

# 一. 编码器-解码器结构 ： nn.Transformer
## 1）参数
**d_model：** 编码器和解码器输入、输出的特征维度，默认为 512

**nhead：** 多头注意力的头数（必须可整除 d_model），默认为 8

**num_encoder_layers：** 编码器层数，默认为 6

**num_decoder_layers：** 解码器层数，默认为 6

**dim_feedforward：** 前馈网络中间层维度，默认为 2048

**dropout：** Dropout 概率，默认为 0.1

**activation：** 激活函数，默认为 "relu"

**bias：** 线性层是否使用偏置，默认为 True

## 2）前向传播（推理）
**src**：源序列（ 编码器输入 ）

**tgt**：目标序列（ 解码器输入 ）

**src_mask**：源序列的掩码（ 可选，通常用于填充 ）

**tgt_mask**：目标序列掩码（ 防止解码器看到未来位置 ）

## 3）代码示例
```python
import torch
import torch.nn as nn

# 设置设备
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')

# 定义模型
transformer = nn.Transformer(
    d_model=512,            # 特征维度为 512
    nhead=8,                # 多头注意力的头数为 8
    num_encoder_layers=6,   # 编码器层数为 6
    num_decoder_layers=6,   # 解码器层数为 6
    batch_first=True
)
transformer.to(device)

# 生成随机数据（实际中需要嵌入层和位置编码）
src = torch.randn(32, 10, 512).to(device)   # (batch, src_len, d_model)
tgt = torch.randn(32, 20, 512).to(device)   # (batch, tgt_len, d_model)

# 创建掩码（防止解码器看到未来信息）
tgt_mask = nn.Transformer.generate_square_subsequent_mask(20).to(device)

# 前向传播
out = transformer(
    src,                # 原序列
    tgt,                # 目标序列
    tgt_mask=tgt_mask   # 目标序列掩码
)
```

# 二. 单层编码器、单解码器 （单层）
`nn.TransformerEncoderLayer`

`nn.TransformerDecoderLayer`

参数含义与 nn.Transformer 相同

# 三. 单编码器、单解码器 （ 堆叠多层 ）
## 1）**TransformerEncoder ：**
TransformerEncoder 只包含 "编码器部分"

由多个 TransformerEncoderLayer 堆叠而成

## 2）参数：
**encoder_layer：** 一个 TransformerEncoderLayer 实例（单层）

**num_layers：** 堆叠层数

**norm：** 可选的 LayerNorm 层，用于最终输出归一化

## 3）前向传播（推理）：
**src**：源序列（ 编码器输入 ）

**mask**：注意力掩码

## 4） 代码示例：
```python
import torch
import torch.nn as nn

# 先定义单层解码器层 TransformerEncoderLayer
encoder_layer = nn.TransformerEncoderLayer(
    d_model=512,
    nhead=8, 
    batch_first=True
)

# 再定义解码器
transformer_encoder = nn.TransformerEncoder(
    encoder_layer,    # 用前面定义的层
    num_layers=6      # 层数为 6
)

# 随便生成数据
src = torch.randn(32, 10, 512)

# 进行前向传播
out = transformer_encoder(src)   # shape: (32, 10, 512)
```

# 四. nn.TransformerDecoder

nn.TransformerDecoder 只包含 "解码器部分"，

由多个 TransformerDecoderLayer 堆叠而成

**encoder_layer**：一个 TransformerDecoderLayer 实例（单层）

**num_layers**：堆叠层数

**norm**：可选的 LayerNorm 层，用于最终输出归一化（ 和上面一致 ）

## 1）前向传播（推理）
**src**：目标序列（ 编码器输入 ）

**memory**：编码器的输出

## 2）代码示例：
```python
import torch
import torch.nn as nn

# 先定义单层编码器层 TransformerDecoderLaye
decoder_layer = nn.TransformerDecoderLayer(
    d_model=512,
    nhead=8, 
    batch_first=True
)

transformer_decoder = nn.TransformerDecoder(
    decoder_layer,      # 用前面定义的层
    num_layers=6        # 层数为 6
)

# 随机生成编码器输出
memory = torch.randn(32, 10, 512)

# 随机生成目标序列
tgt = torch.randn(32, 20, 512)

# 前向传播
out = transformer_decoder(tgt, memory)
```