
[BiliBili小土堆](https://www.bilibili.com/video/BV1hE411t7RN/)

# 一. Anaconda基本配置
1. [Anaconda官网](https://www.anaconda.com/)
	- [Python安装官网](https://www.python.org/downloads/)
2. 安装Python (3.6就好，避免最新版有BUG)
3. 安装时记住安装路径，其他选项默认
4. 在菜单打开**Anaconda Prompt**，第一行开头出现**base**证明安装成功

# 二. 显卡驱动配置
1. 查看显卡型号：任务管理器 -> 性能 -> GPU (正确显示显卡型号)

# 三. 有序的管理环境
## 3.1 原因：不同的项目可能用到不同版本的工具包
## 3.2 处理方法：
- 打开**Anaconda Prompt**
- 输入指令`conda create -n pytorch python=3.13`[^1]
- 输入**y** (yes)
- 输入`conda activate pytorch`，左边**base**变成**pytorch**
	- 输入`pip list` (即：列出列表——查看当前环境中有哪些工具包)[^2]

# 四. Pytorch 安装
1. [Pytorch官网](https://pytorch.org/) 下方安装，复制下载链接[^3]
2. [支持GPU](https://www.geforce.cn/hardware/technology/cuda/supported-gpus)
3. **cmd** 中输入 `nvidia-smi`，确认版本大于396.26
	- 小于：[NVIDIA驱动](https://www.nvidia.com/Download/index.aspx?lang=cn)
4.  在**Anaconda Prompt**中粘贴下载链接，回车


[^1]: python版本安装错误:
	- 退回到base `conda deactivate`，
	- 删除旧环境 `conda remove -n pytorch --all`
	- 输入 **y**
	- 新建环境  `conda create -n pytorch python=3.13`
	- 输入 **y**
	- 进入新环境 `conda activate pytorch`

[^2]: [[PIP]]

[^3]: 稳定版，win操作系统，python语言，cuda自动
