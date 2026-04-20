---
title: 项目地图
status: seed
summary: 说明 xiaozhi-esp32 是什么、核心目录在哪里、建议从哪些入口读代码。
keywords: [project-map, esp-idf, mcp, audio, boards, ota]
source_files: [README.md, CLAUDE.md, main/application.cc, main/main.cc, main/CMakeLists.txt]
updated: 2026-04-18
---

# 项目地图

## 如果你是软件开发者，先这样理解

- `main/` 可以先类比成应用主模块，`main/boards/` 是硬件环境适配层，`main/protocols/` 是联网传输适配层，`scripts/` 是构建发布工具层。
- 你现在不用先会看原理图，先搞清“谁负责业务编排，谁负责硬件接入”，阅读收益会更高。
- 这篇文档的目标是回答“从哪里看代码最容易建立全局感”，不是先把某个驱动细节讲完。

## 项目是什么

这是一个基于 ESP-IDF 的 ESP32 固件项目，核心目标是把设备做成一个带语音交互能力的 AI 终端。主能力包含：

- 音频采集、唤醒词检测、编解码与播放
- 通过 WebSocket 或 MQTT+UDP 与服务端通信
- 设备侧 MCP 工具调用
- 多板型适配、显示、按键、电池、OTA 升级

## 仓库结构

- `main/`: 主固件代码，最重要的目录
- `main/boards/`: 板级适配和硬件差异封装
- `main/audio/`: 音频链路
- `main/display/`: 屏幕与 UI
- `main/protocols/`: WebSocket / MQTT 协议实现
- `scripts/`: 构建发布、资源生成、调试工具
- `partitions/`: 分区表
- `docs/`: 官方开发文档

## 推荐阅读入口

1. `main/main.cc`: 程序入口
2. `main/application.cc`: 主应用编排中心
3. `main/device_state_machine.*`: 设备状态切换
4. `main/ota.*`: 配置拉取和升级逻辑
5. `main/protocols/*`: 联网协议
6. `main/boards/*`: 板级实现

## 理解项目的主线

可以先按下面的主链路理解：

`启动 -> 板级初始化 -> 音频服务启动 -> 网络注册/拉配置 -> 选择协议 -> 建立音频通道 -> 对话/工具调用 -> OTA/资源更新`

## 待确认

- 不同板型是否都严格复用同一套 `Application` 主流程。
- `main/boards/common/` 与各板目录之间的职责边界，还需要专门拆文档。
