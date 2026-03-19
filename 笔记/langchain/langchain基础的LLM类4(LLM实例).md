---
title: LangChain基础的LLM类4(LLM实例)
tags: [langchain, llm]
created: 2026-03-19
---

# LangChain基础的LLM类4(LLM实例)

以ChatGLM为例：

ChatGLM继承自LLM，实现父类方法：

- `_llm_type`: chat_glm
- `_identifying_params`: 提供给llm的`save`函数保存llm
- `_call`: 实现llm调用，使用requests的post方法和llm通信，进行问答

> 关联笔记：[[langchain基础的LLM类1(BaseLanguageModel)]] | [[langchain基础的LLM类2(BaseLLM)]] | [[langchain基础的LLM类3(LLM)]] | [[langchain基础的LLM类5(调用)]] | [[langchain基础CallBack类1]]
