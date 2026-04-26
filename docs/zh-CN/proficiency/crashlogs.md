---
layout: default
title: 服务器崩溃日志
nav_order: 4
---

# 服务器崩溃日志

所以您终于将那个复杂的补丁整合到服务器中，您点击批处理文件启动 worldserver，立即看到以下消息：

```
Process error code 3221225477
```

服务器崩溃了。现在怎么办？

如果服务器自己的崩溃处理程序被正确调用，它应该在 `worldserver.exe` 所在的文件夹中生成一个名为 `Crashes` 的文件夹，其中包含两个文件。文件名应该包含崩溃发生时的时间戳，一个 `.txt` 文件和一个 `.dmp` 文件。

_TSWoW 用户注意：此 'Crashes' 目录存储在您的 TSWoW 安装根目录中。_

## 将这些文件发送给开发者

如果您安装了别人的脚本并且您自己不精通 C++ 源代码，将这些文件传递给能够阅读它们的人可能是明智的。

如果可能，最好以 **debug 模式**编译服务器，以使这些文件尽可能有用。有时 **RelWithDebInfo** 就足够了，但特别是对于 `.dmp` 文件，debug 模式会给开发者提供更有趣的信息来查看。

## 崩溃文件：文本文件

文本文件将包含几个不同的部分，但我们实际上只关心其中一个。那就是以以下文本开头的部分：

```
Call stack:
```

这就是所谓的"堆栈跟踪"或"调用堆栈"。它是地址列表，表示服务器崩溃时正在执行的函数层次结构。

例如，让我们假设在名为 `my_program.cpp` 的文件中有以下程序：

```c++
void inner_function()
{
    // some code here causing a crash
    throw std::runtime_error("Let's crash the program");
}

void outer_function()
{
    inner_function();
}

// program entrypoint
int main()
{
    outer_function();
}
```

如果我们假设这个程序中还有某种神奇的"崩溃处理程序"，我们可能会得到如下调用堆栈：

```
Call stack:
Address           Frame             Function              SourceFile
00007FFA2B320B1F  00000036BDB3AD70  void inner_function   my_program.cpp line 4
00007FFA2B320AEA  00000036BDB3ADC0  void outer_function   my_program.cpp line 8
00007FFA2B320AA4  00000036BDB3ADF0  int main              my_program.cpp line 14
*
```

我们感兴趣的列是"Function"和"SourceFile"列。我们可以看到我们处于一个程序状态，其中"main"函数调用了"outer_function"，后者又调用了"inner_function"，我们甚至得到了程序崩溃的源代码中的确切行。对于这个简单的程序，这只是告诉我们显而易见的事情，但对于我们不知道为什么崩溃的大型程序来说，这非常有用。

让我们看一个真实的例子：[链接](./real_crashlog.txt)

这比我们简单的例子要混乱得多，许多函数名称似乎没有任何意义。

我们可以首先查看 `SourceFile` 列。您会注意到前几行指向某个名为 `xmemory` 的文件。这是 Microsoft STL 的内部头文件，不是我们代码的一部分。这些文件不太可能有问题，所以我们要找的是实际指向我们拥有的文件的第一行。

我们在第六行找到了这个：

```
D:\dev\wow\tswow-maintenance\tswow\cores\TrinityCore\src\server\game\Entities\Object\Object.h line 354
```

这指向我们模拟器代码中的 `Object.h`，这是一个非常常见的文件，因为它处理游戏中各种实体的根类。它指定的函数是 `WorldObject::SetName`，如果我们打开模拟器并查看此函数，我们将得到以下内容：

```c++
void SetName(std::string const& newname) { m_name = newname; }
```

这是一个非常简单的函数，除非我们用 C++ 做了非常糟糕的事情，否则不会出什么问题。导致此类函数崩溃的**一个**常见原因是，如果我们试图设置名称的对象不存在。

如果我们查看脚本中调用此函数的（虚构）代码，我们可能有这样的东西：

```c++
Player* player = some_valid_player(...);
player->GetSelection()->SetName("Current Selection");
```

这是有问题的代码，因为玩家并不总是有选中的单位。导致我们服务器崩溃的原因可能是玩家在没有选择的情况下尝试运行此重命名方案，因此程序在尝试设置不存在的对象的名称时崩溃。为了完整起见，不会崩溃的修复代码如下所示：

```c++
Player* player = some_valid_player(...);
if(Unit* unit = player->GetSelection())
{
    unit->SetName("Current Selection");
}
else
{
    // handle case where unit doesn't exist
}
```

## "转储"文件

待办
