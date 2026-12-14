# 一、typedef 与 using（类型别名）

给已有的类型起一个新的名字，方便书写、增强可读性。

```cpp
#include <iostream>
using namespace std;

int main()
{
    // 1. typedef 传统写法：typedef 原类型 新名字;
    typedef unsigned int UINT;      // UINT 就是 unsigned int
    typedef int* IntPtr;            // IntPtr 就是 int 指针

    UINT a = 100;                   // 等价于 unsigned int a = 100;
    IntPtr p = &a;                  // 等价于 int* p = &a;
    cout << "a = " << a << ", *p = " << *p << endl;

    // 2. using 别名（C++11 更推荐的写法）
    using ULL = unsigned long long;
    ULL b = 1234567890123;
    cout << "b = " << b << endl;

    system("pause");
    return 0;
}
```

# 二、auto 类型推断（C++11）

`auto` 让编译器**根据初始值自动推断**变量的类型，初始化时必须有值，多用于类型名较长或难写的情况。

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main()
{
    auto i = 10;        // int
    auto d = 3.14;      // double
    auto s = "abc";     // const char*
    auto ch = 'A';      // char

    // 迭代器类型名很长，用 auto 简化
    vector<int> v = { 1, 2, 3 };
    for (auto it = v.begin(); it != v.end(); ++it)
    {
        cout << *it << " ";          // 输出 1 2 3
    }
    cout << endl;

    system("pause");
    return 0;
}
```

> 注意：`auto` 会**丢弃**引用和顶层 const，需要保留时要显式写 `auto&` 或 `const auto&`。

# 三、decltype 类型推断（C++11）

`decltype(表达式)` 得到**表达式的类型**，但**不计算**表达式的值，常用来声明与已有变量/表达式类型一致的变量。

```cpp
#include <iostream>
using namespace std;

int main()
{
    int a = 10;
    double b = 2.5;

    decltype(a) c = 20;          // c 的类型是 int
    decltype(a + b) d = 0;       // d 的类型是 double（int+double 提升为 double）

    cout << "c = " << c << ", d = " << d << endl;

    // 与 auto 的区别：decltype 会保留引用和顶层 const
    const int x = 5;
    decltype(x) y = 6;           // y 是 const int
    auto z = x;                  // z 是 int（auto 丢弃 const）

    system("pause");
    return 0;
}
```

| 对比 | auto | decltype |
| --- | --- | --- |
| 依据 | 初始化的**值**推断 | 括号内**表达式**的类型 |
| 是否求值 | 用初始值 | 不求值 |
| 引用/const | 丢弃 | 保留 |

# 四、范围 for 循环（C++11）

用 `for (类型 变量 : 容器)` 遍历容器/数组的每一个元素，比传统下标或迭代器更简洁。

```cpp
#include <iostream>
using namespace std;

int main()
{
    int arr[5] = { 1, 2, 3, 4, 5 };

    // 只读遍历：auto 会拷贝每个元素
    for (auto x : arr)
    {
        cout << x << " ";       // 输出 1 2 3 4 5
    }
    cout << endl;

    // 修改元素：必须用引用 auto&
    for (auto& x : arr)
    {
        x *= 2;                 // 每个元素翻倍
    }

    for (auto x : arr)
    {
        cout << x << " ";       // 输出 2 4 6 8 10
    }
    cout << endl;

    system("pause");
    return 0;
}
```

> 范围 for 也可遍历 `string`、`vector` 等标准库容器。
