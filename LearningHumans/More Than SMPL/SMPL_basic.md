# SMPL 基础

> 原 notebook：[SMPL_basic.ipynb](https://github.com/IsshikiHugh/LearningHumans/blob/main/notebooks/SMPL_basic.ipynb) · [返回目录](README.md)
>
> **Markdown 说明：** 原 notebook 中的 Wis3D 交互式三维可视化无法在 Markdown 中渲染；本笔记保留对应代码与说明，需在 Python/Jupyter 环境中运行后查看。

SMPL 是一个经典的人体形状与姿态估计人体模型。我们可以从 SMPL 的结果中得到关节位置和网格顶点。

在本 notebook 中，我们将介绍 `smplx.SMPL` 模型的基本用法，带你初步了解四个参数，并讨论一些常见问题。

SMPL 家族中包含一系列与 SMPL 相关的模型，可以在 [SMPL wiki](https://meshcapade.wiki/SMPL) 中查看概览。

## 准备工作

通常我们使用三个不同的检查点：`SMPL_NEUTRAL.pkl`、`SMPL_MALE.pkl` 和 `SMPL_FEMALE.pkl`。第一个可以从 [SMPLify > Downloads > “SMPLIFY_CODE_V2.ZIP”](https://smplify.is.tue.mpg.de/download.php) 获取，另外两个则从 [SMPL > Downloads > “Download version 1.0.0 for Python 2.7 (female/male. 10 shape PCs)”](https://smpl.is.tue.mpg.de/download.php) 获取。你也可以通过类似 [这些代码行（例如 WHAM 的脚本）](https://github.com/yohanshin/WHAM/blob/2b54f7797391c94876848b905ed875b154c4a295/fetch_demo_data.sh#L2-L30) 的脚本下载。

> 如果你自己从官网下载检查点，得到的 `.pkl` 文件可能名为 `basicModel_neutral_lbs_10_207_0_v1.0.0.pkl`，而不是 `SMPL_NEUTRAL.pkl`。不用担心，把它重命名即可。

> `v1.0.0` 版本的人体模型通常约 37MB，只支持 **10** 个形状主成分（betas）。你也可以在 [SMPL > Downloads > “Download version 1.1.0 for Python 2.7 (female/male/neutral, 300 shape PCs)”](https://smpl.is.tue.mpg.de/download.php) 找到 `v1.1.0` 版本的男性、女性和中性人体模型，它们通常约 247MB，支持 **300** 个形状主成分（betas）。

下载 SMPL 检查点后，请将它们放到 `data_inputs/body_models/smpl`，目录结构应如下所示：

```
.
├── SMPL_FEMALE.pkl
├── SMPL_MALE.pkl
└── SMPL_NEUTRAL.pkl
```

## 教程

### 环境准备

```python
# Packages you may use very often.
import torch
import numpy as np
from smplx import SMPL

# Things you don't need to care about. They are just for driving the tutorials.
from lib.path_manager import PathManager
from ez4d.vis.wis3d import HWis3D as Wis3D
from ez4d.kinematics.abstract_skeletons import Skeleton_SMPL24

pm = PathManager()
```

### 加载 SMPL 模型

SMPL 针对不同性别有不同的模型权重。请确保在你的项目中使用正确的模型。

通常，如果我们无法获取性别信息，就使用中性模型。

为简单起见，这里我们只使用中性模型。如果你愿意，也可以尝试其它性别。只需在下一单元格中重新给 `body_model` 变量赋值，然后重新运行后面的单元格即可。

```python
body_models = {}
genders = ['neutral', 'female', 'male']  # case insensitive

for gender in genders:
    body_models[gender] = SMPL(
            model_path = pm.inputs / 'body_models' / 'smpl',
            gender     = gender,
        )
```

**输出：**

```text
WARNING: You are using a SMPL model, with only 10 shape coefficients.
WARNING: You are using a SMPL model, with only 10 shape coefficients.
WARNING: You are using a SMPL model, with only 10 shape coefficients.
```

```python
# Prepare some parameters for later inference.
B = 150
body_model : SMPL = body_models['neutral']  # use neutral for example

# Prepare mesh template for later visualization.
# Tips: mesh = vertices + faces, and the faces are the indices of vertices, which won't change across SMPL's outputs.
mesh_temp : np.ndarray = body_model.faces  # (13776, 3)
```

### SMPL 推理

```python
# Inference.
smpl_out = body_model(
        betas         = torch.zeros(B, 10),     # shape coefficients
        global_orient = torch.zeros(B, 1, 3),   # axis-angle representation
        body_pose     = torch.zeros(B, 23, 3),  # axis-angle representation
        transl        = torch.zeros(B, 3),
    )

# Check output.
joints : torch.Tensor = smpl_out.joints    # (B, 45, 3)
verts  : torch.Tensor = smpl_out.vertices  # (B, 6890, 3)
print(joints.shape, verts.shape)
```

**输出：**

```text
torch.Size([150, 45, 3]) torch.Size([150, 6890, 3])
```

### SMPL 骨架

SMPL 具有 24 个关节的骨架，可以从 SMPL 模型的输出中获取关节位置。

> 你可能会注意到，`smplx.SMPL` 总共返回 45 个关节。这里我们只将前 24 个关节称为骨架。关于这一点，可以查看 [SMPL 细节 — 理解 45 个关节](SMPL_details.md#理解%2045%20个关节) 了解更多。

下面展示了 SMPL 模型的关节索引。该图来自 [SMPL-made-simple-FAQs](https://files.is.tue.mpg.de/black/talks/SMPL-made-simple-FAQs.pdf)。

![SMPL 关节示意图](assets/SMPL-joints.png)

下面的代码给出了骨骼（运动学树中的边）。

```python
chains = [
    [ 0,  1,  4,  7, 10    ],  # left leg
    [ 0,  2,  5,  8, 11    ],  # right leg
    [ 0,  3,  6,  9, 12, 15],  # spine & head
    [ 9, 13, 16, 18, 20, 22],  # left arm
    [ 9, 14, 17, 19, 21, 23],  # right arm
]
bones = [
    [ 0,  1], [ 1,  4], [ 4,  7], [ 7, 10],            # left leg
    [ 0,  2], [ 2,  5], [ 5,  8], [ 8, 11],            # right leg
    [ 0,  3], [ 3,  6], [ 6,  9], [ 9, 12], [12, 15],  # spine & head
    [ 9, 13], [13, 16], [16, 18], [18, 20], [20, 22],  # left arm
    [ 9, 14], [14, 17], [17, 19], [19, 21], [21, 23],  # right arm
]
```

### SMPL 参数

下面我们通过几个示例来学习 SMPL 的主要参数。主要参数包括：

1. betas
2. global_orient
3. body_pose
4. transl

#### 1. betas | $\beta \in \mathbb{R}^{||\beta||}$

Betas 控制模型的形状。通常我们使用默认的 10 个形状系数。这取决于你加载的模型。

你可能之前见过下面这条提示，它表示你正在使用一个包含 10 个形状系数的模型。

> "WARNING: You are using a SMPL model, with only 10 shape coefficients."

```python
def learn_betas(
    selected_component : int = 0,
    lower_bound : int = -5,
    upper_bound : int = +5,
):
    def make_fake_data():
        fake_betas = torch.zeros(B, 10)
        fake_betas[:, selected_component] = torch.linspace(lower_bound, upper_bound, B)
        return fake_betas
    fake_betas = make_fake_data()

    # Inference.
    smpl_out = body_model(
            betas         = fake_betas,             # shape coefficients
            global_orient = torch.zeros(B, 1, 3),   # axis-angle representation
            body_pose     = torch.zeros(B, 23, 3),  # axis-angle representation
            transl        = torch.zeros(B, 3),
        )

    # Check output.
    joints : torch.Tensor = smpl_out.joints    # (B, 45, 3)
    verts  : torch.Tensor = smpl_out.vertices  # (B, 6890, 3)
    faces  : np.ndarray   = body_model.faces   # (13776, 3)

    def visualize_results():
        """ This part is to visualize the results. You are supposed to ignore this part. """
        shape_wis3d = Wis3D(
                pm.outputs / 'wis3d',
                'SMPL-parameters-beta',
            )

        shape_wis3d.add_motion_verts(
            verts  = verts,
            name   = f'betas[:, {selected_component}] from {lower_bound} to {upper_bound}',
            offset = 0,
        )
        shape_wis3d.add_motion_mesh(
            verts  = verts,
            faces  = faces,
            name   = f'surface: betas[:, {selected_component}] from {lower_bound} to {upper_bound}',
            offset = 0,
        )
        shape_wis3d.add_motion_skel(
            joints = joints[:, :24],
            bones  = Skeleton_SMPL24.bones,
            colors = Skeleton_SMPL24.bone_colors,
            name   = f'skeleton: betas[:, {selected_component}] from {lower_bound} to {upper_bound}',
            offset = 0,
        )
    visualize_results()
```

下面我们将可视化改变某个系数带来的效果。

这里的 `learn_betas(k)` 表示：当第 k 个系数从 -5 变化到 +5 时，可视化 SMPL 的输出。

```python
learn_betas(0)
learn_betas(1)
learn_betas(2)
```

现在启动查看器。

你会看到，当系数比较“尖锐”时，骨架会与网格错位。
有些系数控制身高、四肢长度等。

```python
# Start the server. (Remember to terminate the cell before going on.)
!wis3d --vis_dir {pm.outputs / 'wis3d'} --host 0.0.0.0 --port 19090
```

#### 2. global_orient | $\theta_r\in\mathbb{R}^3$（$\theta \in \mathbb{R}^{3\times24}$ 的一部分）

全局朝向（global_orient）控制虚拟人体的面部朝向，也就是根关节的“旋转”。

继续之前，你可能需要先了解 [轴角表示](https://en.wikipedia.org/wiki/Axis%E2%80%93angle_representation)。
例如，向量 $\vec{r} = [x, y, z]$ 表示绕轴 $\frac{\vec{r}}{||\vec{r}||}$ 旋转 $||\vec{r}||$ 弧度。

```python
def learn_orient():
    def make_fake_data():
        fake_orient = torch.zeros(B, 1, 3)
        fake_orient[   : 50, :, 0] = torch.linspace(0, 2 * np.pi, 50).reshape(50, 1)  # about x-axis
        fake_orient[ 50:100, :, 1] = torch.linspace(0, 2 * np.pi, 50).reshape(50, 1)  # about y-axis
        fake_orient[100:150, :, :] = torch.linspace(0, 2 * np.pi, 50).reshape(50, 1, 1).repeat(1, 1, 3)  # about x=y=z
        fake_orient[100:150, :, :] /= np.sqrt(3)  # Ensure the norm is 2pi.
        return fake_orient
    fake_orient = make_fake_data()

    # Inference.
    smpl_out = body_model(
            betas         = torch.zeros(B, 10),     # shape coefficients
            global_orient = fake_orient,            # axis-angle representation
            body_pose     = torch.zeros(B, 23, 3),  # axis-angle representation
            transl        = torch.zeros(B, 3),
        )

    # Check output.
    joints : torch.Tensor = smpl_out.joints    # (B, 45, 3)
    verts  : torch.Tensor = smpl_out.vertices  # (B, 6890, 3)
    faces  : np.ndarray   = body_model.faces   # (13776, 3)

    def visualize_results():
        """ This part is to visualize the results. You are supposed to ignore this part. """
        orient_wis3d = Wis3D(
                pm.outputs / 'wis3d',
                'SMPL-parameters-global_orient',
            )

        # Prepare the rotation axis.
        axis_x   = torch.tensor([[0, 0, 0], [3, 0, 0]], dtype=torch.float32)
        axis_y   = torch.tensor([[0, 0, 0], [0, 3, 0]], dtype=torch.float32)
        axis_xyz = torch.tensor([[0, 0, 0], [1, 1, 1]], dtype=torch.float32)
        axis_all = torch.concat(
            [
                axis_x.reshape(1, 2, 3).repeat(50, 1, 1),
                axis_y.reshape(1, 2, 3).repeat(50, 1, 1),
                axis_xyz.reshape(1, 2, 3).repeat(50, 1, 1),
            ], dim = 0)
        axis_all[:, :, :] += joints[:, [0], :] # move the axis to the root joints


        orient_wis3d.add_vec_seq(
            vecs = axis_all,
            name = 'rotation axis',
        )
        orient_wis3d.add_motion_verts(
            verts  = verts,
            name   = f'vertices',
            offset = 0,
        )
        orient_wis3d.add_motion_mesh(
            verts  = verts,
            faces  = faces,
            name   = f'surface',
            offset = 0,
        )
        orient_wis3d.add_motion_skel(
            joints = joints[:, :24],
            bones  = Skeleton_SMPL24.bones,
            colors = Skeleton_SMPL24.bone_colors,
            name   = f'skeleton',
            offset = 0,
        )
    visualize_results()
```

下面我们将可视化改变 `global_orient` 的效果。

这里的 `learn_orient()` 会以三种方式旋转数字人：

1. `fake_orient[  0: 50]` = $[0, 0, 0] \rightarrow [2\pi,  0, 0 ]$，绕 $x$ 轴旋转
2. `fake_orient[ 50:100]` = $[0, 0, 0] \rightarrow [ 0, 2\pi, 0 ]$，绕 $y$ 轴旋转
3. `fake_orient[100:150]` = $[0, 0, 0] \rightarrow [2\pi, 2\pi, 2\pi]/\sqrt{3}$，绕 $x=y=z$ 轴旋转

继续之前，请确保你已经理解轴角表示。

```python
learn_orient()
```

现在启动 Wis3D 查看器。

**你会看到，旋转轴从根关节的位置出发，而不是从坐标原点出发。**

```python
!wis3d --vis_dir {pm.outputs / 'wis3d'} --host 0.0.0.0 --port 19090
```

还有一点需要了解：全局朝向的具体数值与你使用的**坐标系**有关（例如相机坐标系、世界坐标系）；SMPL 中的平移也是如此。

#### 3. body_pose | $\theta_b\in\mathbb{R}^{3\times23}$（$\theta \in \mathbb{R}^{3\times24}$ 的一部分）

你应该对这些形状组合保持敏感：(23, 3)、(23, 6)、(23, 3, 3)、(69,)、(24, 3)、(24, 6)、(24, 3, 3)、(72,)。具有这些形状的张量或数组通常与身体姿态有关。

此外，姿态是以**运动学链**的方式表示的：`body_pose` 给出**每个关节相对于父关节的旋转**，SMPL 模型会求解一个**前向运动学**问题，得到每个关节的最终位置，也就是最终的姿态。

> 如果你对前向/逆运动学感兴趣，可以查看[这个课程（GAMES 105 Lec3）](https://www.bilibili.com/video/BV1GG4y1p7fF?p=3&vd_source=13807e82155f985591ed6f1b4e3434ed)。

有时我们会将 `global_orient` 和 `body_pose` 合并为一个包含 24 个“关节”的 `pose`，其中 `global_orient` 始终是 `pose` 的第一个元素。

虽然在 SMPL 中关节旋转以**轴角**形式表示，但训练网络时，人们更常使用从 3×3 旋转矩阵提取出的 **6D 旋转**表示。我们将在另一个 notebook 中深入讨论这个问题。

```python
def learn_body_pose(eg_path):
    def load_eg_params(eg_path):
        eg_params = np.load(eg_path, allow_pickle=True).item()
        eg_body_pose_aa = torch.from_numpy(eg_params['body_pose'])  # (1, 23, 3)
        return eg_body_pose_aa

    def make_fake_data():
        tgt_body_pose = load_eg_params(eg_path)  # (1, 23, 3)
        grad_weights = torch.linspace(0, 1, B).reshape(B, 1, 1)  # (B, 1, 1)
        fake_body_pose = grad_weights * tgt_body_pose  # (B, 23, 3)
        return fake_body_pose

    fake_body_pose = make_fake_data()  # (B, 23, 3)

    # Inference.
    smpl_out = body_model(
            betas         = torch.zeros(B, 10),    # shape coefficients
            global_orient = torch.zeros(B, 1, 3),  # axis-angle representation
            body_pose     = fake_body_pose,        # axis-angle representation
            transl        = torch.zeros(B, 3),
        )

    # Check output.
    joints : torch.Tensor = smpl_out.joints    # (B, 45, 3)
    verts  : torch.Tensor = smpl_out.vertices  # (B, 6890, 3)
    faces  : np.ndarray   = body_model.faces   # (13776, 3)

    def visualize_results():
        """ This part is to visualize the results. You are supposed to ignore this part. """
        orient_wis3d = Wis3D(
                pm.outputs / 'wis3d',
                'SMPL-parameters-body_pose',
            )

        orient_wis3d.add_motion_verts(
            verts  = verts,
            name   = f'vertices',
            offset = 0,
        )
        orient_wis3d.add_motion_mesh(
            verts  = verts,
            faces  = faces,
            name   = f'surface',
            offset = 0,
        )
        orient_wis3d.add_motion_skel(
            joints = joints[:, :24],
            bones  = Skeleton_SMPL24.bones,
            colors = Skeleton_SMPL24.bone_colors,
            name   = f'skeleton',
            offset = 0,
        )
    visualize_results()
```

```python
learn_body_pose(pm.inputs / 'examples/SMPL_ballerina.npy')
```

```python
!wis3d --vis_dir {pm.outputs / 'wis3d'} --host
```

#### 4. transl | $\Gamma\in\mathbb{R}^{3}$

平移控制虚拟人体在三维空间中的位置。在相机坐标系下，平移通常表示相机与人之间的距离；在世界坐标系下，平移通常类似人的移动。

我们也用“轨迹（trajectory）”一词表示根关节的历史位置。有时，“轨迹”会被投影到地面平面上。请记住，平移的具体含义与具体任务有关。

```python
def learn_transl(rotation:bool = False):
    def make_fake_data():
        phase = torch.arange(50) / 50.0 * (2 * np.pi)  # 0 ~ 2𝜋

        # Generate fake translation.
        fake_transl = torch.zeros(B, 3)
        # Part 1, [0, 50)
        fake_transl[   : 25, 2] = torch.sin(phase[:25])  # along z-axis
        fake_transl[ 25: 50, 1] = torch.sin(phase[:25])  # along y-axis
        # Part 2, [50, 75) + [75, 100)
        fake_transl[ 50:100, 1] = torch.sin(phase)       # along y-axis
        fake_transl[ 50: 75, 0] = torch.sin(phase[::2])  # along y-axis
        fake_transl[ 75:100, 2] = torch.sin(phase[::2])  # along y-axis
        # Part 3, [100, 150)
        fake_transl[100:150, 0] = torch.cos(phase) * phase / (2 * np.pi)
        fake_transl[100:150, 2] = torch.sin(phase) * phase / (2 * np.pi)

        # Generate fake rotation (if needed).
        fake_orient = torch.zeros(B, 1, 3)
        if rotation:
            fake_orient[:, :, 1] = torch.linspace(0, 3 * (2 * np.pi), B).reshape(B, 1)  # about y-axis

        return fake_transl, fake_orient

    fake_transl, fake_orient = make_fake_data()

    # Inference.
    smpl_out = body_model(
            betas         = torch.zeros(B, 10),     # shape coefficients
            global_orient = fake_orient,            # axis-angle representation
            body_pose     = torch.zeros(B, 23, 3),  # axis-angle representation
            transl        = fake_transl,
        )

    # Check output.
    joints : torch.Tensor = smpl_out.joints    # (B, 45, 3)
    verts  : torch.Tensor = smpl_out.vertices  # (B, 6890, 3)
    faces  : np.ndarray   = body_model.faces   # (13776, 3)

    def visualize_results():
        """ This part is to visualize the results. You are supposed to ignore this part. """
        transl_wis3d = Wis3D(
                pm.outputs / 'wis3d',
                'SMPL-parameters-transl',
            )

        transl_wis3d.add_traj(
            positions = fake_transl,
            name      = f'trajectory (rotating)' if rotation else 'trajectory',
            offset    = 0,
        )
        transl_wis3d.add_motion_verts(
            verts  = verts,
            name   = f'vertices (rotating)' if rotation else 'vertices',
            offset = 0,
        )
        transl_wis3d.add_motion_mesh(
            verts  = verts,
            faces  = faces,
            name   = f'surface (rotating)' if rotation else 'surface',
            offset = 0,
        )
        transl_wis3d.add_motion_skel(
            joints = joints[:, :24],
            bones  = Skeleton_SMPL24.bones,
            colors = Skeleton_SMPL24.bone_colors,
            name   = f'skeleton (rotating)' if rotation else 'skeleton',
            offset = 0,
        )
    visualize_results()
```

下面我们将可视化改变 `transl` 的效果。

这里的 `learn_transl()` 会让数字人移动。请自行查看代码，将代码中的设置与可视化结果中的移动对应起来。

```python
learn_transl(rotation=False)
learn_transl(rotation=True)
```

现在启动 Wis3D 查看器。

有两点需要注意：

1. `transl` 定义在静态坐标系中（相对于智能体的自身坐标系而言）。因此，朝向的变化不会影响平移。查看可视化结果会发现，旋转的人和未旋转的人的轨迹是相同的。
2. 根关节的位置与 SMPL 模型中的 `transl` 存在微小差异，因为在零姿态下根关节并不会位于坐标原点。

```python
!wis3d --vis_dir {pm.outputs / 'wis3d'} --host 0.0.0.0 --port 19090
```

## 参考文献

- [SMPL 项目主页](https://smpl.is.tue.mpg.de/)
- [SMPL-made-simple-FAQs](https://files.is.tue.mpg.de/black/talks/SMPL-made-simple-FAQs.pdf)
- [SMPL wiki](https://meshcapade.wiki/SMPL)
