# 一. 原文 (CLIP)

[[CLIP.pdf]]
( _Learning Transferable Visual Models From Natural Language Supervision_ )

# 二. 概要

# 三. 背景与动机

## 3.1 固定类别监督的天花板

| 维度 | 监督式 ImageNet 分类 | 图文对比学习（CLIP） |
| --- | --- | --- |
| 监督信号 | 人工标注的 1-of-N 类别 | 网页 alt-text 原文 |
| 词表 | 固定 1000 类 | 任意自然语言描述 |
| 输出头 | 静态 softmax，训练后冻结 | 文本编码器现场生成权重 |
| 迁移方式 | 微调 / 线性探测 | 零样本为主，辅以线性探测 |
| 数据规模 | 128 万张 | 4 亿对 |
| 典型失效 | 只懂训练过的类别 | 计数、抽象、专业细粒度任务弱 |

# 四. 方法

## 4.1 双塔结构与训练配置

## 4.2 相似度矩阵与对称 InfoNCE

## 4.3 可学习温度 $\tau$

## 4.4 数据：WIT（WebImageText）

## 4.5 Prompt 工程与 Prompt Ensemble