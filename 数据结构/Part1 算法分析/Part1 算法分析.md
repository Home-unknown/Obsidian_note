# 〇. 绪论

> [!NOTE] 尼克劳斯 · 沃斯 (Niklaus Wirth)[^1]
> **算法** (Algorithms) + **数据结构** (Data Structures) = **程序** (Programs)

## 0.1 算法
- 算法要满足的5个重要特性：
	- 有穷性 (不能是死循环)
	- 确定性
	- 可行性
	- 输入
	- 输出

## 0.2 算法的执行效率
Benchmark Sort[^2]

# 一. 时间复杂度
- 也称**渐近时间复炸度**，T(n) = O(f(n))
- 随着问题规模 n 的增大，算法执行时间的增长率和f(n)的增长率相同

> [!NOTE] 唐纳德 · 尔文 · 克努斯 (Donald Ervin Knuth)
>程序运行的总时长主要与两点有关：**执行每条语句的耗时** 和 **每条语句的执行频率**。
>前者由硬件决定，人为难以改变。

## 1.1 计算频度
`for (int i = 1; i <= n; i++) {}`   
**频度为 n+1** (n次循环之后，进行一次判断)

# 二. 空间复杂度
# 三. 抽象数据类型 ADT (Abstract Data Type)

```cpp
#include<iostream>
#include<cstdlib>	//system("pause");
#include<cmath>		//sqrt();
using std::cout, std::endl;

class Complex
{
public:
	//构造函数
	Complex(float r, float i): Real(r), Image(i)
	{
		
	}
	
	//打印该复数
	void PrintNum()
	{
		cout << this->Real << "+ i" << this->Image << endl;	
		cout << "Real part is：" << this->Real << endl;
		cout << "Image part is：" << this->Image << endl;
	}

	//求模长
	void SumLength()
	{
		cout << sqrt((Real * Real + Image * Image)) << endl;
	}

protected:
	float Real;
	float Image;
};

int main()
{
	Complex c(4, 5);

	c.PrintNum();

	c.SumLength();

	system("pause");
	return 0;
}
```


[^1]: 瑞士计算机科学家，Pascal语言之父，1984图灵奖得主。原话是1976年出版著作的**书名**.

[^2]: 外号：**计算界奥运会**。图灵奖得主 Jim Gray 发起的全球大数据排序大赛。阿里云参加并且拿过世界记录。2015年阿里云FuxiSort，100TB仅377秒，打破Spark 1406秒记录。

