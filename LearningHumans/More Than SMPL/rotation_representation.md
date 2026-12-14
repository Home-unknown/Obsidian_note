# 旋转表示

> 原 notebook：[rotation_representation.ipynb](https://github.com/IsshikiHugh/LearningHumans/blob/main/notebooks/rotation_representation.ipynb) · [返回目录](README.md)
>
> **Markdown 说明：** 原 notebook 中的 Wis3D 交互式三维可视化无法在 Markdown 中渲染；本笔记保留对应代码与说明，需在 Python/Jupyter 环境中运行后查看。

旋转在人体运动（和姿态）表示中非常重要。这里我们旨在简要介绍旋转表示及相关概念。我们不会深入讨论数学细节，而是提供一些直观理解和示例。

内容目录：

- 欧拉角
- 轴角表示
- 旋转矩阵与 6D 向量
- 四元数

## 教程

### 环境准备

```python
# Packages you may use very often.
import ez4d.geometry.rotation as ezrot
import torch
import numpy as np
from smplx import SMPL

# Things you don't need to care about. They are just for driving the tutorials.
from lib.path_manager import PathManager
from ez4d.vis.wis3d import HWis3D as Wis3D
from ez4d.kinematics.abstract_skeletons import Skeleton_SMPL24

pm = PathManager()
```

本章中，我们会通过数字人的朝向变化来可视化旋转的效果。你可以暂时忽略与 `SMPL` 模型相关的部分，我们会在 [SMPL 基础](SMPL_basic.md) 中介绍它。

```python
# We will use a digital human to represent the direction change.
body_model = SMPL(
        model_path = pm.inputs / 'body_models' / 'smpl',
        gender     = 'neutral',
    )
```

### 简单变换

你可能手头只有某一种旋转表示的数据，想把它转换为另一种表示。使用 `pytorch3d` 包可以轻松完成。这里给出一个将常见的其它表示转换为轴角表示的示例。

```python
def to_axis_angle(
    rotation   : torch.Tensor,
    rot_format : str,
):
    """ Utils to transform the rotation representation. """

    # 1. Transform the rotation representation to axis angle.
    if rot_format == "euler_angle":
        res = ezrot.euler_angles_to_matrix(rotation, "XYZ").reshape(-1, 1, 3)
    elif rot_format == "axis_angle":
        res = rotation.reshape(-1, 1, 3)
    elif rot_format == "rotation_matrix":
        res = ezrot.matrix_to_axis_angle(rotation).reshape(-1, 1, 3)
    elif rot_format == "rotation_6d":
        rotation = ezrot.rotation_6d_to_matrix(rotation)
        res = ezrot.matrix_to_axis_angle(rotation).reshape(-1, 1, 3)
    elif rot_format == "quaternion":
        res = ezrot.quaternion_to_matrix(rotation).reshape(-1, 1, 3)
    else:
        raise NotImplementedError(f"Unknown rotation format: {rot_format}")

    return res
```

### 欧拉角

你可以观看这个视频来直观理解欧拉角：
 [欧拉角 - 直观理解 | YouTube](https://www.youtube.com/watch?v=qqlLshaHqeE)

### 轴角表示

轴角表示是一个三维向量，记为 $[x, y, z]$。向量的方向表示旋转轴，向量的长度表示旋转角。

例如，向量 $\vec{r} = [x, y, z]$ 表示绕轴 $\frac{\vec{r}}{||\vec{r}||}$ 旋转 $||\vec{r}||$ 弧度。

### 旋转矩阵与 6D 向量

旋转矩阵是一个 3×3 矩阵，可用于表示三维空间中的旋转。

如果只取旋转矩阵的前两列，就得到一个 3×2 矩阵。将这个矩阵展平，就得到一个 6D 向量。

**那么，为什么需要用 6D 向量来表示旋转矩阵？**

基本思路是：对于轴角和欧拉角，需要用三角函数来连接角度与旋转矩阵。然而反三角函数并非完全连续，这会给神经网络训练带来困难。因此，我们不会使用任何显式包含“角度”的旋转表示。此外，欧拉角更麻烦，因为欧拉角与真实朝向（我使用“朝向”而不是“旋转”，是为了强调我们并不关心“中间的变换过程”）之间的映射并不唯一。

那么 3×3 旋转矩阵呢？与基于角度的表示相比，旋转矩阵有几个优点。但对于神经网络训练，它有一个问题：并非所有 3×3 矩阵都是合法的旋转矩阵。下面这篇论文提到，可以通过 Gram-Schmidt 正交化从 6D 向量恢复任意合法的旋转矩阵，而且这个映射是连续的。

详细解释可以查看：[On the Continuity of Rotation Representations in Neural Networks](http://arxiv.org/abs/1812.07035)。

我还推荐 [Daniel Holden](https://theorangeduck.com/page/about) 的这篇[博客](https://theorangeduck.com/page/unrolling-rotations)。

### 四元数

四元数是一个 4D 向量，可用于表示三维空间中的旋转。

## 参考文献

- [图形学笔记.旋转相关 | 二圈妹](https://zhuanlan.zhihu.com/p/66157419)
