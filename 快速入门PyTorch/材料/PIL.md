`from PIL import Image` 是 Python 中用于导入图像处理核心模块的经典代码。不过，在实际使用中，有几个关键点需要特别注意：

## 1. 安装正确的库：Pillow

原始的 PIL (Python Imaging Library) 已经停止更新。现在大家所说的“PIL”，实际上是指它的现代分支和维护版本——**Pillow**。  
如果你还没有安装，可以通过以下命令进行安装：

```python
pip install Pillow
```

## 2. 正确的导入方式

虽然安装的包名是 `Pillow`，但在 Python 代码中导入时，依然需要使用 `PIL` 这个命名空间。

- **推荐用法**：`from PIL import Image` （直接导入核心的 Image 模块）
- **常见误区**：直接写 `import PIL` 可能会导致无法正常使用大部分功能，通常需要导入具体的子模块。

## 3. 基础使用示例

导入 `Image` 模块后，你可以轻松实现图像的打开、处理和保存：

```python
from PIL import Image

# 1. 打开一张图片
image = Image.open('example.jpg')

# 2. 查看图像的基本信息
print("图像尺寸:", image.size)   # 例如: (1920, 1080)
print("色彩模式:", image.mode)   # 例如: RGB

# 3. 调整图像大小 (缩放)
resized_image = image.resize((800, 600))

# 4. 保存处理后的图像
resized_image.save('output.png')
```

除了上述基础操作，`PIL` 还支持图像裁剪 (`crop`)、旋转 (`rotate`)、应用滤镜 (`filter`)、添加文字水印 (`ImageDraw`) 等丰富的图像处理功能。