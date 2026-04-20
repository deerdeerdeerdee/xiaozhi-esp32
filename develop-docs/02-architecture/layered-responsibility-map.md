---
title: 分层职责地图（面向 Java Web 开发者）
status: active
summary: 按实际代码解释 xiaozhi-esp32 的分层方式、职责边界，以及不同类型需求应该落到哪一层实现。
keywords: [layering, java-web, firmware, architecture, application, board, protocol, audio, display]
source_files: [main/main.cc, main/application.h, main/application.cc, main/audio/audio_service.h, main/protocols/protocol.h, main/display/display.h, main/boards/common/board.h, main/CMakeLists.txt, main/Kconfig.projbuild, main/idf_component.yml, scripts/release.py]
updated: 2026-04-19
---

# 分层职责地图（面向 Java Web 开发者）

## 如果你是软件开发者，先这样理解

- 这个项目也有“分层开发”的现实做法，但不是 `controller -> service -> dao -> db` 这条线，而是 `构建配置 -> 启动入口 -> 应用编排 -> 能力模块 -> 板级适配 -> 硬件/云端`。
- 你不需要每次开发都从 `main()` 开始重新推导全链路，但第一次必须把主链路跑通一遍，否则很难判断一个功能应该改在 `Application`、`Board`、`Protocol` 还是 `AudioService`。
- 这篇文档的目标不是解释所有模块细节，而是回答“我作为开发者，平时该站在哪一层写代码”和“什么时候必须回到全局视角”。

## 核心结论

- 这个项目的“业务层”主要体现在 `Application` 和若干能力模块的协作上，不是体现在 MVC 风格的请求分层上。
- `main/main.cc` 只是启动入口，不承载业务逻辑；大部分开发不应该直接改它。
- `Application` 是总编排层，负责状态、事件和跨模块副作用收口；它最像“应用内核”而不是 `Controller`。
- `Board` 体系是硬件适配层，负责把不同开发板的显示、按键、音频、网络、电源能力接到统一接口上。
- `AudioService`、`Protocol`、`Display`、`Ota/Settings/McpServer` 属于能力模块层，各自处理一个明确能力，不应承担整体业务编排。
- 日常开发可以按层定位修改点，但只要需求跨状态、跨线程、跨板型、跨协议，就必须回到全链路看影响面。

## 这篇和其他文档的关系

- [runtime-architecture.md](./runtime-architecture.md): 更侧重“系统怎么跑起来”。
- [../04-modules/application.md](../04-modules/application.md): 更侧重 `Application` 自身的事件模型和实现细节。
- 这篇文档补的是“职责分层地图”和“按需求找落点”的视角。

## 一张总图

```mermaid
flowchart TD
    A["构建与配置层<br/>CMake / Kconfig / release.py / idf_component.yml"] --> B["启动入口层<br/>main/main.cc"]
    B --> C["应用编排层<br/>Application + DeviceStateMachine"]
    C --> D["能力模块层<br/>AudioService / Protocol / Display / Ota / Settings / McpServer"]
    C --> E["板级适配层<br/>Board / WifiBoard / Ml307Board / 具体板型"]
    D --> F["外部系统<br/>云端协议服务 / OTA 服务 / MCP 消息"]
    E --> G["硬件层<br/>屏幕 / 按键 / 触摸 / 麦克风 / 喇叭 / 摄像头 / 电源"]
```

## 分层全景表

| 层级 | 在这个项目里的职责 | 典型文件 | 更接近 Java 世界里的什么 | 什么时候改这一层 |
| --- | --- | --- | --- | --- |
| 构建与配置层 | 选择芯片、板型、依赖、编译参数和发布产物 | `CMakeLists.txt`、`main/CMakeLists.txt`、`main/Kconfig.projbuild`、`main/idf_component.yml`、`scripts/release.py` | `pom.xml`、`application.yml`、CI 构建脚本 | 新增板型、切换分区、加依赖、改编译选项 |
| 启动入口层 | 初始化最基础运行前置，然后把系统交给总控层 | `main/main.cc` | `main()` 或 bootstrap 入口 | 极少改。只有启动顺序或最基础初始化变化时才动 |
| 应用编排层 | 汇总事件、驱动状态机、组织音频/协议/显示/OTA 协作 | `main/application.h`、`main/application.cc`、`main/device_state_machine.*` | 一个总编排 service 或应用内核 | 跨模块功能、状态切换、新交互流程 |
| 能力模块层 | 分别实现音频、协议、显示、配置激活、MCP 等单一能力 | `main/audio/*`、`main/protocols/*`、`main/display/*`、`main/ota.*`、`main/settings.*`、`main/mcp_server.*` | 专门的基础设施 client / subsystem | 某个能力本身要变，例如音频处理、协议字段、显示表现 |
| 板级适配层 | 把具体开发板的硬件连线、驱动初始化和交互入口接到统一接口 | `main/boards/common/*`、`main/boards/<board>/*` | 平台适配层 / runtime adapter | 新板型、按键/触摸行为、引脚、屏幕型号、电源管理 |
| 外部系统与硬件层 | 云端服务、OTA 服务、MCP 对端，以及板子上的实际器件 | 不在单一代码目录中 | 下游服务和物理基础设施 | 这里不直接写代码，但所有联调和约束都来自这一层 |

## 各层的实际边界

### 1. 构建与配置层

这一层决定“这次要给谁编译”。

关键文件：

- `CMakeLists.txt`
- `main/CMakeLists.txt`
- `main/Kconfig.projbuild`
- `main/idf_component.yml`
- `scripts/release.py`

可以先这样理解：

- `main/idf_component.yml` 类似 Maven 依赖声明。
- `main/Kconfig.projbuild` 类似一组设备侧功能开关和板型枚举。
- `main/CMakeLists.txt` 负责把选中的板型映射到实际源码和编译变量。
- `scripts/release.py` 负责把“板型配置”转成一次可复现的构建。

这一层不处理运行时业务逻辑，但它会强烈影响运行结果。比如：

- `CONFIG_BOARD_TYPE_M5STACK_CORE_S3=y` 决定选中哪个板型实现。
- `idf.py set-target esp32s3` 决定给哪种芯片架构编译。
- 分区表、Flash 大小、是否启用某个外设能力，都由这一层决定。

如果你发现“代码没问题，但这个板子根本编不过”或“同一套代码在另一个板型上行为完全不同”，先回到这一层排查。

### 2. 启动入口层

关键文件：

- `main/main.cc`

它的职责非常窄：

1. 初始化 NVS
2. 获取 `Application` 单例
3. 调 `Initialize()`
4. 调 `Run()`

也就是说，它只负责把系统拉起来，不负责具体业务行为。

这和 Spring Boot 的 `main()` 很像：你几乎每天都会经过它，但不代表每天都要修改它。

对开发者的实际建议：

- 第一次读代码必须看懂这一层。
- 日常功能开发尽量不要在这里塞逻辑。

### 3. 应用编排层

关键文件：

- `main/application.h`
- `main/application.cc`
- `main/device_state.h`
- `main/device_state_machine.h`
- `main/device_state_machine.cc`

这是最接近“应用层业务编排”的地方。

`Application` 管的是：

- 初始化显示、音频、网络回调
- 把板级网络事件、音频事件、定时器事件收敛到主循环
- 根据 `Ota` 配置决定用 `MqttProtocol` 还是 `WebsocketProtocol`
- 在 `idle / connecting / listening / speaking / activating` 等状态之间切换
- 控制什么时候打开音频通道、什么时候开始监听、什么时候停止说话

`DeviceStateMachine` 的边界更窄，它只负责“状态迁移是否合法”，不直接做副作用。

这层最像：

- 一个总编排 service
- 一个 actor 风格的应用内核
- 一个收口所有异步副作用的 orchestration 层

它不像：

- MVC 里的 `Controller`
- 一个纯算法类
- 一个简单工具类

这层最适合放：

- “按键点击后，如果当前在待机态就进入对话，否则中断播报”
- “联网成功后，如果尚未激活则启动激活流程”
- “收到服务端 JSON 后，决定更新显示、播放音频还是触发 MCP”

这层不适合放：

- 具体屏幕驱动细节
- 某个 I2C 设备初始化寄存器
- 某个协议帧的底层收发实现

### 4. 能力模块层

这一层不是一个文件，而是一组“单能力子系统”。

#### 4.1 音频模块

关键文件：

- `main/audio/audio_service.h`
- `main/audio/audio_service.cc`
- `main/audio/audio_codec.h`
- `main/audio/processors/*`
- `main/audio/wake_words/*`

职责：

- 麦克风输入
- 音频处理
- 唤醒词检测
- 编码发送
- 解码播放

它最像“媒体子系统”或“专门的音频 service”。

你应该在这里处理：

- PCM 到 Opus 的收发队列
- 回声消除、VAD、唤醒词模型
- 播放队列和音频功耗策略

不应该在这里决定：

- 当前系统是否应该进入 `listening`
- 收到某个网络事件是否要改变 UI 状态

那些属于 `Application`。

#### 4.2 协议模块

关键文件：

- `main/protocols/protocol.h`
- `main/protocols/websocket_protocol.*`
- `main/protocols/mqtt_protocol.*`

职责：

- 建立和维护服务端通信
- 发送音频、文本、控制消息
- 接收音频流和 JSON 控制消息

它最像“外部系统 client 适配层”。

你应该在这里处理：

- WebSocket / MQTT+UDP 的具体握手和帧格式
- hello 消息、会话 ID、协议字段
- 收到网络错误时如何上报回调

不应该在这里决定：

- 当前设备状态该切到 `speaking` 还是 `idle`
- 某个 JSON 到底要不要触发界面提示

这些决策应该由 `Application` 接回调后统一做。

#### 4.3 显示模块

关键文件：

- `main/display/display.h`
- `main/display/oled_display.*`
- `main/display/lcd_display.*`
- `main/display/lvgl_display/*`

职责：

- 状态栏
- 通知
- 表情
- 聊天消息
- 主题和界面容器

它最像“UI 渲染子系统”。

你应该在这里处理：

- 一个状态要怎样显示
- 某种显示设备如何 lock/unlock
- 不同显示实现如何复用统一接口

不应该在这里决定：

- 什么时候要进入某个设备状态
- 什么时候启动协议或音频通道

#### 4.4 配置、激活和系统服务模块

关键文件：

- `main/ota.*`
- `main/settings.*`
- `main/mcp_server.*`

职责：

- 拉取配置
- 设备激活
- 检查升级
- 注册和调用设备侧 MCP 工具

可以先把它们看成：

- 设备侧配置中心
- 设备侧升级服务
- 设备侧工具调用总线

这些模块一般不直接控制全局状态，而是由 `Application` 在合适的时机调用它们。

### 5. 板级适配层

关键文件：

- `main/boards/common/board.h`
- `main/boards/common/board.cc`
- `main/boards/common/wifi_board.*`
- `main/boards/common/ml307_board.*`
- `main/boards/<board>/<board>.cc`

这一层最值得用“适配器模式”去理解。

`Board` 抽象出了统一硬件能力：

- `GetDisplay()`
- `GetAudioCodec()`
- `GetNetwork()`
- `StartNetwork()`
- `GetLed()`
- `SetPowerSaveLevel()`

具体板型实现负责：

- 初始化哪块屏幕
- 按键和触摸怎么触发 `Application` 行为
- 音频 codec 用哪个芯片、I2C/I2S 怎么接
- 网络是 Wi-Fi、ML307 还是其他方式

这层最像：

- 平台适配层
- 驱动装配层
- 运行环境适配器

如果你来自 Java 背景，可以把它想成：

- `Application` 相当于“统一业务运行时”
- `Board` 相当于“不同部署环境对统一运行时暴露的能力适配器”

## 不是 MVC，而是“编排 + 能力 + 适配”

这类固件项目最容易误判的一点是：试图硬套 MVC。

更贴近现实的理解是：

```text
启动入口
    -> 把应用总控拉起来
应用总控
    -> 统一处理状态和事件
能力模块
    -> 各自处理音频 / 协议 / 显示 / OTA / MCP
板级适配
    -> 把具体硬件接入统一接口
```

这里没有一个天然对应 `DAO` 的核心层，因为这个项目的核心难点不在“持久化数据抽象”，而在“设备状态、异步事件、硬件能力和云端交互的组织方式”。

## 常见需求应该改哪一层

| 需求类型 | 优先看的层 | 常见落点 |
| --- | --- | --- |
| 修改启动时显示文案或状态提示 | 应用编排层 + 显示层 | `Application`、`Display` |
| 调整按钮、触摸、长按行为 | 板级适配层 + 应用编排层 | 具体板型 `.cc`、`Application` |
| 修改服务端 JSON 消息处理 | 应用编排层 + 协议层 | `Application::OnIncomingJson` 相关逻辑、`Protocol` |
| 修改音频队列、编码或唤醒词行为 | 音频模块层 | `AudioService`、处理器、唤醒词实现 |
| 新增板型 | 构建与配置层 + 板级适配层 | `config.json`、`Kconfig`、`CMake`、新板目录 |
| 修改 OTA、激活、配置拉取 | 系统服务模块层 + 应用编排层 | `ota.*`、`settings.*`、`Application` |
| 改主题、通知、表情 UI | 显示层 | `display/*` |
| 改联网协议细节 | 协议层 | `websocket_protocol.*`、`mqtt_protocol.*` |

## 什么时候必须回到全链路视角

下面这些场景，不建议只在一个模块里局部修改：

1. 需求跨多个状态

例如“唤醒词打断播报后立即重新开始监听”。  
这类需求同时涉及：

- `AudioService`
- `Protocol`
- `Application`
- `DeviceStateMachine`

2. 需求跨线程或事件源

例如“板级按键触发一个会话操作，但真正动作必须在主循环中串行执行”。  
这时要同时看：

- 板级回调入口
- `Application::Schedule()`
- 主循环中的事件位处理

3. 需求跨板型

例如“所有有触摸屏的板子都统一支持某个手势行为”。  
这时必须确认：

- 是不是应该放到共用基类
- 还是只适合某几个板型

4. 需求影响构建配置

例如“新增一个启用某摄像头的 SKU”。  
这不只是改 `.cc`，还会碰到：

- `config.json`
- `Kconfig`
- `main/CMakeLists.txt`
- 可能还有分区和依赖

## 第一次理解全局后，平时怎么开发

推荐的实际开发方式不是“每次都从 `main()` 看”，而是：

1. 先判断需求属于哪一层
2. 先在这一层内闭环理解实现
3. 再向上看一层，确认谁调用它
4. 向下看一层，确认它依赖谁
5. 最后只在必要时回到全局主链路

可以把它理解成：

- 第一次学习时，用“系统观”建立地图
- 日常开发时，用“分层观”找落点
- 出现跨层问题时，再切回“系统观”

## 一个最实用的阅读顺序

如果你是从 Java Web 迁移过来的，最推荐按下面顺序读：

1. [../01-overview/project-map.md](../01-overview/project-map.md)
2. [runtime-architecture.md](./runtime-architecture.md)
3. 本文
4. [../04-modules/application.md](../04-modules/application.md)
5. [../04-modules/protocol-layer.md](../04-modules/protocol-layer.md)
6. [../04-modules/audio-pipeline.md](../04-modules/audio-pipeline.md)
7. [../04-modules/display-system.md](../04-modules/display-system.md)
8. [../04-modules/board-framework.md](../04-modules/board-framework.md)

这个顺序的目的很明确：

- 先建立系统地图
- 再建立分层地图
- 然后再深入每个模块

## 一条样例链路：按键触发对话

下面这条链路，能把“分层协作”看得最清楚：

```text
具体板型按键/触摸回调
    -> 调用 Application::ToggleChatState() 或 StartListening()
    -> Application 主循环处理事件
    -> 根据当前状态决定是否 OpenAudioChannel
    -> Protocol 建立音频通道
    -> Application 切到 listening
    -> Display 更新状态
    -> AudioService 开始采集与发送
```

这条链路里每层的角色是：

- 板级适配层: 采集用户输入入口
- 应用编排层: 决定系统行为和状态变化
- 协议层: 建立对外链路
- 显示层: 呈现状态
- 音频层: 真正处理音频流

这正是这个项目的典型风格：  
不是“Controller 收请求然后一路调 Service/DAO”，而是“适配层触发事件，编排层统一收口，能力模块各司其职”。

## 对开发者的最终建议

- 先完整看懂一次从 `main/main.cc` 到 `Application` 再到 `Board/Protocol/AudioService` 的主链路。
- 之后日常开发不要执着从入口重新读，而要先判断功能该落在哪一层。
- 发现自己同时在改 `Board`、`Application`、`Protocol`、`AudioService` 时，说明这个需求已经是跨层需求，应该暂停一下，先画出影响面再动手。
- 如果一个需求只是“某个能力模块自身行为变化”，优先在模块内部完成，不要把细节抬到 `Application`。

## 待确认

- `main/mcp_server.*` 是否还应单独抽一篇“设备侧工具调用架构”文档，以免在当前分层图里被讲得过于简略。
- 后续如果仓库继续增加板型和子能力，可能需要把“能力模块层”再拆成“交互能力”和“系统服务能力”两张图。
