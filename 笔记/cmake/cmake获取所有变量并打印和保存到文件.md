---
title: CMake获取所有变量并打印保存
aliases: [cmake, 变量, 调试]
tags: [cmake, 构建工具]
created: 2026-03-19
---

# CMake获取所有变量并打印保存

本文档介绍如何获取CMake中所有变量并打印保存到文件。

```cmake
get_cmake_property(_variableNames VARIABLES)

list(SORT _variableNames)

foreach(_variableName ${_variableNames})
    message("${_variableName}=${${_variableName}}")
    file(APPEND "var.log" "${_variableName} = ${${_variableName}}\n")
endforeach()
```

> 关联笔记：[[cmake获取所有的target的方法]] | [[cmake设置属性的用法]]
