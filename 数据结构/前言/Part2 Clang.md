**Clang**是 C / C++ / Objective‑C 的编译器前端，基于 LLVM 项目，替代 GCC。

- 编译器前端：做词法分析、语法解析、报错提示；
- LLVM：后端，生成机器码、优化。

## 和 GCC 对比

1. **报错信息友好**：Clang 错误提示彩色、精确，标出出错位置，新手调试更舒服。
2. **编译速度更快**：普通项目编译一般快于 GCC。
3. **跨平台**：macOS 默认编译器；Linux、Windows 都可以安装。
4. **兼容 GCC**：大部分 GCC 参数可以直接拿给 clang 使用。

## 常用命令

```
# 编译C程序
clang main.c -o main

# 编译C++
clang++ main.cpp -o main

# 开启警告（强烈建议）
clang -Wall -Wextra main.c -o main
```

> macOS：没有 gcc，终端输入 `gcc` 实际调用的就是 clang。

## 相关工具链

- `clang‑tidy`：静态代码检查，找代码 bug、代码风格问题
- `clang‑format`：自动格式化 C/C++ 代码
- `LLDB`：配套调试器，相当于 GDB

