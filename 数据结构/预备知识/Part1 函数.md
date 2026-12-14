# 一.特点
- 可以实现某个具体功能的代码块
- 增加代码的复用性
- 降低编程难度
- 函数不被调用是不会执行的
- **对内隐藏细节，对外暴露接口** (面向对象编程 -> 封装)

> [!NOTE]- Function
> < 返回值类型 | void > 函数名 ( [参数列表] ) 
> {
> 	//函数体
> 	
> 	[ return   返回值 ] 
> }

# 二.函数的四种形式
## 2.1有参数，有返回值
```c
#include<stdio.h>
int func(int num)
{
	int sum = 0;
	for(int i = 0; i <= num; i++)
	{
		sum += i;
	}
	return sum;
}
int main()
{
	int num = 100;
	printf("%d\n", func(num));
	return 0;
}
```
## 2.2有参数，无返回值
```c
#include<stdio.h>
void func(int num)
{
	int sum = 0;
	for(int i = 0; i <= num; i++)
	{
		sum += i;
	}
	printf("%d\n", sum);
}
int main()
{
	int num = 100;
	func(num);
	return 0;
}
```
## 2.3无参数，有返回值
```c
#include<stdio.h>
int sum_num_hundred()
{
	int sum = 0;
	for(int i = 0; i <= 100; i++)
	{
		sum += i;
	}
	return sum;
}
int main()
{
	printf("%d\n", sum_num_hundred());
	return 0;
}
```
## 2.4无参数，无返回值
```c
#include<stdio.h>
void sum_num_hundred()
{
	int sum = 0;
	for(int i = 0; i <= 100; i++)
	{
		sum += i;
	}
	printf("%d\n", sum);
}
int main()
{
	sum_num_hundred();
	return 0;
}
```


# 
【注】：根据**需求**确定参数和返回值有无

# 
> [!DANGER] 注意
> **\n** 和 **\r** 的区别: [[回车 与 换行]]

