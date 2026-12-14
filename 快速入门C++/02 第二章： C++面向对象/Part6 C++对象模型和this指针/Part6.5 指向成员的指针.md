# 一、指向数据成员的指针

```cpp
类型说明符  类名::*指针名;        // 声明
指针名 = &类名::数据成员名;       // 指向某个公有数据成员
```

通过对象使用成员指针访问数据成员：

```cpp
对象名.*指针名          // 对象名 .* 成员指针
对象指针名->*指针名     // 对象指针 ->* 成员指针
```

# 二、指向函数成员的指针

```cpp
类型说明符  (类名::*指针名)(参数表);   // 声明
指针名 = &类名::函数成员名;            // 指向某个公有函数成员
```

通过对象使用成员函数指针调用函数：

```cpp
(对象名.*指针名)(参数表)
(对象指针名->*指针名)(参数表)
```

# 三、示例

```cpp
#include<iostream>
using namespace std;

class Point {
public:
	int m_a, m_b;
	Point(int a, int b) : m_a(a), m_b(b) {}
	int GetA() { return m_a; }
	int GetB() { return m_b; }
};

int main()
{
	Point p(4, 5);
	Point* p1 = &p;

	// 1. 数据成员指针
	int Point::* num_ptr = &Point::m_a;
	cout << p.*num_ptr << endl;        // 4
	cout << p1->*num_ptr << endl;      // 4

	// 2. 函数成员指针
	int (Point::* p_GetX)() = &Point::GetA;
	cout << (p.*p_GetX)() << endl;     // 4（对象名 + 成员指针）
	cout << (p1->*p_GetX)() << endl;   // 4（对象指针 + 成员指针）

	system("pause");
	return 0;
}
```

> 成员指针本身并不指向某个具体对象，它只是"成员在类中的偏移/入口"。所以调用时必须配合 `对象名.*` 或 `对象指针->*` 使用。
