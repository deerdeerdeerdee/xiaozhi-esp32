---
title: 自定义板型接入工作流
status: active
summary: 以 bread-compact-wifi 和 xmini-c3-v3 为模板，说明新增板型时从选基类、写 config、接构建链路到验证交付的完整流程。
keywords: [custom-board, board, workflow, release.py, kconfig, cmake, mcp]
source_files: [docs/custom-board.md, main/boards/common/board.h, main/boards/common/wifi_board.h, main/CMakeLists.txt, main/Kconfig.projbuild, scripts/release.py, main/boards/bread-compact-wifi/compact_wifi_board.cc, main/boards/xmini-c3-v3/xmini_c3_board.cc]
updated: 2026-04-18
---

# 自定义板型接入工作流

## 如果你是软件开发者，先这样理解

- 新增板型可以先类比成“给系统接入一个新的基础设施目标环境”，而不是简单改几个引脚常量。
- 选基类、接 `Kconfig`、接 `CMake`、写板级 `.cc`，本质上是在做装配和适配，不是在重写业务逻辑。
- 这篇文档最适合用“集成工作流”视角来读：先让系统识别新目标，再逐步补硬件能力。

## 核心结论

- 这个项目里“加一块板”不是只写一个 `config.h`，而是一次从 Kconfig、CMake、`config.json`、板级 `.cc` 到验证流程的完整接入。
- 最重要的第一步不是画引脚图，而是选对基类：`WifiBoard`、`Ml307Board`、`Nt26Board`、`RndisBoard` 或 `DualNetworkBoard`。
- 最适合当模板板读的不是最复杂的板子，而是像 `bread-compact-wifi` 这种“小而完整”的实现；如果要看“板级功能增强”，再看 `xmini-c3-v3`。
- 板级代码的核心职责是“把硬件能力实例化并接到系统入口”，不是在里面重写业务状态机。
- 如果没有硬件，依然可以先把接板方案做到 70% 完成：目录骨架、构建链路、职责划分、工具扩展、配置设计都能先落地。

## 关键文件

- `docs/custom-board.md`: 官方自定义板指南。
- `main/boards/common/board.h`: 板级根抽象和 `DECLARE_BOARD`。
- `main/boards/common/wifi_board.h` / `.cc`: Wi-Fi 型板卡公共网络逻辑。
- `main/Kconfig.projbuild`: 板型开关。
- `main/CMakeLists.txt`: `CONFIG_BOARD_TYPE_*` 到 `BOARD_TYPE`/源码目录的映射。
- `scripts/release.py`: 板型变体构建和 `sdkconfig_append` 注入。
- `main/boards/bread-compact-wifi/compact_wifi_board.cc`: 模板板，结构清晰。
- `main/boards/xmini-c3-v3/xmini_c3_board.cc`: 带电源管理、电池和厂商功能扩展的增强板。

## 推荐模板板

## `bread-compact-wifi`

推荐把它当作第一模板板，原因很简单：

- 继承 `WifiBoard`
- 代码短
- 有显示、按钮、LED、音频、MCP 工具
- 没有太多摄像头、电池、复杂总线和多网络切换负担

这块板非常适合回答“最小可用板级接入长什么样”。

## `xmini-c3-v3`

推荐把它当作第二模板板，原因是它补上了更真实的产品化元素：

- 真实音频 codec
- 电池监测
- 省电定时器
- `PressToTalkMcpTool`
- 按键行为和板级设置联动

它适合回答“如果一块板不只是点亮，而是开始做产品化体验，代码会怎么长”。

## 先建立正确的心智模型

新增板型的真实路径是：

```text
config.h / config.json / board.cc
  -> Kconfig 增加 BOARD_TYPE
  -> CMake 识别 BOARD_TYPE 并编入对应目录源码
  -> release.py 推导并追加 sdkconfig_append
  -> build 时注入 BOARD_NAME / BOARD_TYPE
  -> DECLARE_BOARD(create_board)
  -> Board::GetInstance()
  -> Application / AudioService / Display / MCP 通过 Board 访问硬件
```

所以真正的板级接入点不是一个，而是一串相互配合的点。

## 第一步：选对公共基类

### `WifiBoard`

适合：

- 普通 Wi-Fi 设备
- 单网络场景
- 大多数自制语音终端

它已经帮你处理：

- Wi-Fi 初始化
- 扫描/连接/断开回调
- 超时后进入配网模式
- `GetBoardJson()` / `GetDeviceStatusJson()` 的 Wi-Fi 部分

如果你的设备主要是 Wi-Fi 语音终端，优先从这里继承。

### `Ml307Board`

适合：

- ML307 4G 模块板

它已经处理：

- 模块探测
- 注册网络
- 4G 错误状态映射

### `Nt26Board`

适合另一类蜂窝接入，网络初始化逻辑与 `Ml307Board` 不同。

### `RndisBoard`

适合 USB RNDIS 网卡模式。

### `DualNetworkBoard`

适合一块板同时支持 Wi-Fi 和蜂窝，并且需要运行时切换网络策略。

这里要特别注意：

- `DualNetworkBoard` 主要复用的是网络接入策略
- 你的显示、音频、电池、按键通常仍在具体板类里实现

## 第二步：准备板目录骨架

一个最基本的板目录通常包含：

- `config.h`
- `config.json`
- `xxx_board.cc`
- `README.md`，可选

建议目录命名延续项目风格：

- `main/boards/<brand>-<board>/`
- 如果有厂商分层，再放在厂商子目录下

## 第三步：写 `config.h`

`config.h` 的定位是“板级硬件事实表”，适合放：

- 音频采样率
- I2S 引脚
- codec I2C 引脚和地址
- 按键 GPIO
- LED GPIO
- 屏幕分辨率、镜像、偏移
- 背光引脚

不适合放：

- 复杂业务逻辑
- 状态机分支
- 大量运行时判断

一个非常实用的经验是：`config.h` 里只放“不会因为运行时状态改变的硬件事实”。

## 第四步：写 `config.json`

`config.json` 主要服务于 `scripts/release.py`。

它定义：

- `target`
- `builds[].name`
- `builds[].sdkconfig_append`
- 可选 `manufacturer`

它的作用不是“给代码读”，而是“给构建系统读”。

### `release.py` 会做什么

从脚本实现可以确认它会：

1. 读取板目录下的 `config.json`
2. 推断或读取显式的 `CONFIG_BOARD_TYPE_*`
3. 执行 `idf.py set-target <target>`
4. 把 `sdkconfig_append` 追加进 `sdkconfig`
5. 用 `-DBOARD_NAME=<name> -DBOARD_TYPE=<board_type>` 触发构建

这说明：

- `builds[].name` 会进入最终构建身份
- `BOARD_NAME` 与 OTA 发布通道直接相关
- 不能随便复用别人的 `name`

## 第五步：把板型接入 Kconfig 和 CMake

### Kconfig

你要在 `main/Kconfig.projbuild` 的 `choice BOARD_TYPE` 里新增一个 `config BOARD_TYPE_XXX`。

这是“用户/构建系统能选到这块板”的前提。

### CMake

你要在 `main/CMakeLists.txt` 里新增对应分支，至少完成两件事：

1. 把 `CONFIG_BOARD_TYPE_XXX` 映射到 `BOARD_TYPE`
2. 让该目录下源码被编入当前组件

还可能顺带定义：

- 默认字体
- emoji 集合
- 屏幕资源参数

### 为什么两边都要改

因为这套链路是：

- Kconfig 负责“选项存在”
- CMake 负责“源码真的编进来”

只改一边都不完整。

## 第六步：写板级 `.cc`

板级 `.cc` 的职责最好稳定分成几块：

### 1. 硬件初始化

例如：

- `InitializeI2c()`
- `InitializeSpi()`
- `InitializeDisplay()`
- `InitializeCodecI2c()`
- `InitializePowerManager()`

### 2. 人机交互绑定

例如按钮和旋钮：

- `Application::ToggleChatState()`
- `Application::StartListening()`
- `Application::StopListening()`
- `EnterWifiConfigMode()`

### 3. 板级工具注册

通常写成：

- `InitializeTools()`

在这里把 `McpServer::GetInstance().AddTool(...)` 或独立控制器接进去。

### 4. 虚接口实现

至少要稳定回答这些问题：

- `GetAudioCodec()`
- `GetDisplay()`
- `GetNetwork()`，通常由基类提供
- `GetLed()`
- `GetBatteryLevel()`，如果有
- `SetPowerSaveLevel()`

### 5. 最后用 `DECLARE_BOARD`

只有写了：

```cpp
DECLARE_BOARD(MyBoardClass);
```

`Board::GetInstance()` 才知道要实例化谁。

## 板级职责应该放在哪里

这是最容易写散的地方，建议直接遵守下面这个分工。

### 应该放在板级代码里的

- 硬件初始化
- 按键到系统动作的映射
- 电池、背光、LED、屏幕等设备实例化
- 省电策略与本地外设联动
- 板特有 MCP 工具

### 不应该放在板级代码里的

- 整体对话状态机
- 协议握手流程
- TTS/STT/LLM 消息解析
- 通用的升级和激活逻辑

这些都应该继续留在：

- `Application`
- `Protocol`
- `Ota`
- `McpServer`

## 一个最小板型应具备什么

如果你要做“最小可启动板”，建议先满足这 5 项：

1. 能联网
2. 有一个 `Display`，哪怕是 `NoDisplay`
3. 有一个 `AudioCodec`，哪怕是 `NoAudioCodec`
4. 有至少一个按钮触发 `ToggleChatState()` 或 `EnterWifiConfigMode()`
5. 能正确返回 `GetBoardJson()` / `GetDeviceStatusJson()`

只要这五项成立，这块板通常就已经能接上系统主流程了。

## 板级 MCP 工具怎么加

板级工具最直接的接法是：

1. 在板构造函数里调用 `InitializeTools()`
2. 里面通过 `McpServer::GetInstance().AddTool(...)` 注册工具

项目里已有两种典型风格：

- 简单直接型：`LampController`
- 有状态持久化型：`PressToTalkMcpTool`

它们说明：

- 简单硬件控制可以直接封在一个小 controller 里
- 需要设置持久化时，可以结合 `Settings("vendor")`

## 推荐的接板步骤

如果你后面真的要接一块新板，我建议按这个顺序做：

1. 选基类
2. 复制一个最接近的模板板目录
3. 先改 `config.h`
4. 再改 `config.json`
5. 补 Kconfig
6. 补 CMake
7. 先让它能编过
8. 再逐步补显示、音频、按键、电池、MCP 工具

这个顺序的价值是：先确保构建链路成立，再补硬件细节，不会一开始就迷失在外设初始化里。

## 没有硬件时先做什么

没有硬件时依然可以先完成这些工作：

- 选好模板板和目标基类
- 新建板目录骨架
- 把 `config.h` 草案写出来
- 设计 `config.json` 变体
- 把 Kconfig/CMake 接好
- 把板级 MCP 工具先写出来
- 把按键行为和省电策略先定清楚

等真机到手后，你再补：

- 实际 GPIO 修正
- codec 初始化调试
- 屏幕时序调整
- 麦克风/喇叭联调

## 验证清单

最少要做这些验证：

1. `python scripts/release.py --list-boards --json` 能看到你的变体
2. `python scripts/release.py <board> --name <variant>` 能构建通过
3. `build/merged-binary.bin` 能产出
4. 运行时能进入联网流程
5. BOOT 或主按键能触发预期动作
6. 显示、音频、功耗策略至少不崩

如果改动在 `main/` 通用逻辑，不只是新增板目录，那么验证标准应高于“这块板能编过”。

## 常见坑

- 直接复用已有板型 `name`，未来 OTA 通道会混淆。
- 只加 `config.json`，没补 Kconfig/CMake，构建系统根本选不到。
- 把业务状态机写进板级按钮回调，后续维护会越来越乱。
- 在板级构造函数里做过重的网络或会话动作，容易和 `Application` 初始化顺序打架。
- `config.h` 混入运行时逻辑，后面很难迁移和复用。

## 一句话总结

新增板型的本质不是“适配一堆引脚”，而是把一块具体硬件稳定地接入 `Board -> Application -> Protocol -> Audio -> MCP` 这条系统主链路。
