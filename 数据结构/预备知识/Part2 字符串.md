# 一.字符？字符串？
```c
#include <stdio.h>
int main()
{
	char s = 'a';
	printf("%c", s);
	
	printf("\n");
	
	char str[12] = "hello world";
	printf("%s", str);
	return 0;
}
```

# 二.字符串的初始化

## 2.1用 字符数组 来表达 字符串 
```c
#include <stdio.h>
int main()
{
	char str[] = "hello world";
	
	printf("%ld", sizeof(str));
	
	return 0;
}
```

【注】：[[编码]]
【注】：字符串末尾隐藏了 **\0**

## 2.2字符串数组是常数
```c
#include <stdio.h>
int main()
{
	char str[12]; 
	str = "hello world";
	printf("%ld", sizeof(str));
	return 0;
}
```

==正解：==
头文件：**`#include<string.h>`**

###
> [!NOTE]- 字符串赋值函数：**`strcpy()`**
> ```c
>#include <stdio.h>
>#include <string.h>
>int main()
>{
>	char str1[12], str2[12]; 
>	strcpy(str1, "hello world");   //为字符串赋值
>	strcpy(str2, str1);
>	printf("%s\n", str2);
>	return 0;
>}
>```

###
> [!NOTE]- 字符串长度函数：**`strlen()`**
> ```c
>#include <stdio.h>
>#include <string.h>
>int main()
>{
>	char str[12] = "hello world"; 
>	printf("%ld\n", strlen(str));   //获取字符串长度
>	printf("%ld", sizeof(str)); 
>	return 0;
>}
>```
>【注】：**字符串长度 ≠ 字符串数组长度**





