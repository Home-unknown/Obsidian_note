
**MinGW‑w64 = Minimalist GNU for Windows‑64**

它是把 Linux 上大名鼎鼎的 **GCC(GNU 编译器集合)** 移植到 Windows 的工具。

- 作用：在 Windows 上编译 C / C++ 代码
- 开源免费，不需要安装庞大的 Visual Studio
- 大学 C 语言课程、算法刷题非常常用

> ⚠️区分老版本 MinGW（已经停止维护，只支持 32 位），
> **MinGW‑w64 是它的升级版，支持 64 位 Windows**。

## 核心组件（解压后 bin 文件夹里面）

1. **gcc.exe**：C 语言编译器（你 Obsidian Code‑Runner 要用的）
2. **g++.exe**：C++ 语言编译器
3. **gdb.exe**：调试器，可以断点调试代码
4. mingw32‑make.exe：make 构建工具

## 下载的版本参数解读

`x86_64‑16.1.0‑release‑posix‑seh‑ucrt‑rt_v14‑rev1.7z`

- `x86_64`：输出**64 位程序**，适配现在所有 Win10/Win11 电脑
- `posix`：启用 posix 线程，支持`pthread.h`多线程库，写多线程 C 代码不会报错，**大学课程优先选这个**
- `seh`：异常处理模型，Windows 原生，程序崩溃堆栈信息完整
- `ucrt`：使用 Windows 现代 UCRT 运行库，新版系统兼容性好；旧的`msvcrt`是老旧运行库，不推荐
- `16.1.0`：GCC 版本号，版本越高对 C17/C23 新标准支持越好

## 和 VS 的 MSVC (cl.exe) 对比

|项目|MinGW‑w64(gcc)|Visual‑Studio MSVC(cl.exe)|
|---|---|---|
|体积|几十 MB，解压即用|几个 GB，需要安装 VS 组件|
|标准|遵循 GNU C 标准，高校教学主流|微软自家 C 拓展，部分语法不一样|
|环境依赖|独立，普通 cmd 直接运行|需要特殊 VS 命令行环境，普通终端经常找不到头文件|
|适合 Obsidian Code‑Runner|✅非常适配，几乎零环境坑|❌坑多，普通终端很难加载完整环境变量|

## 目录结构（解压后）

```
C:\mingw64
├─ bin          ←重点！gcc.exe在这里
├─ include      ←C语言头文件 stdio.h stdlib.h
├─ lib          ←系统库文件
└─ share
```

## 使用两种方式

### 1. Obsidian Code‑Runner

配置命令：

```
cd $dir && gcc $fileName -o $fileNameWithoutExt && $fileNameWithoutExt.exe
```

程序路径指向：`C:\mingw64\bin\gcc.exe`

### 2. cmd 手动编译

打开 cmd：

```
#编译 hello.c，输出 hello.exe
gcc hello.c -o hello
hello.exe
```

## ⚠️避坑要点

1. **路径绝对不能带中文、空格**
    
    ❌ `C:\Program Files\mingw64`（Program Files 中间有空格，编译会出错）
    
    ✅ `C:\mingw64`
    
2. 下载后缀是`.7z`，需要 7‑zip 软件解压，Windows 自带解压对 7z 支持差。
    
3. 不要把 bin 加入系统 PATH 环境变量也可以，Code‑Runner 直接写完整路径即可。
    

## 缺点

1. 没有图形化调试界面，调试需要 gdb 命令行；
2. Windows 平台专属 API（MFC、部分 Windows 系统调用）支持不如 MSVC；
3. 如果你要做 Windows 桌面窗口程序，优先 VS；**写标准 C 语言、算法刷题，MinGW‑w64 完胜**。
