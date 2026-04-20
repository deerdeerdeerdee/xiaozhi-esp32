---
title: 板级任务拆解清单
status: active
summary: 面向目标自定义板，把二次开发任务拆成按文件、按阶段、按是否依赖硬件的执行清单，方便后续直接进入实现。
keywords: [board, tasks, breakdown, custom-board, esp32s3, checklist, implementation]
source_files: [develop-docs/05-customization/sku-config-draft.md, develop-docs/05-customization/custom-board-layout-draft.md, main/boards/common/board.h, main/boards/waveshare/esp32-s3-lcd-0.85/esp32-s3-lcd-0.85.cc, main/boards/aipi-lite/aipi-lite.cc, main/Kconfig.projbuild, main/CMakeLists.txt, scripts/release.py]
updated: 2026-04-18
---

# 板级任务拆解清单

## 如果你是软件开发者，先这样理解

- 这篇文档更像一个 board integration epic 的任务拆解，把事情按文件、阶段和硬件依赖拆成了可执行项。
- 你可以直接把它看成“哪些现在能做、哪些必须等外部依赖到位”的工程计划，而不是单纯的学习笔记。
- 如果你习惯按里程碑推进项目，这篇会比纯技术说明更适合作为执行参考。

## 核心结论

- 到这一步，我们已经不缺“方向性分析”了，下一步真正有价值的是把目标板落成一份可以执行的任务清单。
- 这份清单默认服务于我们当前已经收敛出来的目标：
  - 学习模板：`ESP32-S3 + 8MB + v2/8m.csv`
  - 主力目标：`ESP32-S3 + 16MB + v2/16m.csv + default style + no camera + no emote`
- 为了让后续真正能动手，这份清单按三条线来拆：
  - 按文件拆
  - 按阶段拆
  - 按是否需要硬件拆
- 如果只保留一句最重要的话，那就是：
  - 现在先把“目录、配置、骨架、构建链路”全部做完；
  - 真机到手后再做 GPIO、显示、音频、AEC、功耗这类收敛项。

## 当前默认假设

为了让任务清单可执行，这里先固定一个默认假设：

- 自定义板目录名：`main/boards/my-s3-voice-screen/`
- 第一阶段目标：先做最小可维护骨架
- 参考板：
  - `waveshare/esp32-s3-lcd-0.85`
  - `aipi-lite`
  - `esp-box-3`

如果后面目录名或目标板型改变，这份清单仍然基本成立，只需要把文件名替换掉。

## 总任务视图

| 阶段 | 目标 | 现在能不能做 | 主要产出 |
| --- | --- | --- | --- |
| Phase 0 | 冻结目标板方案 | 可以 | 目录名、芯片、分区、功能边界 |
| Phase 1 | 建立板目录骨架 | 可以 | `config.h`、`config.json`、`board.cc`、`README.md` |
| Phase 2 | 接入构建链路 | 可以 | `Kconfig`、`CMake`、`release.py` 验证 |
| Phase 3 | 写板级最小实现 | 可以先写骨架 | 基类、初始化函数、接口 override |
| Phase 4 | 拆辅助模块 | 可以先预留 | `power_manager`、`mcp_controller` 等 |
| Phase 5 | 真机 Bring-up | 不可以 | GPIO、显示、音频、按键、功耗联调 |
| Phase 6 | 真机增强与收敛 | 不可以 | AEC、资源主题、体验调优 |

## Phase 0：冻结方案

这一阶段的目标是减少后续反复摇摆。

### 任务 0.1：冻结目录名和构建名

建议值：

- 目录名：`my-s3-voice-screen`
- 第一阶段构建名：`my-s3-voice-screen-8m`
- 主力构建名：`my-s3-voice-screen-16m`

完成标准：

- 文档里不再反复改名
- `config.json` 能直接复用这组名字

### 任务 0.2：冻结第一阶段功能边界

建议冻结为：

- 芯片：`ESP32-S3`
- 显示风格：`default`
- 资源策略：`FLASH_DEFAULT_ASSETS`
- 默认语言：`zh-CN`
- 不做相机
- 不做 `emote`
- 不做 `custom wake word`
- 不做协议硬裁剪

完成标准：

- 后续任务默认都围绕这组边界展开

### 任务 0.3：冻结分区策略

建议同时保留两套：

- 过渡模板：`v2/8m.csv`
- 主力目标：`v2/16m.csv`

完成标准：

- `config.json` 的 `sdkconfig_append` 可以直接写出来

## Phase 1：建立板目录骨架

这一阶段是“先把壳搭起来”。

### 任务 1.1：新建板目录

目标路径：

- `main/boards/my-s3-voice-screen/`

完成标准：

- 目录存在
- 不复用别的板目录

### 任务 1.2：建立最小文件集合

必须先有：

- `config.h`
- `config.json`
- `my_s3_voice_screen.cc`
- `README.md`

完成标准：

- 这四个文件都存在
- 即使部分内容先是骨架，也要先占住位置

## Phase 2：接入构建链路

这一阶段的目标是让“新板子对构建系统可见”。

### 任务 2.1：写 `config.json`

建议先写两套构建变体中的一套，至少先把 8MB 版本写出来。

第一阶段最小草案：

```json
{
  "target": "esp32s3",
  "builds": [
    {
      "name": "my-s3-voice-screen-8m",
      "sdkconfig_append": [
        "CONFIG_ESPTOOLPY_FLASHSIZE_8MB=y",
        "CONFIG_PARTITION_TABLE_CUSTOM_FILENAME=\"partitions/v2/8m.csv\"",
        "CONFIG_LANGUAGE_ZH_CN=y"
      ]
    }
  ]
}
```

后续主力草案：

```json
{
  "target": "esp32s3",
  "builds": [
    {
      "name": "my-s3-voice-screen-16m",
      "sdkconfig_append": [
        "CONFIG_ESPTOOLPY_FLASHSIZE_16MB=y",
        "CONFIG_PARTITION_TABLE_CUSTOM_FILENAME=\"partitions/v2/16m.csv\"",
        "CONFIG_LANGUAGE_ZH_CN=y",
        "CONFIG_USE_MULTILINE_CHAT_MESSAGE=y"
      ]
    }
  ]
}
```

完成标准：

- `release.py` 能读到这个板目录的 `config.json`

### 任务 2.2：在 `main/Kconfig.projbuild` 增加 `BOARD_TYPE`

需要做的事：

- 增加一个新的 `CONFIG_BOARD_TYPE_XXX`
- 让构建系统能选到这块板

完成标准：

- 新板型在 Kconfig 里可见

### 任务 2.3：在 `main/CMakeLists.txt` 接入板型映射

需要做的事：

- 把新 `CONFIG_BOARD_TYPE_*` 映射到 `BOARD_TYPE`
- 如有需要映射 `MANUFACTURER`
- 让板目录源码进入编译

完成标准：

- `BOARD_TYPE` 能落到 `my-s3-voice-screen`
- 板目录根层 `*.cc/*.c` 被编入

### 任务 2.4：验证 `release.py` 识别链路

建议验证命令：

```powershell
python scripts/release.py --list-boards --json
python scripts/release.py my-s3-voice-screen --name my-s3-voice-screen-8m
```

完成标准：

- 脚本能列出新板
- 能解析 `builds[].name`
- 能把 `sdkconfig_append` 正常追加

## Phase 3：写板级最小实现

这一阶段是后续真正开始“会动手改”的关键。

### 任务 3.1：选定基类

当前默认建议：

- 继承 `WifiBoard`

理由：

- 我们当前默认主线是 Wi-Fi 设备
- 不做 4G / RNDIS / 双网络

完成标准：

- `my_s3_voice_screen.cc` 里的板类已经继承正确基类

### 任务 3.2：建立板类骨架

建议至少先包含：

- 构造函数
- `GetAudioCodec()`
- `GetDisplay()`
- `GetBacklight()`
- `GetLed()`
- `GetBatteryLevel()`，如果板上有电池
- `SetPowerSaveLevel()`
- `DECLARE_BOARD(...)`

这里可以直接对照：

- `main/boards/waveshare/esp32-s3-lcd-0.85/esp32-s3-lcd-0.85.cc`
- `main/boards/aipi-lite/aipi-lite.cc`

完成标准：

- 文件里已经有清晰的类骨架
- 接口返回值先可以是最小可用形式

### 任务 3.3：拆分初始化函数

建议最少拆成这些函数：

- `InitializeI2c()`
- `InitializeSpi()`
- `InitializeDisplay()`
- `InitializeButtons()`
- `InitializeTools()`

如果后面有电池和功耗，再加：

- `InitializePowerManager()`
- `InitializePowerSaveTimer()`

完成标准：

- 初始化顺序清楚
- 主构造函数不是一坨连续硬件代码

### 任务 3.4：填写 `config.h`

需要补的内容通常包括：

- 音频采样率
- I2S 引脚
- codec I2C 引脚与地址
- 屏幕尺寸和偏移
- 按键 GPIO
- LED GPIO
- 背光和电池相关宏

完成标准：

- `config.h` 能作为“硬件事实表”独立阅读

## Phase 4：按职责拆辅助模块

这一阶段不一定马上做，但应该先预留。

### 任务 4.1：评估是否拆 `power_manager.*`

如果板子具备：

- 电池
- 关机
- 充电检测
- 睡眠/唤醒

那就建议拆。

完成标准：

- 电源逻辑不再堆在主板文件里

### 任务 4.2：评估是否拆 `mcp_controller.cc`

如果板级 MCP 工具开始出现多个，就拆。

完成标准：

- 板类只保留“调用初始化”，不再内嵌大量工具说明文本

### 任务 4.3：评估是否拆 `custom_lcd_display.*`

如果需要：

- 自定义主题默认值
- 特殊 UI 逻辑
- 触摸屏额外适配

就拆。

完成标准：

- 显示差异集中在单独文件，不污染主板类

### 任务 4.4：评估是否拆 `custom_audio_codec.*`

如果板上音频不能直接套现有 codec，就拆。

完成标准：

- 音频读写/增益/时钟逻辑不堆在主板类

## Phase 5：无硬件可先完成的任务

下面这些任务现在就能做：

- 冻结目录名和构建名
- 写 `config.json`
- 建目录和文件骨架
- 写 `config.h` 初稿
- 写 `board.cc` 类骨架
- 在 Kconfig / CMake 中接入新板
- 跑 `release.py` 验证识别和构建流程
- 写 `README.md`

这部分做完之后，即使没有硬件，板级二开的工程结构也已经成型了。

## Phase 6：必须等硬件的任务

下面这些必须留到真机：

- GPIO 实际正确性
- 屏幕方向、镜像、偏移
- 触摸坐标是否正确
- 背光亮度手感
- 麦克风与喇叭增益
- 编解码链路是否正常
- 按键行为是否符合实际交互
- 电池电量和充电检测是否准确
- `CONFIG_USE_DEVICE_AEC` 是否真的可用
- 休眠和唤醒是否稳定

这部分不要在无硬件阶段假装已经完成。

## 按文件看的任务矩阵

| 文件 | 现在能做 | 硬件到手后补 | 完成标准 |
| --- | --- | --- | --- |
| `config.h` | 可以 | 校正引脚和方向 | 宏定义与真实硬件一致 |
| `config.json` | 可以 | 细化特殊开关 | `release.py` 可正常构建 |
| `my_s3_voice_screen.cc` | 可以写骨架 | 补足初始化细节 | 板类职责清楚、接口完整 |
| `README.md` | 可以 | 补充实测结论 | 构建/验证/限制项写清楚 |
| `power_manager.*` | 可预留 | 真正实现 | 电池和关机逻辑可用 |
| `mcp_controller.cc` | 可预留 | 真机验证工具行为 | 工具与板级能力一致 |
| `custom_lcd_display.*` | 可预留 | 真机校正显示效果 | UI 显示符合目标 |
| `custom_audio_codec.*` | 可预留 | 真机调通音频链路 | 音频输入输出正常 |

## 建议的实际执行顺序

为了避免后面卡住，建议按下面顺序做：

1. 先建 `main/boards/my-s3-voice-screen/`
2. 先写 `config.json`
3. 再写 `config.h`
4. 再写 `my_s3_voice_screen.cc` 最小骨架
5. 接 Kconfig
6. 接 CMake
7. 跑 `release.py`
8. 最后再决定要不要拆 `power_manager` / `mcp_controller`

这个顺序的好处是：

- 先把构建身份打通
- 再填板级实现
- 不会过早陷入硬件细节

## 里程碑式完成标准

### 里程碑 A：文档与配置就绪

满足条件：

- 目录名固定
- `config.json` 初稿完成
- `config.h` 初稿完成
- `README.md` 初稿完成

### 里程碑 B：构建链路可见

满足条件：

- Kconfig 已接入
- CMake 已接入
- `release.py --list-boards` 能看到新板

### 里程碑 C：板级骨架可编译

满足条件：

- `board.cc` 骨架完成
- 主要 override 已存在
- 构建不再报板型缺失或入口缺失

### 里程碑 D：真机 Bring-up 完成

满足条件：

- 显示正常
- 音频正常
- 按键正常
- 网络正常
- 电源路径基本正常

### 里程碑 E：产品功能收敛

满足条件：

- AEC 是否保留已有结论
- 资源与 UI 方案已有结论
- MCP 工具已收敛
- 功耗和交互体验达到目标

## 当前推荐结论

如果只给一个最实用的下一步建议，那就是：

1. 现在先把 `my-s3-voice-screen` 的文件级任务和构建链路任务全部做完。
2. 把“必须等硬件”的项明确留白，不提前写死。
3. 后面拿到板子之后，直接按这份清单进入 Bring-up，而不是重新从目录和职责开始想。
