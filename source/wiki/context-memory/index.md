---
title: 上下文与记忆导读
description: 按上下文构成、过载与记忆机制的顺序阅读现有文章。
collection:
  profile: wiki
  id: context-memory
permalink: wiki/context-memory/
---

Agent 每一轮都要决定把哪些信息送回模型。这条路径先建立“上下文里有什么”的认识，再看内容不断增长时的问题，最后理解记忆如何留存和回访。

1. [上下文构成](context/)：识别请求里的工具声明和消息历史。
2. [上下文过载](rot/)：观察信息量增长后需要控制的环节。
3. [Pi 记忆机制](memory/)：区分当前会话与持久化信息。

还没建立 Agent 运行过程的整体印象，可以先读[Agent 基础](../agent-foundations/)。
