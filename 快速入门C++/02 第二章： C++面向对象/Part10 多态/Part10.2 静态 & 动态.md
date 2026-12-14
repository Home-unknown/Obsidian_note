```cpp
#include<iostream>
using namespace std;

//动物类
class Animal
{
public:
	virtual void speak()			//虚函数
	{
		cout << "动物在说话" << endl;
	}
};

//猫类
class Cat :public Animal
{
public:
	//重写：函数返回值类型、函数名、参数列表、完全相同
	void speak()			//子类virtual可以不写		
	{
		cout << "小猫在说话" << endl;
	}
};

//狗类
class Dog :public Animal
{
public:
	void speak()
	{
		cout << "小狗在说话" << endl;
	}
};

//执行说话的函数         
//地址早绑定，在编译阶段就确定函数地址
//如果想执行让猫说话，那这个函数地址就不能提前绑定，需要在运行阶段进行绑定，地址晚绑定

//动态多态满足条件：
//1.有继承关系
//2.子类要重写父类的虚函数

//动态多态使用：
//父类的指针或引用	指向子类对象

void doSpeak(Animal &animal)		//Animal &animal = Cat		
{
	animal.speak();
}

void test01()
{
	Cat c;

	doSpeak(c);

	Dog d;
	doSpeak(d);
}

int main()
{
	test01();

	system("pause");

	return 0;
}
```

## 多态的四种类别

| 类别 | 含义 | 绑定时机 | 例子 |
| --- | --- | --- | --- |
| 重载多态 | 同名函数/运算符，靠参数区分 | 编译时 | 函数重载、运算符重载 |
| 强制多态 | 类型之间的强制转换 | 编译时 | `static_cast`、`dynamic_cast` |
| 包含多态 | 同一类族中不同子类对同一消息的不同响应 | **运行时** | 虚函数 |
| 参数多态 | 用类型参数来编写通用代码 | 编译时 | 函数模板、类模板 |

> 术语：函数调用在**编译时**就能确定调用哪个函数叫**静态绑定**（早绑定）；必须在**运行时**才能确定叫**动态绑定**（晚绑定）。包含多态就是靠动态绑定实现的。