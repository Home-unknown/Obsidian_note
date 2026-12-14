# 一、编译预处理指令

预处理指令在**编译之前**由预处理器处理，以 `#` 开头，不属于 C++ 语句，行尾**不需要分号**。常见的三类：文件包含、宏定义、条件编译。

## 1. 文件包含 #include
把指定文件的内容插入到当前位置。

```cpp
#include <iostream>    // 包含系统头文件，用尖括号
#include "my.h"        // 包含自定义头文件，用双引号（先找当前目录）
```

## 2. 宏定义 #define
用标识符代替一串文本，预处理时做简单的**文本替换**（注意：不做类型检查）。

```cpp
#include <iostream>
using namespace std;

#define PI 3.14159              // 无参宏（宏常量）
#define S(r) (PI * (r) * (r))   // 有参宏：注意每个参数和整体都要加括号

int main()
{
    cout << S(3) << endl;       // 替换成 (3.14159 * (3) * (3))

    system("pause");
    return 0;
}
```

> 在 C++ 中更推荐用 `const` 常量代替宏常量、用 `inline` 函数代替有参宏，因为宏只是文本替换、没有类型检查，容易出错。

## 3. 条件编译
根据条件决定某段代码是否参与编译，常用于头文件防重复包含、跨平台代码。

```cpp
// 头文件守卫（防止头文件被重复包含）——头文件标准写法
#ifndef MY_HEADER_H      // 如果没有定义 MY_HEADER_H
#define MY_HEADER_H      // 定义它

// ... 头文件内容 ...

#endif                   // 结束条件编译
```

其他常见形式：

```cpp
#if 常量表达式        // 若表达式非 0，编译下面代码
    // 代码 A
#elif 常量表达式
    // 代码 B
#else
    // 代码 C
#endif

#ifdef 宏名          // 若该宏已定义，则编译下面代码
    // 代码
#endif

#ifndef 宏名         // 若该宏未定义，则编译下面代码
    // 代码
#endif
```

# 二、extern 外部变量/函数

一个程序常分成多个 `.cpp` 文件。默认情况下，**全局变量和函数具有外部链接性**，在其他文件里只要声明一下就能用。`extern` 就是用来声明"这个东西定义在别的文件里"。

```cpp
// ---------- file1.cpp ----------
#include <iostream>
using namespace std;

int globalVar = 100;          // 全局变量定义

int add(int a, int b)         // 函数定义
{
    return a + b;
}
```

```cpp
// ---------- file2.cpp ----------
#include <iostream>
using namespace std;

extern int globalVar;               // 声明：globalVar 在别的文件里定义
extern int add(int a, int b);       // 声明：add 在别的文件里定义

int main()
{
    cout << globalVar << endl;      // 100
    cout << add(3, 4) << endl;      // 7

    system("pause");
    return 0;
}
```

> 说明：
> - `extern` 是**声明不是定义**，不分配内存；定义才分配内存。一个变量可以多处声明，但只能定义一次。
> - 如果希望全局变量只在本文件内可见，加 `static` 即可（`static int x;` 变为内部链接）。
> - 更好的多文件组织方式：把声明写在头文件里（配合头文件守卫），各个 `.cpp` 都 `#include` 该头文件。关于函数分文件的写法，参见本目录 P6 函数分文件的编写.md。
