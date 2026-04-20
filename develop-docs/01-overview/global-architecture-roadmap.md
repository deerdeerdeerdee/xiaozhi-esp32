---
title: 全局认识与分层协作总览
status: active
summary: 从整机视角、分层视角和协作链路视角，系统建立对 xiaozhi-esp32 的全局认识，再把视角切到具体模块和实现。
keywords: [overview, architecture, layers, collaboration, application, board, audio, display, protocol, esp-idf]
source_files: [main/main.cc, main/application.h, main/application.cc, main/CMakeLists.txt, main/Kconfig.projbuild, main/boards/common/board.h, main/audio/audio_service.h, main/display/display.h, main/protocols/protocol.h, main/ota.h, main/settings.h, scripts/release.py]
updated: 2026-04-20
---

# 全局认识与分层协作总览

## 如果你先只想抓住全局

- 这个项目本质上是一个“跑在 ESP32 设备里的 AI 终端固件”，不是一个跑在 Windows/Linux + JVM 上的普通应用。
- 它的主干不是 `controller -> service -> dao`，而是 `构建配置 -> 启动入口 -> 应用编排 -> 能力模块 -> 板级装配 -> 硬件/云端`。
- `Application` 负责总编排，`Board` 负责把具体板子装起来，`AudioService / Display / Protocol / Ota / Settings / Assets / McpServer` 负责单项能力。

## 这篇文档解决什么问题

这篇文档不是单模块深挖，而是专门回答下面这些“第一次容易混”的问题：

- 这个项目从全局看，到底是一台什么样的系统
- 分层是怎么分的，各层的职责边界是什么
- 各层之间是怎样协作的，谁调用谁，谁依赖谁
- 当前仓库里的目录、代码和这些分层概念怎么对应
- 从全局进入局部时，最合理的阅读和理解路径是什么

如果你已经看过：

- [project-map.md](./project-map.md)
- [java-web-developer-onboarding.md](./java-web-developer-onboarding.md)

那么这篇文档就是把“项目地图”和“概念迁移”收束成一套稳定心智模型。

## 先把整机看成一张大图

```mermaid
flowchart TB
    subgraph Build["构建与产物"]
        B1["Kconfig / CMake / idf_component.yml / release.py"]
        B2["编译出固件 bin"]
    end

    subgraph Device["设备侧运行时"]
        D1["app_main()"]
        D2["Application"]
        D3["AudioService / Display / Protocol / Ota / Settings / Assets / McpServer"]
        D4["Board / 具体板型"]
    end

    subgraph Hardware["硬件"]
        H1["屏幕"]
        H2["麦克风 / 喇叭 / Codec"]
        H3["按键 / 触摸 / LED / 电池 / 摄像头 / 网络模组"]
    end

    subgraph Cloud["外部系统"]
        C1["OTA 服务"]
        C2["WebSocket 或 MQTT+UDP 服务"]
        C3["MCP 对端 / 上层 Agent 系统"]
    end

    B1 --> B2
    B2 --> D1
    D1 --> D2
    D2 --> D3
    D2 --> D4
    D4 --> H1
    D4 --> H2
    D4 --> H3
    D3 --> C1
    D3 --> C2
    D3 --> C3
```

这张图里最值得先记住的有 4 点：

1. `Build` 决定“给谁编、编出什么固件”。
2. `Application` 决定“系统现在该做什么”。
3. `Board` 决定“这块硬件到底怎么接、怎么初始化、向上暴露什么能力”。
4. `AudioService / Display / Protocol / Ota ...` 决定“某种能力具体怎么工作”。

## 用一句话概括这个项目的系统形态

它不是“某个功能模块的 demo 仓库”，而是一个完整的设备运行时：

- 有自己的启动链路
- 有自己的状态机
- 有自己的能力子系统
- 有自己的多板型硬件适配框架
- 有自己的配置、资源、激活、OTA 和云端会话机制

从这个角度看，它更像：

- 一个设备操作运行时
- 加上一组 AI 交互能力
- 再加上一套板级适配框架

## 全局分层总图

```mermaid
flowchart TD
    A["第 1 层: 构建与配置层<br/>Kconfig / CMake / idf_component.yml / release.py"] --> B["第 2 层: 启动入口层<br/>main/main.cc"]
    B --> C["第 3 层: 应用编排层<br/>Application + DeviceStateMachine"]
    C --> D["第 4 层: 能力模块层<br/>AudioService / Display / Protocol / Ota / Settings / Assets / McpServer"]
    C --> E["第 5 层: 板级装配层<br/>Board / WifiBoard / Ml307Board / DualNetworkBoard / 具体板型"]
    D --> F["第 6 层: 平台与依赖层<br/>ESP-IDF / FreeRTOS / esp_lcd / esp_sr / LVGL / 各类驱动组件"]
    E --> F
    F --> G["第 7 层: 物理硬件与外部系统<br/>屏幕 / 音频 / 按键 / 网络 / 电源 / OTA 服务 / 协议服务"]
```

这 7 层里，真正最常改的是中间 3 层：

- 应用编排层
- 能力模块层
- 板级装配层

## 各层分别负责什么

## 1. 构建与配置层

关键文件：

- `main/Kconfig.projbuild`
- `main/CMakeLists.txt`
- `main/idf_component.yml`
- `scripts/release.py`

它回答的问题是：

- 当前编给哪种芯片
- 当前选哪种板型
- 编译时启用哪些功能
- 依赖哪些 ESP-IDF 组件和第三方组件
- 最终产物叫什么、怎么打包

如果类比 Java：

- `idf_component.yml` 类似平台专用依赖声明
- `Kconfig` 类似一组编译期 profile / feature flags
- `CMakeLists.txt` 类似构建装配脚本
- `release.py` 类似面向板型变体的打包发布脚本

这一层不处理运行时业务，但它决定了“系统会不会按你预期那样被编出来”。

## 2. 启动入口层

关键文件：

- `main/main.cc`

职责非常窄：

1. 初始化 NVS
2. 获取 `Application` 单例
3. 调 `Initialize()`
4. 调 `Run()`

它像 Spring Boot 里的 `main()`，你必须知道它存在和它做了什么，但日常功能开发通常不应该把逻辑塞进这里。

## 3. 应用编排层

关键文件：

- `main/application.h`
- `main/application.cc`
- `main/device_state_machine.h`
- `main/device_state_machine.cc`

这是整个运行时的大脑。

它负责：

- 初始化阶段的资源编排
- 网络、音频、状态、定时器等事件收口
- 设备状态切换
- 跨模块协作
- 关键副作用的统一安排

它不直接做：

- 具体 LCD 驱动
- 具体音频芯片寄存器初始化
- 具体 WebSocket/MQTT 底层收发

它更像“系统 orchestration 层”，不是 MVC 里的 `controller`。

## 4. 能力模块层

关键目录和文件：

- `main/audio/`
- `main/display/`
- `main/protocols/`
- `main/ota.*`
- `main/settings.*`
- `main/assets.*`
- `main/mcp_server.*`

这一层的特点是“每个模块只专注一个能力域”。

### 音频模块

核心角色：

- 麦克风采集
- 唤醒词检测
- 编解码
- 播放
- 音频队列与处理链

### 显示模块

核心角色：

- 把系统状态和消息投影到屏幕上
- 管理状态栏、通知、表情、主题、聊天文本
- 屏蔽 OLED/LCD/Emote 路线差异

### 协议模块

核心角色：

- 和云端服务建链
- 发送音频和控制消息
- 接收 JSON 和 TTS/音频流
- 统一回调给 `Application`

### OTA / Settings / Assets / McpServer

核心角色：

- 设备激活、版本检查、升级
- 持久化设置
- 资源加载和主题注入
- 设备侧 MCP 工具注册与调用

这些模块彼此可以协作，但不应该替代 `Application` 去做整体编排决策。

## 5. 板级装配层

关键目录：

- `main/boards/common/`
- `main/boards/<board-name>/`

这一层最容易被误解。

正确理解是：

- `common/` 里主要是“可复用能力基类”和通用硬件封装
- 具体板目录才是真正的“整板装配代码”

也就是说：

- `WifiBoard` 不是一块完整板子
- `Ml307Board` 不是一块完整板子
- `DualNetworkBoard` 也不是一块完整板子

它们更多是在复用：

- 某类网络接入方式
- 某类通用能力

真正把显示、音频、触摸、电池、背光、网络等装成一整套设备的，是具体板型 `.cc`。

## 6. 平台与依赖层

这里主要包括：

- ESP-IDF
- FreeRTOS
- `esp_lcd`
- `esp_lvgl_port`
- `lvgl`
- `esp-sr`
- 音频 codec、触摸、相机等相关组件

这一层的角色是“平台能力提供者”和“底层驱动提供者”。

当前仓库很多代码最终都会落到这一层，但项目本身并不等于这一层。

## 7. 物理硬件与外部系统

包括：

- 物理屏幕
- 麦克风、喇叭、音频 codec
- 按键、触摸、LED
- 电池与电源芯片
- Wi-Fi / 4G / USB 网络接入
- OTA 服务
- 对话协议服务
- MCP 对端系统

这一层并不都在仓库中，但项目的很多限制和设计都来自这里。

## 仓库目录和分层的对应关系

| 仓库位置 | 主要角色 | 对应分层 |
| --- | --- | --- |
| `main/main.cc` | 启动入口 | 启动入口层 |
| `main/application.*` | 总编排与主循环 | 应用编排层 |
| `main/device_state_machine.*` | 状态规则 | 应用编排层 |
| `main/audio/` | 音频能力子系统 | 能力模块层 |
| `main/display/` | UI/显示能力子系统 | 能力模块层 |
| `main/protocols/` | 云端通信适配 | 能力模块层 |
| `main/ota.*` / `main/settings.*` / `main/assets.*` / `main/mcp_server.*` | 升级、配置、资源、工具调用 | 能力模块层 |
| `main/boards/common/` | 板级通用能力与可复用基类 | 板级装配层 |
| `main/boards/<board>/` | 具体板型装配 | 板级装配层 |
| `main/CMakeLists.txt` / `main/Kconfig.projbuild` | 编译期选板与功能开关 | 构建与配置层 |
| `scripts/release.py` | 面向板型变体的构建/打包 | 构建与配置层 |

## 一条最重要的启动协作链

下面这条链路回答“系统怎么从一坨源码变成运行中的设备”：

```mermaid
sequenceDiagram
    participant Power as 上电/复位
    participant Main as app_main()
    participant App as Application
    participant Board as Board
    participant Display as Display
    participant Audio as AudioService
    participant Net as Board Network
    participant Ota as Ota
    participant Proto as Protocol

    Power->>Main: 进入固件
    Main->>App: GetInstance()
    Main->>App: Initialize()
    App->>Board: GetInstance()
    Board-->>App: 返回当前板型对象
    App->>Board: GetDisplay()
    Board-->>Display: 返回已装配 Display
    App->>Display: SetupUI()
    App->>Board: GetAudioCodec()
    App->>Audio: Initialize(codec)
    App->>Audio: Start()
    App->>Board: SetNetworkEventCallback(...)
    App->>Board: StartNetwork()
    Net-->>App: Network Connected
    App->>Ota: CheckAssetsVersion()/CheckNewVersion()
    App->>Proto: InitializeProtocol()
    Main->>App: Run()
```

这条链里要特别注意两点：

1. `Board` 在很早阶段就介入，因为很多硬件能力都要先装出来。
2. `Protocol` 不是一上来就初始化，而是通常在联网、激活、配置拉取之后才初始化。

## 一条最重要的交互协作链

下面这条链路回答“用户触发一次交互时，各层如何协作”：

```mermaid
flowchart LR
    A["按钮 / 触摸 / 唤醒词 / 网络事件"] --> B["Board 或 AudioService 产生事件"]
    B --> C["Application 收口事件并判断当前状态"]
    C --> D["切换 DeviceState"]
    C --> E["调用 Protocol 打开/关闭音频通道"]
    C --> F["调用 Display 更新状态/消息/情绪"]
    C --> G["调用 AudioService 开始采集/播放"]
    E --> H["云端服务"]
    H --> I["Protocol 收到 JSON / 音频流"]
    I --> C
    G --> J["音频硬件"]
    F --> K["显示硬件"]
```

这个项目最核心的风格，就体现在这条链里：

- 事件从板级层或能力层产生
- `Application` 统一收口和编排
- 具体能力模块各司其职
- 结果再落到硬件或云端

## 各层之间最关键的 5 个协作关系

## 1. `Application` 和 `Board`

关系是：

- `Application` 向下从 `Board` 取统一硬件能力
- 某些板级本地交互又会反过来调用 `Application`

例如：

- `Application` 调 `board.GetDisplay()`
- 具体板型按键回调调 `Application::ToggleChatState()`

所以它们不是简单的单向调用，而是“能力下发 + 事件上报”的协作关系。

## 2. `Application` 和能力模块

关系是：

- `Application` 决定什么时候调用
- 模块决定具体怎么做

例如：

- `Application` 决定当前该显示“正在连接”
- `Display` 决定这句话怎么显示到屏幕

- `Application` 决定当前该打开音频通道
- `Protocol` 决定具体用 WebSocket 还是 MQTT+UDP 去建链

## 3. `Board` 和能力模块

关系是：

- `Board` 负责把某些能力对象装出来
- 能力模块负责使用这些对象或接入底层句柄

例如显示系统：

- `Display` 定义统一抽象接口
- 具体板型创建某个具体 `Display`
- 该 `Display` 内部再通过 `esp_lcd` / `LVGL` 操作真正的屏幕

这说明 `Board` 更像“装配层/工厂层”，不是所有运行时调用都必须经过它中转。

## 4. 项目代码和外部依赖

关系是：

- 项目代码负责系统组织和项目抽象
- 平台与第三方依赖负责底层能力实现

例如：

- 你自己写 `Application`、`Board`、`Protocol`、`Display`
- 但底下真正操作 LCD、I2C、SPI、音频处理、RTOS 任务调度，很多都来自 ESP-IDF 和相关组件

## 5. 本地设备和云端服务

关系是：

- 本地设备负责外设、交互、状态和一部分预处理
- 云端负责会话服务、配置、升级、AI 推理等外部能力

这个项目不是“所有智能都在设备本地完成”，而是一个终端设备 + 云端系统的组合体。

## 哪些代码是“我们自己负责的”，哪些是“依赖提供的”

| 类别 | 当前仓库自己负责 | 平台或外部依赖负责 |
| --- | --- | --- |
| 启动与编排 | `main/main.cc`、`Application`、状态机 | FreeRTOS task/event/timer 基础设施 |
| 板级适配 | `Board`、`boards/common`、具体板型 | GPIO/I2C/SPI/I2S/网络底层驱动 |
| 显示能力 | `Display` 抽象和项目自己的 UI 结构 | `esp_lcd`、`esp_lvgl_port`、`lvgl` |
| 音频能力 | `AudioService`、项目内音频流程 | `esp-sr`、音频 codec 相关底层能力 |
| 协议能力 | `Protocol`、`WebsocketProtocol`、`MqttProtocol` | TLS、socket、底层网络栈 |
| 升级与配置 | `Ota`、`Settings`、`Assets` | NVS、Flash、HTTP、文件与分区操作能力 |

这个表的意义是：

- 不是所有硬件功能都要你从寄存器开始自己写
- 但也不是“引一个包就全自动完成”

中间通常会经过：

- ESP-IDF / 第三方组件
- 项目自己的抽象封装
- 板级装配代码

## 你最应该稳定下来的 6 个心智模型

## 1. `Application` 不是控制器，而是总编排器

它处理的是：

- 状态
- 事件
- 副作用
- 跨模块协作

所以看它时，思维方式更接近“系统大脑”，不是“HTTP 入口”。

## 2. `Board` 不是每次操作硬件都必须经过的中间人

它更像：

- 装配层
- 工厂层
- 设备基础设施门面

它负责先把能力对象创建出来，之后很多运行时操作会直接落到这些对象内部。

## 3. 能力模块不是业务层，它们是可复用子系统

`AudioService`、`Display`、`Protocol`、`Ota` 都有自己的边界。

它们处理的是“某项能力怎么实现”，而不是“整个设备此刻应该如何行动”。

## 4. `boards/common/` 和具体板目录不是一回事

- `common/` 里更多是通用能力基类和复用逻辑
- 具体板目录才是整板装配结果

这两者不要混成同一层。

## 5. 初始化不是一步，而是分阶段完成

至少可以分成：

1. 启动入口初始化
2. 板级初始化
3. 应用初始化
4. 联网后的激活/协议初始化
5. 按需能力初始化

## 6. 这个项目的难点不在“业务表结构”，而在“状态 + 事件 + 硬件 + 云端协作”

所以第一次学习时，优先建立：

- 主链路
- 分层
- 协作关系

而不是一上来钻单个驱动实现。

## 从全局切到深入，最合理的阅读顺序

推荐顺序：

1. [project-map.md](./project-map.md)
2. [java-web-developer-onboarding.md](./java-web-developer-onboarding.md)
3. 本文
4. [../02-architecture/runtime-architecture.md](../02-architecture/runtime-architecture.md)
5. [../02-architecture/layered-responsibility-map.md](../02-architecture/layered-responsibility-map.md)
6. [../04-modules/application.md](../04-modules/application.md)
7. [../04-modules/protocol-layer.md](../04-modules/protocol-layer.md)
8. [../04-modules/audio-pipeline.md](../04-modules/audio-pipeline.md)
9. [../04-modules/display-system.md](../04-modules/display-system.md)
10. [../04-modules/board-framework.md](../04-modules/board-framework.md)
11. [../04-modules/settings-and-activation.md](../04-modules/settings-and-activation.md)

可以把这个顺序理解成三段：

### 第一段：建立全局地图

- `project-map`
- `java-web-developer-onboarding`
- 本文

目标是先回答：

- 项目是什么
- 分层怎么分
- 谁和谁协作

### 第二段：建立主链路和职责边界

- `runtime-architecture`
- `layered-responsibility-map`

目标是回答：

- 启动和运行时链路是什么
- 各层到底应该改什么，不该改什么

### 第三段：进入具体模块

- `application`
- `protocol-layer`
- `audio-pipeline`
- `display-system`
- `board-framework`
- `settings-and-activation`

目标是把每个能力域分别吃透。

## 如果你要改功能，先用这张表定位落点

| 你要改的东西 | 优先看的层 | 典型落点 |
| --- | --- | --- |
| 开机流程、对话状态、事件编排 | 应用编排层 | `main/application.cc` |
| 服务端建链、消息收发、协议字段 | 能力模块层 | `main/protocols/` |
| UI 样式、状态栏、聊天信息、表情 | 能力模块层 | `main/display/` |
| 麦克风、播放、AEC、唤醒词 | 能力模块层 | `main/audio/` |
| 按键、触摸、屏幕型号、音频 codec、引脚 | 板级装配层 | `main/boards/<board>/` |
| 新板型、新编译变体、分区和资源策略 | 构建与配置层 + 板级装配层 | `Kconfig` / `CMake` / `release.py` / `boards/` |
| 激活、升级、资源和设置 | 能力模块层 + 应用编排层 | `ota.*` / `assets.*` / `settings.*` |

## 一句话收口

这个项目最适合这样理解：

“它是一套运行在 ESP32 设备上的完整固件运行时，`Application` 负责总编排，能力模块负责单项能力，`Board` 负责把具体板子装成统一接口，底层再落到 ESP-IDF 和真实硬件；学习它时，先建立全局地图，再进入模块细节，效率最高。”
