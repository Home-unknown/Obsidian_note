![[C语言变量赋值演示.pptx]]

## 错误代码
```c
#include <stdio.h>
#include <stdlib.h>
void func(int* temp)
{
	 temp = (int*) malloc(sizeof(int));
	 *temp = 100;
}
int main()
{
	int* p = NULL;
	func(p);
	printf("%d\n", *p);
	
	return 0;
}
```

## 正确代码
```c
#include <stdio.h>
#include <stdlib.h>
void func(int** temp)
{
	 *temp = (int*) malloc(sizeof(int));
	 **temp = 100;
}
int main()
{
	int* p = NULL; //声明p是一个指针变量，p是空指针
	func(&p); //调用func()函数，传入指针变量p的地址
	printf("%d\n", *p);
	free(p);
	
	return 0;
}

//二叉树
```