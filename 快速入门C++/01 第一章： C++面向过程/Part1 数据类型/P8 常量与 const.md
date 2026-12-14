# 一、整型常量

按书写方式分为三种进制（值都一样，只是写法不同）：

```cpp
#include <iostream>
using namespace std;

int main()
{
    int a = 255;      // 十进制
    int b = 0377;     // 八进制：以 0 开头
    int c = 0xff;     // 十六进制：以 0x 开头（大小写均可，如 0XFF）

    cout << a << endl;   // 输出 255（默认按十进制输出）
    cout << b << endl;   // 输出 255
    cout << c << endl;   // 输出 255

    system("pause");
    return 0;
}
```

# 二、实型（浮点）常量

浮点数默认为 `double` 类型。科学计数法写法如下：

```cpp
#include <iostream>
using namespace std;

int main()
{
    double a = 3.14;          // 普通写法
    double b = 0.000314;      // 普通写法

    double c = 3.14e-2;       // 科学计数法 = 3.14 * 10^(-2) = 0.0314
    double d = 3.14E2;        // 科学计数法 = 3.14 * 10^2   = 314

    cout << a << endl;
    cout << c << endl;        // 输出 0.0314
    cout << d << endl;        // 输出 314

    // 后缀 f/F 表示 float，后缀 l/L 表示 long double
    float  f = 3.14f;
    long double g = 3.14L;

    system("pause");
    return 0;
}
```

# 三、字符常量与转义字符

字符常量用单引号括起来，占 1 个字节，本质是它在 ASCII 表中的整数。

```cpp
#include <iostream>
using namespace std;

int main()
{
    char ch = 'A';
    cout << ch << endl;      // 输出 A
    cout << (int)ch << endl; // 输出 65（'A' 的 ASCII 码）

    // 常见转义字符（以反斜杠 \ 开头，表示特殊含义）
    char newline = '\n';     // 换行
    char tab     = '\t';     // 水平制表符
    char nullch  = '\0';     // 空字符，ASCII 码为 0，字符串的结束标志
    char back    = '\\';     // 反斜杠本身
    char quote   = '\'';     // 单引号本身

    cout << "Hello" << newline << "World" << endl;

    system("pause");
    return 0;
}
```

# 四、字符串常量 vs 字符常量

- 字符常量 `'A'`：占 1 个字节，本质是整数。
- 字符串常量 `"A"`：占 2 个字节，因为末尾会**自动补一个 `'\0'`（空字符）作为结束标志**。

```cpp
#include <iostream>
using namespace std;

int main()
{
    cout << sizeof('A') << endl;   // 输出 1（字符常量 1 个字节）
    cout << sizeof("A") << endl;   // 输出 2（"A" 是 'A' + '\0'）

    system("pause");
    return 0;
}
```

# 五、const 常量（只读变量）

`const` 修饰的变量一经初始化就**不能再被修改**，可以看成"只读变量"。定义时必须初始化。

```cpp
#include <iostream>
using namespace std;

int main()
{
    const int MAX = 100;    // 常量：定义时必须初始化
    // MAX = 200;           // 错误！const 变量不能修改

    const double PI = 3.1415926;
    cout << "MAX = " << MAX << ", PI = " << PI << endl;

    // const 指针：const 在 * 前，表示不能通过指针修改所指向的值
    int n = 10;
    const int* p = &n;      // 指向 const int 的指针
    // *p = 20;             // 错误！不能通过 p 修改 n
    p = &MAX;               // 正确：p 本身可以重新指向

    // 指向常量的常量指针：既不能改指向，也不能通过它修改值
    const int* const q = &n;

    system("pause");
    return 0;
}
```
