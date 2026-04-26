---
layout: default
title: 界面文件
nav_order: 3
---

# 界面文件

界面文件通常在 `locale` MPQ 中的 `Interface` 和 `AddOn` 目录中找到（在 MPQ 文件内部），通常被模组开发者用来为游戏创建自定义界面，类似于玩家插件的工作方式。

界面文件有三大类：

1. **GlueXML**：在主菜单、角色选择和角色创建菜单中显示的界面文件。

2. **FrameXML**：进入世界后在游戏中显示的界面文件（动作按钮、任务框架、天赋框架等）。

3. **AddOns**：包含 FrameXML UI 的内部暴雪插件，不要与游戏文件夹中用于玩家插件的 `Interface/AddOns` 目录混淆。

## 加载界面文件

**GlueXML** 文件在游戏启动时加载，而 **FrameXML** 和 **AddOns** 在玩家登录游戏或运行 `/reload` 聊天命令时加载。

游戏通过使用 `.toc` 文件加载这些文件，这是一个简单的文件，包含游戏应该加载的 Lua 和 XML 文件名。向游戏添加自定义界面文件就像将它们添加到其中一个 Interface 目录并将该文件名写入相应类别的 `.toc` 文件一样简单。

`.toc` 文件本身在启动时读取，对它们的更改需要重新启动客户端才能生效。

## GlueXML

GlueXML 文件放在 `Interface/GlueXML` 目录中，并使用 .toc 文件 `Interface/GlueXML/GlueXML.toc`。最重要的 GlueXML 文件是：

- `AccountLogin.lua` / `AccountLogin.xml`：定义登录屏幕。
- `CharaterSelect.lua` / `CharacterSelect.xml`：定义角色选择屏幕
- `CharacterCreate.lua` / `CharacterCreate.xml`：定义角色创建屏幕
- `RealmList.lua` / `RealmList.xml`：定义服务器列表框
- `GlueStrings.lua` / `GlueStrings.xml`：定义在其他"Glue"界面中找到的各种文本字段。

<img class="mi ili" src="https://i.imgur.com/HdVRxOI.png">

## FrameXML

FrameXML 文件放在 `Interface/FrameXML` 目录中，并使用 .toc 文件 `Interface/FrameXML/FrameXML.toc`。

FrameXML 界面文件太多，无法一一介绍，但通常找到您要找的东西并不太困难，除了少数情况下 FrameXML 实际上是从 `AddOn` 目录加载的，所以同时关注两者很重要。

<img class="mi ili" src="https://i.imgur.com/Q3VdMfS.png">

## AddOns

内部插件放在 `Interface/AddOns` 目录中。在这个目录内部有额外的目录，它们都包含自己的 `.toc` 文件，其工作方式与玩家插件相同。

<img class="mi ili" src="https://i.imgur.com/OTNnFt8.png">

## 原生函数

内部暴雪界面的许多部分实际上不是在 Lua 或 XML 文件中定义的，而是客户端可执行文件中的内部函数。

这意味着并非所有客户端界面部分都可以轻松替换，因为其中一些的实现大部分是机器代码，有时需要像 `函数覆盖` 这样的技术，或者在非常糟糕的情况下，重写整个界面以支持编辑。

## 函数覆盖

当 `.toc` 文件中的文件被游戏加载时，所有未标记为 `local` 的变量和函数最终都会进入一个全局命名空间，所有在它们之后定义的文件都可以访问，但也可以覆盖。

例如，如果文件 `lua_a.lua` 包含以下代码：

```lua
-- lua_a.lua
function my_function_a()
    print("Hello World")
end

function main_function()
    my_function_a()
end
```

在它之后加载的另一个文件 `lua_b.lua` 可以通过简单地再次定义函数来**覆盖** `my_function_a()` 的实现：

```lua
-- lua_b.lua

-- 像这样存储旧函数是一种常见的方法，允许在需要时调用它
local old_my_function_a = my_function_a
function my_function_a()
    print("Overwrote the old function, now calling it:")
    old_my_function_a()
end
```

这个更改也会应用于之前加载的文件，所以如果我们调用 `lua_a.lua` 中定义的 `main_function`，它仍然会调用我们在 `lua_b.lua` 中覆盖的函数。

这种方法也适用于在客户端可执行文件中定义的_原生函数_，这有时允许我们修改通常不可访问的客户端界面部分。