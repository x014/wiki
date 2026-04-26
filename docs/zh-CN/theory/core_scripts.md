---
layout: default
title: 核心脚本
nav_order: 9
---

# 核心脚本

脚本用于为特定法术、生物、副本或命令实现特殊行为，其中核心无法依赖适用于大型实体组的通用行为，例如具有高度特殊行为的法术或一小组法术，这些行为是其他法术所没有的。

核心中的所有脚本都可以在核心仓库的 [scripts](https://github.com/TrinityCore/TrinityCore/tree/3.3.5/src/server/scripts) 目录中找到。在这里，脚本分为一些通用类别，它们都有大致相同的格式。

## 脚本加载

每个脚本类别都包含一个特殊的_加载器_文件，通常格式为 `<x>_script_loader.cpp`。例如：
- [battlefield_script_loader.cpp](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/scripts/Battlefield/battlefield_script_loader.cpp)
- [cs_script_loader.cpp](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/scripts/Commands/cs_script_loader.cpp)
- [**custom_script_loader.cpp**](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/scripts/Custom/custom_script_loader.cpp)
- [eastern_kingdoms_script_loader.cpp](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/scripts/EasternKingdoms/eastern_kingdoms_script_loader.cpp)
- [spell_script_loader.cpp](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/scripts/Spells/spell_script_loader.cpp)

这些文件都包含一个名为 `AddXScripts` 的实现函数，其唯一目的是初始化当前文件夹中的所有其他脚本文件。这个函数本身从核心内部的自动生成文件中调用，具体取决于在构建设置中定义了哪些脚本要编译。

当添加具有自己初始化函数的新脚本文件时，**必须**将其函数声明添加到相应的 `script_loader` 文件中，并且**必须**在脚本加载器函数中**调用**该函数。不这样做意味着添加的脚本不会加载到核心中。

## 脚本结构

大多数脚本由包含**事件处理程序**和**虚方法**的类组成，旨在由 `scripts` 文件夹中的特定脚本子类扩展和实现。

事件处理程序在脚本的 `Register` 方法中注册，并且可以在同一个脚本中支持多个处理程序，而**虚方法**旨在由脚本子类实现一次。下面将提供这方面的基本示例。

## 案例研究：法术脚本

法术脚本是继承自 [SpellScript](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Spells/SpellScript.h#:~:text=class%20TC_GAME_API%20SpellScript) 类的类。
- 示例虚方法：
    - [_SpellScript::Register](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Spells/SpellScript.h#:~:class%20TC_GAME_API%20virtual%20void%20Register)：用于注册事件处理程序
    - [_SpellScript::Validate](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Spells/SpellScript.h#:~:text=virtual%20bool%20Validate)：用于确保与法术相关的 dbc/数据库是正确的

- 示例事件处理程序：
    - [_SpellScript::BeforeCast](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Spells/SpellScript.h#:~:text=Hooklist%3CCastHandler%3E%20BeforeCast)
    - [_SpellScript::OnCast](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Spells/SpellScript.h#:~:text=Hooklist%3CCastHandler%3E%20OnCast)
    - [_SpelScript::AfterCast](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Spells/SpellScript.h#:~:text=Hooklist%3CCastHandler%3E%20AfterCast)

例如，以下是一个基本法术脚本类的实现

```c++
#include "SpellScript.h"
#include <iostream>

class my_spell_script: public SpellScript
{
    // 普通方法，不自行注册到任何东西
    void on_cast()
    {
        std::cout << "Hello world from my_spell_script\n";
    }

    // 虚函数覆盖
    void Register() override
    {
        // 注册 on_cast 作为事件处理程序
        OnCast += SpellCastFn(my_spell_cript::on_cast);
    }
}

// 注册函数（必须从脚本类别的脚本加载器中手动调用！）
void AddSC_my_spell_scripts()
{
    RegisterSpellScript(my_spell_script);
}
```

要将特定法术 ID 与 SpellScript 绑定，我们使用服务器世界数据库表 [spell_script_names](https://trinitycore.info/en/database/335/world/spell_script_names)，其中该表中的 `ScriptName` 列映射到我们在 `RegisterSpellScript` 函数中注册的类名。这允许核心轻松地将同一个法术脚本绑定到多个法术而无需重新编译。

## 其他脚本类型

其他脚本类型有时与法术脚本类似，如光环脚本，而其他类型如生物脚本有时是事件处理程序的嵌套类，以便在如何注册行为方面有更多控制。通常，查看几个示例就足以理解如何为新实体实现它们。