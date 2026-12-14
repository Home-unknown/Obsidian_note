**功能描述**：实现两个容器内元素进行互换

**函数原型**：
`swap(vec);` ---将vec与本身的元素互换

### 1）基本使用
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
	cout << "交换前" << endl;
	
	vector<int>v1;
	for(int i = 0; i < 10; i++)
		v1.push_back(i);
	PrintVector(v1);
	
	vector<int>v2;
	for(int i = 10; i > 0; i--)
		v2.push_back(i);
	PrintVector(v2);	
	
	cout << "交换后" << endl;
	v1.swap(v2);
	PrintVector(v1);
	PrintVector(v2);
	
	return 0;
}
```

### 2）实际用处：巧用 swap() 可以收缩内存空间
```cpp
#include<vector>
#include<iostream>
using namespace std;

int main()
{
	vector<int>v1;
	for(int i = 0; i < 100000; i++)
		v1.push_back(i);
	cout << "v1 的容量为：" << v1.capacity() << endl;
	cout << "v1 的大小为：" << v1.size() << endl;
	
	//假设这个时候需要重新规划数组
	v1.resize(3);
	cout << "v1 的容量为：" << v1.capacity() << endl;
	cout << "v1 的大小为：" << v1.size() << endl;
	//一开始十多万的空间存储了十万的数据，现在只存了三个数据，浪费空间
	
	//巧用swap收缩空间
	vector<int>(v1).swap(v1);
	//vector<int> --- 匿名对象
	//(v1) --- 匿名对象调用拷贝构造函数, 复制 v1 的数据
	// *.swap(v1); -- 内部类似指针的交换
	//本行执行完成之后，编译器回收匿名对象，不占用空间
	
	cout << "v1 的容量为：" << v1.capacity() << endl;
	cout << "v1 的大小为：" << v1.size() << endl;
	
	return 0;
}
```