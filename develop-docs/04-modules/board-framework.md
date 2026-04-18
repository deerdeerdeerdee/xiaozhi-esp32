---
title: 板级框架深度拆解
status: active
summary: 解释 Board 抽象、公共网络基类、板型选择链路、config.json 构建变体以及新增板子的实际接入路径。
keywords: [board, board-framework, wifi-board, ml307-board, dual-network-board, cmake, kconfig, release.py, custom-board]
source_files: [main/boards/common/board.h, main/boards/common/board.cc, main/boards/common/wifi_board.h, main/boards/common/wifi_board.cc, main/boards/common/ml307_board.h, main/boards/common/ml307_board.cc, main/boards/common/nt26_board.h, main/boards/common/nt26_board.cc, main/boards/common/rndis_board.h, main/boards/common/rndis_board.cc, main/boards/common/dual_network_board.h, main/boards/common/dual_network_board.cc, main/CMakeLists.txt, main/Kconfig.projbuild, scripts/release.py, docs/custom-board.md, main/boards/xmini-c3-v3/xmini_c3_board.cc, main/boards/yunliao-s3/yunliao_s3.cc]
updated: 2026-04-16
---

# 板级框架深度拆解

## 核心结论

- 这个项目的“板级适配”不是简单改几个引脚，而是一套完整的硬件抽象框架。
- `Board` 是硬件能力总入口，向上屏蔽显示、音频、网络、LED、电池、相机和功耗策略的差异。
- `main/boards/common/` 放的是“能力基类”和通用外设支持，不是某块具体开发板。
- 具体板目录里的 `.cc + config.h + config.json` 才是真正把某块板子实例化的地方。
- 选板链路是 `Kconfig -> CMake -> BOARD_TYPE/BOARD_NAME 宏 -> DECLARE_BOARD(create_board) -> Board::GetInstance()`。

## 关键文件

- `main/boards/common/board.*`: 板级抽象根类。
- `main/boards/common/wifi_board.*`: Wi-Fi 型板卡公共基类。
- `main/boards/common/ml307_board.*`: ML307 4G 型板卡公共基类。
- `main/boards/common/nt26_board.*`: NT26 型蜂窝板卡公共基类。
- `main/boards/common/rndis_board.*`: USB RNDIS 型板卡公共基类。
- `main/boards/common/dual_network_board.*`: Wi-Fi / 蜂窝双网络组合基类。
- `main/CMakeLists.txt`: 板型选择、板目录装配、`BOARD_TYPE`/`BOARD_NAME` 宏注入。
- `main/Kconfig.projbuild`: `BOARD_TYPE_*` 选项来源。
- `scripts/release.py`: 变体构建、`config.json` 解析、批量产物命名。
- `docs/custom-board.md`: 官方自定义板说明。

## 板级框架在系统中的位置

从系统结构看，`Board` 是硬件世界进入业务世界的总入口：

```text
Application
  -> Board::GetInstance()
     -> Display
     -> AudioCodec
     -> NetworkInterface
     -> Led / Backlight / Battery / Camera
```

`Application` 之所以能对 70+ 板型复用，前提就是大多数硬件差异都被吸收到 `Board` 体系内部了。

## `Board` 根抽象

### 单例入口

`Board::GetInstance()` 本质上调用的是：

```cpp
static Board* instance = static_cast<Board*>(create_board());
```

而 `create_board()` 由每个具体板文件底部的 `DECLARE_BOARD(MyBoardClass)` 宏生成。

这意味着：

- 全系统只会有一个板对象
- “当前板子是谁”在编译期就固定了
- 运行时没有再做动态板型探测

### 根类职责

`Board` 定义了所有板子都要回答的问题：

- 你是什么板型：`GetBoardType()`
- 你的网络怎么拿：`GetNetwork()` / `StartNetwork()`
- 你的显示、音频、LED、电池、相机在哪里
- 当前功耗档位怎么切：`SetPowerSaveLevel()`
- 你如何描述自己：`GetBoardJson()` / `GetDeviceStatusJson()`

根类还做了两件非常实际的事：

- 第一次启动时生成并持久化 `uuid_`
- 通过 `GetSystemInfoJson()` 汇总芯片、应用、分区表、显示和板级信息

因此 `Board` 不只是硬件抽象，也是设备自描述的来源之一。

## 公共基类分层

### 1. `WifiBoard`

`WifiBoard` 负责把 Wi-Fi 设备的共性收敛掉：

- 初始化 `WifiManager`
- 处理扫描、连接、断开、配网模式进入/退出
- 统一转发为 `NetworkEvent`
- 提供 `EnterWifiConfigMode()` 线程安全入口
- 管理 Wi-Fi 连接超时定时器
- 统一构造 Wi-Fi 类型的 `GetBoardJson()` / `GetDeviceStatusJson()`
- 统一映射功耗档位到 `WifiManager::SetPowerSaveLevel()`

重要理解点：

- `WifiBoard` 只解决“网络接入共性”
- 具体板子的屏幕、按钮、codec、电池仍由具体板类自己实现

### 2. `Ml307Board`

`Ml307Board` 封装的是 ML307 4G 模块接入：

- 用 `AtModem::Detect(...)` 探测模块
- 等待网络注册
- 把 `No SIM / Reg Denied / Init Failed / Timeout` 映射为 `NetworkEvent`
- 暴露蜂窝网络图标、运营商、IMEI、ICCID 等状态

和 `WifiBoard` 一样，它解决的是“4G 共性”，不是整板硬件初始化。

### 3. `Nt26Board`

`Nt26Board` 是另一条蜂窝网络路线，特点是：

- 依赖 `UartEthModem`
- 带独立的 CPU PM lock 和 network ready timeout timer
- 事件模型更偏“网络调制解调器驱动”

它和 `Ml307Board` 的存在说明，这个项目的“网络基类”不是只有 Wi-Fi 和一种 4G。

### 4. `RndisBoard`

`RndisBoard` 面向 USB RNDIS 网卡场景：

- 初始化 USB CDC / RNDIS 驱动
- 通过以太网事件和 IP 事件判断联网状态
- 对上仍然暴露 `NetworkEvent`

这说明板级网络抽象并不绑定“无线网络”，它绑定的是“能给上层提供 `NetworkInterface` 的接入方式”。

### 5. `DualNetworkBoard`

`DualNetworkBoard` 是一个特别值得注意的设计：

- 它本身继承 `Board`
- 但内部组合了一个 `current_board_`
- 当前网络类型可在 `WifiBoard` 和 `Ml307Board` 之间切换

一个容易误解的点是：

- `DualNetworkBoard` 只把网络相关接口委托给 `current_board_`
- 具体板子的显示、音频、背光、电池等，通常仍在最外层具体板类里重写

所以它不是“把整块板完全组合成两个子板”，而是“把网络接入策略做成可切换组件”。

## 具体板目录的职责

每块板通常至少包含：

- `xxx_board.cc`: 具体板类实现
- `config.h`: 引脚和硬件参数
- `config.json`: 构建变体定义
- `README.md`: 可选说明

### 具体板类通常做什么

构造函数里往往会做这些事：

- 初始化 I2C / SPI / LCD / 电源芯片
- 初始化按钮和按键行为
- 初始化 MCP 工具
- 初始化省电定时器
- 初始化电池监测

然后重写一组硬件接口：

- `GetAudioCodec()`
- `GetDisplay()`
- `GetBacklight()`
- `GetLed()`
- `GetBatteryLevel()`
- `SetPowerSaveLevel()`

## 两个真实例子

### `xmini-c3-v3`

`main/boards/xmini-c3-v3/xmini_c3_board.cc` 是典型的 `WifiBoard` 风格：

- 继承 `WifiBoard`
- 自己初始化 OLED、ES8311、按钮、电池和省电定时器
- 按钮直接联动 `Application::ToggleChatState()` 或 PTT
- `SetPowerSaveLevel()` 在调用 `WifiBoard::SetPowerSaveLevel()` 前先唤醒本地省电定时器

这个例子非常适合学习“单网络 + 小屏 + 简单按键”的板子怎么写。

### `yunliao-s3`

`main/boards/yunliao-s3/yunliao_s3.cc` 是典型的 `DualNetworkBoard` 风格：

- 继承 `DualNetworkBoard`
- 自己仍负责 LCD、音频 codec、电源管理、背光、电池和按键
- 双击按钮可切网络或切 AEC
- 通过 MCP 工具暴露 `set_aec`、`switch_TFT`

这个例子很适合学习“网络复用基类 + 板级业务增强”的组合写法。

## 编译期选板机制

板级选择是编译期完成的，不是运行时扫描。

### 第一步：Kconfig

`main/Kconfig.projbuild` 定义了大量 `BOARD_TYPE_*` 选项。用户或构建脚本最终会启用其中一个。

### 第二步：CMake 映射

`main/CMakeLists.txt` 根据 `CONFIG_BOARD_TYPE_*` 映射：

- `BOARD_TYPE`
- 可选 `MANUFACTURER`
- 以及默认字体、emoji、分辨率等板级资源参数

然后用 `file(GLOB ...)` 把对应目录下的 `*.cc/*.c` 加入编译。

### 第三步：编译宏

CMake 最后会给组件注入：

- `BOARD_TYPE`
- `BOARD_NAME`

板级代码和 `Board::GetSystemInfoJson()` 里都会用到这两个宏。

## `config.json` 和变体构建

`config.json` 不是给运行时读的，而是给 `scripts/release.py` 用的。

一个典型文件包含：

- `target`
- `builds[]`
  - `name`
  - `sdkconfig_append`

这意味着一个板目录可以对应多个固件变体。

### `release.py` 做了什么

`scripts/release.py` 会：

1. 遍历 `main/boards/**/config.json`
2. 收集所有变体
3. 解析 `target`
4. 根据目录名和 `main/CMakeLists.txt` 反推合适的 `CONFIG_BOARD_TYPE_*`
5. 把 `sdkconfig_append` 写入临时 sdkconfig
6. 执行：
   - `idf.py set-target <target>`
   - `idf.py -DBOARD_NAME=<name> -DBOARD_TYPE=<board_type> build`
7. 产出 `merged-binary.bin` 并打包

这也是为什么 `config.json`、`Kconfig`、`CMake` 三者必须对得上。

## `BOARD_TYPE` 与 OTA / 发布标识

这个仓库非常强调一件事：不要直接复用别人的板标识去做不同硬件。

原因很实际：

- `BOARD_TYPE` 和 `BOARD_NAME` 会进入固件元信息
- 发布脚本会以这些名字生成产物
- OTA 升级通道和板标识相关

如果你把“电路不同的自定义板”伪装成已有板型，将来很可能被官方同名固件覆盖。

这不是文档层面的建议，而是工程上必须遵守的约束。

## 板级代码里最常见的上层交互点

板级代码和业务层的交点通常有三类：

### 1. `Application`

最常见，比如：

- `ToggleChatState()`
- `StartListening()`
- `StopListening()`
- `SetAecMode()`
- `Reboot()`

按钮、中断、配网切换通常都从这里进入主业务流。

### 2. `McpServer`

很多板子会在构造时注册板级 MCP 工具，例如：

- 切 AEC
- 切显示模式
- 重新配网
- 控制特定外设

### 3. 省电 / 电源管理器

板子常常会把：

- 背光休眠
- 自动息屏
- 充电状态联动
- 长按关机

这些逻辑直接封在板级层，而不是放进 `Application`。

这说明“板级层”不只是硬件初始化，还承载了一部分很贴近设备形态的本地交互。

## 自定义板到底要改哪些文件

最小可运行路径通常是：

1. 新建 `main/boards/<your-board>/`
2. 写 `config.h`
3. 写 `config.json`
4. 写 `<your_board>.cc`
5. 在 `main/Kconfig.projbuild` 增加 `BOARD_TYPE_*`
6. 在 `main/CMakeLists.txt` 增加映射分支

如果你的板只是已有目录下的一个轻微变体，也可以在一个目录下通过多 `builds` 和 `sdkconfig_append` 区分多个变体。

## 什么时候该继承哪个基类

可以简单按网络接入方式选：

| 场景 | 建议基类 |
| --- | --- |
| 纯 Wi-Fi | `WifiBoard` |
| ML307 4G | `Ml307Board` |
| NT26 | `Nt26Board` |
| USB RNDIS | `RndisBoard` |
| Wi-Fi / 4G 可切换 | `DualNetworkBoard` |

但注意：这些基类只解决网络共性，不会替你初始化显示、音频或按键。

## 风险点与待确认

- `DualNetworkBoard` 内部是 `std::make_unique<WifiBoard>()` / `std::make_unique<Ml307Board>()`，这是一种“直接实例化公共基类”的设计。它能工作，是因为这里只需要网络能力；但后续若有人误以为它代表完整子板，会很容易读偏。
- `Board::GetInstance()` 通过 `create_board()` 构造单例，因此板级构造函数里做的事情都属于全局初始化路径的一部分，过重的阻塞逻辑应谨慎放入。
- `main/CMakeLists.txt` 的板型映射链很长，新增板子时最容易漏掉这里。
- `release.py` 会尝试根据目录名反推 `CONFIG_BOARD_TYPE_*`；如果目录、Kconfig、CMake 命名不一致，构建链路会变脆。

## 一句话总结

这个项目的板级框架本质上是在回答一个问题：如何把“几十种硬件差异很大的设备”收敛成 `Application` 能统一驱动的一套能力接口。
