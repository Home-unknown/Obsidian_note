# 一. 结构体（struct）
结构体是一个或多个变量的集合，这些变量可以是不同的类型

```c
struct
{
	int x;
	int y;
};
```
【注】：花括号末尾有 **分号**

## 内存对齐
```c
#include <stdio.h>
struct student
{
	int stu[10];
};

struct person
{
	char str;
	int num;
};

struct white
{};

int main()
{
	struct student s;
	struct person p;
	struct white w;
	printf("%zu\n", sizeof(s));
	printf("%zu\n", sizeof(p));
	printf("%zu\n", sizeof(w)); //c或msvc -> 0字节
}
```

在C++中：空结构体或空类，占 ==**1**== 个字节
```cpp
#include <iostream>
struct white
{};
int main()
{
	struct white w;
	std::cout << sizeof(w) << std::endl;
	return 0;
}
```


## e.g 创建一个学生类:
```c
#include <stdio.h>
#include <string.h>
struct student
{
	char stuId[15]; //ID
	char stuName[10]; //姓名
	char sex; //性别 1-男 0-女
	char native[20]; //籍贯
	char major[30]; //专业
};
int main()
{
	struct student b;
	strcpy(b.stuId, "5201314"); //数组不能直接修改
	strcpy(b.stuName, "张三"); 
	b.sex = '1';
	strcpy(b.native, "安徽省合肥市"); 
	strcpy(b.major, "IoT"); 
	
	printf("%s -> %s -> %c -> %s -> %s", b.stuId, b.stuName, b.sex, b.native, b.major);
	
	return 0;
}
```

## e.g 英雄类:
```c
#include <stdio.h>
#include <string.h>
struct hero
{
	char heroName[20];
	int heroBlood;
	int attack_power;
};
int main()
{
	struct hero hs[3];
	char name[3][10] = {"刘备", "关羽", "张飞"};
	int life[3] = {5000, 8000, 12000};
	int hurt[3] = {1000, 500, 100};
	for(int i = 0; i < 3; i++)
	{
		strcpy(hs[i].heroName, name[i]);
		hs[i].heroBlood = life[i];
		hs[i].attack_power = hurt[i];
	}
	for(int i = 0; i < 3; i++)
	{
		printf("%s - ", hs[i].heroName);
		printf("%d - ", hs[i].heroBlood);
		printf("%d\n", hs[i].attack_power);
	}
	
	return 0;
}
```

# 二.类型定义（typedef）
`typedef 数据类型 别名;`
`typedef int zx;`
`typedef unsigned int zx_u;`
【注】：注意末尾**分号**。非空格区分。

```c
#include <stdio.h>
typedef int myType1;
typedef char myType2;
int main()
{
	myType1 a = 250;
	myType2 b[10] = "张三";
	printf("%s %d", b, a);
	return 0;
}
```

## typedef struct
每次声明结构体变量都要写struct关键字，麻烦且逻辑不清晰，通过typedef解决

### 写法1：
```c
#include <stdio.h>
typedef struct point circle;
struct point
{
	int x;
	int y;
};

int main()
{
	//struct point p;
	circle p;
	p.x = 100;
	p.y = 150;
	printf("x = %d\ny = %d", p.x, p.y);
	return 0;
}
```

### 写法2：
```c
#include <stdio.h>
typedef struct 
{
	int x;
	int y;
}circle;

int main()
{
	//struct point p;
	circle p;
	p.x = 100;
	p.y = 150;
	printf("x = %d\ny = %d", p.x, p.y);
	return 0;
}
```

# 三. 结构体和指针
## 3.1 简单使用指针
```c
#include<stdio.h>
#include<string.h> //调用strcpy()
typedef struct
{
	char stuId[10];
	char stuName[20];
	int age;
}student;

int main()
{
	student s;
	student* p = &s;
	strcpy((*p).stuId, "5201314" ); //字符串不能直接赋值
	strcpy((*p).stuName, "ZhangSan"); 
	(*p).age = 18;
	printf("%s, %s, %d", (*p).stuId, (*p).stuName, (*p).age);
	return 0;
}
```
 【注】：* 比 . 优先级低，所以要加**括号**

## 3.2 与函数结合
```c
#include<stdio.h>
#include<string.h> //调用strcpy()
typedef struct
{
	char stuId[10];
	char stuName[20];
	int age;
}student;

void initialStu(student* p)
{
	strcpy((*p).stuId, "5201314" ); //字符串不能直接赋值
	strcpy((*p).stuName, "ZhangSan"); 
	(*p).age = 18;
	printf("%s, %s, %d", (*p).stuId, (*p).stuName, (*p).age);
}

int main()
{
	student s;
	initialStu(&s);
	
	printf("\n%zu", sizeof(s)); //注意占用 (30 < 32) 32 + 4 = 36
	return 0;
}
```

> [!danger]- 【注】：为什么传指针，不传结构体？
>1. 传结构体是值传递，不改变变量本身；
>2. 函数传值时，副本在栈内存 (大约4MB)， 太占用内存

## 3.3 另一种调用方式  ” -> “ 
```c
#include<stdio.h>
#include<string.h> //调用strcpy()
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
	student s;
	initialStu(&s);
	
	printf("\n%zu", sizeof(s)); //注意占用 (30 < 32) 32 + 4 = 36
	return 0;
}
```
 【注】：==->== 和 ==.== 的区别