![[triangle.png|150]]

## 从三角形面积说起

计算一个三角形的面积：$S=\frac{wh}{2}$。

但是，如果这个三角形很一般（不与坐标轴平行等），面积计算会很复杂。下面先给出三种求法。

### 方法一：先求垂足

可以先计算三角形的垂足：

$$
H\left(\frac{ac+bd}{a^{2}+b^{2}}\,a,\ \frac{ac+bd}{a^{2}+b^{2}}\,b\right)
$$

得到三角形的高：

$$
h=\frac{\lvert ad-bc\rvert}{\sqrt{a^{2}+b^{2}}}
$$

然后底乘高得到面积：

$$
S=\frac{1}{2}wh=\frac{1}{2}\lvert ad-bc\rvert
$$

### 方法二：点到直线的距离公式

先设出直线 $OA$ 的方程：$OA:\ bx-ay=0$。

得到三角形的高：

$$
h=\frac{\lvert bc-ad\rvert}{\sqrt{b^{2}+a^{2}}}
$$

然后底乘高得到面积：

$$
S=\frac{1}{2}wh=\frac{1}{2}\lvert ad-bc\rvert
$$

### 方法三：铅直高 × 水平宽

先计算出：从 $B$ 作与 $y$ 轴平行的直线，交 $OA$ 于点 $G$：

$$
G\left(c,\ \frac{bc}{a}\right)
$$

然后得到铅直高：

$$
h=\frac{\lvert ad-bc\rvert}{a}
$$

水平宽即点 $A$ 的横坐标：$w=a$。

然后底乘高得到面积：

$$
S=\frac{1}{2}wh=\frac{1}{2}\lvert ad-bc\rvert
$$

三种计算的结果相同：$S=\frac{1}{2}\lvert ad-bc\rvert$。不过下面提供一种非常巧妙的计算思路。

## 镜像成平行四边形

先将该三角形向外翻转，镜像对称成一个平行四边形：

![[parallelogram_inverted.png|100]]

三角形有一个性质：固定底和高不变，沿着这个底滑动，面积不变：$S=\frac{1}{2}wh$。

> “幂势既同，则积不容异”

![[inverted_cropped.png|200]]

回到那个镜像对称的平行四边形：

![[panel1_3d.png|150]]

沿着红线将其分成左右两个平行四边形，并将它们向坐标轴移动，变成下面两个部分：

左边：![[panel2_area.png|100]] 右边：![[panel3_det.png|90]]

那么能得到 $S_{紫}=ad$，$S_{绿}=-bc$。

但是绿色部分也有可能不是负值，不过巧合的是，此时面积计算正好是两个部分相减：

![[determinant_inverted.png|300]]

所以最终结果不变。

这样的情况 $A(a,b)$、$B(c,d)$ 的符号共有 $16=2^{4}$ 种，可以逐个验证，结果要么是 $S=ad-bc$，要么是 $S=bc-ad$：

![[ad_bc_inverted_nowm.png|400]]

注意到：

- 在表达式为 $S=ad-bc$ 的图形中，$OB$ 是 $OA$ 沿**逆时针**旋转得到的；
- 在表达式为 $S=bc-ad$ 的图形中，$OB$ 是 $OA$ 沿**顺时针**旋转得到的，故求相反数得到面积的正数；或者取绝对值，就能和上面的表达式统一了：$S=\lvert ad-bc\rvert$。

## 有向面积与行列式

那么，面积是负数就一定没有意义吗？面积为负数时，称作：**有向面积**。

其实，上述 $S=ad-bc$ 就是行列式 $\det(\cdot)$，一般写成：

$$
\begin{vmatrix}{\color{#1E88E5}a}&{\color{#7CB342}c}\\{\color{#1E88E5}b}&{\color{#7CB342}d}\end{vmatrix}
=\det\!\left(\begin{bmatrix}{\color{#1E88E5}a}\\{\color{#1E88E5}b}\end{bmatrix},\begin{bmatrix}{\color{#7CB342}c}\\{\color{#7CB342}d}\end{bmatrix}\right)
=\det\!\left(\begin{bmatrix}{\color{#1E88E5}a}&{\color{#7CB342}c}\\{\color{#1E88E5}b}&{\color{#7CB342}d}\end{bmatrix}\right)
$$

二维形式：$\det(\cdot)=ad-bc$。其实行列式可以定义在更高维度：

$$
\vec{v}_1=\begin{bmatrix}{\color{#4FC3F7}x_1}\\{\color{#4FC3F7}y_1}\\{\color{#4FC3F7}z_1}\end{bmatrix},\quad
\vec{v}_2=\begin{bmatrix}{\color{#7CB342}x_2}\\{\color{#7CB342}y_2}\\{\color{#7CB342}z_2}\end{bmatrix},\quad
\vec{v}_3=\begin{bmatrix}{\color{#B39DDB}x_3}\\{\color{#B39DDB}y_3}\\{\color{#B39DDB}z_3}\end{bmatrix}
$$

$$
\det(\vec{v}_1,\vec{v}_2,\vec{v}_3)=
\begin{vmatrix}
{\color{#4FC3F7}x_1}&{\color{#7CB342}x_2}&{\color{#B39DDB}x_3}\\
{\color{#4FC3F7}y_1}&{\color{#7CB342}y_2}&{\color{#B39DDB}y_3}\\
{\color{#4FC3F7}z_1}&{\color{#7CB342}z_2}&{\color{#B39DDB}z_3}
\end{vmatrix}
$$

$$
={\color{#4FC3F7}x_1}{\color{#7CB342}y_2}{\color{#B39DDB}z_3}
-{\color{#4FC3F7}x_1}{\color{#4FC3F7}z_2}{\color{#7CB342}y_3}
-{\color{#4FC3F7}y_1}{\color{#7CB342}x_2}{\color{#B39DDB}z_3}
+{\color{#4FC3F7}y_1}{\color{#B39DDB}z_2}{\color{#7CB342}x_3}
+{\color{#4FC3F7}z_1}{\color{#7CB342}x_2}{\color{#B39DDB}y_3}
-{\color{#4FC3F7}z_1}{\color{#7CB342}y_2}{\color{#B39DDB}x_3}
$$

---

## 行列式的几何性质（公理）

之前求三角形面积的时候，提到了平行四边形滑动时面积不变，用行列式表示就是：

$$
\det({\color{#4FC3F7}\vec u},\,{\color{#7CB342}\vec v})
= \det({\color{#4FC3F7}\vec u}+{\color{#FFD700}k}{\color{#7CB342}\vec v},\,{\color{#7CB342}\vec v})
$$

（**平移不变性**，行列式初等变换一：某一列的倍数加到另一列，结果不变）

可以理解成：同一个底，高不变，所以面积不变。

之前将一个大平行四边形拆分成两个小平行四边形，大面积等于两个小面积之和：

$$
\det({\color{#4FC3F7}\vec u_1}+{\color{#4FC3F7}\vec u_2},\,{\color{#7CB342}\vec v})
= \det({\color{#4FC3F7}\vec u_1},\,{\color{#7CB342}\vec v})
+ \det({\color{#4FC3F7}\vec u_2},\,{\color{#7CB342}\vec v})
$$

同时，缩放一个平行四边形，面积也会缩放对应的倍数：

$$
\det({\color{#FFD700}k}{\color{#4FC3F7}\vec u},\,{\color{#7CB342}\vec v})
= {\color{#FFD700}k}\det({\color{#4FC3F7}\vec u},\,{\color{#7CB342}\vec v})
$$

既然分成两个小平行四边形可以，分成三个，甚至更多呢？

将平行四边形一条边不动（记作 $\lvert OA\rvert$），另一条边拆分成多个向量首尾相连的样子。

如果要考虑每个小部分、且面积都是正数的话，就不得不考虑到底是加上还是减去；但是如果用有向面积给面积带上符号，只需要将所有向量平移到原点，根据另一条边（$\lvert OA\rvert$）转过的方向，就能确定一小部分的面积是加上还是减去：

![[det3d_inverted_nowm.png|300]]

这表明，在 $\vec v$ 不变时，行列式对 $\vec u$ 是线性的：

$$
\det({\color{#4FC3F7}\vec u_1} + {\color{#FFD700}k}{\color{#4FC3F7}\vec u_2},\,{\color{#7CB342}\vec v})
= \det({\color{#4FC3F7}\vec u_1},\,{\color{#7CB342}\vec v})
+ {\color{#FFD700}k}\det({\color{#4FC3F7}\vec u_2},\,{\color{#7CB342}\vec v})
$$

（**线性性**）

接着定义单位面积：如果 $\vec v$ 和 $\vec u$ 分别是两个坐标轴单位长度向量，那么它们的行列式值为 1：

$$
\begin{vmatrix}{\color{#1E88E5}1}&{\color{#7CB342}0}\\{\color{#1E88E5}0}&{\color{#7CB342}1}\end{vmatrix}
= {\color{#FFD700}1}
$$

（**单位面积**）

实际上，上述三条行列式性质（公理）唯一确定了一个行列式。

### 推导与推论

**$\det(\vec u,\vec u)=0$**

由平移不变性（第一列减去第二列的 $1$ 倍）：

$$
\det({\color{#4FC3F7}\vec u},\,{\color{#4FC3F7}\vec u})
= \det({\color{#4FC3F7}\vec u}+(-1){\color{#4FC3F7}\vec u},\,{\color{#4FC3F7}\vec u})
= \det(\vec 0,\,{\color{#4FC3F7}\vec u})
= 0
$$

从图像上看，如果两个向量共线，那么它们张成的四边形就是直线，直线面积为 $0$。

**反对称性**

$$
\det({\color{#4FC3F7}\vec u},\,{\color{#7CB342}\vec v})
= -\det({\color{#7CB342}\vec v},\,{\color{#4FC3F7}\vec u})
$$

推导：两列分别用线性性展开 $\det(\vec u+\vec v,\vec u+\vec v)$：

$$
0=\det(\vec u+\vec v,\vec u+\vec v)
=\det(\vec u,\vec u)+\det(\vec u,\vec v)+\det(\vec v,\vec u)+\det(\vec v,\vec v)
$$

而 $\det(\vec u,\vec u)=\det(\vec v,\vec v)=0$，所以 $\det(\vec u,\vec v)+\det(\vec v,\vec u)=0$。

上述四条性质足够推导出想要的结论了：

1. $\det({\color{#4FC3F7}\vec u},\,{\color{#7CB342}\vec v}) = \det({\color{#4FC3F7}\vec u}+{\color{#FFD700}k}{\color{#7CB342}\vec v},\,{\color{#7CB342}\vec v})$
2. $\det({\color{#4FC3F7}\vec u_1} + {\color{#FFD700}k}{\color{#4FC3F7}\vec u_2},\,{\color{#7CB342}\vec v}) = \det({\color{#4FC3F7}\vec u_1},\,{\color{#7CB342}\vec v}) + {\color{#FFD700}k}\det({\color{#4FC3F7}\vec u_2},\,{\color{#7CB342}\vec v})$
3. $\begin{vmatrix}{\color{#1E88E5}1}&{\color{#7CB342}0}\\{\color{#1E88E5}0}&{\color{#7CB342}1}\end{vmatrix} = {\color{#FFD700}1}$
4. $\det({\color{#4FC3F7}\vec u},\,{\color{#7CB342}\vec v}) = -\det({\color{#7CB342}\vec v},\,{\color{#4FC3F7}\vec u})$

### 用公理推导二维行列式公式

不考虑几何，纯用这四条公理推出二维行列式的计算公式：

$$
\begin{vmatrix}{\color{#1E88E5}a}&{\color{#7CB342}c}\\{\color{#1E88E5}b}&{\color{#7CB342}d}\end{vmatrix}= ad - bc
$$

公理 2（按第一列的坐标展开）：

$$
\begin{vmatrix}{\color{#1E88E5}a}&{\color{#7CB342}c}\\{\color{#1E88E5}b}&{\color{#7CB342}d}\end{vmatrix}
= \begin{vmatrix}{\color{#1E88E5}a}&{\color{#7CB342}c}\\ 0 &{\color{#7CB342}d}\end{vmatrix}
+ \begin{vmatrix} 0 &{\color{#7CB342}c}\\{\color{#1E88E5}b}&{\color{#7CB342}d}\end{vmatrix}
$$

公理 1（平移不变性，消掉对应行上的元素）：

$$
\begin{vmatrix}{\color{#1E88E5}a}&{\color{#7CB342}c}\\ 0 &{\color{#7CB342}d}\end{vmatrix}
+ \begin{vmatrix} 0 &{\color{#7CB342}c}\\{\color{#1E88E5}b}&{\color{#7CB342}d}\end{vmatrix}
= \begin{vmatrix}{\color{#1E88E5}a}& 0 \\ 0 &{\color{#7CB342}d}\end{vmatrix}
+ \begin{vmatrix} 0 &{\color{#7CB342}c}\\{\color{#1E88E5}b}& 0 \end{vmatrix}
$$

公理 4（反对称性，将所有元素移动到主对角元上）：

$$
\begin{vmatrix}{\color{#1E88E5}a}& 0 \\ 0 &{\color{#7CB342}d}\end{vmatrix}
+ \begin{vmatrix} 0 &{\color{#7CB342}c}\\{\color{#1E88E5}b}& 0 \end{vmatrix}
= \begin{vmatrix}{\color{#1E88E5}a}& 0 \\ 0 &{\color{#7CB342}d}\end{vmatrix}
- \begin{vmatrix} {\color{#7CB342}c} & 0 \\ 0 & {\color{#1E88E5}b} \end{vmatrix}
$$

公理 3（单位面积，变成乘积形式）：

$$
\begin{vmatrix}{\color{#1E88E5}a}& 0 \\ 0 &{\color{#7CB342}d}\end{vmatrix}
- \begin{vmatrix} {\color{#7CB342}c} & 0 \\ 0 & {\color{#1E88E5}b} \end{vmatrix}
= {\color{#1E88E5}a}{\color{#7CB342}d}\begin{vmatrix}{\color{#1E88E5}1}&{\color{#7CB342}0}\\{\color{#1E88E5}0}&{\color{#7CB342}1}\end{vmatrix}
- {\color{#1E88E5}b}{\color{#7CB342}c}\begin{vmatrix}{\color{#1E88E5}1}&{\color{#7CB342}0}\\{\color{#1E88E5}0}&{\color{#7CB342}1}\end{vmatrix}
= {\color{#1E88E5}a}{\color{#7CB342}d} - {\color{#1E88E5}b}{\color{#7CB342}c}
$$

### 验证平移不变性

验证一下平移不变性，发现满足公式：

$$
\require{cancel}
\begin{aligned}
\begin{vmatrix}{\color{#9CCC65}a}+{\color{#FFEB3B}k}{\color{#4FC3F7}c}&{\color{#4FC3F7}c}\\{\color{#9CCC65}b}+{\color{#FFEB3B}k}{\color{#4FC3F7}d}&{\color{#4FC3F7}d}\end{vmatrix}
&=({\color{#9CCC65}a}+{\color{#FFEB3B}k}{\color{#4FC3F7}c}){\color{#4FC3F7}d}-({\color{#9CCC65}b}+{\color{#FFEB3B}k}{\color{#4FC3F7}d}){\color{#4FC3F7}c}\\
&={\color{#9CCC65}a}{\color{#4FC3F7}d}+\cancel{{\color{#FFEB3B}k}{\color{#4FC3F7}c}{\color{#4FC3F7}d}}-{\color{#9CCC65}b}{\color{#4FC3F7}c}-\cancel{{\color{#FFEB3B}k}{\color{#4FC3F7}c}{\color{#4FC3F7}d}}\\
&={\color{#9CCC65}a}{\color{#4FC3F7}d}-{\color{#9CCC65}b}{\color{#4FC3F7}c}
\end{aligned}
$$

三维形式同理。

---

## 高维行列式：Leibniz 展开式

上面用公理推出了 $2\times2$、$3\times3$ 的行列式，但四维及更高维没法画图。用同样的几条性质（多线性、交换变号、单位面积）可以机械地把 $n$ 阶行列式完全展开，这就是常见教材上那个“很恐怖”的展开式。下面以四阶为例：

$$
M = \begin{vmatrix}
x_{11}&x_{12}&x_{13}&x_{14}\\
x_{21}&x_{22}&x_{23}&x_{24}\\
x_{31}&x_{32}&x_{33}&x_{34}\\
x_{41}&x_{42}&x_{43}&x_{44}
\end{vmatrix}
$$

### 第一步：逐行拆开（线性性）

每一行都写成 4 个“只有一个非零元”的行之和，四行各拆一次，展开出$4^{4}=256$ 项：

![[行列式展开_拆行.png|700]]

### 第二步：筛选——只有“每行每列各取一个”的项留下

只要某一列全是 $0$，行列式就是 $0$（等价于两列共线或线性相关，即退化）。
所以展开式中保留下来的项，必须在**每一行、每一列都恰好取到一个非零元**：

> 从第 $1$ 行取第 $\sigma(1)$ 列，第 $2$ 行取第 $\sigma(2)$ 列……其中 $\sigma$ 是 $\{1,2,3,4\}$ 的一个排列，即置换。

于是 256 项里只剩下 $4!=24$ 项，正好一一对应 $S_4$ 中的 24 个置换。

### 第三步：归位定号——用交换把非零元挪回主对角线

每个保留下来的项，非零元分布在一个置换位置上。通过**交换两行**把它变成对角行列式；每交换一次变号，交换的总次数记为 $\tau(\sigma)$，于是符号为 $(-1)^{\tau(\sigma)}$。

例如置换 $\sigma=(1\,2)(3\,4)$，即 $1\to2,\ 2\to1,\ 3\to4,\ 4\to3$，只需交换两对行，$\tau(\sigma)=2$：

$$
\begin{vmatrix}
0&x_{12}&0&0\\
x_{21}&0&0&0\\
0&0&0&x_{34}\\
0&0&x_{43}&0
\end{vmatrix}
=(-1)^{2}
\begin{vmatrix}
x_{12}&0&0&0\\
0&x_{21}&0&0\\
0&0&x_{34}&0\\
0&0&0&x_{43}
\end{vmatrix}
=(-1)^{2} x_{12}x_{21}x_{34}x_{43}
$$

![[行列式展开_置换.png|600]]

### 第四步：对全部置换求和

$$
\det A=\sum_{\sigma\in S_4}(-1)^{\tau(\sigma)}
{\color{#FFD54F}x_{1\sigma(1)}}
{\color{#9CCC65}x_{2\sigma(2)}}
{\color{#4FC3F7}x_{3\sigma(3)}}
{\color{#9575CD}x_{4\sigma(4)}}
$$

一般 $n$ 阶：

$$
\det A=\sum_{\sigma\in S_n}\operatorname{sgn}(\sigma)\prod_{i=1}^{n}a_{i,\sigma(i)},\qquad
\operatorname{sgn}(\sigma)=(-1)^{\tau(\sigma)}
$$

- $\tau(\sigma)$ 是**逆序对数**(把排列还原成 $1,2,\dots,n$ 所需相邻交换的次数); 符号只看奇偶。
- 视频里对“逆序数”的算法与标准定义略有出入（画面右侧有小字注释），但两者奇偶性一致，所以不影响行列式的正负号。

### 用展开式再证 $\det(\vec u,\vec u)=0$

若两列相同，取换位 $\tau=(j\ k)$：对每个 $\sigma$，$\sigma$ 与 $\sigma\circ\tau$ 给出的乘积完全相同（因为两列相等），而 $\operatorname{sgn}(\sigma\circ\tau)=-\operatorname{sgn}(\sigma)$，即符号相反。于是 24 项两两抵消，和为 $0$。
