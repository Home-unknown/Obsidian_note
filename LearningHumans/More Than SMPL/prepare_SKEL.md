> 原文件：[third_party/prepare_SKEL.md](https://github.com/IsshikiHugh/LearningHumans/blob/main/third_party/prepare_SKEL.md) · [返回目录](README.md)
>
> 说明：下文命令中的相对路径（如 `third_party`、`data_inputs`）以原仓库根目录为基准。

# 准备 SKEL 模型

SKEL 提供了三个仓库，我们只需要其中一个。可以查看[官方安装说明](https://github.com/MarilynKeller/SKEL?tab=readme-ov-file#installation)。

```shell
# Preparation.
cd third_party  # just make sure you are in the right directory
conda create --name lh-skel --clone lh  # clone the original `lh` env to prevent conflict
conda activate lh-skel

# Start setting up.
git clone https://github.com/MarilynKeller/SKEL
pip install git+https://github.com/mattloper/chumpy
pip install -e .
```

然后，从[项目主页](https://skel.is.tue.mpg.de/)下载必要文件，点击 `Download/SKEL and BSM models` 即可下载。你可以把下载结果放在任意位置，然后为 `data_inputs/body_models/skel` 创建软链接；也可以直接将其放在 `data_inputs/body_models` 目录下并重命名为 `skel`。最终会得到如下目录结构：

```shell
.
└── data_inputs
    └── body_models
        └── skel -> skel_models_v1.1
            ├── Geometry
            ├── bsm.osim
            ├── changelog.txt
            ├── sample_motion
            ├── skel_female.pkl
            └── skel_male.pkl
```
