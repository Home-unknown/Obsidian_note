静态成员就是在成员变量和成员函数前加上关键字 **“static”**，称为 静态成员

- 静态成员分为：
	1. 静态成员变量：
		- 所有对象共享同一份数据
		- 在编译阶段分配内存
		- 类内声明，类外初始化
	2. 静态成员函数：
		- 所有对象共享同一个函数
		- 静态成员函数只能访问静态成员变量

```cpp
#include<iostream>
using namespace std;

class Person
{
public:
	static int m_A;			//类内声明

//静态成员变量也有访问权限
private:
	static int m_B;
};

int Person::m_A  =100;		//类外初始化

int Person::m_B = 100;

void test01()
{
	Person p1;
	cout << p1.m_A << endl;		//100

	Person p2;
	p2.m_A = 200;				//所有对象共享同一份数据:m_A     200

	cout << p1.m_A << endl;     //200
}

void test02()
{
	//静态成员变量，不属于某个对象，因为所有对象都共享同一份数据
	//因此静态成员变量有两种访问方式:

	//1.通过对象进行访问
	Person p;
	cout << p.m_A << endl;

	//2.通过类名进行访问
	cout << Person::m_A << endl;

//	cout << Person::m_B << endl;       //类外不可访问
}

int main()
{
	test01();

	test02();

	system("pause");

	return 0;
}
```

## 补充 1：C++11 允许 static const 整型成员类内初始化

```cpp
class A {
public:
	static const int N = 10;   // C++11：整型/枚举类型的 static const 可在类内初始化
	int arr[N];                // 直接当常量用，无需类外再定义
};
```

> 只有**整型、字符型、枚举类型**的 `static const` 成员能做类内初始化。如果程序里取了它的地址，C++11 仍要求类外再提供定义；C++17 起可以直接用 `inline static constexpr`，无需类外定义。

## 补充 2：静态成员函数访问非静态成员

静态成员函数没有 `this` 指针，**只能访问静态成员**。若确实要访问某个对象的非静态成员，必须通过参数把对象传进来：

```cpp
class A {
public:
	int v = 0;
	static void setV(A& a, int x) { a.v = x; }   // 通过对象访问非静态成员
};

A a;
A::setV(a, 10);
```