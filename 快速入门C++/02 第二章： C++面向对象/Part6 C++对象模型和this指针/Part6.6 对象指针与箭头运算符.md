# 一、对象指针

指向对象的指针，声明方式与普通指针相同：

```cpp
Point a(1, 2);
Point* p = &a;      // p 指向对象 a
```

通过对象指针访问成员，用 `->` 运算符；`p->成员` 等价于 `(*p).成员`：

```cpp
p->getX();      // 等价于 (*p).getX()
```

# 二、示例

```cpp
#include<iostream>
using namespace std;

class Point {
public:
	Point(int x = 0, int y = 0) : x(x), y(y) {}
	int getX() const { return x; }
	int getY() const { return y; }
private:
	int x, y;
};

int main()
{
	Point a(1, 2);
	Point* p = &a;
	cout << p->getX() << endl;     // 1，等价于 (*p).getX()
	cout << (*p).getY() << endl;   // 2

	// 在堆区创建对象
	Point* q = new Point(3, 4);
	cout << q->getX() << endl;     // 3
	delete q;                      // 用 delete 释放，自动调用析构

	system("pause");
	return 0;
}
```

# 三、注意

- `p->getX()` 里的 `->` 只能用于**指针**；对象本身用 `.`。
- `*p.getX()` 是错的，因为 `.` 优先级高于 `*`，会先算 `p.getX()`。要用 `(*p).getX()` 或直接 `p->getX()`。
- 用 `new` 创建的对象必须 `delete`，否则造成内存泄漏。
