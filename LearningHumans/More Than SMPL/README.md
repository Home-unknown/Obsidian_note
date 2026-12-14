# More Than SMPL

> 整理自 [IsshikiHugh/LearningHumans](https://github.com/IsshikiHugh/LearningHumans) 仓库的 `notebooks/`（commit `c7dbfe6`）。
>
> 原项目旨在提供虚拟人体（virtual human）常见工具——例如从骨架（skeleton）到参数化人体模型（parametric body models）——的代码片段与示例，可视为一份入门教程。
>
> 本文件夹只包含整理后的 Markdown 笔记，不包含可执行代码库、模型检查点或数据；如需运行示例，请使用原仓库，并按其 [README](https://github.com/IsshikiHugh/LearningHumans/blob/main/README.md) 在仓库根目录配置环境和准备数据。

## 阅读顺序

| 顺序 | 笔记 | 原 notebook | 原 README 标记 |
| --- | --- | --- | --- |
| 1 | [Rotation Representation](rotation_representation.md) | [rotation_representation.ipynb](https://github.com/IsshikiHugh/LearningHumans/blob/main/notebooks/rotation_representation.ipynb) | — |
| 2 | [Abstract Skeletons](abstract_skeletons.md) | [abstract_skeletons.ipynb](https://github.com/IsshikiHugh/LearningHumans/blob/main/notebooks/abstract_skeletons.ipynb) | WIP |
| 3 | [SMPL Basic](SMPL_basic.md) | [SMPL_basic.ipynb](https://github.com/IsshikiHugh/LearningHumans/blob/main/notebooks/SMPL_basic.ipynb) | — |
| 4 | [SMPLH Basic](SMPLH_basic.md) | [SMPLH_basic.ipynb](https://github.com/IsshikiHugh/LearningHumans/blob/main/notebooks/SMPLH_basic.ipynb) | — |
| 5 | [SMPLX Basic](SMPLX_basic.md) | [SMPLX_basic.ipynb](https://github.com/IsshikiHugh/LearningHumans/blob/main/notebooks/SMPLX_basic.ipynb) | — |
| 6 | [SMPL Details](SMPL_details.md) | [SMPL_details.ipynb](https://github.com/IsshikiHugh/LearningHumans/blob/main/notebooks/SMPL_details.ipynb) | WIP |
| 7 | [SKEL Basic](SKEL_basic.md) | [SKEL_basic.ipynb](https://github.com/IsshikiHugh/LearningHumans/blob/main/notebooks/SKEL_basic.ipynb) | — |

原 README 的主阅读顺序到 `SKEL Basic` 为止，下一项为 `T.B.C.`，且 `SKEL Basic` 原本未加链接。

### 常用任务

- [Parallel](parallel.md)：原 notebook [parallel.ipynb](https://github.com/IsshikiHugh/LearningHumans/blob/main/notebooks/parallel.ipynb)，演示如何使用 joblib 并行执行任务。

### 补充

- [prepare_SKEL.md](prepare_SKEL.md)：SKEL 模型的准备步骤（原仓库 `third_party/prepare_SKEL.md`）。
- 原仓库的 `lib/` 目录是 notebook 的辅助代码；[ez4d](https://github.com/IsshikiHugh/ez4d) 是通用的 4D/人体运动研究工具库。
- 所有示例代码都需要在配置好的 Python 环境中运行；模型检查点、数据集等数据不随笔记提供，需按对应笔记的 Preparation 部分下载。

## 环境准备

以下命令在原仓库根目录执行：

```shell
conda create -n lh python=3.8
conda activate lh

pip install -r requirements.txt  # install the required packages
pip install -e .                 # install the local package
```

## 模型与数据位置

各笔记中的路径默认相对于原仓库根目录，模型放在 `data_inputs/body_models/` 下：

- **SMPL**：`data_inputs/body_models/smpl/`，包含 `SMPL_FEMALE.pkl`、`SMPL_MALE.pkl`、`SMPL_NEUTRAL.pkl`。
- **SMPLH**：`data_inputs/body_models/smplh/`，包含 `SMPLH_FEMALE.pkl`、`SMPLH_MALE.pkl`（10 维 betas），以及 `neutral/model.npz`、`female/model.npz`、`male/model.npz`（16 维 betas）。
- **SMPLX**：`data_inputs/body_models/smplx/`，包含 `SMPLX_FEMALE.npz`、`SMPLX_MALE.npz`、`SMPLX_NEUTRAL.npz`。
- **SKEL**：见 [prepare_SKEL.md](prepare_SKEL.md)，模型目录为 `data_inputs/body_models/skel_models_v1.1`。
- **示例参数**：`data_inputs/examples/`，如 `SMPL_ballerina.npz`、`SMPLX_ballerina.npz`。

## Markdown 整理说明

转换自 Jupyter Notebook，以下内容与原始笔记存在差异：

1. **交互式三维可视化**：原 notebook 使用 Wis3D 在浏览器中查看三维结果（部分 notebook 通过 Jupyter 魔术命令 `!wis3d --vis_dir ... --host 0.0.0.0 --port 19090` 启动本地服务）。这类交互视图、Shell/魔术命令及其运行时状态无法由 Markdown 呈现；相关笔记保留了代码与说明，如需查看效果需在原始 Python/Jupyter 环境运行。
2. **输出**：notebook 的 stdout 已转为静态文本代码块，不能随代码重新执行而变化。
3. **HTML 标签误解析**：SKEL 文档中的占位符 `<joint_id> <joint_name>(<DoF>)` 若直接写入 Markdown 会被当作 HTML 标签吞掉，已改为行内代码格式。
4. **数学公式**：原 notebook 使用的自定义宏 `\R` 已改为 `\mathbb{R}`，公式中的 `π` 改为 `\pi`，便于 Obsidian 的 MathJax 渲染。
5. **链接与图片**：指向 `.ipynb` 和仓库内 `.md` 的相对链接已改为本文件夹内的笔记链接；外部 COCO 示例图已下载为 `assets/COCO-17.png`，本地图片统一放在 `assets/`。
6. **上游已知不一致**：原仓库 `SMPL_basic.ipynb` 与 `SMPL_details.ipynb` 中示例路径写为 `examples/SMPL_ballerina.npy`，但仓库实际提供的是 `SMPL_ballerina.npz`；本整理保持原文未改。
7. **中文翻译**：笔记中的说明性文字与标题已译为中文；代码、代码注释、运行输出、变量名、模型名、命令及链接地址等保留原样，便于与原仓库对照或在 Python/Jupyter 中运行。

## 原项目待办清单

- [ ] 抽象骨架（目前还比较粗糙）
- [ ] 参数化人体模型
    - [x] SMPL 基础
    - [x] SMPL-H 基础（与 SMPL 对比）
    - [x] SMPL-X 基础（与 SMPL 对比）
    - [ ] SMPL 细节
    - [x] SKEL 基础
- [ ] 杂项
    - [x] 并行任务

## 致谢

本项目受益于以下资源：

- 灵感来源
    - [learning_research](https://github.com/pengsida/learning_research)
    - [LearningMotion](https://github.com/phj128/LearningMotion)
- 内容细节
    - 请查看各 notebook 中的参考文献。
