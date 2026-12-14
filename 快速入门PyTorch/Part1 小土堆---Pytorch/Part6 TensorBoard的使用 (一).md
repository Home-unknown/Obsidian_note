# 一. 安装 tensorboard 库
- 打开**terminal** 输入：
	- `pip install tensorboard`
	- `conda install -c conda-forge tensorboard`
- 在 **Pycharm** 中：`ctrl + 左键` -> 查看某个类的作用

# 二. 使用[^1]
```python
from torch.utils.tensorboard import SummaryWriter  
  
writer = SummaryWriter("logs")  
  
# writer.add_image()  
  
# y = 2x  
for i in range(100):  
    writer.add_scalar("y = 2x", 3*i, i) 
    #scalar_value -> x轴     global_step -> y轴  
	#global_step: 是一个"步骤计数器"，0通常代表初始状态或第0次记录
writer.close()
```

- 打开**terminal** 输入：`tensorboard --logdir=logs`
- 指定端口：`tensorboard --logdir=logs --port=6007`
- 删除 **logs** 目录下的文件避免拟合情况

[^1]: 记得在运行按钮旁边选择正确的文件，否则可能没反应
