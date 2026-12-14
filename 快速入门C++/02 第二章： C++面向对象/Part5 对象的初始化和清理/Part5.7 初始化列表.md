1. **作用：**
	- C++提供初始化列表语法，用来初始化属性
2. **语法：**	
	- `构造函数(): 属性1(值1)，属性2(值2)，... {}`

```cpp
#include<iostream>
using namespace std;

class Person
{
public:

	//传统初始化操作
//	Person(int a, int b, int c)
//	{
//		m_A = a;
//		m_B = b;
//		m_C = c;
//	}

	//初始化列表 初始化属性
	Person(int a,int b,int c) :m_A(a), m_B(b), m_C(c)		//注意“:”位置
	{
	}

	int m_A;
	int m_B;
	int m_C;
};

void test01()
{
	//Person p(10, 20, 30);

	Person p(30,20,10);
	cout << "m_A = " << p.m_A << endl;
	cout << "m_B = " << p.m_B << endl;
	cout << "m_C = " << p.m_C << endl;
}

int main()
{
	test01();

	system("pause");

	return 0;
}
```

## 常数据成员只能用初始化列表

用 `const` 修饰的数据成员叫**常数据成员**，只能在构造函数的初始化列表中初始化，在函数体内赋值会编译报错：

```cpp
class A {
	const int id;        // 常数据成员
public:
	A(int i) : id(i) {}  // 正确：初始化列表
	// A(int i) { id = i; }   // 错误：函数体内不能给 const 成员赋值
};
```

> 引用成员、没有默认构造函数的类类型成员，也同样**必须在初始化列表中初始化**。