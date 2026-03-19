---
title: OpenAI API 使用
aliases: [openai-api, openai使用]
tags: [ai, llm, openai, api]
created: 2026-03-19
---

# OpenAI API 使用

相关笔记：[[LLM相关]], [[metagpt]]

## 命令行和 OpenAI RESTful API 通信方法

```shell
openai -b http://10.239.137.65:20000/v1/ -k EMPTY -t openai api chat.completions.create -m chatglm3-6b -g user 你是谁 -n 2 --stream -t 0.5 -P 1.0
```