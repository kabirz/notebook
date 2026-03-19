---
title: FastAPI 使用技巧
aliases: [fastapi, python web]
tags: [python, fastapi, web]
created: 2026-03-19
---

# FastAPI 使用技巧

## 类似构造析构

```python
from fastapi import FastAPI
import datetime

app = FastAPI()

@app.on_event("startup")
async def startup_event():
   print('Server started :', datetime.datetime.now())


@app.on_event("shutdown")
async def shutdown_event():
   print('server Shutdown :', datetime.datetime.now())
```

<div>
<h1> Hello, Java </h1>
<img src="https://docs.anyscale.com/site-assets/logo.png" alt="Image 3">
</div>

## 相关链接

- [[socket 编程]]
- [[mqtt学习]]
- [[常用前端框架]]
