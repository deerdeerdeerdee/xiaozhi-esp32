---
title: 协议层深度拆解
status: active
summary: 解释 Protocol 抽象层如何统一会话控制消息，并比较 WebSocket 与 MQTT+UDP 两种实现的握手、音频承载、错误处理和重连策略。
keywords: [protocol, websocket, mqtt, udp, hello, session, mcp, transport, aes-ctr, binary-protocol]
source_files: [main/protocols/protocol.h, main/protocols/protocol.cc, main/protocols/websocket_protocol.h, main/protocols/websocket_protocol.cc, main/protocols/mqtt_protocol.h, main/protocols/mqtt_protocol.cc, docs/websocket.md, docs/mqtt-udp.md, docs/mcp-protocol.md]
updated: 2026-04-16
---

# 协议层深度拆解

## 核心结论

- `Protocol` 这一层的职责不是“联网”本身，而是“把一次语音会话抽象成统一的控制面和音频面”。
- 上层 `Application` 基本不关心底层是 WebSocket 还是 MQTT+UDP，只依赖统一接口：开关音频通道、发送音频、发送控制消息、接收 JSON 和下行音频。
- 两种实现共享同一套 JSON 控制语义，例如 `hello / listen / abort / mcp / goodbye`，但音频承载方式不同。
- WebSocket 是单连接双用，控制和音频都走同一条连接；MQTT+UDP 是控制面走 MQTT，音频面走加密 UDP。
- 会话真正“打开”的标志不是对象创建成功，而是 hello 握手完成、`session_id_` 和服务端音频参数确认完成。

## 关键文件

- `main/protocols/protocol.*`: 抽象接口和公共控制消息拼装。
- `main/protocols/websocket_protocol.*`: WebSocket 版本的实现。
- `main/protocols/mqtt_protocol.*`: MQTT 控制 + UDP 音频版本的实现。
- `docs/websocket.md`: WebSocket 协议说明。
- `docs/mqtt-udp.md`: MQTT+UDP 协议说明。
- `docs/mcp-protocol.md`: MCP 消息如何封装在基础通信协议里。

## 协议层在系统中的位置

从职责分层看：

```text
Application
  -> Protocol
     -> WebsocketProtocol
     -> MqttProtocol
  -> AudioService
  -> McpServer
```

`Application` 通过协议层做三类事：

- 发上行音频
- 发控制消息
- 收服务端 JSON 和下行音频

协议层对上层暴露的是会话语义，不是 socket 细节。

## `Protocol` 抽象层

### 核心接口

`Protocol` 统一定义了几个关键能力：

- `Start()`
- `OpenAudioChannel()`
- `CloseAudioChannel()`
- `IsAudioChannelOpened()`
- `SendAudio()`

以及一组公共回调：

- `OnIncomingAudio(...)`
- `OnIncomingJson(...)`
- `OnAudioChannelOpened(...)`
- `OnAudioChannelClosed(...)`
- `OnNetworkError(...)`
- `OnConnected(...)`
- `OnDisconnected(...)`

这套接口的设计非常关键，因为 `Application::InitializeProtocol()` 正是依赖这组抽象注册统一回调。

### 公共状态

`Protocol` 基类维护了一些所有实现共享的会话信息：

- `server_sample_rate_`
- `server_frame_duration_`
- `session_id_`
- `last_incoming_time_`
- `error_occurred_`

其中 `session_id_` 是整套 listen/abort/mcp 消息能正确路由的前提。

### 公共控制消息

`protocol.cc` 已经把几类通用 JSON 控制消息收口成统一方法：

- `SendStartListening(mode)`
- `SendStopListening()`
- `SendAbortSpeaking(reason)`
- `SendWakeWordDetected(text)`
- `SendMcpMessage(payload)`

这意味着：如果你只是想扩展控制语义，未必需要改具体传输实现，先看能不能在基类统一收敛。

## 消息语义

两种协议实现共享同一套核心 JSON 语义：

| 消息 | 方向 | 作用 |
| --- | --- | --- |
| `hello` | 双向 | 握手、能力协商、音频参数对齐 |
| `listen` | 设备 -> 服务端 | 开始/停止监听，或上报唤醒词命中 |
| `abort` | 设备 -> 服务端 | 打断 speaking |
| `mcp` | 双向 | 设备能力调用与结果返回 |
| `goodbye` | 主要用于 MQTT | 关闭会话 |
| `stt / llm / tts / system / alert` | 服务端 -> 设备 | 驱动 UI、播放、系统行为 |

### `listen` 的三种常见状态

- `state: "start"`: 开始录音
- `state: "stop"`: 停止录音
- `state: "detect"`: 命中唤醒词

### `listen.mode`

`Protocol::SendStartListening()` 会把 `ListeningMode` 映射成：

- `auto`
- `manual`
- `realtime`

这和 `Application` 的监听模式控制是直接对齐的。

## WebSocket 实现

### 总体特征

WebSocket 实现最直接：

- `Start()` 基本是空操作
- 真正建立连接在 `OpenAudioChannel()`
- 一条连接同时承载控制消息和音频二进制帧

### 握手流程

1. 读取 `Settings("websocket")` 中的 `url / token / version`
2. 创建 WebSocket 对象
3. 设置请求头：
   - `Authorization`
   - `Protocol-Version`
   - `Device-Id`
   - `Client-Id`
4. 注册 `OnData` 和 `OnDisconnected`
5. 连接服务器
6. 发送客户端 `hello`
7. 等待服务端 `hello`
8. 收到后设置 `session_id_` 和服务端音频参数
9. 触发 `on_audio_channel_opened_`

### 音频承载

WebSocket 支持三种二进制协议版本：

| 版本 | 特点 |
| --- | --- |
| `1` | 直接发送纯 Opus payload |
| `2` | `BinaryProtocol2`，带 `version / type / timestamp / payload_size` |
| `3` | `BinaryProtocol3`，更轻量，只有 `type / payload_size` |

`version 2` 最重要的附加能力是时间戳字段，可为服务端 AEC 提供上下文。

### 收包逻辑

`OnData(...)` 根据 `binary` 区分两条路径：

- `binary = true`
  - 按版本解析音频包
  - 包装成 `AudioStreamPacket`
  - 回调给 `on_incoming_audio_`
- `binary = false`
  - 解析 JSON
  - 如果是 `hello` 就走 `ParseServerHello`
  - 否则交给 `on_incoming_json_`

### 关闭语义

WebSocket 的 `CloseAudioChannel()` 很简单：

- 不发送 `goodbye`
- 直接 `websocket_.reset()`

所以 WebSocket 的会话结束更像“断连接即结束”，不是“保留控制连接、只关音频面”。

## MQTT + UDP 实现

### 总体特征

MQTT 版本是双通道设计：

- MQTT: 控制消息、握手、STT/TTS/MCP JSON
- UDP: 实时音频流

这意味着 MQTT 模式下“控制连接在线”不等于“音频通道已打开”。

### 启动与重连

`Start()` 会直接调用 `StartMqttClient(false)`，先把 MQTT 控制面连上。

一个关键差异是它有重连定时器：

- MQTT 断开时启动 60 秒后重连
- 但只有 `Application` 当前处于 `idle` 时才会尝试重连

这个限制是务实的，避免在 speaking/listening 中间重连导致状态更乱。

### 握手流程

1. 读取 `Settings("mqtt")` 中的 `endpoint / client_id / username / password / keepalive / publish_topic`
2. 建立 MQTT 连接
3. 注册 `OnConnected / OnDisconnected / OnMessage`
4. `OpenAudioChannel()` 时发送客户端 `hello`
5. 等待服务端 `hello`
6. 解析 `session_id_`、服务端音频参数、UDP 地址、端口、AES key、nonce
7. 创建 UDP 对象并绑定回调
8. 连接 UDP 服务器
9. 触发 `on_audio_channel_opened_`

### 为什么 MQTT 的 hello 更重

因为服务端不仅要告诉客户端“参数对齐成功”，还要下发：

- `udp.server`
- `udp.port`
- `udp.key`
- `udp.nonce`

也就是说 MQTT 模式下的 hello 同时承担“申请音频通道”和“下发音频通道密钥材料”两个职责。

### UDP 音频格式

MQTT 模式的音频包不是裸 Opus，而是 AES-CTR 加密后的 UDP 包。代码里使用的 nonce 头布局可以概括为：

```text
| type 1B | flags 1B | payload_len 2B | ssrc 4B | timestamp 4B | sequence 4B | payload |
```

发送时：

- 从服务端 hello 拿到 `nonce`
- 把 payload 长度、timestamp、sequence 写进 nonce 指定位置
- 用 AES-CTR 加密 Opus payload
- 拼成 UDP 包发出

接收时：

- 校验最小长度和 `type == 0x01`
- 读取 `timestamp`、`sequence`
- 用同样的 AES-CTR 参数解密 payload
- 包装成 `AudioStreamPacket` 回调给上层

### 序列号语义

MQTT 模式额外维护：

- `local_sequence_`: 本地发送序列
- `remote_sequence_`: 远端接收序列

代码会：

- 丢弃明显过旧的包
- 对跳序包记录警告

这是 MQTT+UDP 模式相对 WebSocket 的额外复杂度来源。

### 关闭语义

MQTT 模式关闭音频通道时：

1. 先释放 UDP
2. 默认发送一条 `goodbye`
3. 回调 `on_audio_channel_closed_`

如果是服务端已经先发了 `goodbye`，则调用 `CloseAudioChannel(false)`，避免双方互发 goodbye 形成 ping-pong。

这里说明 MQTT 模式下“会话结束”是协议层明确协商的，不只是对象析构。

## `hello` 消息的作用

无论哪种协议，`hello` 都不仅是“打招呼”，而是一次能力与参数协商。

客户端 hello 会声明：

- `type: "hello"`
- `version`
- `transport`
- `features`
  - 至少可能有 `mcp: true`
  - 可选 `aec: true`
- `audio_params`
  - `format: opus`
  - `sample_rate: 16000`
  - `channels: 1`
  - `frame_duration: 60`

服务端 hello 则会返回：

- `transport`
- `session_id`
- 服务端音频参数
- 对于 MQTT 还包括 UDP 连接信息

因此 `OpenAudioChannel()` 真正等待的是一次“协商完成事件”，而不是 socket 连接事件。

## 超时与错误语义

`Protocol::IsTimeout()` 用 `last_incoming_time_` 判断通道是否超时，阈值是 120 秒。

这会直接影响：

- `IsAudioChannelOpened()`
- 上层状态判断
- 通道是否需要重建

此外，`SetError()` 会：

1. 标记 `error_occurred_ = true`
2. 通过 `on_network_error_` 把错误抛给 `Application`

而 `Application` 最终会把这类错误转成 `MAIN_EVENT_ERROR`，回退到 `idle` 并提示用户。

## 与 `Application` 的协作边界

协议层和 `Application` 的边界很清晰：

- `Application` 决定什么时候建会话、什么时候开始监听、什么时候打断
- `Protocol` 负责把这些意图翻译成具体报文
- `Protocol` 收到 JSON 或音频后，回调给 `Application`
- `Application` 再决定是否更新 UI、切状态、调用 `McpServer`

例如：

- `Application::HandleStateChangedEvent()` 会调用 `SendStartListening(...)`
- `Application::OnIncomingJson` 会解释 `tts/stt/llm/mcp/system/alert`

这层边界非常干净，是后面替换服务端或改传输协议时最值得保护的地方。

## MCP 在协议层里的位置

MCP 并不是单独的传输层，而是封装在基础协议的 JSON 消息里：

```json
{
  "session_id": "...",
  "type": "mcp",
  "payload": { ... JSON-RPC 2.0 ... }
}
```

协议层只负责运这个壳，不理解 `payload` 里的 JSON-RPC 细节。真正的解析发生在：

- 收到服务端 `type: "mcp"` 时 -> `Application` -> `McpServer::ParseMessage(...)`
- 设备主动发 MCP 结果时 -> `Application::SendMcpMessage(...)` -> `Protocol::SendMcpMessage(...)`

这意味着：如果后续改 MCP 工具能力，通常不该改协议层；如果改 `mcp` 外层封包格式，才需要动这里。

## 两种实现的差异总结

| 维度 | WebSocket | MQTT + UDP |
| --- | --- | --- |
| 控制面 | WebSocket | MQTT |
| 音频面 | WebSocket binary | UDP |
| 连接时机 | `OpenAudioChannel()` 时才连 | `Start()` 先连 MQTT，`OpenAudioChannel()` 再开 UDP |
| 会话关闭 | 直接断 WebSocket | 释放 UDP，通常发送 `goodbye` |
| 音频保护 | 可选二进制协议版本 | AES-CTR 加密 + 序列号 |
| 重连策略 | 未见专门重连定时器 | MQTT 断线后定时重连 |
| 复杂度 | 低 | 高 |

## 二次开发落点

### 适合改协议层的场景

- 接入新的传输方式
- 调整 hello 握手字段
- 修改音频二进制封包格式
- 改善重连、超时、序列号策略
- 加入新的通道级错误恢复逻辑

### 不适合直接改协议层的场景

- UI 如何响应 `tts/stt/llm`
- 什么时候进入 listening/speaking
- MCP 工具具体业务逻辑

这些应继续留在 `Application` 或 `McpServer`。

## 风险点与待确认

- `Protocol` 提供了 `OnDisconnected(...)`，但当前 `Application` 只显式注册了 `OnConnected` 和 `OnNetworkError`，没有消费这一路信号。
- WebSocket 的 `CloseAudioChannel()` 只是 reset 对象，没有显式 goodbye 语义；如果以后服务端强依赖会话结束通知，需要重新评估。
- MQTT 的重连只在 `idle` 状态触发，这个策略很稳，但可能导致某些非 idle 长时场景下恢复偏慢。
- `IsTimeout()` 只看“最近一次收到数据”的时间，不区分是 JSON 还是音频；如果未来业务心跳策略变化，需要复核是否仍合理。

## 一句话总结

协议层把“设备如何说、听、握手、打断、调用 MCP”统一成了一套会话接口，而 WebSocket 和 MQTT+UDP 只是这套接口下的两种不同传输实现。
