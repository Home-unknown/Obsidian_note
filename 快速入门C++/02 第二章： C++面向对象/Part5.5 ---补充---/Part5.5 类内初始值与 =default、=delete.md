# 一、类内初始值

C++11 允许在声明数据成员时直接给出初值，称为**类内初始值**。创建对象时用它来初始化数据成员；没有类内初始值的成员会被默认初始化（基本类型的值是不确定的）。

```cpp
class Clock {
public:
	void showTime() { cout << hour << ":" << minute << ":" << second << endl; }
private:
	int hour = 0;      // 类内初始值
	int minute = 0;
	int second = 0;
};
```

# 二、默认构造函数

调用时可以不需要实参的构造函数，有两种形式：

1. 参数表为空的构造函数：`Clock();`
2. 全部参数都有默认值的构造函数：`Clock(int h = 0, int m = 0, int s = 0);`

> 这两种**同时出现会编译错误**，因为它们都算"默认构造函数"，会产生调用歧义。

# 三、隐含生成的构造函数

如果程序员一个构造函数都没写，编译器会在需要时自动生成一个默认构造函数：

- 参数列表为空，函数体为空；
- 如果类内有类内初始值，则用类内初始值初始化；
- 否则以默认方式初始化（基本类型的值不确定）。

# 四、=default 与 =delete

- `=default`：类中**已定义**构造函数后，编译器不再隐含生成默认构造函数；如果仍想要，就用 `=default` 显式要求编译器生成。
- `=delete`：禁止某个函数被调用（C++11）。常用于禁止对象的复制构造。

```cpp
#include<iostream>
using namespace std;

class Point {
public:
	Point(int xx = 0, int yy = 0) : x(xx), y(yy) {}   // 自定义构造函数
	Point() = default;                                  // 让编译器仍生成默认构造函数
	Point(const Point& p) = delete;                     // 禁止复制构造
private:
	int x, y;
};

int main()
{
	Point p1;              // 调用默认构造函数
	Point p2(3, 4);        // 调用有参构造函数
	// Point p3(p2);       // 错误：复制构造已被 delete

	system("pause");
	return 0;
}
```

> C++98 的做法是把复制构造函数声明为 `private` 且不实现；C++11 直接用 `=delete` 更清晰。
