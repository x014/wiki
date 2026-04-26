---
layout: default
title: 技巧与窍门
nav_order: 8
---

# 技巧与窍门

本页面包含各种不适合其他类别的技巧和窍门。

## 使用符号链接共享 DBC 文件

在模组开发时，为服务器和客户端保留两套 DBC 文件可能非常烦人，因为它们都需要不同的名称，而且不做调整的话，我们无法通过 `worlderver.conf:DataDir` 等设置来解决这个问题。

一种解决方法是在客户端工作补丁目录的 `DBFilesClient` 目录和服务器的 `dbc` 目录之间设置符号链接。符号链接类似于快捷方式，允许我们告诉操作系统，两个完全不同位置的文件夹实际上是存储在驱动器上仅一个位置的同一文件夹。

在 Windows 上，我们可以使用以下命令创建符号链接：

```
mklink /J C:\original\path\to\folder C:\new\empty\path
```

第一个路径是当前包含我们要共享的文件的实际路径，第二个路径是当前为空的路径。例如，我们可以创建这样的符号链接：

```
mklink /J C:\our\client\path\Data\patch-4.MPQ\DBFilesClient C:\our\server\path\dbc
```

_注意：在运行此命令之前，您需要确保删除 `dbc` 目录_

## 加快核心调试启动

在调试模式下，核心启动可能需要一段时间，但有几件事可以轻松加速它们。

- 禁用启动查询缓存：在 `worldserver.conf` 中设置 `CacheDataQueries = 0`
- 清空（不要删除）世界数据库中的所有 `_locale` 表
  - _TSWoW 注意：目标是**目标**世界数据库，而不是源数据库_

<img class="mi ili" src="https://i.imgur.com/FyWVOea.png">