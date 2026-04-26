---
layout: default
title: 核心网络
nav_order: 8
---

# 核心网络

WoW 服务器中的_操作码_指的是服务器和客户端可以相互发送的命令类型。一个_操作码_对应于客户端和服务器将知道如何读取的特定二进制数据包结构。

这些操作码和数据包结构都来自对暴雪官方服务器和客户端之间交换的数据包的逆向工程，这意味着改变它们的结构甚至它们应该包含什么数据是非常困难的（并且很少可行）。

游戏中的所有操作码都在 [Opcodes.h](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Server/Protocol/Opcodes.h#:~:text=enum%20Opcodes) 中定义，并有三个常见的前缀：
- `MSG_`：表示数据包既由服务器发送到客户端，也由客户端发送到服务器。
    - 例如，移动数据包如 `MSG_MOVE_START_FORWARD` 和 `MSG_MOVE_STOP`

- `CSMG_`：表示数据包由客户端发送到服务器

- `SMSG_`：表示数据包由服务器发送到客户端

游戏中的入站和出站数据包都由 [WorldPacket](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Server/WorldPacket.h#:~:text=class%20WorldPacket) 类表示，这只是一个可以从原始二进制缓冲区读取和写入数据的基本类。

## 发送数据包

当服务器向客户端发送数据包时，它将构造一个 WorldPacket 实例并通常通过以下任何方法发送给玩家：

- [Player::SendDirectMessage]()：发送给单个玩家的数据包
- [Object::SendMessageToSet]()：发送给 `WorldObject` 周围玩家的数据包。
- [Map::SendToPlayers]()：发送给 `Map` 中所有玩家的数据包。

## 接收数据包

服务器可以在三个 [PacketProcessing](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Server/Protocol/Opcodes.h#:~:text=enum%20PacketProcessing) 阶段之一处理传入的数据包：

- **Inplace**：在网络线程上直接处理的数据包，根本无法访问游戏世界的大部分内容，主要用于未处理的数据包。
- **ThreadUnsafe**：需要在 [World::UpdateSessions]() 内部的主线程中处理的数据包。
- **ThreadSafe**：可以在 [Map::Update]() 中多线程处理的数据包。

还有各种规则决定玩家必须具有什么 [SessionStatus](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Server/Protocol/Opcodes.h#:~:text=enum%20SessionStatus) 才能接受数据包：

- **Authed**：一旦玩家已认证但未进入游戏世界，就接受数据包。

- **Logged In**：如果玩家已进入游戏世界，则接受数据包。

- **Transferring**：如果玩家当前正在转移到另一个地图，则接受数据包。

- **Logged In or recently logged out**：即使玩家最近刚刚登出，也接受数据包

- **Never / Unimplemeted**：不处理数据包。

入站数据包处理程序都在 [Opcodes.cpp](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Server/Protocol/Opcodes.cpp#:~:text=#define%20DEFINE_SERVER_OPCODE_HANDLER) 中注册。

此注册表的格式为：

`DEFINE_HANDLER(<opcode>,<player_status>,<process_phase>,<handler_function>)`

其中：
- **opcode**：指在 `Opcodes.h` 中定义的数字操作码。
- **player_status**：指接受数据包所需的 `SessionPlayers`
- **process_phase**：指应该处理数据包的 `PacketProcessing` 阶段
- **handler_function**：是一个函数指针，指向当服务器可以处理数据包时应该处理它的函数。

例如，如果我们查看 `CMSG_CAST_SPELL` 的操作码处理程序，我们会得到以下属性：
- 玩家必须已登录才能发送它。
- 它可以在地图更新中处理。
- 它由函数 [WorldSession::HandleSpellCastOpcode](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Handlers/SpellHandler.cpp#:~:text=void%20WorldSession::HandleCastSpellOpcode) 处理