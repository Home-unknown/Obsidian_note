## 1）循环神经网络 RNN ：

结构最简单，但易梯度消失/爆炸

难以捕捉长距离依赖 （ 遗忘 ）

`nn.RNN(input_size, hidden_size, num_layers=1)`

## 2）长短期记忆网络 LSTM：

引入门控机制（ 输入门、遗忘门、输出门 ）

有效缓解梯度消失

`nn.LSTM(input_size, hidden_size, num_layers=1)`


## 3）门控循环单元 GRU ：

LSTM 的简化版（合并门控），参数更少，训练更快

`nn.GRU( )`

## 三者的：用法基本相同

**input_size（必需）：** 输入特征维度（如词向量的维数）

**hidden_size（必需）：** 隐藏状态的维度（ 输出的维度 ）

**num_layers：** 循环层堆叠的层数 （ 默认为1 ）

	eg）例如 num_layers=2 表示两个 RNN 层串联
	第一层的输出作为第二层的输入

**bias：** 是否使用偏置项 （ 默认为 True ）

**dropout：**除最后一层外，各层之间的 Dropout 概率（默认为 0 ）

**bidirectional：**是否使用"双向" （ 默认为 False）

	若 bidirectional = True
	则每个时间步的输出会拼接正向和反向的隐藏状态
	输出维度变为 hidden_size * 2