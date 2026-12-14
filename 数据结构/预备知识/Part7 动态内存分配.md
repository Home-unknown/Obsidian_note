# 一. 内存四区
C语言编译后，会以三种形式使用内存：
- ==静态/全局内存==：静态声明的变量和全局变量使用这部分内存，这些变量在程序开始运行时分配，直到程序终止才消失
- ==自动内存 (栈内存)==：函数内部声明的变量使用这部分内存，在函数被调用时才创建 (4MB左右)
- ==动态内存 (堆内存)==：根据需求编写代码动态分配内存，可以编写代码释放，内存中的代码知道释放时才消失

# 二. 动态内存分配
## 2.1 基本语法
在C语言中，动态分配内存的基本步骤：

0. **加上头文件 <stdlib.h>**[^1]

1. **使用 ==malloc()== ( memory allocate ) 函数分配内存**
	void* malloc(size_t)[^2]
	如果成功，会返回从堆内存上分配的内存指针；
	如果失败，会返回空指针（**NULL**）

2. **使用分配的内存**

3. **使用 ==free()== 函数释放内存**

```c
#include<stdio.h>
#include<stdlib.h>
int main()
{
	int a = 5;
	int* b = (int*) malloc(sizeof(int));
	*b = 15;
	printf("%d\n%p\n", a, &a);
	printf("%d\n%p\n", *b, b);
	free(b);
	return 0;
}
```

![[C语言变量赋值演示.pptx]]

## 2.2 字符串
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
int main()
{
	char* s = (char*) malloc(12);
	strcpy(s, "Hello World");
	printf("%s\n", s);
	free(s);
	return 0;
}
```

## 2.3 结构体
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
typedef struct
{
	char stuId[10];
	char stuName[20];
	int age;
}student;

void initialStu(student* p)
{
	strcpy(p->stuId, "5201314" ); //字符串不能直接赋值
	strcpy(p->stuName, "ZhangSan"); 
	p->age = 18;
	printf("%s, %s, %d", p->stuId, p->stuName, p->age);
}

int main()
{
	student* s = (student*) malloc(sizeof(student));
	initialStu(s);
	free(s);
	return 0;
}
```

[^1]: stdlib: standard library 标准库

[^2]: 万能指针，可以被转换成任意类型 
