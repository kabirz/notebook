---
title: linux下screen工具
aliases: [screen, 终端复用]
tags: [linux, screen, 工具]
created: 2026-03-19
---

# linux下screen工具

在 GNU Screen 中，有许多快捷键可以用于操作和控制会话。以下是一些常用的 GNU Screen 快捷键：

- `Ctrl+a`（也写作 `C-a`）：这是默认的 Screen 命令前缀键，也称为控制键。它用于激活 Screen 命令，使你可以执行其他快捷键操作。

下面是一些常用的快捷键组合：

- `Ctrl+a c`：创建一个新的窗口（`c` 表示 create）。
- `Ctrl+a n`：切换到下一个窗口（`n` 表示 next）。
- `Ctrl+a p`：切换到上一个窗口（`p` 表示 previous）。
- `Ctrl+a "`：显示窗口列表，可以选择要切换的窗口。
- `Ctrl+a d`：分离当前会话，将其放入后台运行。
- `Ctrl+a k`：关闭当前窗口或会话（`k` 表示 kill）。
- `Ctrl+a [0-9]`：切换到指定编号的窗口，例如 `Ctrl+a 0` 切换到窗口 0。
- `Ctrl+a A`：为当前窗口重命名。
- `Ctrl+a S`：水平拆分当前窗口为两个区域（`S` 表示 split）。
- `Ctrl+a Tab`：在不同区域之间切换焦点。

这些只是一些常用的快捷键，GNU Screen 还有许多其他命令和操作可供使用。你可以使用 `Ctrl+a ?` 查看帮助页面，其中列出了所有可用的快捷键和命令。

## 相关链接

[[tmux快捷键]] [[命令行工具介绍]]
