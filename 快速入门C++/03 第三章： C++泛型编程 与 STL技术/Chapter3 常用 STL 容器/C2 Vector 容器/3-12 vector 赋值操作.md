**功能描述**：给vector容器进行赋值

**函数原型**：
`vector& operator=(const vector &vec);` ---重载等号操作符

`assign(beg, end);` ---将 ==🔴\[== beg,  end ==🔴)== 区间中的数据拷贝赋值给本身
\[注]：前闭后开区间

`assign(n, elem);` ---将 n 个 elem 拷贝赋值给本身

```cpp
#include<vector>
#include<iostream>
using namespace std;

void PrintVector(vector<int>&v)
{
	for(vector<int>::iterator it = v.begin(); it != v.end(); it++)
		cout << *it << " ";
	cout << endl;
}

int main()
{
	vector<int>v1;
	for (int i = 0; i < 10; i++)
		v1.push_back(i);
	PrintVector(v1);
	
	//赋值 operator=
	vector<int>v2;
	v2 = v1;
	PrintVector(v2);
	
	//assign
	vector<int>v3;
	v3.assign(v1.begin(), v1.end()); //前闭后开
	PrintVector(v3);
	
	//n 个 elem
	vector<int>v4;
	v4.assign(10, 100);
	PrintVector(v4);
	
	return 0;
}
```