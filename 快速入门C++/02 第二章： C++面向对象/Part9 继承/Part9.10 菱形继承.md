菱形继承（钻石继承）
**概念**：
两个派生类属于一个基类
又有某个类同时继承两个派生类

> 羊(动物)
> 动物：		    
> 草泥马(羊驼)
> 驼(动物)



**菱形继承问题**：
1.羊继承了动物的数据，驼同样继承了动物的数据，当草泥马使用数据时，就会产生二义性。
2.草泥马继承自动物的数据继承了两份，其实我们应该清楚，这份数据我们只需要一份就可以。



利用**虚继承**，解决菱形继承问题
继承前加上关键字 virtual 变为虚继承
Animal类称为：虚基类

```cpp
#include<iostream>
using namespace std;

//动物
class Animal
{
public:
	int m_Age = 0;
};

//利用虚继承，解决菱形继承问题
//继承前加上关键字 virtual 变为虚继承
//Animal类称为：虚基类

//羊
class Sheep: virtual public Animal					
{
public:

};

//驼
class Camel : virtual public Animal					
{
public:

};

class CaoNiMa : public Sheep, public Camel	//羊驼
{
public:

};

void test01()
{
	CaoNiMa cao;

	cao.Sheep::m_Age = 18;
	cao.Camel::m_Age = 28;

	cout << "Sheep = " << cao.Sheep::m_Age << endl;
	cout << "Camel = " << cao.Camel::m_Age << endl;
	cout << "m_Age = " << cao.m_Age << endl;
}

int main()
{
	test01();

	system("pause");

	return 0;
}
```

## 虚基类的构造规则

虚基类的初始化由**最远派生类**负责，规则有三条：

1. 最远派生类的构造函数必须**显式调用虚基类的构造函数**；
2. 所有直接/间接派生类都必须在自己的初始化表中列出虚基类（未列出则调用默认构造）；
3. 真正建立对象时，**只有最远派生类的调用生效**，中间层对虚基类的调用会被忽略。

```cpp
class Animal {
public:
	Animal(int a) { m_Age = a; }
	int m_Age;
};

class Sheep : virtual public Animal {
public:
	Sheep(int a) : Animal(a) {}
};

class Camel : virtual public Animal {
public:
	Camel(int a) : Animal(a) {}
};

class CaoNiMa : public Sheep, public Camel {
public:
	// 真正负责初始化 Animal 的是 CaoNiMa；
	// 这里的 Sheep(a)、Camel(a) 中的 Animal(a) 都会被忽略
	CaoNiMa(int a) : Animal(a), Sheep(a), Camel(a) {}
};
```