---
layout: default
title: 理论
nav_exclude: true
---

# 理论

本节是对构成游戏的各种组件的自上而下的深入探讨，从客户端到服务器。它是为初学者准备的概述，而不是替代阅读核心文档或 [wowdev.wiki](https://wowdev.wiki) 上的技术规范。

本文档中的大多数内容应该适用于您使用的任何核心，但指南本身将参考 [TrinityCore](https://www.trinitycore.org/)。

## 目录

- [**网络节点**](./network_nodes)：authserver、worldserver、客户端和服务器如何协同工作以连接到游戏。
    - [**服务器文件**](./server_files)：服务器配置文件和提取器。
    - [**数据库**](./database)：服务器端数据库表
    - [**核心**](./core)：worldserver 核心内部如何运作。
        - [**代码结构**](./core_code_structure)：核心仓库中所有不同文件夹是什么。
        - [**游戏循环**](./core_game_loop)：核心启动和运行游戏服务器时经历的各种阶段的执行图。
        - [**模块**](./core_modules)：用于管理和表示服务器端游戏世界的不同类和单例
        - [**网络**](./core_network)：传入和传出数据包及数据包处理程序
        - [**脚本**](./core_scripts)：为什么使用脚本、脚本加载如何工作以及存在的脚本类型。
    - [**客户端**](./client)：客户端如何结构化以及可以对其做什么。
        - [**ADT/WDT/WDL**](./adt)：地图文件是什么以及它们包含什么
        - [**BLP**](./blp)：游戏使用的不同类型的图像/贴图文件
        - [**M2**](./m2)：较小的和动画的 3D 模型
        - [**WMO**](./wmo)：尚未编写！！！
        - [**DBC**](./dbc)：客户端数据库表
        - [**界面**](./interface)：客户端 UI 和脚本
