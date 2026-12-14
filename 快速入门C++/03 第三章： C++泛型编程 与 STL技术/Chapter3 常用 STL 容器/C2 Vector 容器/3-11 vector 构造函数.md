**功能描述**：创建vector容器

**函数原型**：
`vector<T> v;` --- 采用模板实现类实现，默认构造函数

`vector(v.begin(), v.end());` ---将v ==🔴\[== begin(), end()==🔴)== 区间中的元素拷贝给本身 
\[注]：前闭后开区间

`vector(n, elem);` ---构造函数将 n 个 elem 拷贝给本身

`vector(const vector &vec);` ---拷贝构造函数

```cpp
#include<iostream>
#include<vector>
using namespace std;

void PrintVector(vector<int>&v)
{
	for(vector<int>::iterator it = v.begin(); it != v.end(); it++)
		cout << *it << " ";
	cout << endl;
}

//vector容器构造
int main()
{
	//默认构造 无参构造
	vector<int>v1; 
	
	for(int i = 0; i < 10; i++)
		v1.push_back(i);
	PrintVector(v1);
	
	//通过区间的方式进行构造
	vector<int>v2(v1.begin(), v1.end()); //从v1的开始到结束
	PrintVector(v2);
	
	//n 个 elem
	vector<int>v3(10, 100);
	PrintVector(v3);
	
	//拷贝构造
	vector<int>v4(v3);
	PrintVector(v4);
	
	return 0;
}
```