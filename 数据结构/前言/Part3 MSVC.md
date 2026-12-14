**MSVC(Microsoft Visual C++)**，微软的 C/C++ 编译器套件，Windows 平台原生编译器，Visual Studio 内置。

可编译 C、C++，部分支持 C17、C23，完整支持 C++17/20/23。

## 核心程序

- `cl.exe`：MSVC 编译器本体，命令行编译工具
- `link.exe`：微软链接器，负责把 obj 目标文件合成 exe/dll

> VS 点 “生成”，底层就是调用 `cl.exe` + `link.exe`

## 和 Clang / GCC 关键区别

1. **平台绑定**
    
    MSVC 主要面向 Windows；不原生支持 Linux/macOS。
    
    Clang/GCC 跨全平台。
    
2. **标准兼容**
    
    新版 MSVC 对现代 C++ 标准完善；老版本对 C 标准支持偏弱（早期 C89 为主）。
    
3. **编译参数不一样**
    

- GCC/Clang：`-Wall -O2 -g`
- MSVC：`/W4 /O2 /Zi`（斜杠开头，不是减号）

4. **运行时库 CRT**
    
    MSVC 特有：静态 / 动态 CRT，Debug/Release 版本，这是 Windows 开发踩坑重灾区。

- `/MD`：动态 CRT Release
- `/MDd`：动态 CRT Debug
- `/MT`：静态 CRT Release（打包 exe 不用依赖系统 dll）
- `/MTd`：静态 CRT Debug

## 命令行简单示例（需要先打开 VS 的 x64 开发者命令提示符）

```
# 编译C++
cl main.cpp
# 输出 main.obj + main.exe

# 开启最高警告，Release静态编译
cl /W4 /MT /O2 main.cpp
```

## 三者速记

|编译器|平台|典型工具链|
|---|---|---|
|MSVC|Windows|cl.exe + link.exe + CRT|
|Clang|Windows/Linux/macOS|clang/clang++ + lld 链接器 + LLDB|
|GCC|Linux/macOS/MinGW‑GCC for Windows|gcc/g++ + ld 链接器 + gdb|

### 补充

Windows 上也可以用 **Clang‑CL**：语法兼容 MSVC 参数，用 Clang 前端 + LLVM 后端，可以替代 cl.exe，既能用 MSVC 的项目，又拥有 clang 友好报错。

## 简单区分

- GCC：GNU 的编译器套件
- Clang：前端，LLVM 做后端
- MSVC：Windows Visual Studio 的编译器