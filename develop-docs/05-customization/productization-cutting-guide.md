---
title: 产品化裁剪指南
status: active
summary: 从芯片与板型、分区表、功能开关、显示风格、唤醒词、配网方式、协议选择与资源包多个维度，说明如何把 xiaozhi-esp32 裁成适合二次开发和产品化的 SKU。
keywords: [productization, cutting, sku, sdkconfig, partition, assets, wake-word, aec, protocol]
source_files: [main/Kconfig.projbuild, main/CMakeLists.txt, main/application.cc, main/ota.cc, main/boards/common/wifi_board.cc, main/display/display.h, partitions/v2/4m.csv, partitions/v2/8m.csv, partitions/v2/16m.csv, partitions/v2/16m_c3.csv, partitions/v2/32m.csv, scripts/release.py, main/boards/esp-hi/config.json, main/boards/lichuang-c3-dev/config.json, main/boards/esp-box-3/config.json, main/boards/esp-vocat/config.json, main/boards/sensecap-watcher/config.json]
updated: 2026-04-18
---

# 产品化裁剪指南

## 如果你是软件开发者，先这样理解

- 产品化裁剪可以先类比成“build flavor + feature flag + deployment tier”的组合，只不过这里还叠加了真实硬件约束。
- 这篇文档最重要的不是记住所有开关，而是分清：哪些是编译期、哪些是运行时、哪些必须等真机。
- 只要这层决策分层清楚，后面的芯片、分区、协议、资源包选择就会比纯嵌入式视角更容易吸收。

## 核心结论

- 这个项目的大部分“产品化裁剪”已经有现成入口，不需要一上来就改核心源码。主入口就是四个地方：`boards/*/config.json`、`main/Kconfig.projbuild`、`partitions/v2/*.csv`、`main/CMakeLists.txt`。
- 真正要先分清的不是“删哪些功能”，而是“哪些是编译期决定、哪些是运行时决定、哪些必须等硬件到手后才能验证”。
- 对我们当前这种“先吃透项目、后面再接硬件”的阶段来说，至少 80% 的产品方案现在就能先定下来，包括：芯片档位、Flash 容量、分区策略、显示风格、唤醒词路线、资源包策略、默认语言、配网方式。
- 目前仓库里“最容易被误判”的一项是协议选择。`MQTT` 和 `WebSocket` 两套实现默认都会进编译，真正使用哪套是在运行时由 `OTA` 下发配置决定，而不是某个简单的 Kconfig 开关。
- 4MB 方案是能做的，但它应该被视为“极限 SKU”，因为 `partitions/v2/4m.csv` 采用的是单 `factory` 应用分区，没有双 OTA 槽位，资源分区也只有 1MB。

## 先建立正确的裁剪心智模型

可以把裁剪入口分成下面五层：

| 层级 | 主要入口 | 典型例子 | 现在能不能先定 |
| --- | --- | --- | --- |
| SKU/板型层 | `main/boards/*/config.json` | `target`、`sdkconfig_append`、变体名 | 可以 |
| 编译期开关层 | `main/Kconfig.projbuild` | 唤醒词、AEC、显示风格、配网方式、相机调试 | 大部分可以 |
| 资源与分区层 | `partitions/v2/*.csv`、`main/CMakeLists.txt`、`scripts/build_default_assets.py` | `assets` 容量、默认语言、字体、表情、资源包来源 | 可以 |
| 运行时策略层 | `main/ota.cc`、`main/application.cc` | MQTT/WebSocket、服务端地址、激活信息 | 可以先假设，但不是编译期硬裁剪 |
| 真机调优层 | 板级 `.cc/.h` 和外设联调 | GPIO、音频增益、回声、触摸、背光、相机朝向 | 不行，必须等硬件 |

这五层里，前四层就是无硬件阶段最值得先吃透并固化成方案的部分。

## 裁剪优先级应该怎么排

如果目标是做一个可落地的二开版本，建议按这个顺序裁剪：

1. 先定芯片和 Flash 档位。
2. 再定分区表，确认应用和 `assets` 的空间预算。
3. 再定显示风格、唤醒词路线、是否要相机。
4. 再定配网方式、默认语言、资源包策略。
5. 最后才考虑要不要进一步为了“更小固件”去改 CMake 或删运行时分支。

原因很简单：

- 芯片和 Flash 档位，决定你有没有资格用 `AFE`、`AEC`、自定义唤醒词、大字体、相机和大资源包。
- 分区表一旦选错，后面很多功能明明代码支持，也会因为空间不够而落不下去。
- 显示风格和相机路线会把板级实现复杂度直接拉开一个档位。

## 1. 先定芯片和板型档位

### ESP32-C3 / C5 / C6：轻量语音档

这类芯片更适合“极简语音终端”：

- 可以走 `CONFIG_USE_ESP_WAKE_WORD=y`
- 不能走 `CONFIG_USE_AFE_WAKE_WORD`
- 不能走 `CONFIG_USE_CUSTOM_WAKE_WORD`
- 不能走 `CONFIG_USE_AUDIO_PROCESSOR`

从 `main/Kconfig.projbuild` 可以看到：

- `USE_ESP_WAKE_WORD` 主要给 `ESP32C3 / C5 / C6`，以及带 `SPIRAM` 的 `ESP32`
- `USE_AFE_WAKE_WORD` 和 `USE_CUSTOM_WAKE_WORD` 依赖 `ESP32S3 / ESP32P4` 且需要 `SPIRAM`
- `USE_AUDIO_PROCESSOR` 也依赖 `ESP32S3 / ESP32P4` 且需要 `SPIRAM`

因此这类芯片适合：

- 低成本语音按钮
- 简单 OLED / 小屏交互
- 不追求设备端 AEC
- 不做复杂视觉能力

### ESP32-S3：主流二开档

如果目标是“真正熟悉并能动手改，后面接自己的板子”，当前最均衡的选择其实是 `ESP32-S3`：

- 支持 `AFE` 唤醒词
- 支持 `USE_AUDIO_PROCESSOR`
- 支持部分板型的 `USE_DEVICE_AEC`
- 常见屏幕、触摸、摄像头方案最多
- 仓库里板级样板最多

这也是后续二开最适合拿来当模板的档位。

### ESP32-P4：高配视觉档

如果目标是摄像头、复杂显示和更重的视觉链路，`ESP32-P4` 是更偏“高配产品”的路线：

- 相机相关的硬件 JPEG 编码/解码支持更完整
- 更适合大屏和复杂视觉交互
- 但产品复杂度、Bring-up 成本、后期联调成本也更高

### ESP32：兼容 / 极简保守档

`ESP32` 不是最推荐的二开主线：

- `main/CMakeLists.txt` 里会显式移除一批源码
- 整体能力边界更保守
- 更适合维持兼容或极简存量设备

如果没有明确硬件约束，不建议把后续二开的主目标压在 `ESP32` 上。

## 2. 分区表其实就是产品能力预算表

`partitions/v2/*.csv` 决定的不只是存储布局，而是产品能力边界。

### 各档位分区策略

| Flash 档位 | 分区表 | 应用分区 | assets 分区 | 适合场景 | 关键代价 |
| --- | --- | --- | --- | --- | --- |
| 4MB | `partitions/v2/4m.csv` | `factory` 约 2.94MB | 1MB | 极限低成本 SKU | 没有双 OTA，资源空间很紧 |
| 8MB | `partitions/v2/8m.csv` | `ota_0` 3MB + `ota_1` 3MB | 2MB | 主流入门量产 | 资源包不能太大 |
| 16MB | `partitions/v2/16m.csv` | `ota_0` 4MB + `ota_1` 4MB | 8MB | 主流屏幕产品 | 成本高于 8MB |
| 16MB C3 | `partitions/v2/16m_c3.csv` | `ota_0` 4MB + `ota_1` 4MB | 4000K | C3 平台高配版 | `assets` 容量仍受限 |
| 32MB | `partitions/v2/32m.csv` | `ota_0` 4MB + `ota_1` 4MB | 16MB | 大资源 / 视觉终端 | 成本最高 |

### 对产品定义最重要的几条结论

- 如果你要保留 OTA，同时还想有较完整的字体、表情、背景图和语音模型空间，8MB 是起步线。
- 如果你要做比较舒服的 UI 定制，16MB 会明显轻松很多，因为 `assets` 直接来到 8MB。
- 4MB 不是不能做，但只能做“非常克制”的产品定义，适合低成本语音终端，不适合走重资源定制路线。
- `main/CMakeLists.txt` 会检查是否存在 `assets` 分区；如果没有，会退回 v1 时代的处理方式。所以新产品尽量优先用 v2 分区体系。

## 3. 最值得先裁的功能项

### 3.1 显示风格

显示风格是一个很容易低估的开关，因为它不只是“换皮肤”。

当前主要有三条路线：

- `CONFIG_USE_DEFAULT_MESSAGE_STYLE`
- `CONFIG_USE_WECHAT_MESSAGE_STYLE`
- `CONFIG_USE_EMOTE_MESSAGE_STYLE`

这里有两个特别关键的实现事实：

1. `CONFIG_USE_EMOTE_MESSAGE_STYLE` 只能在少数板型上启用，`Kconfig` 已经写了依赖。
2. `main/display/display.h` 里可以看到，如果启用了 `CONFIG_USE_EMOTE_MESSAGE_STYLE`，就不会走默认的 `LVGL` 路线。

也就是说：

- `default` 和 `wechat` 更多是 LVGL UI 表现层差异。
- `emote` 则更像切换了一条显示栈。

所以产品化上建议这样选：

- 只要不是明确要做“表情动画设备”，优先不要把 `emote` 当第一版目标。
- 第一版二开建议优先选 `default` 或 `wechat`。
- `CONFIG_USE_MULTILINE_CHAT_MESSAGE` 只在 `default` 风格下有效，可以作为小屏阅读体验优化项。

### 3.2 唤醒词、音频处理和 AEC

这部分是裁剪收益最大、同时也是最容易踩硬件坑的地方。

当前主要开关：

- `CONFIG_WAKE_WORD_DISABLED`
- `CONFIG_USE_ESP_WAKE_WORD`
- `CONFIG_USE_AFE_WAKE_WORD`
- `CONFIG_USE_CUSTOM_WAKE_WORD`
- `CONFIG_USE_AUDIO_PROCESSOR`
- `CONFIG_USE_DEVICE_AEC`
- `CONFIG_USE_SERVER_AEC`
- `CONFIG_SEND_WAKE_WORD_DATA`
- `CONFIG_WAKE_WORD_DETECTION_IN_LISTENING`

建议按下面理解：

- `WAKE_WORD_DISABLED`: 最省资源，适合按键唤醒或服务端主导交互。
- `USE_ESP_WAKE_WORD`: 轻量路线，适合 C3/C5/C6。
- `USE_AFE_WAKE_WORD`: 主流路线，适合 S3/P4 + PSRAM。
- `USE_CUSTOM_WAKE_WORD`: 功能最灵活，但要额外准备 `multinet` 模型，构建和资源包管理更复杂。

另外两个非常关键的边界：

- `CONFIG_USE_DEVICE_AEC` 和 `CONFIG_USE_SERVER_AEC` 不能同时开，`main/application.cc` 里有编译期 `#error`。
- `CONFIG_USE_DEVICE_AEC` 不只是芯片支持问题，`Kconfig` 还对板型做了白名单限制，这说明它强依赖板级回采路径和声学结构。

因此产品化建议是：

- 无硬件阶段，可以先把“理论路线”定下来。
- 真机到手后，`AEC` 是否最终保留，一定要以声学联调结果为准，不要只看 Kconfig 能不能勾上。

### 3.3 配网方式

当前支持三类 Wi-Fi 配网方式：

- `CONFIG_USE_HOTSPOT_WIFI_PROVISIONING`
- `CONFIG_USE_ACOUSTIC_WIFI_PROVISIONING`
- `CONFIG_USE_ESP_BLUFI_WIFI_PROVISIONING`

从 `main/boards/common/wifi_board.cc` 可以看到：

- 热点配网是最直接的默认路线
- `BluFi` 需要蓝牙初始化
- 声学配网会真正拉起音频输入相关流程

这里的产品化建议非常明确：

- 第一版量产优先保留一种主配网方式，避免产品说明和故障排查复杂化。
- 如果用 `BluFi`，要注意 `scripts/release.py` 里专门补了 auto-select 规则，因为直接往 `sdkconfig_append` 里加 `CONFIG_USE_ESP_BLUFI_WIFI_PROVISIONING=y` 时，Kconfig 的 `select` 依赖不会自动生效。
- 声学配网可以做，但不建议在没有硬件验证之前把它当成唯一配网入口。

### 3.4 相机能力

相机是产品复杂度放大器。

从 `main/CMakeLists.txt` 和相机相关源码可以确认：

- `ESP32S3 / ESP32P4` 会编进 `boards/common/esp_video.cc`
- `ESP32S3` 还会编进 `boards/common/esp32_camera.cc`
- `main/Kconfig.projbuild` 里还有一整套相机调优项，例如：
  - `CONFIG_XIAOZHI_CAMERA_ALLOW_JPEG_INPUT`
  - `CONFIG_XIAOZHI_ENABLE_HARDWARE_JPEG_ENCODER`
  - `CONFIG_XIAOZHI_ENABLE_HARDWARE_JPEG_DECODER`
  - `CONFIG_XIAOZHI_ENABLE_CAMERA_DEBUG_MODE`
  - `CONFIG_XIAOZHI_ENABLE_CAMERA_ENDIANNESS_SWAP`
  - `CONFIG_XIAOZHI_ENABLE_ROTATE_CAMERA_IMAGE`

如果产品第一阶段不需要视觉能力，最好的裁剪方式不是关掉几个调试宏，而是直接选一个“不带相机职责”的参考板型。

如果后面确实要做相机产品，那无硬件阶段最多只能先定：

- 要不要相机
- 是走 S3 还是 P4
- 资源和分区预算是否足够

真正必须等真机的包括：

- 画面方向
- 颜色字节序
- JPEG 输入/输出链路
- 帧率和稳定性

### 3.5 开发期开关

下面这些建议默认只放开发构建，不放产品构建：

- `CONFIG_USE_AUDIO_DEBUGGER`
- `CONFIG_XIAOZHI_ENABLE_CAMERA_DEBUG_MODE`

其中 `CONFIG_USE_AUDIO_DEBUGGER` 会把音频数据通过 UDP 发给主机，适合调试，不适合量产默认开启。

### 3.6 自定义消息和设备控制

`CONFIG_RECEIVE_CUSTOM_MESSAGE` 用于允许设备接收服务器自定义消息。

这类能力更偏“产品集成策略”：

- 如果你只是沿用项目默认对话链路，可以先不开。
- 如果你准备做强绑定的私有业务消息、私有设备联动或者自定义下行控制，可以再打开。

它更像业务裁剪，而不是底层能力裁剪。

## 4. 协议选择是运行时策略，不是现成的编译期裁剪项

这是产品化方案里必须明确写出来的一点。

从 `main/application.cc` 可以看到：

- 如果 `ota` 里有 MQTT 配置，就创建 `MqttProtocol`
- 否则如果有 WebSocket 配置，就创建 `WebsocketProtocol`
- 都没有时默认回退到 MQTT

而从 `main/CMakeLists.txt` 又可以看到：

- `protocols/mqtt_protocol.cc`
- `protocols/websocket_protocol.cc`

默认都会参与编译。

这意味着：

- “用哪种协议接服务端”这件事，当前仓库默认是运行时策略。
- 如果只是做产品选型，现在完全可以先假定只接某一种后端，不需要先改源码。
- 但如果目标是“固件里彻底裁掉另一套协议实现”，那就不是单纯改 `config.json` 能完成的，需要额外改：
  - `main/CMakeLists.txt`
  - `Application::InitializeProtocol()`
  - 可能还包括文档和测试策略

换句话说，协议这块要区分两种目标：

- 产品接入目标：现在就能定
- 固件瘦身目标：后面需要单独做代码改造

## 5. 资源包和默认语言也是产品定义的一部分

资源裁剪主要看这些开关和文件：

- `CONFIG_FLASH_DEFAULT_ASSETS`
- `CONFIG_FLASH_CUSTOM_ASSETS`
- `CONFIG_FLASH_EXPRESSION_ASSETS`
- `CONFIG_FLASH_NONE_ASSETS`
- `CONFIG_CUSTOM_ASSETS_FILE`
- `CONFIG_LANGUAGE_*`

结合 `main/CMakeLists.txt` 可以得到几个很重要的事实：

- 默认语言是单选的，只会选中一个 `LANG_DIR`
- 当前语言缺失的音频，会从 `en-US` 里做回退补齐
- 默认资源包由 `scripts/build_default_assets.py` 根据 `sdkconfig`、字体、表情集合等参数构建
- `custom assets` 既可以是本地文件，也可以是远程 URL
- 如果启用 `emote` 风格，Kconfig 默认就会倾向 `FLASH_EXPRESSION_ASSETS`

产品化建议：

- 第一版 SKU 先只保留一种默认语言，等产品路径稳定后再扩多语言。
- 4MB / 8MB 档位尤其要克制字体、表情和背景资源的体积。
- 如果要做品牌化主题，优先走 v2 `assets` 分区，不要把主题逻辑塞回固件本体。

## 6. 仓库里已经有的“裁剪样板”

如果后面要开始真正改自己的 SKU，下面几个现成板型最值得抄：

| 参考板 | 代表路线 | 借鉴点 |
| --- | --- | --- |
| `main/boards/esp-hi/config.json` | 4MB 极限语音档 | 低资源优化、C3、极简路线 |
| `main/boards/lichuang-c3-dev/config.json` | 8MB C3 基线档 | 轻量语音终端的起步模板 |
| `main/boards/esp-box-3/config.json` | S3 主流交互档 | 设备侧 AEC 的主流参考 |
| `main/boards/esp-vocat/config.json` | Emote 动画路线 | 表情风格 + expression assets 的参考 |
| `main/boards/sensecap-watcher/config.json` | 32MB 高配视觉档 | 大资源、大分区、高配设备路线 |

如果我们后面要自己做二开模板，最建议优先抄的是：

1. `ESP32-S3` 的主流板型
2. 8MB 或 16MB 的 v2 分区
3. 非相机、非 emote 的第一阶段目标

这样最容易先跑通。

## 7. 无硬件阶段，哪些内容现在就该冻结

现在就可以先定下来的东西：

- 目标芯片档位：C3 / S3 / P4
- Flash 容量：4MB / 8MB / 16MB / 32MB
- 分区表：`v2/4m`、`8m`、`16m`、`16m_c3`、`32m`
- 产品类型：极简语音 / 屏幕语音 / 动画屏 / 视觉终端
- 显示风格：default / wechat / emote
- 唤醒词路线：disabled / esp-wake-word / afe / custom
- 是否预期启用 AEC
- 默认语言和资源包策略
- 主配网方式
- 参考板型和构建变体名

这些内容一旦先冻结，后面硬件到手时，工作就会从“重新想方案”变成“做验证和微调”。

## 8. 必须等硬件到手后再定的东西

下面这些不要在无硬件阶段拍死：

- GPIO 是否全部正确
- 麦克风和喇叭的真实增益
- `USE_DEVICE_AEC` 是否真的有效
- 触摸、背光、屏幕方向和刷屏性能
- 相机方向、色彩、帧率和稳定性
- 电池、电源、充电、休眠和功耗
- 长时间运行下的堆内存和温升

这些都属于“方案能写出来，但最终值必须真机收敛”的内容。

## 9. 对我们当前阶段最合适的建议

结合“先吃透项目、后面再接硬件”的目标，当前最合适的产品化推进路线是：

1. 先把目标锁在 `ESP32-S3 + 8MB/16MB + v2 分区`。
2. 第一阶段先不要碰相机路线，也不要把 `emote` 当主目标。
3. 优先用 `default` 或 `wechat` 风格吃透显示链路。
4. 唤醒词优先按 `AFE` 路线理解，但把 `AEC` 最终保留与否留到真机阶段。
5. 先把 `config.json + sdkconfig_append + 资源包策略` 定成一个“假想 SKU”。

这条路线最符合我们当前的真实目标：

- 学得透
- 后面容易改
- 不会过早被相机、动画屏、声学联调拖住

## 10. 推荐的下一步动作

如果下一步继续往前推进，最值得马上做的不是再泛泛分析，而是把这篇文档里的取舍真正收敛成一个“目标 SKU 草案”：

1. 选一个参考板型作为模板。
2. 选一个目标 Flash / 分区档位。
3. 列出该 SKU 计划保留和裁掉的功能开关。
4. 固化成一份 `config.json` 级别的设计稿。

这样等硬件到手时，我们就不是从零开始，而是直接进入实现和验证阶段。
