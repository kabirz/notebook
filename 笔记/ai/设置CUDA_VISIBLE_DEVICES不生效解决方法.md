---
title: CUDA_VISIBLE_DEVICES 不生效解决方法
aliases: [cuda-visible-devices, gpu设置]
tags: [ai, pytorch, cuda, gpu]
created: 2026-03-19
---

# CUDA_VISIBLE_DEVICES 不生效解决方法

必须在 PyTorch 加载之前设置这个环境变量才有效：

```python
import os
os.environ['CUDA_VISIBLE_DEVICES'] = '1,2'
import torch
```

或者直接在终端中设置：

```shell
export CUDA_VISIBLE_DEVICES="1,2"
```