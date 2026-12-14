# SKEL 基础

> 原 notebook：[SKEL_basic.ipynb](https://github.com/IsshikiHugh/LearningHumans/blob/main/notebooks/SKEL_basic.ipynb) · [返回目录](README.md)
>
> **Markdown 说明：** 原 notebook 中的 Wis3D 交互式三维可视化无法在 Markdown 中渲染；本笔记保留对应代码与说明，需在 Python/Jupyter 环境中运行后查看。

SKEL 统一了 SMPL 模型和 BSM 模型，能够用同一套参数同时表示逼真的人体皮肤和人体骨架。

本 notebook 将介绍 `skel` 模型的基本用法。

## 准备工作

你需要按照 SKEL 官方网站的说明，将 SKEL 模型安装到 `third_party` 文件夹中。可以先查看[这里](prepare_SKEL.md)的说明。

## 教程

### 环境准备

```python
# Packages you may use very often.
import torch
import numpy as np
from smplx import SMPL
from skel.skel_model import SKEL

# Things you don't need to care about. They are just for driving the tutorials.
from lib.path_manager import PathManager
from ez4d.vis.wis3d import HWis3D as Wis3D
from ez4d.kinematics.abstract_skeletons import Skeleton_SMPL24

pm = PathManager()
```

### 加载 SMPL 模型

```python
skel_models = {}
genders = ['male', 'female']

for gender in genders:
    skel_models[gender] = SKEL(
            model_path = pm.inputs / 'body_models' / 'skel_models_v1.1',
            gender     = gender,
        )
```

```python
# Prepare some parameters for later inference.
B = 10
skel_model : SKEL = skel_models['male']  # use male for example

# Prepare mesh template for later visualization.
# Tips: mesh = vertices + faces, and the faces are the indices of vertices, which won't change across SKEL's outputs.
skin_mesh_temp : np.ndarray = skel_model.skin_f  # (13776, 3)
print(f'skin_mesh_temp.shape: {skin_mesh_temp.shape}')
skel_mesh_temp : np.ndarray = skel_model.skel_f  # (126665, 3)
print(f'skel_mesh_temp.shape: {skel_mesh_temp.shape}')
```

**输出：**

```text
skin_mesh_temp.shape: torch.Size([13776, 3])
skel_mesh_temp.shape: torch.Size([126665, 3])
```

如你所见，SKEL 模型有两种网格：一种是 SMPL 风格的皮肤网格，另一种是 BSM 风格的骨架网格。骨架网格的拓扑比皮肤网格复杂得多，这意味着生成骨架顶点的内存开销远高于皮肤网格。之后你会看到，SKEL 允许我们关闭骨架顶点的生成。

### SKEL 推理

```python
# Inference.
skel_out = skel_model(
        betas    = torch.zeros(B, 10),  # shape coefficients
        poses    = torch.zeros(B, 46),  # Euler-angle representation
        trans    = torch.zeros(B, 3),
        skelmesh = True,  # default `True`, turn off this to save memory
    )

# Check output.
joints     : torch.Tensor = skel_out.joints      # (B, 45, 3)
skin_verts : torch.Tensor = skel_out.skin_verts  # (B, 6890, 3)
skel_verts : torch.Tensor = skel_out.skel_verts  # (B, 247252, 3)
print(f'joint.shape: {tuple(joints.shape)}')
print(f'skin_verts.shape: {tuple(skin_verts.shape)}')
print(f'skel_verts.shape: {tuple(skel_verts.shape)}')
```

**输出：**

```text
joint.shape: (10, 24, 3)
skin_verts.shape: (10, 6890, 3)
skel_verts.shape: (10, 247252, 3)
```

如你所见，骨架的顶点数量远多于皮肤。这会对批量推理产生负面影响。幸运的是，可以关闭骨架顶点来节省内存。

#### SKEL 骨架

SKEL 的关节定义如下。

如你所见，与 SMPL 不同，SKEL 并非所有关节都有 3 个自由度。在下图中，每个关节标注为：`<joint_id> <joint_name>(<DoF>)`。

![SKEL 关节示意图](assets/SKEL-joints.png)

下面给出骨骼（运动学树中的边）和关节定义。

```python
chains = [
    [ 0,  1,  2,  3,  4,  5],  # right leg
    [ 0,  6,  7,  8,  9, 10],  # left leg
    [ 0, 11, 12, 13],          # spine & head
    [12, 14, 15, 16, 17, 18],  # right arm
    [12, 19, 20, 21, 22, 23],  # left arm
]
bones = [
    [ 0,  1], [ 1,  2], [ 2,  3], [ 3,  4], [ 4,  5],  # right leg
    [ 0,  6], [ 6,  7], [ 7,  8], [ 8,  9], [ 9, 10],  # left leg
    [ 0, 11], [11, 12], [12, 13],                      # spine & head
    [12, 14], [14, 15], [15, 16], [16, 17], [17, 18],  # right arm
    [12, 19], [19, 20], [20, 21], [21, 22], [22, 23],  # left arm
]
parents = [-1, 0, 1, 2, 3, 4, 0, 6, 7, 8, 9, 0, 11, 12, 12, 14, 15, 16, 17, 12, 19, 20, 21, 22]

# 24 joints ~ 46 DoF
components = [
    {'qid': 0, 'name': 'pelvis', 'jid': 0},
    {'qid': 1, 'name': 'pelvis', 'jid': 0},
    {'qid': 2, 'name': 'pelvis', 'jid': 0},
    {'qid': 3, 'name': 'femur-r', 'jid': 1},
    {'qid': 4, 'name': 'femur-r', 'jid': 1},
    {'qid': 5, 'name': 'femur-r', 'jid': 1},
    {'qid': 6, 'name': 'tibia-r', 'jid': 2},
    {'qid': 7, 'name': 'talus-r', 'jid': 3},
    {'qid': 8, 'name': 'calcn-r', 'jid': 4},
    {'qid': 9, 'name': 'toes-r', 'jid': 5},
    {'qid': 10, 'name': 'femur-l', 'jid': 6},
    {'qid': 11, 'name': 'femur-l', 'jid': 6},
    {'qid': 12, 'name': 'femur-l', 'jid': 6},
    {'qid': 13, 'name': 'tibia-l', 'jid': 7},
    {'qid': 14, 'name': 'talus-l', 'jid': 8},
    {'qid': 15, 'name': 'calcn-l', 'jid': 9},
    {'qid': 16, 'name': 'toes-l', 'jid': 10},
    {'qid': 17, 'name': 'lumbar', 'jid': 11},
    {'qid': 18, 'name': 'lumbar', 'jid': 11},
    {'qid': 19, 'name': 'lumbar', 'jid': 11},
    {'qid': 20, 'name': 'thorax', 'jid': 12},
    {'qid': 21, 'name': 'thorax', 'jid': 12},
    {'qid': 22, 'name': 'thorax', 'jid': 12},
    {'qid': 23, 'name': 'head', 'jid': 13},
    {'qid': 24, 'name': 'head', 'jid': 13},
    {'qid': 25, 'name': 'head', 'jid': 13},
    {'qid': 26, 'name': 'scapula-r', 'jid': 14},
    {'qid': 27, 'name': 'scapula-r', 'jid': 14},
    {'qid': 28, 'name': 'scapula-r', 'jid': 14},
    {'qid': 29, 'name': 'humerus-r', 'jid': 15},
    {'qid': 30, 'name': 'humerus-r', 'jid': 15},
    {'qid': 31, 'name': 'humerus-r', 'jid': 15},
    {'qid': 32, 'name': 'ulna-r', 'jid': 16},
    {'qid': 33, 'name': 'radius-r', 'jid': 17},
    {'qid': 34, 'name': 'hand-r', 'jid': 18},
    {'qid': 35, 'name': 'hand-r', 'jid': 18},
    {'qid': 36, 'name': 'scapula-l', 'jid': 19},
    {'qid': 37, 'name': 'scapula-l', 'jid': 19},
    {'qid': 38, 'name': 'scapula-l', 'jid': 19},
    {'qid': 39, 'name': 'humerus-l', 'jid': 20},
    {'qid': 40, 'name': 'humerus-l', 'jid': 20},
    {'qid': 41, 'name': 'humerus-l', 'jid': 20},
    {'qid': 42, 'name': 'ulna-l', 'jid': 21},
    {'qid': 43, 'name': 'radius-l', 'jid': 22},
    {'qid': 44, 'name': 'hand-l', 'jid': 23},
    {'qid': 45, 'name': 'hand-l', 'jid': 23},
]
```

### SKEL 与 SMPL 对比

```python
rnd_trans = torch.rand(B, 3)

# Generate the SMPL T-pose.
smpl_model = SMPL(model_path=pm.inputs/'body_models'/'smpl', gender="male")
smpl_out = smpl_model(
        betas         = torch.zeros(B, 10),     # shape coefficients
        global_orient = torch.zeros(B, 1, 3),   # axis-angle representation
        body_pose     = torch.zeros(B, 23, 3),  # axis-angle representation
        transl        = rnd_trans,
    )
smpl_verts = smpl_out.vertices
# smpl_joints = smpl_out.joints

skel_out = skel_model(
        betas    = torch.zeros(B, 10),  # shape coefficients
        poses    = torch.zeros(B, 46),  # Euler-angle representation
        trans    = rnd_trans,
        skelmesh = False,
    )
skel_verts = skel_out.skin_verts
# skel_joints = skel_out.joints
```

**输出：**

```text
WARNING: You are using a SMPL model, with only 10 shape coefficients.
```

```python
skel_vs_smpl_wis3d = Wis3D(
        pm.outputs / 'wis3d',
        'SMPL v.s. SKEL',
    )

# Visualize SMPL results.
skel_vs_smpl_wis3d.add_motion_verts(
    verts  = smpl_verts,
    name   = f'smpl_T_pose',
    offset = 0,
)

# Visualize SMPL-H results.
skel_vs_smpl_wis3d.add_motion_verts(
    verts  = skel_verts,
    name   = f'skel_T_pose',
    offset = 0,
)
```

## 相关工作

查看 [HSMR: Reconstructing Humans with a Biomechanically Accurate Skeleton](https://isshikihugh.github.io/HSMR/) 了解如何从单张图像回归 SKEL 参数。
