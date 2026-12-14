# 一、下标运算符 []

下标运算符 `[]` **只能重载为成员函数**，形参就是下标，返回值通常是**引用**。

```cpp
返回类型& operator[](下标类型);
```

# 二、为什么必须返回引用

如果返回值而不是引用，`a[i]` 得到的只是内部元素的一个**临时副本**，对它赋值改不到对象内部的数据。返回引用才能让 `a[i] = 5;` 真正生效。

```cpp
Point& element(int i) { return p[i]; }   // 返回引用：a[i] 可读可写
// Point element(int i) { return p[i]; } // 返回副本：a[i] = 5 改不到内部
```

# 三、示例：数组封装类

```cpp
#include <iostream>
using namespace std;

class Array
{
public:
	Array(int n) : size(n), p(new int[n]) {}

	// 非常量版本：可读可写
	int& operator[](int i) { return p[i]; }

	// 常量版本：只读，供 const 对象调用
	const int& operator[](int i) const { return p[i]; }

	~Array() { delete[] p; }

private:
	int size;
	int* p;
};

int main()
{
	Array a(5);
	a[0] = 10;                       // 调用非 const 版本，返回引用，可赋值
	a[1] = 20;
	cout << a[0] << " " << a[1] << endl;   // 10 20

	const Array ca(3);
	cout << ca[0] << endl;           // 调用 const 版本，只读

	system("pause");
	return 0;
}
```

# 四、要点

- `[]` 只能作为成员函数重载，不能写成全局函数。
- 常对象只能调用 `const` 版本的 `operator[]`，所以通常成对提供"非常量 + 常量"两个版本。
- 多维下标不能写成 `a[i][j]` 的运算符链（那样会先返回一个中间对象），一般改用 `operator()` 或返回行数组的引用。
