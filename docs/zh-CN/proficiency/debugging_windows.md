---
layout: default
title: Windows 调试
nav_order: 5
---

# Windows 调试

调试是一种强大的方法，可以在程序运行时确切地了解它正在做什么。

_调试器_是一种程序，用于控制另一个程序，以查看它正在做什么以及其内存中的数据是什么。在 WoW 开发中，我们使用的调试器通常是 _Visual Studio_，我们调试的可执行文件通常是 _worldserver_，但任何程序都可以附加到调试器。

WoW 服务器是用 C++ 编写的，为了使调试器在实践中有用，通常需要对 C++ 有基本的了解。初学者仍然可能会发现浏览本节的一些价值，以了解核心开发者在谈论"调试服务器"时的实际含义。

## 编译调试版本

为了让我们的调试器做任何有用的事情，我们需要在 **Debug** 模式下编译 worldserver。这会使服务器显著变慢，永远不应该在生产服务器上使用。

### 整合包

如果您使用整合包，您无法在调试模式下重新编译程序。为此，您需要从源代码构建核心。

### TrinityCore/AzerothCore

在 Debug 模式下构建非常简单，只需在 Visual Studio 中打开项目并更改构建类型，然后重新编译。您的新核心文件夹应该构建到与以前构建相同的基础文件夹中，但进入 `Debug` 而不是 `RelWithDebInfo` 或 `Release`。您可以从以前的构建中复制地图/DBC/.conf/MySQL/libcrypto 文件。

<img class="mi ili" src="https://i.imgur.com/wXu09Jo.png">

### TSWoW

在调试模式下构建核心可以通过[交互式构建提示符](https://tswow.github.io/tswow-wiki/installation/compiling)输入 `build trinitycore-debug` 来完成。

<img class="img_prompt" src="https://i.imgur.com/wCGLMFj.png">

<img class="img_prompt" src="https://i.imgur.com/5bUBo7f.png">

然后，要使您的 tswow 安装使用调试二进制文件，在 `tswow-install/node.conf` 中将 `Default.BuildType` 更改为 `Debug`。

<img class="img_prompt" src="https://i.imgur.com/6LJpAPN.png">

最后，如果使用 C++ 实时脚本，请确保从主脚本重新构建一次（`build scripts`），然后启动服务器。

<img class="img_prompt" src="https://i.imgur.com/ySR1IDo.png">

<img class="img_prompt" src="https://i.imgur.com/oLniYPc.png">

## 配置调试

通常，现代核心内置了"冻结检测器"，如果服务器卡住超过 60 秒，它会启动并使服务器崩溃。

调试时，我们可能会故意导致服务器停止超过该时间，因此在开始之前最好在配置文件中禁用此功能。

对于大多数现代核心，这是通过在 `worldserver.conf` 中将 `MaxCoreStuckTime` 设置为 `0` 来完成的（确保对 **Debug** 文件夹中的 `worldserver.conf` 执行此操作！）

<img class="img_prompt" src="https://i.imgur.com/nmrAYX4.png">

## 附加调试器

首先，我们以通常为核心启动的方式启动 worldserver 的调试版本。在这里，我们应该仔细检查我们确实在运行核心的 Debug 构建：

<img class="mi ili" src="https://i.imgur.com/UqOOZkX.png">

然后，我们应该打开核心的 Visual Studio 项目。

<img class="mi ili" src="https://i.imgur.com/p4MGR0C.png">

然后，我们导航到"调试"菜单窗口并选择 `Attach to Process`。

<img class="mi ili" src="https://i.imgur.com/xCHMMcX.png">

这应该会弹出如下对话框，我们可以搜索 `worldserver` 以轻松找到我们的进程，然后点击"Attach"来附加调试器。

<img class="mi ili" src="https://i.imgur.com/cnQMPOU.png">

附加后，Visual Studio 窗口的布局应该略有变化，显示以下信息：

1. 进程当前使用的内存量

2. "Call Stack"窗口（它应该是空的）

3. 如果调用堆栈窗口未显示，您可能需要点击这个小按钮

<img class="mi ili" src="https://i.imgur.com/PmRTi8b.png">

## 断点

所以，我们已经将调试器附加到一个进程，... 什么都没发生？

默认情况下，调试器不会对它附加的进程做任何事情，会允许它像以前一样正常执行。要实际使程序停止，我们需要使用**断点**。

断点是我们可以应用到代码中我们希望调试器停止程序执行的个别行的小切换。在 Visual Studio 中，我们可以通过点击代码行左侧的侧边栏轻松添加断点：

<img class="mi ili" src="https://i.imgur.com/Cdz3Pih.png">

当我们点击它时，应该会出现一个小红圈。我们现在已经指示调试器在到达这一点时停止程序执行。我们停止的行恰好是当玩家获得等级时触发的内部代码。

让我们进入游戏并尝试升级，看看是否能激活调试器。

<img class="mi ili" src="https://i.imgur.com/0FyOWNN.png">

如果一切顺利，当您输入此命令时，游戏中应该没有任何反应，就好像服务器崩溃了一样。相反，Visual Studio 窗口可能会弹出（如果没有，您可能需要手动将其调出），并且一些东西应该已经可见地改变：

1. 我们的断点现在显示一个小箭头。这意味着调试器现在卡在程序的这一点，这就是游戏不再响应的原因。

2. 我们的调用堆栈窗口应该包含多行文本。这是函数调用层次结构的概述，指向我们停止程序的位置，这与我们在之前的[崩溃日志](./crashlogs)教程中讨论的调用堆栈相同。

<img class="mi ili" src="https://i.imgur.com/KTTZNd5.png">

### 断点控制

仅仅停止可执行文件本身并不是太有用，我们想要的是一种方法来从当前位置小心地控制程序的执行，以确切地看到计算是如何进行的。我们可以使用的基本控件是：

1. 继续 - 这会将程序的执行恢复到正常状态，直到另一个断点被命中。当我们现在完成调试或想要跳转到另一个断点时，我们会按这个。

2. 步入 - 如果我们当前选择了带有函数调用的行，将调用该函数并将调试器移动到其中。

3. 步过 - 执行当前行并移动到下一行，而不"步入"我们经过的任何函数调用。

4. 步出 - 恢复执行并在退出当前函数后再次停止调试器。

<img class="mi ili" src="https://i.imgur.com/KoRh12U.png">

让我们按"步过"（3）并将光标移动到函数体中：

<img class="mi ili" src="https://i.imgur.com/JKsX8IA.png">

### 检查变量

当我们使用调试器暂停程序执行时，我们可以通过悬停局部变量、全局变量和类字段来检查程序的当前状态，以查看它们的值。

在这里，我们检查 GiveLevel 函数接受的"level"参数。由于我们从 1 级开始并升级到 2 级，我们可以看到这个函数的参数是"2"。

<img class="mi ili" src="https://i.imgur.com/CK3dN2f.png">

我们还可以检查当前程序中的其他变量，如"oldLevel"。当我们这样做时，我们可能会得到一个奇怪的惊喜：

<img class="mi ili" src="https://i.imgur.com/OMi2Jpp.png">

为什么程序认为我们的"旧等级"是 204？

这个奇怪的现象将教我们关于调试器和 C++ 工作方式的重要知识。

当我们在代码行上停止调试器时，程序已在_即将执行_该行之前停止，这意味着"oldLevel"变量尚未初始化。

在 C++ 中，未初始化的内存可以包含几乎任何东西，数字 204 只是对我们来说没有意义的任意垃圾。

如果我们将调试器再向前移动一步，我们将获得角色的正确当前等级：

<img class="mi ili" src="https://i.imgur.com/Sg5GybN.png">

## 检查调用堆栈

调试还可以帮助我们理解程序中不同函数相互调用的顺序。在 Visual Studio 中，我们可以点击调用堆栈窗口中的各种行，以带我们到之前调用我们当前所在函数的函数。

如果我们点击调用堆栈窗口中从上数第二行，我们应该被带到 `cs_character.cpp` 内部的一行，悬停在我们之前所在的 `GiveLevel` 函数调用的正下方。

_注意：当遍历调用堆栈时，Visual Studio 会突出显示当前函数调用**正下方**的行。这一开始可能有点令人困惑_

<img class="mi ili" src="https://i.imgur.com/hzbWSDn.png">

这允许我们检查更多变量，这些变量进入了当前函数最终被调用的方式。如果我们在调用堆栈窗口中继续向下滚动，我们甚至可以回到程序的主函数。

<img class="mi ili" src="https://i.imgur.com/zVVg3Lw.png">

### 恢复执行

当我们完成时，我们可以点击绿色的"Continue"按钮，应该看到游戏突然响应并升级我们的角色。

_注意：如果您忘记关闭冻结检测器，游戏可能会在此时崩溃。_

_注意：如果您在调试会话中花费了很长时间，游戏可能会将您登出_

<img class="mi ili" src="https://i.imgur.com/Qc130p8.png">

<img class="mi ili" src="https://i.imgur.com/ebqMfbC.png">

## 调试崩溃

通过附加调试器，我们还可以使它在未处理的异常或崩溃信号时停止执行，以查看游戏崩溃时到底发生了什么。这种行为在 Visual Studio 中对于大多数类型的异常和崩溃默认是启用的，但我们仍然可以在 `Exception Settings` 窗口中查看我们的设置：

<img class="mi ili" src="https://i.imgur.com/MBNL26n.png">

当游戏遇到崩溃时，代码窗口可能看起来如下，与我们在断点上暂停时的唯一区别是通常有一个小框，详细说明发生的确切异常，但否则我们可以像以前一样检查变量和调用堆栈。

_这次崩溃是我故意造成的，只是在游戏内存中乱打乱撞，所以尝试分析它没有意义_

<img class="mi ili" src="https://i.imgur.com/v1wiIg3.png">

## 高级断点

在前面的部分中，我们学习了如何使用基本断点在玩家获得等级时停止 worldserver 的执行。

对于更复杂的场景，我们可能希望对断点应该何时以及如何激活有更多控制，我们可以_右键单击_左侧边栏，而不是左键单击，以调出_高级断点_菜单。这些按顺序是：

- 条件断点：允许我们输入一个表达式，决定断点在被踩到时是否应该激活的断点。

- 跟踪点：一种断点，它会在调试控制台中打印消息，而不是停止程序。

- 临时断点：只会停止程序一次，然后自动删除自己的断点。

- 依赖断点：一种断点，可以同时表现为上述多种类型的断点，并提供一些更高级的配置。

<img class="mi ili" src="https://i.imgur.com/55lSU3z.png">

### 条件断点

如果我们选择与之前相同的行，而是插入一个_条件断点_，应该会出现以下窗口。

<img class="mi ili" src="https://i.imgur.com/5fp5M5z.png">

这允许我们输入一个有效的 C++ 表达式，我们可以让断点依赖于程序中变量的值。让我们设置断点只在新等级设置为 5 时触发。

一旦我们完成输入我们想要检查的表达式，我们可以关闭断点设置窗口。

<img class="mi ili" src="https://i.imgur.com/pjMQO6K.png">

现在，我们可以在游戏中使用 `.levelup 1` 命令继续升级我们的角色，应该看到程序只在玩家即将达到 5 级时才真正停止。

<img class="mi ili" src ="https://i.imgur.com/s30JFWO.png">

条件断点有时是重新编译核心的一个很好的替代方案，当我们需要检查非常特定的事情时，但它们仍然有其局限性。例如，在我们的表达式中调用函数是不允许的，即使它们是 const 的，有时需要重新编译，以便我们可以编写只直接检查变量的检查。

<img class="mi ili" src ="https://i.imgur.com/J9IrsJG.png">

### 跟踪点

跟踪点是一种断点，它打印消息而不是停止执行。创建它们与条件断点一样简单，我们只需右键单击左侧边栏，在我们通常创建断点的地方，就会弹出以下菜单

<img class="mi ili" src="https://i.imgur.com/uC2mUxj.png">

在这里，我们可以输入任何消息，并在花括号 `{}` 中包含我们想要打印的任何变量。

<img class="mi ili" src="https://i.imgur.com/GdxYXV5.png">

现在，如果我们再次运行 `.levelup 1` 命令，我们应该看到游戏不再停止。相反，我们可以打开调试器的 `Output` 窗口，应该看到我们之前指定的消息：

<img class="mi ili" src="https://i.imgur.com/BmF77RS.png">

跟踪点是另一个很好的替代方案，可以重新编译以在源代码本身中插入日志语句，但与条件断点有类似的局限性，因为它们不能调用函数。