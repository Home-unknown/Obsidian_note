# 一. 介绍
- 在C++中主要利用new在堆区开辟内存
- 堆区开辟的数据，由操作员手动开辟，手动释放，释放利用操作符delete
- **语法**：	new 数据类型
- 利用new创建的数据，会返回该数据对应的类型的**指针**

## 1.1 new() 的基本语法
```cpp
#include<iostream>
using namespace std;

//1.new的基本语法
int* func()
{
	//在堆区创建整型数据
	//new 返回该数据对应的类型的指针
	int* p = new int(10);
	return p;
};

void test01()
{
	int* P = func();
	cout << *P << endl;
	//堆区的数据 由程序员管理开辟、管理释放

	//如果想释放堆区的数据，利用关键字delete
	delete P;

	//cout << *P << endl;		//内存已经被释放，再次访问就是非法操作，会报错
}

int main()
{
	test01();

	return 0;
}
```

## 1.2 在堆区利用new开辟数组
```cpp
#include<iostream>
using namespace std;

void test02()
{
	//创建10整型数组，在堆区
	int* arr = new int[10];		//10代表数组里面有10个元素

	for (int i = 0; i < 10; i++)
	{
		arr[i] = i + 100;		//给10个元素赋值	100~109
	}

	for (int i = 0; i < 10; i++)
	{
		cout << arr[i] << endl;
	}

	//释放数组的时候，要加[]
	delete[]arr;
}

int main()
{
	test02();
	
	return 0;
}
```

## 1.3 动态创建多维数组

`new` 也能创建多维数组。**只有第一维可以是变量**，其余维度必须是编译期常量；
`new` 返回指向"第一维元素"的指针，所以类型要写成数组指针。

```cpp
#include<iostream>
using namespace std;

void test03()
{
	// 7 个 9×8 的二维数组
	int (*cp)[9][8] = new int[7][9][8];
	cp[1][2][3] = 5;
	cout << cp[1][2][3] << endl;   // 5
	delete[] cp;                   // 多维数组也用 delete[]
}

void test04()
{
	const int n = 4;
	char (*fp)[3] = new char[n][3];  // n 可变量，第二维 3 是常量
	delete[] fp;
}
```

## 1.4 assert 断言

`assert` 用于**调试期**检查一个条件，条件为假时程序立即终止并报错。头文件 `<cassert>`。

```cpp
#include<cassert>

int* p = new int(10);
assert(p != nullptr);   // 若 p 为空则程序中止，并输出出错的文件与行号
```

> 在 `#include <cassert>` 之前加上 `#define NDEBUG`，所有 `assert` 会被编译器整体去掉，用于发布版本，避免运行时开销。