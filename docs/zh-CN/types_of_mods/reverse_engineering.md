---
layout: default
title: 逆向工程
nav_order: 8
---

# 逆向工程

逆向工程指的是弄清楚游戏中混淆系统如何"工作"，以便我们能够理解、复制或修改它以达到我们的目的。今天我们能够在游戏中修改的几乎所有内容都基于过去人们对游戏二进制文件格式和网络协议的逆向工程。

如今，WoTLK 的这些文件和协议的很大一部分已经有了文档，因此我们不再需要"逆向工程"它们。相反，逆向工程师已经将他们的注意力转向客户端二进制文件（wow.exe）本身以及如何修改其内部代码。这样做的目的各不相同，从修复令人讨厌的 bug 和驱动程序问题到解锁否则不可能的自定义行为。

逆向工程是 WoW 模组开发中技术难度最高的方面之一，需要对计算机代码和内存如何工作有良好的理解，以及阅读 x86 汇编代码和使用 IDA 或 Ghidra 等反汇编器。

<table class="gt" style="table-layout: fixed; width: 100%;">
    <tr>
        <td><p><img class="mi" src="https://i.imgur.com/pAm6mJF.png">010 Editor：用于检查和编辑二进制文件格式的工具。</p></td>
        <td><p><img class="mi" src="https://i.imgur.com/FPdXcHP.png">IDA Pro：用于检查和编辑二进制文件格式的工具。</p></td>
    </tr>
    <tr>
        <td><p><img class="mi" src="https://i.imgur.com/UeuTU2M.png">通过逆向工程解决由 wow.exe 错误引起的每个种族 10 个职业的限制。</p></td>
    </tr>
</table>