---
title: AI 能力与 MCP 实现总览
status: active
summary: 从源码视角梳理 xiaozhi-esp32 的 AI 主链路、消息类型和设备侧 MCP 的实现方式。
keywords: [ai, mcp, application, protocol, audio, websocket, mqtt, tool, json-rpc]
source_files: [README_zh.md, main/main.cc, main/application.cc, main/mcp_server.h, main/mcp_server.cc, main/protocols/protocol.cc, main/protocols/websocket_protocol.cc, main/protocols/mqtt_protocol.cc, main/boards/common/lamp_controller.h, main/boards/common/press_to_talk_mcp_tool.cc, main/boards/yunliao-s3/yunliao_s3.cc, main/boards/esp-hi/esp_hi.cc, docs/mcp-protocol.md, docs/mcp-usage.md]
updated: 2026-04-19
---

# AI 能力与 MCP 实现总览

## 如果你是软件开发者，先这样理解

- 这个项目的“AI”不是一个单独模块，而是一条运行时主链路: `唤醒/录音 -> 协议建链 -> STT -> LLM -> TTS -> 显示/播报/工具调用`。
- `Application` 是总编排器，`Protocol` 是传输层适配器，`McpServer` 是设备能力暴露层，`Board` 则把板级外设接进来。
- 所谓 MCP，在这里更像“设备自己暴露出来的一组可发现、可调用、带参数 schema 的函数接口”。

## 核心结论

- 这个项目里的 AI 能力主线是实时语音对话，MCP 是它把“对话理解”落到“设备动作”的关键桥梁。
- 协议层并不理解工具业务，它只负责收发 `type: "mcp"` 的外层 JSON；真正做 JSON-RPC 解析、工具注册、参数校验和结果回复的是 `McpServer`。
- `McpServer` 又不会直接在网络回调里操作硬件，而是把工具执行收敛回 `Application` 主线程，这样显示、音频、设置、重启等副作用都走同一条线程语义。
- 板级 AI 能力扩展的主要入口不是改协议，而是给 `McpServer` 增加工具。

## 一张图先看全貌

![MCP-based AI graph](../../docs/mcp-based-graph.jpg)

```mermaid
flowchart LR
    A["麦克风 / 按键 / 唤醒词"] --> B["AudioService"]
    B --> C["Application"]
    C --> D["Protocol<br/>WebSocket 或 MQTT+UDP"]
    D --> E["云端服务<br/>ASR / LLM / TTS / MCP Client"]
    E --> D
    D --> C
    C --> F["Display / Speaker / LED / Camera / GPIO"]
    C --> G["McpServer"]
    G --> F
    H["Board"] --> A
    H --> F
```

## 这个项目里的 AI 功能，到底包含什么

从源码看，和 AI 直接相关的能力主要有 5 类：

1. 语音入口
   - 设备侧负责拾音、唤醒词、VAD、AEC、音频编码与播放。
   - 协议层把音频帧发给服务端，把服务端返回的语音帧播放出来。

2. 对话状态驱动
   - 服务端返回 `stt / llm / tts / system / alert / mcp` 等消息。
   - `Application::OnIncomingJson` 根据消息类型更新 UI、状态机和设备行为。

3. 表情与屏幕反馈
   - `stt` 更新用户文本。
   - `tts` 更新助手文本和 speaking 状态。
   - `llm` 更新 emotion，让显示层切换表情或主题状态。

4. 设备侧 MCP
   - 设备把本地能力暴露成工具，例如音量、亮度、灯光、电机、拍照、重启、重配网等。
   - 服务端或 LLM 通过 `tools/list` 发现工具，再通过 `tools/call` 调用它们。

5. 视觉扩展
   - `self.camera.take_photo` 是一个 MCP 工具。
   - 初始化 MCP 会话时还会解析 `capabilities.vision.url/token`，把图像解释能力配置给 camera。

## AI 主链路在代码里怎么走

### 启动阶段

启动非常薄：

- `main/main.cc` 只做 NVS 初始化，然后调用 `Application::Initialize()` 和 `Application::Run()`。
- `Application::Initialize()` 会初始化显示、音频、网络回调，并在这里统一注册通用 MCP 工具和 user-only 工具。

### 连接阶段

设备联网后，`Application::ActivationTask()` 会初始化协议栈。

协议层有两套传输实现：

- `WebsocketProtocol`
- `MqttProtocol + UDP`

但它们在控制面上说的是同一种“上层 JSON 语义”，例如：

- `hello`
- `listen`
- `abort`
- `mcp`

而且两者在 hello 里都会显式声明：

```json
{
  "features": {
    "mcp": true
  }
}
```

这表示设备告诉服务端: “我支持 MCP，可以来做工具发现和调用。”

### 运行阶段

`Application` 接到服务端 JSON 后，按消息类型分发：

| 消息类型 | 作用 | 落点 |
| --- | --- | --- |
| `stt` | 展示用户识别文本 | `display->SetChatMessage("user", ...)` |
| `llm` | 更新情绪/表情 | `display->SetEmotion(...)` |
| `tts` | 控制 speaking 状态与助手字幕 | `SetDeviceState(...)`、`display->SetChatMessage("assistant", ...)` |
| `system` | 执行系统动作 | 如重启 |
| `alert` | 弹系统提示 | `Application::Alert(...)` |
| `mcp` | 进入工具调用通道 | `McpServer::ParseMessage(...)` |

可以把它理解成：

- `stt/llm/tts` 主要在驱动“对话表现”
- `mcp` 主要在驱动“设备动作”

## MCP 在系统中的真实位置

很多人第一次看会误以为 MCP 是协议层的一部分，但这里更准确的理解是：

- 协议层负责运输
- `McpServer` 负责业务

```mermaid
sequenceDiagram
    participant LLM as Server / LLM
    participant P as Protocol
    participant A as Application
    participant M as McpServer
    participant T as Tool Callback

    LLM->>P: {"type":"mcp","payload":{jsonrpc...}}
    P->>A: on_incoming_json(root)
    A->>M: ParseMessage(payload)

    alt initialize
        M->>M: ParseCapabilities()
        M->>A: SendMcpMessage(result)
    else tools/list
        M->>M: 序列化工具定义 / 分页 / 过滤 user-only
        M->>A: SendMcpMessage(result)
    else tools/call
        M->>M: 参数校验 / 类型检查 / 范围检查
        M->>A: Schedule(callback)
        A->>T: 在主线程执行工具
        T-->>M: ReturnValue
        M->>A: SendMcpMessage(result or error)
    end
```

对应代码路径可以直接记成：

```text
Protocol 收到 type:"mcp"
-> Application::OnIncomingJson()
-> McpServer::ParseMessage()
-> initialize / tools/list / tools/call
-> ReplyResult / ReplyError
-> Application::SendMcpMessage()
-> Protocol::SendMcpMessage()
```

## `McpServer` 实际做了哪些事

### 1. 工具注册

启动时先注册两批内建工具：

- `AddCommonTools()`
- `AddUserOnlyTools()`

其中通用工具包括：

- `self.get_device_status`
- `self.audio_speaker.set_volume`
- `self.screen.set_brightness`
- `self.screen.set_theme`
- `self.camera.take_photo`

user-only 工具包括：

- `self.get_system_info`
- `self.reboot`
- `self.upgrade_firmware`
- `self.screen.snapshot`
- `self.assets.set_download_url`

这里有两个实现细节很关键：

- 通用工具会被刻意放在工具列表前面，以便“利用 prompt cache”。
- user-only 工具默认不会出现在普通 `tools/list` 结果里，只有 `withUserTools = true` 时才会返回。

### 2. JSON-RPC 分发

`ParseMessage()` 目前识别三类核心方法：

- `initialize`
- `tools/list`
- `tools/call`

其中：

- `initialize` 会返回协议版本、serverInfo，并解析 `capabilities`。
- `tools/list` 会把工具定义序列化成 MCP schema。
- `tools/call` 会查找工具、校验参数、执行回调并回复结果。

### 3. 参数 schema 与校验

工具参数模型在 `main/mcp_server.h` 里，核心是：

- `Property`
- `PropertyList`
- `PropertyType`

支持的参数类型目前只有三类：

- `boolean`
- `integer`
- `string`

整数可以附带：

- 默认值
- 最小值
- 最大值

这意味着工具不仅仅是“能调用的函数”，还是一组可被 LLM 理解的参数契约。

### 4. 统一返回值模型

工具回调返回 `ReturnValue`，当前支持：

- `bool`
- `int`
- `std::string`
- `cJSON*`
- `ImageContent*`

`McpTool::Call()` 会统一包装成：

```json
{
  "content": [...],
  "isError": false
}
```

这层封装的价值是：

- 工具实现不需要自己拼 JSON-RPC 外壳
- 结构化 JSON、文本、图片都能走同一套回复机制

### 5. 主线程执行语义

这一步是整个实现里最重要的稳定性设计之一。

`DoToolCall()` 做完参数校验后，不会立即在解析上下文里执行回调，而是：

1. 把回调封装成 lambda
2. 调 `Application::Schedule(...)`
3. 让 `Application::Run()` 主循环来执行它

这样做的好处是：

- 工具里操作显示、状态机、协议对象更安全
- 板级代码不需要自己再处理复杂线程切换
- MCP 和其他系统副作用统一落到一条主线程语义上

## 板级 MCP 是怎么扩展进去的

这部分是二开最有价值的地方。仓库里已经给了几种典型模式。

### 模式 1: 小工具直接在控制器或构造函数里注册

最简单的例子是 `main/boards/common/lamp_controller.h`：

- `self.lamp.get_state`
- `self.lamp.turn_on`
- `self.lamp.turn_off`

这类工具的特点是：

- 参数简单
- 副作用直接
- 适合 GPIO、LED、继电器这类能力

### 模式 2: 独立成一个专门的 MCP Tool 类

`main/boards/common/press_to_talk_mcp_tool.cc` 是更工程化的例子。

它做了三件事：

1. 启动时从 `Settings("vendor")` 读取当前模式
2. 注册 `self.set_press_to_talk`
3. 工具执行后把结果回写到设置中

这说明 MCP 工具不只是“临时动作”，也可以是“带持久化配置的系统入口”。

### 模式 3: 板级 `InitializeTools()` 统一注册本板独有能力

这在很多板子里是主流做法，例如：

- `main/boards/yunliao-s3/yunliao_s3.cc`
- `main/boards/esp-hi/esp_hi.cc`

`yunliao-s3` 演示了“工具调用系统行为”的模式：

- `self.system.set_aec`
- `self.system.switch_TFT`

这些工具不仅改设置，还会联动：

- `Application::StopListening()`
- `Application::SetAecMode(...)`
- `Settings`
- `Reboot()`

`esp-hi` 演示了“一个板子暴露一组动作能力”的模式：

- `self.dog.basic_control`
- `self.dog.advanced_control`
- `self.light.get_power`
- `self.light.turn_on`
- `self.light.turn_off`
- `self.light.set_rgb`

这类板子会把“机器人动作、灯光、外设控制”都整理成 LLM 可理解的动作接口。

## 为什么这个设计适合 AI 调用

这个项目的 MCP 实现不是为了“给人写 RPC”，而是为了“让模型能稳定决定该调什么”。

所以它有几条很鲜明的设计倾向：

1. 名称有层级
   - 如 `self.audio_speaker.set_volume`、`self.dog.basic_control`

2. 描述写给模型看
   - 描述里经常直接告诉模型何时应该调用、参数值有哪些合法选项

3. 参数是 schema 化的
   - 模型可以先发现工具，再根据 `inputSchema` 组装参数

4. 返回值统一
   - 模型可以持续按一致格式读取结果

5. 能区分“模型可见”和“仅用户入口”
   - user-only 工具避免把过多系统控制暴露给自动调用

## 几个值得特别注意的实现点

### 1. MCP 不绑死在某种传输协议上

无论是 `WebsocketProtocol` 还是 `MqttProtocol`，MCP 都只是控制消息中的一种 `type`。

这意味着：

- 改工具逻辑时，通常不需要改传输层
- 只要协议层还能收发 `type: "mcp"` 的 JSON 外壳，`McpServer` 就能继续工作

### 2. 工具列表有分页和大小限制

`GetToolsList()` 里对 payload 做了 `8000` 字节限制，并且支持 `nextCursor`。

这说明：

- 板级工具加多了以后，工具发现不是无限长列表
- 如果后面要扩更多设备能力，必须考虑工具粒度和描述长度

### 3. 初始化阶段不仅是握手，也在做能力协商

`initialize` 不只是返回版本号，还会解析：

- `capabilities.vision.url`
- `capabilities.vision.token`

如果板子有 camera，这一步会把图像解释请求转给 camera 模块。

### 4. AI 主链路和设备动作链路在 `Application` 汇合

`stt/llm/tts` 也好，`mcp` 也好，最后都回到 `Application` 这个总编排层。

所以你后面如果要做：

- 多轮对话表现调整
- 模型情绪与显示联动
- 工具调用后刷新 UI
- 工具调用时打断说话

通常都离不开 `Application`。

## 推荐阅读顺序

如果你接下来还想继续深入，建议按这个顺序读：

1. [../04-modules/application.md](../04-modules/application.md)
2. [../04-modules/protocol-layer.md](../04-modules/protocol-layer.md)
3. [../05-customization/mcp-tool-extension.md](../05-customization/mcp-tool-extension.md)
4. `main/mcp_server.h`
5. `main/mcp_server.cc`
6. 任选一个板级工具实现，例如 `yunliao-s3`、`esp-hi`、`press_to_talk_mcp_tool`

## 一句话总结

这个项目的 AI 主体是“实时对话链路”，而 MCP 是它把云端理解能力投射到本地硬件动作上的接口层；代码上最关键的三个点分别是 `Application` 的总编排、`Protocol` 的外层消息承载，以及 `McpServer` 的工具注册与调度。
