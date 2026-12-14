# 一. dir() 函数 - 打开,看见(directory)
## 1.1 Python交互模式的两种选择
1.   CPython用 `>>>` 作为提示符
	IPython 用 `In[序号]:` 作为提示符
2. 如果是 `>>>`，那么可以回**Anaconda Prompt**输入 `conda install ipython` 来使其变成 `In[序号]:`
3. 如果虚拟环境中没有安装 ipython包，那么默认就是>>>模式
4. 如果当前显示 `In[序号]`，想换回 `>>>`，则在File ->Setting中取消勾选下列的框，Apply->OK
## 1.2 dir() 使用
- dir(torch)
- dir(torch.cuda)
- dir(torch.cuda.is_available)[^1]

# 二. help() 函数 - 说名书
- help(torch.cuda.is_available) 获取官方文档中该函数的使用方法

[^1]: is_available 后面没有括号
