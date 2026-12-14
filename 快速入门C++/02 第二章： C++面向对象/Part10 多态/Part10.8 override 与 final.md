# 一、override 显式覆盖（C++11）

在派生类中重写（覆盖）基类的**虚函数**时，加上 `override` 关键字，让编译器检查是否真的完成了覆盖。如果函数签名（返回类型、函数名、参数列表）和基类虚函数对不上，编译器会**直接报错**，从而避免拼写错误、参数写错等隐患。

```cpp
#include <iostream>
using namespace std;

class Base
{
public:
    virtual void func(int a)     // 基类虚函数
    {
        cout << "Base::func(" << a << ")" << endl;
    }
    virtual ~Base() {}
};

class Derived : public Base
{
public:
    void func(int a) override    // 正确覆盖基类虚函数
    {
        cout << "Derived::func(" << a << ")" << endl;
    }

    // void func(double a) override;   // 编译错误！参数类型不同，不是覆盖
    // void Func(int a) override;      // 编译错误！函数名拼错(F大写)，不是覆盖
};

int main()
{
    Base* p = new Derived();
    p->func(10);        // 通过基类指针调用，发生多态，输出 Derived::func(10)
    delete p;

    return 0;
}
```

> 说明：
> `override` 只能用于**重写虚函数**，普通函数不能加。
> 有了 `override`，即使基类虚函数改了签名，派生类没跟上也会立即报错，防止"本意覆盖却变成了重载/新函数"。

# 二、final 禁止继承 / 禁止覆盖（C++11）

`final` 有两个用途：
1、修饰**类**：表示该类**不能被继承**（不能作为基类）。
2、修饰**虚函数**：表示该虚函数**不能再被派生类覆盖**。

```cpp
#include <iostream>
using namespace std;

// 1. final 修饰类：FinalClass 不能再被继承
class FinalClass final
{
public:
    void show() { cout << "FinalClass" << endl; }
};

// class Sub : public FinalClass {};   
// 编译错误！FinalClass 是 final，不能继承

// 2. final 修饰虚函数：该虚函数不能再被覆盖
class Base
{
public:
    virtual void f() { cout << "Base::f" << endl; }
    virtual void g() final   // g 被标记 final，派生类不能再覆盖
    {
        cout << "Base::g" << endl;
    }
    virtual ~Base() {}
};

class Derived : public Base
{
public:
    void f() override { cout << "Derived::f" << endl; }   // 可以覆盖 f

    // void g() override {}   // 编译错误！基类 g 是 final，不能再覆盖
};

int main()
{
    Derived d;
    d.f();   // Derived::f
    d.g();   // Base::g（继承自基类的 final 函数）

    system("pause");
    return 0;
}
```

# 三、override 与 final 可以同时使用

一个函数可以既 `override`（覆盖基类虚函数）又 `final`（之后不能再被覆盖）。

```cpp
class Base
{
public:
    virtual void h() {}
    virtual ~Base() {}
};

class Mid : public Base
{
public:
    void h() override final {}   // 覆盖基类 h，且禁止更下层的类再覆盖
};

class Bottom : public Mid
{
public:
    // void h() override {}      // 编译错误！Mid::h 是 final
};
```

# 四、总结

| 关键字 | 作用 | 使用位置 |
| --- | --- | --- |
| `override` | 显式声明"覆盖基类虚函数"，编译器检查签名是否匹配 | 派生类虚函数后 |
| `final` | 禁止类被继承 / 禁止虚函数被再次覆盖 | 类名后 / 虚函数后 |

> 两者都是 C++11 引入的，目的是让继承和多态关系**更明确、更安全**，在大型项目中能显著减少因拼写、签名不匹配导致的隐藏 bug。

# 五、覆盖的完整条件与"隐藏"副作用

派生类函数**覆盖**基类虚函数，必须同时满足：

- 函数**名字**相同；
- **参数个数和类型**相同（仅返回值不同不算覆盖，会报错）；
- **`const` 限定**一致（`f()` 与 `f() const` 是两个不同的函数）；
- **返回类型**相同，或可以自动转换（如返回派生类指针覆盖返回基类指针，称为协变返回类型）。

两个容易踩的坑：

1. 派生类中重写时**不写 `virtual`** 也仍然是虚函数（虚性自动遗传）。
2. 一旦派生类覆盖了基类的某个虚函数，基类中**同名的其它重载版本全都被隐藏**，必须用 `using` 恢复：

```cpp
class B {
public:
	virtual void f() {}
	virtual void f(int) {}
};

class D : public B {
public:
	void f() override {}          // 覆盖无参版本
	// D 中 f(int) 被隐藏，d.f(1) 会编译错误
};

class E : public B {
public:
	using B::f;                   // 恢复基类的 f(int)
	void f() override {}
};
```

> 另外，虚函数可以只**在类内声明原型**，真正的定义放到类外时不能再加 `inline`，因为虚函数的地址要在运行时查表得到。
