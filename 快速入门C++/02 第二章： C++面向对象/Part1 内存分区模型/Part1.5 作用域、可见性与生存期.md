# 一、作用域

**作用域**指标识符（变量、函数、类等名字）在程序中**有效的范围**。
C++ 中常见的作用域有：

| 作用域 | 说明 | 示例 |
| --- | --- | --- |
| 函数原型作用域 | 函数声明中形参的有效范围，只到声明结束 | `int add(int a, int b);` 中 a、b |
| 局部作用域（块作用域） | 在一对 `{}` 内定义的变量，只在块内有效 | 函数体、if/for 语句块内 |
| 类作用域 | 类的成员，从类体内可见 | `class A { int x; }` 中 x |
| 文件作用域（全局作用域） | 在函数外定义的全局变量/函数，整个文件可见 | 函数外的 `int g = 1;` |
| 命名空间作用域 | 命名空间内的名字，在命名空间内有效 | `namespace std { ... }` |

```cpp
#include <iostream>
using namespace std;

int global = 100;        // 文件作用域（全局变量）

void func(int a)         // a 属于函数原型作用域（也是局部作用域）
{
    int b = 10;          // 局部作用域（函数体块内）
    cout << "b = " << b << endl;
}

int main()
{
    int c = 20;          // 局部作用域
    {
        int c = 30;      // 内层块重新定义 c，遮蔽外层的 c
        cout << "内层 c = " << c << endl;   // 30
    }
    cout << "外层 c = " << c << endl;       // 20
    cout << "global = " << global << endl;  // 100
    func(1);

    system("pause");
    return 0;
}
```

# 二、可见性

**可见性**指在某个位置能不能"看到/使用"某个标识符。规则是：

- 标识符在其作用域内可见，作用域外不可见。
- 内层作用域若声明了**同名**标识符，会**遮蔽**外层的同名标识符（如上面内层 `c` 遮住外层 `c`）。
- 被遮蔽的全局变量可用作用域运算符 `::` 访问：`::global`。

```cpp
#include <iostream>
using namespace std;

int x = 1;     // 全局变量 x

int main()
{
    int x = 2;             // 局部变量 x，遮蔽全局 x
    cout << x << endl;     // 2（局部）
    cout << ::x << endl;   // 1（用 :: 访问被遮蔽的全局变量）

    system("pause");
    return 0;
}
```

# 三、生存期（对象的生存期）

**生存期**指对象从诞生到消亡的这段时间，分为**静态生存期**和**动态生存期**。

| 生存期 | 说明 | 分配位置 | 典型对象 |
| --- | --- | --- | --- |
| 静态生存期 | 与程序运行期相同，程序结束才消亡 | 全局区（静态存储区） | 全局变量、`static` 局部变量 |
| 动态生存期 | 进入作用域诞生、离开作用域消亡 | 栈区 | 普通局部变量 |

```cpp
#include <iostream>
using namespace std;

int globalVar = 10;        // 静态生存期：全局变量，程序开始前分配，程序结束才释放

void func()
{
    static int count = 0;  // 静态生存期：static 局部变量，只初始化一次，值保留
    int temp = 0;          // 动态生存期：每次进入函数创建，离开函数销毁

    count++;
    temp++;
    cout << "count = " << count << ", temp = " << temp << endl;
}

int main()
{
    func();   // count = 1, temp = 1
    func();   // count = 2, temp = 1（temp 每次重新创建）
    func();   // count = 3, temp = 1

    system("pause");
    return 0;
}
```

> 小结：
> - `static` 局部变量作用域仍是局部（函数内），但**生存期是静态的**（值在多次调用间保留），两者并不等同。
> - 全局变量作用域是文件级，生存期是静态的。
> - 普通局部变量作用域是块级，生存期是动态的。

# 四、命名空间作用域

命名空间用来把一批相关的名字组织在一起，避免与全局名字冲突。

```cpp
namespace MySpace { int x = 1; }   // 声明命名空间

MySpace::x = 2;                    // 用 命名空间::名字 访问
using MySpace::x;                  // using 声明：只引入一个名字
x = 3;                             // 此后可直接用 x

using namespace MySpace;           // using 指令：让整个命名空间的名字都可见
x = 4;

namespace { int hidden; }          // 匿名命名空间：里面的名字只在当前源文件可见
```

要点：

- `using 声明`只引入**一个**名字；`using 指令`让整个命名空间的全部名字可见。
- 同一个命名空间可以在多个文件中重复打开（分段定义）。
- 匿名命名空间里的名字**只在本源文件可见**，相当于给全局变量加 `static`。
- 全局命名空间没有名字，用 `::x` 访问被局部同名变量遮蔽的全局变量。
