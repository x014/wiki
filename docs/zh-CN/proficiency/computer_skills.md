---
layout: default
title: 计算机技能
nav_order: 1
---

# 计算机技能

能够有效地操作计算机是任何与模组开发相关的重要基础。在模组开发中，您几乎不可避免地会遇到以下情况：

- 复杂的目录结构
- 基于文本和二进制文件类型
- 不按预期工作的工具
- 几乎没有文档的工具
- 不得不猜测您的编辑到底在做什么。
- 基于命令行的程序

如果您以前没有做过模组开发，或者除了游戏和浏览网页之外对使用电脑不熟悉，这可能会让您在 WoW 模组开发的早期时光有点艰难，因为许多教程和指南假设对 PC 概念有基本了解，而且许多模组开发者成长的时代 PC 知识比今天更普及。

但是，就像您一样，几乎所有开始模组开发的人在某一点都只是在电脑上下载一堆奇怪的程序并点击随机按钮，直到发生什么事情。度过这些挑战的重要的是：

- 对自己和您将遇到的挫折保持耐心。
- 尊重您当前的理解，这样您就不会让自己不知所措。
- 坚持练习并找到能教给您新东西的有趣挑战。

## 学习什么以及在哪里学习

有些人更喜欢通过"用头撞他们正在尝试做的事情"来学习计算机技能，而另一些人则更喜欢课程或教程来入门。

本文的其余部分将尝试给出一些关于您可能想要学习什么样的技能以及您可以去哪里学习它们的指针。

## 基础计算机知识

如果您以前几乎没有打开过 PC，并且您害怕**文件**和**文件夹**之类的东西，您可能想看看当地图书馆或其他协会提供的入门计算机课程。

也有一些在线课程和教程可用，但我没有找到任何合适的列在这里。

## 命令行界面

WoW 模组开发中的许多工具依赖于在命令提示符中输入文本，而不是带有图片和按钮的 GUI。要有效地使用命令行工具，通常需要对内置 Windows 命令行的工作原理有基本了解。

- [thenewboston](https://youtu.be/MBBWVgE0ewk?list=PL6gx4Cwl9DGDV6SnbINlVUd0o2xT4JbMu) 有一个非常好的 Windows 命令行入门指南，**整个播放列表**与您在 WoW 模组开发中可能遇到的事情高度相关。

- [ThioJoe](https://youtu.be/H0gwnFV_SFs) 有一个短视频解释 Windows 中两个命令 shell `PowerShell` 和 `cmd` 之间的区别。

## 网络

由于 WoW 是一款在线游戏，了解一些基础网络知识对于帮助设置您的服务器让其他人可以在上面玩非常有用。

_警告：公开托管任何私服**可能**会让您陷入法律麻烦。本指南仅用于教育目的。_

### 端口转发

端口转发是家用路由器上的配置，允许其他人连接到您从自己的计算机托管的服务器。这对于与一小群朋友一起玩很有用，类似于许多人托管 Minecraft 服务器的方式。

- [这个视频](https://youtu.be/WOZQppVNGvA)简要解释了什么是端口转发以及为什么它是必要的。

- [这个视频]()是一个很好的端口转发通用教程
    - 您想要为 WoTLK 服务器转发的端口通常是 worldserver 的 8085 和 authserver 的 3724。

- [这个视频](https://youtu.be/Jduk9KqU844)给出了如何为 WoW 服务器进行端口转发的简短示例，包括它们需要的一些**重要额外步骤**。
    - 有时，您路由器上的用户名/密码会与视频中的不同。
    - 这个视频是针对大灾变的，但对 WoTLK 的工作方式相同。

### 远程托管

对于较大的 WoW 私服项目，大多数人在远程位置租用服务器，而不是从自己的家用计算机托管。学习如何设置和管理此类远程服务器本身就是一项技能，在开发自定义 WoW 服务器时，您不应该在最后一刻才去做这件事。

- [不同类型的 Web 托管解释](https://youtu.be/AXVZYzw8geg)讨论了这些公司通常提供的不同类型的远程托管。它专注于托管网站，但他所说的大部分内容也与 WoW 服务器相关。

- [适合初学者的简单 VPS 服务器教程](https://youtu.be/YiwBkRukugw)展示了如何从头到尾设置一个简单的远程服务器。虽然它与托管 WoW 服务器无关，但它非常有助于让您了解设置这样的服务器是什么样子的。

## 编程

您可以学习的最有用的技能之一来提高您的模组开发技能是编程语言。

编程在 WoW 模组开发中**无处不在**，从服务器脚本和内部代码到所有工具和适合您自己项目需求的自定义工作流程。

学习什么编程语言很大程度上取决于您以前的经验以及您想用它实现什么。以下是 WoW 模组开发中常见编程语言的列表以及如何学习它们。

### <img width="64px" src="https://upload.wikimedia.org/wikipedia/commons/c/cf/Lua-Logo.svg"> Lua

- 私服最流行的脚本语言之一
- 用于使用 [Eluna](https://github.com/ElunaLuaEngine/Eluna) 等工具进行服务器脚本编写以及客户端插件开发。
- 是一种相对简单的语言，非常适合初学者。
- _待办：如果您知道适合初学者的 Lua 好教程，请提交 pull request。_

### <img width="64px" src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/4c/Typescript_logo_2020.svg/1024px-Typescript_logo_2020.svg.png"> TypeScript

- [TSWoW](https://tswow.github.io/tswow-wiki/) 项目使用的主要语言，但也可以在 [AzerothCore](https://github.com/azerothcore/eluna-ts) 中代替 Lua 使用，以提供更好的代码补全和类型检查。

- 是一种相对简单的语言，与 Lua 和 Python 相当。

- TSWoW DataScript 是 TypeScript 的一个更简单的变体，几乎不需要任何编程经验，用于程序化创建 SQL 和 DBC 数据。

### <img width="64px" src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c3/Python-logo-notext.svg/800px-Python-logo-notext.svg.png"> Python

- 用于各种 WoW 模组开发工具，主要用于管理各种客户端格式和 Blender 插件（如 WoW Blender Studio）。
- 目前没有办法将 Python 用于服务器脚本。
- 学习难度与 Lua 差不多，但使用 Python 的 WoW 模组开发代码库相对复杂，很少适合初学者。

### <img width="64px" src="https://upload.wikimedia.org/wikipedia/commons/thumb/1/18/ISO_C%2B%2B_Logo.svg/800px-ISO_C%2B%2B_Logo.svg.png"> C++

- 用于编写所有现代服务器核心和大多数模组开发工具。
- 是较难学习的语言之一，但如果愿意花时间理解其怪癖，仍然可以被完全的初学者学会。

- 尽管有难度，它有许多很好的学习资源：
    - [LearnCpp](https://www.learncpp.com/) 是从头开始学习 C++ 的最流行资源。
    - [The Cherno](https://youtu.be/18c3MTX0PK0?list=PLlrATfBNZ98dudnM48yfGUldqGD0S4FFb) 是一个 YouTube 频道，提供简短的教程，以针对初学者的非常简单的方式解释语言的各种主题。
    - [Effective C++](https://www.amazon.com/Effective-Specific-Improve-Programs-Designs/dp/0321334876) 和 [Effective Modern C++](https://www.amazon.com/Effective-Modern-Specific-Ways-Improve/dp/1491903996) 是两本最受推崇的书，一旦您过了初学阶段。阅读这些将使您对语言的理解比绝大多数私服开发者更好。

    - [C++ Concurrency in Action](https://www.amazon.com/C-Concurrency-Action-Practical-Multithreading/dp/1933988770) 是另一本理解多线程的好书，这是私服核心结构的核心概念。
