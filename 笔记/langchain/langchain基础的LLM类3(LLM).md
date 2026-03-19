---
title: LangChain基础的LLM类3(LLM)
aliases: [langchain, llm]
tags: [langchain, llm]
created: 2026-03-19
---

# LangChain基础的LLM类3(LLM)

本文档介绍`LLM`类的实现方法。

> 关联笔记：[[langchain基础的LLM类1(BaseLanguageModel)]] | [[langchain基础的LLM类2(BaseLLM)]] | [[langchain基础的LLM类4(LLM实例)]] | [[langchain基础的LLM类5(调用)]]

## 实现方法

`_acall`：异步调用抽象方法`_call`

## 抽象方法

- `_call`：内部调用llm
- `_llm_type`：模型类型，返回字符串，比如 chat_glm

## 实现基类方法

- `_generate`：内部调用`_call`
- `_agenerate`：内部调用`_acall`
