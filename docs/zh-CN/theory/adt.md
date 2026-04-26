---
layout: default
title: ADT/WDT/WDL 文件
nav_order: 11
---

# ADT/WDT/WDL 文件

这是用于定义游戏世界中游戏世界的三种主要文件格式。

## 文件结构和地图定义

地图在名为 [Map.dbc](../dbc/map) 的 [DBC 文件](./dbc)中定义，其中包含用于该地图的"目录名称"。

地图文件本身存储在 MPQ 存档中的 `world/maps/<directory_name>` 目录下，其中通常存储一个 `.wdt` 文件、（有时）一个 `.wdl` 和一个或多个 `.adt` 文件。

## ADT

ADT 是用于定义地图上 533.333 码大小方块的主要文件格式，因此每个地图存在多个 ADT。ADT 文件本身由 16x16 的子块组成，每个子块可以包含特定内容，如贴图信息。ADT 包含以下数据：

- **高度图**：定义地形形状的顶点列表，通过定义它应该有多高来实现。其他变换，如悬垂，无法用 ADT 高度图表达，必须使用 [M2](./m2) 或 [WMO](./wmo) 模型来完成。
- **贴图**：每个子块最多 4 个贴图的列表，绘制在高度图之上
- **Alpha 贴图**：最多 3 层高分辨率蒙版，用于定义当前块贴图在前几层之上的可见程度。不包括块中的第一个贴图，因为它总是完全可见的，只要它没有被其他贴图覆盖。
- **顶点颜色**：允许我们为景观的各个部分着色以模拟光照的层。
- **水域**：定义块中水域的特殊网格以及关于它是什么类型水域的数据。
    - 由多个水域"层"组成，每层可以有不同的设置。
- **3D 模型**：放置在世界中的 M2 和 WMO 模型，如树木、房屋和栅栏。

由于单个 ADT 只定义游戏世界的一部分，每个地图可以存在**多个** adt 文件。这些文件可以在 MPQ 存档路径 `world\maps\<directory_name>\<directory_name>_<x>_<y>.adt` 中找到，其中 x 和 y 定义文件的瓦片坐标（在 0 到 63 之间变化）。


[技术规范](https://wowdev.wiki/ADT/v18)

## WDL

WDL 文件包含地图中高度图的低分辨率版本，用于绘制远处山脉（如海加尔山）之类的东西。

每个地图有一个 WDL 文件，可以在 MPQ 存档路径 `world\maps\<directory_name>\<directory_name>.wdl` 中找到。

WDL 文件可以由 _Noggit Red_ 等工具生成。


[技术规范](https://wowdev.wiki/WDL/v18)

## WDT

WDT 是一个特殊文件，用于确切指定地图中存在哪些 ADT 文件。

每个地图有一个 WDT 文件，可以在 MPQ 存档路径 `world\maps\<directory_name>\<directory_name>.wdt` 中找到。

WDT 文件可以由 _adtcreator_ 等工具生成。


[技术规范](https://wowdev.wiki/WDT)

## 仅 WMO 地图

某些地图仅由单个 WMO 组成，如怒焰裂谷，不包含任何 adt 文件。

## 编辑器

参见[工具](../tools)部分。
