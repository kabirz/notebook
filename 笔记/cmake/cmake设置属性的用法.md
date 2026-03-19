---
title: CMake设置属性的用法
aliases: [cmake, set_property, 配置依赖]
tags: [cmake, 构建工具]
created: 2026-03-19
---

# CMake设置属性的用法

本文档介绍`set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS ${file})`的用法。

## 含义

- **DIRECTORY**：指明操作的是目录级别的属性。
- **APPEND**：表示要追加属性值，而不是覆盖。
- **PROPERTY**：指明要操作的属性，这里是 `CMAKE_CONFIGURE_DEPENDS`。
- **CMAKE_CONFIGURE_DEPENDS**：这是一个特殊的属性，用于指定在 CMake 配置阶段（即 `cmake` 命令运行时）需要依赖的文件。通常用于确保某些文件的变化会触发重新配置。
- **${file}**：这是一个变量，包含你希望添加到 `CMAKE_CONFIGURE_DEPENDS` 属性中的文件路径。

## 用法

这个命令的作用是将 `${file}` 追加到当前目录的 `CMAKE_CONFIGURE_DEPENDS` 属性中。这样做的目的是告诉 CMake，如果 `${file}` 文件发生变化，CMake 应该重新运行配置步骤。这在以下场景中特别有用：

1. **生成文件**：如果你的构建步骤会生成一些配置文件，并且这些文件的变化会影响构建过程，你可以将这些生成文件添加到 `CMAKE_CONFIGURE_DEPENDS` 属性中。
2. **外部脚本**：如果你的构建过程依赖于一些外部脚本（例如，你的 CMake 脚本会调用 Python 脚本生成一些配置文件），你可以将这些脚本添加到 `CMAKE_CONFIGURE_DEPENDS` 属性中。

## 示例

假设你有一个 CMake 项目，其中一个外部脚本 `generate_config.py` 会生成一个配置文件 `config.h`，而这个配置文件的变化会影响你的构建过程。你可以这样设置：

```cmake
# 生成配置文件的脚本
set(GENERATOR_SCRIPT ${CMAKE_SOURCE_DIR}/scripts/generate_config.py)

# 生成的配置文件
set(GENERATED_FILE ${CMAKE_BINARY_DIR}/config.h)

# 设置 CMAKE_CONFIGURE_DEPENDS 属性
set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS ${GENERATOR_SCRIPT})

# 添加自定义命令来运行脚本生成配置文件
add_custom_command(
	OUTPUT ${GENERATED_FILE}
	COMMAND ${CMAKE_COMMAND} -E echo "Generating config.h..."
	COMMAND ${CMAKE_COMMAND} -E touch ${GENERATED_FILE}
	# 模拟生成文件
	DEPENDS ${GENERATOR_SCRIPT}
	)

# 将生成的文件添加到目标
add_executable(my_target main.cpp ${GENERATED_FILE})
```

## 总结

通过使用 `set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS ${file})`，你可以确保在 CMake 配置阶段依赖的文件发生变化时，CMake 能够自动重新配置。这对于处理依赖于外部脚本或生成文件的项目非常有用。

> 关联笔记：[[cmake获取所有变量并打印和保存到文件]] | [[cmake获取所有的target的方法]]
