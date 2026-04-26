---
layout: default
title: 网络节点
nav_order: 1
---

# 网络节点

在本文中，我们将学习将 WoW 客户端连接到游戏所涉及的步骤和实体，作为理解游戏整体架构的介绍。

我们将学习的实体包括：

- [客户端](./client)
- 认证服务器
- [世界服务器](./core)
- [数据库](./database)

<img class="mi ili" src="https://i.imgur.com/AMEWUrv.png">

## 客户端

客户端相对来说是自解释的。它是在玩家计算机上运行的游戏部分，包括所有游戏资产、数据库表和 `wow.exe`。

## 认证服务器

这是服务器核心的一部分，负责处理初始玩家连接并显示可连接的服务器列表。

_在 TrinityCore 之前，这个组件被称为 `realmd`，因为其主要目的是列出所有可用的服务器。_

## 世界服务器

这是服务器核心的一部分，负责管理**单个服务器**实际游戏世界的连接，处理从角色创建到聊天命令和地图更新的所有内容。

## 数据库

这是服务器的一部分，存储静态（生物定义、物品定义等）和动态游戏数据（账户、角色、成就进度等）。

## 连接到游戏

当客户端首次连接到游戏时，它使用其 `realmlist.wtf` 文件中的地址（位于 `Data/<locale>/realmlist.wtf`，其中 `<locale>` 是客户端的本地化，通常是 `enUS` 或 `enGB`）。

这是 `authserver` 的地址，当玩家在客户端中输入凭据时，这是它首先通信的服务器。

<img class="mi ili" src="https://i.imgur.com/d8sX07b.png">

然后，认证服务器将使用数据库检查凭据，以查看这是否是具有正确密码的有效账户

<img class="mi ili" src="https://i.imgur.com/cTHo3cO.png">

如果检查顺利，认证服务器将通过显示可用服务器列表来响应客户端。当世界服务器通常托管在完全相同的机器上时，认证服务器用世界服务器的 IP 地址响应可能看起来有点奇怪，但情况并非总是如此。有时，世界服务器托管在完全不同的地方，有时有多个世界服务器。

<img class="mi ili" src="https://i.imgur.com/nmZ2q73.png">

一旦玩家选择了一个服务器，他们将完全关闭与认证服务器的连接，而是连接到世界服务器，再次发送其用户名和密码进行另一轮认证。

<img class="mi ili" src="https://i.imgur.com/6NDV0VE.png">

许多初学者对为什么世界服务器在玩家已经通过认证服务器进行了认证后还要再次认证感到困惑。原因很简单，这是确保玩家就是他们所说的身份的最简单方法，考虑到我们必须使用客户端使用的协议。

<img class="mi ili" src="https://i.imgur.com/SfMXZaE.png">

如果玩家向世界服务器提供了正确的密码，它将通过发送玩家账户中当前的角色列表来响应

<img class="mi ili" src="https://i.imgur.com/CScoKOk.png">

为了本教程的目的，我们将跳过玩家可能创建新角色的情况，因为这只是它自己的一轮数据包，不会教我们太多关于协议一般如何工作的知识。

因此，一旦玩家选择了一个角色来玩并进入游戏世界，他们将选择发送到服务器并显示加载屏幕。

<img class="mi ili" src="https://i.imgur.com/iDiUCCT.png">

<img class="mi ili" src="https://i.imgur.com/gRJccK7.png">

<img class="mi ili" src="https://i.imgur.com/HN4Vct2.png">

一旦我们加载了玩家，我们将他们在服务器上生成到世界中，并通知客户端可以开始游戏。

<img class="mi ili" src="https://i.imgur.com/Dlvk7Qt.png">

一旦玩家生成，他们会被添加到服务器上的正常游戏循环中，并开始来回发送和接收命令和更新。

<img class="mi ili" src="https://i.imgur.com/8zM6VqB.png">

偶尔，服务器会将玩家数据保存回数据库。有时是作为对各种特殊事件（如交易）的响应，有时是当足够的时间过去时。

<img class="mi ili" src="https://i.imgur.com/SplbacF.png">