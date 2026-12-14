**功能描述**：对vector容器的容量和大小操作

**函数原型**：
`empty();` ---判断容器是否为空

`capacity();` ---容器的容量

`size();` ---返回容器中元素的个数 ==🔵size<=capacity==

`resize(int num);` 
---重新指定容器的长度为num，若容器边长，则以**默认值**填充新位置。
---如果容器变短，则末尾超出容器长度的元素被删除

`resize(int num, elem);`
---重新指定容器的长度为num，若容器边长，则以 **elem** 填充新位置。
---如果容器变短，则末尾超出容器长度的元素被删除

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
	
	if(v1.empty()) //为true，则v1为空
		cout << "v1容器为空" << endl;
	else 
	{
		cout << "v1容器不为空" << endl;
		cout << "v1的容量为：" << v1.capacity() << endl; //具体由系统决定
		cout << "v1的大小为：" << v1.size() << endl;
	}
	
	//重新指定大小
	v1.resize(15); 
	PrintVector(v1); //如果重新指定的比原来的长，默认用 0 来填充
	
	v1.resize(20, 100);
	PrintVector(v1); //重载版本，修改填充值
	
	v1.resize(5);
	PrintVector(v1); //如果重新指定的比原来短了，超出部分会删除掉
	
	return 0;
}
```