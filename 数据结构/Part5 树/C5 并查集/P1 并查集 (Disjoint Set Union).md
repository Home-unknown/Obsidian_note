Union-Find / Disjoint Set Union (DSU)
并查集：高效处理 集合(Set) 的 合并(Union) 和 查询(Query)

Find / Query 操作：查询某个元素属于哪个集合 (找根节点)
Union 操作：合并两个元素所在的集合

集合用树型结构，每个集合用树表示，所有集合构成森林

用根结点的编号表示集合，子节点指向父节点

p数组：专门存储每个节点的父节点，下标表示节点编号

Find操作 (路径压缩)：
将查找路径上的元素直接指向根，下次查询的时间复杂度就是: $O(1)$
```cpp
//查询元素x属于哪个集合 (找根节点)
int Find(int x)
{
	if(p[x] == x) return x;
	else return p[x] = Find(p[x]);
}
```

## Union 操作：统称 按秩合并
带路径压缩的Find()的情况下，查询效率能达到:$O(\alpha(n))$，$\alpha(n)$为: 反阿克曼函数，在人类计算机的范围内: $\alpha(n) < 4$，近似看作 $O(1)$
```cpp
int p[MAXN];
int h[MAXN];

void Initial(int n)
{
	for(int i = 0; i < n; i++)
	{
		p[i] = i;
		h[i] = 1;
	}
}
```

### 1）按树的高度合并
将矮树合并到高树上，用 h\[ ] 存储树的高度，合并后树的高度不变
由于路径压缩的存在，可能会改变树的高度，此时 h\[ ] 记录的是估计的高度
仅使用按高度合并可以把树的高度控制在 $log\,n$ 以内
```cpp
//合并两个元素所属的集合
void Union(int x, int y)
{
	int rootx = Find(x);
	int rooty = Find(y);
	
	if(rootx != rooty) 
	{
		if(h[rootx] < h[rooty]) 
			p[rootx] = rooty;
		else if(h[rootx] > h[rooty]) 
			p[rooty] = rootx;
		else 
		{ 
			p[rootx] = rooty;
			h[rooty]++; 
		}
	}
}
```

### 2）按树的大小合并
将小树合并到大树上，用 s\[ ] 存储树的大小，
路径压缩不会改变树的结点个数，兼容该算法 (并查集默认自带路径压缩)
结点树少的树可能高于结点数多的数
仅使用按大小合并可以把树的高度控制在 $log\,n$ 以内
```cpp
//合并两个元素所属的集合
void Union(int x, int y)
{
	int rootx = Find(x);
	int rooty = Find(y);
	
	if(rootx != rooty) 
	{
		if(s[rootx] <= s[rooty]) 
		{
			p[rootx] = rooty;
			s[rooty] += s[rootx];
		}
		else 
		{
			p[rooty] = rootx;
			s[rootx] += s[rooty];
		}
	}
}
```