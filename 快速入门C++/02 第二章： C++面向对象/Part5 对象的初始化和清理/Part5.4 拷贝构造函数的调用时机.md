C++中拷贝构造函数调用时机通常有三种情况：
1.使用一个已经创建完毕的对象来初始化一个新对象
2.值传递的方式给函数参数传值
3.以值方式返回局部对象

## 1. 使用一个已经创建完毕的对象来初始化一个新对象
```cpp
#include<iostream>
using namespace std;

class Person
{
public:
	Person() { cout << "Person的默认构造函数调用" << endl; }
	
	Person(int age){
		m_Age = age;
		cout << "Person的有参构造函数调用" << endl;
	}

	Person(const Person& p){
		m_Age = p.m_Age;
		cout << "Person的拷贝构造函数调用" << endl;
	}

	~Person() { cout << "Person的析构函数调用" << endl; }
	
	int m_Age = 0;
};

//1.使用一个已经创建完毕的对象来初始化一个新对象
void test01()
{
	Person p1(20);
	Person p2(p1);

	cout << "p2的年龄为：" << p2.m_Age << endl;
}

int main()
{
	test01();

	system("pause");

	return 0;
}
```

## 2. 值传递的方式给函数参数传值
```cpp
#include<iostream>
using namespace std;

class Person
{
public:
	Person() { cout << "Person的默认构造函数调用" << endl; }
	
	Person(int age){
		m_Age = age;
		cout << "Person的有参构造函数调用" << endl;
	}

	Person(const Person& p){
		m_Age = p.m_Age;
		cout << "Person的拷贝构造函数调用" << endl;
	}

	~Person() { cout << "Person的析构函数调用" << endl; }
	
	int m_Age = 0;
};

//2.值传递的方式给函数参数传值
void doWork01(Person p) { }

void test02()
{
	Person p1;
	doWork01(p1);
}

int main()
{
	test02();

	system("pause");

	return 0;
}
```

## 3. 以值方式返回局部对象
```cpp
#include<iostream>
using namespace std;

class Person
{
public:
	Person() { cout << "Person的默认构造函数调用" << endl; }
	
	Person(int age){
		m_Age = age;
		cout << "Person的有参构造函数调用" << endl;
	}

	Person(const Person& p){
		m_Age = p.m_Age;
		cout << "Person的拷贝构造函数调用" << endl;
	}

	~Person() { cout << "Person的析构函数调用" << endl; }
	
	int m_Age = 0;
};

//3.以值方式返回局部对象
Person doWork02()
{
	Person p1;
	cout << (int*)&p1 << endl;
	return Person(p1);				
	//p1在栈区(局部变量)，函数运行完会释放，但是函数在全局区，所以返回值在全局区
}				

void test03()
{
	Person p = doWork02();
	cout << (int*)&p << endl;
}

int main()
{
	test03();

	system("pause");

	return 0;
}
```