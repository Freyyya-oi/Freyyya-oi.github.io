---
title: LangGraph
date: 2026-12-05
description: 对照 Pi Agent 与 LangGraph，理解状态、节点、边和人类介入如何组织 Agent 流程。
categories: Agent 编排
tags:
  - LangGraph
  - ReAct
---

# LangGraph



> LangGraph 是什么？——可以理解LangGraph为一种低层编排框架，它把ReAct循环的各环节解耦，并通过图结构来组织agent搭建中的各个流程对象
> 

# 一、ReAct循环（Agent\-loop）实现

> Pi vs 基于LangGraph实现
> 

```markdown
以下面这个例子举例：
**用户指令："请帮我生成并发布一份项目方案。"**
可用工具：
1. `write_draft`（撰写方案）：生成初版方案，或根据质检意见重写方案。
2. `review_draft`（质检评估）：评估当前方案是否达标（模拟第一版细节不足返回 `rejected` 打回重写，第二版通过返回 `approved`）。
3. `publish_doc`（正式发布）：质检通过后，正式对外发布方案。

业务红线：`publish` 属于对外产生不可逆影响的交付动作，必须经过人工审批（Human\-in\-the\-loop）确认后才能执行。
```

## 1\.1 在 Pi 中实现

> 底层引擎通过嵌套的 `while` 循环控制每一轮执行与状态变更，状态管理、人工审批耦合在loop流程中

```TypeScript
import { Agent } from "@earendil-works/pi-agent-core";
import { getModel } from "@earendil-works/pi-ai";
import { Type } from "@sinclair/typebox";

// 1. 【业务动作全包装成 Tool】：Pi 没有图节点，只能把每个业务环节变成工具交给模型自选
const writeDraftTool = {
  name: "write_draft",
  description: "撰写或根据修改意见重写方案初稿",
  parameters: Type.Object({ feedback: Type.Optional(Type.String()) }),
  execute: async (_id, { feedback }) => ({
    //返回值
    content: [{ type: "text", text: feedback ? `根据意见重写后的方案v2` : `初版方案v1` }],
  }),
};

const reviewDraftTool = {
  name: "review_draft",
  description: "对当前方案进行质检评估，返回 approved 或 rejected",
  parameters: Type.Object({ draft: Type.String() }),
  execute: async (_id, { draft }) => {
    const passed = draft.includes("v2"); // 模拟第一版打回，第二版通过
    return {
      content: [{ type: "text", text: passed ? "status: approved" : "status: rejected (细节不足)" }],
    };
  },
};

const publishTool = {
  name: "publish_doc",
  description: "质检通过后，正式对外发布方案",
  parameters: Type.Object({ draft: Type.String() }),
  execute: async (_id, { draft }) => ({
    content: [{ type: "text", text: `已正式发布：${draft}` }],
  }),
};

// 2. 【组装单 Agent 并挂载审批钩子】：所有流程推进全靠底层 while 循环
const agent = new Agent({
  initialState: {
    systemPrompt: "你负责方案发布：必须先调 write_draft 写稿，再调 review_draft 质检；若 rejected 必须重新写稿；只有 approved 才能调 publish_doc。",
    model: getModel("openai", "gpt-4o"),
    tools: [writeDraftTool, reviewDraftTool, publishTool],
  },
  // 【人工审批点】：必须在底层引擎执行工具前用钩子阻塞当前进程等待人类确认
  beforeToolCall: async ({ toolCall }) => {
    if (toolCall.name === "publish_doc") {
      const approved = await askHumanInTerminal("方案质检已通过，是否确认对外发布？"); // 进程在此死等
      if (!approved) return { block: true, reason: "人类取消了发布" };
    }
  },
});

// 启动运行：至于模型会不会严格按“写->审->改->发”顺序走，全靠 Prompt 约束和模型自觉
await agent.prompt("请帮我生成并发布一份项目方案");
```

```TypeScript
// 用agent.prompt() 时，Pi 引擎内部实际运行的while 循环
async function AgentLoop(state, userPrompt) {
  // 把用户这一轮的输入追加进对话历史，之后每一轮模型调用、工具结果回填，都往这个 messages 里追加，形成上下文。
  state.messages.push({ role: "user", content: userPrompt });

  // 每转一圈 = 模型执行一次ReAct，模型自己决定这一轮是调工具（工具顺序也是模型决定），还是直接结束
  while (true) {
    // 1：让模型基于当前完整对话历史做决策，返回的 response 是一条 assistant 消息，content 里可能混着 text 和 toolCall。
    const response = await streamAssistantResponse(state.messages, state.tools);
    state.messages.push(response);

    // 2：检查模型这轮有没有要调工具，过滤出 type === "toolCall" 的项
    const toolCalls = response.content.filter((c) => c.type === "toolCall");
    // 如果没有任何工具调用，模型认为任务已完成，跳出 while，整个 AgentLoop 结束。
    if (toolCalls.length === 0) break;

    // 3：逐个处理工具调用
    for (const toolCall of toolCalls) {
      //调用 beforeToolCall 钩子，执行用户审批
      const hookResult = await beforeToolCall({ toolCall });

      // 根据审批结果判断继续执行还是拒绝：
      const result = hookResult?.block
        ? { content: [{ type: "text", text: hookResult.reason }], isError: true }
        : await findTool(toolCall.name).execute(toolCall.id, toolCall.arguments);

      // 4：手动回填工具结果，回填后，while 进入下一轮，模型带着「工具执行结果」继续思考。
      state.messages.push({ role: "toolResult", toolCallId: toolCall.id, ...result });
    }
    // 结束 → 回到 while 顶部，模型继续决策，直到某轮不再调工具。
  }
}
```

## 1\.2 基于LangGraph 实现

> 基于声明式图结构的编排
> 

```Python
from typing import Annotated, TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.graph.message import add_messages
from langgraph.checkpoint.memory import MemorySaver
from langgraph.types import interrupt

# 1. 【解耦状态与合并规则】：定义全局账本，messages 自动只追加，status 自动覆盖
class WorkflowState(TypedDict):
    messages: Annotated[list, add_messages]
    status: str
    retry_count: int

# 2. 【解耦节点逻辑】：每个节点只做一件事，只返回“增量更新字典”
def writer_node(state: WorkflowState):
    # 调用大模型写方案...
    return {"messages": ["初版方案已生成"], "retry_count": state.get("retry_count", 0) + 1}

def reviewer_node(state: WorkflowState):
    # 评估节点，评估模型方案（可能是确定性规则评估或者另外一个llm评估）...
    if state["retry_count"] < 2:
        return {"status": "rejected", "messages": ["细节不足，打回重写"]}
    return {"status": "approved"}

def publish_node(state: WorkflowState):
    # 【人工审批点】：运行到这里自动存盘挂起，等待人类传入批准信号后再继续！
    human_decision = interrupt("方案质检已通过，是否确认对外发布？")
    if human_decision == "yes":
    #yes之后可以视作正式交付（publish之后开始对真实世界产生影响且无法撤回）
        return {"messages": ["已正式发布！"]}
    return {"messages": ["人类取消了发布"]}

# 3. 【解耦流转路由】：根据最新 State 决定箭头指向哪
def route_after_review(state: WorkflowState):
    if state["status"] == "rejected":
        return "writer"   # 箭头指回上游，形成闭环！
    return "publish"

# 4. 【像搭积木一样编译图，并挂载持久化插件】
builder = StateGraph(WorkflowState)
builder.add_node("writer", writer_node)
builder.add_node("reviewer", reviewer_node)
builder.add_node("publish", publish_node)

builder.add_edge(START, "writer")
builder.add_edge("writer", "reviewer")
#条件边
builder.add_conditional_edges("reviewer", route_after_review)
builder.add_edge("publish", END)

# 挂上 Checkpointer，持久化记忆存档、提供断点恢复能力
app = builder.compile(checkpointer=MemorySaver())/
```

可视化图结构流程为：

![LangGraph可视化](/images/LangGraph可视化.png)

上面两段代码对比可以发现，Pi的agent\-loop依赖于底层引擎内置的 `while (true)` 隐式驱动。每一轮循环都需要重新请求大模型判断下一步调用哪个工具，直到模型返回空的 `toolCalls` 才 `break` 退出，整个ReACt循环的控制完全依赖LLM；

而在LangGraph框架下，循环是通过条件路由函数 `route_after_review` 返回上游节点名（`"writer"`）实现的，它把pi中耦合在while循环中的流程对象进行解耦（node、edge、states），使得ReAct流程可以被编排为显示的有向状态图，使得React循环受控。

---

# 二、LangGraph的解耦机制

> LangGraph将loop的流程对象解耦为：`State`、`Node`、`Edge` 

## 2\.1 State

> 整张状态图（Graph）在运行期间维护的一份**全局结构化数据字典（内存数据结构）**，所有节点（Node）和路由函数（Edge）都共同读取和更新State。
> 

#### **存储**

1. **上下文（**`messages`**）**：对应 Pi 里的 `state.messages` 数组。记录用户和LLM的纯文本对话，按时间线顺序记录LLM发起的工具调用指令（`tool_calls`）、工具返回的执行结果（`toolResult`）、以及各业务环节生成的中间内容。

2. **业务控制状态（自定义业务字段，如 **`status`**、**`retry_count`**）**：这是 LangGraph 新增的能力（Pi 中不存在这类字段）。在 Pi 中，引擎只维护固定的 `messages` 数组，开发者无法定义业务字段，只能把进度文本混在聊天记录里让模型自己猜，或者在外部代码中自己写变量维护；而 LangGraph 允许直接在 `State` 中定义与 `messages` 平级的显式业务字段（如用 `status` 记录质检状态、`retry_count` 记录打回次数），专门供条件路由边（Edge）做精准的流程控制。

#### **它如何同时管理这两类数据？（Reducer 机制）**

> **Reducer 机制**：节点算完后不返回整个 `State`，只需返回局部增量字典。底层引擎根据字段声明的 Reducer 规则自动合并——例如`messages` 字段（配置了 `add_messages` 规则），执行只追加（Append\-Only）操作。业务状态字段（未配置特殊规则，（如`status` 、`retry_count`）默认直接覆盖更新。

以第一部分的“生成并发布项目方案”为例，观察从启动到结束，`State` 中的上下文（`messages`）**和**业务状态（`status`、`retry_count`）是如何同步演进的：

> 为了简单，这里仅演示 `messages`（追加）和 `status`（覆盖）。但在真实业务中，`State` 里通常有十几个并行流转的业务字段，不同字段可以绑定完全不同的 Reducer（归约）规则（追加、覆盖、累加、去重），使得当多个分支节点同时跑完并各自返回更新结果时，引擎能够按照预设规则自动合并这些数据，防止多路并发写入时发生数据相互覆盖或状态冲突。（例如：在撰写方案前同时派发 3 个分支节点并行检索竞品、报价和合规资料，它们各自返回局部更新时，绑定了列表拼接与数值累加 Reducer 的 `collected_docs` 和 `total_cost` 字段会自动把三路结果合并成完整资料列表与总费用，而不会发生后完成分支覆盖先完成分支的数据冲突。）

**0-初始启动（输入用户指令）**

```JSON
{
  "messages": [
    {
      "role": "user",
      "content": "请帮我生成并发布一份项目方案"
    }
  ],
  "status": "",
  "retry_count": 0
}
```

1-执行 writer_node（读取用户需求，生成初版方案，返回增量更新）

```JSON
{
  "messages": [
    {
      "role": "user",
      "content": "请帮我生成并发布一份项目方案"
    },
    {
      "role": "assistant",
      "content": "初版方案v1" // add_messages 规则：自动追加到列表末尾
    }
  ],
  "status": "",
  "retry_count": 1 // 默认规则：直接覆盖原值 0 -> 1
}
```

2-执行 reviewer_node

```JSON
//首次质检不通过，返回打回状态与修改意见，随后路由边 route_after_review 读到 "rejected" 指回 "writer"
{
  "messages": [
    {
      "role": "user",
      "content": "请帮我生成并发布一份项目方案"
    },
    {
      "role": "assistant",
      "content": "初版方案v1"
    },
    {
      "role": "user",
      "content": "质检意见：细节不足，打回重写" // add_messages 规则：追加打回意见作为下一轮上下文
    }
  ],
  "status": "rejected", // 默认规则：直接覆盖 "" -> "rejected"
  "retry_count": 1
}
```

3-再次执行 writer_node（根据意见重写）

```JSON
// 读取完整历史和质检意见，生成第二版方案 
{
  "messages": [
    {
      "role": "user",
      "content": "请帮我生成并发布一份项目方案"
    },
    {
      "role": "assistant",
      "content": "初版方案v1"
    },
    {
      "role": "user",
      "content": "质检意见：细节不足，打回重写"
    },
    {
      "role": "assistant",
      "content": "根据意见重写后的方案v2" // add_messages 规则：继续追加新版方案
    }
  ],
  "status": "rejected",
  "retry_count": 2 // 默认规则：直接覆盖 1 -> 2
}
```

4-再次执行 reviewer_node（第二次质检，通过）

```JSON
// 二次质检通过，本次只更新 status，随后路由边 route_after_review 读到 "approved" 放行去 "publish"
{
  "messages": [
    {
      "role": "user",
      "content": "请帮我生成并发布一份项目方案"
    },
    {
      "role": "assistant",
      "content": "初版方案v1"
    },
    {
      "role": "user",
      "content": "质检意见：细节不足，打回重写"
    },
    {
      "role": "assistant",
      "content": "根据意见重写后的方案v2"
    }
  ],
  "status": "approved", // 默认规则：直接覆盖 "rejected" -> "approved"
  "retry_count": 2
}
```

5-执行 publish_node（人工审批与最终交付）

```JSON
// publish_node 执行完毕后、
//触发 interrupt() 挂起，等待人类传入 "yes" 后，正式发布并追加交付回执流程走向 END
{
  "messages": [
    {
      "role": "user",
      "content": "请帮我生成并发布一份项目方案"
    },
    {
      "role": "assistant",
      "content": "初版方案v1"
    },
    {
      "role": "user",
      "content": "质检意见：细节不足，打回重写"
    },
    {
      "role": "assistant",
      "content": "根据意见重写后的方案v2"
    },
    {
      "role": "assistant",
      "content": "已正式发布：方案v2" // add_messages 规则：追加最终交付回执
    }
  ],
  "status": "approved",
  "retry_count": 2
}
```

如果开启了 `Checkpointer` （持久化记忆）落盘，数据库表里除了存储上面这整块纯业务 `State` JSON 之外，框架会在外层元数据列额外记录 `thread_id`、`checkpoint_id` 以及当前暂停在哪个节点名称如 `next: ["publish"]`，用于实现断点恢复。

- **`thread_id`**（会话线程号）：每一次独立的业务流程都有一个唯一的存档编号（例如 `session_001`）
- **`checkpoint_id`**：图每走完一个Node，Checkpointer 就会自动拍一张快照并生成一个新的 `checkpoint_id` 存进数据库。这不仅能实现从**最新断点**恢复，还能让用户随时指定历史上的某一个 `checkpoint_id` 回到过去修改参数后分叉重跑。
- **`next: ["publish"]`**（下一站指针）**：记录了进程挂起或崩溃前，**正准备执行但还没执行的那一个节点名称**。当数小时后人类审批通过、或者服务器重启恢复时，引擎从数据库捞出这条记录，直接顺着 `next` 指针原地唤醒 `publish_node` 继续往下跑，而不会从头把 `writer` 和 `reviewer` 再跑一遍。

代码示意：

```JSON
{
  // 【外层元数据区】：框架自动管理，绝不混入你的 WorkflowState
  "config": {
    "configurable": {
      "thread_id": "session_20261125_001", // 区分是哪一个独立会话线程
      "checkpoint_id": "1ef9a8b2-0004-6c30" // 当前这一步快照的唯一存档编号
    }
  },
  "next": [
    "publish" // 记录下一站要唤醒的节点名（用于中断后精准原地复活）
  ],

  // 【内层业务 State 区】：嵌套在 values 这一个字段里
  "values": {
    "messages": [
      {
        "role": "user",
        "content": "请帮我生成并发布一份项目方案"
      },
      {
        "role": "assistant",
        "content": "初版方案v1"
      },
      {
        "role": "user",
        "content": "质检意见：细节不足，打回重写"
      },
      {
        "role": "assistant",
        "content": "根据意见重写后的方案v2"
      },
      {
        "role": "assistant",
        "content": "已正式发布：方案v2"
      }
    ],
    "status": "approved",
    "retry_count": 2
  }
}
```

## 2\.2 Node

> 在代码层面，Node 就是一个接收当前全局 `State`、执行单一具体动作、并返回“局部增量更新字典”的***函数***。与 Pi 把整套流程塞进一个连续运转的 `while` 循环不同，单个标准 Node 内部没有任何外部流程循环。它只管接收当前 `State` 里的最新数据，负责完成当前这一步的确定性动作（调一次 LLM、跑一次工具、执行一段业务校验代码或触发人工审批），干完就交回增量字典并退出。
> 

#### Node可以是什么？

在搭建状态图时，以下各类业务元素都可以被封装为一个 Node：

- **大模型推理节点**：负责内容生成、意图识别、总结提炼或决定是否调用工具。

- **工具 / 外部接口节点**：负责执行本地函数、查询数据库、检索知识库或调用外部业务 API（如查订单接口、正式发布接口）。

- **规则校验 / 质检评估节点**：负责对上一环节的产出进行打分或合规检查，输出用于分支路由的状态标记（如 `reviewer_node`）。

- **人工审批卡点节点**：专门用于在高危操作前触发 `interrupt()` 存盘挂起、等待人类确认的拦截节点（如 `publish_node`）。

- **独立子 Agent（Subgraph）**：封装了完整局部循环的专职角色节点（如独立的调研员 Agent 节点）。

#### Node内部有什么

> 把一个 Node 看作一个普通的函数黑盒，它只做三件事：接收全局 `State` $\rightarrow$ 顺序执行里面的代码 $\rightarrow$ 返回增量字典。
> 

根据代码里实际执行的内容，Node 内部有 3 种运行形态：

- **纯代码 Node（0 次 LLM 交互）**：完全不调用大模型，内部只跑确定的本地程序逻辑。例如用 `if/else` 规则做状态校验（如代码里的 `reviewer_node` 判断重试次数）、执行 SQL 查数据库、或触发 `interrupt()` 挂起等待人工审批后调用外部发布接口。

- **单次 LLM 调用 Node（1 次请求 \+ 1 次响应，无内部循环）**：读取 `State` 里的上下文发 1 次 API 请求给大模型，拿到回复后立刻退出。哪怕模型回复的是“我要调用某个工具（`tool_calls`）”，这个 Node 也不会在内部自己跑工具，而是把这条指令吐出去交给外部的路由边决定下一步。

- **子图 Node（Subgraph —— 内部嵌套一套小型“引擎 \+ LLM”闭环）**：当某个环节属于专职岗位的内部多轮试错时（例如写手在出初稿前需要自己内部循环搜索 3 次资料并整理），可以把另一张完整的状态图（或封装好的小 Agent）当作一个大 Node 塞进主图。它内部自己跑完多轮“思考 $\leftrightarrow$ 调工具”小循环后，再一次性把最终成果交回主图，从而将中间杂乱的试错过程与主流程物理隔离。

***在每个Node中，根据当前node所处的环节，可以在函数中自行设计调用哪个厂商的模型***

## 2\.3 Edge

> Edge就是把这些孤立节点连接成完整业务流程的“流转规则”。在 LangGraph 中，Node 自己完全不知道干完活后下一步该交给谁，所有流转方向全部由外部声明的 Edge 统一控制。
> 

#### 两种Edge

**普通边（**`edge`）

- **作用**：只要上游节点干完活，100% 必定流向指定的下一个节点，没有任何商量余地（例如 `tools` 执行完后，100% 指回 `agent` 汇报结果）。

- **实例（第一部分代码）**：
- `builder.add_edge(START, "writer")`：任务启动后，第一步无条件进入撰写节点。
    
- `builder.add_edge("writer", "reviewer")`：只要初稿写完，100% 必须送去质检节点，大模型绝对没有机会跳过质检直接发布。
    
- `builder.add_edge("publish", END)`：发布动作完成后，流程直接结束。

**条件边（**`conditional_edges`）

> 动态决策分叉口，通过独立的路由函数检查最新 `State` 后决定下一步
> 

- **作用**：在节点出口处挂载一个独立的**路由判断函数（Router）**。该函数会读取刚刚更新好的最新 `State`，根据业务字段的值决定下一步跳转的目标节点名称。

- **实例（第一部分代码中的 **`route_after_review`）：

```Python
def route_after_review(state: WorkflowState):
    if state["status"] == "rejected":
        return "writer"   # 质检不通过，路由指回撰写节点
    return "publish"      # 质检通过，路由放行至发布节点
```

质检节点（`reviewer_node`）干完活退出后，路由函数检查 `state["status"]`：如果是 `"rejected"` 就把流程打回给 `"writer"`，如果是 `"approved"` 就放行去 `"publish"`。

# 三、基于LangGraph的实现

## 3\.1 Tool Calling 

> 在 LangGraph 中，Tool Calling 是通过“决策 Node \+ 工具 Node \+ 条件回环 Edge”显式编排出来的
> 

#### Tool Calling 最小拓扑结构

> 用 `agent`（大模型推理节点）和 `tools`（工具执行节点 `ToolNode`），配合一条条件路由边（`tools_condition`）和一条回环普通边构成的最小闭环
> 

最小闭环为：

- **模型（****`agent_node`****）**：在推理节点内部通过 `llm.bind_tools(tools)` 挂载工具清单。模型推理后，若决定调工具，会返回包含 `tool_calls` 字段的 `Message` 并退出当前节点。

- **条件路由分流（****`Conditional Edge`****）**：在 `agent_node` 出口挂载路由函数（官方内置了现成的 `tools_condition`）。检查最后一条消息是否包含 `tool_calls`：

    - 有 `tool_calls` $\rightarrow$ 路由转向工具执行节点（`"tools"`）；

    - 无 `tool_calls` $\rightarrow$ 说明模型已总结出最终答案，路由转向 `END`。

- **工具执行与回环（****`ToolNode`**** \+ ****`Normal Edge`****）**：使用 LangGraph 预置的 `ToolNode(tools)` 自动解析并并行/串行执行工具（无需手写 `for` 循环遍历），将结果包装为 `ToolMessage` 追加进 `State["messages"]`；随后通过一条普通边 `add_edge("tools", "agent")` 指回上游，让模型带着工具结果继续下一轮思考。

![Tool calling示意](/images/LangGraph_Tool_calling.png)

#### 解耦后的工程价值

- **工具权限隔离更加方便**：因为“决定调工具”和“执行工具”被拆成了两个独立节点，开发者可以在进入 `ToolNode` 之前插入条件边或审批卡点，做到**只拦截高危工具（如删库、打款），放行只读工具（如查订单）**。

- **多轮试错隔离**：如果某类工具调用非常繁琐（如连续搜索 5 次资料），可将其封装为独立的 **Subgraph（子图节点）**，把中间杂乱的 `tool_calls` 记录锁在子图内部，只向主图交付最终结论，防止复杂任务的主上下文过长。

## 3\.2 状态管理

> LangGraph 中的状态管理与记忆设计（短期记忆与跨会话长期记忆）
> 
> 结合前面的state
> 

#### **短期工作记忆（****`State`**** \+ ****`Checkpointer`****）**

- `State` 负责维护图在运行期间的内存态数据；`Checkpointer`是挂载在编译时的检查点引擎会在每走完一个节点后，自动将当前完整 `State` 连同外层元数据（`thread_id`、`checkpoint_id`、`next` 指针）拍快照存盘（详细过程见2\.1）。

- **作用**

    - 严格按单次会话线程（`thread_id`）隔离。在同一个会话内，支持断点恢复、人工审批挂起以及随时回退到历史某一步fork一个新的分支。

    - 当用户新开一个独立对话（传入新的 `thread_id`）时，这块记忆会按照`thread_id`隔离，与旧会话互不干扰。

#### **跨会话长期记忆（****`BaseStore`**** / ****`Store`****）**

- 独立于 `State` 之外的全局持久化键值/向量存储库，按 `(user_id, namespace)` 组织。

- 用来永久沉淀跨所有新旧会话的用户画像、偏好习惯与业务知识库。无论用户新开多少个会话，节点启动时都可以从 `Store` 检索出长期记忆并注入当前 `State`。

|**记忆层级**|**LangGraph 中的对应机制**|**物理介质与生命周期**|**核心作用**|
|---|---|---|---|
|**工作记忆**|运行中的内存 `State` 字典<br>|进程内存（RAM），单步执行期间流转|单步节点执行期间流转上下文与业务字段。|
|**单会话持久化记忆**|`Checkpointer`（按 `thread_id` 存快照）|硬盘/数据库，支撑断点续跑、审批挂起与fork分支|每走完一个节点自动拍快照存盘，支撑断点续跑、审批挂起、Fork旧对话生成新分支；新开对话（新 `thread_id`）则重置隔离。 |
|**跨会话长期记忆**|`Store`（按 `user_id` 跨线程共享）|硬盘/向量数据库，永久沉淀跨会话偏好与知识|独立于 `State` 之外，永久沉淀跨所有新旧会话的用户画像、偏好习惯与知识库，新会话启动时按需检索注入 `State`。|

---

## 3\.3 Human\-in\-the\-loop

> 相比 Pi 在 `while` 循环里依靠 `beforeToolCall` 钩子强行阻塞等待（期间整个后端进程和内存必须一直挂着不能释放——浪费进程资源）；LangGraph 借助`Checkpointer` 每步自动存盘快照，使节点交界处成为可控可恢复的断点（不用死等，可以释放服务器进程，待人类数小时后审批完成再从快照原地唤醒继续执行即可）
> 

#### 底层运行机制

1. **触发挂起（****`interrupt`****）**：当流程走到高危节点（如 `publish_node`）执行 `human_decision = interrupt("是否确认发布？")` 时，引擎立即将当前完整 `State` 快照写入 `Checkpointer`（记录 `next: ["publish"]`），随后**直接终止并释放当前 Python 进程资源**，把提示信息抛给前端界面。

2. **传入决策恢复（****`Command(resume=...)`****）**：哪怕数小时后人类管理员才在前端点击“同意”，外部接口只需携带原 `thread_id` 调用 `app.invoke(Command(resume="yes"), config)`。引擎从数据库捞出快照、唤醒 `publish_node`，并将 `"yes"` 作为 `interrupt()` 的返回值就可以继续往下执行。

#### 人类介入的三种常见形态

依托`Node`与全局 `State` 快照，人类不仅能做简单的“同意/拒绝”，还能以以下方式介入控制流：

|**介入形态**|**核心机制**|**业务场景举例**|
|---|---|---|
|**审批放行**<br>**（Gatekeeper）**|仅根据 interrupt\(\) 收到的人类“批准”或者“拒绝”决定继续或中止|publish\_node 挂起，管理员点击 "yes" 后正式调用外部发布 API；点击 "no" 则直接流向 END 取消发布。|
|**篡改状态后放行**<br>**（State Editor）**|暂停期间人类在前端表单改好字段，后端先调用 `app.update_state()` 直接改写快照里的 `State` 字段，再传入 `Command(resume="yes")` 恢复执行。|管理员在审批界面发现方案标题或预算金额有误，直接改写 State 中的字段值，后续节点拿着人类修改后的新数据继续执行。<br>|
|**意见反馈与打回闭环**<br>**（Feedback Loop）**<br>|暂停期间人类在前端输入修改意见，后端调用 `app.update_state()` 把意见追加进 `State["messages"]` 并将 `status` 改为 `"rejected"`，恢复后由条件边指回上游节点。|管理员审批时选择“打回并补充合规条款”，系统将人类意见写入上下文并把 status 改为 "rejected"，路由边直接将流程打回 writer\_node 重新改稿。|

---

# 四、纯自主 ReAct vs 半自主ReAct

> 需要“模型自主、多轮地探测外部只读世界”的环节才 agent 化；需要“确定性、可审计、有事实约束”的环节全部留在 Workflow。
> 

## 4\.1 纯自主ReAct模式 vs 半自主可控状态机

1. **纯自主 ReAct（如 Pi）**：在任务触发后，下一步调用哪个工具、调用几次、何时停止，完全依赖大模型在训练阶段习得的 Tool Calling 概率预测（通过输出工具调用特殊控制符或结束符决定）；底层引擎（`while` 循环）不干预路由决策，仅负责截获模型输出的工具指令、在本地执行对应函数，并将结果回填至上下文后继续发起下一轮推理。

2. **半自主 ReAct（基于 LangGraph 编排）**：可以理解为由“**工作流** \+ ** LLM **”组合的受控状态机，Node和edge负责道路设计，LLM在他们设计的路上自主驾驶

    > 宏观流程受控，微观推理自主\(基于LangGraph的loop实现是可以受控的（自主程度取决于怎么设计）\)
    > 
    
    - **工作流（Graph 的 ****`Node`**** 与 ****`Edge`**** 拓扑）**：规定宏观流程的流转路径与业务边界。包括强制的前置执行顺序、条件分支、打回重写的循环次数上限，以及高危操作前的 `interrupt()` 人工审批断点。
    
    - **LLM（推理 ****`Node`**** 内部调用的大模型）**：在工作流划定的单个`Node`内部，负责非确定性的语义理解、内容生成、综合判断，以及局部自主决策需要调用哪些工具来获取信息。
    
3. **在复杂企业业务中纯自主 ReAct的风险**：

    - **步骤漏跑（越过红线）**：即使提示词写了“先查政策再退款”，模型仍可能因上下文变长、注意力稀释而直接调用退款工具。

    - **盲目死循环**：工具报错或查无数据时，模型可能连续多轮用完全相同的参数死磕，直到触发步数熔断烧光 Token。

    - **过早放弃或臆断**：初次检索没找到线索，直接偷懒停止调用工具并编造结论。

    - **人工介入成本高**：难以在长链路中途低成本暂停、跨小时等待人类审批与修改中间状态。

## 4\.2 举例：智能客服自动处理退款

以“用户发来投诉邮件要求退款”为例，对比两种范式的落地差异：

#### 在纯自主 ReAct 模式下（高风险）

系统将 `query_order`（查订单）、`check_policy`（查退款政策）、`execute_refund`（打款退款）3 个工具一股脑扔给模型，完全祈祷模型自己按正确顺序调用。一旦遇到情绪激动或诱导性话术（Prompt Injection），模型可能跳过政策校验直接调用 `execute_refund` 造成资损。

#### 基于 LangGraph 的半自主ReAct模式下（高可控）

1. **强制前置排查（纯工作流 —— 零自主）**：

    - 收到退款请求后，图引擎不让模型自由选工具，而是用**普通边**强制串行执行：`节点 A（查订单数据库）` $\rightarrow$ `节点 B（查退款政策库）`。这两步是写死的铁律，模型绝对无法跳过。

2. **局部智能分析（纯 AI 推理 —— 受控自主）**：

    - 订单与政策数据全部落入 `State` 后，进入 `节点 C（理赔分析 AI 节点）`。此时放开大模型能力：综合阅读用户非结构化投诉邮件、订单流水和政策条文，推理判断是否符合退款条件、计算应退金额，将结构化结论（`can_refund: True, amount: 500`）写回 `State`。

3. **规则分流与强制人工审批（纯工作流 \+ 人类接管）**：

    - `节点 C` 算完后，外层**条件边**接管路由：

        - 若退款金额 $\le 50$ 元 $\rightarrow$ 自动路由至 `节点 D（自动打款）` 极速闭环；

        - 若退款金额 $> 50$ 元 $\rightarrow$ 强制路由至 `节点 E（人工审批卡点）`，触发 `interrupt()` 存盘挂起。

    - 人类主管在后台看到完整的订单、政策与 AI 分析报告后，可直接点“批准”，或把金额从 `500` 改为 `300` 后放行，甚至输入“需补充物流凭证”打回给上游重算。

## 4\.3 面向实际场景的Agent实现设计

> **用工作流（Graph 的固定边与条件边）画好高速公路的护栏和红绿灯，让 AI（Node 内部的模型推理）在车道里面自由驾驶。**

面向复杂场景时，在agent的设计阶段，有以下设计原则需要遵守：

1. **如果动作会对现实世界产生不可逆的外部副作用**（如对外发布内容、发送正式邮件、资金打款、修改生产数据库），则必须单独拆为独立环节，并在执行前强制加入人工审批，绝不允许模型自动直接触发。

2. **如果某一步有明确的客观规则或固定公式**（如查数据库、按金额阈值分流、校验字数与字段格式），则直接用确定性工作流代码实现，不调用大模型，保证零模型成本、响应快与 100% 准确率。

3. **如果业务合规要求多个环节必须按固定顺序执行**（如必须先查订单、再核对政策、质检通过后才能发布），则必须在工作流路径中强制写死先后顺序，不能靠系统提示词依赖模型自觉遵守。

|划分维度|归【工作流（Graph 节点与边）】管|归【AI（Node 内部模型推理）】管<br>|
|---|---|---|
|**1\. 确定性与容错率**|**100% 确定、不容犯错的刚性步骤**（身份鉴权、数据库读写、资金打款接口、固定公式计算）|**规则模糊、依赖语义理解的柔性步骤**（理解用户长文本情绪与真实诉求、比对复杂条款与事实）|
|**2\. 合规与安全红线**|**前置必经顺序与高危拦截**（用普通边锁死前置查询顺序；超额触发 `interrupt()` 人工审批）|**无副作用的信息搜集与方案起草**（自主决定检索关键词、生成安抚邮件草稿或诊断建议）|
|**3\. 成本与延迟控制**|**能用纯代码/SQL 解决的判断**（正则提取单号、判断金额 $> 50$ 走分支——0 Token 成本、毫秒响应）|**必须靠语言能力与常识推理的动作**（多篇文档提炼摘要、综合零散日志定位根因）|
|**4\. 闭环自愈边界**|**最大重试上限与兜底熔断**（条件边限定质检打回最多 3 次，超限强制转人工防死循环烧钱）|**局部试错与自我修正**（根据报错日志改写 SQL 或调整参数重新查询）|



