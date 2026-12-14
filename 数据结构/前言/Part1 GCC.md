## 1. GCC 是什么？

**GCC = GNU Compiler Collection（[[Part4 GNU]] 编译器套件）**

简单说：**把你写的 C 语言文本代码，翻译成电脑 CPU 能识别的程序**。

常见的 `.c` 文件只是人类看得懂的文字，电脑无法直接运行，必须依靠编译器翻译。

MinGW-w64 里面的 `gcc.exe` 就是移植到 Windows 平台的 GCC。

> 区分：

- `gcc` → **专门编译 C 语言**
- `g++` → **编译 C++ 语言**

## 2. GCC 处理 C 语言完整 4 个阶段（非常重要）

以 `test.c` 举例

1. **预处理**：展开`#include`、删除注释、处理`#define`宏
2. **编译**：C 代码 → 汇编代码
3. **汇编**：汇编代码 → 机器目标文件（`.o`）
4. **链接**：把目标文件 + 系统库（比如`printf`函数）合并，生成最终可执行 `.exe`

平时一条命令：

```
gcc test.c -o test.exe
```

这条命令会**自动走完上面全部四步**。

## 3. 基础常用命令（你 Obsidian Code Runner 底层就是这条指令）

```
# 编译test.c，输出test.exe
gcc test.c -o test.exe

# 运行程序
test.exe
```

## 4. GCC 常用参数（后续写代码大概率会用到）

- `-o xxx`：指定生成程序名字
    
    `gcc main.c -o hello`
- `-Wall`：开启全部警告（强烈建议打开，找出隐藏 bug）
    
    `gcc main.c -o hello -Wall`
- `-std=c17`：指定 C 语言标准（现代 C 规范）
    
    `gcc main.c -o hello -std=c17 -Wall`

## 5. 和场景关联

Obsidian Code Runner 配置指令：

```
cd $dir && gcc $fileName -o $fileNameWithoutExt && $fileNameWithoutExt.exe
```

拆解含义：

1. `cd $dir`：切换到代码文件所在文件夹
2. `gcc $fileName -o $fileNameWithoutExt`：调用 gcc 编译 C 文件
3. `$fileNameWithoutExt.exe`：运行编译出来的程序

## 6. 容易混淆知识点

1. C 语言 **不是 GCC 创造的**
    
    C 是语言标准；**GCC 只是实现这个标准的编译器**。
    
    别的编译器：MSVC (cl.exe)、Clang，同样可以编译 C 语言。
    
2. 代码语法报错是谁提示的？
    
    是 **GCC 编译器** 解析代码发现语法错误，然后输出报错信息（你之前 Obsidian 看到的红色报错）。
    

## 7. 举个完整示例

源代码 hello.c

运行

```
#include <stdio.h>
int main()
{
    printf("Hello World");
    return 0;
}
```

编译：

```
gcc hello.c -o hello.exe -Wall -std=c17
```

执行：

```
hello.exe
```

输出：`Hello World`