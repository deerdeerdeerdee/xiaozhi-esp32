---
title: 自定义板目录结构草图
status: active
summary: 为后续二次开发整理一份自定义板目录结构草案，说明最小骨架、推荐拆分方式、各文件职责边界，以及何时需要拆出辅助模块或私有驱动文件。
keywords: [custom-board, layout, board-directory, config.h, config.json, board.cc, mcp, power, display]
source_files: [develop-docs/05-customization/custom-board-workflow.md, develop-docs/04-modules/board-framework.md, docs/custom-board.md, main/CMakeLists.txt, main/boards/yunliao-s3/yunliao_s3.cc, main/boards/yunliao-s3/power_manager.cc, main/boards/zhengchen-cam/mcp_controller.cc, main/boards/lilygo-t-circle-s3/pin_config.h, main/boards/lilygo-t-circle-s3/esp_lcd_gc9d01n.c, main/boards/lilygo-t-circle-s3/tcircles3_audio_codec.cc]
updated: 2026-04-18
---

# 自定义板目录结构草图

## 如果你是软件开发者，先这样理解

- 这篇文档讲的其实是“基础设施模块目录怎么设计才可维护”，和后端项目里拆 adapter/module 的思路很接近。
- 这里强调扁平目录，不是为了风格统一，而是因为当前构建系统只会自动编译板目录根层源码。
- 阅读时先把它看成一个模块边界和装配职责设计问题，而不是纯文件摆放问题。

## 核心结论

- 后面我们真正开始二开时，不应该直接“复制一块板然后边改边补”，而应该先有一份稳定的板目录结构草图。
- 这个项目里，一块板的最小落地单元确实是 `config.h + config.json + board.cc`，但只要进入真实产品化阶段，通常很快就会长出 `power_manager.cc`、`mcp_controller.cc`、`custom_lcd_display.cc`、`pin_config.h`、私有驱动 `.c/.h` 这类辅助文件。
- 一个很关键的构建事实是：`main/CMakeLists.txt` 目前只会把板目录根层的 `*.cc` 和 `*.c` 自动编进来，不做递归扫描。
- 所以我们后面自定义板目录的设计原则应该是：
  - 第一阶段先用扁平结构
  - 同目录按职责拆小文件
  - 不要一开始就在板目录里再造多级子目录

## 为什么现在就要先画目录草图

这是为了避免后面一拿到硬件就进入“边试边堆代码”的状态。

目录草图的价值在于：

- 提前明确每类职责该放哪里
- 避免把板级逻辑全塞进一个超长 `.cc`
- 避免把业务逻辑反向污染到板级层
- 让后续文档、实现和验证任务都能按同一套结构推进

也就是说，这份文档不是为了“好看”，而是为了降低后面动手时的混乱度。

## 先记住一个构建边界

从 `main/CMakeLists.txt` 可以确认，板目录源码是这样收集的：

```cmake
file(GLOB BOARD_SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/boards/${BOARD_TYPE}/*.cc
    ${CMAKE_CURRENT_SOURCE_DIR}/boards/${BOARD_TYPE}/*.c
)
```

这意味着：

- 板目录根层的 `*.cc` / `*.c` 会自动被编译
- 子目录里的源码不会自动参与编译

这条约束非常重要，直接决定了我们后面目录怎么设计：

- 私有 helper 最好也放在板目录根层
- 如果真的想做更深层目录，就必须同步改 `main/CMakeLists.txt`

当前阶段不建议一上来改 CMake 扩大扫描范围，因为这会把“目录组织问题”升级成“构建系统变更问题”。

## 我们推荐的最小骨架

这是后面新增自定义板时最推荐的第一版骨架：

```text
main/boards/my-custom-board/
├─ config.h
├─ config.json
├─ my_custom_board.cc
└─ README.md
```

### 1. `config.h`

放硬件事实：

- I2C / SPI / I2S 引脚
- codec 地址
- 按键 GPIO
- 屏幕尺寸、旋转、偏移
- 背光、电池、电源相关常量

不要放：

- 复杂流程
- 初始化顺序
- 运行时状态机

### 2. `config.json`

放构建变体：

- `target`
- `builds[].name`
- `builds[].sdkconfig_append`
- 可选 `manufacturer`

这是给 `scripts/release.py` 用的，不是给运行时代码读取的。

### 3. `my_custom_board.cc`

这是板级主入口文件，负责：

- 选择并继承合适的基类
- 初始化板级硬件
- 组装 Display / AudioCodec / Backlight / Battery / Camera
- 注册板级按键行为
- 接板级 MCP 能力
- `DECLARE_BOARD(...)`

### 4. `README.md`

推荐保留，哪怕先只写很短也值得：

- 板子是什么
- 当前完成到哪一步
- 关键差异是什么
- 构建命令是什么
- 哪些能力还未验证

## 从“最小骨架”到“可维护骨架”的演进方式

后面一旦板子复杂起来，建议演进为下面这种扁平但分责清楚的结构：

```text
main/boards/my-custom-board/
├─ config.h
├─ config.json
├─ my_custom_board.cc
├─ power_manager.h
├─ power_manager.cc
├─ mcp_controller.cc
├─ custom_lcd_display.h
├─ custom_lcd_display.cc
├─ custom_audio_codec.h
├─ custom_audio_codec.cc
├─ pin_config.h
├─ vendor_panel_driver.h
├─ vendor_panel_driver.c
└─ README.md
```

注意这里依然是“同目录扁平展开”，不是再继续分层。

## 每类辅助文件什么时候该拆

### `power_manager.h/.cc`

适合在这些情况下拆出来：

- 电池、电源键、休眠、唤醒逻辑已经明显成块
- 主板 `.cc` 里出现大量电源状态切换逻辑
- 需要复用或单独阅读电源策略

真实例子：

- `main/boards/yunliao-s3/power_manager.cc`

这说明当电源管理已经不只是“读个 ADC 电量”，就值得拆成独立模块。

### `mcp_controller.cc`

适合在这些情况下拆出来：

- 板级 MCP 工具较多
- 工具说明文字很长
- 工具实现和硬件行为强绑定

真实例子：

- `main/boards/zhengchen-cam/mcp_controller.cc`

这类文件特别适合独立出来，因为 MCP 工具很容易让主板 `.cc` 变得冗长。

### `custom_lcd_display.h/.cc`

适合在这些情况下拆出来：

- 需要自定义 `SetupUI()`
- 屏幕驱动和标准 `SpiLcdDisplay` 行为不完全一致
- 需要单独处理大屏、触摸屏、特殊刷屏逻辑

真实例子：

- `main/boards/waveshare/esp32-s3-touch-lcd-3.49/custom_lcd_display.cc`
- `main/boards/waveshare/esp32-s3-rlcd-4.2/custom_lcd_display.cc`

### `custom_audio_codec.h/.cc`

适合在这些情况下拆出来：

- 板上音频链路不是直接复用现有 codec 类
- 板级音频需要自定义读写、增益、时钟或引用信号路径

真实例子：

- `main/boards/lilygo-t-circle-s3/tcircles3_audio_codec.cc`

### `pin_config.h`

适合在这些情况下拆出来：

- 引脚非常多
- 板子已经有一套 BSP 风格 pin 宏
- `config.h` 快变成“全是引脚定义的大表”

真实例子：

- `main/boards/lilygo-t-circle-s3/pin_config.h`
- `main/boards/esp-s3-lcd-ev-board/pin_config.h`

### 私有驱动 `.c/.h`

适合在这些情况下拆出来：

- 用到了仓库里没有的屏驱、触摸驱、键盘驱、外设驱动
- 这部分代码有明显的“驱动边界”，不适合塞进板类

真实例子：

- `main/boards/lilygo-t-circle-s3/esp_lcd_gc9d01n.c`
- `main/boards/m5stack-cardputer-adv/tca8418_keyboard.cc`

## 推荐的职责分层

后面我们自己做板目录时，建议按下面这套职责分层。

### `config.h`

只回答：

- 这块板的硬件事实是什么

### `config.json`

只回答：

- 这块板默认怎么构建

### `my_custom_board.cc`

只回答：

- 这块板怎样把硬件能力接到 `Board` 抽象上

### `power_manager.*`

只回答：

- 这块板的供电、睡眠、关机、充电策略怎么做

### `mcp_controller.cc`

只回答：

- 这块板额外暴露哪些 MCP 工具

### `custom_lcd_display.*`

只回答：

- 这块板的显示对象和默认 UI 是否需要特殊化

### `custom_audio_codec.*`

只回答：

- 这块板的音频 codec 封装是否需要板级私有实现

### 私有驱动文件

只回答：

- 某个硬件器件本身如何驱动

这样做的好处是：

- 板类不至于变成一切逻辑的垃圾桶
- 私有驱动不会反向污染业务层
- 后面排查问题时能更快定位到责任文件

## 我们不建议的几种目录组织方式

### 1. 所有东西都塞进一个 `board.cc`

短期快，长期最痛苦。

问题会很明显：

- 主文件过长
- 电源、MCP、显示、音频互相缠绕
- 任何改动都容易引发连锁回归

### 2. 一开始就在板目录里再建很多子目录

当前不建议这样做，原因很实际：

- 现有 `CMake` 不递归扫源码
- 会把简单问题变成构建系统问题
- 与仓库现有板型风格不一致

### 3. 直接改现有板目录而不是新建自己的板目录

官方文档已经明确警告过，这样会带来 OTA 通道和板型标识混淆问题。

所以无论多像，也应该：

- 新建自己的板目录
- 新建自己的 `config.json` 变体名
- 保持 `BOARD_NAME` 唯一

## 给我们当前目标最合适的目录草案

结合前面已经确定的目标 SKU，我建议我们后面的自定义板目录先按这个版本规划：

```text
main/boards/my-s3-voice-screen/
├─ config.h
├─ config.json
├─ my_s3_voice_screen.cc
├─ README.md
```

这是第一阶段。

如果后面硬件到手后，确认要继续扩展，再演进到：

```text
main/boards/my-s3-voice-screen/
├─ config.h
├─ config.json
├─ my_s3_voice_screen.cc
├─ power_manager.h
├─ power_manager.cc
├─ mcp_controller.cc
├─ custom_lcd_display.h
├─ custom_lcd_display.cc
├─ custom_audio_codec.h
├─ custom_audio_codec.cc
├─ pin_config.h
└─ README.md
```

再往上，如果未来遇到私有屏驱或私有键盘驱动，再加：

- `vendor_xxx.c`
- `vendor_xxx.h`

但仍然保持在同一目录根层。

## 第一阶段和第二阶段的拆分标准

### 第一阶段：先别过度拆

只要满足下面条件，就先不要拆太多文件：

- 没有硬件
- 只是准备骨架
- 主板文件还不长
- 只是普通显示和普通音频

这时候保留：

- `config.h`
- `config.json`
- `board.cc`
- `README.md`

就够了。

### 第二阶段：出现下面信号就该拆

当出现下面任一信号时，就值得按职责拆文件：

- 主板 `.cc` 超过几百行并开始难读
- 电源逻辑明显独立
- MCP 工具开始变多
- 显示对象需要特殊子类
- 音频 codec 不能直接复用现成实现
- 引脚定义已经大到影响阅读
- 板上外设需要私有驱动

## 这份草图如何指导后续动作

它的作用不是替代 `custom-board-workflow.md`，而是把那篇工作流进一步变成“真正要建哪些文件”的工程草图。

接下来如果继续往前推进，最自然的动作就是：

1. 基于这份结构草图，给我们的目标板先起一个稳定目录名。
2. 写一版“板级任务分解清单”，逐项对应到这些文件。
3. 再决定第一阶段究竟只保留最小骨架，还是预留 `power_manager` / `mcp_controller` 这类扩展位。

## 当前推荐结论

如果要把这一步压缩成一句最有执行价值的话，那就是：

- 现在先按“扁平、最小、可扩展”的板目录组织去设计；
- 后面硬件到手后，再从 `board.cc` 里按职责拆出 `power`、`mcp`、`display`、`audio` 和私有驱动模块。
