**含义**：用三次绕坐标轴的连续旋转，描述三维姿态。按旋转顺序（XYZ、ZYX 等）依次转，顺序不一样结果完全不同。

**优点**：直观，人好理解，适合调参。

**缺点**：存在 **[[bonus_gimbal_lock.pdf|万向锁 (gimbal lock)]]**，特定角度下丢失一个旋转自由度，插值也不稳定。

wiki上关于欧拉角的解释：[[Euler_angles.pdf]]
翻译版：[[Euler_angles_translated.pdf]]

youtobe上关于欧拉角的解释：[欧拉角深入解读](https://www.youtube.com/watch?v=qqlLshaHqeE)