**功能描述**：减少 vector 在动态扩展容量的时候的扩展次数

**函数原型**：
`reserve(int len);`
---容器预留 len 个元素长度，预留位置不能初始化，元素不可访问

```cpp
#include<vector>
#include<iostream>
using namespace std;

int main()
{
	vector<int> v1;
	
	int num1 = 0; //统计开辟空间的次数
	int* p1 = NULL;
	for(int i = 0; i < 100000; i++)
	{
		v1.push_back(i);
		
		if(p1 != &v1[0]) //当内存不够用时，开辟内存会让首地址发生变化
		{
			p1 = &v1[0];
			num1++;
		}
	}
	cout << "num1: " << num1 << endl;
	
	//利用 reserve() 预留空间
	vector<int> v2;
	v2.reserve(100000);
	
	int num2 = 0; //统计开辟空间的次数
	int* p2 = NULL;
	for(int i = 0; i < 100000; i++)
	{
		v2.push_back(i);
		
		if(p2 != &v2[0]) //当内存不够用时，开辟内存会让首地址发生变化
		{
			p2 = &v2[0];
			num2++;
		}
	}
	cout << "num2: " << num2 << endl;
	
	return 0;
}
```