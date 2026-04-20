---
title: 板级框架深度拆解
status: active
summary: 解释 Board 抽象、公共网络基类、板型选择链路、config.json 构建变体以及新增板子的实际接入路径。
keywords: [board, board-framework, wifi-board, ml307-board, dual-network-board, cmake, kconfig, release.py, custom-board]
source_files: [main/boards/common/board.h, main/boards/common/board.cc, main/boards/common/wifi_board.h, main/boards/common/wifi_board.cc, main/boards/common/ml307_board.h, main/boards/common/ml307_board.cc, main/boards/common/nt26_board.h, main/boards/common/nt26_board.cc, main/boards/common/rndis_board.h, main/boards/common/rndis_board.cc, main/boards/common/dual_network_board.h, main/boards/common/dual_network_board.cc, main/CMakeLists.txt, main/Kconfig.projbuild, scripts/release.py, docs/custom-board.md, main/boards/xmini-c3-v3/xmini_c3_board.cc, main/boards/yunliao-s3/yunliao_s3.cc]
updated: 2026-04-18
---

# 板级框架深度拆解

## 如果你是软件开发者，先这样理解

- `Board` 可以先类比成“设备侧基础设施适配层总入口”，类似后端项目里把数据库、消息队列、对象存储、配置中心统一封到一组接口后，对上只暴露能力，不暴露底层差异。
- 具体板目录更像“某个部署环境的装配模块”或“某个 profile 下的 infrastructure assembly”，负责把引脚、屏幕、音频芯片、按钮、电源管理这些差异装成统一接口。
- 新增板型，本质上不是重写聊天业务，而是给系统接入一个新的 hardware adapter；上层 `Application` 仍然走同一套运行流程。
- 如果你熟悉接口、多实现、环境装配、编译产物变体，这篇文档讲的就是项目怎样用 `Board`、`Kconfig`、`CMake` 和 `config.json` 把一块具体硬件纳入统一运行时。

## 核心结论

- 这个项目的“板级适配”不是简单改几个引脚，而是一套完整的硬件抽象框架。
- `Board` 是硬件能力总入口，向上屏蔽显示、音频、网络、LED、电池、相机和功耗策略的差异。
- `main/boards/common/` 放的是“能力基类”和通用外设支持，不是某块具体开发板。
- 具体板目录里的 `.cc + config.h + config.json` 才是真正把某块板子实例化的地方。
- 选板链路是 `Kconfig -> CMake -> BOARD_TYPE/BOARD_NAME 宏 -> DECLARE_BOARD(create_board) -> Board::GetInstance()`。
- `WifiBoard`、`Ml307Board`、`DualNetworkBoard` 这些名字很容易让人误以为它们就是“完整板型”；实际上它们更多是在复用网络接入策略，真正的整板能力仍然要落到具体板目录里去装配。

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

## 用 Java Web 背景做一层角色映射

如果你来自 `Java Web` 或常规后端开发背景，第一次读 `boards/` 很容易被“引脚、I2C、SPI、GPIO”这些词劝退。先不要直接把它当硬件手册，可以先映射成熟悉的软件角色：

| 你熟悉的软件概念 | 在这个项目里的近似对应 | 先怎么理解 |
| --- | --- | --- |
| `interface + 多实现` | `Board` / `WifiBoard` / `Ml307Board` / 具体板类 | 对上暴露统一能力，对下适配不同硬件 |
| 基础设施适配层 | `main/boards/common/` | 收敛共性，不放业务主流程 |
| 不同部署环境的装配模块 | `main/boards/<board-name>/` | 把某一块板子的真实硬件拼起来 |
| `Spring Profile` / build flavor | `Kconfig + CMake + config.json` | 决定本次构建到底编哪块板、编哪个变体 |
| 应用启动时的装配入口 | `DECLARE_BOARD(...)` + `Board::GetInstance()` | 让全局运行时拿到唯一的当前板实例 |
| 基础设施能力调用 | `GetDisplay()` / `GetAudioCodec()` / `GetNetwork()` | 上层通过这些接口拿屏幕、音频、网络等能力 |

最值得先记住的一句是：

- `Board` 不是业务层。
- 它更像“设备运行时的基础设施门面”。
- 具体板目录则是“把一套真实硬件接到这层门面后的装配结果”。

## 第一次读源码时的最小抓手

第一次打开 `main/boards/`，不要试图从某块板的构造函数开始逐行啃完。最推荐先盯下面 6 个入口：

1. `main/boards/common/board.h`
2. `main/boards/common/board.cc`
3. `main/boards/common/wifi_board.cc`
4. `main/boards/common/dual_network_board.cc`
5. `main/boards/xmini-c3-v3/xmini_c3_board.cc`
6. `main/boards/yunliao-s3/yunliao_s3.cc`

这样读的原因很简单：

- `board.h` 回答“上层到底向板级层要什么能力”
- `board.cc` 回答“这个板对象除了接口，还额外承担什么公共职责”
- `wifi_board.cc` 回答“公共网络基类到底帮你做了多少事”
- `dual_network_board.cc` 回答“网络策略复用是怎么做的”
- `xmini_c3_board.cc` 回答“一个典型 Wi-Fi 板怎么落地”
- `yunliao_s3.cc` 回答“一个更复杂的双网络板怎么在公共基类之上加本地逻辑”

如果你只把这 6 个入口先看顺，整个板级框架的骨架就已经抓住了。

## 第一次阅读时不要卡住的点

下面这些内容第一次看时，知道“它们属于哪一层问题”就够，不要一开始就深挖：

- `GPIO_NUM_*`、I2C/SPI 引脚号
  - 先把它们当“环境配置”看，不要一开始死盯每根线
- `esp_timer`、`xTaskCreate`
  - 先把它们当设备侧定时任务/线程工具
- `cJSON` 拼装细节
  - 先关注为什么要暴露这些状态，不必先关注 JSON 每一行怎么拼
- 某块屏幕、音频 codec、电源芯片的寄存器或驱动初始化
  - 先知道“是谁初始化了它”，后面有需要再下钻
- 图标、字体、提示音这些 UI 细节
  - 第一次看先只把它们当本地反馈能力

第一次读 `Board`，最应该抓的不是硬件细节，而是：

- 哪些能力由 `Board` 对上提供
- 哪些共性由公共基类复用
- 哪些逻辑必须在具体板类里自己实现
- 编译期怎样选中当前板

## 用一条“板级能力如何到达 Application”链路串着读

如果你更习惯像排查后端请求链路那样读代码，最适合先顺下面这条：

```text
Kconfig / release.py / CMake
  -> 选中某个 board 目录参与编译
  -> 该目录里的 .cc 通过 DECLARE_BOARD(MyBoard)
  -> 生成 create_board()
  -> Board::GetInstance() 构造全局唯一板对象
  -> Application::Initialize()
     -> board.GetDisplay()
     -> board.GetAudioCodec()
     -> board.SetNetworkEventCallback(...)
     -> board.StartNetwork()
  -> 具体板上的按钮/本地逻辑
     -> Application::GetInstance().ToggleChatState() / StartListening() / SetAecMode()
```

这条链路特别值得先吃透，因为它同时回答了四个关键问题：

1. 当前板子是怎么被“选出来”的
2. 运行时怎么拿到当前板实例
3. 上层 `Application` 到底从板级层取哪些能力
4. 为什么具体板代码里又会反过来调用 `Application`

这其实就是一个双向边界：

- `Application -> Board`
  - 向下拿基础设施能力
- `Board -> Application`
  - 把按钮、网络模式切换、本地控制这些设备事件回调给总控层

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
- 这更像“构建时就把某个环境实现链接进来”，不是运行时 `if/else` 选 profile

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

如果用软件系统类比，这里可以先理解成：

- `Board` 像一个“设备基础设施聚合接口”
- `GetSystemInfoJson()` 像一个“设备运行时自描述接口”
- `uuid_` 则像第一次启动时生成并持久化的设备实例标识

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
- 如果你来自后端，可以把它当成“Wi-Fi 网络接入公共适配器”，而不是“完整设备模板”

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

如果用熟悉的软件术语表达：

- `WifiBoard` / `Ml307Board` 更像单一基础设施适配器
- `DualNetworkBoard` 更像一个“网络策略路由层”或“组合式 facade”
- 它没有把整块设备完整外包给子对象，只是把网络能力部分委托出去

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

这里很容易建立一个正确的心智模型：

- `main/boards/common/`
  - 解决“这类网络怎么接入”
- `main/boards/<board-name>/`
  - 解决“这块具体硬件怎么装起来”

也就是说，公共基类解决的是局部共性；真正的整板装配依然发生在具体板目录。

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

如果你刚开始跟源码，建议先从 `xmini-c3-v3` 入手，再去看 `yunliao-s3`。前者更像“最小可理解样本”，后者更像“在真实产品板上叠了更多策略和本地交互”。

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

如果你熟悉 Java 多环境构建，可以先把这段理解成：

- `Kconfig`
  - 负责“你到底选了哪个变体开关”
- `CMake`
  - 负责“把哪个目录和哪些宏真正编进产物”
- `DECLARE_BOARD`
  - 负责“把当前板实现绑定为全局运行时入口”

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

这部分对软件开发者特别重要，因为它解释了一个常见疑问：

- 为什么具体板代码里会直接调用 `Application`？

答案是：

- 板级层不只是“被动提供驱动”
- 它还是“设备本地事件的上报码头”
- 按键、切网、息屏、配网等动作，天然就应该从板侧反推到应用总控层

## 自定义板到底要改哪些文件

最小可运行路径通常是：

1. 新建 `main/boards/<your-board>/`
2. 写 `config.h`
3. 写 `config.json`
4. 写 `<your_board>.cc`
5. 在 `main/Kconfig.projbuild` 增加 `BOARD_TYPE_*`
6. 在 `main/CMakeLists.txt` 增加映射分支

如果你的板只是已有目录下的一个轻微变体，也可以在一个目录下通过多 `builds` 和 `sdkconfig_append` 区分多个变体。

如果你后面准备做二次开发，这里可以先把任务拆成两个阶段：

1. 先“借壳”
   - 选一个最接近的现有板目录读透并编译跑通
2. 再“独立建板”
   - 新建目录、独立 `BOARD_TYPE`、独立 `config.json`

这样能最大限度降低第一次动手的认知负担。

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

更准确地说，继承基类时你其实是在回答：

- “我的网络接入共性是哪一种？”

而不是回答：

- “我的整块板已经实现完了没有？”

这两个问题不要混在一起。

## 风险点与待确认

- `DualNetworkBoard` 内部是 `std::make_unique<WifiBoard>()` / `std::make_unique<Ml307Board>()`，这是一种“直接实例化公共基类”的设计。它能工作，是因为这里只需要网络能力；但后续若有人误以为它代表完整子板，会很容易读偏。
- `Board::GetInstance()` 通过 `create_board()` 构造单例，因此板级构造函数里做的事情都属于全局初始化路径的一部分，过重的阻塞逻辑应谨慎放入。
- `main/CMakeLists.txt` 的板型映射链很长，新增板子时最容易漏掉这里。
- `release.py` 会尝试根据目录名反推 `CONFIG_BOARD_TYPE_*`；如果目录、Kconfig、CMake 命名不一致，构建链路会变脆。

再补一条对后续二开很关键的提醒：

- 不要因为“能复用现有板目录”就直接复用别人的 `BOARD_TYPE`
- 对硬件形态不同、OTA 目标不同、资源布局不同的板子，宁可多建一个独立板型，也不要偷懒混用标识

## 一句话总结

这个项目的板级框架，本质上是在回答一个问题：如何把“几十种硬件差异很大的设备”装配成 `Application` 能统一驱动的一套基础设施接口，同时又允许每块板保留自己的本地交互和硬件特性。
