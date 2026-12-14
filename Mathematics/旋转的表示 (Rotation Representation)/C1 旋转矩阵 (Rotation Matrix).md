[[P3.5 ---空间伸缩 与 旋转---|线性代数 -> 空间伸缩与旋转]]
# 一. 旋转矩阵
 (二维) **坐标系**：原点 $O$、X轴单位向量 $e_1$，Y轴单位向量 $e_2$
**坐标**：从 原点 出发，沿 $e_1$ 走 x 步 ，再沿 $e_2$ 走 y 步

> e.g. 点A = (x ,y) = (3, 4) ，保证 |OA| 不变，逆时针旋转 30°，求 点A 坐标。
>
> 1. 坐标系不变，求 A与X轴夹角 θ ，然后 θ+30°，然后利用三角函数求坐标。
> 2. 坐标系改变，但满足 **线性变换**[^1]，
>	- 求 $e'_1$ 和 $e'_2$ 的坐标：$e'_1 \rightarrow (cosθ,sinθ)$，$e'_2 \rightarrow (-sinθ,cosθ)$
>	- 然后将 x 和 y，分别与 $e'_1$ 和 $e'_2$ 相乘，得到新的 $x'$ 和 $y'$ 

将 2. 的过程描述为 **旋转矩阵**：$R(\theta) = \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}$
> $e_1^{'}$ 和 $e_2^{'}$ 分别为 $R(\theta)$ 的第一列和第二列。

则对任意向量 $\vec{v} = \begin{bmatrix} x \\ y \end{bmatrix}$ 逆时针旋转 θ，变换后为 $\begin{bmatrix} x' \\ y' \end{bmatrix} = \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix}$
> 线性代数中常将向量按列排列

旋转矩阵 $R(\theta)$ 的 **逆矩阵**：$\mathbf{R}^{-1}(\theta) = \mathbf{R}^T(\theta) = \mathbf{R}(-\theta) = \begin{bmatrix} \cos\theta & \sin\theta \\ -\sin\theta & \cos\theta \end{bmatrix}$

$\det(\mathbf{R}) = \begin{vmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{vmatrix} = \cos^2\theta - (-\sin^2\theta) = \cos^2\theta + \sin^2\theta = 1$
> 行列式是线性变换后放大倍数。旋转不改变面积，与 $\det(\mathbf{R}) = 1$ 结论一致。
> 
> \[注]：行列式的 **正负号** 表示线性变换后有没有 **翻面**。
> $e_1$ 能 逆时针 旋转到 $e_2$ 的位置，线性变换后，如果 $e_1$ 还能逆时针旋转到 $e_2$ 的位置，则没有翻面；如果顺时针才能旋转，则翻面了。

# 二. 基本运算
1. 连着做两次旋转变换：$R(\beta) \, R(\alpha)$ - - (矩阵计算，先算的放右边)
2. $\alpha + \beta = 30^\circ + 45^\circ = 75^\circ$
3. $\begin{aligned} &\cos\beta \cos\alpha - \sin\beta \sin\alpha = \cos(\alpha + \beta) \quad \text{两角和公式} \end{aligned}$
4. $R(\beta) R(\alpha) = \begin{bmatrix} \cos(\alpha + \beta) & -\sin(\alpha + \beta) \\ \sin(\alpha + \beta) & \cos(\alpha + \beta) \end{bmatrix} = R(\alpha + \beta)$ -- (两角和公式的几何来历)

交换律：$R(\beta) \, R(\alpha) = R(\alpha) \, R(\beta)$

# 三. 三维旋转
**右手坐标系**：四指 x -> y，拇指 = z

**右手螺旋定则**：绕某个坐标系旋转时，按照右手螺旋定则确定旋转正方向。
![[三维坐标系.png|300]]

$$R_x(\theta) = \begin{bmatrix} 1 & 0 & 0 \\ 0 & \cos\theta & -\sin\theta \\ 0 & \sin\theta & \cos\theta \end{bmatrix},
R_y(\theta) = \begin{bmatrix} \cos\theta & 0 & \sin\theta \\ 0 & 1 & 0 \\ -\sin\theta & 0 & \cos\theta \end{bmatrix},
R_z(\theta) = \begin{bmatrix} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{bmatrix}$$

\[注]：三维空间没有交换律：$R_y \, R_z \neq R_z \, R_y$ （手性）

# 四. R 的理解
 $\mathbf{p} = R \, \mathbf{p'}$ ---> $\mathbf{p'} = R^{\mathrm{T}} \,\mathbf{p}$

> 重新理解上述两种方法：$R(30°) \approx \begin{bmatrix} 0.866 & -0.5 \\ 0.5 & 0.866 \end{bmatrix}$
> 1）坐标系不动，箭头自己转动 (2.10, 2.37)
> 2）坐标系转动，箭头自己不动 (3.10, -0.63)

$\mathbf{p} = x' \begin{bmatrix} 0.866 \\ 0.5 \end{bmatrix} + y' \begin{bmatrix} -0.5 \\ 0.866 \end{bmatrix}$， 即：$\mathbf{p} = R \, \mathbf{p'}$

$x' = 0.866*3 + 0.5*1 \approx 3.10$ 和 $y' = -0.5*3 + 0.866*1 \approx -0.63$

所以 R 有两种理解方式：
1）自己把箭头转走
2）新坐标系的一根轴在旧坐标系里的样子

**主动变换与被动变换，旋转矩阵相反**
$$\mathbf{p}_{old} = R \, \mathbf{p}_{new} <--->\mathbf{p}_{new} = R^{\mathrm{T}} \, \mathbf{p}_{old}$$ 

$R = \begin{bmatrix}\mid & \mid & \mid \\\boldsymbol{e}'_1 & \boldsymbol{e}'_2 & \boldsymbol{e}'_3 \\\mid & \mid & \mid\end{bmatrix}$，第一件事，确定：它把谁的坐标，翻译成谁的坐标？

# 五. 轴的朝向
云台：x前、y左、z上
相机(OpenCV)：x右、y下、z前
![[坐标轴示意图.png|400]]

>e.g. 相机 (Camera)：$P_c = (0.4,0.2,3)$，即：右0.4，下0.2，前3
>将相机坐标，翻译成云台坐标：
>矩阵的三列，就是相机的三根轴在云台坐标系里的样子
>相机的x朝右，在云台看来是-y，故第一列是：(0, -1, 0)
>相机的y朝下，在云台看来是-z，故第二列是：(0, 0, -1)
>相机的z朝前，在云台看来是+x，故第三列是：(1, 0, 0)

>$M = \begin{bmatrix} 0 & 0 & 1 \\ -1 & 0 & 0 \\ 0 & -1 & 0 \end{bmatrix}$，则：$\det(M) = 1$

>则：$M \, \mathbf{p}_c = (3,-0.4,-0.2)$
>故 按云台坐标系来说就是：前 3，右 0.4，下 0.2

世界坐标系：原点在云台中心，方向开机时定好

姿态矩阵：$R_g = R_z(30°) \, R_y(-10°)$，将云台坐标翻译成世界坐标：

$\begin{bmatrix} 0.85 & -0.50 & -0.15 \\ 0.49 & 0.87 & -0.09 \\ 0.17 & 0.00 & 0.98 \end{bmatrix}$ (按列排)

$\boldsymbol p_c = (0.4,\, 0.2,\, 3),\quad \boldsymbol p_g = (3,\, -0.4,\, -0.2),\quad \boldsymbol p_w = (2.79,\, 1.15,\, 0.32)$

相机 -> 云台 -> 世界
$\boldsymbol p_c \xrightarrow{M} \boldsymbol p_g \xrightarrow{R_g} \boldsymbol p_w$
$\boldsymbol p_w = R_g M \boldsymbol p_c$

相机 <- 云台 <- 世界
$\boldsymbol p_c \xleftarrow{M^\mathsf{T}} \boldsymbol p_g \xleftarrow{R_g^\mathsf{T}} \boldsymbol p_w$
$\boldsymbol p_c = M^\mathsf{T} R_g^\mathsf{T} \boldsymbol p_w$



[^1]: **线性变换**：(1) 直线经过变换之后仍然是直线； (2) 点位置保持不变； (3) 保持网格线平行并且等距 分布，网格变换后整体变为平行四边形； (4) 任何直线（包括对角线）不能弯曲
