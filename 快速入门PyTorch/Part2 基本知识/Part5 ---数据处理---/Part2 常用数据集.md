pytorch 对常用数据集都进行了封装

可以直接调用获得

  
**常见传入参数 （通用）**

1）**root**：数据集存放路径（必须， 常用相对地址）

2）**train**：True 训练集，False 测试集

3）**download**：True 自动下载，默认 False

4）**transform**：输入数据的预处理函数，默认 None

5）**target_transform**：标签的预处理函数，默认 None


# 可按领域进行划分：

## 计算机视觉（CV）torchvision.datasets

1）MNIST：手写数字（0-9）分类

2）Fashion-MNIST：10类时尚单品分类 （MNIST 的升级挑战）

3）CIFAR-10：10类32x32彩色小图分类

4）CIFAR-100：100类32x32彩色小图分类 （比 CIFAR-10 更细粒度）

5）ImageNet：1000类图像分类（超过100万张） （大型模型性能的黄金标准）

6）COCO：目标检测/实例分割/图像描述 - 多任务标注（320K+图像）

7）PASCAL VOC：目标检测/分割 - 20类目标，早期检测领域经典

8）EMNIST：手写字母扩展集 - 包含数字和大写字母，共47类

------------------

eg）下载 MNIST 数据集

```python
import torchvision.datasets as datasets
import torchvision.transforms as transforms

# MNIST
mnist_train = datasets.MNIST(
    root='./data',
    train=True,
    download=True,
    transform=transforms.ToTensor()
)
mnist_test = datasets.MNIST(
    root='./data',
    train=False,
    download=True,
    transform=transforms.ToTensor()
)

print(f"MNIST 训练集大小: {len(mnist_train)}")
print(f"MNIST 测试集大小: {len(mnist_test)}")
```

![](https://pic2.zhimg.com/v2-7b5dbc9342e3c459e3e29cdcfce55297_1440w.jpg)

![](https://pica.zhimg.com/v2-eab852223c71fa27d136a67ab7c7c3c6_1440w.jpg)

可以看到已经下载到本地了

--------------

eg）下载 CIFAR-10

```python
import torchvision.datasets as datasets
import torchvision.transforms as transforms


# CIFAR-10
cifar10_train = datasets.CIFAR10(
    root='./data',
    train=True,
    download=True,
    transform=transforms.Compose([
        transforms.RandomCrop(32, padding=4),
        transforms.RandomHorizontalFlip(),
        transforms.ToTensor(),
        transforms.Normalize((0.4914, 0.4822, 0.4465), (0.2023, 0.1994, 0.2010))
    ])
)
print(f"CIFAR-10 训练集大小: {len(cifar10_train)}")
```

![](https://picx.zhimg.com/v2-a7d2d724858d18d7d24720b0b60cfd3d_1440w.jpg)

![](https://pic1.zhimg.com/v2-c8988b5e2ba22ac453da46a677dea14a_1440w.jpg)

已经下载到本地了

（这个数据集的地址在外网，可能下载速度会很慢

真实应用场景下推荐去手动下载，再放回指定文件夹中 ）

## 自然语言处理（NLP） torchtext.datasets

1）AG_NEWS：新闻分类（世界/体育/商业/科技）

2）IMDb：电影评论情感分析（二分类）

3）SST (Stanford Sentiment Treebank)：句子级细粒度情感标注 - 研究情感理解能力

4）WikiText-2：语言模型（Wikipedia语料） - 训练和评估语言模型

5）WikiText-103：更大规模的 Wikipedia 语料 - 长距离依赖建模

6）Penn Treebank (PTB)：词性标注/句法解析 - 经典的英语语料库

7）Multi30K：多模态机器翻译（英文 <-> 德文） - 包含图像描述翻译


> [!NOTE] notes：
> 如果提示 ModuleNotFoundError: No module named 'torchtext'
> 则在终端输入：conda install torchtext -c pytorch
> 下载相应的包
> （ -c pytorch 会自动匹配 pytorch 的版本 ）

------------

eg）下载“ AG_NEWS 新闻分类”数据集

```python
from torchtext.datasets import AG_NEWS

train_dataset, test_dataset = AG_NEWS(
    root='./data',
    ngrams=3
)

for label, text in train_dataset:
    print(f"标签: {label}, 文本预览: {text[:50]}...")
    break
```

![](https://pic3.zhimg.com/v2-8d1091d2bbdefaca3c53313b853f9572_1440w.jpg)