---
layout: default
title: 你的第一个客户端编辑
nav_order: 1
---

# 你的第一个：客户端编辑

本教程将指导您创建一个非常简单的登录界面背景音乐替换。这对大多数人来说可能不是一个很有趣的模组，但目的是通过一个最简单的示例来说明以下重要概念：

- 客户端资源文件如何工作
- 什么是 MPQ 文件，如何读取它们以及它们如何工作
- 如何创建游戏将读取文件的自己的存档文件夹

如果您已经很好地掌握了 MPQ 文件和文件夹的工作原理，可以跳过本教程。

## 客户端数据文件

WoTLK 客户端中的所有数据文件都存储在 `Data` 目录中。

<img class="mi ili80" src="https://i.imgur.com/fTCy0sw.png">

此目录包含称为"MPQ"文件的文件。MPQ 是一种类似于 zip 文件的存档类型，包含游戏使用的所有资源，从 3D 模型、贴图、音频文件、地图文件、数据表、用户界面等。

在 `Data` 目录内还有另一个目录，其名称取决于游戏的语言环境，例如美国客户端为 `enUS`，英国客户端为 `enGB`，俄罗斯客户端为 `ruRU` 等。此目录包含一些额外的 `.MPQ` 文件，通常更专注于需要翻译的内容，如数据表和客户端界面。

<img class="mi ili80" src="https://i.imgur.com/tJWReOd.png">

## MPQ 存档

如上所述，MPQ 是一种"存档"文件类型，在目录层次结构中包含许多其他文件，就像 zip 文件一样。

### 读取 MPQ 存档

读取和写入 MPQ 存档需要一个名为 [MPQ Editor](http://www.zezula.net/download/mpqeditor_en.zip) 的特殊程序。这是一个类似于 7-zip 或 WinRAR 等 zip 存档器的程序，但也支持 MPQ 格式提供的一些更高级的功能。

让我们尝试打开一个 MPQ 存档来查看其内容。从上面的链接下载 MPQEditor 并启动程序 `MPQEditor.exe`。

您应该会看到如下窗口：

<img class="mi ili80" src="https://i.imgur.com/8AbUV2I.png">

要打开 MPQ 存档，我们导航到左上角的 `MPQs` 按钮并点击 `Open MPQs`。

<img class="mi ili80" src="https://i.imgur.com/wewSiwz.png">

将打开一个文件对话框，允许我们选择要打开的存档。让我们导航到我们的 WoW 客户端目录并打开 `common.MPQ`。

文件打开后，我们应该会看到一个目录列表。这些是此存档中包含的内部文件。

<img class="mi ili80" src="https://i.imgur.com/LJkSoyj.png">

### 文件覆盖

MPQ 存档不仅仅是普通的 zip 存档，还包括一些对模组开发者非常有用的强大功能。

其中最重要的是游戏客户端能够同时加载多个 MPQ 存档，并用另一个存档中的文件"覆盖"一个存档中的文件。

例如，假设我们有两个 mpq 存档 `patch-2.MPQ` 和 `patch-3.MPQ`，它们都包含一个名为 `my-song.mp3` 的文件。

<img class="mi ili80" src="https://i.imgur.com/Q5z0XCC.png">

当客户端启动时，它将打开这两个存档，但当它查找名为 `my-song.mp3` 的文件时，它会注意到此文件同时存在于 `patch-2.MPQ` 和 `patch-3.MPQ` 中。然后，它会决定因为 `patch-3.MPQ` 的名称中有更高的字母，它将**只**从此存档读取文件，并忽略 `patch-2.MPQ` 中的文件。

<img class="mi ili80" src="https://i.imgur.com/kvAhDr4.png">

如果我们从 `patch-3.MPQ` 中删除文件并重新启动游戏，它将回退到 `patch-2.MPQ` 中的文件。

<img class="mi ili80" src ="https://i.imgur.com/DZ52WhX.png">

MPQ 存档的此功能允许模组开发者修改客户端中的任何文件，而无需触及现有的 MPQ 文件，因为我们可以通过将相同的文件名添加到新存档来覆盖现有文件。

### 读取多个 MPQ 存档

MPQEditor 能够像客户端一样读取多个 MPQ 存档，并在这样做时自动覆盖文件。

让我们尝试同时打开 `Data` 目录中的所有 MPQ 存档。首先，我们在左上角的 `MPQ` 按钮下关闭当前的 MPQ 存档，然后选择 `Close MPQ`

<img class="mi ili80" src="https://i.imgur.com/UZ2WRSB.png">

然后，我们再次选择 `Open MPQ`，就像我们打开第一个文件时一样，但这次我们在点击"Open"之前在文件对话框中选择所有 MPQ 文件

<img class="mi ili80" src="https://i.imgur.com/nnKVPne.png">

因为我们选择打开多个 MPQ 存档，程序会向我们显示一个额外的对话框，询问我们要如何打开这些文件。我们在这里唯一需要做的是确保在点击确定之前选择了 `Merged mode`。这确保 MPQEditor 尝试以客户端的方式读取文件。

<img class="mi ili80" src="https://i.imgur.com/7KNirt1.png">

完成打开所有 MPQ 存档后，我们将看到与第一步类似的目录列表。不同之处在于这代表所有打开的 MPQ 存档的总和，较高补丁中的单个文件会自动覆盖较低补丁中的文件。

### 提取文件

我们在本指南中的最终目标是替换游戏的登录界面音乐，所以让我们导航到包含此音乐的文件夹并查看一下。这些文件位于目录 `Sound/Music/GlueScreenMusic` 中。如果我们正确打开了所有存档，此目录应该包含四个 mp3 文件。

<img class="mi ili80" src="https://i.imgur.com/kzLcp7U.png">

要从 MPQ 存档中提取文件，我们需要首先设置一个"工作目录"，MPQEditor 将把我们的所有文件放在那里。我们通过点击"Options"按钮然后填写要使用的路径来执行此操作。

<img class="mi ili80" src="https://i.imgur.com/V3DOobz.png">

现在，我们可以通过在编辑器中右键单击文件并选择 `Extract...` 来轻松提取我们的文件

<img class="mi ili80" src="https://i.imgur.com/Sz1tJiF.png">

如果我们转到在 `Work Directory` 字段中输入的路径，我们会看到 MPQEditor 提取的文件不是放在此目录的根目录中，而是放在 MPQ 存档内部使用的相同目录层次结构中，所以我们会在 `D:\our_working_dir_path\Sound\Music\GlueScreenMusic` 中找到我们的文件。

<img class="mi ili80" src="https://i.imgur.com/q9gEnmk.png">

这些歌曲的名称不言自明。如果我们听文件 `WotLK_main_title.mp3`，我们会听到 wotlk 登录界面音乐，对于 `BC_main_theme.mp3`，我们会听到 tbc 音乐，对于 `wow_main_theme.mp3`，我们会听到经典版音乐。

## 创建我们自己的补丁

_TSWoW 用户注意：您的实际过程会略有不同，但我仍然建议您手动尝试一次，以了解补丁在底层是如何工作的。_

处理 MPQ 存档可能会很烦人，因为我们需要一个特殊的编辑器才能打开它们。因此，许多模组开发者发现了 wow 客户端的另一个功能，可以通过重写其一些内部代码来启用。

此编辑使游戏不仅可以从 MPQ 存档加载文件，还可以从与 MPQ 存档同名的普通**文件夹**加载，例如 `Data` 目录中名为 `patch-4.MPQ` 的文件夹。对于客户端，这些文件夹被视为实际的 MPQ 存档，并在文件覆盖时被考虑在内。

您可以从 [mediafire](https://www.mediafire.com/file/kewam47gtdshhln/Wow.exe/file) 或 [model-changing](https://model-changing.net/applications/core/interface/file/attachment.php?id=3307) 下载已打补丁的客户端 exe，或者如果您想自己将补丁应用到 exe，可以按照[本指南](https://model-changing.net/index.php?app=tutorials&module=tutorials&controller=view&id=24)中的手动步骤操作。

安装打补丁的 exe 后，我们可以在 `Data` 文件夹内创建我们自己的游戏补丁，名为 `patch-4.MPQ`。由于游戏中的所有内置补丁编号都低于 4，此文件夹将覆盖所有这些补丁。

<img class="mi ili80" src="https://i.imgur.com/hHvVDOx.png">

现在，我们拥有创建新登录界面音乐所需的所有部分。

如果我们记得上一节，我们导出了完整路径为 `Sound\Music\GlueScreenMusic\WotLK_main_theme.mp3` 的文件。要覆盖此文件，我们只需要在新创建的补丁存档内放置另一个具有相同本地路径的 mp3。任何 mp3 都可以用于此目的，但如果您手头没有任何 mp3，可以使用我们之前提取的 `wow_main_theme.mp3` 并重命名它。请注意，如果不先将 `.wav` 或 `.ogg` 文件转换为 `.mp3`，则无法重命名它们。

<img class="mi ili80" src="https://i.imgur.com/iWSVG1y.png">

如果我们正确完成了所有步骤，现在重新启动游戏时应该会听到我们自己的 mp3 播放。

## 总结

在本教程中，我们学习了：

- 客户端 `Data` 目录中的文件如何工作以及它们包含什么。
- 如何打开单个和合并的 `MPQ` 文件。
- 如何从 `MPQ` 文件中提取文件。
- 如何创建我们自己的补丁目录来添加和覆盖客户端文件。
