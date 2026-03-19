---
title: kset 与 kobject 概述
aliases: [kset, kobject overview]
tags: [kernel, driver_base, kset, kobject]
created: 2026-03-19
---

# kset 与 kobject 概述

源码在 `lib/kobject.c` 文件中。

## [[kobject]]

在 Linux 内核中，kset 和 kobject 都是用于管理内核对象的机制，但它们的功能和使用方式有所不同。

kobject 是一个内核对象，用于表示内核中的一个实体，例如设备、文件系统对象等。kobject 可以被用于在内核中创建一个独立的对象，并对其进行管理和操作。kobject 具有以下特点：

- kobject 表示内核中的一个实体，可以是设备、文件系统对象等。
- kobject 可以被用于在内核中创建一个独立的对象，并对其进行管理和操作。
- kobject 可以被用于管理内核对象的生命周期，例如对象创建、销毁等。

kobject 结构体中的这些成员用于管理和操作内核对象的各种属性和方法，包括对象的名称、位置、父对象、所属的 kset 和 ktype、sysfs 目录项、引用计数、状态等。通过对 kobject 结构体的操作，可以更好地管理和使用内核对象，提高代码的可维护性和可扩展性。

## [[kset]]

kset 是一个内核子系统，用于管理一组相关的内核对象。这些内核对象通常是在同一子系统中使用的，例如 USB 子系统中的 USB 设备。kset 可以被用于在内核中创建一个包含多个 kobject 的层次结构，从而更好地组织和管理内核对象。kset 具有以下特点：

- kset 包含多个 kobject，可以形成层次结构。
- kset 可以被用于创建一组相互关联的内核对象，例如 USB 设备。
- kset 可以被用于管理内核对象的生命周期，例如对象创建、销毁等。

总之，kset 和 kobject 都是用于管理内核对象的机制，但它们的功能和使用方式有所不同。kset 是一个内核子系统，用于管理一组相关的内核对象，而 kobject 则是一个内核对象，用于表示内核中的一个实体。kset 和 kobject 常常一起使用，以模拟内核对象之间的关系，并对其进行管理和操作。
