---
layout: default
title: 属性平衡
nav_order: 1
---

# 属性平衡

这是对 AzerothCore 在 WoW 3.3.5 版本中操作属性值和计算的介绍。

- 我们将简要介绍属性计算如何工作的理论、需要编辑哪些文件和源代码，以及涉及的数学变换类型的基本介绍。

- 然后我们将提供具体的指针，说明截至 [修订版 0773ed2](https://github.com/azerothcore/azerothcore-wotlk/commit/0773ed25aa60281b355f4dfc18df590906641a12)，AzerothCore 中常见的物品和属性计算可以在哪里修改。我将尝试使描述与版本无关且足够广泛，以便可以导航源代码布局的确切变化，但只能在现实可能的范围内。属性系统的重大重写将使本指南的这一部分过时，读者在将其应用于未来的模拟器版本时应注意潜在的差异。

- 本指南最初是作为委托编写的，因此主要关注该客户要求的方面，但仍可作为整个属性系统的良好介绍。

我们将讨论的属性类型包括：

- 主要属性，如力量、耐力和智力
- 次要属性，如攻击强度和护甲
- 战斗/基于百分比的评级，如急速等级、防御等级、暴击等级等
- 宠物属性
- "最终"属性，如生命值、法力值、法力回复和伤害减免。

## 前提条件

本指南假设您对以下主题有基本了解：

- 编译核心
- 阅读（主要是基本的）C++ 代码
- 使用 HeidiSQL 或 MySQL Workbench 等工具编辑数据库
- 使用 WDBX 等编辑器编辑 DBC 文件。

## 免责声明

本指南中涵盖的许多属性应该可以按描述工作并预测性地应用，前提是使用正确的模拟器版本和输入数据。但是，wow 模拟器并不完美，特别是与法术相关的任何内容往往在核心周围的不同位置包含特定的_硬编码_，导致特定物品或法术的意外行为。本指南不包含导航此类硬编码的许多指针，但最好在单独的教程中介绍。无法为每个这样的单独硬编码提供全面的地图，它们实在太多了。

本指南也不包含操作法术数据修改属性计算的任何指针，最好在关于法术创建和操作的教程中介绍。但是，如果在浏览本教程中给出的位置的源代码时，通常可以找到并对某些属性类型的法术输入应用更简单的变换，通常通过调用 `GetModifierValue` 和类似函数。如果您决定尝试此操作，请记住潜在的法术硬编码。

## 理论

本节包括我们将在后续章节中讨论的基本概念的介绍，例如可能需要编辑什么样的文件、游戏中存在什么样的属性以及我们可以对它们应用什么样的数学变换。

### 属性类型

我们在这里讨论的属性都有各种不同的数学特征，并在整个游戏中以各种方式定义。

#### 显式值

这些是游戏中显式保存到玩家的值，如他们的经验、种族或职业。这些值不依赖于任何其他类型的值，而是作为其他计算的"纯输入"。

#### 数据表

这些是通过某种查找依赖于其他值的值，通常是从显式值查找，最常见的是玩家等级。

例如，玩家的主要属性（没有物品/法术）取决于对 `player_levelstats` 服务器数据库表的显式查找，其中玩家的种族、职业和等级直接与主要属性的值相关。在本指南的数学表达式中，我将使用方括号语法表示这些类型的查找：`base_stats[class,race,level]`，读作"base_stats，取决于玩家的职业、种族和等级"。

#### 隐藏/共享表

并非所有数据表都对应游戏中可见的最终属性。在本指南中，我将这些称为"隐藏表"。这些表非常重要，因为它们经常影响截然不同的属性，如果粗心编辑会导致非常意外的行为，但它们在玩家等级如何影响其最终属性方面起着非常重要的的作用。隐藏数据表的例子包括以 `Gt` 开头的 DBC 表，以及在核心源代码中发现的许多硬编码评级系数，特别是 `StatSystem.cpp`。

#### 中间和"最终"属性

这些是以某种方式依赖于其他属性的值，通常涉及乘法、加法或其他数学变换。这些属性构成了游戏中可见属性的大部分，既可以被其他属性影响，也可以直接影响其他属性。

例如，玩家等级在技术上是一个中间属性，取决于他们的总经验，但也用作许多不同数据表和自己计算中的查找值。

其他值，如玩家的最大生命值，通常被理解为不影响游戏中任何其他属性的"最终"属性。这几乎总是不正确的，被认为是"最终"的属性几乎总是中间的。玩家的最大生命值影响游戏中的大量法术和脚本。

非常重要的是要记住，您在游戏中更改的任何属性都可能对法术效果和脚本产生意外后果，包括通用的和硬编码的。在本指南中，我不会将任何属性称为最终属性，而是称为"可见"属性。

### 数学

WoW 中的属性计算可能很复杂，涉及许多变量和数学。本节旨在用简单的术语解释在哪里以及如何通常最好地获得可预测的结果，而不必理解完整的公式。

具体来说，我们将看看我们通常想要在哪里操作属性值，以及我们想要对它们应用什么类型的变换。

#### 输入和输出

例如，让我们看看玩家的最大生命值如何作为耐力、职业、等级和光环加成的函数在核心中计算：

```c++

// 数学定义： 
// MAX_HEALTH() =  ((player_classlevelstats[class,level] + base_unit_value) * BASE_PCT_MODIFIERS) + (max(stamina,20) + (stamina-max(stamina,20)*10 )) * TOTAL_VALUE_MODIFIERS) * TOTAL_PCT_MODIFIERS`

void Player::UpdateMaxHealth()
{
    UnitMods unitMod = UNIT_MOD_HEALTH;

    float value = 
          // base_unit_value
          GetModifierValue(unitMod, BASE_VALUE)
          // player_classlevelstats[class,level]
        + GetCreateHealth();

    // spells: base hp percentage
    value *= GetModifierValue(unitMod, BASE_PCT);

    // stamina, (after base spell pct, before total pct)
    value += GetHealthBonusFromStamina();

    // spells: flat spell modifier (after base spell pct, before total pct)
    value += GetModifierValue(unitMod, TOTAL_VALUE) 

    // spells: total hp percentage modifier
    value *= GetModifierValue(unitMod, TOTAL_PCT);

    // custom scripts, may apply additional changes
    sScriptMgr->OnAfterUpdateMaxHealth(this, value);

    // writes the value, not part of calculation
    SetMaxHealth((uint32)value);
}

...

float Player::GetHealthBonusFromStamina()
{
    // How much stamina the player is assumed to have for this calculation
    float stamina = GetStat(STAT_STAMINA);

    float baseStam = stamina < 20 ? stamina : 20;
    float moreStam = stamina - baseStam;

    // Base stamina contribution to hp before modifiers apply.
    return baseStam + (moreStam * 10.0f);
}
```

如您所见，有**很多**地方可以操作这个公式，但我想提请您注意几个重要的地方：

- 输入：我们直接读取另一个属性值的地方，如 `float stamina = GetStat(STAT_STAMINA);` 这一行

- 输出：属性直接贡献总值的地方，如 `return baseStam + (moreStam * 10.0f);` 这一行

通常建议在接近计算的输入或输出处应用变换。中间部分可能包含非常复杂的逻辑，并不总是很直观，而且往往是出于平衡游戏或处理边缘情况的需要而开发的（例如上面检查非常低的耐力值）。

我们通常可以通过在接近计算的**输入**处应用变换来实现更强大的表达式，但这也意味着它往往比在接近**输出**处应用时导致更改的行为更不可预测。

**总结**
- 我们通常希望在接近函数的输入或输出处应用变换
- 输入变换比输出变换更强大但更不稳定

#### 变换

在数学中，变换只是我们将一个值_变换_为另一个值的方式。变换属性值的常见方法是**加**和**乘**它们，但更复杂的变换如**多项式**、**指数**和**对数**也是可能的。

多项式和指数对于理解 WoW 中的**进度**如何工作尤其重要，它们在基于等级的数据表中非常频繁地出现，如每级经验、法术伤害、主要属性和金币奖励。但是，在计算内部我们通常坚持使用加法和乘法，因为更奇异的变换通常如此不可预测，以至于它们很少以有用的方式改变游戏。在 wow 中表达这些的常见方式是加法用"加成"，乘法用"乘数/百分比/标量"。

**总结**
- 数据表往往包含多项式和指数曲线
- 计算通常由值的加法（加成）和乘法（乘数/百分比/标量）组成

#### 示例：耐力变换

让我们通过将乘法应用于计算玩家最大生命时假设的耐力量来说明上述要点。

特别是，让我们看看两个看似相似的陈述：

- 将用于计算最大生命值的耐力量加倍
- 将从耐力获得的最大生命值加倍

乍一看，这些陈述可能看起来等价，我们在某处将耐力变量加倍，它将"加倍"我们认为的"输出"。但是，由于耐力函数包含逻辑比较和加法，这些**不等价**，具体在哪里将"耐力"值加倍很重要。用数学术语，我们说耐力表达式是[非交换的](https://en.wikipedia.org/wiki/Commutative_property)。

##### 陈述 1
```c++
float Player::GetHealthBonusFromStamina()
{
    // "将用于计算最大生命值的耐力量加倍"
    float stamina = GetStat(STAT_STAMINA) * 2; 
    float baseStam = stamina < 20 ? stamina : 20;
    float moreStam = stamina - baseStam;
    return baseStam + (moreStam * 10.0f);
}
```

##### 陈述 2
```c++
float Player::GetHealthBonusFromStamina()
{
    float stamina = GetStat(STAT_STAMINA); 
    float baseStam = stamina < 20 ? stamina : 20;
    float moreStam = stamina - baseStam;
    // "将从耐力获得的生命值加倍"
    return (baseStam + (moreStam * 10.0f)) * 2;
}
```

练习：尝试将几个不同的耐力值输入这两个函数并观察输出。特别是，尝试低于和高于 20 的耐力值。

**总结**
- 更改属性计算是一个非常微妙的过程，非常重要的是要分析您的变换到底表达了什么。

## 数据源

本节旨在列出重新平衡游戏时需要考虑的不同数据源。

### "隐藏"的 DBC 表 (Gt*)

带有 `gt` 前缀的 DBC 表在游戏中许多基于等级的计算如何进行方面起着重要作用，但因为许多没有任何直接的可见等价物，它们通常不为许多玩家甚至一些开发者所知。

这些文件包含基于玩家等级和/或职业的各种计算的重要_百分比_数据。与许多其他数据表相反，这些表不包含任何指示它们实际映射到什么等级或职业的列，而是从它们的索引/id推断出来的。

有四种不同布局的 `gt` DBC 表：

#### 职业索引

这些表每个职业只有一个值。第一行是战士（职业 id 1），第二行是圣骑士（职业 id 2），第三行是猎人（职业 id 3），依此类推。

- `GtChanceToMeleeCritBase.dbc`（基础近战暴击比率）
- `GtChanceToSpellCritBase.dbc`（基础法术暴击比率）

#### 职业/等级索引

这些表每个职业包含 100 个值，从等级 1 到等级 100。前 100 行对应战士，接下来的 100 行对应圣骑士，依此类推。

- `GtChanceToMeleeCrit.dbc`（基于等级的近战暴击比率）
- `GtChanceToSpellCrit.dbc`（基于等级的法术暴击比率）
- `GtOCTRegenHP.dbc`（非精神基础的生命回复）
- `GtOCTRegenMP.dbc`（非精神基础的法力回复）
- `GtRegenHPPerSpt.dbc`（基于精神的生命回复）
- `GtRegenMPPerSpt.dbc`（基于精神的法力回复）

#### 战斗评级/等级索引

这些表包含 32 种不同战斗评级的 100 个等级值。请注意，这些值**不是**按职业索引的，而是前 100 行对应**所有**职业从等级 1 到 100 的 `CR_WEAPON_SKILL` 战斗评级，接下来的 100 行对应 `CR_DEFENSE_SKILL`，依此类推。

战斗评级类型的完整列表如下：

```c++
enum CombatRating
{
    CR_WEAPON_SKILL             = 0,
    CR_DEFENSE_SKILL            = 1,
    CR_DODGE                    = 2,
    CR_PARRY                    = 3,
    CR_BLOCK                    = 4,
    CR_HIT_MELEE                = 5,
    CR_HIT_RANGED               = 6,
    CR_HIT_SPELL                = 7,
    CR_CRIT_MELEE               = 8,
    CR_CRIT_RANGED              = 9,
    CR_CRIT_SPELL               = 10,
    CR_HIT_TAKEN_MELEE          = 11,
    CR_HIT_TAKEN_RANGED         = 12,
    CR_HIT_TAKEN_SPELL          = 13,
    CR_CRIT_TAKEN_MELEE         = 14,
    CR_CRIT_TAKEN_RANGED        = 15,
    CR_CRIT_TAKEN_SPELL         = 16,
    CR_HASTE_MELEE              = 17,
    CR_HASTE_RANGED             = 18,
    CR_HASTE_SPELL              = 19,
    CR_WEAPON_SKILL_MAINHAND    = 20,
    CR_WEAPON_SKILL_OFFHAND     = 21,
    CR_WEAPON_SKILL_RANGED      = 22,
    CR_EXPERTISE                = 23,
    CR_ARMOR_PENETRATION        = 24
};
```

请注意，在 32 个可能的表中，只有 25 个实际被游戏使用，其余的可能留作将来使用。如果您碰巧用二进制计数，32 是一个很好的整数。

#### 战斗评级/职业索引

这是另一个涉及战斗评级的特殊表，但它们不是按等级索引，而是按职业索引，每个职业包含 32 个值。前 32 行对应战士，接下来的 32 行对应圣骑士，依此类推。在任何给定的 32 行块中，第一行对应 `CR_WEAPON_SKILL`，第二行对应 `CR_DEFENSE_SKILL`，依此类推。

**总结**
- Gt 表包含不同计算的重要百分比数据，在重新平衡基于等级或职业的计算时尤其重要。
- 对于大多数意图，可能只需要知道这些表存在以及此类基于等级/职业的比率来自哪里。

_练习 1：如果您在 WDBX 中打开文件 gtRegenHPPerSept.dbc，您可能会注意到 901 到 1000 之间的 id 都是 0。您认为这是为什么？（提示：尝试查看 `ChrClasses.dbc` 中的职业表）_

_练习 2：`Gt` 表是德鲁伊在 100 级以上时臭名昭著的崩溃的原因，因为它们每个职业只包含 100 个值。德鲁伊拥有游戏中最高的职业 id，如果您打开角色框架，几乎总是会导致读取未初始化的内存并崩溃游戏。知道这一点，如果您将法师升级到 101 级，您认为会显示什么样的值？_

### 服务器数据库表

非百分比数据存储在服务器 mysql 数据库的表中。这些表包含玩家的基础生命值/法力值和主要属性，取决于他们的等级、职业和/或种族。

- `player_xp_for_level`：每个等级需要多少经验
- `player_levelstats`：每个等级的主要属性，取决于种族和职业
- `player_classlevelstats`：每个等级的基础生命值/法力值，取决于职业。

### 硬编码源表

一些数据表（出于某种原因）被硬编码到 `StatSystem.cpp` 中，但有一天可能会移到数据库表中。这些表包含职业特定的比率，不对应任何非常直观的东西，它们的用途非常局限于它们定义的函数和文件。

这些值通常指的是"递减"和"上限"值，但不应与通常同名的常见游戏内"物品上限"混淆，尽管这些值确实会影响此类上限，即使是间接的。

_注意：如果这些表更改名称，您可能仍然可以通过在文件中搜索"[MAX_CLASSES]"数组大小说明符来找到它们。_

- `m_diminishing_k` - 多个百分比计算的递减比率
- `miss_cap` - 递减未命中值的上限
- `parry_cap` - 递减招架值的上限
- `dodge_cap` - 递减闪避值的上限

## 阅读源代码

在本节中，我们将更仔细地看看这些值实际上是如何被模拟器核心处理的，以及如何进行未来研究以及如何找到它们的一些指针。

### 学习源代码

在浏览 C++ 时，一个合适的 IDE 对于找到您要找的东西是非常宝贵的。如果您不直接编辑文件，现代版本的 Visual Studio 可以很好地轻松点击标识符来找到它们的声明和定义。

很好地知道要搜索什么也很重要，因为并非所有值都可以通过跟随引用找到。

例如，假设我们想找到与精准相关的计算。这是一个使用枚举值 `CR_EXPERTISE` 的战斗评级，如果我们在整个核心仓库中搜索此字符串，我们可以看到它只出现在少数源文件中。这给了我们诸如 `Player::_ApplyItemMods`、`Player::ApplyEnchantment`、`Player::UpdateRating`、`Player::UpdateExpertise` 等函数来调查。这可能看起来已经很令人不知所措，但请记住，游戏中的大多数属性与自身相似的其他属性工作方式非常相似，所以如果我们只是一个接一个地开始阅读函数，我们最终会建立对系统的熟悉度，因为我们最终会一遍又一遍地重访相同的函数。

重要的是要记住，并非每个函数都会做我们试图让它做的事情，有时它们的名称具有欺骗性。如果您自己调查源代码，仔细工作并分析当前函数实际在做什么很重要。WoW 模拟器中的许多值在影响它们的某些东西改变时被缓存，很少有值直接从其所有源直接计算。这可能导致许多计算是分离的，如果遇到缓存数据通常需要进一步搜索。

**总结**
- 搜索和跟随引用是学习浏览源代码的基本构建块。
- 搜索枚举值是找到属性计算的高效方法。
- WoW 模拟器缓存其许多值，因此许多计算是分离的。

### 更新数据

更新数据是指存储在不同游戏实体（如生物和玩家）上的大块特殊字段，旨在在更改时发送给客户端。任何时候您看到读取 `entity->SetUInt32Value`、`entity->SetFloatValue`、`entity->GetUInt32Value` 等的源代码，这指的是更新数据字段。

这些字段在许多属性计算中非常重要，因为它们既用于将属性数据发送给客户端，又用于在属性输入更改时缓存值。属性更新的一个非常常见的模式是一个函数写入更新数据字段，另一个函数不久后读取它。

不同对象类型的所有更新字段可以在 `UpdateFields.h` 中找到，对于属性重新平衡特别有趣的是 `Unit` 和 `Player` 字段。

单独研究这些字段没有什么意义，它们的用途可能在没有上下文的情况下具有欺骗性，但如果您确实遇到它们，重要的是要知道它们是什么。很多时候属性计算不直接调用 `SetXValue` 函数，而是通过某个包装函数，我们将在以下章节中遇到其中一些。

同样重要的是要注意，一些更新数据字段可以在单个字段中包含多个值。例如，`PLAYER_FIELD_COMBAT_RATING_1` 的大小为 25，包含每种战斗评级类型的单独值。

### 入口点

以下是一些阅读属性相关计算的通用起点，一些文件和一些函数。这些将在以下章节中大量出现。

- `StatSystem.cpp` - 可能是属性计算最重要的文件。
- `Player.cpp` - 包含 `StatSystem.cpp` 的一些分支
- `SharedDefines.h` - 包含大多数属性相关的枚举
- `Player::ApplyRatingMod`
- `Player::ApplyEnchantment`
- `Player::_ApplyItemBonuses`

宠物计算
- `Pet.cpp`

## 属性变换

本节包含一长串特定的属性变换示例，可以作为属性系统的介绍。

在本节中，我将经常使用一种约定来指出应该在什么**函数**中更改值，以及应该变换什么**表达式**以达到预期效果。

例如，如果我们有以下（示例）函数：

```c++
void MyClass::GetHealthFromStamina()
{
    int val1 = GetStat(STAT_STAMINA);
    if(val1 < 20) val1 = 20;
    return val1 * 10;
}
```

我可能会描述变换"用于计算最大生命值的耐力量"如下：

- **函数**：`MyClass::GetHealthFromStamina`

- **表达式**：`GetStat(STAT_STAMINA)`

意思是，用通俗的英语说，要应用所需的变换，您应该找到名为 `MyClass::GetHealthFromStamina` 的函数，并在其中找到并变换表达式 `GetStat(STAT_STAMINA)`。例如，如果您想将用于计算最大生命值的耐力量加倍，您可以将此函数更改为：

```c++
void MyClass::GetHealthFromStamina()
{
    int val1 = (GetStat(STAT_STAMINA) * 2);
    if(val1 < 20) val1 = 20;
    return val1 * 10;
}
```

对于某些计算，可能有多个这样的表达式需要更改，如果是这样，这将在符号中表示。对于其他计算，变换它的过程更复杂，包含更详细的如何达到预期效果的描述。

### 主要属性

主要属性是指典型的 rpg 属性力量、敏捷、智力、精神和耐力。

在处理主要属性时，您通常会遇到 `SharedDefines.h` 中定义的 `Stats` 枚举中的常量。其成员具有前缀 `STAT_`，因此每当您遇到 `STAT_STRENGTH` 等标识符时，它们指的是此枚举。

通常，主要属性值使用 Player 方法 `GetStat(StatType)` 读取，如 `GetStat(STAT_STRENGTH)`。此函数返回应用了法术修改器的玩家此属性的有效值。

#### 敏捷 -> 护甲

- **函数**：`Player::UpdateArmor`

- **表达式**：`GetStat(STAT_AGILITY)`

- **示例**：为用于护甲的敏捷添加 +20 平坦加成
    ```c++
    void Player::UpdateArmor()
        ...
        value *= GetModifierValue(unitMod, BASE_PCT);           // armor percent from items
        value += (GetStat(STAT_AGILITY) + 20) * 2.0f;           // armor bonus from stats
        value += GetModifierValue(unitMod, TOTAL_VALUE);
        ...
    ```

#### 敏捷/力量 -> 攻击强度

**此变换很复杂，需要阅读源代码**

- **函数**：`Player::UpdateAttackPowerAndDamage`

- **表达式**：分别为 `GetStat(STAT_AGILITY)` 和 `GetStat(STAT_STRENGTH)` 的任何实例。

- **注意**：此函数分为远程/非远程攻击强度，并在每个职业之间切换。单个公式相对简单，但由于组合原因函数相对复杂。德鲁伊在这里有一些令人讨厌的硬编码，所以更改他们的公式需要一些阅读。

- **注意**：如果您希望对此函数中计算的攻击强度应用通用变换，您可以跟踪 `val2` 变量并在第一次调用 `SetModifierValue(...)` 之前写入它

#### 护甲 -> 伤害减免

- **函数**：`Unit::CalcArmorReducedDamage`

- **表达式**：查找语句 `float armor = float(victim->GetArmor());` 并变换 `victim->GetArmor()` 部分

- **注意**：护甲在 `if(attacker)` 内部进一步修改，用于护甲穿透和忽略光环之类的东西。

- **注意**：修改后的护甲在 `if (armor < 0.0f) armor = 0;` 检查之下，并通过下面的最终公式应用于伤害。请注意，此函数通常不能返回低于 1 的值。

#### 格挡值 -> 格挡伤害

- **函数**：`Unit::CalculateMeleeDamage`

- **表达式**：在 `MELEE_HIT_BLOCK` 的 switch case 中，在语句 `damageInfo->blocked_amount = damageInfo->target->GetShieldBlockValue();` 之后，表达式 `damageInfo->blocked_amount` 包含有效的盾牌格挡值，其中也包括力量属性等因素。

- **注意**：如果您希望只影响盾牌格挡值本身而不考虑力量属性，您需要剖析 `Player::GetShieldBlockValue`，因为它被核心中的多个其他函数调用，包括一个写入更新数据的函数。

#### 敏捷 -> 暴击

**尽管其名称，此函数用于近战和远程暴击评级**

- **函数**：`Player::GetMeleeCritFromAgility`

- **表达式**：`GetStat(STAT_AGILITY)`

- **进一步阅读**：`Player::UpdateAllCritPercentages`

#### 耐力 -> 最大生命值

- **函数**：`Player::GetHealthBonusFromStamina`

- **表达式**：`GetStat(STAT_STAMINA)`

- **进一步阅读**：`Player::UpdateMaxHealth` 用于基础数据和其他修改器。

#### 智力 -> 最大法力值

- **函数**：`Player::GetManaBonusFromIntellect`

- **表达式**：`GetStat(STAT_INTELLECT)`

- **进一步阅读**：`Player::UpdateMaxPower` 用于基础数据和其他修改器。

#### 智力 -> 法术暴击

- **函数**：`Player::GetSpellCritFromIntellect`

- **表达式**：`GetStat(STAT_INTELLECT)`

- **进一步阅读**：`Player::UpdateSpellCritChance`

#### 精神 -> 法力回复

- **函数**：`Player::OCTRegenMPPerSpirit`

- **表达式**：`GetStat(STAT_SPIRIT)`

#### 智力 -> 法力回复

- **函数**：`Player::UpdateManaRegen`

- **表达式**：`GetStat(STAT_INTELLECT)`

#### 施法状态法力回复

**此变换很复杂，需要阅读源代码**

- **函数**：`Player::UpdateManaRegen`

- **表达式**：在这些函数的底部，写入两个更新数据字段：
  - `UNIT_FIELD_POWER_REGEN_INTERRUPTED_FLAT_MODIFIER` - 战斗中法力回复
  - `UNIT_FIELD_POWER_REGEN_FLAT_MODIFIER` - 非战斗中法力回复

  可以在写入之前变换或交换任一值以更改它们的关系。

### 次要属性

在本指南中，次要属性是指非战斗评级属性，如攻击强度。

#### 攻击强度

**此变换很复杂，需要阅读源代码**

用于几乎所有伤害计算的攻击强度在 `Unit::GetTotalAttackPowerValue` 中计算。变换这里的任何返回值将变换游戏中几乎任何计算的有效攻击强度。也可以通过简单地在整个源代码中搜索 `GetTotalAttackPowerValue` 并变换函数调用表达式来变换单个计算使用的此值。

- **副作用**：`Unit::GetTotalAttackPowerValue` 也在 `LFGMgr` 能力计算中读取，因此变换它可能会破坏 LFG 计算，如果不进行补偿。

### 战斗评级

正如我们在上述章节中看到的，战斗评级是倾向于计算成某种**百分比**值的值。这些包括命中等级、急速等级、暴击等级和防御等级等属性。

战斗评级在 `Unit.h` 的 `CombatRating` 结构中定义，其成员都包含 `CR_` 前缀。如果您看到以 `CR_` 开头的全大写标识符，它通常是对此枚举的引用：

```c++
enum CombatRating
{
    CR_WEAPON_SKILL             = 0,
    CR_DEFENSE_SKILL            = 1,
    CR_DODGE                    = 2,
    CR_PARRY                    = 3,
    CR_BLOCK                    = 4,
    CR_HIT_MELEE                = 5,
    CR_HIT_RANGED               = 6,
    CR_HIT_SPELL                = 7,
    CR_CRIT_MELEE               = 8,
    CR_CRIT_RANGED              = 9,
    CR_CRIT_SPELL               = 10,
    CR_HIT_TAKEN_MELEE          = 11,
    CR_HIT_TAKEN_RANGED         = 12,
    CR_HIT_TAKEN_SPELL          = 13,
    CR_CRIT_TAKEN_MELEE         = 14,
    CR_CRIT_TAKEN_RANGED        = 15,
    CR_CRIT_TAKEN_SPELL         = 16,
    CR_HASTE_MELEE              = 17,
    CR_HASTE_RANGED             = 18,
    CR_HASTE_SPELL              = 19,
    CR_WEAPON_SKILL_MAINHAND    = 20,
    CR_WEAPON_SKILL_OFFHAND     = 21,
    CR_WEAPON_SKILL_RANGED      = 22,
    CR_EXPERTISE                = 23,
    CR_ARMOR_PENETRATION        = 24
};
```

战斗评级是游戏中更复杂的属性之一，变换它们需要了解它们被应用的不同步骤、它们的加成来自哪里以及核心本身如何变换它们。没有简单的方法将"玩家的平坦战斗评级"变换为几乎任何加成。

#### 通用战斗评级存储和函数

**此变换很复杂，需要阅读源代码**

战斗评级数据存储在玩家身上几个不同的字段中，每当玩家装备/卸下物品或获得/失去修改它们的光环时，这些字段会更改：

- `Player::m_baseRatingValue` - 包含从物品获得的所有战斗评级属性的原始计数，不应用任何修改器。急速评级在计算其加成时直接从此值读取。

- 更新数据字段 `PLAYER_FIELD_COMBAT_RATING_1` - 包含在应用法术修改器后从 `Player::m_baseRatingValue` 读取的战斗属性点。除了急速评级，这是大多数战斗评级计算实际读取的内容。

还有一些在战斗评级计算中不断出现的通用函数值得了解：

- `Player::GetRatingMultiplier` - 此函数将 `GtCombatRatings.dbc` 和 `GtOCTClassCombatRatingScalar.dbc` 数据读取为玩家等级和属性的单个标量修改器。可以变换此函数的输入和输出，以便在不实际更改基础表的情况下操作 dbc 属性。

- `Player::GetRatingBonusValue` - 此函数读取 `PLAYER_FIELD_COMBAT_RATING_1` 更新数据字段并将其乘以特定战斗评级的 `Player::GetRatingMultiplier`。这通常是核心周围应用战斗评级加成时使用的函数，可以修改它以将通用修改器从显示的战斗评级应用于计算中使用的有效战斗评级值。请记住，并非所有战斗评级都使用此字段，如急速评级。

  例如，如果您想为猎人所有防御评级计算应用 +10 通用加成，您可以将函数更改为如下：

  ```c++
  float Player::GetRatingBonusValue(CombatRating cr) const
  {
    return float(GetUInt32Value(static_cast<uint16>(PLAYER_FIELD_COMBAT_RATING_1) + cr)) * GetRatingMultiplier(cr) + (cr == CR_DEFENSE_SKILL && getClass() == CLASS_HUNTER) ? 10 : 0;
  }
  ```

- `Player::ApplyRatingMod` - 每当玩家更改装备以使战斗评级属性更改时调用此函数。此函数的目的是：
    1. 将原始战斗评级数据设置到 `Player::m_baseRatingValue`
    2. 从此值原始处理三种急速评级类型
    3. 调用 `Player::UpdateRating`

- `Player::UpdateRating` - 这是计算有效战斗评级值的主要函数。它可用于将基础战斗评级数据（`m_baseRatingValues`）应用到更新数据中存储的后法术修改器值（`PLAYER_FIELD_COMBAT_RATING_1`），以及作为更具体目标更新数据字段（特别是基于百分比的字段）的通用入口点。

#### 防御等级

**此属性很复杂，需要阅读源代码才能完全理解**

防御等级是一种战斗评级，通常既作为不同的值又作为玩家防御技能的修改器。

防御等级计算的一个重要函数是 `Player::GetDefenseSkillValue`，它用作一种通用修改器，将玩家的防御技能和战斗评级加成加在一起。在计算受防御等级影响的_大多数_属性时调用它，但并非所有。

修改防御等级本身最容易在 `Player::GetRatingBonusValue` 内部完成，并专门检查防御等级，因为**所有**防御评级属性在某个时候都调用此函数，要么直接调用，要么通过 `Player::GetDefenseSkillValue`。就像其他依赖于 dbc 数据的战斗评级一样，这可以用于变换输入基础战斗评级加成和应用了 dbc 数据的输出加成。

#### 防御 -> 暴击百分比

- **函数**：`Unit::GetUnitCriticalChance`、`Unit::SpellTakenCritChance`（两者包含相同的公式）

- **表达式**：查找包含 `victim->GetDefenseSkillValue` 的行。此行包含防御技能和评级如何影响暴击的完整公式。

#### 防御 -> 闪避/招架百分比

这两个属性的计算几乎相同，所以我们将在一个章节中介绍它们。

- **函数**：`Player::UpdateDodgePercentage`、`Player::UpdateParryPercentage` 分别用于每个属性。

- **表达式**：查找对 `GetRatingBonusValue(CR_DEFENSE_SKILL)` 的调用 - 注意这些是少数不调用 `GetDefenseSkillValue` 而是直接读取评级的战斗评级属性之一。

#### 防御 -> 格挡百分比

- **函数**：`Player::UpdateDodgePercentage`

- **表达式**：`Player::GetDefenseSkillValue()`

#### 闪避等级 -> 闪避百分比

- **函数**：`Player::UpdateDodgePercentage`

- **表达式**：`GetRatingBonusValue(CR_DODGE)`

#### 招架等级 -> 招架百分比

- **函数**：`Player::UpdateParryPercentage`

- **表达式**：`GetRatingBonusValue(CR_PARRY)`

#### 格挡等级 -> 格挡百分比

- **函数**：`Player::UpdateBlockPercentage`

- **表达式**：`GetRatingBonusValue(CR_BLOCK)`

#### 急速等级 -> 攻击/施法时间百分比

- **函数**：`Player::ApplyRatingMod`

- **表达式**：在急速评级的检查内部，在任何其他变量读取 `mult` 之前变换它（例如 `oldVal`/`newVal`）。

- **注意**：此变换有非常严格的规则，绝不能以可能对单个角色更改的方式行为（如读取任何其他属性、随机性或角色状态）。通常可用于此变换的事物包括玩家职业、种族和 `CombatRating` 枚举本身。

#### 急速 -> GCD 减少

- **函数**：`Spell::TriggerGlobalCooldown`

- **表达式**：`m_caster->GetFloatValue(UNIT_MOD_CAST_SPEED))`

#### 急速 -> 施法时间

- **函数**：`Unit::ModSpellCastTime`

- **输入**：`GetFloatValue(UNIT_MOD_CAST_SPEED)` 的所有实例

- **进一步阅读**：`SpellInfo::CalcCastTime`

#### 法术暴击

- **表达式**：`Unit::SpellDoneCritChance`

- **输入**：带有枚举值 `PLAYER_CRIT_PERCENTAGE`、`PLAYER_OFFHAND_CRIT_PERCENTAGE`、`PLAYER_RANGED_CRIT_PERCENTAGE` 的 `GetFloatValue(...)` 的所有实例。

#### 韧性

**此变换很复杂，需要阅读源代码**

韧性是一种写入以下三个评级的战斗评级类型：

- `CR_CRIT_TAKEN_MELEE`
- `CR_CRIT_TAKEN_RANGED`
- `CR_CRIT_TAKEN_SPELL`

**尽管它们的名称**，这三个评级值用于**所有**韧性计算，包括非暴击伤害，**因此名称具有误导性**。

读取韧性最重要的函数是 `Unit::ApplyResilience`，它作为更具体计算的入口点。

这些函数的工作方式有些复杂，没有简单的方法用单个变换解释如何更改单个属性，而是必须理解整个子系统才能知道如何修改单个函数来做您想做的事。底部有两个必须理解的函数：

- `Unit::GetCombatRatingReduction(CombatRating)` - 返回玩家或其宠物的特定战斗评级的加成值。

- `Unit::GetCombatRatingDamageReduction(CombatRating,rate,cap,damage)` - 计算特定战斗评级的伤害减免（通过调用 `Unit::GetCombatRatingReduction`）并将其乘以 `rate`，设置上限并返回 0 到 1 之间的值。

现在我们知道了这两个函数，我们可以跟随 `Unit::ApplyResilience` 的轮廓来理解如何计算不同的韧性减免：

- `Unit::ApplyResilience`
  - `Unit::GetMeleeCritDamageReduction`
    - `Unit::GetCombatRatingDamageReduction`
  - `Unit::GetRangedCritDamageReduction`
    - `Unit::GetCombatRatingDamageReduction`
  - `Unit::GetSpellCritDamageReduction`
    - `Unit::GetCombatRatingDamageReduction`
  - `Unit::GetMeleeDamageReduction`
    - `Unit::GetCombatRatingDamageReduction`
  - `Unit::GetRangedDamageReduction`
    - `Unit::GetCombatRatingDamageReduction`
  - `Unit::GetSpellDamageReduction`
    - `Unit::GetCombatRatingDamageReduction`
  - `Unit::GetMeleeCritChanceReduction`
    - `Unit::GetCombatRatingReduction`
  - `Unit::GetRangedCritChanceReduction`
    - `Unit::GetCombatRatingReduction`
  - `Unit::GetSpellCritChanceReduction`
    - `Unit::GetCombatRatingReduction`

如您所见，由于广泛使用了这两个通用函数，它们需要大量更改才能允许变换单个韧性值用于单个伤害类型，因为减免类型或暴击状态默认不传递给它们，而韧性值本身被它们如此广泛地变换，以至于它们的输出与它几乎没有共同之处。

#### 精准等级

**此变换很复杂，需要阅读源代码**

精准作为普通战斗评级值存储在更新数据中，但也在函数 `Player::UpdateExpertise` 中拆分并写入不同的更新数据字段 `PLAYER_EXPERTISE` 和 `PLAYER_OFFHAND_EXPERTISE`

#### 精准 -> 闪避/招架减免

- **函数**：`Player::GetExpertiseDodgeOrParryReduction`

- **表达式**：分别为每种武器攻击类型调用 `GetUInt32Value`。

- **注意**：要分离闪避或招架的计算，在整个源代码中搜索对 `GetExpertiseDodgeOrParryReduction` 的调用，它应该给您 4 个结果，其中表达式清楚地读入闪避或招架变量。

- **进一步阅读**：`Unit::RollMeleeOutcomeAgainst`、`Unit::MeleeSpellHitResult`

#### 护甲穿透 -> 忽略护甲

- **函数**：`Unit::CalcArmorReducedDamage`

- **表达式**：`attacker->ToPlayer()->GetRatingBonusValue(CR_ARMOR_PENETRATION)`

- **注意**：有一个上限，可以在表达式正上方的 `maxArmorPen` 变量中计算可以减少多少护甲。

### 宠物属性

_注意：模拟器将玩家宠物（术士风格和猎人宠物）称为"守护者"，这不应与游戏中通常称为守护者的工程学宠物混淆。_

宠物属性处理非常复杂，涉及数据库表、硬编码 C++ 值和宠物特定的光环法术。

通常，这些分为：

- 基础宠物特定属性数据 - 存储在 `pet_levelstats` 数据库表中

- 默认宠物属性数据 - 硬编码到 `Pet.cpp` 的各个位置

- 宠物特定属性标量 - 硬编码到 `Pet.cpp` 的各个位置

- 玩家到宠物属性加成 - 完全使用以各种方式应用的光环效果完成。

#### 宠物主要属性

**此变换很复杂，需要阅读源代码**

- 每个等级和宠物的基础属性数据存储在 `pet_levelstats` 数据库表中。

- 如果在 `pet_levelstats` 中找不到主要属性，默认值可以在 `Guardian::InitStatsForLevel` 中找到（当在上表中找不到时），通过搜索 `SetCreateStat` 并查找类似这样的块：

```c++
SetCreateStat(STAT_STRENGTH, 22 + 2 * petlevel);
SetCreateStat(STAT_AGILITY, 22 + 1.5f * petlevel);
SetCreateStat(STAT_STAMINA, 25 + 2 * petlevel);
SetCreateStat(STAT_INTELLECT, 28 + 2 * petlevel);
SetCreateStat(STAT_SPIRIT, 27 + 1.5f * petlevel);
```

#### 宠物攻击伤害

- **函数**：`Guardian::InitStatsForLevel`

- **表达式**：在属性代码下面有一个关于 petType 的大 switch 语句，像这样：`switch (petType)`。在此语句中设置单个"武器"伤害，可以按宠物类型操作。

#### 宠物力量/敏捷 -> 攻击强度

- **函数**：`Guardian::UpdateAttackPowerAndDamage`

- **表达式**：在整个函数中调用带有 `STAT_STRENGTH` 和 `STAT_AGILITY` 等枚举的 `GetStat`。

#### 宠物快乐度 -> 伤害

- **函数**：`Guardian::UpdateDamagePhysical`

- **表达式**：在函数底部附近是一个关于不同快乐状态的 switch 语句。

#### 宠物敏捷 -> 护甲

- **函数**：`Guardian::UpdateArmor`

- **表达式**：`GetStat(STAT_AGILITY)`

#### 宠物耐力 -> 最大生命值

- **函数**：`Guardian::UpdateMaxHealth`

- **表达式**：`GetStat(STAT_STAMINA)`

- **注意**：在函数中间应用了各种其他宠物特定的变换。

#### 宠物智力 -> 最大法力值

- **函数**：`Guardian::UpdateMaxPower`

- **位置**：
    - 有效智力：`GetStat(STAT_INTELLECT)`
    - 基础智力：`GetCreateStat(STAT_INTELLECT)`

- **注意**：函数中间的宠物特定变换

#### 玩家属性 -> 宠物属性

**此变换非常复杂，需要阅读多个文件中的源代码以及 DBC 工具**

玩家 -> 宠物属性通常由主要和次要属性的宠物特定光环效果处理。因此，这可能是可以做的最复杂的变换之一，需要能够阅读法术效果处理程序。

##### 查找宠物属性缩放光环

没有文档说明确切什么法术光环用于什么宠物，但是有三种常见方法可以找到它们：

- 许多这些光环具有法术名称 `Tamed Pet Passive (DND)`，并且通常包含指示它们用于什么宠物的图标。

- 许多光环通过 CreatureFamily 条目应用。连接工作如下：
  - `creature_template` 中的条目包含引用 `CreatureFamily.dbc` 中条目的字段"family"
  - `CreatureFamily.dbc` 中的条目包含两个技能线字段，`SkillLine_1` 和 `SkillLine_2`
  - `SkillLineAbility.dbc` 中的条目包含引用 `Spell.dbc` 中法术的字段，以及 `SkillLine.dbc` 中的 SkillLine
  - 如果满足以下要求，光环法术会自动应用于宠物：
    - 法术是被动光环
    - 法术没有设置法术等级
    - 法术具有获取方法设置为 2 的能力
    - 宠物的生物科类条目中的两个技能线字段之一与上述能力的技能线匹配。
  - 这发生在 `DBCStores.cpp` 的 `LoadDBCStores` 函数中，特别是循环 `CreatureFamilyEntry` 值的部分

- 未被宠物科类条目覆盖的其他光环在 `Guardian::InitStatsForLevel` 内部通过调用 `AddAura` 手动应用于不同的宠物类型，在大的 `petType` switch 语句中

##### 阅读硬编码脚本

许多宠物缩放使用上面提到的缩放光环，但通常通过猎人或术士等类的自定义脚本。操作这些通常归结为在类脚本文件中找到匹配的处理函数并查找单个法术 id。

1. 找出您正在修改什么法术，可以通过检查宠物的活动光环或上面提到的方法。

2. 找到您的类脚本文件。这些位于 `src\server\scripts\Spells/spell_yourclass.cpp`

3. 对于大多数类，有一个专门的函数处理大多数缩放，通常可以通过搜索 `scaling` 找到。

4. 阅读代码。宠物缩放如此硬编码，以至于没有太多其他事情可做，通常在特定类下有针对特定宠物的特定公式。

##### 阅读法术光环效果

大多数光环效果在 dbc 的实际法术效果中正确实现，但对于其中一些，需要能够阅读法术效果处理程序来处理硬编码。本节将简要解释如何从 DBC 中的光环效果到核心中的效果处理程序。

1. 找到您的光环效果。这可以用 WDBX 或 Spell Editor 等 DBC 编辑器完成，我推荐后者，因为它包含法术光环名称。在这个例子中，让我们假设我们找到法术光环 `SPELL_AURA_MOD_TOTAL_STAT_PERCENTAGE`。

2. 找到光环效果处理程序。这通常通过在 `SpellAuraEffects.cpp` 中搜索 `SPELL_AURA_MOD_TOTAL_STAT_PERCENTAGE` 来完成。这将给您类似 `&AuraEffect::HandleModTotalPercentStat,                       //137 SPELL_AURA_MOD_TOTAL_STAT_PERCENTAGE` 的行，此行上的函数指针就是您的光环效果处理程序。
    - 或者，如果您只有数字光环 id，通常可以搜索 `//aura-id`（本例中为 `//137`）来找到同一行。

3. 阅读效果处理程序。要么搜索效果处理程序函数，要么在 Visual Studio 中按住 shift 点击它以转到实现。这里的内容完全取决于光环效果，需要完整阅读才能理解。


### 威胁

威胁是游戏中一个相对简单和通用的计算。每当一个单位造成伤害或施放法术时，他们会对目标或附近的敌人产生威胁，威胁最多（除了嘲讽）的玩家是生物攻击的对象。

威胁相关的有趣文件和表有：

- `ThreatMgr.cpp` / `ThreatMgr.h`
- `Unit.cpp` / `Unit.h`
- `Spell.dbc`（用于威胁相关效果）
- `spell_threat` 世界表

#### 法术威胁（数据库）

- **世界表**：`spell_threat`

- **注意**：此表非常适合在每个法术的基础上任意修改法术产生的威胁

#### 威胁 -> 威胁（核心）

- **函数**：`ThreatCalcHelper::calcThreat`

- **表达式**：此函数中任何位置的 `threat` 变量。早期是法术修改器之前，晚期是法术修改器之后。

- **注意**：如果您想在学校特定修改器_之后_应用变换，您可以跟随对 `hatedUnit->ApplyTotalThreatModifier` 的尾调用，也可以在该函数中进行变换。

- **进一步阅读**：`Unit::AddThreat`、`ThreatMgr::addThreat`

#### 嘲讽

- **函数**：`Unit::TauntApply`、`Unit::TauntFadeOut`

- **注意**：这些是最终在 AzerothCore 上处理嘲讽的函数。截至撰写本文的提交，您还可以看到 ThreatMgrs 的嘲讽处理被注释掉并完全未使用。
