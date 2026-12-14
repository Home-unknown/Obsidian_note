# 一. Pycharm配置

## 1.1 PyCharm安装
- [Pycharm安装](https://www.jetbrains.com/pycharm/download/?section=windows)
- 文件选择 **.py**

## 1.2 创建新项目

^1cdde0

1. 创建文件
2. 环境选择 **自定义 - 现有**，找到 **conda** 的路径 ^16dd7f
	- 低版本：Anaconda -> evns -> pytorch -> pytorch.exe
	- 高版本：Anaconda -> Scripts -> conda.exe
		- 更改解释器：setting(设置) -> python -> 解释器 -> 添加解释器 -> pytorch
3. 验证解释器导入：打开 **Python Console** (PyCharm-2026 左下角)
	- 输入 `import torch` -> 回车
	- 输入 `torch.cuda.isavailable()` -> 回车
	- 返回 **true**，则配置成功

# 二. Jupyter NoteBook配置

## 2.1 将 pytorch 安装在 jupyter 环境中
`conda install Jupyter notebook`
## 2.2 将 jupyter 安装在 pytorch 环境中 (推荐)
1. 打开**Anaconda Prompt** 
2. base环境中输入 `conda list`，发现 **ipykernel**
3. 输入 `conda activate pytorch`，发现pytorch环境中没有**ipykernel**
4. 安装**ipykernel** ^e7df7a
	- 解释器3.6：`conda install nb_conda` 
	- 3.9及以上：`conda install nb_conda_kernels` 		
	- 或者如下： `conda install Jupyter notebook`
5. 输入 **y** 
6. 输入 **jupyter notebook**
## 2.3 使用 jupyter

1. 点击 **new** (右上角)
2. 点击 **`Python [conda env:pytorch]`** 
	- 如果没有，点击 **`Python 3`**
3. 验证是否安装成功
	- 输入 `import torch` -> shift + 回车 (转到下一个代码块，并执行当前代码块)
	- 输入 `torch.cuda.isavailable()` -> shift + 回车
	- 返回 **true**，则配置成功
 