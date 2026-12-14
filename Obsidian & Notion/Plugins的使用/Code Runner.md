# Obsidian Code Runner 完整使用指南

## 一、前置硬性条件
1. 电脑**单独安装对应语言解释器 / 编译器**，并且配置好系统环境变量（PATH）

- 运行 Python → 安装 Python，命令行输入 `python` 能正常启动
- 运行 C++ → 安装 MinGW / MSVC，命令行可调用 `g++`
- 运行 JavaScript → 安装 Node.js

> 只装插件，不装语言环境，代码**一定会运行失败**

## 二、基础使用方法

1. 写标准 markdown 代码块，标记语言

```python
	print("hello obsidian")
```

【注】：
		1. 打开Win，搜索python64
		2. 右键，打开文件所在位置
		3. 找到Python 3.13 (64-bit)文件（具体版本可能不同）
		4. 右键复制文件地址
		5. 打开Code Runner设置，将地址复制进去

2. 两种运行方式
    
    ① 鼠标悬浮代码块，右上角出现 ▶️ **Run** 按钮，点击运行
    
    ② 选中代码块，使用快捷键（默认可自定义）
    
3. 运行结果展示：代码块下方出现输出窗口
    

## 四、插件关键设置翻译（Settings → Code Runner）

1. **Show run button on code blocks**
    
    在代码块上显示运行按钮（你最常用的开关）
2. **Output position**
    
    输出位置：

- Below code block：代码块下方（推荐）
- Separate view：单独侧边面板

3. **Clear output before running**
    
    每次运行前清空上次输出
4. **Timeout**
    
    代码超时时间，防止死循环卡死 Obsidian
5. **Custom command templates**
    
    【最重要】自定义运行命令模板
    
    不同语言调用什么程序在这里配置。

### 示例模板（Python）

默认一般是：

`python "$filename"`

> `$filename` = 插件自动生成的临时代码文件

## 五、常见踩坑 & 解决

### 1. 点击运行报错：command not found

✅ 原因：语言程序没加入系统 PATH

✅ 方案：两种选择

1）把解释器路径写入系统环境变量

2）在插件模板写完整绝对路径

例：`"C:\Python311\python.exe" "$filename"`

### 2. 中文输出乱码

Windows 平台常见：

在 python 模板增加编码参数

`python -X utf8 "$filename"`

### 3. 无法输入交互代码（input ()）

❗Code Runner **不支持交互式输入**

像 `input()`、scanf 需要控制台输入的代码跑不通，属于插件限制，无法解决。

### 4. 代码修改后运行，结果不变

插件会生成临时文件；开启 `Clear output before running`，同时检查是否缓存。

## 六、区分两个容易混淆插件

- **Code Runner**：运行外部本地语言（Python/C++ 等，依赖本机环境）
- **Dataview / JS Runner**：只运行 JavaScript，不需要额外环境


另外提醒：

不要在 Obsidian 打开的时候同时开大量重型插件，Code Runner 启动外部进程，容易出现卡顿。