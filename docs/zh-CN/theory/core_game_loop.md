---
layout: default
title: 核心游戏循环
nav_order: 6
---

# 核心游戏循环

worldserver 可执行文件有三个主要阶段：初始化、游戏循环、关闭，以及一个额外的崩溃处理程序过程。主要阶段的执行流程相对简单，而崩溃处理程序是一个特殊过程，仅在出现问题时调用。

<img class="mi ili" src="https://i.imgur.com/M25FjTR.png">

## 初始化

<img class="mi ili" src="https://i.imgur.com/ZyhkwHU.png">

初始化主要通过两个函数处理：`main` 和 `World::SetInitialWorldSettings`，它们本身调用大量其他较小的函数来初始化特定子系统。

- [int main](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/worldserver/Main.cpp#:~:text=int%20main): 启动线程、冻结检测器和其他句柄
    - [World::SetInitialWorldSettings](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/World/World.cpp#:~:text=void%20World::SetInitialWorldSettings()): 加载 DBC 数据、静态数据库数据、脚本并初始化游戏玩法相关系统。
        - [World::LoadConfigSettings](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/World/World.cpp#:~:text=void%20World::LoadConfigSettings(bool%20reload)): 将配置文件 (worldserver.conf) 加载到配置管理器中。

## 游戏循环
<img class="mi ili" src="https://i.imgur.com/ycTFXZq.png">

主游戏循环是处理玩家进入世界时世界发生的事情、对网络数据包做出反应、移动实体、执行战斗等的阶段。

游戏循环本身分为三个主要阶段：

- **早期更新**：各种全局事物，如清理、谁列表等。
- **地图更新**：更新各个地图（卡利姆多、东部王国、外域、副本、战场等）
    - **主要地图更新**：多线程，几乎所有游戏逻辑都在此发生
    - **延迟地图更新**：单线程，处理诸如移动传输和跨地图法术等 minor 事物
- **后期更新**：处理各种事物，如团队、公会和频道。

### 调用堆栈大纲

这是游戏循环中涉及的一些最重要函数的大纲。调用堆栈并不精确，主要是为了让人们容易可视化服务器中事情发生的大致顺序。

- [main](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/worldserver/Main.cpp#:~:text=int%20main) - 程序的主函数
    - [WorldUpdateLoop](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/worldserver/Main.cpp#:~:text=int%20main) - 自维持循环，处理更新时间差异并确保更新不会太频繁触发。
        - [World::Update](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/World/World.cpp#:~:text=void%20World::Update(uint32%20diff)) - 用于更新游戏世界单个 tick 的根函数。除了地图更新和偶尔使用工作线程外，此函数是单线程的。
            - 早期更新：
                - 谁列表
                - 日历事件
                - 拍卖
            - [MapManager::Update](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Maps/MapManager.cpp#:~:text=void%20MapManager::Update(uint32%20diff)): 更新加载到游戏中的所有地图
                - 正常阶段：(可选) 多线程地图更新
                    - [Map::Update](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Maps/Map.cpp#:~:text=void%20Map::Update(uint32%20t_diff)): 用于更新单个地图的主要函数，可能在隔离线程中运行
                        - [Unit::Update](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Unit/Unit.cpp#:~:text=void%20Unit::Update(uint32%20p_time)): 所有单位的通用更新函数
                        - [Player::Update](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Player/Player.cpp#:~:text=void%20Player::Update(uint32%20p_time)): 特定于玩家的更新函数
                        - [Creature::Update](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Creature/Creature.cpp#:~:text=void%20Creature::Update(uint32%20diff)): 特定于非玩家单位的更新函数
                        - [Map::MoveAllCreaturesInMoveList](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Maps/Map.cpp#:~:text=void%20Map::MoveAllCreaturesInMoveList()): 处理生物移动
                        - [Map::MoveAllGameObjectsInMoveList](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Maps/Map.cpp#:~:text=void%20Map::MoveAllGameObjectsInMoveList()): 处理传输（船只、飞艇）移动
                        - [Map::SendObjectUpdates](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Maps/Map.cpp#:~:text=void%20Map::SendObjectUpdates()): 广播 'UpdateData' 数据包。地图更新中最慢的函数之一。
                        - [Map::ProcessRelocationNotifies](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Maps/Map.cpp#:~:text=void%20Map::ProcessRelocationNotifies(const%20uint32%20diff)): 处理可见性更新的主函数
                - 延迟阶段：需要在主线程上运行的地图更新逻辑（非多线程）
                    - [Map::DelayedUpdate](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Maps/Map.cpp#:~:text=void%20Map::DelayedUpdate(uint32%20t_diff)): 在主线程上更新单个地图
                        - 处理跨地图法术
                        - 在地图之间移动传输
                        - 移除对象
            - 后期更新
                - [BattlegroundMgr::Update](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Battlegrounds/BattlegroundMgr.cpp#:~:text=void%20BattlegroundMgr::Update(uint32%20diff)): 更新所有战场
                    - [Battleground::Update](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Battlegrounds/Battleground.cpp#:~:text=void%20Battleground::Update(uint32%20diff)): 更新单个战场
                - [OutdoorPvPMgr::Update](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/OutdoorPvP/OutdoorPvPMgr.cpp#:~:text=void%20OutdoorPvPMgr::Update(uint32%20diff)): 更新所有户外 PvP 的逻辑（塔捕获等）
                    - [OutdoorPvP::Update](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/OutdoorPvP/OutdoorPvP.cpp#:~:text=bool%20OutdoorPvP::Update(uint32%20diff)): 更新单个 OutdoorPvP 脚本
                - [BattlefieldMgr::Update](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Battlefield/BattlefieldMgr.cpp#:~:text=void%20BattlefieldMgr::Update(uint32%20diff)): 更新像冬拥湖这样的战场
                    - [Battlefield::Update](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Battlefield/Battlefield.cpp#:~:text=bool%20Battlefield::Update(uint32%20diff)): 更新单个战场
                - [GroupMgr::Update](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Groups/GroupMgr.cpp#:~:text=void%20GroupMgr::Update(uint32%20diff)): 更新所有队伍和团队
                    - [Group::Update](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Groups/Group.cpp#:~:text=void%20Group::Update(uint32%20diff))
                - [LfgMgr::Update](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/DungeonFinding/LFGMgr.cpp#:~:text=void%20LFGMgr::Update(uint32%20diff)): 更新 LFG 队列
                - [GameEventMgr::Update](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Events/GameEventMgr.cpp#:~:text=uint32%20GameEventMgr::Update()): 更新游戏和假日事件，如钓鱼大赛或美酒节。
                - [World::ProcessCliCommands](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/World/World.cpp#:~:text=void%20World::ProcessCliCommands()): 处理 worldserver 控制台窗口的输入

## 多线程

与大多数开发者相关的多线程的主要用途是处理地图更新的工作线程，但这些不是核心中唯一的线程实例。

线程也用于与主游戏循环并行处理各种其他事物，如：
- **网络连接 / 数据包处理程序**
- **数据库查询**和实用程序
- 冻结检测
- 崩溃处理

开发者_通常_不需要像担心线程化地图更新那样担心这些，除非他们偶然遇到它们，主要与**数据库连接**有关。