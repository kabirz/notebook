---
title: linux动态库加载
aliases: [动态库, ld.so, 库加载]
tags: [linux, 动态库, 链接]
created: 2026-03-19
---

# linux动态库加载

Linux 下的库加载按照以下搜索优先级进行：

- LD_PRELOAD
- LD_LIBRARY_PATH
- ldconfig
- /usr/lib

[如何挟持动态库（1） - 知乎 (zhihu.com)](https://zhuanlan.zhihu.com/p/370245380)

[如何挟持动态库（2） - 知乎 (zhihu.com)](https://zhuanlan.zhihu.com/p/370540174)

[如何挟持动态库(3)-应用，无痛实现文件加密 - 知乎 (zhihu.com)](https://zhuanlan.zhihu.com/p/370808830)

[如何挟持动态库(4)-应用，查找内存泄露 - 知乎 (zhihu.com)](https://zhuanlan.zhihu.com/p/371270829)

![[dl1.png]]

![[dl2.png]]

![[dl3.png]]

![[dl4.png]]

## 相关链接

[[linux C指定section方法]] [[文件读写]]
