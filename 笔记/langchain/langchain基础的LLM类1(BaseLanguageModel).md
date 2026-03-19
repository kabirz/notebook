---
title: LangChain基础的LLM类1(BaseLanguageModel)
aliases: [langchain, llm, baselanguagemodel]
tags: [langchain, llm]
created: 2026-03-19
---

# LangChain基础的LLM类1(BaseLanguageModel)

本文档介绍`BaseLanguageModel`类的核心方法。

> 关联笔记：[[langchain基础的LLM类2(BaseLLM)]] | [[langchain基础的LLM类3(LLM)]] | [[langchain基础的LLM类4(LLM实例)]] | [[langchain基础的LLM类5(调用)]]

## 核心方法

`generate_prompt`：

```python
def generate_prompt(
	self,
	prompts: List[PromptValue],
	stop: Optional[List[str]] = None,
	callbacks: Callbacks = None,
	**kwargs: Any,
) -> LLMResult:
```

这个方法是抽象方法，需要子类来实现，功能是通过提示词调用llm并返回输出：

1. `prompts`是一个可换成字符串和`messages`类的元素的列表
2. `stop` 生成时使用的停用词。模型输出在第一次出现这些子字符串中的任何一个时被截断
3. `callbacks` 回调函数
4. `kwargs` 其他参数

`agenerate_prompt`：

```python
async def agenerate_prompt(
	self,
	prompts: List[PromptValue],
	stop: Optional[List[str]] = None,
	callbacks: Callbacks = None,
	**kwargs: Any,
) -> LLMResult:
```

是`generate_prompt`的异步调用。

## 预测方法

`predict` `predict_messages` `apredict` `apredict_messages`：这四个方法是需要子类实现的抽象方法，都是处理raw数据。

## Token相关方法

- `get_token_ids`：把str转换成token的方法，输出是`List[int]`
- `get_num_tokens`：计算token的长度
- `get_num_tokens_from_messages`：通过输入的messages计算输入的tokens
