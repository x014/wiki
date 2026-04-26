---
layout: default
title: 你的第一个 DBC 编辑
nav_order: 4
---

# 你的第一个：DBC 编辑

在本教程中，我们将使用 [WDBX 编辑器](https://github.com/WowDevTools/WDBXEditor)进行一个非常简单的 DBC 编辑，只是更改**火球术**法术的名称。

## 获取我们的 DBC 文件

要编辑 DBC 文件，我们需要从客户端 MPQ 存档中提取它，并将其放在目录 `DBFilesClient` 下的自定义补丁中。您有两个选择来提取 DBC 文件：

1. 使用 MPQ 编辑器打开客户端的**语言环境** MPQ，并从 `DBFilesClient` 子目录中提取文件

2. 从服务器的 **dbc** 目录复制已提取的 DBC。

这些文件应该是相同的，所以您选择哪种方法并不重要。在本教程中，我们要找的是文件 **Spell.dbc**。我们要在编辑之前将此文件移动到客户端补丁目录中，以便文件 `patch-4.MPQ/DBFilesClient/Spell.dbc` 存在（或我们为自定义补丁选择的任何其他补丁编号/字母）。

<img class="mi ili80" src="https://i.imgur.com/AG22glt.png">

## 设置 WDBX

从 [GitHub 仓库](https://github.com/WowDevTools/WDBXEditor/releases/latest)下载最新的 WDBX Editor，您想要的文件是 zip 文件 `WDBX.Editor.zip`。将此文件解压到您计算机上的某个位置并启动程序。您将看到以下屏幕：

<img class="mi ili80" src="https://i.imgur.com/FN7Q05Q.png">

让我们通过导航到 `File -> Open Files` 打开我们的 DBC 文件，然后选择我们的 `Spell.dbc`

<img class="mi ili80" src="https://i.imgur.com/1gR1FEz.png">

WDBX 现在会要求我们选择此 DBC 属于哪个版本的游戏，我们当然只需选择 `WoTLK`。

<img class="mi ili80" src="https://i.imgur.com/03YeRI9.png">

程序需要几秒钟来打开此文件，因为 Spell.dbc 是一个非常大的 DBC 文件。完成后，我们应该有这样一个屏幕：

<img class="mi ili80" src="https://i.imgur.com/fQgcOqn.png">

如果您尝试稍微滚动一下，您会看到这确实是一个巨大的文件。我们如何在其中导航？

我将在本教程中透露我们要找的法术 id 是 `133`，我们可以使用两种方法在文件中定位此行：

### 转到 ID

WDBX 允许我们只需输入 ID 就可以直接转到一行。我们使用键盘快捷键 `CTRL + g` 执行此操作，这会弹出一个小框，允许我们输入要转到的 ID：

<img class="mi ili80" src="https://i.imgur.com/W98xTES.png">

### 字符串搜索

如果我们不知道要转到的行的 ID，另一种方法是`搜索`它，我们可以通过按键盘快捷键 `CTRL + f` 来执行此操作，这会弹出如下小框：

<img class="mi ili80" src="https://i.imgur.com/3wquWAl.png">

但是，请注意，在 WoTLK 中，不同等级的法术都有相同的名称，并且经常有与其他法术同名的虚拟法术，所以如果我们只是搜索其名称，很容易找错法术。

### 查找"name"列

Spell 表有很多不同的列，需要一些时间来学习如何导航，但由于我们在找类似名称的东西，我们只需滚动直到找到它。

<img class="mi ili80" src="https://i.imgur.com/tCaK79L.png">

现在，更改法术名称就像之前一样点击单元格并输入其他内容一样简单。

<img class="mi ili80" src="https://i.imgur.com/xzL3kmo.png">

### 保存

要保存 DBC，我们可以简单地按键盘快捷键 `CTRL + s`，或导航到顶部栏中的 `File -> Save` 菜单。

<img class="mi ili80" src="https://i.imgur.com/9rELEvt.png">

完成后，我们可以重新启动客户端，如果我们创建一个新的法师，我们应该看到我们的火球术法术在编辑器中有我们给它的新名称。

<img class="mi ili80" src="https://i.imgur.com/6P49xwv.png">

### 更新服务器 DBC 表

对于像法术名称这样纯粹的外观内容，只需将我们的 dbc 文件保存在客户端补丁中并重新启动客户端就足够了。但是，客户端 DBC 中的许多列实际上在服务器中处理，如果我们更改伤害值之类的内容，重要的是要记住将编辑的 DBC 文件**复制**回服务器的 `dbc` 目录。
