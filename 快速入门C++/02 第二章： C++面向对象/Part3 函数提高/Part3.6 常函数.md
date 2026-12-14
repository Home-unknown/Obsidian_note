> 叫 **const 成员函数（常成员函数）**，写在函数**圆括号后面，大括号前面**。

```cpp
int GetX() const { return x; }
```

## 核心作用

**这个成员函数，不会修改类里面的任何成员变量的值。**

## 两条规则

### 1. 在这个`const`函数内部，**不允许修改本类的数据成员**。

```cpp
class A{
    int x;
public:
    int GetX() const{
        x = 10; // 编译报错！const成员函数不能修改成员
        return x;
    }
};
```

### 2. **const 对象，只能调用带 const 后缀的成员函数**。

```cpp
const A obj; // obj是常对象，对象本身不允许被修改
obj.GetX();  // 可以，GetX是const成员函数
obj.SetX(5); // 报错！SetX没有写末尾const，不能被const对象调用
```

------------------ 

## 例外：`mutable`关键字

如果成员被`mutable`修饰，就算在`const`成员函数内，也可以修改。

```cpp
class A{
    mutable int cnt;
public:
    void show() const{
        cnt++; // ✅允许，mutable不受const成员函数限制
    }
};
```

## 容易混淆的 3 个 const 位置

```cpp
//1. const返回值：返回的int不能修改（对int几乎没用）
const int GetX();

//2. const形参：参数是常量
void fun(const int a);

//3. 函数后面的const：常成员函数，不修改对象成员
int GetX() const;
```

## const 参与函数重载

const 成员函数与同名的非 const 成员函数可以**构成重载**，编译器按调用对象的 const 属性选择：

```cpp
class A {
	int v = 0;
public:
	int get()       { return v; }   // 非常量版本
	int get() const { return v; }   // 常量版本，与上面构成重载
};

A a;        a.get();   // 调用非 const 版本
const A ca; ca.get();  // 调用 const 版本
```

> 类外实现常成员函数时，**定义处也必须带 `const`**：

```cpp
int A::get() 
const { return v; } 
```