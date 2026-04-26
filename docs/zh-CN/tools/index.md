---
layout: default
title: 工具
nav_exclude: true
---

# 工具

这是模组开发者使用的现代工具列表。

## 通用

- [**MPQEditor**](http://www.zezula.net/en/mpq/download.html)：查看和编辑 MPQ 存档的工具。

- [**FuckItUp**](https://model-changing.net/index.php?app=downloads&module=downloads&controller=view&id=96)：从 MPQ 中删除列表文件，使新手更难打开它们。
    - 请注意，经验丰富的模组开发者可以在几分钟内打开几乎任何 MPQ 存档。

- [**ReShade**](https://reshade.me/releases)：通用图形注入器，用于在 WotLK 客户端中运行自定义着色器，如颜色分级、泛光或环境光遮蔽效果。
    - 请注意，"深度缓冲"效果目前不适用于 WotLK 的内置多重采样，这迫使您关闭此功能才能使用此类效果。

## 模型和贴图

- [**WoW Blender Studio (WBS)**](https://discord.gg/SBEDRXrSnd)：一个 Blender 插件，用于在 Blender 中创建和修改 M2 和 WMO 文件。

- [**WoWModelViewer (WMV)**](https://code.google.com/archive/p/wowmodelviewer/downloads?page=6)：用于查看游戏中 WMO 和 M2 模型的工具，被 Noggit 和 WBS 等工具用作"模型选择器"。
    - 对于 WotLK 模组开发，首选版本是 [r252](https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/wowmodelviewer/WMV_Binary_v0701_r252_Win32_DevWork.zip)。

- [**BLPConverter**](https://www.wowinterface.com/downloads/info14110-BLPConverter.html)：命令行工具，用于在 BLP 和其他常见文件格式（如 PNG 和 JPG）之间转换。
    - 有 GUI 版本[这里](https://model-changing.net/index.php?app=downloads&module=downloads&controller=view&id=96)

- [**BLPLab**](https://www.hiveworkshop.com/threads/blp-lab-v0-5-0.137599/)：GUI 工具，用于在 BLP 和其他常见文件格式之间转换。

- [**Photoshop BLP 插件**](https://www.wowinterface.com/downloads/info22445-BLPFormatPlug-inforPhotoshop.html)：允许在 Photoshop 中直接保存和加载 BLP 文件的插件。

- [**M2Mod**](https://bitbucket.org/suncurio/m2mod/downloads/)：用于处理动画 M2 文件上网格数据的工具和 Blender 插件（无法编辑动画）。

- [**Multiconverter**](https://github.com/MaxtorCoder/MultiConverter)：用于将模型文件从现代版本游戏复古移植到 WotLK 的工具。

## 地图和光照

- <img src="https://raw.githubusercontent.com/wowdev/noggit3/default/media/noggit.png" width="16px"> [**Noggit**](https://github.com/wowdev/noggit3)：WotLK 最常用的地图编辑器。*(有时称为 Noggit Mint)*
    - <img src="https://gitlab.com/uploads/-/system/project/avatar/21682342/noggit_icon.png?width=16"> [**Noggit Red**](https://gitlab.com/prophecy-rp/noggit-red)：Noggit 的分支，最初为 ProphecyRP 创建，具有撤销菜单和资源浏览器等改进。

- [**adtcreator**](https://github.com/tswow/adt-creator/tree/1fa79991ecbd91eec9420f5ad7d3eb6a5af17ed6)：简单的命令行工具，用于从头创建新地图（adts + wdt）。
    - 二进制文件作为 [TSWoW](https://github.com/tswow/tswow/releases/tag/build-791454e) 的一部分提供，但二进制文件 `bin/adtcreator/adtcreator.exe` 可以独立使用。

- [**WoW Machinima Tool**](https://model-changing.net/index.php?app=downloads&module=downloads&controller=view&id=96)：游戏内工具，用于快速预览光照、云和着色器设置。在将设置写入 Light dbc 文件之前尝试非常有用。

## 数据编辑器

- [**WDBX**](https://github.com/WowDevTools/WDBXEditor)：WotLK 的 DBC 编辑器

- [**SpellEditor**](https://github.com/stoneharry/WoW-Spell-Editor)：专门用于处理法术和相关表的 DBC 编辑器。

- [**FuTa**](https://model-changing.net/index.php?app=downloads&module=downloads&controller=view&id=96)：用于导入 adt 贴图的 alpha 贴图的工具。
    - 如果您不喜欢链接的版本，可以直接谷歌搜索。

- [**CameraCinematic**](https://github.com/Intemporel/CameraCinematic)：用于创建/可视化更流畅的相机电影效果的工具。

## 逆向工程

- [**010 Editor**](https://www.sweetscape.com/010editor/)：一种"十六进制编辑器"，用于查看和编辑二进制文件或可执行文件。
    - 010 模板：在 010 编辑器中编写的脚本，用于**可视化** WoW 中的常见文件格式。
    - 010 脚本：在 010 编辑器中编写的脚本，用于自动化二进制文件的任务。
    - [WotLK 010 模板和脚本集合](https://github.com/skarndev/WoW-010-editor-scripts-templates.)

- [**IDA**](https://hex-rays.com/ida-pro/)：一种[反汇编器](https://en.wikipedia.org/wiki/Disassembler)工具，常用于逆向工程和调试 wow.exe 客户端。

- [**Ghidra**](https://github.com/NationalSecurityAgency/ghidra/releases)：另一种反汇编器，是 IDA 的免费替代品。

## 过时工具

这些工具应该避免使用，因为存在错误或有更好的现代工具。

- [**MyDBCEditor**](https://github.com/wowgaming/old-dbc-editors/releases/tag/1.0)：WotLK 的 DBC 编辑器
    - 推荐使用 WDBX。
