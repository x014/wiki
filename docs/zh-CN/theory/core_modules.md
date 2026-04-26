---
layout: default
title: 核心模块
nav_order: 7
---

# 核心模块

核心中找到的模块类型通常分为 5 个一般类别：**子系统单例**、**模板**、**对象**、**特殊实体**和**实用程序模块**。

## 子系统单例

这些是服务器范围的系统，用于包含与游戏特定部分相关的逻辑，如战场、法术和团队。
- 单例模块是在整个程序中只有**一个**实例的类。
- 单例模块通常负责_初始化_子系统，以及_包含_和_更新_各种**实例类**。
- 单例模块实际做什么因模块而异，需要阅读各个子系统。这里没有通用规则。
- 单例通常存储在 `<X>/<X>Mgr.h` 文件中，类名为 `<X>Mgr`，实例变量名为 `s<X>Mgr`，其中 `<X>` 是模块的名称。
- 例如，单例类 [SpellMgr](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Spells/SpellMgr.h#:~:text=class%20TC_GAME_API%20SpellMgr) 通过全局实例变量名 [sSpellMgr](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Spells/SpellMgr.h#:~:text=#define%20sSpellMgr%20SpellMgr::Instance()) 访问。
- 并非所有类型的实例类都有自己的管理器单例，有些实体如 `Players` 和 `Creatures` 由地图和地图更新管理。
- 示例（非详尽）：
    - [AccountMgr](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Accounts/AccountMgr.h)
    - [AchievementMgr](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Achievements/AchievementMgr.h)
    - [AuctionHouseMgr](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/src/server/game/AuctionHouse)
    - [MapManager](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Maps/MapManager.h)
    - [GroupMgr](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Groups/GroupMgr.h)
    - [GuildMgr](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Guilds/GuildMgr.h)
    - [LootMgr](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Loot/LootMgr.h)

## 模板

用于定义生物、任务、法术、成就、游戏对象、物品等_类型_（非实例）的数据块。

- 在启动时从 [DBC 文件](./dbc) 和静态 [数据库表](./database) 填充。
- 通常位于接近它们描述的_实体_的文件中。
- 不要与 [C++ 模板](https://www.learncpp.com/cpp-tutorial/template-classes/) 混淆
- 命名不一致，有时命名为 `<X>Template`、`<X>Info`、`<X>Data` 等，其中 `<X>` 表示类型，如 `Spell`、`Quest`、`Item` 等。
- 示例（非详尽）：
    - [SpellInfo](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Spells/SpellInfo.h#:~:text=class%20TC_GAME_API%20SpellInfo)（来自 [Spell.dbc](../dbc/Spell)）
    - [CreatureTemplate](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Creature/CreatureData.h#:~:text=struct%20TC_GAME_API%20CreatureTemplate)（来自数据库表 [creature_template](https://trinitycore.atlassian.net/wiki/spaces/tc/pages/1200128167/creature+template+3.3.5a)）
    - [GameObjectTemplate](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/GameObject/GameObjectData.h#:~:text=struct%20GameObjectTemplate)（来自数据库表 [gameobject_template](https://trinitycore.atlassian.net/wiki/spaces/tc/pages/2130143/gameobject+template)）
    - [ItemTemplate](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Item/ItemTemplate.h#:~:text=struct%20TC_GAME_API%20ItemTemplate)（来自数据库表 [item_template](https://trinitycore.atlassian.net/wiki/spaces/tc/pages/2130222/item+template) 和 [Item.dbc](../dbc/Item)）

## 特殊实体

不是模板且不适合主要实体类型层次结构的游戏玩法实体。
- 示例（非详尽）：
    - [Spell](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Spells/Spell.h#:~:text=class%20TC_GAME_API%20Spell)
    - [Aura](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Spells/Auras/SpellAuras.h#:~:text=class%20TC_GAME_API%20Aura)
    - [Map](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Maps/Map.h#:~:text=class%20TC_GAME_API%20Map)
    - [Vehicle](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Vehicle/Vehicle.h#:~:text=class%20TC_GAME_API%20Vehicle)

## 实用程序模块

核心中不符合上述任何类别的各种其他类和文件，如 [worldserver 主函数](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/worldserver/Main.cpp) 和 [数据库类](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/src/server/database/Database)。

## 对象

核心中最重要的类之一是 [Object](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Object/Object.h#:~:text=class%20TC_GAME_API%20Object) 类。此类是游戏中大多数实体类型的基类型，如 `Players`、`Creatures`、`GameObjects` 甚至 `Items`。

对象类本身不包含很多逻辑，除了一些基本函数来与称为 _UpdateData_ 字段的特殊字段交互。

### UpdateData

要理解对象类型层次结构，我们首先需要理解什么是 UpdateData。魔兽世界客户端有一个特殊的协议，用于交换关于世界中实体的信息，通俗地称为 _UpdateData_。这是一大块二进制数据，在每次世界更新时从服务器传播到客户端，以通知客户端有关实体各种信息的变化，如玩家和生物的生命值、法力值和其他属性。

一些更新数据字段，如 hp，是_公共的_，这意味着靠近它们的玩家会被告知这些字段的变化，而其他字段是_私有的_，如玩家的任务状态，这意味着它们仅发送给特定玩家或根据某些逻辑的一组玩家。

客户端期望的这个二进制数据块是作为类型层次结构构建的，其中不同类型的实体有_一些_更新数据字段是共同的，如玩家和生物的 hp，而它们有一些是它们独有的，如玩家的任务日志。

这种类型层次结构是核心使用的 `Object` 类型层次结构的基础，这就是为什么理解 UpdateData 对于理解核心为什么具有它所拥有的实体类型很重要。

所有用于 UpdateData 字段的名称都可以在 [UpdateFields.h](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Object/Updates/UpdateFields.h) 中找到。因为这些是从客户端本身派生的，所以修改它们或添加新的更新数据字段是不可能（不可行）的。

<img class="mi ili" src = "https://i.imgur.com/uE0jMdQ.png">

此头文件中提供的偏移量然后由 `Object` 类中找到的 `SetXValue()` 方法使用，例如 `SetUInt32()` 和 `SetUInt8()` 来修改附加到该实体的更新数据。
- 例如，更改玩家的 [头衔](../dbc/CharTitles.dbc) 看起来像这样：
    - `player->SetUInt32(PLAYER_CHOSEN_TITLE, TITLE_ID)`

### 对象类型层次结构

现在我们理解了 UpdateData 的结构，我们可以讨论用于定义游戏世界中实体的类型层次结构。大多数开发者应该知道的最重要类型标记为粗体。请注意，核心中使用的并非每个子类在 UpdateData 中都有相应的字段，主要是基本类型有。

- [Object](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Object/Object.h#:~:text=class%20TC_GAME_API%20Object)：已经讨论的所有类型实体的根类
    - [**Item**]()：表示存储在玩家背包、装备槽或银行/公会银行中的物品实例。
        - 包含诸如附魔、随机后缀（猎鹰之、野猪之等）、邮件文本和玩家创建信息等数据。
    - [WorldObject](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Object/Object.h#:~:text=class%20TC_GAME_API%20WorldObject)：表示可以直接生成到世界中并主要包含位置数据的对象。
        - [Corpse](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Corpse/Corpse.h#:~:text=class%20TC_GAME_API)：表示可拾取的死亡生物或可复活的玩家，或它们腐烂后的骨头。
        - [Unit](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Unit/Unit.h#:~:text=class%20TC_GAME_API%20Unit)：表示具有基本属性和战斗能力的对象
            - [**Creature**](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Creature/Creature.h#:~:text=class%20TC_GAME_API%20Creature)：表示世界中所有非玩家单位
                - [TempSummon](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Creature/TemporarySummon.h#:~:text=class%20TC_GAME_API%20TempSummon)：表示游戏中所有类型的临时召唤物和宠物。
                    - 选择临时召唤物应使用什么类的精确逻辑主要在 [Map::SummonCreature](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Object/Object.cpp#:~:text=Map::SummonCreature) 中找到，并且很大程度上取决于 [SummonProperties.dbc](../dbc/SummonProperties) 中找到的数据
                    - [Minion](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Creature/TemporarySummon.h#:~:text=class%20TC_GAME_API%20Minion)：由子类型使用或用于各种 NPC 召唤和伙伴宠物
                        - [Totem](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Totem/Totem.h#:~:text=class%20TC_GAME_API%20Totem)：萨满图腾
                        - [Guardian](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Creature/TemporarySummon.h#:~:text=class%20TC_GAME_API%20Guardian)：子类型、守护宠物或一些 NPC 召唤
                            - [Pet](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Pet/Pet.h#:~:text=class%20TC_GAME_API%20Pet)：猎人/法师/术士宠物
                    - [Puppet](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Creature/TemporarySummon.h#:~:text=class%20TC_GAME_API%20Puppet)：用于由玩家控制的生物，如任务/地下城使用的特殊坐骑（您可以选择的那种坐骑）和一些载具。

            - [**Player**](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Player/Player.h#:~:text=class%20TC_GAME_API%20Player)：表示世界中的玩家角色
        - [**GameObject**](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/GameObject/GameObject.h#:~:text=class%20TC_GAME_API%20GameObject)：表示各种对象类型，如椅子、门、箱子、钓鱼浮标、旗杆等。
            - [Transport](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/Transport/Transport.h#:~:text=class%20TC_GAME_API%20Transport)：船只/飞艇
        - [DynamicObject](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Entities/DynamicObject/DynamicObject.h#:~:text=class%20TC_GAME_API%20DynamicObject)：用于持续的 AoE 法术，如乱射、暴风雪、火焰冲击等。

## 核心法术

法术系统是一个非常复杂的系统，控制 `Objects` 表现的大部分行为，并依赖于 DBC 文件和服务器数据库中的数据。其中最重要的是 [Spell.dbc](../dbc/Spell)。本节不会详细解释整个法术系统，但应该给出所涉及的类以及用于它们的一些最重要阶段和函数的一般概述。

### 法术类型

用于表示法术的最重要核心类型如下：

- [SpellInfo](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Spells/SpellInfo.h#:~:text=class%20TC_GAME_API%20SpellInfo)：表示法术**类型**的静态_模板_。例如，包含定义像 `Firebolt` 这样的法术如何行为的所有字段，但不绑定到世界中的任何特定法术施放。这（大部分）是 [Spell.dbc](../dbc/Spell) 中条目的内存表示。

- [Spell](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Spells/Spell.h#:~:text=class%20TC_GAME_API%20Spell)：表示从开始到结束的单个法术施放
    - 例如，当施放火球术时，`Spell` 对象在 Unit 开始施法的那一刻创建，并在法术投射物击中目标时销毁。

- [Aura](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Spells/Auras/SpellAuras.h#:~:text=class%20TC_GAME_API%20Aura)：持续光环（增益/减益）的 `Spell` 等效物，表示法术施放的持续形式。
    - 尽管其名称，光环指的是**所有**类型的可见和不可见的持续效果、增益和减益，而不仅仅是像 _虔诚光环_ 这样的适当光环，尽管那也是一种光环。

- [AuraApplication](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Spells/Auras/SpellAuras.h#:~:text=class%20TC_GAME_API%20AuraApplication)：表示 `Aura` 在单个目标上的应用。一些光环，如 AoE 光环，有多个目标，AuraApplication 表示该光环在特定 `Unit` 上的应用。

- [AuraEffect](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Spells/Auras/SpellAuraEffects.h#:~:text=class%20TC_GAME_API%20AuraEffect)：表示单个 `Aura` 上激活的各种效果，如周期性伤害效果或属性减益。单个 `Aura` 可以有多个 `AuraEffects` 附加到它。
    - 注意 AuraEffects 属于 `Aura` 实例，并非对单个 `AuraApplications` 是唯一的。