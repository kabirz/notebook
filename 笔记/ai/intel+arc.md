---
title: Intel ARC + BigDL-LLM
aliases: [intel-arc, bigdl-llm, 英特尔显卡]
tags: [ai, llm, intel, 硬件加速]
created: 2026-03-19
---

# Intel ARC + BigDL-LLM

相关笔记：[[llm+openvino]], [[LLM相关]]

## BigDL-LLM

BigDL-LLM 是一个针对大语言模型优化加速库，是 BIGDL 的一部分，可以在损失精度较小的情况下更快的跑 LLM 机器人。

### 环境要求

#### 最低配置（仅能实验部分章节）

- 第 9 代英特尔®酷睿™处理器或更高版本
- 至少 8GB RAM

#### 推荐配置

- 第 12 代英特尔®酷睿™处理器或更高版本
- 至少 16GB RAM

#### 操作系统

- Ubuntu 20.04 及以上
- CentOS 7 及以上
- Windows 10/11 操作系统

### 环境安装

```shell
pip install bigdl-llm[all]
```

官网 [notebook](https://github.com/intel-analytics/bigdl-llm-tutorial)

