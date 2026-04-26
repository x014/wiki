---
layout: default
title: 你的第一个 C++ 脚本（第 1 部分）（未完成）
nav_order: 7
---

# 你的第一个 C++ 脚本（第 1 部分）（未完成） - 创建文件

本教程将逐步介绍创建您的第一个 TrinityCore C++ 脚本，并逐步解释所有内容。

有些人可能觉得 C++ 很可怕，但不用担心，它之所以可怕是因为很多人以一种扭曲、可怕的方式编码。实际上，它可以很容易编写，简单易懂，直观。这就是本教程的方式。希望如此。

您将创建一个脚本，它将：

* 创建和管理一个计时器
* 记录已过去的所有不同时间单位（秒、分钟、小时等）
* 在单独的线程上完成 99% 的工作，而不是单个世界线程。
  - 可怕？如果您遵循本教程就不怕。
   * 不必要？可能，但我们是来学习的。
* 在 WorldServer 的 MySQL 数据库中创建新表条目
* 从 MySQL 数据库加载数据
* 将数据保存到 MySQL 数据库

注意：本指南假设您：
* 遵循了编译服务器的过程，因此您已经安装了必要的软件。
* 当您运行 CMake 时，您设置了以下内容（对于 TC，对于 AC 忽略）：
  - `Scripts` 设置为 `Dynamic`
  - `WITH_DYNAMIC_LINKING` 已启用

## 使用 Visual Studio

Visual Studio 是您将用来创建自己的编辑和添加到服务器源代码的主要工具。目前，本教程将专注于 TrinityCore，但也应该适用于 AC。将来，它也将为 TSWoW 更新。

<img class="mi ili" src="https://i.imgur.com/DolCXNL.jpg">

首先，通过 CMake 创建的解决方案启动 Visual Studio。对于 TrinityCore，这将被称为 `TrinityCore.sln`。
* 对解决方案中的源文件（在 CMake 的 `Build` 文件夹中）所做的任何编辑也将对原始源文件（CMake 的 `Source` 文件夹）进行。
  - 这意味着您不需要来回复制文件。

## TrinityCore 的结构

在本教程的范围内，我们将：
* 修改和添加 `scripts_world` 项目树中的文件
* 修改 `Server\Game\Entities\Player\Player.cpp`

对各种 `scripts` 项目所做的编辑将被编译为单独的 `.dll`，这允许我们只编译这些文件，而不是整个服务器可执行文件。这节省了大量时间，否则您不仅要编译修改的脚本项目，还要编译其他所有内容。每次更改都是如此。

这非常慢。不幸的是，AzerothCore 不支持脚项目的单独 .dll 文件。它确实有一个称为 `Modules` 的系统，但这超出了本教程的范围。

## 创建文件

首先。我们需要创建一个 World 脚本 .cpp 文件，另一个包含我们实际代码的 .cpp 文件，一个 .h 头文件以便 World 脚本可以使用它，然后重新运行 CMake 以便项目实际上"知道"我们的新文件。

## 创建 World 脚本

要执行此操作：
* 导航到 `scripts_world\World` 目录
* 右键单击 `World` -> `Add` -> `New Item...`

<img class = "mi ili" src="https://i.imgur.com/JITHBhn.jpg">

* 选择 `C++ File (.cpp)
* 为文件名输入 `timescale_loader_script.cpp`
  - 您可以将这些文件命名为任何您想要的名称，但为了一致性，暂时保持相同的文件名

<img class = "mi ili" src="https://i.imgur.com/TKrnryl.jpg">

* 文件现在将出现在右侧的项目树面板中

<img class = "mi ili" src="https://i.imgur.com/2C1R3ts.jpg">

注意：
* 此文件不会进行大部分处理
  - 它将在服务器启动时启动计时器，定期向所有玩家发送计时器的游戏时间，并在服务器关闭时关闭计时器
* 实际的计时器代码将在单独的文件中，以保持整洁。

## 创建计时器代码文件

过程与上述非常相似：
* 导航到 `game\Timer`
* 添加一个新的 .cpp 文件
* 将其命名为 `Timescale.cpp`
* 添加一个新的 `Header File (.h)`
* 将其命名为 `Timescale.h`
  - 头文件与同名的 .cpp 文件配对。
  - 它包含我们想从其他 .cpp 文件调用的所有函数的条目

<img class = "mi ili" src="https://i.imgur.com/WY0gfl1.jpg">

现在我们已经创建了所有三个文件，我们需要运行 CMake，以便我们的新文件实际上能与现有的 TrinityCore 文件一起工作。

您需要做的就是：
* 关闭 Visual Studio
* 启动 CMake
* 点击 `Configure`
* 点击 `Generate`

<img class = "mi ili" src="https://i.imgur.com/zKvuliM.jpg">

* 打开 VS 项目
* 右键单击 `ALL_BUILD`
  - -> 选择 `Clean`
* 等待 VS 完成清理项目
  - 这将删除 CMake 过程中的任何剩余文件

<img class = "mi ili" src="https://i.imgur.com/h6GMbrt.jpg">

--待办：其他所有内容
