通常指 **四象限反正切函数**（也叫双参数反正切）。

![[arctan.png|250]]
## 定义

$$
\operatorname{atan2}(y,x)=
\begin{cases}
\arctan\left(\frac{y}{x}\right), & x>0,\\
\arctan\left(\frac{y}{x}\right)+\pi, & x<0,\ y\ge 0,\\
\arctan\left(\frac{y}{x}\right)-\pi, & x<0,\ y<0,\\
+\frac{\pi}{2}, & x=0,\ y>0,\\
-\frac{\pi}{2}, & x=0,\ y<0,\\
\text{未定义}, & x=0,\ y=0.
\end{cases}
$$

返回值范围通常是：(−π,π]，也有实现返回 \[0,2π)，取决于语言/库。

原点处未定义：规定：`atan2(0, 0) = 0`

口诀：**一四不变，二加三减**

## 为什么需要两个自变量

1）反正切函数：$\theta = \arctan\left(\frac{y}{x}\right)$

只能得到 (−π/2,π/2) 内的角 即：锐角，无法区分：
- (1,1) 和 (−1,−1)：比值都是 1 
- (1,−1) 和 (−1,1)：比值都是 -1

2）四象限反正切函数：$\theta = \operatorname{atan2}(y, x)$
    
`atan2(y,x)` 利用 x、y 的符号确定象限，因此能返回 (−π,π] 的完整方向角。

## 几何意义

点 (x,y) 与正 x 轴的夹角：θ=atan2⁡(y,x)

- y>0,x>0：第一象限，0<θ<π/2

- y>0,x<0：第二象限，π/2<θ<π

- y<0,x<0：第三象限，−π<θ<−π/2

- y<0,x>0：第四象限，−π/2<θ<0

#### 动画
```python
import numpy as np  
import matplotlib.pyplot as plt  
from mpl_toolkits.mplot3d import Axes3D  # noqa  
  
# ============================================================  
# 数据  
# ============================================================  
xs = np.linspace(-5, 5, 400)  
ys = np.linspace(-5, 5, 400)  
X, Y = np.meshgrid(xs, ys)  
Z = np.arctan2(Y, X)          # 范围 (-pi, pi]  
# ============================================================  
# 图 1：二维热力图 + 等值线（最直观）  
# ============================================================  
fig1, ax1 = plt.subplots(figsize=(7, 6))  
im = ax1.imshow(Z, extent=[-5, 5, -5, 5], origin="lower",  
                cmap="hsv", vmin=-np.pi, vmax=np.pi, alpha=0.9)  
cbar = fig1.colorbar(im, ax=ax1, ticks=[-np.pi, -np.pi/2, 0, np.pi/2, np.pi])  
cbar.ax.set_yticklabels([r"$-\pi$", r"$-\pi/2$", "0", r"$\pi/2$", r"$\pi$"])  
cbar.set_label(r"$\operatorname{atan2}(y,x)$ / rad")  
  
ax1.contour(X, Y, Z, levels=np.linspace(-np.pi, np.pi, 17),  
            colors="k", linewidths=0.5, alpha=0.6)  
ax1.axhline(0, color="k", lw=1.2)  
ax1.axvline(0, color="k", lw=1.2)  
ax1.set_xlabel("x")  
ax1.set_ylabel("y")  
ax1.set_title(r"Heatmap of $\operatorname{atan2}(y,x)$")  
ax1.set_aspect("equal")  
  
# ============================================================  
# 图 2：方向场（单位向量 + 颜色表示角度）  
# ============================================================  
fig2, ax2 = plt.subplots(figsize=(7, 6))  
step = 15  
Xq, Yq = X[::step, ::step], Y[::step, ::step]  
Zq = Z[::step, ::step]  
  
# 单位方向向量 (cos theta, sin theta) 正比于 (x, y) 方向  
U = np.cos(Zq)  
V = np.sin(Zq)  
q = ax2.quiver(Xq, Yq, U, V, Zq, cmap="hsv",  
               angles="xy", scale_units="xy", scale=18,  
               width=0.004)  
cbar2 = fig2.colorbar(q, ax=ax2, ticks=[-np.pi, -np.pi/2, 0, np.pi/2, np.pi])  
cbar2.ax.set_yticklabels([r"$-\pi$", r"$-\pi/2$", "0", r"$\pi/2$", r"$\pi$"])  
cbar2.set_label(r"$\operatorname{atan2}(y,x)$ / rad")  
  
ax2.axhline(0, color="k", lw=1)  
ax2.axvline(0, color="k", lw=1)  
ax2.set_xlim(-5, 5)  
ax2.set_ylim(-5, 5)  
ax2.set_xlabel("x")  
ax2.set_ylabel("y")  
ax2.set_title(r"Direction field of $\operatorname{atan2}(y,x)$")  
ax2.set_aspect("equal")  
  
# ============================================================  
# 图 3：三维曲面（注意原点处有“撕裂”跳跃）  
# ============================================================  
fig3 = plt.figure(figsize=(8, 6))  
ax3 = fig3.add_subplot(111, projection="3d")  
  
# 稍微避开原点，避免 0/0 处的显示问题  
mask = (np.abs(X) > 1e-6) | (np.abs(Y) > 1e-6)  
surf = ax3.plot_surface(X, Y, np.where(mask, Z, np.nan),  
                        cmap="hsv", linewidth=0, antialiased=True,  
                        vmin=-np.pi, vmax=np.pi, alpha=0.95)  
cbar3 = fig3.colorbar(surf, ax=ax3, shrink=0.6,  
                      ticks=[-np.pi, -np.pi/2, 0, np.pi/2, np.pi])  
cbar3.ax.set_yticklabels([r"$-\pi$", r"$-\pi/2$", "0", r"$\pi/2$", r"$\pi$"])  
cbar3.set_label(r"$\operatorname{atan2}(y,x)$ / rad")  
  
ax3.set_xlabel("x")  
ax3.set_ylabel("y")  
ax3.set_zlabel(r"$\theta$")  
ax3.set_title(r"Surface of $\operatorname{atan2}(y,x)$")  
ax3.view_init(elev=35, azim=-60)  
  
plt.tight_layout()  
plt.show()
```
