---
layout: default
title: 你的第一个 SQL 编辑
nav_order: 5
---

# 你的第一个：SQL 编辑

在本教程中，我们将使用 [HeidiSQL](https://www.heidisql.com/) 编辑器进行一个非常简单的 SQL 编辑，只是更改**霍格**的名称。

## 启动 HeidiSQL

下载 [HeidiSQL](https://www.heidisql.com/installers/HeidiSQL_12.4.0.6659_Setup.exe) 并启动程序。您应该会看到这样的屏幕：

<img class="mi ili80" src="https://i.imgur.com/GHJxW9X.png">

要连接到我们的服务器，我们需要找出上图中突出显示的设置，我们的 `username`、`password` 和 `port`。确切地说，这些是什么以及我们可以在哪里找到它们因项目而略有不同。

### 默认值

如果您不想去找它们，以下是撰写本教程时一些流行模拟器的默认值：

- <img width="32px" src="https://cdn.discordapp.com/icons/376073286427344897/d5538e2eea07f10103b6546eaeba76a7.png?size=240"> **TrinityCore**
    - **username**: trinity
    - **password**: trinity
    - **port**: 3306
    - **database**: world

- <img width="32px" style="border-radius: 50%;" src="https://cdn.discordapp.com/icons/217589275766685707/997a566468859317e9e22e9e782fb587.png?size=240"> **AzerothCore**
    - **username**: acore
    - **password**: acore
    - **port**: 3306
    - **database**: world

### 在哪里找到这些值

对于大多数核心，这些字段可以在服务器安装目录中的 `worldserver.conf` 文件中找到。

您要找的字段是名为 `WorldDatabaseInfo` 的字段，它应该被分配给一个用分号分隔的字符串，格式如下：

```
WorldDatabaseInfo     = "127.0.0.1;aaaaa;bbbbb;ccccc;ddddd"
```

其中

- *aaaaaa* - 是我们需要的 **port**。这应该是一个数字
- *bbbbbb* - 是我们需要的 **username**。
- *ccccccc* - 是我们需要的 **password**。
- *dddddd* - 是我们需要的 **database**。

## 连接

一旦我们找到了所需的凭据，我们可以按此屏幕底部的 `Open` 按钮：

<img class="mi ili80" src="https://i.imgur.com/GKdSmX7.png">

如果一切顺利，我们应该会看到类似这样的屏幕：

<img class="mi ili80" src="https://i.imgur.com/yj5vM5A.png">

左侧的部分将列出我们当前打开的数据库，如果我们展开它，我们将看到该数据库中包含的所有表。

## 自定义现有生物名称

那么，我们如何开始尝试为此目的编辑我们想要的字段？这里有大量的表！

找到您要找的初始表可能很棘手，通常需要阅读几个（或很多）表才能找到您想要的。这是寻求帮助通常是个好主意的地方。

为了本教程的目的，我会透露您要找的是 `creature_template` 表。

<img class="mi ili80" src="https://i.imgur.com/CIYWacT.png">

如果我们查看列名，我们应该能够很早就看到 `name` 字段，查看此表中的条目，它似乎就是我们要找的字段。

那么，我们如何在所有这些行中找到霍格？让我们使用 HeidiSQL 的"Filter"功能来找到我们的行：

<img class="mi ili80" src="https://i.imgur.com/zAoHGea.png">

这个小窗口允许我们写入部分 **SQL 查询**来过滤可见窗口中的行。教授 SQL 语法超出了本教程的范围，但基本的过滤语句是查询 `name = "Hogger"`，它将选择"name"行包含值 Hogger 的所有行。

<img class="mi ili80" src="https://i.imgur.com/XU1gfgl.png">

如果我们正确输入了查询，我们应该最终在表中只剩下一行，名称为"Hogger"。现在我们找到了他，更改他的名称就像点击显示 Hogger 的"Name"单元格并输入新名称一样简单：

<img class="mi ili80" src="https://i.imgur.com/n7yQnE2.png">

## 重启

对于某些服务器端表，如 creature_template，可以通过在游戏中或服务器控制台中输入命令 `.reload creature_template <creature_id>` 来重新加载其值而无需重启，否则您需要重启服务器才能使效果生效。

因此重启 Hogger 的命令是：`.reload creature_template 448`

在我们去拜访新的霍格之前，我们需要确保已清除客户端缓存并重启。客户端缓存是客户端文件夹内的一个文件夹，用于临时保存客户端从服务器接收的关于生物等事物的数据。如果我们不删除此文件夹，我们登录游戏时可能看不到新名称，因为客户端已经缓存了之前的名称。

**在修改服务器端表时始终删除缓存目录**

<img class="mi ili80" src="https://i.imgur.com/yIOScHv.png">

如果我们现在登录游戏去拜访霍格，他应该有我们给他的新名称：

<img class="mi ili80" src="https://i.imgur.com/HaWPTyA.png">
