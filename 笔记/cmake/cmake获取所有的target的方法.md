---
title: CMake获取所有Target的方法
aliases: [cmake, target, 构建目标]
tags: [cmake, 构建工具]
created: 2026-03-19
---

# CMake获取所有Target的方法

本文档介绍如何在CMake中递归获取所有构建目标。

```cmake
function(get_all_targets out_var current_dir)
	get_property(targets DIRECTORY ${current_dir} PROPERTY BUILDSYSTEM_TARGETS)
	get_property(subdirs DIRECTORY ${current_dir} PROPERTY SUBDIRECTORIES)

	foreach(subdir ${subdirs})
		get_all_targets(subdir_targets ${subdir})
		list(APPEND targets ${subdir_targets})
	endforeach()

	set(${out_var} ${targets} PARENT_SCOPE)
endfunction()

######################################
get_all_targets(_targets .)
list(SORT _targets)
message("All targets:")
foreach(_target ${_targets})
	message("${_target}")
endforeach()
```

> 关联笔记：[[cmake获取所有变量并打印和保存到文件]] | [[cmake设置属性的用法]]
