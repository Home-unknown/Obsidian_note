# SMPL 细节

> 原 notebook：[SMPL_details.ipynb](https://github.com/IsshikiHugh/LearningHumans/blob/main/notebooks/SMPL_details.ipynb) · [返回目录](README.md)
>
> **Markdown 说明：** 原 notebook 中的 Wis3D 交互式三维可视化无法在 Markdown 中渲染；本笔记保留对应代码与说明，需在 Python/Jupyter 环境中运行后查看。

### 环境准备

```python
# Packages you may use very often.
import torch
import numpy as np
from smplx import SMPL
from smplx.vertex_ids import vertex_ids as VERTEX_IDS
import ez4d.geometry.rotation as ezrot

# Things you don't need to care about. They are just for driving the tutorials.
from lib.look_tool import look_tensor
from lib.path_manager import PathManager
from lib.viewer.wis3d_utils import HWis3D as Wis3D
from lib.skeleton import Skeleton_SMPL24

pm = PathManager()
```

```python
body_model_smpl = SMPL(
        model_path = pm.inputs / 'body_models' / 'smpl',
        gender     = 'neutral',
    )
```

**输出：**

```text
WARNING: You are using a SMPL model, with only 10 shape coefficients.
```

## 理解关节回归器

你可以从 `smplx.SMPL(...).J_regressor` 获取 `J_regressor`。它用于从顶点回归关节。具体来说，它是一个大小为 `(24, 6890)` 的矩阵，关节位置可以通过相关顶点位置的线性组合得到。

```python
J_regressor = body_model_smpl.J_regressor  # (24, 6890)
print(J_regressor.shape)

# Get 'g.t.' of the SMPL's output.
smpl_output = body_model_smpl()
v = smpl_output.vertices.detach()
j = smpl_output.joints[:, :24, :].detach()
print(f'v shape = {v.shape}, j shape = {j.shape}')

# Calculate the joints through J_regressor.
j_by_hand = torch.matmul(J_regressor[None], v)
print(f'j_by_hand shape = {j_by_hand.shape}')

# Check the difference.
delta = j - j_by_hand
_ = look_tensor(delta)
```

**输出：**

```text
torch.Size([24, 6890])
v shape = torch.Size([1, 6890, 3]), j shape = torch.Size([1, 24, 3])
j_by_hand shape = torch.Size([1, 24, 3])
shape = (1, 24, 3)	dtype = torch.float32	device = cpu	min/max/mean/std = [ -0.000000 -> 0.000000 ] ~ ( 0.000000, 0.000000 )
```

如你所见，它们之间只有极小的差异（对于前 24 个关节）。不过，如果你能从标准输出对象中直接取得关节，仍然建议那样做。

> 有时我们需要 SMPL 风格的 24 个关节，但手头只有 SMPL-X 风格的参数。如前所述，不能直接用 SMPL-X 参数得到 SMPL 的输出。但可以先使用回归器从 SMPL-X 风格的 10475 个顶点得到 SMPL 风格的 6890 个顶点，再使用 `J_regressor` 从回归出的 6890 个顶点得到 SMPL 风格的 24 个关节。这里不讨论这些细节，但你可以记住这个思路。

另一个需要了解的点是：回归器是稀疏的，也就是说其中大多数元素都是 0。下面我们来看具体细节。

```python
# Statistics of the J_regressor.
zero_cnt = (J_regressor == 0).sum().item()
total_cnt = J_regressor.numel()
print(f'Among the total {total_cnt}, there are {zero_cnt} zeros, zero rate: {zero_cnt / total_cnt:.6f}%.')

# Visualize the joints.
active_masks = (J_regressor != 0)  # (24, 6890)
J_regressor_wis3d = Wis3D(
        pm.outputs / 'wis3d',
        'SMPL-J_regressor',
    )
# Add first reference skeleton and mesh.
J_regressor_wis3d.add_motion_verts(verts=v.repeat(25, 1, 1), name=f'vertices', offset=0)
J_regressor_wis3d.add_motion_skel(joints=j.repeat(25, 1, 1), bones=Skeleton_SMPL24.bones, colors=Skeleton_SMPL24.bone_colors, name=f'skeleton', offset=0)

# Visualize each part of the J_regressor.
for i in range(24):
    mask = active_masks[i]
    v_masked = v[0, mask]
    # Visualize the things of interest.
    J_regressor_wis3d.set_scene_id(i+1)
    J_regressor_wis3d.add_point_cloud(vertices=v_masked, name=f'VOI-{i}')  # Vertices of interest used to regress i-th joint.
    J_regressor_wis3d.add_spheres(centers=v_masked, radius=0.01, name=f'VOI-{i}')  # VOI used to regress i-th joint.
    J_regressor_wis3d.add_spheres(centers=j[:1, i], radius=0.02, name=f'joint-{i}')  # i-th joint.
```

**输出：**

```text
Among the total 165360, there are 165124 zeros, zero rate: 0.998573%.
```

下面我们将可视化回归器中的非零元素，以展示究竟是哪些顶点影响了回归出的关节。你需要与 Wis3D 界面交互，查看你感兴趣的内容。

```python
# Start the server. (Remember to terminate the cell before going on.)
!wis3d --vis_dir {pm.outputs / 'wis3d'} --host 0.0.0.0 --port 19090
```

### 理解 45 个关节

你可能注意到，当我提到“关节”时，总是指前 24 个。但实际上 SMPL 模型默认返回 45 个关节。它们分别是什么？

这 45 个关节可以分为两部分：

1. 常见的 SMPL 关节：先由变形后的顶点回归得到，再通过姿态参数变换。它们就是前 24 个关节。
2. 从顶点中预先手工选出的关节：默认有 21 个。你可以从 `smplx.vertex_ids.vertex_ids['smplh']` 获取它们的名称和顶点索引，下面会打印出来。

```python
print(f'Selected joints from vertices.')
print(f'---------------------------------')
print(f'|  joint_name \t|\tvid\t|')
print(f'---------------------------------')
for k, v in VERTEX_IDS['smplh'].items():
    print(f'|  {k}  \t|\t{v}\t|')
print(f'---------------------------------')
```

**输出：**

```text
Selected joints from vertices.
---------------------------------
|  joint_name 	|	vid	|
---------------------------------
|  nose  	|	332	|
|  reye  	|	6260	|
|  leye  	|	2800	|
|  rear  	|	4071	|
|  lear  	|	583	|
|  rthumb  	|	6191	|
|  rindex  	|	5782	|
|  rmiddle  	|	5905	|
|  rring  	|	6016	|
|  rpinky  	|	6133	|
|  lthumb  	|	2746	|
|  lindex  	|	2319	|
|  lmiddle  	|	2445	|
|  lring  	|	2556	|
|  lpinky  	|	2673	|
|  LBigToe  	|	3216	|
|  LSmallToe  	|	3226	|
|  LHeel  	|	3387	|
|  RBigToe  	|	6617	|
|  RSmallToe  	|	6624	|
|  RHeel  	|	6787	|
---------------------------------
```

你可以查看 `smplx.SMPL` 的实现了解更多细节。SMPL 提供了一些自定义输出的 API，如果你需要修改输出关节的定义（例如改变顺序，或从顶点中选择更多关节），这些 API 会很有用。

### 轻量化

回归器的稀疏性说明：如果我们只需要关节位置，就不必计算所有顶点。回顾 SMPL 的推理过程，可以发现执行线性混合蒙皮（Linear Blend Skinning，LBS）时，我们可以跳过大量计算。

## 理解混合蒙皮

```python
def load_eg_params(eg_path):
    eg_params = np.load(eg_path, allow_pickle=True).item()
    betas = torch.from_numpy(eg_params['betas']).squeeze(0)  # (10,)
    poses = torch.cat([
            torch.from_numpy(eg_params['global_orient']).squeeze(0),  # (1, 3)
            torch.from_numpy(eg_params['body_pose']).squeeze(0),  # (23, 3)
        ], dim=0)  # (24, 3)
    poses[0, :] = 0  # clear the global rotation for easy visualization
    poses = ezrot.axis_angle_to_matrix(poses)  # (24, 3, 3)
    return betas, poses
```

```python
# Load example data.
betas, poses = load_eg_params(pm.inputs / 'examples/SMPL_ballerina.npy')
```

### 复现 LBS

为了方便测试不同情况，你只需更换加载的数据，然后重新运行本节（共 4 个代码块）即可。

```python
# Obtain the necessary data matrices from the body model for reproducing.
# These things are gender-specific and are contained in the SMPL model files.
v_template  = body_model_smpl.v_template   # (6890, 3)
shape_disp  = body_model_smpl.shapedirs    # (6890, 3, 10)
poses_disp  = body_model_smpl.posedirs     # (207=23*9, 20670=6890*3)
lbs_weights = body_model_smpl.lbs_weights  # (6890, 24)
parents     = body_model_smpl.parents      # (24,), indicating the kinematic stuctures
J_regressor = body_model_smpl.J_regressor  # (24, 6890)
```

```python
# Reproduce smplx.lbs.lbs().

# \bar{T}, the template in the rest pose.
v_temp = v_template.clone()  # (6890, 3)

# B_S, the shape-specific template deformation.
Bs = torch.einsum('l,mkl->mk', betas, shape_disp).clone()  # (6890, 3)
v_temp_Bs = v_temp + Bs  # (6890, 3)

# B_P, the pose-dependent template deformation.
ident = torch.eye(3)  # (3, 3), indicates 'offsets'
poses_feat = (poses[1:] - ident[None]).reshape(-1)  # (207=23*9,) root orientation not included.
Bp = torch.einsum('l,lk->k', poses_feat, poses_disp).reshape(6890, 3).clone()  # (6890, 3)
v_temp_Bs_Bp = v_temp_Bs + Bp  # (6890, 3)
v_temp_Bp = v_temp + Bp  # (6890, 3), for checking

# B_{pose}, we should perform a FK to get the global transformations for each joint.
from smplx.lbs import batch_rigid_transform, vertices2joints

def rig_v_temp(v):
    J_temp = vertices2joints(J_regressor, v[None])  # (1, 24, 3), the transformations is performed based on the skeleton
    J_final, joint_global_orents = batch_rigid_transform(poses, J_temp, parents)  # FK the local rotations to global ones
    A = joint_global_orents.squeeze(0)  # (24, 4, 4)
    W = lbs_weights  # (6890, 24)
    T = torch.einsum('vj,jxy->vxy', W, A)  # (6890, 4, 4), remove the rest pose
    homogen_coord = torch.ones([6890, 1])  # (6890, 1)
    v_posed_homo = torch.cat([v, homogen_coord], dim=1)  # (6890, 4)
    v_homo = torch.einsum('vij,vj->vi', T, v_posed_homo)  # (6890, 4)
    return {
        'j_temp' : J_temp.squeeze(),
        'j'      : J_final.squeeze(),
        'v'      : v_homo[:, :3]
    }

final_on_temp_Bs_Bp = rig_v_temp(v_temp_Bs_Bp)
final_on_temp_Bs    = rig_v_temp(v_temp_Bs)
final_on_temp       = rig_v_temp(v_temp)
final_on_temp_Bp    = rig_v_temp(v_temp_Bp)
```

```python
# Visualize.
LBS_wis3d = Wis3D(
        pm.outputs / 'wis3d',
        'SMPL-LBS',
    )
faces = body_model_smpl.faces

LBS_wis3d.set_scene_id(0)
LBS_wis3d.add_mesh(vertices = v_temp, faces = faces, name = 'v_template')
LBS_wis3d.add_motion_skel(
    joints = final_on_temp['j_temp'][None],
    bones  = Skeleton_SMPL24.bones,
    colors = Skeleton_SMPL24.bone_colors,
    name   = 'j_temp at mean pose',
    offset = 0,
)

LBS_wis3d.set_scene_id(1)
LBS_wis3d.add_mesh(vertices = v_temp_Bs, faces = faces, name = 'v_shaped')
LBS_wis3d.add_motion_skel(
    joints = final_on_temp_Bs['j_temp'][None],
    bones  = Skeleton_SMPL24.bones,
    colors = Skeleton_SMPL24.bone_colors,
    name   = 'j_temp after shape deformation',
    offset = 1,
)

LBS_wis3d.set_scene_id(2)
LBS_wis3d.add_mesh(vertices = v_temp_Bs_Bp, faces = faces, name = 'v_posed')
LBS_wis3d.add_motion_skel(
    joints = final_on_temp_Bs_Bp['j_temp'][None],
    bones  = Skeleton_SMPL24.bones,
    colors = Skeleton_SMPL24.bone_colors,
    name   = 'j_temp after shape deformation and pose-dependent deformation',
    offset = 2,
)

LBS_wis3d.set_scene_id(3)
LBS_wis3d.add_mesh(vertices=final_on_temp_Bs_Bp['v'], faces=faces, name='v_final')
LBS_wis3d.add_mesh(vertices=final_on_temp_Bs['v'],    faces=faces, name='v_final without B_P')
LBS_wis3d.add_mesh(vertices=final_on_temp_Bp['v'],    faces=faces, name='v_final without B_S')
LBS_wis3d.add_mesh(vertices=final_on_temp['v'],       faces=faces, name='v_final without B_P and B_S')
LBS_wis3d.add_motion_skel(
    joints = final_on_temp_Bs_Bp['j'][None],
    bones  = Skeleton_SMPL24.bones,
    colors = Skeleton_SMPL24.bone_colors,
    name   = 'j_final',
    offset = 3,
)
```

```python
# Start the server. (Remember to terminate the cell before going on.)
!wis3d --vis_dir {pm.outputs / 'wis3d'} --host 0.0.0.0 --port 19090
```
