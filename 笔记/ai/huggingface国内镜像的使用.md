---
title: Huggingface 国内镜像的使用
aliases: [huggingface-mirror, hf-mirror]
tags: [ai, huggingface, 模型下载, 国内镜像]
created: 2026-03-19
---

# Huggingface 国内镜像的使用

[Huggingface 镜像站](https://hf-mirror.com/)

[如何快速下载huggingface模型——全方法总结 - 知乎](https://zhuanlan.zhihu.com/p/663712983)

## 解决镜像下载问题

最近在使用 mirror 下载模型时出现无法下载的情况，解决方法：

安装 `hf_transfer`：

```shell
pip install hf_transfer
```

并设置环境变量：

```shell
export HF_HUB_ENABLE_HF_TRANSFER=1
```

