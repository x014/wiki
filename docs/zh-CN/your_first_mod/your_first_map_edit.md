---
layout: default
title: 你的第一个地图编辑
nav_order: 2
---

# 你的第一个：地图编辑

本教程将教您如何使用"Noggit Red"程序修改魔兽世界中现有的地图。我们选择从现有地图开始，因为它需要稍微少一些设置步骤，但您在这里学到的内容在您学习如何创建全新地图时也同样适用。

如果您是老 Noggit 用户，本指南可能也有助于了解 Noggit Red 中的所有新功能。

本教程将涵盖：

- 项目创建
- 雕刻（改变地形的形状）
- 贴图
- 着色
- 放置物体

我们不会在本教程中涵盖艺术技巧，但在 YouTube 和 MCNet 等地方有很多此类教程。虽然许多教程是针对旧版本的 Noggit，但无论版本如何，它们大多都能以相同的方式工作。

## 前提条件

- [你的第一个客户端编辑](./your_first_client_edit)
- [服务器核心](../server_setup/core_short)

## 下载 Noggit Red

Noggit Red 仍是一个正在大力开发的程序，其版本目前发布在[此 Discord 服务器](https://discord.gg/Tk2TpN8CaF)的 `#announcements` 频道中。

如果您讨厌 Discord 或不想连接只是为了下载程序，撰写本指南时的最新直接下载链接在[这里](https://github.com/Intemporel/NoggitRedBinaries/archive/refs/heads/main.zip)，带打补丁可执行文件的在[这里](https://mega.nz/file/3cEjTTZC#40cKBFdlHfpUiq6tIX0r0iRU0yLW3Nkiv_u7A1Cbcmw)（只需替换上一次下载中的那个），但请记住本指南可能不会与所有最新的 noggit red 版本保持同步，因此强烈建议即使只是用虚拟账户也加入 Discord。

## 启动 Noggit Red

我们从 `noggit.exe` 启动程序。这应该显示如下屏幕：

<img class="mi ili" src="https://i.imgur.com/gsvmEJN.png">

我们将创建一个新项目并给它一个描述性名称。

`Project Path` 字段应指向自定义 MPQ 文件夹（参见[你的第一个客户端编辑](./your_first_client_edit)），或者如果使用 TSWoW，则指向模块 `assets` 目录。它不能指向实际的 MPQ 存档。

`Client Path` 字段应指向您的客户端目录（包含 `wow.exe` 的那个）

MPQ 文件夹示例：

<img class="mi ili" src="https://i.imgur.com/QC075sF.png">

TSWoW 模块示例：

<img class="mi ili" src="https://i.imgur.com/OJn63hU.png">

这将向我们的列表添加一个新项目，我们可以**双击**它来打开它。

<img class="mi ili" src="https://i.imgur.com/RtW6uU7.png">

现在，几秒钟后它应该打开地图选择屏幕。如果我们点击左侧显示的任何地图，它将在主视图中显示一个网格地图，我们可以在那里点击任何位置从那里打开完整的编辑器视图。让我们看看莫高雷！

<img class="mi ili" src="https://i.imgur.com/xmYYCc4.png">

当我们第一次点击地图时，编辑器会显示一个对话框让我们选择"UID 方案"。您不需要担心这个，只需为"Get max UID"选择第一个选项，因为我们还没有编辑过这个地图。

<img class="mi ili" src="https://i.imgur.com/iRajfbu.png">

加载地图需要一段时间，第一次甚至可能需要几分钟。完成后，您应该会看到 Noggit 主编辑器视图。

<img class="mi ili" src="https://i.imgur.com/HyPYsau.png">

## Noggit Red 界面

这里有很多按钮需要介绍，所以我们将在进入细节之前先进行基本概述。

### 顶部：可见性栏

此栏允许我们切换一些视图设置，如选择显示模型或网格。您可以尝试点击其中任何一个来查看它们的作用。最后一个标记为绿色的按钮是特殊的，我们稍后会介绍它的作用。

<img class = "mi ili" src="https://i.imgur.com/pQWkg1m.png">

### 左侧：工具栏

这是我们选择要使用的工具的栏，如**雕刻**、**贴图**、**着色**或**模型放置**。

<img class = "mi ili" src="https://i.imgur.com/rDHwAvx.png">

### 右侧：当前工具设置

右侧的窗口允许我们更改当前选择的工具的设置。如果您在工具栏中选择不同的工具，您会看到此窗口会改变。

<img class = "mi ili" src ="https://i.imgur.com/iUrIjXI.png">

## 基本 3D 导航

要旋转相机，在 3D 视图中按住**右鼠标按钮**并移动它。

要移动相机，通过点击确保 3D 视图处于焦点状态，然后使用 WASD 键飞行。

您可以同时使用 WASD 键移动相机和右鼠标按钮旋转相机进行完整的 3D 移动。无论您当前使用什么工具，这些控件都是相同的。

## 雕刻

对于雕刻，我们使用工具栏中的前两个工具，**升高/降低**工具和**平滑**工具。

### 升高/降低工具

升高/降低工具是最上面那个有两座山的工具。

<img class = "mi ili" src="https://i.imgur.com/pUlqiwm.png">

如果您将鼠标移到 3D 视图上，您应该看到 noggit 在它周围形成一个跟随地形的圆圈。这是我们用来实际塑造地形的画笔。

要升高地形，将鼠标移到 3D 视图上，**按住 shift** 然后按住左鼠标按钮。您应该看到地形在您按住鼠标的地方升高。

<img class = "mi ili" src="https://i.imgur.com/h94BKBd.png">

要撤销我们刚才做的操作，我们可以按 `ctrl + z`

<img class = "mi ili" src="https://i.imgur.com/g6R4uoV.png">


要降低地形，我们做同样的操作，但改为**按住控制键**。

<img class = "mi ili" src="https://i.imgur.com/CiW7hi0.png">

右侧的菜单允许我们为画笔选择不同的设置。

* **Type**：选择用于雕刻的数学公式。这些名称本身没有太大意义，但您可以尝试不同的公式来查看它们给出的效果。

* **Radius**：决定画笔有多大

* **Inner Radius**：对于某些画笔类型如 **Gaussian**，决定画笔衰减之类的事情，以完整半径的比例（0-1）表示。并非所有画笔类型都使用此设置。

* **Speed**：决定画笔降低或升高地形的速度。

### 平滑工具

平滑工具是升高/降低工具正下方那个有虚线的工具。此工具允许我们对地形应用不同类型的"平滑"。

此工具与雕刻工具非常相似，它允许我们选择 **Type** 和画笔设置。

使用平滑工具绘制与升高/降低工具相同，我们使用 **shift + 左键点击**来"增加"，使用 **ctrl + 左键点击**来"减少"。您可以自己尝试这些画笔来更精确地了解它们如何工作。

<img class = "mi ili" src="https://i.imgur.com/7hqU0ZG.png">

## 贴图

贴图工具是平滑工具正下方那个有画笔图标的工具。贴图绘制比雕刻更复杂，所以我们需要稍微了解一下魔兽世界中地形贴图是如何工作的。

<img class = "mi ili" src="https://i.imgur.com/LIWiIuX.png">

### 贴图层

魔兽世界中的游戏世界由称为"块"的小方形片段组成。我们可以通过点击顶部视图菜单中的"grid"按钮来可视化这些块。这将显示地图上的一些红线和一些绿线。由较小的红线组成的每个方块是一个**块**

<img class = "mi ili" src="https://i.imgur.com/pAdWhE4.png">

每个块最多包含 4 层独立的贴图，游戏在地形上显示这些贴图。贴图本身是小的图像文件，只是在地形上重复，只要它们被绘制到的地方，这个过程称为_平铺_。

要查看块中存在哪些贴图，我们可以使用贴图绘制工具将鼠标悬停在其上并按 **ctrl + 左键点击**。这将弹出一个菜单

<img class = "mi ili" src="https://i.imgur.com/24uc3Rr.png">

这些是此块中当前存在的贴图文件以及它们被绘制的顺序。

### 贴图调色板

要在地形上绘制新贴图，我们可以通过点击它从刚才讨论的块贴图菜单中选择它，或者我们可以从游戏中所有可用贴图的列表中选择。这是通过点击右侧菜单中的此图标完成的

<img class = "mi ili" src="https://i.imgur.com/j0ext4d.png">

在这里，我们可以选择任何我们想要的贴图，或在右上角的小文本框中搜索贴图。当我们选择一个贴图时，您会注意到它出现在我们刚才点击的小方块中。

<img class = "mi ili" src="https://i.imgur.com/0ofl7oe.png">

### 绘制贴图

现在我们已经选择了一个贴图，我们可以将它绘制到世界中。这是通过将鼠标移到 3D 视图中并**shift-点击**地面来完成的。

如果您打开了块视图，您可能会注意到无法将贴图绘制到某些块上。这是因为这些块上已经有 4 个贴图，由于游戏文件格式的限制，无法添加另一个。

与之前的工具一样，工具菜单中有一些选项。这些大多是不言自明的，您可以通过稍微玩弄它们来弄清楚它们的作用。

### 替换贴图

如果一个块有太多贴图而我们想添加另一个，我们需要**替换**现有贴图。这是使用贴图绘制菜单中的 **Swap** 工具完成的。

<img class = "mi ili" src="https://i.imgur.com/66dNbWM.png">

这个工具有点不直观，所以请仔细跟随。

假设我们有这样一个块，我们想替换第二个贴图。

<img class = "mi ili" src="https://i.imgur.com/lcdmzy7.png">

首先，我们点击_被替换的_贴图，使其出现在最上面的窗口中

<img class = "mi ili" src="https://i.imgur.com/iLjBmP0.png">

现在，我们按下"Select"按钮告诉 Noggit 这是我们要**从**其替换的贴图。

<img class = "mi ili" src="https://i.imgur.com/LA8HBiq.png">

现在，我们可以点击第一个按钮并选择一个我们要替换**为**的新贴图：

<img class = "mi ili" src="https://i.imgur.com/2kn9fF0.png">

现在我们有一个要替换的贴图和一个要替换为的贴图，我们可以简单地通过**shift-点击**任何包含_从_贴图的块来交换它，我们将替换该贴图。

<img class = "mi ili" src="https://i.imgur.com/48jJGwF.png">

我们也可以在相邻的块中做同样的事情：

<img class = "mi ili" src="https://i.imgur.com/DicLTYq.png">

## 物体放置

要将物体放置到世界中，我们使用 _Object Editor_ 工具。这是工具选择器中看起来像等距 3D 立方体的按钮：

<img class = "mi ili" src="https://i.imgur.com/brle2L5.png">

### 选择、移动、旋转、缩放物体

在开始之前，我们要确保 **Drag Selection Depth** 设置设置为高于 100 的值，因为那是一个非常低的设置。将其设置为类似 2000 的值：

<img class = "mi ili" src="https://i.imgur.com/bxYNnv2.png">

我们可以在 Object 编辑器中简单地通过在 3D 视图中点击来选择物体，或者通过将鼠标拖过所有物体来选择多个物体。

一旦我们选择了一个或多个物体，我们应该看到上面有一个 3D 控制器，允许我们通过拖动来移动物体：

<img class = "mi ili" src="https://i.imgur.com/NSS8GH7.png">

在 Object Editor 中，可见性面板正下方有一个新菜单，允许我们选择不同的 3D 控制器。

<img class = "mi ili" src="https://i.imgur.com/Ka2V5FJ.png">

- **图标 #1**：切换 3D 控制器本身。
- **图标 #2**：切换控制器是否应该与世界坐标系或模型自己的旋转坐标系对齐。
- **图标 #3**：激活控制器以移动模型
- **图标 #4**：激活控制器以旋转模型
- **图标 #5**：激活控制器以缩放模型

### 不可缩放的物体

如果您尝试缩放几个不同的模型，您可能会注意到其中一些可以缩放而其他则不能。

这是因为世界上有两种类型的 3D 模型：M2 和 WMO。

M2 通常是较小的物体，如栅栏、树木或灌木，而 WMO 通常是较大的物体，如房屋或洞穴。

M2 可以缩放，但 WMO 不能。如果您尝试缩放一个物体但无法缩放，那是因为它是 WMO 而不是 M2。

### 添加物体

要向世界添加新物体，我们可以使用 Noggit Reds 资源浏览器，您可以从物体放置菜单中打开它：

<img class = "mi ili" src="https://i.imgur.com/bbKc0fN.png">

此窗口允许我们轻松浏览游戏中可用的模型文件。大多数与放置到世界中相关的资源都在 `world` 目录中找到：

<img class = "mi ili" src="https://i.imgur.com/8oXxM5y.png">

当我们在菜单中选择了物体后，我们可以通过将光标移到 3D 视图并按 `ctrl + v` 将其放置到世界中。

<img class = "mi ili" src="https://i.imgur.com/llkKeHM.png">

## 保存我们的更改

当我们对世界进行了想要的更改后，我们可以通过按 `CTRL + S` 或在 `Editor` 窗口菜单中选择 `Save Changed Tiles` 来保存它们。

<img class = "mi ili" src="https://i.imgur.com/4TuVXRr.png">

## 关于提取器的简短说明

如果我们更改高度图或将模型放置到世界中，我们需要重新运行服务器的 map/vmap/mmap 提取器，以便更改反映到服务器端。

我们不会在这里详细介绍如何让自定义地图与提取器一起工作，因为具体步骤因不同的核心而异，但通常涉及将地图文件放入名为 `patch-4.MPQ` 或 `patch-5.MPQ` 的 MPQ 存档（不是文件夹）中，然后正常重新运行提取器。

## 总结

如果我们现在在客户端中打开地图，我们应该能够在游戏中看到我们所有光荣的编辑：

<table class="gt" style="table-layout: fixed; width: 100%;">
    <tr>
        <td><p><img class="mi" src="https://i.imgur.com/HWrIUzR.png"></p></td>
        <td><p><img class="mi" src="https://i.imgur.com/meCc0Yp.png"></p></td>
    </tr>
    <tr>
        <td><p><img class="mi" src="https://i.imgur.com/3eIWHvF.png"></p></td>
        <td><p><img class="mi" src="https://i.imgur.com/4TBUGuG.png"></p></td>
    </tr>
</table>

在本教程中，我们学习了：

- 设置 Noggit Red
- 雕刻
- 贴图
- 物体放置
