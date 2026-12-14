# 一. Pip Installs Packages
是Python自带的包管理工具。
简单说：专门用来安装、卸载、查询Python第三方库（pytorch、tensorboard、numpy这些）。

## 1.1 安装库
- 联网下载并安装这个Python包到当前激活的虚拟环境。
```python
pip install tensorboard
```

## 1.2 卸载包
```python
pip uninstall tensorboard
```

## 1.3 查看已装包
```python
pip list
```

# 二. 和conda区分
- **pip**：Python原生，只管理Python代码包。可以在conda环境里面使用pip。
- **conda**：Anaconda/miniconda自带，不光装Python包，还能装C++底层依赖、CUDA。

> [!danger] 注意⚠️
> 1. 当你conda activate pytorch进入虚拟环境后，此时敲pip，安装的包只会装在这个。pytorch环境里面，不会污染其他环境。
> 2. 常见问题
> pip找不到命令：环境变量没配置；
> 装了但是PyCharm找不到：当前PyCharm解释器不是你pip安装所在的那个虚拟环境

