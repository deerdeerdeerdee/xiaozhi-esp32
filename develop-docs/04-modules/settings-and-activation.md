---
title: 配置、激活与 OTA 链路
status: active
summary: 解释 Settings、Ota、激活、服务端配置下发、协议选择和升级流程如何串成设备启动后的配置主链路。
keywords: [settings, ota, activation, mqtt, websocket, configuration, nvs]
source_files: [main/settings.h, main/settings.cc, main/ota.h, main/ota.cc, main/application.cc, main/boards/common/board.cc]
updated: 2026-04-18
---

# 配置、激活与 OTA 链路

## 如果你是软件开发者，先这样理解

- `Settings` + `Ota` 可以先看成“本地配置仓库 + 远程配置中心 + 激活服务 + 升级服务”的组合。
- 如果你熟悉 `application.yml`、配置中心、license/activation、在线升级，这篇文档的主线其实很接近，只是运行环境从服务器换成了设备。
- 阅读时先关注“配置怎么拿到、怎么落盘、怎么生效”，再看请求头、字段和 OTA 细节。

## 核心结论

- 这个项目里的 `Ota` 不只是“升级模块”，它同时承担了版本检查、设备激活、服务端配置下发和系统时间同步。
- `Settings` 是所有持久化配置的统一入口，底层就是 NVS；板型、协议、资源、厂商功能开关最后都会落到不同 namespace。
- 设备启动后真正的“把系统变成可对话状态”的关键链路是：`Application::ActivationTask()` -> `Ota::CheckVersion()` -> 配置写入 `Settings` -> `Application::InitializeProtocol()`。
- 是否使用 MQTT 或 WebSocket，不是编译期写死的，而是由服务端激活接口返回的配置决定。
- 对二次开发来说，理解这条链路比只理解 `Application` 更重要，因为很多产品化需求最后都要落到“配置从哪里来、什么时候写入、何时生效”。

## 关键文件

- `main/settings.h` / `main/settings.cc`: NVS 的薄封装，提供 `GetString/GetInt/GetBool` 与写回接口。
- `main/ota.h` / `main/ota.cc`: 版本检查、激活、升级、服务端配置写入。
- `main/application.cc`: 激活任务、协议初始化、升级触发和状态联动。
- `main/boards/common/board.cc`: 设备 UUID 初始化，会参与激活和服务端设备识别。

## 模块定位

可以把这条链路理解成“设备开机后的配置收敛器”：

```text
Board / SystemInfo
  -> 提供设备身份与系统信息
  -> Ota::CheckVersion()
  -> 服务端返回 firmware / activation / mqtt / websocket / server_time
  -> Settings 落盘
  -> Application::InitializeProtocol()
  -> 设备进入 idle，可开始对话
```

这里最容易低估的一点是：`ota.cc` 的职责远超“下载固件”。

## `Settings` 的职责边界

`Settings` 是一个很薄的 NVS 包装类，特点是：

- 构造时指定 namespace，例如 `Settings("mqtt", true)`
- 析构时如果发生写操作才 `nvs_commit`
- 没有复杂缓存，也没有 schema 管理
- 读写失败默认静默回退到默认值

这意味着它的定位不是“配置中心框架”，而是“稳定、低成本的 KV 持久层”。

### 当前能看到的主要 namespace

从代码里已经能确认这些命名空间：

- `board`: 设备 UUID
- `wifi`: `ota_url` 等网络侧配置
- `mqtt`: MQTT 连接参数
- `websocket`: WebSocket 连接参数
- `assets`: 资源下载 URL 等状态
- `vendor`: 厂商或板级自定义设置，例如 `press_to_talk`

这个分法很实用，后续二开时也建议延续：

- 通用协议配置放独立 namespace
- 板级自定义功能放 `vendor`
- 不要把所有东西都塞进一个 namespace

## 启动后的配置主链路

### 1. `Board` 先准备设备身份

`Board::Board()` 启动时会：

1. 打开 `Settings("board", true)`
2. 读取 `uuid`
3. 如果没有，就生成一个 UUID v4 并持久化

后面激活和协议握手里会用到：

- `Device-Id`: MAC
- `Client-Id`: UUID

所以 UUID 不是 UI 字段，而是整个设备身份的一部分。

### 2. `Application::ActivationTask()` 是配置收敛入口

联网成功后，`Application::HandleNetworkConnectedEvent()` 会拉起后台激活任务。任务主流程是：

1. 创建 `ota_`
2. `CheckAssetsVersion()`
3. `CheckNewVersion()`
4. `InitializeProtocol()`
5. 发出 `MAIN_EVENT_ACTIVATION_DONE`

所以系统并不是“先有协议再检查配置”，而是“先拉配置，再决定协议怎么建”。

## `Ota::CheckVersion()` 真正在做什么

### HTTP 请求头

`Ota::SetupHttp()` 会设置这些关键头：

- `Activation-Version`
- `Device-Id`
- `Client-Id`
- `Serial-Number`，如果 efuse 里存在
- `User-Agent`
- `Accept-Language`
- `Content-Type: application/json`

其中：

- `Device-Id` 来自 MAC
- `Client-Id` 来自 `Board` 生成的 UUID
- `User-Agent` 来自 `SystemInfo`

这说明服务端在做设备识别时，并不是只看一个字段。

### 请求体

`CheckVersion()` 默认会把 `board.GetSystemInfoJson()` 作为 POST body 发给服务端。这个 JSON 里已经包含：

- 设备 UUID
- 芯片信息
- 当前固件信息
- 分区表
- 当前运行分区
- 显示信息
- 板级信息

所以服务端不仅能决定“给不给升级”，还能按设备形态下发差异化协议配置。

### 响应体里承载的几类配置

代码已确认 `CheckVersion()` 会解析这些字段：

- `activation`
- `mqtt`
- `websocket`
- `server_time`
- `firmware`

它们分别影响：

- 是否需要展示激活码或 challenge
- 后续协议是 MQTT 还是 WebSocket
- 是否同步系统时间
- 是否触发固件升级

## 激活模型

### 两种激活信号

从 `ota.cc` 看，服务端可返回两种激活信息：

1. `activation.code`
   设备向用户展示激活码，配合后台或 App 完成绑定

2. `activation.challenge`
   设备侧用 challenge 生成签名后调用 `/activate`

如果没有这两类字段，设备就不会进入激活等待循环。

### challenge 激活流程

`Ota::Activate()` 的主逻辑是：

1. 从 `GetCheckVersionUrl()` 派生 `/activate`
2. 生成 `GetActivationPayload()`
3. POST 到服务端
4. `202` 视为还未完成，返回 `ESP_ERR_TIMEOUT`
5. `200` 表示激活成功

`GetActivationPayload()` 里，如果设备有序列号且芯片支持 HMAC，会生成：

- `algorithm`
- `serial_number`
- `challenge`
- `hmac`

所以这条链路已经有一定的设备身份校验意味，不只是“随便回个 OK”。

### 用户侧激活码展示

`Application::ShowActivationCode()` 不只是把数字显示到屏幕上，还会逐位播放数字音频。

这对无屏、小屏或远场设备很重要，也说明：

- 激活不是纯后台状态
- 它已经深度接入 UI 和音频提示链路

## 协议配置如何生效

### 落盘时机

`Ota::CheckVersion()` 在解析到 `mqtt` 或 `websocket` 字段时，会把响应里的键值直接写进对应 `Settings` namespace。

这意味着：

- 协议配置的真实来源是服务端响应
- `InitializeProtocol()` 只是消费配置，不负责生成配置

### 选择时机

`Application::InitializeProtocol()` 的判断很直接：

1. 如果 `ota_->HasMqttConfig()`，创建 `MqttProtocol`
2. 否则如果 `ota_->HasWebsocketConfig()`，创建 `WebsocketProtocol`
3. 如果都没有，默认回退 MQTT

这条规则非常重要，因为它说明“本次激活返回了什么”会直接决定当前启动使用哪条协议。

### 初始化后注册的回调

`InitializeProtocol()` 会继续把协议事件接到 `Application`：

- `OnConnected`: 收起提示
- `OnNetworkError`: 置错误事件
- `OnIncomingAudio`: speaking 状态下送入解码队列
- `OnAudioChannelOpened`: 调整功耗档位
- `OnAudioChannelClosed`: 回退到 `idle`
- `OnIncomingJson`: 处理 `tts/stt/llm/mcp/system/alert`

因此配置链路和业务链路的边界是：

- `Ota` 决定“连谁、怎么连”
- `Protocol` 负责“按这个配置发消息”
- `Application` 负责“收到消息后系统怎么响应”

## 升级链路

### 自动升级判定

`CheckNewVersion()` 里会：

1. 调 `ota_->CheckVersion()`
2. 如果 `HasNewVersion()` 为真，直接调用 `UpgradeFirmware()`
3. 否则 `MarkCurrentVersionValid()`

所以设备每次联网激活时，本身就伴随一次版本核验。

### `MarkCurrentVersionValid()` 的意义

如果当前运行分区状态是 `ESP_OTA_IMG_PENDING_VERIFY`，代码会调用 `esp_ota_mark_app_valid_cancel_rollback()`。

这说明项目已经接入 ESP-IDF OTA 回滚确认模型：

- 新固件首次启动
- 系统确认自己可正常运行
- 才把当前版本标记为有效

对二开来说，这一段不要轻易删，否则会破坏回滚语义。

### 固件升级时的系统处理

`Application::UpgradeFirmware()` 会：

1. 关闭音频通道
2. 提示用户正在升级
3. 切到 `upgrading`
4. 提升功耗档位
5. 停掉 `audio_service_`
6. 调 `Ota::Upgrade()`
7. 成功则重启，失败则恢复音频服务

这说明升级不是孤立下载动作，而是一次全系统模式切换。

## 二次开发落点

### 适合改这里的场景

- 更换激活接口或认证方式
- 修改服务端配置字段结构
- 增加新的持久化 namespace
- 调整升级提示、激活提示和失败重试策略
- 做私有云/私有协议接入

### 不适合直接改这里的场景

- 某个按钮按下后如何交互
- UI 某个页面怎么排版
- MCP 工具具体控制什么硬件

这些更适合留在板级代码、显示层或 `McpServer`。

## 对无硬件阶段的价值

这一层虽然跑不出完整设备体验，但非常适合先吃透：

- 你可以先明确未来私有部署或改协议时要动哪些文件
- 可以先设计你自己的 `vendor` 设置项
- 可以先定义服务端该返回什么字段
- 也可以提前判断哪些行为是“启动后立刻生效”，哪些需要重启或重建协议

## 风险点与待确认

- `Settings` 没有版本迁移机制；如果后续配置 schema 演进，可能要自己补 migration。
- `InitializeProtocol()` 只看 `HasMqttConfig()` / `HasWebsocketConfig()`，如果服务端同时返回两套配置，目前是 MQTT 优先。
- `GetCheckVersionUrl()` 先读 `wifi.ota_url` 再回退 `CONFIG_OTA_URL`；如果后续出现多网络类型专用 OTA 源，需要重新设计这层命名。
- challenge 激活依赖 efuse 序列号和 HMAC 支持，不同芯片或量产流程下需要再次验证。

## 一句话总结

配置、激活与 OTA 链路决定了“设备联网后变成什么样、连哪个服务、是否需要绑定、是否应该升级”，它其实是整个系统启动后的第二个控制平面。
