> 作用：变量只有**有限几种固定可选值**，就用枚举，把所有可能全部列举出来，代替整数 0、1、2。

## 1. 老式枚举（普通 enum）

```cpp
// 定义：三角形形状枚举
enum Shape
{
    EQUILATERAL,   // 默认 0
    ISOSCELES,     // 1
    RIGHT_TRI,     // 2
    OBTUSE,        // 3
    ACUTE          // 4
};
```

- 不写数字，默认从`0`开始依次 + 1；也可以手动指定值

```cpp
enum Color { RED=1, GREEN=3, BLUE=5 };
```

### 使用

```cpp
Shape s = ISOSCELES;
if(s == EQUILATERAL)
{
    // 等边三角形
}
```

⚠️**缺点：会隐式转 int，名字泄露到外面（名字污染）**

```cpp
int x = EQUILATERAL; // 允许自动转成整数0，容易出bug
```

## 2. 强类型枚举 enum class（C++11 推荐）

```cpp
enum class Shape
{
    EQUILATERAL,
    ISOSCELES,
    RIGHT_TRI,
    OBTUSE,
    ACUTE
};
```

- 枚举名字被包在`Shape::`里面，**必须加作用域**

```cpp
Shape s = Shape::RIGHT_TRI; // 必须写Shape::，不能直接写RIGHT_TRI
```

✅优点：
1. **不会自动隐式转为 int**，不能随便给 int 变量赋值，类型安全
2. 名字不会泄露，不会和别的常量重名

> 如果要拿整数，必须强制转换：`int val = static_cast<int>(s);`

## 示例

```cpp
#include <iostream>
enum class TriShape
{
    ERROR,
    EQUILATERAL,   //等边
    ISOSCELES,     //等腰
    RIGHT,         //直角
    OBTUSE,        //钝角
    ACUTE          //锐角
};

TriShape Judge_Shape(double a,double b,double c)
{
    if((a+b<=c)||(a+c<=b)||(b+c<=a))
        return TriShape::ERROR;
    else if(a==b && b==c)
        return TriShape::EQUILATERAL;
    else if(a==b||a==c||b==c)
        return TriShape::ISOSCELES;
    else if(a*a+b*b==c*c || a*a+c*c==b*b || b*b+c*c==a*a)
        return TriShape::RIGHT;
    else if(a*a+b*b < c*c || ... )
        return TriShape::OBTUSE;
    else
        return TriShape::ACUTE;
}

int main()
{
    TriShape res = Judge_Shape(3,4,5);
    if(res == TriShape::RIGHT)
    {
        std::cout<<"直角三角形\n";
    }
    return 0;
}
```

## 普通 enum 和 enum class 对比

|特性|`enum`老式枚举|`enum class`强枚举|
|---|---|---|
|访问|直接写名字`ISOSCELES`|必须加`TriShape::ISOSCELES`|
|转 int|**自动隐式转换**|必须 static_cast 强制转换|
|名字污染|会向外泄露名字|隔离在枚举内部，不会冲突|