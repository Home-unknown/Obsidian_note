# 一、什么是赋值兼容

一个**公有派生类**的对象，在使用上可以被当作基类的对象，反之则禁止。具体表现为三条规则：

1. 派生类的对象可以**隐含转换为基类对象**。
2. 派生类的对象可以**初始化基类的引用**。
3. 派生类的指针可以**隐含转换为基类的指针**。

> **对象切片：**
> 转换（替代）之后，派生类对象只能当作基类对象使用，
> **只能访问从基类继承来的成员**，不能访问派生类新增的成员。
> e.g. `Base b1 = d;` 只会拷贝 `d` 里面属于 `Base` 的那一部分，派生类独有成员丢弃

```cpp
#include<iostream>
using namespace std;

class Base {
public:
	void show() const { cout << "Base" << endl; }
};

class Derived : public Base {
public:
	void show() const { cout << "Derived" << endl; }
};

void fun(Base* ptr) { ptr->show(); }     // 形参是基类指针

int main()
{
	Base b;
	Derived d;

	Base b1 = d;          // 1. 派生类对象 -> 基类对象
	Base& rb = d;         // 2. 派生类对象初始化基类引用
	Base* pb = &d;        // 3. 派生类指针 -> 基类指针

	fun(&b);
	fun(&d);              // 编译器自动把 Derived* 转成 Base*

	return 0;
}
```

输出：

```
Base
Base
```

> 注意：`fun(&d)` 调用的是**基类**的 `show()`，因为 `show` 不是虚函数，这里是**静态绑定**。这也说明——**绝对不要重新定义继承而来的非虚函数**。

# 静态看类型，动态看对象
> 无 virtual -> **静态绑定**：看指针的静态类型是 `Base*`，输出 `Base`
> 
> 如果基类改成 `virtual void show() const`
> 有 virtual -> **动态绑定**：识别到实际对象是 `Derived`，输出 `Derived`
> 这就是多态