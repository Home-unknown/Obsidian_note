**本质**：引用的本质是在C++内部实现一个指针常量

```python
#include<iostream>
using namespace std;

void func(int& ref)
{
	ref = 100;			//ref是引用，转换为：*ref = 100；
}
int main()
{
	int a = 10;

	//自动转换为 int* const ref = &a;    
	//指针常量是指针的指向不可修改，也说明为什么引用不可修改

	int& ref = a;		
	ref = 20;					
	//内部发现ref是引用，自动帮我们转换为：*ref = 20；

	cout << "a=" << a << endl;
	cout << "ref=" << ref << endl;

	func(a);

	system("pause");

	return 0;
}
```