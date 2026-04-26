---
layout: default
title: 核心代码结构
nav_order: 5
---

# 核心代码结构

大多数核心遵循完全相同的文件结构，只有 minor 差异。

<img src="https://i.imgur.com/lWa1Aa6.png">

_对于 TSWoW，核心不存储在[根仓库](https://github.com/tswow/tswow)中，而是存储在[子模块](https://github.com/tswow/tswow/tree/master/cores)中，该子模块包含与普通核心相同的结构。_

- [仓库根目录](https://github.com/TrinityCore/TrinityCore/): 自述文件、许可证信息、[CMake](https://github.com/TrinityCore/TrinityCore/blob/master/CMakeLists.txt) 入口点和各种其他配置文件。
    - [.circleci](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/.circleci)/[.github](https://github.com/TrinityCore/TrinityCore/tree/master/.github): 与在 GitHub 仓库上自动构建核心相关的脚本。
        - _对开发者很少相关_
    - [cmake](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/cmake): 与设置构建系统和查找核心依赖的库相关的脚本。
        - _偶尔对开发者相关_
    - [contrib](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/contrib) : 各种其他脚本
        - _对开发者很少相关_
    - [dep](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/dep): 随核心一起提供的第三方库，很少触及
    - [doc](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/doc): 旧文档，很少触及
    - [**sql**](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/sql): 用于设置服务器[数据库](./database)的 SQL 文件
    - [tests](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/tests): 自动测试
    - [**src**](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/src): 实际的服务器源代码
        - [common](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/src/common): 核心中多个组件使用的代码，如加密函数、日志记录和网络。
        - [genrev](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/src/genrev): 用于从 git 仓库生成修订信息的单个 cmake 脚本。
        - [tools](https://github.com/TrinityCore/TrinityCore/tree/master/src/tools): DBC/Map/VMAP/MMAP 提取器的代码
        - [**server**](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/src/server): 用于 worldserver/authserver 的代码。
            - [authserver](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/src/server/authserver): 构建 authserver 可执行文件的代码
            - [worldserver](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/src/server/worldserver): 构建 worldserver 可执行文件的代码（不包含游戏玩法代码）
            - [database](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/src/server/database): 用于与数据库交互的代码（由 authserver 和 worldserver 同时使用）
            - [shared](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/src/server/database): 类似于 [common](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/src/common) 库，但更专门用于 authserver/worldserver 内容。
            - [**scripts**](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/src/server/scripts): 用于脚本游戏中特定行为的代码，如非常特定的法术、地下城 boss、副本、战场和聊天命令。
            - [**game**](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/src/server/game): 包含所有主要游戏逻辑，是整个核心中最重要的目录。
                - 通常分为各种模块和子系统，参见 [核心模块](./core_modules)。