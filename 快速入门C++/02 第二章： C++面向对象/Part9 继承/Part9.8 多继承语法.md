C++允许一个类继承多个类

语法：`class 子类 : 继承方式  父类1,  继承方式  父类2...`

多继承可能会引发父类中有同名成员出现，需要加作用域区分

C++实际开发中不建议用多继承

```cpp
#include<iostream>
using namespace std;

class Base1
{
public:
	Base1()
	{
		m_A = 100;
	}

	int m_A = 0;
};

class Base2
{
public:
	Base2()
	{
		m_A = 200;
	}

	int m_A = 0;
};

class Son : public Base1, public Base2
{
public:
	Son()
	{
		m_C = 300;
		m_D = 400;
	}

	int m_C = 0;
	int m_D = 0;
};

void test01()
{
	Son s;

	cout << "Bytes = " << sizeof(s) << endl;

	cout << s.Base1::m_A << endl;

	cout << s.Base2::m_A << endl;
}

int main()
{
	test01();

	system("pause");

	return 0;
}
```

## 同名成员与二义性

多继承时，如果两个基类有同名成员，在派生类中直接用名字访问会产生**二义性**，编译器不知道该用哪一个。解决办法有两种：

1. 用**类名限定**：`对象名.基类名::成员名`；
2. 在派生类中**再定义一个同名成员**，把两个基类的版本都屏蔽掉。

```cpp
class A { public: void f() { cout << "A::f" << endl; } };
class B { public: void f() { cout << "B::f" << endl; } };

class C : public A, public B { };

int main()
{
	C c;
	// c.f();          // 错误：二义性
	c.A::f();          // 明确用 A 的版本
	c.B::f();          // 明确用 B 的版本
	return 0;
}
```