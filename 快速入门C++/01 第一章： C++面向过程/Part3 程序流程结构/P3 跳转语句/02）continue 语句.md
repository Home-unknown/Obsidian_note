**作用**：
在循环语句中，跳过本次循环中余下尚未执行的语句，继续执行下一次循环
	
```cpp
#include<iostream>
using namespace std;
int main()
{
	for (int i = 1; i <= 100; i++)
	{
		//输出奇数，不输出偶数
		if (i % 2 == 0)
		{
			continue;					
		}
		cout << i << endl;
	}									

	system("pause");

	return 0;
}
```