# 一、对象数组的概念

和基本类型的数组一样，可以把同类的多个对象放在一个数组里，每个元素都是一个对象。对象数组的元素需要调用**构造函数**来初始化。

# 二、定义与初始化

```cpp
#include <iostream>
#include <string>
using namespace std;

class Student
{
public:
    // 构造函数（带默认参数，可作默认构造使用）
    Student(string name = "", int age = 0) : m_name(name), m_age(age)
    {
        cout << "构造 " << m_name << endl;
    }

    // 析构函数
    ~Student()
    {
        cout << "析构 " << m_name << endl;
    }

    void show()
    {
        cout << m_name << " " << m_age << " 岁" << endl;
    }

private:
    string m_name;
    int m_age;
};

int main()
{
    // 1. 用初始化列表显式初始化每个元素
    Student s1[3] = { Student("张三", 18), Student("李四", 19), Student("王五", 20) };

    for (int i = 0; i < 3; i++)
    {
        s1[i].show();
    }
    cout << "----------------" << endl;

    // 2. 无参构造：元素都用默认构造函数初始化
    Student s2[2];          // 两个元素都调用默认构造（name 为空、age 为 0）

    // 3. 部分初始化：未列出的元素用默认值
    Student s3[2] = { Student("赵六", 21) };   // 第 0 个用 21 岁赵六，第 1 个用默认值

    cout << "----------------" << endl;

    system("pause");
    return 0;
}
```

> 注意：
> - 对象数组**必须有无参（默认）构造函数**，否则没法给"未显式初始化的元素"构造，编译会报错。
> - 如果没有定义任何构造函数，编译器会提供默认构造函数，此时可以正常写 `Student s[3];`。
> - 如果只定义了带参数的构造函数（没定义无参构造），则必须给每个元素提供参数，不能写 `Student s[3];`。

# 三、对象数组的析构

程序结束（或离开作用域）时，数组中的**每个元素都会调用一次析构函数**，先构造的后析构。

```cpp
#include <iostream>
using namespace std;

class Demo
{
public:
    int id;
    Demo(int n) : id(n) { cout << "构造 " << id << endl; }
    ~Demo()             { cout << "析构 " << id << endl; }
};

int main()
{
    {
        Demo arr[3] = { Demo(1), Demo(2), Demo(3) };
        // 离开此块时，按 3、2、1 的顺序析构
    }
    cout << "已离开作用域" << endl;

    system("pause");
    return 0;
}
```

# 四、用对象数组存多行数据（配合范围 for）

```cpp
#include <iostream>
#include <string>
using namespace std;

class Point
{
public:
    int x, y;
    Point(int a = 0, int b = 0) : x(a), y(b) {}
    void show() { cout << "(" << x << ", " << y << ") "; }
};

int main()
{
    Point pts[3] = { Point(1, 2), Point(3, 4), Point(5, 6) };

    for (auto& p : pts)      // 范围 for 遍历对象数组
    {
        p.show();
    }
    cout << endl;

    system("pause");
    return 0;
}
```
