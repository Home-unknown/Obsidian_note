# 一. C语言如何管理内存
==**指针是用来存放内存地址的变量**==

# 二. 声明
- **//声明一个整型变量**
	- `int a; `

- **//声明一个指针变量，该指针指向一个int类型值的内存地址**
	 - `int* p;` 

- **//星号 * 两边的空格无关紧要，下面的声明是等价的**
	- `int*p;`
	- `int* p;`
	- `int *p;`
	- `int * p;`

# 三. 使用
![[C语言变量赋值演示.pptx]]
## 3.1 数组的内存是连续的，其他变量不一定
```c
#include<stdio.h>
int main()
{
	int a = 5;
	int* p = &a;
	printf("%p\n", &a);
	printf("%p\n", p);
	printf("%p\n", &p);
	return 0;
}
```

## 3.2 指针的大小：4 或 8 个字节
```c
#include<stdio.h>
int main()
{
	int a = 5;
	double b = 3.14;
	int* p = &a;
	double* q = &b;
	printf("%zu\n", sizeof(p));
	printf("%zu\n", sizeof(q));
	return 0;
}
```

# 四. 间接引用操作符 （ * ）
![[C语言变量赋值演示.pptx]]
- （ * ） 返回指针变量的指向地址的值，通常把这个操作叫做“解引用指针”
	简称：解引用 (Dereferencing a pointer)
```c
#include<stdio.h>
int main()
{
	int a = 5;
	int*p = &a;
	printf("%d\n", *p);
	*p = 100;
	printf("%d\n", a);
	return 0;
}
```

# 五. 指针与数组
## 5.1 下标
- 通过数组下标完成的操作，都可以用指针完成
- 一般来说，通过指针访问数组的程序，比通过下标的程序执行速度块

```c
#include<stdio.h>
int main()
{
	int a[] = {16, 47, 89, 42, 38};
	int*  p = a;
	printf("%p\n", a);
	printf("%p\n", p);
	printf("%d\n", *p);
	
	return 0;
}
```

![[C语言变量赋值演示.pptx]]

```c
#include<stdio.h>
int main()
{
	int a[] = {16, 47, 89, 42, 38};
	int*  p = a;
	int size = sizeof(a) / sizeof(a[0]);
	for(int i = 0; i < size; i++) 
		printf("%d\n", a[i]);
	for(int i = 0; i < size; i++)
		printf("%d\n", *(p + i));
	
	return 0;
}
```

## 5.2指针做算术运算
给指针加上一个整数，实际上加上的是这个整数和指针数据类型对应字节数的乘积
**p++** ---> **p = p + 1** ---> **p = p + 1 × 4**

```c
#include <stdio.h>
int main()
{
	int a = 5;
	int* p = &a;
	printf("%p\n", p);
	p++;
	printf("%p\n", p);
	
	return 0;
}
```

## 5.3各数据类型字节数

| **有符号数** | **无符号数**   | **32位** | **64位** |
| ------------ | -------------- | -------- | -------- |
| char         | unsigned char  | 1        | 1        |
| short        | unsigned short | 2        | 2        |
| int          | usigned int    | 4        | 4        |
| long         | unsigned long  | 4        | 8        |
| float        |                | 4        | 8        |
| double       |                | 8        | 8        |

# 六. 指针与函数

![[C语言变量赋值演示.pptx]]

### 值传递
```c
#include<stdio.h>
void swap(int num1, int num2)
{
	printf("num1 = %d, num2 = %d\n", num1, num2);
	int temp = num1;
	num1 = num2;
	num2 = temp;
	printf("num1 = %d, num2 = %d\n", num1, num2);
}
int main()
{
	int m = 10;
	int n = 5;
	printf("m = %d, n = %d\n", m, n);
	swap(m, n);
	printf("m = %d, n = %d\n", m, n);
	return 0;
}

```

### 引用传递
```c
#include<stdio.h>
void swap(int* num1, int* num2)
{
	printf("num1 = %d, num2 = %d\n", *num1, *num2);
	int temp = *num1;
	*num1 = *num2;
	*num2 = temp;
	printf("num1 = %d, num2 = %d\n", *num1, *num2);
}
int main()
{
	int m = 10;
	int n = 5;
	printf("m = %d, n = %d\n", m, n);
	swap(&m, &n);
	printf("m = %d, n = %d\n", m, n);
	return 0;
}
```

