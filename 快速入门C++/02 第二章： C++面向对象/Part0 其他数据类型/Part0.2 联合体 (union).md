联合体（共用体）：
**多个成员共享同一块内存空间**，同一时刻**只能有效使用其中一个成员**。内存大小等于**占空间最大的那个成员的大小**。

## 语法示例

```cpp
#include <iostream>
using namespace std;

union Data
{
    int     i;
    double  d;
    char    c;
};
```

- `int`占 4 字节，`double`占 8 字节，`char`占 1 字节
- 整个联合体占用内存 = **8 字节（最大成员 double 的大小）**
- `i`、`d`、`c`全部从**同一个内存起始地址**开始存放。

### 使用

```cpp
#include <iostream>
using namespace std;

union Data
{
    int     i;
    double  d;
    char    c;
};

int main()
{
    Data u;
    u.d = 3.14;
    cout << u.d << endl;

    u.i = 100;   // 给i赋值，会覆盖掉d原来的数据！
    cout << u.i << endl;

    //❗此时再读取u.d，数据已经被破坏，结果是乱码
    return 0;
}
```

> 核心规则：**写其中一个成员，其他成员数据就失效**，不要同时读取多个。

## 联合体 + 结构体 组合

```cpp
struct Info
{
    int type;
    union Value
    {
        int    int_val;
        double dou_val;
        char   ch_val;
    }v;
};
```

- `type`标记现在联合体里面存的是什么类型：
    - `type=0` → 使用`v.int_val`
    - `type=1` → 使用`v.dou_val`
    - `type=2` → 使用`v.ch_val`

> 必须自己用外部变量记录当前联合体哪个成员有效，union 本身不会记住。

## union 与 struct 核心对比（必背考点）

表格

|项目|struct 结构体|union 联合体 (共用体)|
|---|---|---|
|内存布局|每个成员拥有独立内存，互不重叠|所有成员**共享同一块内存，互相覆盖**|
|总大小|所有成员大小相加，再加内存对齐|等于**最大成员的大小**|
|同时可用|所有成员同时有效|**同一时间只能一个成员有效**|

## 典型用途

1. **类型双关**：查看同一个字节的不同解读（比如把 int 按二进制字节拆开看）
2. 节省内存：同一时刻只用其中一份数据时，减少内存开销
3. 硬件底层编程、协议解析

## 重要坑点

1. 给一个成员赋值，别的成员的值直接被覆盖，读出来是垃圾值。
2. C++ 的`union`里面尽量不要放复杂对象（string），容易出问题，一般只用基础类型 int /double/char。
3. union**没有类型记忆**，你必须自己额外变量记录当前哪个成员是合法的。