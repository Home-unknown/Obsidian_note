**语法**：	do{循环语句}while(循环条件)；

**作用**：	do...while会先执行一次循环语句，再判断条件

do..while和while的**区别**：do..while会先执行一次循环语句

```cpp
#include<iostream>
using namespace std;
int main()
{
	//在屏幕中输出0~9这10个数字
	int num = 0;
	do
	{
		cout << num << endl;
		num++;
	}
	while (num < 10);
	
	system("pause");

	return 0;
}
```