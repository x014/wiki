---
layout: default
title: 你的第一个 C++ 脚本（第二部分）（未完成）- 脚本框架
nav_order: 8
---

# 你的第一个 C++ 脚本（第二部分）（未完成）- 脚本框架

到目前为止我们已经完成的工作：

* 创建了世界脚本文件
* 创建了 Timescale 代码（.cpp）文件
* 创建了 Timescale 头文件（.h）
* 通过 CMake 重新生成了 Visual Studio 项目
* 在 Visual Studio 中清理了项目

现在我们需要在时间尺度脚本中添加基本的脚本样板代码，编辑世界脚本列表文件，并准备实际的 Timescale 代码以便进行处理。

## 编辑 `scripts_world\World\timescale_script_loader.cpp`

在 Visual Studio 中，打开我们之前创建的 `timescale_script_loader.cpp` 文件。将以下代码复制粘贴到其中，然后阅读我写的注释。注释是以 `//` 开头的行：

```c++
#include "ScriptMgr.h"
#include "Define.h"
#include "SharedDefines.h"
// .. 更多包含

//This must be unique. A class contains our functions and data
//And it is spawned by the world_script_loader.cpp file
class fyty_timescale_script_loader_class : public WorldScript
{

public:

	//The type of script must be the same as the unique class name we declared above.
	//When the script file is created at runtime, it will have the name that we set inside the quotation marks.
	//Make sure it is also unique.
    fyty_timescale_script_loader_class() : WorldScript("fyty_timescale_loader_script") {}

	//This is called every tick by the World thread.
	//Never put anything intensive here. If you need something to be constantly processed, use another thread. Which is what we will do.
	//As the WorldUpdate thread runs on a single core, and the tick (by default) should take around a millisecond.
    void OnUpdate(uint32 diff) override
    {

        //todo: Tell the game to send our time data to all the players

    }

	//This is called when the server is starting up.
	//We will use this event to call our Timescale.cpp code, which will load any saved Timescale data
	//Or create it, if it doesn't exist
    void OnStartup() override
    {

        //todo: Load the saved time data, or create it if none exists

    }

	//This is called when the server is shutting down, and is terminating the game logic.
	//We will use this event to call our Timescape.cpp code, which saves the current Timescale data.
    void OnShutdown() override
    {
        
        //todo: Save the current time data, which will then be loaded the next time the server starts

    }

};

//This is the function that we will add to scripts_world\World\world_script_loader.cpp
//So our code will actually be processed
void AddSC_fyty_timescale_loader_script()
{

	//Use the same name as the class we declared at the beginning of our code
    new fyty_timescale_script_loader_class();

}
```

## 编辑 `scripts_world\World\world_script_loader.cpp`

默认情况下，该文件的代码如下所示：

```c++
#include "World.h"

// This is where scripts' loading functions should be declared:
// world
void AddSC_areatrigger_scripts();
void AddSC_emerald_dragons();
void AddSC_go_scripts();
void AddSC_npc_guard();
void AddSC_item_scripts();
void AddSC_npc_professions();
void AddSC_npc_innkeeper();
void AddSC_npcs_special();
void AddSC_achievement_scripts();
void AddSC_action_ip_logger();
void AddSC_duel_reset();
void AddSC_xp_boost();
// player
void AddSC_chat_log();
void AddSC_action_ip_logger();
//Custom

// The name of this function should match:
// void Add${NameOfDirectory}Scripts()
void AddWorldScripts()
{
    AddSC_areatrigger_scripts();
    AddSC_emerald_dragons();
    AddSC_go_scripts();
    AddSC_npc_guard();
    AddSC_item_scripts();
    AddSC_npc_professions();
    AddSC_npc_innkeeper();
    AddSC_npcs_special();
    AddSC_achievement_scripts();
    AddSC_chat_log(); // location: scripts\World\chat_log.cpp

    // FIXME: This should be moved in a script validation hook.
    // To avoid duplicate code, we check once /*ONLY*/ if logging is permitted or not.
    if (sWorld->getBoolConfig(CONFIG_IP_BASED_ACTION_LOGGING))
        AddSC_action_ip_logger(); // location: scripts\World\action_ip_logger.cpp
    AddSC_duel_reset();
    if (sWorld->getIntConfig(CONFIG_XP_BOOST_DAYMASK) != 0)
        AddSC_xp_boost();
}
```

不要担心它的作用，我们只需要做两件事：
* 在文件开头定义与我们 `timescale_loader_script.cpp` 中的函数 `AddSC_fyty_timescale_loader_script()` 相同的函数，返回类型为 `void`
    - `void` 表示以下函数在运行完成后不返回值。
* 只需在 `AddWorldScripts()` 块内添加函数调用
    - 为了保持组织有序，我喜欢用注释标记我的编辑。
* 使用上述默认代码，现在看起来如下所示：

```c++
#include "World.h"

// This is where scripts' loading functions should be declared:
// world
void AddSC_areatrigger_scripts();
void AddSC_emerald_dragons();
void AddSC_go_scripts();
void AddSC_npc_guard();
void AddSC_item_scripts();
void AddSC_npc_professions();
void AddSC_npc_innkeeper();
void AddSC_npcs_special();
void AddSC_achievement_scripts();
void AddSC_action_ip_logger();
void AddSC_duel_reset();
void AddSC_xp_boost();
// player
void AddSC_chat_log();
void AddSC_action_ip_logger();
//Custom
//FyTy
void AddSC_fyty_timescale_loader_script();

// The name of this function should match:
// void Add${NameOfDirectory}Scripts()
void AddWorldScripts()
{
    AddSC_areatrigger_scripts();
    AddSC_emerald_dragons();
    AddSC_go_scripts();
    AddSC_npc_guard();
    AddSC_item_scripts();
    AddSC_npc_professions();
    AddSC_npc_innkeeper();
    AddSC_npcs_special();
    AddSC_achievement_scripts();
    AddSC_chat_log(); // location: scripts\World\chat_log.cpp

    AddSC_fyty_timescale_loader_script();

    // FIXME: This should be moved in a script validation hook.
    // To avoid duplicate code, we check once /*ONLY*/ if logging is permitted or not.
    if (sWorld->getBoolConfig(CONFIG_IP_BASED_ACTION_LOGGING))
        AddSC_action_ip_logger(); // location: scripts\World\action_ip_logger.cpp
    AddSC_duel_reset();
    if (sWorld->getIntConfig(CONFIG_XP_BOOST_DAYMASK) != 0)
        AddSC_xp_boost();
}
```