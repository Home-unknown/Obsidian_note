# 一. 介绍
- OpenCV = **Open Source Computer Vision Library**，开源计算机视觉库，最初Intel开发，底层C++写的，Python里导入名字叫 cv2 。

> [!NOTE] 与PyTorch-CNN区分：
>✅ OpenCV：图像读取、预处理、画图、摄像头、传统图像处理
>✅ PyTorch CNN：深度学习、训练神经网络做图像识别
>做深度学习项目经常两个搭配使用：OpenCV读图，CNN模型识别。

## 1.1Python安装（在你的pytorch虚拟环境）
```python
conda activate pytorch
pip install opencv-python
```

## 1.2导入写法：
```python
import cv2
```

# 二 . 常用基础功能
1. 读写图片：cv2.imread()、cv2.imwrite()
2. 读取摄像头/视频：VideoCapture
3. 图像预处理：缩放、裁剪、旋转、灰度化、模糊去噪
4. 边缘检测：Canny（非常经典）
5. 轮廓查找、画框、画线、文字标注（给检测图画框就是它）
6. 模板匹配、特征点匹配

# 三. 重要坑
- OpenCV默认读入图片通道顺序是 **BGR**，不是RGB！
- Matplotlib显示图片是RGB，直接显示会颜色颠倒，需要转换：cv2.cvtColor(img,cv2.COLOR_BGR2RGB)

```python
# 读取图片
img = cv2.imread("test.jpg")
# 灰度转换
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)
# 展示图片
cv2.imshow("pic",gray)
cv2.waitKey(0)
cv2.destroyAllWindows()
```
