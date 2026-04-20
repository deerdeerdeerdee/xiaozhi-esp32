---
title: 协议层深度拆解
status: active
summary: 解释 Protocol 抽象层如何统一会话控制消息，并比较 WebSocket 与 MQTT+UDP 两种实现的握手、音频承载、错误处理和重连策略。
keywords: [protocol, websocket, mqtt, udp, hello, session, mcp, transport, aes-ctr, binary-protocol]
source_files: [main/application.cc, main/ota.cc, main/protocols/protocol.h, main/protocols/protocol.cc, main/protocols/websocket_protocol.h, main/protocols/websocket_protocol.cc, main/protocols/mqtt_protocol.h, main/protocols/mqtt_protocol.cc, docs/websocket.md, docs/mqtt-udp.md, docs/mcp-protocol.md]
updated: 2026-04-20
---

# 协议层深度拆解

## 如果你是软件开发者，先这样理解

- `Protocol` 可以先类比成一个传输抽象接口或客户端 SDK 门面，上层只依赖统一能力，不依赖具体传输实现。
- `WebSocket` 和 `MQTT + UDP` 在这里更像两套底层 transport adapter，它们共享同一套会话语义，但实现成本和复杂度不同。
- 这篇文档最适合先看生命周期、握手和消息语义，再看二进制音频承载细节。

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

## 用 Java Web 背景做一层角色映射

如果你来自 `Java Web` 或后端开发背景，可以先把协议层理解成“设备侧的统一客户端通信门面”。

| 你熟悉的软件概念 | 在这个项目里的近似对应 | 先怎么理解 |
| --- | --- | --- |
| 一个统一的 client interface | `Protocol` | 上层只依赖统一接口，不关心具体传输 |
| 两个不同实现的 SDK adapter | `WebsocketProtocol` / `MqttProtocol` | 同一套会话语义的两种底层实现 |
| 控制面 API | JSON 消息 | `hello / listen / abort / mcp / goodbye` |
| 数据面流 | 音频二进制 | Opus 音频包，承载方式因协议而异 |
| 长连接客户端 | WebSocket / MQTT | 保持与服务端的持续会话 |
| 控制面和数据面拆分 | MQTT + UDP | MQTT 管控制，UDP 管实时音频 |

你可以先把协议层拆成两层来看：

1. 统一会话语义
   - 开会话
   - 发控制消息
   - 发上行音频
   - 收 JSON
   - 收下行音频
2. 底层传输实现
   - WebSocket 单通道
   - MQTT 控制 + UDP 音频双通道

这两层不要混着看。

第一次读这篇时，先抓第 1 层，后面再补第 2 层，会轻松很多。

## 第一次读源码时的最小抓手

如果你第一次真正打开 `main/protocols/`，推荐只先盯下面几个入口：

1. `protocol.h`
2. `Protocol::SendStartListening()` / `SendStopListening()` / `SendMcpMessage()`
3. `WebsocketProtocol::OpenAudioChannel()`
4. `WebsocketProtocol::ParseServerHello()`
5. `MqttProtocol::Start()`
6. `MqttProtocol::OpenAudioChannel()`
7. `MqttProtocol::ParseServerHello()`
8. `MqttProtocol::SendAudio()`

这样读的原因是：

- `protocol.h` 回答“统一接口长什么样”
- `protocol.cc` 回答“公共控制消息怎么拼”
- `WebsocketProtocol::OpenAudioChannel()` 回答“WebSocket 路线怎么建会话”
- `MqttProtocol::Start()` + `OpenAudioChannel()` 回答“MQTT 路线为什么是两阶段”
- `ParseServerHello()` 回答“真正什么时候算会话打开”
- `MqttProtocol::SendAudio()` 回答“为什么 MQTT 路线复杂得多”

你只要先把这些函数看顺，就已经抓住协议层主干了。

## 第一次阅读时不要卡住的点

下面这些内容第一次读时知道“它们属于哪一类问题”就够，不要一开始死磕实现细枝末节：

- `BinaryProtocol2 / BinaryProtocol3`
  - 先把它们当成 WebSocket 音频二进制包的不同协议头
- `AES-CTR`
  - 先把它当成 MQTT+UDP 路线下的音频加密方式
- `nonce`
  - 先把它当成加密所需的包级上下文，不用第一次就研究每个字节
- `sequence`
  - 先把它当成 UDP 音频包去重和乱序检测的序列号
- `frame_duration / sample_rate`
  - 先把它们当成会话协商得到的音频参数

第一次读协议层，最应该抓的不是这些底层细节，而是：

- 会话什么时候算建立成功
- 上层通过什么统一接口驱动协议层
- 服务端消息什么时候回到 `Application`
- 两种实现到底在哪一层分岔

## 用一条“开始监听”链路串着读

如果你想像后端排查一次调用链那样读源码，最适合先顺这一条：

```text
Application::InitializeProtocol()
  -> 选择 Protocol 实现
  -> 注册 OnIncomingJson / OnIncomingAudio / OnAudioChannelOpened 等回调
  -> protocol_->Start()

用户触发开始对话
  -> Application::HandleToggleChatEvent()
  -> ContinueOpenAudioChannel()
  -> protocol_->OpenAudioChannel()
  -> 发送客户端 hello
  -> 等待服务端 hello
  -> ParseServerHello()
  -> on_audio_channel_opened_
  -> Application::HandleStateChangedEvent()
  -> protocol_->SendStartListening(...)
```

这条链路有两个非常重要的阅读价值：

- 它把 `Application` 和 `Protocol` 的边界串起来了
- 它让你看清“连接成功”不等于“音频会话可用”

### WebSocket 路线怎么理解

可以先把它理解成：

- `OpenAudioChannel()` 时才真正创建并连接 WebSocket
- 连接成功后立刻发 `hello`
- 收到服务端 `hello` 才算音频会话真正打开

所以 WebSocket 路线更像：

- 一条连接承载控制面和数据面

### MQTT 路线怎么理解

可以先把它理解成：

- `Start()` 先把 MQTT 控制连接连上
- `OpenAudioChannel()` 再通过 `hello` 申请 UDP 音频通道
- 服务端 `hello` 返回 UDP 地址、端口、密钥、nonce
- 之后才真正能收发音频

所以 MQTT 路线更像：

- 先连控制总线
- 再申请一个独立的数据通道

这和很多后端系统里的“控制面 / 数据面分离”是同一种思路。

## 设备接入服务器的细时序图

这一节专门回答一个很具体的问题：

- 设备到底先连谁
- 什么时候拿服务器配置
- 什么时候真正进入对话服务器
- WebSocket 和 MQTT 路线在时序上到底差在哪

最关键的前置结论是：

- 设备通常不是一上电就直接连“对话服务器”
- 它一般会先连“配置/激活/OTA 服务器”
- 拿到 `mqtt` 或 `websocket` 配置后，才去接入真正的会话服务

### 1. 从联网到拿到会话配置的总链路

```mermaid
sequenceDiagram
    participant Board as Board/Network
    participant App as Application
    participant Ota as Ota
    participant Cfg as 配置/OTA服务器
    participant Proto as Protocol
    participant Sess as 会话服务器

    Board->>App: Network Connected
    App->>App: HandleNetworkConnectedEvent()
    App->>App: 创建 ActivationTask
    App->>Ota: new Ota()
    App->>Ota: CheckAssetsVersion()
    App->>Ota: CheckNewVersion()
    Ota->>Cfg: HTTP CheckVersion
    Cfg-->>Ota: firmware + activation + mqtt/websocket + server_time
    Ota->>Ota: 写入 Settings("mqtt") 或 Settings("websocket")
    alt 需要激活
        App->>Ota: Activate()
        Ota->>Cfg: HTTP POST /activate
        Cfg-->>Ota: activation success / timeout
    end
    App->>App: InitializeProtocol()
    alt OTA 返回 mqtt 配置
        App->>Proto: 创建 MqttProtocol
    else OTA 返回 websocket 配置
        App->>Proto: 创建 WebsocketProtocol
    else 未返回协议配置
        App->>Proto: 默认回退 MqttProtocol
    end
    App->>Proto: protocol->Start()
    Note over Proto,Sess: 这一步只是准备协议层，不一定已经打开音频会话
```

这张图里要特别区分两类服务器：

- `配置/OTA服务器`
  - 提供版本检查、激活、协议接入参数
- `会话服务器`
  - 真正承接语音会话、JSON 控制消息、音频流

### 2. WebSocket 路线的细时序

```mermaid
sequenceDiagram
    participant User as 用户/按键/唤醒词
    participant App as Application
    participant WS as WebsocketProtocol
    participant Net as Network/WebSocket
    participant Sess as WebSocket会话服务器
    participant Audio as AudioService

    User->>App: ToggleChatState / WakeWordInvoke
    App->>App: ContinueOpenAudioChannel()
    App->>WS: OpenAudioChannel()
    WS->>WS: 从 Settings("websocket") 读取 url/token/version
    WS->>Net: CreateWebSocket(1)
    WS->>Sess: Connect(url)
    Sess-->>WS: WebSocket connected
    WS->>Sess: 发送 hello(JSON)
    Note over WS,Sess: hello 中声明 transport=websocket、audio_params、mcp 能力
    Sess-->>WS: 返回 hello(JSON)
    WS->>WS: ParseServerHello()
    WS->>WS: 保存 session_id / server_sample_rate / frame_duration
    WS-->>App: OnAudioChannelOpened()
    App->>App: SetListeningMode(...)
    App->>WS: SendStartListening(...)
    App->>Audio: EnableVoiceProcessing(true)
    Audio-->>App: on_send_queue_available
    App->>WS: SendAudio(packet)
    Sess-->>WS: JSON(tts/llm/stt/system/mcp)
    WS-->>App: OnIncomingJson(...)
    Sess-->>WS: Binary audio
    WS-->>App: OnIncomingAudio(packet)
    App->>Audio: PushPacketToDecodeQueue(packet)
```

这个分支的特点是：

- `Start()` 几乎不做事
- 真正建连接发生在 `OpenAudioChannel()`
- 控制消息和音频都走同一条 WebSocket
- 收到服务端 `hello` 之后，才算“会话真的打开了”

### 3. MQTT + UDP 路线的细时序

```mermaid
sequenceDiagram
    participant App as Application
    participant MQTT as MqttProtocol
    participant MqttSrv as MQTT服务器
    participant UdpSrv as UDP音频服务器
    participant Audio as AudioService

    App->>MQTT: protocol->Start()
    MQTT->>MQTT: StartMqttClient(false)
    MQTT->>MqttSrv: Connect(endpoint, client_id, username, password)
    MqttSrv-->>MQTT: MQTT connected

    App->>MQTT: OpenAudioChannel()
    MQTT->>MqttSrv: Publish hello(JSON)
    Note over MQTT,MqttSrv: hello 中声明 transport=udp、audio_params、mcp 能力
    MqttSrv-->>MQTT: OnMessage hello(JSON)
    MQTT->>MQTT: ParseServerHello()
    MQTT->>MQTT: 保存 session_id / server_sample_rate / frame_duration
    MQTT->>MQTT: 解析 udp.server / udp.port / key / nonce
    MQTT->>MQTT: 初始化 AES-CTR 上下文
    MQTT->>MQTT: CreateUdp(2)
    MQTT->>UdpSrv: udp_->Connect(server, port)
    MQTT-->>App: OnAudioChannelOpened()

    App->>MQTT: SendStartListening(...)
    App->>Audio: EnableVoiceProcessing(true)
    Audio-->>App: on_send_queue_available
    App->>MQTT: SendAudio(packet)
    MQTT->>MQTT: 用 key + nonce + sequence 加密音频
    MQTT->>UdpSrv: 发送加密 UDP 音频包

    UdpSrv-->>MQTT: 下行加密 UDP 音频包
    MQTT->>MQTT: 解密并校验 sequence
    MQTT-->>App: OnIncomingAudio(packet)
    App->>Audio: PushPacketToDecodeQueue(packet)

    MqttSrv-->>MQTT: JSON(tts/llm/stt/system/mcp/goodbye)
    MQTT-->>App: OnIncomingJson(...)
```

这个分支比 WebSocket 多了一层：

- MQTT 只是控制面
- UDP 才是音频面

所以它会多出下面这些步骤：

- 先建立 MQTT 控制连接
- 再通过 `hello` 申请 UDP 音频通道
- 服务端下发 `udp.server/port/key/nonce`
- 后续音频走加密 UDP

### 4. 三张图连起来后，最该记住的东西

如果把整个链路压缩成 4 句话，最值得记住的是：

1. 网络连上后，设备先访问配置/激活服务器，不是先访问对话服务器。
2. OTA 返回的 `mqtt` 或 `websocket` 配置，决定后面会用哪种协议接入会话服务。
3. `protocol->Start()` 只是准备协议层，真正开始一轮会话通常还要等 `OpenAudioChannel()`。
4. 无论 WebSocket 还是 MQTT，收到服务端 `hello` 并拿到 `session_id` 后，才算这轮语音会话真正建立完成。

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

## 对软件开发者最值得先记住的边界

如果把这一层压缩成几条最重要的工程边界，可以记成下面这样：

- `Application` 决定“何时开始一轮会话”
- `Protocol` 决定“怎样把这轮会话翻译成网络消息”
- `Protocol` 不决定 UI，也不决定状态机
- `Application` 不关心底层到底是 WebSocket 还是 MQTT+UDP

也就是说：

- 协议层更像一个“会话传输适配层”
- 不是“业务逻辑层”
- 也不是“音频处理层”

后面你如果改协议相关代码，先问一句：

- 我是在改会话语义？
- 还是在改具体传输细节？

这能帮你快速判断改动应该落在哪一层。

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
