---
title: Zephyr Net子系统分析之POSIX
tags: [zephyr, network, posix]
created: 2026-03-19
---

# Zephyr Net子系统分析之POSIX

[[udp调用过程]] | [[网卡]] | [[协议栈博客]] | [[固定ip不同网段设备互联通信]] | [[vscode的端口转发]] | [[问答]]

zephyr 支持posix访问网络
`lib/posix/options/net.c`

socket调用过程
socket -->
		zsock_socket -->
`subsys/net/lib/sockets/sockets.c` (`z_impl_zsock_socket`) -->
