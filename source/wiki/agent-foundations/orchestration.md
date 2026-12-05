---
title: 流程编排
description: 对照 Agent Loop 与 LangGraph 的组织方式。
collection:
  profile: wiki
  id: agent-foundations
permalink: wiki/agent-foundations/orchestration/
---

当任务需要分支、暂停或恢复时，除了单次工具调用，还要说明状态如何更新、下一步由谁决定。原文以 Pi Agent 和 LangGraph 为例，讨论状态、节点、边与人类介入。

**原文：**[LangGraph](/2026/12/05/LangGraph/)

如果需要回看每一轮送入模型的信息，接着阅读[上下文构成](../../context-memory/context/)。
