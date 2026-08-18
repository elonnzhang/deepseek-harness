# Agent Note: Adapters send an array-valued tool `required`

Status: implemented

[English](2026-08-18-tool-required-array-on-the-wire.md) | 中文

## Problem

DeepSeek 的函数 schema 校验器会把缺失的 `required` 键解引用为 null，并以 `null is not of type 'array'` 拒绝请求，因此只要有一个工具的参数 schema 未声明任何必填属性，整个调用都会失败，而不只是那个工具。`parameterSchemaSpecToJsonSchema` 在没有属性带 `required: true` 时会省略 `required`，而这正是所有没有必填参数的工具的情形；固定的 ACP 工具 schema 快照显示 `get_goal`、`job_list`、`list_agents`、`cordis_inspect_list`、`cordis_inspect_self`、`terminal_list` 和 `session_trace` 都处于该状态。挂载其中任意一个的 profile 根本无法访问模型。

## Decision

两个可以访问 DeepSeek 端点的适配器都在序列化时归一化工具参数：`dsh-llm-deepseek` 的 `requestWithMessages`（纯文本与图像两条入口共用）与 `dsh-llm-pi-ai` 的 `toolsOf` 在 harness schema 不带数组值 `required` 时发送 `required: []`，已声明的数组则原样透传。`required: []` 与省略 `required` 是等价的 JSON Schema，因此没有任何工具的参数校验发生变化，改变的只是协议字节。

归一化按适配器无条件生效，而非按路由生效。pi-ai 的 catalog 将 `deepseek` 与 OpenAI、Anthropic 并列路由，且 OpenAI 兼容的 `api` 重定向可以把 DeepSeek 兼容 gateway 放在任意 provider id 之后，因此按路由区分没有可靠的判据。

## Alternatives considered

**在 `parameterSchemaSpecToJsonSchema` 中默认写入 `required: []`。** 被否决，因为这会把某一个提供方的校验器缺陷提升为所有适配器、会话日志请求头与生成目录共同承载的规范工具 schema 格式，违反"提供方特定行为留在提供方"的规则。它还覆盖不到需要覆盖的工具：MCP、子智能体与 skill 提供的 schema 从不经过 `defineTool`，适配器无论如何都要归一化它们。

**在每个受影响的工具上声明必填性。** 被否决，因为面向作者的参数 DSL 只能以逐属性的 `required: true` 注解表达必填性，无参数的工具没有任何可注解之处，而未来每个没有必填参数的新工具都会重新引入这个 400。

**把归一化提取为 `dsh-llm` 中的共享函数。** 目前被否决，因为这会把一个提供方校验器的绕行方案放进与提供方无关的 Service Definition，而重复的部分只是两个（也是唯一两个）能访问 DeepSeek 的适配器里各三行。出现第三个受同一约束的适配器时才是提取的时机。

**按 OpenAI 严格函数调用的要求，让 `required` 列出所有已声明属性。** 被否决，因为这会改变工具语义：可选参数对模型将变为必填，工具会拒绝 harness 本可接受的调用。

## Consequences

模型可见的工具 schema 多了一个会话日志并不存储的 `required: []`，因为适配器是从已记录的 schema 确定性地推导它的——与其他所有协议细节的关系相同，因此模型可见输入仍可由日志重建。固定的 ACP 工具 schema 快照记录的是序列化之前的 harness schema，保持不变。

两个适配器的单元测试都固定了默认补齐与已声明数组的透传行为。没有真实 API 测试断言 DeepSeek 接受带 `required: []` 的工具，因此促成本次改动的那个约束本身没有覆盖；针对一个无参数工具的 e2e 断言可以补上这个缺口。
