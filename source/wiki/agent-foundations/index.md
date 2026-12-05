---
title: Agent 基础导读
description: 按运行循环、工具调用和流程编排的顺序阅读现有文章。
collection:
  profile: wiki
  id: agent-foundations
permalink: wiki/agent-foundations/
---

这条路径回答一个问题：模型怎样从一次文字生成，变成能够反复观察、调用工具并推进任务的 Agent？三篇原文保留在博客中，导览只说明阅读顺序。

1. [运行循环](loop/)：先辨认模型与本地运行引擎各自做什么。
2. [工具调用](tools/)：再看工具声明、调用参数与结果如何交接。
3. [流程编排](orchestration/)：最后比较循环式实现和显式状态图。

如果在阅读时不清楚历史消息如何传回模型，可转到[上下文与记忆](../context-memory/)。
