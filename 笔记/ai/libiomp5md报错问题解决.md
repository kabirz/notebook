---
title: libiomp5md.dll 报错问题解决
aliases: [libiomp5md, omp-error, openmp报错]
tags: [ai, pytorch, 深度学习, 问题解决]
created: 2026-03-19
---

# libiomp5md.dll 报错问题解决

报错信息：`OMP: Error #15: Initializing libiomp5md.dll, but found libiomp5md.dll already initialized`

## 解决方案

在 PyTorch 加载之前设置环境变量：

```python
import os
os.environ["KMP_DUPLICATE_LIB_OK"] = "TRUE"
```
