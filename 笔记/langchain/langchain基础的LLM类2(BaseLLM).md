---
title: LangChain基础的LLM类2(BaseLLM)
aliases: [langchain, llm, basellm]
tags: [langchain, llm]
created: 2026-03-19
---

# LangChain基础的LLM类2(BaseLLM)

本文档介绍`BaseLLM`类的关键属性和方法。

> 关联笔记：[[langchain基础的LLM类1(BaseLanguageModel)]] | [[langchain基础的LLM类3(LLM)]] | [[langchain基础的LLM类4(LLM实例)]] | [[langchain基础的LLM类5(调用)]]

## 关键属性

- `callbacks`
- `callback_manager`

## 核心方法

- `invoke`, `ainvoke`：llm调用，里面直接调用基类的`generate_prompt` `agenerate_prompt`方法
- `batch` `abatch`：暂时未用到
- `stream` `astream`：数据流处理方法，需要实现`_stream` `_astream`，主要这两个方法需要子类去实现
- `_agenerate`：异步调用`_generate`
- `generate`：llm调用
- `agenerate`：llm异步调用
- `call`方法：调用 `generate`
- 异步call方法：调用 `agenerate`
- `save`：保存llm

## 实现基类方法

- `generate_prompt`：调用`generate`
- `agenerate_prompt`：调用`agenerate`

## 预测方法

`predict` `predict_messages` `apredict` `apredict_messages`：调用call方法实现预测。

## 需要子类实现的方法

- `_generate`：需要子类实现
