---
title: LangChain基础的LLM类5(调用)
tags: [langchain, llm]
created: 2026-03-19
---

# LangChain基础的LLM类5(调用)

拿到LLM的实例，以OpenAI为例：

```python
from langchain.llms import OpenAI

llm = OpenAI(temperature=0.1)
```

调用方法：

1. `OpenAI`的父类是`LLM` 的父类 `BaseLLM` 实现了call同步调用，所有直接调用`llm("你是谁")`即可
2. 异步调用使用 `await llm.acall("你是谁")`

> 关联笔记：[[langchain基础的LLM类1(BaseLanguageModel)]] | [[langchain基础的LLM类2(BaseLLM)]] | [[langchain基础的LLM类3(LLM)]] | [[langchain基础的LLM类4(LLM实例)]] | [[langchain基础CallBack类1]]
