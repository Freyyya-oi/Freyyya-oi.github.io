---
title: Tool Calling
date: 2026-12-05
description: 以 Pi Agent 为例，整理工具的类型、调用对象和请求响应过程。
categories: Agent 基础
tags:
  - Tool Calling
  - Pi Agent
---

# Tool Calling

> 大语言模型本质上是无状态的文本预测器，无法直接操作文件、查询数据库或调用业务 API。

> **Tool Calling（工具调用）** 就是让单 Agent 具有工具调用能力 

## 一、Pi Agent 中的Tool

> 手脚有哪些？从哪来？
> 

### 工具类型（内置工具\+外接工具）

![工具类型](/images/tool_stype.png)

#### **内置工具**

> 内置工具默认常驻在请求体的顶层`tools` 字段中，数量过多会稀释模型注意力并引发工具选择幻觉。因此内置工具的设计须遵循克制、原子正交、高频刚需的原则。
> 

根据不同的业务定位，不同agent配置的内置工具不同：

**垂直编程类 Agent（如Pi、Claude Code）：**

编程场景的基本呼吸动作比较收敛，Pi 内置了 4 个原子工具：

- **`read_file`**（分页读取文件）：
    - **场景**：排查 Bug 时查看源码或日志。
    
    - **工程细节**：必须内置 `offset`（起始行）和 `limit`（读取行数）分页参数，防止模型一口气读取 5 万行大文件瞬间撑爆上下文。
    
- **`write_file`**（全量新建/覆写文件）：
    - **场景**：初始化新项目文件、生成配置文件或从零编写独立脚本。
    
- **`edit_file`**（局部替换）：
    - **场景**：修改一个 1000 行代码文件中的某 3 行 Bug。
    
    - **工程价值**：如果不内置 `edit_file` 只靠 `write_file`，模型每次改 1 行代码都要把 1000 行全文重新输出一遍——既极其浪费输出 Token 和时间，又容易在重写过程中写漏代码。
    
- **`bash`**（终端命令执行）：
- **场景**：运行单元测试、执行 `git status/diff`、安装依赖、全局正则搜索（`grep`）或调用本地 CLI 工具。
    
- **工程价值**：`bash` 是单 Agent 的“万能兜底手脚”，配合 `Skills` 操作手册，模型可以直接通过命令行完成海量长尾任务，无需为每个命令行工具单独写专用接口。

**企业级业务 / 通用问答类 Agent（如智能客服、BI 数据助手）**

如果落地场景不是写代码，而是企业内部业务处理，工程上通常会配置以下 3 类内置基础工具：

- **`search_knowledge`**（静态知识库检索 / RAG）：
    - **场景**：查询公司报销制度、产品售后政策、历史项目文档等**静态非结构化规则**。
    
- **`query_business_data`**（实时业务数据查询 API）：
    - **场景**：查询某个订单的实时物流状态、账户余额或工单进度等**动态结构化数据**（需与上面的 RAG 工具在 `description` 中划清排他边界）。
    
- **`request_human_approval`** / **`escalate`**（人工介入与转接）：
- **场景**：遇到高危资金退款或超出权限的客诉时，主动挂起当前流程并转交人工坐席处理。



#### 外接工具

> 外接工具用于承接**长尾需求、重型系统与企业私有生态**，遵循“按需外挂、动态接入”的原则。如果把成百上千个外部接口全部写死进内置工具箱，会瞬间撑爆上下文窗口并稀释模型注意力；因此 Pi 将高频原子动作留给内置工具，而把重型或私有能力通过标准协议在运行时动态挂载。
> 

**外接工具有哪些？**

**例如：企业内部业务与协作**

> 需要实时读写企业私有数据或联动跨团队工作流的任务（例如“查询研发部上月考勤数据，并自动在 Jira 创建跟踪工单”）
> 

- **典型工具**：内部关系型数据库查询（MySQL / PostgreSQL）、研发协同平台（GitHub / Jira / Notion）、企业核心业务系统（ERP / CRM / 订单与财务接口）。

- **核心价值**：内网数据库账号密码、SSO 鉴权凭证只留在内网服务侧，不暴露给云端大模型，满足企业数据不出域的安全合规要求。

### Agent Tool对象

> 在 Pi 的架构中，无论工具是**内置的**，还是通过 MCP 协议**外接的**，在进入`agent-loop`之前，都会被抽象成完全一致的数据结构——`AgentTool`对象，后续模型调用工具都按照Pi定义的这个AgentTool调用
> 

#### **Pi里的`AgentTool`对象**

```TypeScript
// 代码中的 AgentTool 对象实例
const someTool: AgentTool = {
  // 1. 【数据字段】给大模型看的说明书（发请求时会被提取进顶层 tools 字段）
  name: "read_file",
  description: "读取指定路径的文件内容...",
  parameters: { ... }, // JSON Schema 参数格式

  // 2. 【调度标记】给 agent-loop 引擎看的并发属性
  executionMode: "parallel", // 标记为并行(parallel)还是串行(sequential)——根据工具属性设计

  // 3. 【函数指针】真正干活的可执行代码（留在本地内存，不发给大模型）
  async execute(toolCallId, params, signal, onUpdate) {
    // 具体的执行逻辑...
    return {
      content: [{ type: "text", text: "返回给大模型看的精简结果" }],
      details: { ... } // 返回给前端 UI 展示的元数据
    };
  }
};
```

#### **不同来源的工具，是怎么统一变成这个对象的？**

> 不同来源的工具在进入核心引擎（`agent-loop.ts`）前，都会走“统一封装”流程：
> 

1. **内置工具（如 ****`read_file`****、****`bash`****）**：

    - 开发者在 `packages/coding-agent` 里直接按照 `AgentTool` 的格式把对象写死，它的 `execute` 函数指针直接指向本地读写文件或执行终端命令的函数。

2. **MCP 外接工具（如 ****`github__search`****）**：

    - 外部 MCP Server 原本并不认识 Pi 的 `AgentTool` 格式。

    - 当 `packages/mcp` 握手拉取到外部工具清单后，会在内存里**动态 ****`new`**** 一个标准的 ****`AgentTool`**** 对象**——把外部的描述填进 `name` 和 `description`，然后把它的 `execute` 函数指针指向一段“网络转发代理代码”（一旦被调用，就自动把参数打包发给外部 MCP Server，拿到结果再按 `{ content, details }` 格式吐出来）。

**MCP**

可以简单理解为：

![MCP工作示意](/images/mcp.png)

更具体的可以参考：https://zhuanlan\.zhihu\.com/p/1922641762163340954

## 二、 Pi Agent 中 Tool Calling

> 协议\+调度（手和脚怎么动起来？）

![Tool calling示意](/images/tool_calling.png)

### 请求体\-响应体规范

无论底层使用哪家模型厂商，引擎与大模型之间的每一次交互都遵循一套最小化的 JSON 规范（Pi指定的）：

- **本地引擎给模型发送请求体时（****`Request Body`****）—— 引擎至少传给模型的 3 样东西**：

    1. `model`：指定调用的模型类型（如 `"claude-3-7-sonnet"`）。

    2. `tools`：**独立于 ****`messages`**** 之外的顶级字段**，存放结构化 JSON Schema 工具声明清单（包含 `name`、`description`、`parameters`）。

    3. `messages`：按时间顺序排列的对话账本（`system`、`user`、`assistant`、`toolResult`）。

【Request Body 】

```JSON
{
  "model": "claude-3-7-sonnet",
  "tools": [
    {
      "name": "read_file",
      "description": "读取指定路径的文件内容",
      "parameters": {
        "type": "object",
        "properties": { "path": { "type": "string" } },
        "required": ["path"]
      }
    }
  ],
  "messages": [
    { "role": "system", "content": "你是一个编程助手。当前时间: 2026-11-18, 目录: /project" },
    { "role": "user", "content": "帮我看看 package.json" }
  ]
}
```

- **本地引擎接收大模型的响应（****`Response Body`****）—— 引擎至少接收的 3 样东西**：

    1. `stopReason`（停止原因 / 控制权交接信号灯）：`"tool_use"`（交权调工具）、`"stop"`（自然说完）、`"length"`（字数超限被腰斩）。

    2. `content`（内容块数组）：模型生成的普通文本（`text`）、深度思考草稿（`thinking`），或结构化调用指令（`toolCall`，包含唯一编号 `id`、工具名 `name`、参数对象 `arguments`）。

    3. `usage`（资源消耗账单）：输入/输出 Token 数及前缀缓存命中统计（`cacheRead` / `cacheWrite`）。

【 Response Body】

```JSON
{
  "stopReason": "tool_use",
  "content": [
    { "type": "thinking", "thinking": "需要读取项目根目录下的 package.json" },
    { "type": "toolCall", "id": "call_01", "name": "read_file", "arguments": { "path": "package.json" } }
  ],
  "usage": { "input": 450, "output": 85, "cacheRead": 300, "cacheWrite": 150 }
}
```

### 多厂商模型兼容

各家厂商的原生 JSON 协议往往不一样（譬如字段对象定义不一致/模型返回的响应体格式不一致），因此需要发送和接收的时候统一格式，*package\-ai就是Pi agent的标准化中间层*，用于做双向翻译，示例如下：

|交互阶段|Pi 内部统一标准 \(`pi-ai`\)|翻译给 OpenAI 协议|翻译给 Anthropic \(Claude\) 协议|
|---|---|---|---|
|**1\. 请求：工具声明 \(**`tools`\)|**Pi引擎发送的****结构**（参数字段叫 `parameters`）：<br>```JSON<br>{<br>"name": "read_file", <br>"description": "读取文件", <br>"parameters":<br>     { "type": "object", <br>     "properties": <br>         { "path": <br>             { "type": "string" <br>             }<br>          }   <br>      }<br>}<br>```|**套壳结构**（必须包一层 `type` 和 `function`，参数叫 `parameters`）：<br>```JSON<br>{<br>  "type": "function",<br>  "function": {<br>    "name": "read_file",<br>    "description": "读取文件",<br>    "parameters": {<br>      "type": "object",<br>      "properties": {<br>        "path": {<br>          "type": "string"<br>        }<br>      }<br>    }<br>  }<br>}<br>```<br>|**平铺结构**（去掉外层套壳，所有键平铺在第一级，参数字段必须改叫 `input_schema`）： <br>```JSON<br>{<br>  "name": "read_file",<br>  "description": "读取文件",<br>  "input_schema": {<br>    "type": "object",<br>    "properties": {<br>      "path": {<br>        "type": "string"<br>      }<br>    }<br>  }<br>}<br>```<br><br>|
|**2\. 响应：停机信号 \(**`stopReason`\)|**定义为**： <br>• 调工具：`"stopReason": ``"tool_use"` <br>• 正常说完：`"stopReason": ``"stop"` <br>• 长度截断：`"stopReason": ``"length"`<br>|**原生字段叫 ****`finish_reason`**： <br>• 调工具：`"finish_reason": ``"tool_calls"`<br>• 正常说完：`"finish_reason": ``"stop"` <br>• 长度截断：`"finish_reason": ``"length"`|**原生字段叫 ****`stop_reason`**：<br>• 调工具：`"stop_reason": ``"tool_use"`<br>• 正常说完：`"stop_reason": ``"end_turn"` <br>• 长度截断：`"stop_reason": ``"max_tokens"`|
|**3\. 下轮请求：结果回填 \(**`toolResult`\)<br>|**独立消息角色 ****`toolResult`**（用 `toolCallId` 关联）： <br>```JSON<br>{<br>  "role": "toolResult",<br>  "toolCallId": "call_01",<br>  "content": [<br>    {<br>      "type": "text",<br>      "text": "执行结果"<br>    }<br>  ],<br>  "isError": false<br>}<br>```|**独立消息角色 ****`tool`**（关联键名下划线风格 `tool_call_id`）： <br>```JSON<br>{<br>  "role": "tool",<br>  "tool_call_id": "call_01",<br>  "content": "执行结果"<br>}<br>```<br>|**无独立角色，必须伪装成 ****`user`**** 消息**（作为 `tool_result` 内容块塞进 `user` 数组）： <br>```JSON<br>{<br>  "role": "user",<br>  "content": [<br>    {<br>      "type": "tool_result",<br>      "tool_use_id": "call_01",<br>      "content": "执行结果",<br>      "is_error": false<br>    }<br>  ]<br>}<br>```<br>|
|**4\. 响应：缓存命中统计 \(`usage`**\)<br>|**统一平铺计费字段**： <br>```JSON<br>{<br>  "cacheRead": 1200,<br>  "cacheWrite": 300<br>}<br>```|**嵌套在 ****`prompt_tokens_details`**** 对象内**： <br>```JSON<br>{<br>  "prompt_tokens_details": {<br>    "cached_tokens": 1200<br>  }<br>}<br>```|**平铺但使用独立长命名字段**：<br>```JSON<br>{<br>  "cache_read_input_tokens": 1200,<br>  "cache_creation_input_tokens": 300<br>}<br>```|



