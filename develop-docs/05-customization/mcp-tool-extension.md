---
title: MCP 工具扩展工作流
status: active
summary: 解释设备侧 MCP 工具如何注册、暴露、校验参数、回传结果，以及在二次开发中如何设计合适的工具边界。
keywords: [mcp, tool, extension, mcp-server, json-rpc, propertylist]
source_files: [main/mcp_server.h, main/mcp_server.cc, docs/mcp-usage.md, docs/mcp-protocol.md, main/boards/common/lamp_controller.h, main/boards/common/press_to_talk_mcp_tool.cc, main/boards/yunliao-s3/yunliao_s3.cc, main/boards/esp-hi/esp_hi.cc]
updated: 2026-04-18
---

# MCP 工具扩展工作流

## 如果你是软件开发者，先这样理解

- MCP 工具可以先类比成设备侧暴露出来的一组 schema 化命令接口，形式上很像 API endpoint 或 command handler。
- `AddTool(name, description, PropertyList, callback)` 这套结构，和“接口名 + 文档 + 参数定义 + 处理函数”是同一种设计思路。
- 阅读时先抓工具契约和副作用，再看线程模型、payload 限制这类实现约束。

## 核心结论

- 设备侧 MCP 工具的真正入口不是协议层，而是 `McpServer`；协议层只负责转运 `type: "mcp"` 的 JSON 外壳。
- 一个工具最小只需要四样东西：名称、描述、参数定义、回调实现。
- `McpServer` 会负责工具去重、参数校验、JSON-RPC 封装、结果回复，并且把真正的工具执行收敛到 `Application` 主线程。
- 板级工具最适合承接“本板独有能力”，通用工具应继续放在 `McpServer::AddCommonTools()` 或 `AddUserOnlyTools()`。
- 工具设计最重要的不是“能不能调通”，而是“名称是否稳定、参数是否清晰、边界是否干净”，否则后续 AI 调用效果和可维护性都会变差。

## 关键文件

- `main/mcp_server.h`: 工具模型、参数模型、返回值模型。
- `main/mcp_server.cc`: 初始化、`tools/list`、`tools/call`、错误处理和回复实现。
- `docs/mcp-usage.md`: 官方的设备端注册用法说明。
- `docs/mcp-protocol.md`: 协议外壳和 JSON-RPC 交互流程。
- `main/boards/common/lamp_controller.h`: 最简单的板级工具示例。
- `main/boards/common/press_to_talk_mcp_tool.cc`: 带状态持久化的工具示例。
- `main/boards/yunliao-s3/yunliao_s3.cc`: 工具里联动 `Settings`、`Application` 和设备重启的示例。
- `main/boards/esp-hi/esp_hi.cc`: 一组较完整的动作/灯光类工具示例。

## MCP 工具在系统中的位置

工具调用的真实路径是：

```text
Server / LLM
  -> protocol 收到 type: "mcp"
  -> Application::OnIncomingJson()
  -> McpServer::ParseMessage(payload)
  -> tools/list 或 tools/call
  -> McpTool callback
  -> Application::SendMcpMessage()
  -> protocol 发回 JSON-RPC result/error
```

所以有两个边界要记住：

- 协议层不理解工具业务
- 板级代码不直接处理 JSON-RPC

二者中间的收敛点就是 `McpServer`。

## `McpServer` 提供了哪些能力

### 1. 工具注册

可用的注册方式有三种：

- `AddCommonTools()`
- `AddUserOnlyTools()`
- `AddTool(...)`

其中真正给你二开时最常用的是：

```cpp
AddTool(
  name,
  description,
  properties,
  callback
);
```

### 2. 工具去重

`AddTool(McpTool* tool)` 内部会按 `name()` 去重。

这意味着：

- 同名工具不会重复注册
- 如果你重复加同名工具，当前实现只会打印警告并忽略新工具

所以工具名必须稳定且唯一。

### 3. 参数校验

`DoToolCall()` 会根据 `PropertyList` 自动校验：

- 是否缺少必填参数
- 类型是否匹配
- 整数范围是否越界

这一步是在业务回调之前完成的。

### 4. 统一回复

`McpServer` 自动负责：

- `ReplyResult(...)`
- `ReplyError(...)`

工具实现本身不需要自己拼 JSON-RPC 外壳。

## 一个工具由什么组成

## 名称

建议继续沿用仓库里的命名风格：

- `self.audio_speaker.set_volume`
- `self.system.set_aec`
- `self.light.turn_on`
- `self.dog.basic_control`

比较稳的命名原则是：

- `self` 表示设备自身能力
- 中间层是能力域，例如 `light`、`system`、`camera`
- 最后是动作或查询，例如 `turn_on`、`get_state`

不要：

- 用太短太泛的名字
- 把多个无关动作塞进一个模糊名字里

## 描述

描述会直接影响 LLM 调用效果，所以建议：

- 明确说明这个工具干什么
- 必要时列出合法动作值
- 必要时解释副作用，例如“会重启设备”

`esp-hi` 的动作类工具虽然把多个动作塞进一个工具里，但它至少把动作清单写进了描述里，这一点是对的。

## 参数

参数通过 `PropertyList` 定义，目前支持三种类型：

- `boolean`
- `integer`
- `string`

整数还支持：

- 默认值
- 最小值
- 最大值

### 典型写法

```cpp
PropertyList({
    Property("enable", kPropertyTypeBoolean),
    Property("volume", kPropertyTypeInteger, 0, 100),
    Property("mode", kPropertyTypeString)
})
```

这里有个重要细节：

- 没有默认值的参数，会被视为必填
- 有默认值的参数，会被视为可选

## 回调返回值

当前 `ReturnValue` 支持：

- `bool`
- `int`
- `std::string`
- `cJSON*`
- `ImageContent*`

`McpTool::Call()` 会统一把这些值包成：

```json
{
  "content": [...],
  "isError": false
}
```

通常建议优先返回：

- `bool`，表示动作是否成功
- `std::string`，表示简单文本结果
- `cJSON*`，表示结构化状态结果

## 参数模型的真实语义

### 必填参数

如果一个参数没有默认值，调用时缺失就会直接报错：

- `Missing valid argument: xxx`

业务回调根本不会执行。

### 类型不匹配

例如你定义的是 `integer`，但调用方传了字符串，当前实现会把它视为“无效参数”。

### 范围约束

如果整数超出范围，`Property::set_value<int>()` 会抛出异常，最终转成 `ReplyError(...)`。

所以：

- 最好在参数定义时就把边界写死
- 不要把所有合法性检查都留给业务回调

## 工具执行的线程模型

这一点非常关键。

`DoToolCall()` 在解析完参数后，不会直接在当前上下文执行回调，而是：

1. 通过 `Application::Schedule(...)`
2. 把真正的工具执行收敛到主线程

这意味着：

- 工具回调默认可以安全地和 UI、状态机、协议对象协作
- 不建议再自己开更多线程，除非确实有耗时任务

这和 `Application` 的整体设计是一致的：

- 大多数关键副作用都尽量收敛到主线程

## `tools/list` 和可见性语义

### 普通工具

普通 `AddTool(...)` 注册出来的工具会出现在默认 `tools/list` 里，可被 AI 看见并调用。

### user-only 工具

`AddUserOnlyTool(...)` 会给工具打上 `audience = ["user"]` 标记。

默认的 `tools/list` 不会返回这类工具，除非调用方显式带：

- `withUserTools = true`

这类工具适合：

- 面向用户界面而不是面向 AI 的入口
- 不想暴露给模型自动调用的系统控制

## payload 大小限制

`GetToolsList()` 里有一个 `max_payload_size = 8000` 的限制。

这意味着：

- 工具很多时会分页
- 如果单个工具描述太长，甚至可能导致当前页装不下

所以工具描述要清楚，但不要写成长篇文档。

## 工具放在哪里最合适

## 放在 `AddCommonTools()` 的场景

适合：

- 几乎所有设备都该有的能力
- 与具体板子无关的通用控制

例如：

- `self.get_device_status`
- `self.audio_speaker.set_volume`
- `self.screen.set_brightness`

## 放在板级 `InitializeTools()` 的场景

适合：

- 某块板子独有的电机、灯、摄像头、机器人动作
- 与本板引脚、驱动、外设强绑定的能力

例如：

- `self.system.set_aec`
- `self.light.set_rgb`
- `self.dog.basic_control`

## 放在独立 controller 类里的场景

适合：

- 工具有自己的状态
- 工具逻辑比一两个 lambda 更复杂
- 需要持久化配置

例如：

- `PressToTalkMcpTool`
- `LampController`

这是很推荐的方式，因为能避免把板级 `.cc` 写成一个巨大的工具注册文件。

## 现有示例能学到什么

## `LampController`

它展示了最简单的一类工具：

- 小 controller
- 构造时注册
- 直接操控 GPIO
- 返回简单 `bool` 或 JSON 字符串

适合拿来学“最小闭环”。

## `PressToTalkMcpTool`

它展示了稍微成熟一点的写法：

- 工具有自己的状态成员
- 启动时从 `Settings("vendor")` 读配置
- 调用后写回配置

这类工具非常适合做：

- 模式切换
- 用户偏好
- 板级行为开关

## `YunliaoS3`

它展示了工具如何联动多个系统层：

- 调 `Application`
- 写 `Settings`
- 触发重启

这个例子告诉我们：

- 工具不一定只是“改一个 GPIO”
- 也可以是系统级配置入口

## `EspHi`

它展示了动作型工具的两种风格：

1. 一个工具 + `action` 枚举参数
2. 一个工具 = 一个动作

当前仓库两种写法都在用，但如果动作很多且共享大量底层逻辑，用一个工具加 `action` 参数会更省 schema 成本。

## 设计工具时的建议

### 建议 1：优先设计“稳定能力”，不要暴露底层细节

更推荐：

- `self.light.turn_on`
- `self.light.set_rgb`

不太推荐一上来暴露：

- `self.gpio.write_pin`
- `self.i2c.send_raw`

除非你的目标就是调试或底层开发。

### 建议 2：副作用要写进描述

例如：

- 会重启
- 会进入配网
- 会切断当前会话

这样 AI 才更容易正确决策。

### 建议 3：不要把太多无关动作塞进一个工具

例如 `self.system.do_everything` 这类名字会迅速失控。

### 建议 4：查询和动作最好分开

推荐分成：

- `get_status`
- `turn_on`
- `set_mode`

而不是一个工具既查又改。

### 建议 5：参数尽量显式，不要靠描述猜

如果动作集合有限，最好：

- 用 `action` 字符串
- 把可选值写清楚

不要只写“传一个模式字符串”。

## 常见错误

- 工具名过于随意，后续很难统一。
- 参数没加范围，导致设备侧状态被喂入异常值。
- 工具逻辑里直接堆很多硬件细节，导致板级 `.cc` 越来越肿。
- 把本该通用的工具写死在某块板里，后续没法复用。
- 忘记工具执行最终是在主线程，误以为它是异步后台任务。

## 推荐扩展流程

如果你要新增一个工具，建议按这个顺序做：

1. 先定义能力边界和名称
2. 写出输入参数 schema
3. 决定它放在通用层、板级层还是独立 controller
4. 先实现最小回调
5. 必要时补 `Settings` 持久化
6. 再补更丰富的返回结果和错误提示

## 对你当前阶段最有价值的用法

在你还没硬件时，MCP 工具是最适合提前设计的一层，因为它们通常先决定：

- 未来设备准备暴露哪些能力
- 这些能力归到哪个命名空间
- 需要哪些设置项和模式切换

也就是说，哪怕板子还没到，你也可以先把“能力接口层”设计出来。

## 一句话总结

设备侧 MCP 扩展的本质，是把板级能力和系统能力整理成一组可发现、可校验、可稳定调用的接口，而 `McpServer` 正是这层接口的收敛点。
