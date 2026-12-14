子类继承父类后，当创建子类对象后，也会调用父类的构造函数

父类和子类的构造顺序谁先谁后？

## 代码
```cpp
#include<iostream>
using namespace std;

class Base
{
public:
	Base()
	{
		cout << "Base的构造函数" << endl;
	}

	~Base()
	{
		cout << "Base的析构函数" << endl;
	}
};

class Son :public Base
{
public:
	Son()
	{
		cout << "Son的构造函数" << endl;
	}

	~Son()
	{
		cout << "Son的析构函数" << endl;
	}
};

void test01()
{
//	Base b;

	//继承中的构造和析构顺序如下:
	//先构造父类，再构造子类，析构的顺序与构造的顺序相反
	Son s;
}

int main()
{
	test01();

	system("pause");

	return 0;
}
```

## 派生类构造向基类传参

派生类的构造函数要在**初始化列表**里把参数传给基类构造函数 (委托构造)：

```cpp
class B {
public:
	B(int i) { cout << "B(" << i << ")" << endl; }
};

class C : public B {
	int c;
public:
	C(int i, int j) : B(i), c(j) {}   // 先调 B(i)，再初始化成员 c
};
```

## 构造顺序由"声明顺序"决定

执行顺序固定为：

1. 基类构造函数（有多个基类时，按**继承声明时的从左到右**顺序）；
2. 成员对象构造函数（按**类中声明的先后**顺序）；
3. 派生类自己的构造函体。

> 这个顺序与**初始化列表的书写顺序无关**。把初始化列表写反也不会改变实际执行顺序，但可能产生"用未初始化的成员去初始化另一个成员"的隐患，所以建议按声明顺序写。

## 派生类的复制构造函数

- 不写时，编译器隐含生成：先调用基类的复制构造函数，再复制派生类新增的成员。
- 自己写时，**必须显式给基类传参**，因为基类的复制构造形参是基类引用，实参可以是派生类对象：

```cpp
class B { /* ... */ };
class C : public B {
	int c;
public:
	C(const C& c1) : B(c1), c(c1.c) {}   // 把 c1 交给基类复制构造
};
```