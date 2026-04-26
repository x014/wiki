---
layout: default
title: BLP 文件
nav_order: 12
---

# BLP

BLP 文件用于游戏中各种类型的图像文件，从界面文件到 3D 模型贴图和地图图块集。

BLP 格式不是一种格式，实际上是一整套文件格式，游戏中的不同贴图文件有不同的要求。

## 像素格式

3.3.5 BLP 文件中使用两种主要像素格式；

- 调色板化 (Palettized)：
    - 图像可以显示的颜色有限（最多 256 种）。
    - 通常用于角色皮肤和布料贴图之类的东西，这意味着这些贴图通常看起来比游戏中的其他东西更差。

- RGB：
    - 通常称为"DXT"，来自它们使用的[压缩算法](https://en.wikipedia.org/wiki/S3_Texture_Compression)。
    - 用于游戏中的大多数东西
    - 支持 RGB 格式的数百万种颜色。

## Alpha 深度

Alpha 指图像上像素的透明程度。调色板化和 DXT BLP 都支持三种 alpha"位深度"，即用多少位来表示单个像素的 alpha 值：

- **0 位**：不支持 Alpha
- **1 位**：像素要么完全可见，要么不可见
- **8 位**：像素可以部分可见，总共有 256 种可能的可见度级别。

## Mipmap

Mipmap 是游戏中主要用于[减少锯齿](https://en.wikipedia.org/wiki/Mipmap)的技术，游戏中某些类型的图像会使用它，有时甚至是必需的。

如果您添加到游戏中的贴图在其他像素之间出现奇怪的随机像素，或者看起来非常故障，很可能是因为它没有正确添加 mipmap。

## 尺寸

游戏中的许多贴图要求 blp 图像具有特定尺寸（通常为 256x256 像素）或至少是 2 的幂（1,2,4,8,16,32,64,128,256,512,1024,2048,4096,8192 等）。

## 编辑 BLP 文件

BLP 文件通常使用 [BLPLab](https://www.hiveworkshop.com/threads/blp-lab-v0-5-0.137599/) 转换为 png，或在 Photoshop (CS6) 中使用 [BLP 插件](https://www.wowinterface.com/downloads/info22445-BLPFormatPlug-inforPhotoshop.html)
