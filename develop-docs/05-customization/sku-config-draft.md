---
title: 目标 SKU 配置草案
status: active
summary: 面向无硬件阶段，为后续二次开发收敛一个可执行的 ESP32-S3 目标 SKU 草案，明确参考板、分区、config.json、sdkconfig_append 与分阶段开关策略。
keywords: [sku, config.json, sdkconfig_append, esp32s3, partition, draft, productization]
source_files: [develop-docs/05-customization/productization-cutting-guide.md, main/boards/waveshare/esp32-s3-lcd-0.85/config.json, main/boards/waveshare/esp32-s3-lcd-0.85/config.h, main/boards/aipi-lite/config.json, main/boards/aipi-lite/config.h, main/boards/esp-box-3/config.json, main/boards/waveshare/esp32-s3-touch-lcd-4.3c/config.json, main/boards/waveshare/esp32-s3-touch-lcd-4.3c/config.h, main/Kconfig.projbuild, scripts/release.py, partitions/v2/8m.csv, partitions/v2/16m.csv]
updated: 2026-04-18
---

# 目标 SKU 配置草案

## 如果你是软件开发者，先这样理解

- 这里的 `config.json` 变体和 SKU 草案，可以先类比成 build profile / release flavor 设计，而不只是硬件清单。
- `8MB` 和 `16MB` 两套方案，本质上是在为同一条产品路线定义两个不同约束等级的交付配置。
- 阅读时把重点放在“哪些配置现在就能冻结，哪些必须后置到硬件阶段”。

## 核心结论

- 这一步我们先不追求“最终产品配置一次定死”，而是先沉淀一个适合当前阶段的目标 SKU 草案，让后面接硬件时能直接落到 `config.json` 和板级目录。
- 当前最适合我们目标的主线，不是 `C3` 极限轻量版，也不是带相机的高配视觉版，而是 `ESP32-S3 + 屏幕 + 音频 + v2 assets 分区` 这条中间路线。
- 从学习、构建、后续二开可控性三个维度综合考虑，建议把目标 SKU 分成两个层次：
  - 学习/过渡模板：`ESP32-S3 + 8MB + v2/8m`
  - 最终目标主线：`ESP32-S3 + PSRAM + 16MB + v2/16m`
- 第一阶段不要把 `camera`、`emote`、`custom wake word`、协议硬裁剪这些高变量项放进主配置。

## 我们当前推荐的目标

### 推荐目标 A：学习与过渡模板

这是“现在就可以拿来理解、模仿和未来迁移”的模板。

| 项目 | 建议值 |
| --- | --- |
| 目标芯片 | `ESP32-S3` |
| Flash | `8MB` |
| 分区表 | `partitions/v2/8m.csv` |
| 产品类型 | 语音 + 小屏交互终端 |
| 显示风格 | `default` |
| 资源策略 | `FLASH_DEFAULT_ASSETS` |
| 默认语言 | `zh-CN` |
| 唤醒词路线 | 先按 `AFE` 思路理解，但不在无硬件阶段强行固化所有相关细节 |
| AEC | 仅作为未来能力预留，不作为第一阶段刚性配置 |
| 配网方式 | 热点配网优先 |

这个模板最适合参考的现成板型是：

- `main/boards/waveshare/esp32-s3-lcd-0.85/config.json`

它的优点是：

- 明确使用 `ESP32-S3`
- 明确使用 `8MB + v2/8m.csv`
- 非相机路线
- 非 `emote` 路线
- 配置简单，适合作为我们学习构建链路和板级目录结构的模板

### 推荐目标 B：后续真正的主力 SKU

这才是更符合“后续自己二开产品”的主线草案。

| 项目 | 建议值 |
| --- | --- |
| 目标芯片 | `ESP32-S3` |
| PSRAM | 需要 |
| Flash | `16MB` |
| 分区表 | `partitions/v2/16m.csv` |
| 产品类型 | 屏幕语音终端 |
| 显示风格 | `default`，必要时再考虑 `wechat` |
| 资源策略 | 第一阶段 `FLASH_DEFAULT_ASSETS`，第二阶段再接私有 manifest |
| 默认语言 | `zh-CN` |
| 唤醒词路线 | `AFE` |
| AEC | 等硬件到手后再决定是否启用 `device AEC` |
| 相机 | 第一阶段不做 |

这个主力 SKU 的证据来源分别来自不同现成板型：

- `main/boards/aipi-lite/config.json`
  - 给我们提供了最干净的 `16MB + v2/16m.csv` 样板
- `main/boards/esp-box-3/config.json`
  - 给我们提供了“设备侧 AEC 可以作为后续目标”的样板
- `main/boards/waveshare/esp32-s3-touch-lcd-4.3c/config.json`
  - 给我们提供了“PSRAM + 屏幕 + AEC + 更复杂显示板”的高配方向样板

也就是说：

- `A` 适合我们现在先跑熟工程链路
- `B` 适合我们后面真正做自己的定制板或产品板

## 为什么不把高复杂功能直接放进第一版

### 不建议第一版直接上相机

原因不是代码没有，而是变量太多：

- 板级初始化复杂
- 图像方向和字节序依赖真机
- 摄像头、显示、音频会同时抬高 Bring-up 成本

### 不建议第一版直接上 emote

`emote` 不只是“另一套皮肤”，而是另一条显示路线：

- 资源包策略不同
- `FLASH_EXPRESSION_ASSETS` 路线不同
- 屏幕表现链路也不同

所以它更适合第二阶段再做。

### 不建议第一版直接上自定义唤醒词

`USE_CUSTOM_WAKE_WORD` 不是简单开关，它还会牵涉：

- `multinet` 模型选择
- 资源包内容
- 唤醒词阈值和真实误触发验证

对当前阶段来说，先把 `AFE` 主链路吃透更有性价比。

### 不建议第一版就做协议硬裁剪

当前仓库默认是运行时从 `OTA` 配置里选 MQTT 或 WebSocket。

如果现在就为了“只保留一套协议实现”去改源码，会提前引入新的维护面：

- `main/CMakeLists.txt`
- `Application::InitializeProtocol()`
- 兼容性验证

这不适合当前阶段优先做。

## 现阶段最值得冻结的配置

下面这些内容现在就可以冻结：

- 芯片：`ESP32-S3`
- 主线分区：`v2/16m.csv`
- 过渡模板分区：`v2/8m.csv`
- 显示路线：`default`
- 第一阶段资源策略：`FLASH_DEFAULT_ASSETS`
- 默认语言：`zh-CN`
- 第一阶段不做相机
- 第一阶段不做 emote
- 第一阶段不做 custom wake word
- 第一阶段不做协议源码级硬裁剪

下面这些现在不要冻结：

- `CONFIG_USE_DEVICE_AEC=y`
- 相机相关开关
- PSRAM 细节参数
- 私有资源 manifest 的最终字段
- 触摸、背光、屏幕旋转、音频增益

## config.json 草案应该怎么写

### 草案 1：学习/过渡模板

这个版本是最适合马上拿来模仿结构的。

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

这个草案的特点是：

- 足够保守
- 不提前押注 AEC
- 不提前押注 camera
- 不需要先把高复杂选项都塞进 `sdkconfig_append`

它最适合用来做：

- 自定义板目录骨架
- `release.py` 构建验证
- 文档和学习链路固化

### 草案 2：未来主力 SKU

这是后面更接近真正产品目标的版本。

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

这里故意没有直接把下面这些项塞进去：

- `CONFIG_USE_DEVICE_AEC=y`
- `CONFIG_USE_CUSTOM_WAKE_WORD=y`
- 相机相关配置
- `CONFIG_USE_EMOTE_MESSAGE_STYLE=y`

原因是这些项都更适合在“板级能力确认后”再加入。

## 哪些开关适合放到第二阶段

当硬件到手、板级 Bring-up 完成后，再考虑把下面这些项加入 `sdkconfig_append`。

### 第二阶段候选项

```text
CONFIG_USE_DEVICE_AEC=y
CONFIG_USE_WECHAT_MESSAGE_STYLE=y
CONFIG_USE_ESP_BLUFI_WIFI_PROVISIONING=y
CONFIG_RECEIVE_CUSTOM_MESSAGE=y
```

但这里有一个非常重要的边界：

- `CONFIG_USE_DEVICE_AEC` 在 `Kconfig` 里依赖板型白名单
- 也就是说，如果后面我们新增的是自定义板型，除了硬件验证，还要把新板型加进允许 AEC 的依赖条件里

所以不要把 `USE_DEVICE_AEC` 当成一个现在就应该写死的“必选项”。

## 我们现在最推荐参考的现成板型

### 用来学构建与目录组织

- `main/boards/waveshare/esp32-s3-lcd-0.85/`

理由：

- 8MB 分区显式
- 结构简单
- 非相机
- 非 emote

### 用来看 16MB 主线怎么收口

- `main/boards/aipi-lite/`

理由：

- `16MB + v2/16m.csv` 非常明确
- 板级复杂度不算夸张

### 用来看 AEC 和更完整屏幕路线

- `main/boards/esp-box-3/`
- `main/boards/waveshare/esp32-s3-touch-lcd-4.3c/`

理由：

- 前者更像 AEC 参考
- 后者更像大屏 + PSRAM + 复杂显示参考

## 这个草案如何转成后续动作

如果我们按这个草案继续往下做，下一步最自然的动作就是：

1. 先在文档层确定“我们究竟用 8MB 过渡模板还是 16MB 主力模板作为当前默认目标”。
2. 基于选定模板，写出一版“未来自定义板目录结构草图”。
3. 再把板级待实现项拆成任务清单，例如：
   - `config.h`
   - `config.json`
   - 板级 `.cc`
   - 是否显示触摸
   - 是否电池管理
   - 是否 AEC

## 当前推荐结论

如果只给一个最明确的结论，我建议我们现在默认站在下面这个目标上继续推进：

- 默认目标：`ESP32-S3 + 16MB + v2/16m.csv + default style + default assets + zh-CN + no camera + no emote`
- 当前学习模板：`ESP32-S3 + 8MB + v2/8m.csv`

这套组合最符合我们当前的真实目标：

- 真正熟悉项目
- 后面能动手改
- 不会过早被高复杂硬件拖住
- 文档、构建、板级二开三条线能同时往前走
