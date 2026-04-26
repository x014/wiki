---
layout: default
title: DBC 文件
nav_order: 15
---

# DBC 文件

语言环境 MPQ 包含称为"DBC"文件的特殊数据库文件。DBC 文件是游戏中最重要的文件之一，定义了游戏世界中存在的几乎每种"事物"，是模组开发者可以定义自己事物的地方。游戏中总共有 246 个 DBC 文件，包括（除许多其他外）以下定义：

- 法术
- 物品
- 地图
- 职业
- 职业属性数据
- 种族
- 发型/胡须/脸型/肤色设置
- 宝石
- 附魔
- 头衔
- 成就
- 世界地图
- 天赋
- 战场和竞技场
- 飞行管理员和路径
- 交通路径（船只和飞艇）
- 电梯路径（幽暗城、雷霆崖、深铁地铁列车）
- 物品、生物和游戏对象的显示元数据

所有 DBC 文件都具有相同的基本表格格式，条目为行，含义特定于各个 DBC 文件的列为列，非常像 SQL 表的二进制表示（这很可能是暴雪实际创建它们的方式）。

有关 DBC 二进制文件格式的技术说明可以在 [wowdev wiki](https://wowdev.wiki/DBC) 上找到。

## 服务器数据库关系

DBC 文件通常与[服务器数据库](./server_database)有关系，其中 DBC 文件中的字段有时指向服务器表，而（更常见的是）服务器数据库中的字段指向 DBC 文件中的字段。

例如，生物和物品之类的事物一半在服务器端表中定义（名称和基本属性），一半在 DBC 文件中定义（主要是显示数据）。

对于所有这些关系以及实际创建游戏中各种实体所涉及的所有事物，没有很好的通用资源，但它们通常在服务器数据库文档中提到，创建实体的特定指南通常会提到涉及的表。

[TSWoW](https://tswow.github.io/tswow-wiki/) 在其_数据脚本_中自动处理许多这些关系，并且通常提供简化的接口来创建否则需要编辑大量 DBC 文件的非常复杂的实体。

## 编辑 DBC 文件

DBC 文件可以通过表编辑器如 [WDBXEditor](https://github.com/WowDevTools/WDBXEditor) 或模组框架如 _TSWoW_ 进行编辑，本网站 [DBC](../dbc) 部分可以找到 3.3.5 这些文件中存在的所有文件和列的文档。

_使用 WDBXEditor 编辑 DBC 文件的示例_
<img class="mi ili" src="https://i.imgur.com/8P38ecN.png">

_使用 TSWoW 生成 DBC 数据的示例_

```ts
import { std } from 'wow/wotlk';

std.Spells
    .create('mymod','myspell')
    .Name.enGB.set('My Spell')
    .Effects.addMod(x=>x
        .Type.SCHOOL_DAMAGE.set()
        .DamageBase.set(1007688)
    )

    .SkillLines.addMod(150,'DRUID',[],(sla)=>sla
        .AcquireMethod.LEARN_ON_CREATE.set()
    )
    .InlineScripts.OnCast((x)=>{
        if(x.GetCaster().ToPlayer())
        {
            x.GetCaster().ToPlayer()
                .SendBroadcastMessage(`Cast the spell!`)
        }
    })
```
