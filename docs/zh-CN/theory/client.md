---
layout: default
title: 客户端
nav_order: 10
---

# 客户端

本节将解释客户端中的各种基础级组件，重点关注其中可以找到的文件夹结构和文件。

## 布局

客户端包含模组开发者应该了解的各种不同的文件夹和文件格式

- Libraries：wow.exe 使用的代码扩展和外部代码库

- Cache：服务器发送并临时存储的生物/物品/任务/其他信息

- WTF：选项和插件保存数据

- Data：游戏资源、3D 模型、贴图、音乐、客户端数据库 (DBC)。

<img src="https://i.imgur.com/dDknje3.png">

## 库 (DLLs)

DLL 文件是可执行程序 (.exes) 可以动态加载以获得额外功能的特殊"代码库"。

<img src="https://i.imgur.com/XGHxUwN.png">

### d3d9.dll

通常，模组开发者不会自己更改这些文件中的任何内容，因为它们由编译后的二进制代码组成，大多数人通常很难阅读。一个常见的例外是 `d3d9.dll`。这是 DirectX9 的库文件，它是为游戏提供**图形**的库。像 `ReShade` 或 `d912pxy` 这样的程序会用它们自己的文件替换此文件，以支持在 DirectX12 下运行和添加自定义着色器等功能。

<img src="https://i.imgur.com/vXRpLNy.png">

模组开发者可能还感兴趣的是破解客户端本身以加载自己的自定义库，以便通过'钩子'或'绕道'轻松将自己的代码注入客户端。

<img src="https://i.imgur.com/vqfauhU.png">

## 缓存

缓存是一个临时存储服务器端数据以减轻网络负载的文件夹，例如生物、物品、任务和其他一些东西。

<img src="https://i.imgur.com/sH9aDB7.png">

当客户端登录游戏并看到任何这些东西时，它会首先检查是否在自己的缓存中识别它们，如果不识别，则要求服务器告知这些基本属性，如属性和名称。

<img src="https://i.imgur.com/roAZi1V.png">

### 脏缓存

在官方服务器上玩游戏时，缓存很少导致任何问题，因为生物名称和物品属性很少在适当的补丁之外更改。

然而，对于模组开发者来说，缓存可能会导致很多问题，因为我们经常大量更改服务器端数据来尝试事物或因为我们改变了主意。

因此，在主动编辑游戏时始终建议**删除缓存**，这将强制客户端始终向服务器询问**所有**临时数据。

<img src="https://i.imgur.com/WY2uMcW.png">

保持缓存干净的另一个选择是使用[编辑过的 wow.exe](https://model-changing.net/index.php?app=downloads&module=downloads&controller=view&id=9)，它从一开始就不加载缓存。

## WTF / Config

`WTF` 文件夹包含文本文件，其中包含可以在客户端中设置的所有选项，如图形/声音/界面设置和键绑定。它还包含玩家宏的保存数据和插件保存数据。

<img src="https://i.imgur.com/me7jERR.png">

## Data

`Data` 文件夹包含 `MPQ` 文件，这是一种 zip 存档类型，包含所有客户端资源、持久数据库表和界面文件。

`Data` 文件夹本身分为_根_文件夹和_语言环境_文件夹。语言环境文件夹的名称因您拥有的游戏本地化版本而异，但对于英语客户端通常称为 `enUS` 或 `enGB`。

<img src="https://i.imgur.com/eAIUwwk.png">

### MPQ 文件

MPQ 文件类似于大型 zip 文件，用于在较旧的暴雪游戏中包含资源数据。

MPQ 文件和普通 zip 文件之间有两个重要区别，**列表文件**和**文件覆盖**。

#### 列表文件

MPQ 文件不像大多数文件系统和存档格式那样将文件名映射到文件，而是将文件名**哈希**映射到文件。哈希是一种无法逆转的单向加密，但相同的输入总是产生相同的输出。

例如，文件名 `DBFilesClient\\Spell.dbc` 可能映射到（虚构的）哈希 `9128392831`。每次我们将名称 `DBFilesClient\\Spell.dbc` 输入哈希函数，我们**总是**会得到 `9128392831`。

当客户端向 MPQ 存档请求文件时，它们通过用于创建存档的相同哈希函数运行它正在查找的文件名，然后只需查找哈希就能找到它要找的文件。

MPQ 文件还包含所谓的"列表文件"，它只是一个文本文件，包含一堆应该在存档中存在哈希的文件名。这些列表文件是 `MPQEditor` 等编辑器能够打开 MPQ 存档并用真实名称呈现文件和文件夹的原因，尽管它们实际上并没有自己存储该数据，我们只是搜索我们可以从列表文件生成的所有哈希。

<img src="https://i.imgur.com/lvCWQm5.png">

一些模组开发者选择通过删除此列表文件来"保护"或"加密"他们的 MPQ 存档，游戏本身不需要它，因为它有自己的内部文件名集合，它已经知道如何加密。

当 MPQ 存档删除了其列表文件时，MPQEditor 等编辑器无法知道其中实际包含什么文件名，因为存档中没有文件名，只有哈希。

<img src="https://i.imgur.com/QO8Tu9Z.png">

#### 文件覆盖

MPQ 文件的另一个重要功能是客户端能够打开包含相同哈希文件的多个存档，并根据 MPQ 存档优先级高于其他存档的内部"优先级列表"来决定实际加载哪个文件。

不幸的是，对于模组开发者来说，此优先级列表**因本地化而异**。

加载顺序如下（数字越大意味着优先级越高）：

**俄语/中文客户端（可能还有其他）**

_（非补丁文件的顺序可能在这里是错误的，但补丁存档的顺序是正确的）_

1. "Base" 非补丁文件
2. "Base" 数字补丁文件（按顺序 patch-1.MPQ 到 patch-9.MPQ）
3. "Base" 字母补丁文件（按顺序 patch-A.MPQ 到 patch-Z.MPQ）
4. "Locale" 非补丁文件
5. "Locale" 数字补丁文件（按顺序 patch-XX-1.MPQ 到 patch-XX-9.MPQ）
6. "Locale" 字母补丁文件（按顺序 patch-XX-A.MPQ 到 patch-XX-Z.MPQ）

**英语客户端**

1. "Locale" 非补丁文件
2. "Locale" 数字补丁文件（按顺序 patch-XX-1.MPQ 到 patch-XX-9.MPQ）
3. "Locale" 字母补丁文件（按顺序 patch-XX-A.MPQ 到 patch-XX-Z.MPQ）
4. "Base" 非补丁文件
5. "Base" 数字补丁文件（按顺序 patch-1.MPQ 到 patch-9.MPQ）
6. "Base" 字母补丁文件（按顺序 patch-A.MPQ 到 patch-Z.MPQ）

如我们所见，英语和一些常见的非英语本地化之间的重要区别是，在英语客户端中，**base** 存档具有最高优先级，而对于非英语本地化，**locale** 存档具有最高优先级。

#### 文件夹 MPQ

如果在 wow.exe 客户端中启用了[特殊二进制标志](https://model-changing.net/applications/core/interface/file/attachment.php?id=3307&__cf_chl_tk=EsWzBnhq4nfzx4X2ryW_8HoRj_b53qYI_NmfVn6XJJU-1684430425-0-gaNycGzNC6U)，可以使游戏加载位于 Data 目录内的**文件夹**，就像它们是 MPQ 文件一样，这对模组开发者来说是一个非常有用的功能，这样我们就不必不断将编辑的文件打包成压缩存档。

在这里，我们可以看到一个名为 `patch-4.MPQ` 的文件夹，其内容将被读取并集成到客户端优先级列表中，就像它是一个"真正的"存档一样。

<img src="https://i.imgur.com/Q4iAUSn.png">


#### MPQ 文件内容

各种 MPQ 文件包含略有不同的内容，因为语言环境 MPQ 的目的是包含对本地化敏感的数据，但这通常被压缩成更通用的类别，语言环境 MPQ 并不_仅_包含本地化数据。同样，对于确切什么样的文件存储在哪里也有一些例外。

- Root MPQs
    - [M2/skin（小型 3D 模型）](./m2)
    - [WMO（大型 3D 模型）](./wmo)
    - [ADT/WDT/WDL（地图数据）](./adt)
    - [BLP（贴图数据）](./blp)
    - [MP3](https://en.wikipedia.org/wiki/MP3)/[OGG](https://en.wikipedia.org/wiki/Ogg)/[WAV](https://en.wikipedia.org/wiki/WAV)（声音/音乐数据）

- Locale MPQs
    - [DBC（客户端数据库）](./dbc)
    - [Lua/XML（界面）](./interface)

没有规则说明什么类别的 MPQ 文件必须包含什么文件，客户端会很高兴地从其内部优先级列表中最高的任何存档中读取任何文件*。由于英语和非英语客户端之间此优先级的差异，它们通常将自定义补丁放在不同的地方：

- **英语**客户端通常将自定义补丁放在**根**数据目录中，因为这些补丁将覆盖所有其他存档。

- **中文/俄语/非英语(?)** 客户端通常将自定义补丁放在**语言环境**目录中，因为这些补丁将覆盖所有其他存档。


_*唯一的例外是 `shader` 目录中的少数文件，这些文件**必须**从它们最初放置的基础 mpq 文件中读取。_
