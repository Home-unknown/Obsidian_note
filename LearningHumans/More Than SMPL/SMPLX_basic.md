# SMPLX 基础

> 原 notebook：[SMPLX_basic.ipynb](https://github.com/IsshikiHugh/LearningHumans/blob/main/notebooks/SMPLX_basic.ipynb) · [返回目录](README.md)
>
> **Markdown 说明：** 原 notebook 中的 Wis3D 交互式三维可视化无法在 Markdown 中渲染；本笔记保留对应代码与说明，需在 Python/Jupyter 环境中运行后查看。

SMPLX 在 SMPL 的基础上增加了完整的手部关节和富有表情的面部。

在本 notebook 中，我们将介绍 `smplx.SMPLX` 模型的基本用法，以及你可能会遇到的一些常见问题。

SMPL 家族中包含一系列与 SMPL 相关的模型，可以在 [SMPL wiki](https://meshcapade.wiki/SMPL) 中查看概览。

SMPLX 的基本用法与 SMPL 非常相似，因此我们不会详细重复基本概念，而是重点介绍它们之间的差异。不过，**SMPL 与 SMPLX 的数据在输入和输出上都有很大差异**，不要混淆。

## 准备工作

你还需要准备好 SMPL 的运行环境，详情请参考 [SMPL 基础](SMPL_basic.md)。

我们使用三个不同的检查点：`SMPLX_NEUTRAL.npz`、`SMPLX_MALE.npz` 和 `SMPLX_FEMALE.npz`。你可以从 [SMPL eXpressive](https://smpl-x.is.tue.mpg.de/) 获取。

下载 SMPLX 检查点后，请将它们放到 `data_inputs/body_models/smplx`，目录结构应如下所示：

```
.
├── SMPLX_FEMALE.npz
├── SMPLX_MALE.npz
└── SMPLX_NEUTRAL.npz
```

## 教程

### 环境准备

```python
# Packages you may use very often.
import torch
import numpy as np
from smplx import SMPL, SMPLX

# Things you don't need to care about. They are just for driving the tutorials.
from lib.path_manager import PathManager
from ez4d.vis.wis3d import HWis3D as Wis3D
from ez4d.kinematics.abstract_skeletons import Skeleton_SMPL22

pm = PathManager()
```

### 加载 SMPLX 模型

```python
B = 150

body_models = {}
genders = ['neutral', 'female', 'male']  # case insensitive

for gender in genders:
    body_models[gender] = SMPLX(
            model_path = pm.inputs / 'body_models' / 'smplx',
            gender     = gender,
            batch_size = 150,
        )

# Prepare some parameters for later inference.
body_model : SMPLX = body_models['neutral']  # use neutral for example

# Prepare mesh template for later visualization.
# Tips: mesh = vertices + faces, and the faces are the indices of vertices, which won't change across SMPL's outputs.
mesh_temp : np.ndarray = body_model.faces  # (20908, 3)
```

可以看到，`faces` 的形状发生了变化。这意味着 **SMPLX 模型的顶点与 SMPL 模型不同**。稍后我们会进一步讨论这一点。

另一点需要注意的是，`smplx.SMPLX` 的实现不支持通过其 API 进行动态批量推理。你需要在定义模型时指定 batch size。

不过，你仍可以通过修改 API 实现来支持批量推理，但这不在本 notebook 的讨论范围内。

### SMPL-X 推理

```python
# Inference.
smplx_out = body_model(
        betas         = torch.zeros(B, 10),
        global_orient = torch.zeros(B, 3),
        body_pose     = torch.zeros(B, 63),
        transl        = torch.zeros(B, 3),
    )

# Check output.
joints : torch.Tensor = smplx_out.joints    # (B, 127, 3)
verts  : torch.Tensor = smplx_out.vertices  # (B, 10475, 3)
print(joints.shape, verts.shape)
```

**输出：**

```text
torch.Size([150, 127, 3]) torch.Size([150, 10475, 3])
```

需要强调的是，`smplx.SMPLX` 的输入格式与 `smplx.SMPL` 不同。例如，传入 `body_pose` 的张量形状从 `(B, J, 3)` 变为 `(B, J'*3)`，其中 `J = 23`、`J' = 21`；`global_orient` 也是如此，形状从 `(B, 1, 3)` 变为 `(B, 1*3)`。

> `J'` 减少到 21 的原因是，SMPL-X 将手部姿态从身体姿态中解耦为 `left_hand_pose` 和 `right_hand_pose`，从而能够表达更复杂的手部动作。如果你感兴趣，可以查阅论文了解细节。这里不讨论手部。

还有一个参数需要说明：`transl`。与其它参数一样，不应该在 SMPL 和 SMPLX 之间共享平移参数。

```python
smplx_wis3d = Wis3D(
        pm.outputs / 'wis3d',
        'SMPLX',
    )

smplx_wis3d.add_motion_verts(
        verts  = verts[:1],
        name   = f'smplx_T_pose',
        offset = 0,
    )
```

```python
# Start the server. (Remember to terminate the cell before going on.)
!wis3d --vis_dir {pm.outputs / 'wis3d'} --host 0.0.0.0 --port 19090
```

**输出：**

```text
Serving on http://0.0.0.0:19090
^C
```

### SMPL-X 与 SMPL 对比

不仅输入格式发生了变化，输出格式也发生了变化。SMPL-X 模型的 `vertices` 与 SMPL 模型不同：SMPL-X 模型的顶点数为 `10475`，而 SMPL 模型为 `6890`。

你还可以看到，SMPL-X 模型的 T-Pose 比 SMPL 模型更“放松”。现在把它们放在一起对比一下差异。

```python
# Generate the SMPL T-pose.
body_model_smpl = SMPL( model_path=pm.inputs/'body_models'/'smpl', gender="neutral")
smpl_out = body_model_smpl()
smpl_verts = smpl_out.vertices
smpl_joints = smpl_out.joints
```

**输出：**

```text
WARNING: You are using a SMPL model, with only 10 shape coefficients.
```

```python
smpl_vs_smplx_wis3d = Wis3D(
        pm.outputs / 'wis3d',
        'SMPL v.s. SMPLX',
    )

# Visualize SMPL results.
smpl_vs_smplx_wis3d.add_motion_verts(
    verts  = smpl_verts[:1],
    name   = f'smpl_T_pose',
    offset = 0,
)

smpl_vs_smplx_wis3d.add_motion_skel(
    joints = smpl_joints[:1, :22],
    bones  = Skeleton_SMPL22.bones,
    colors = Skeleton_SMPL22.bone_colors,
    name   = f'smpl_T_pose',
    offset = 0,
)

# Visualize SMPL-X results.
smpl_vs_smplx_wis3d.add_motion_verts(
    verts  = verts[:1],
    name   = f'smplx_T_pose',
    offset = 0,
)

smpl_vs_smplx_wis3d.add_motion_skel(
    joints = joints[:1, :22],
    bones  = Skeleton_SMPL22.bones,
    colors = Skeleton_SMPL22.bone_colors,
    name   = f'smplx_T_pose',
    offset = 0,
)
```

```python
# Start the server. (Remember to terminate the cell before going on.)
!wis3d --vis_dir {pm.outputs / 'wis3d'} --host 0.0.0.0 --port 19090
```

**输出：**

```text
Serving on http://0.0.0.0:19090
^C
```

## 更多资源 / 常见问题

1. 可以在 SMPL、SMPL-H 和 SMPL-X 之间转换参数吗？
   - 可以，请参考以下链接：
     - https://github.com/vchoutas/smplx/blob/main/transfer_model/README.md
