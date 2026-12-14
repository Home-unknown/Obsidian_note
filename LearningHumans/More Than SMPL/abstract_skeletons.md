# 抽象骨架

> 原 notebook：[abstract_skeletons.ipynb](https://github.com/IsshikiHugh/LearningHumans/blob/main/notebooks/abstract_skeletons.ipynb) · [返回目录](README.md)

我们通常用由关键点和骨骼组成的骨架来表示人体在 2D 和 3D 中的姿态。这里我们将介绍当前一些常见骨架的定义。

你可以在 [MMPose 文档：2D 关键点数据集](https://mmpose.readthedocs.io/en/latest/dataset_zoo/2d_body_keypoint.html)（包括 COCO、MPII、MPII-TRB、AI Challenger、CrowdPose、OCHuman、MHP、Human-Art、ExLPose）和 [MMPose 文档：3D 关键点数据集](https://mmpose.readthedocs.io/en/latest/dataset_zoo/3d_body_keypoint.html)（包括 Human3.6M、CMU Panoptic、Campus/Shelf、UBody）中找到大量说明和可视化示例。

你可以在这些数据集中查看这些人体数据格式的可视化，而我将在下文中介绍其中的一些细节。

## COCO 17（MMPose 版本）

这里我们遵循 [MMPose 文档](https://mmpose.readthedocs.io/en/latest/dataset_zoo/2d_body_keypoint.html) 的说明。
在可视化中，你需要注意：COCO 17 并不是树状结构。

![COCO 17 关键点](assets/COCO-17.png)

```python
kp_names = [ 'nose', 'left_eye', 'right_eye', 'left_ear', 'right_ear', 'left_shoulder', 'right_shoulder', 'left_elbow', 'right_elbow', 'left_wrist', 'right_wrist', 'left_hip', 'right_hip', 'left_knee', 'right_knee', 'left_ankle', 'right_ankle' ]
kp_idx2name = { i: kp_names[i] for i in range(len(kp_names)) }
kp_name2idx = { kp_names[i]: i for i in range(len(kp_names)) }

bones_idx = [[15, 13], [13, 11], [16, 14], [14, 12], [11, 12], [5, 11], [6, 12], [5, 6], [5, 7], [6, 8], [7, 9], [8, 10], [1, 2], [0, 1], [0, 2], [1, 3], [2, 4], [3, 5], [4, 6]]
bones_names = [ (kp_names[i], kp_names[j]) for i, j in bones_idx ]

# Print what you need.
print (kp_idx2name)
print (kp_name2idx)
print (bones_names)
print (bones_idx)
```

**输出：**

```text
{0: 'nose', 1: 'left_eye', 2: 'right_eye', 3: 'left_ear', 4: 'right_ear', 5: 'left_shoulder', 6: 'right_shoulder', 7: 'left_elbow', 8: 'right_elbow', 9: 'left_wrist', 10: 'right_wrist', 11: 'left_hip', 12: 'right_hip', 13: 'left_knee', 14: 'right_knee', 15: 'left_ankle', 16: 'right_ankle'}
{'nose': 0, 'left_eye': 1, 'right_eye': 2, 'left_ear': 3, 'right_ear': 4, 'left_shoulder': 5, 'right_shoulder': 6, 'left_elbow': 7, 'right_elbow': 8, 'left_wrist': 9, 'right_wrist': 10, 'left_hip': 11, 'right_hip': 12, 'left_knee': 13, 'right_knee': 14, 'left_ankle': 15, 'right_ankle': 16}
[('left_ankle', 'left_knee'), ('left_knee', 'left_hip'), ('right_ankle', 'right_knee'), ('right_knee', 'right_hip'), ('left_hip', 'right_hip'), ('left_shoulder', 'left_hip'), ('right_shoulder', 'right_hip'), ('left_shoulder', 'right_shoulder'), ('left_shoulder', 'left_elbow'), ('right_shoulder', 'right_elbow'), ('left_elbow', 'left_wrist'), ('right_elbow', 'right_wrist'), ('left_eye', 'right_eye'), ('nose', 'left_eye'), ('nose', 'right_eye'), ('left_eye', 'left_ear'), ('right_eye', 'right_ear'), ('left_ear', 'left_shoulder'), ('right_ear', 'right_shoulder')]
[[15, 13], [13, 11], [16, 14], [14, 12], [11, 12], [5, 11], [6, 12], [5, 6], [5, 7], [6, 8], [7, 9], [8, 10], [1, 2], [0, 1], [0, 2], [1, 3], [2, 4], [3, 5], [4, 6]]
```

## SMPL 24

本节将介绍 SMPL 模型输出的骨架定义。

它是一个具有 24 个关节的树状运动学骨架。

![SMPL 关节示意图](assets/SMPL-joints.png)

```python
joint_names = [ 'Pelvis', 'L_Hip', 'R_Hip', 'Spine1', 'L_Knee', 'R_Knee', 'Spine2', 'L_Ankle', 'R_Ankle', 'Spine3', 'L_Foot', 'R_Foot', 'Neck', 'L_Collar', 'R_Collar', 'Head', 'L_Shoulder', 'R_Shoulder', 'L_Elbow', 'R_Elbow', 'L_Wrist', 'R_Wrist', 'L_Hand', 'R_Hand' ]
joint_idx2name = { i: joint_names[i] for i in range(len(joint_names)) }
joint_name2idx = { joint_names[i]: i for i in range(len(joint_names)) }

bones = [
    [ 0,  1], [ 1,  4], [ 4,  7], [ 7, 10],           # left leg
    [ 0,  2], [ 2,  5], [ 5,  8], [ 8, 11],           # right leg
    [ 0,  3], [ 3,  6], [ 6,  9], [ 9, 12], [12, 15], # spine & head
    [12, 13], [13, 16], [16, 18], [18, 20], [20, 22], # left arm
    [12, 14], [14, 17], [17, 19], [19, 21], [21, 23], # right arm
]
chains = [
    [0, 1, 4, 7, 10],         # left leg
    [0, 2, 5, 8, 11],         # right leg
    [0, 3, 6, 9, 12, 15],     # spine & head
    [12, 13, 16, 18, 20, 22], # left arm
    [12, 14, 17, 19, 21, 23], # right arm
]
parent = [-1, 0, 0, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 12, 12, 12, 13, 14, 16, 17, 18, 19, 20, 21]

# For fast visualization.
bone_colors = [
    [127,   0,   0], [148,  21,  21], [169,  41,  41], [191,  63,  63],                  # red
    [  0, 127,   0], [ 21, 148,  21], [ 41, 169,  41], [ 63, 191,  63],                  # green
    [  0,   0, 127], [ 15,  15, 143], [ 31,  31, 159], [ 47,  47, 175], [ 63,  63, 191], # blue
    [  0, 127, 127], [ 15, 143, 143], [ 31, 159, 159], [ 47, 175, 175], [ 63, 191, 191], # cyan
    [127,   0, 127], [143,  15, 143], [159,  31, 159], [175,  47, 175], [191,  63, 191], # magenta
]

# Print what you need.
print(joint_names)
print(joint_idx2name)
print(joint_name2idx)
print(chains)
print(bones)
print(parent)
print(bone_colors)
```

**输出：**

```text
['Pelvis', 'L_Hip', 'R_Hip', 'Spine1', 'L_Knee', 'R_Knee', 'Spine2', 'L_Ankle', 'R_Ankle', 'Spine3', 'L_Foot', 'R_Foot', 'Neck', 'L_Collar', 'R_Collar', 'Head', 'L_Shoulder', 'R_Shoulder', 'L_Elbow', 'R_Elbow', 'L_Wrist', 'R_Wrist', 'L_Hand', 'R_Hand']
{0: 'Pelvis', 1: 'L_Hip', 2: 'R_Hip', 3: 'Spine1', 4: 'L_Knee', 5: 'R_Knee', 6: 'Spine2', 7: 'L_Ankle', 8: 'R_Ankle', 9: 'Spine3', 10: 'L_Foot', 11: 'R_Foot', 12: 'Neck', 13: 'L_Collar', 14: 'R_Collar', 15: 'Head', 16: 'L_Shoulder', 17: 'R_Shoulder', 18: 'L_Elbow', 19: 'R_Elbow', 20: 'L_Wrist', 21: 'R_Wrist', 22: 'L_Hand', 23: 'R_Hand'}
{'Pelvis': 0, 'L_Hip': 1, 'R_Hip': 2, 'Spine1': 3, 'L_Knee': 4, 'R_Knee': 5, 'Spine2': 6, 'L_Ankle': 7, 'R_Ankle': 8, 'Spine3': 9, 'L_Foot': 10, 'R_Foot': 11, 'Neck': 12, 'L_Collar': 13, 'R_Collar': 14, 'Head': 15, 'L_Shoulder': 16, 'R_Shoulder': 17, 'L_Elbow': 18, 'R_Elbow': 19, 'L_Wrist': 20, 'R_Wrist': 21, 'L_Hand': 22, 'R_Hand': 23}
[[0, 1, 4, 7, 10], [0, 2, 5, 8, 11], [0, 3, 6, 9, 12, 15], [12, 13, 16, 18, 20, 22], [12, 14, 17, 19, 21, 23]]
[[0, 1], [1, 4], [4, 7], [7, 10], [0, 2], [2, 5], [5, 8], [8, 11], [0, 3], [3, 6], [6, 9], [9, 12], [12, 15], [12, 13], [13, 16], [16, 18], [18, 20], [20, 22], [12, 14], [14, 17], [17, 19], [19, 21], [21, 23]]
[-1, 0, 0, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 12, 12, 12, 13, 14, 16, 17, 18, 19, 20, 21]
[[127, 0, 0], [148, 21, 21], [169, 41, 41], [191, 63, 63], [0, 127, 0], [21, 148, 21], [41, 169, 41], [63, 191, 63], [0, 0, 127], [15, 15, 143], [31, 31, 159], [47, 47, 175], [63, 63, 191], [0, 127, 127], [15, 143, 143], [31, 159, 159], [47, 175, 175], [63, 191, 191], [127, 0, 127], [143, 15, 143], [159, 31, 159], [175, 47, 175], [191, 63, 191]]
```
