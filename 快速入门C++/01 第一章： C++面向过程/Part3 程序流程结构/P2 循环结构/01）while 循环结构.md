**作用**：满足循环条件，执行循环语句

**语法**：	`while(循环条件) {循环语句}`

```cpp
#include<iostream>
using namespace std;
int main()
{
	//在屏幕中打印0~9这10个数字
	int num = 0;
	
	//注意：在循环时要避免死循环出现
	while (num < 10)	
	{
		cout << num << endl;
		num++;
	}

	system("pause");

	return 0;
}
```
