# SMPLH 基础

> 原 notebook：[SMPLH_basic.ipynb](https://github.com/IsshikiHugh/LearningHumans/blob/main/notebooks/SMPLH_basic.ipynb) · [返回目录](README.md)
>
> **Markdown 说明：** 原 notebook 中的 Wis3D 交互式三维可视化无法在 Markdown 中渲染；本笔记保留对应代码与说明，需在 Python/Jupyter 环境中运行后查看。

SMPLH 在 SMPL 的基础上增加了手部姿态。

在本 notebook 中，我们将介绍 `smplx.SMPLH` 模型的基本用法，以及你可能会遇到的一些常见问题。

SMPL 家族中包含一系列与 SMPL 相关的模型，可以在 [SMPL wiki](https://meshcapade.wiki/SMPL) 中查看概览。

SMPLH 的基本用法与 SMPL 非常相似，因此我们不会详细重复基本概念，而是重点介绍它们之间的差异。不过，**SMPL 与 SMPLH 的数据在输入和输出上都有一些差异**，不要混淆。

## 准备工作

你还需要准备好 SMPL 的运行环境，详情请参考 [SMPL 基础](SMPL_basic.md)。

你可以从 [MANO](https://mano.is.tue.mpg.de/) 获取检查点，点击“Download/Extended SMPL+H model”即可下载。你可能注意到其中既有 `.npz` 后缀的检查点，也有 `.pkl` 后缀的检查点。区别在于：**`.npz` 模型的 betas 有 16 个分量，而 `.pkl` 模型使用经典的 10 个 betas 分量**。

下载 SMPLH 检查点后，请将它们放到 `data_inputs/body_models/smplh`，目录结构应如下所示：

```
.
├── SMPLH_FEMALE.pkl    # beta 10
├── SMPLH_MALE.pkl      # beta 10
├── female
│   └── model.npz       # beta 16
├── male
│   └── model.npz       # beta 16
└── neutral
    └── model.npz       # beta 16
```

## 教程

### 环境准备

```python
# Packages you may use very often.
import torch
import numpy as np
from smplx import SMPL, SMPLH

# Things you don't need to care about. They are just for driving the tutorials.
from lib.path_manager import PathManager
from ez4d.vis.wis3d import HWis3D as Wis3D
from ez4d.kinematics.abstract_skeletons import Skeleton_SMPL24, Skeleton_SMPL22

pm = PathManager()
```

### 加载 SMPLH 模型

```python
B = 150

body_models = {}
genders = ['female', 'male']  # case insensitive

for gender in genders:
    body_models[gender] = SMPLH(
            model_path = pm.inputs / 'body_models' / 'smplh',
            gender     = gender,
            batch_size = 150,
        )

# Prepare some parameters for later inference.
body_model : SMPLH = body_models['male']  # use male for example
print(body_model.shapedirs.shape)        # (6890, 3, 10)

# Prepare mesh template for later visualization.
# Tips: mesh = vertices + faces, and the faces are the indices of vertices, which won't change across SMPL's outputs.
mesh_temp : np.ndarray = body_model.faces
print(mesh_temp.shape)  # (13776, 3)
```

**输出：**

```text
WARNING: You are using a SMPL+H model, with only 10 shape coefficients.
WARNING: You are using a SMPL+H model, with only 10 shape coefficients.
torch.Size([6890, 3, 10])
(13776, 3)
```

可以看到，`faces` 的形状没有变化。这意味着 **SMPLH 模型的顶点与 SMPL 模型相似**。稍后我们会进一步讨论这一点。

前面提到，SMPLH 模型的 `betas` 可以有 16 个分量。虽然 `smplx.SMPLH` 并不直接支持 16 维 betas，但如果你需要使用它，可以使用下面的代码：

```python
from typing import Union
from pathlib import Path
from smplx.utils import Struct

def build_smplh_16(bm_path:Union[str, Path], batch_size:int):
    if isinstance(bm_path, Path):
        bm_path = str(bm_path)

    smplh_dict = np.load(bm_path, encoding="latin1")
    data_struct = Struct(**smplh_dict)
    data_struct.hands_componentsl = np.zeros((0))
    data_struct.hands_componentsr = np.zeros((0))
    data_struct.hands_meanl = np.zeros((15 * 3))
    data_struct.hands_meanr = np.zeros((15 * 3))
    V, D, B = data_struct.shapedirs.shape
    data_struct.shapedirs = np.concatenate(
        [data_struct.shapedirs, np.zeros((V, D, SMPL.SHAPE_SPACE_DIM - B))],
        axis=-1,
    )  # super hacky way to let smplh use 16-size beta
    kwargs = {
            "model_type"           : "smplh",
            "data_struct"          : data_struct,
            "num_betas"            : 16,
            "num_expression_coeffs": 10,
            "use_pca"              : False,
            "flat_hand_mean"       : False,
            "batch_size"           : batch_size,
        }
    return SMPLH(bm_path, **kwargs)

body_models_16 = {}
genders_16 = ['neutral', 'female', 'male']  # case sensitive

for gender in genders_16:
    bm_path = pm.inputs / 'body_models' / 'smplh' / gender / 'model.npz'
    body_models_16[gender] = build_smplh_16(bm_path, B)

body_model_16 : SMPLH = body_models_16['neutral']
print(body_model_16.shapedirs.shape)  # (6890, 3, 16)

# Prepare mesh template for later visualization.
# Tips: mesh = vertices + faces, and the faces are the indices of vertices, which won't change across SMPL's outputs.
mesh_temp_16 : np.ndarray = body_model_16.faces
print(mesh_temp_16.shape)  # (13776, 3)
```

**输出：**

```text
torch.Size([6890, 3, 16])
(13776, 3)
```

### SMPL-H 推理

```python
# Inference.
smplh_out = body_model(
        betas         = torch.zeros(B, 10),
        global_orient = torch.zeros(B, 3),
        body_pose     = torch.zeros(B, 63),
        transl        = torch.zeros(B, 3),
    )

# Check output.
joints : torch.Tensor = smplh_out.joints    # (B, 73, 3)
verts  : torch.Tensor = smplh_out.vertices  # (B, 6890, 3)
print(joints.shape, verts.shape)
```

**输出：**

```text
torch.Size([150, 73, 3]) torch.Size([150, 6890, 3])
```

需要强调的是，`smplx.SMPLH` 的输入格式与 `smplx.SMPL` 不同。例如，传入 `body_pose` 的张量形状从 `(B, J, 3)` 变为 `(B, J'*3)`，其中 `J = 23`、`J' = 21`；`global_orient` 也是如此，形状从 `(B, 1, 3)` 变为 `(B, 1*3)`。

> `J'` 减少到 21 的原因是，SMPL-X 将手部姿态从身体姿态中解耦为 `left_hand_pose` 和 `right_hand_pose`，从而能够表达更复杂的手部动作。如果你感兴趣，可以查阅论文了解细节。这里不讨论手部。

稍后你会看到，SMPL 和 SMPL-H 的输出网格非常相似，但仍存在一些细微差异。

```python
smplh_wis3d = Wis3D(
        pm.outputs / 'wis3d',
        'SMPLH',
    )

smplh_wis3d.add_motion_verts(
        verts  = verts[:1],
        name   = f'smplh_T_pose',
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

### SMPL-H 与 SMPL 对比

SMPL 和 SMPL-H 的输出非常相似，但仍存在一些细微差异。例如，你会发现 SMPL-H 的手部比 SMPL 更真实。

```python
# Generate the SMPL T-pose.
body_model_smpl = SMPL(model_path=pm.inputs/'body_models'/'smpl', gender="neutral")
smpl_out = body_model_smpl()
smpl_verts = smpl_out.vertices
smpl_joints = smpl_out.joints
```

**输出：**

```text
WARNING: You are using a SMPL model, with only 10 shape coefficients.
```

```python
smpl_vs_smplh_wis3d = Wis3D(
        pm.outputs / 'wis3d',
        'SMPL v.s. SMPLH',
    )

# Visualize SMPL results.
smpl_vs_smplh_wis3d.add_motion_verts(
    verts  = smpl_verts[:1],
    name   = f'smpl_T_pose',
    offset = 0,
)

smpl_vs_smplh_wis3d.add_motion_skel(
    joints = smpl_joints[:1, :22],
    bones  = Skeleton_SMPL22.bones,
    colors = Skeleton_SMPL22.bone_colors,
    name   = f'smpl_T_pose',
    offset = 0,
)

# Visualize SMPL-H results.
smpl_vs_smplh_wis3d.add_motion_verts(
    verts  = verts[:1],
    name   = f'smplh_T_pose',
    offset = 0,
)

smpl_vs_smplh_wis3d.add_motion_skel(
    joints = joints[:1, :22],
    bones  = Skeleton_SMPL22.bones,
    colors = Skeleton_SMPL22.bone_colors,
    name   = f'smplh_T_pose',
    offset = 0,
)

# Use J_regressor to get the skeleton.
# If you need to change the results to SMPL's format, this way might be better.
J_regressor = body_model_smpl.J_regressor
print(J_regressor.shape)  # (24, 6890)
joints_regressed = J_regressor @ verts
print(joints_regressed.shape)  # (B, 24, 3)

smpl_vs_smplh_wis3d.add_motion_skel(
    joints = joints_regressed[:1, :22],
    bones  = Skeleton_SMPL22.bones,
    colors = Skeleton_SMPL22.bone_colors,
    name   = f'smplh_T_pose_regressed',
    offset = 0,
)
```

**输出：**

```text
torch.Size([24, 6890])
torch.Size([150, 24, 3])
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
