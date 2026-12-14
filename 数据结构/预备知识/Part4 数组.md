# 一. 概念
- 相同数据类型的集合。
- 数组长度一旦定义就不能改变。 （C++：可变长数组）
- 数组中的每一个元素可以用下标表述位置，如果一个一维数组有n个元素，那么下标取值范围是 0 ~ n-1。

```c
#include<stdio.h>
int main()
{
	int a[] = {16, 47, 89, 42, 38};
	for (int i = 0; i < 5; i++)
	{
		printf("%d\n", a[i]);
	}
	return 0;
}
```

# 二. 遍历

![[C语言变量赋值演示.pptx]]

## 2.1获取数组地址
 - 使用 **取地址符&** 获取数组的地址时，返回的是数组第0个元素的地址 (首地址)
```c
#include<stdio.h>
int main()
{
	int a[] = {16, 47, 89, 42, 38};
	for (int i = 0; i < 5; i++)
	{
		printf("%p\n", &a[i]);
	}
	return 0;
}
```

## 2.1获取数组长度
- sizeof() 函数
- 【注】： 占位符类型是：**%zu**
```c
#include<stdio.h>
int main()
{
	int a[] = {16, 47, 89, 42, 38};
	printf("%zu", sizeof(a));
	printf("%zu", sizeof(a[0]));
	printf("%zu", sizeof(a) / sizeof(a[0]));
	return 0;
}
```

# 三. 数组退化 (在函数中)
## 3.1 数组名相当于指针
```c
#include <stdio.h>
void func(int array[]) //应该传入一个指针【^1】
{
	//int size = sizeof(array) / sizeof(array[0]);【^2】
	for(int i = 0; i < 5; i++) printf("%d\n", array[i]); 
}
int main()
{
	int a[] = {16, 47, 89, 42, 38};
	
	func(a);
	
	return 0;
}

//【^1】: int array[]  和 int* array 无本质区别，前者只是突出这是一个数组指针
//【^2】: 数组名退化成指针，固定长度为8Bytes，获取不到数组真实长度
```

## 3.2 字符串 (本质是字符数组)
```c
#include <stdio.h>
#include <string.h>
void func(char array[])
{
	for(int i = 0; i < 12; i++) printf("%c\n", array[i]); 
	printf("%s\n", array); 
}
int main()
{
	char str[12] = "Hello World";
	func(str);
	
	return 0;
}
```