---
title: Agent 入门导读
description: 按运行循环、工具调用、上下文与记忆的顺序阅读入门文章。
collection:
  profile: wiki
  id: agent-foundations
permalink: wiki/agent-foundations/
---

这条路径回答一个问题：模型怎样从一次文字生成，变成能够反复观察、调用工具并推进任务的 Agent？五篇原文保留在博客中，导览只说明阅读顺序。

1. [运行循环](loop/)：先辨认模型与本地运行引擎各自做什么。
2. [工具调用](tools/)：再看工具声明、调用参数与结果如何交接。
3. [上下文构成](context/)：识别请求里的工具声明和消息历史。
4. [上下文过载](rot/)：观察信息量增长后需要控制的环节。
5. [Pi 记忆机制](memory/)：区分当前会话与持久化信息。

完成入门路径后，再读[流程编排](../context-memory/)了解 LangGraph。
