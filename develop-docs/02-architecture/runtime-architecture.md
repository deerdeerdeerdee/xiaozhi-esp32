---
title: 运行架构
status: seed
summary: 从启动、联网、对话、MCP 到 OTA 的角度说明运行时核心链路。
keywords: [runtime, application, audio, protocol, mcp, ota, state-machine]
source_files: [main/main.cc, main/application.cc, main/device_state_machine.cc, main/mcp_server.cc, main/ota.cc]
updated: 2026-04-18
---

# 运行架构

## 如果你是软件开发者，先这样理解

- 可以把 `main.cc` 看成 bootstrap，把 `Application` 看成系统总编排器，把 `DeviceStateMachine` 看成状态迁移规则器，把 `Ota` 看成远程配置与升级服务。
- 这篇文档最像后端系统里的启动链路图和责任分层图，重点是“系统怎么串起来”，不是“某个外设怎么初始化”。
- 如果读到嵌入式术语先别停，先抓住启动、配置、建链路、会话、更新这几条主线。

## 核心结论

`Application` 是运行时总控。它负责把板级能力、音频服务、协议层、MCP、显示和 OTA 串起来；`DeviceStateMachine` 负责状态切换；协议层只处理通信，不负责整体业务编排。

## 主要角色

- `main/main.cc`: 启动入口
- `main/application.cc`: 初始化、回调注册、联网后行为、音频收发、状态联动
- `main/device_state_machine.cc`: `standby / connecting / listening / speaking` 等状态迁移
- `main/mcp_server.cc`: 设备侧 MCP 工具注册与调用
- `main/ota.cc`: 版本检查、激活、配置获取、固件升级

## 主流程

1. 启动后初始化板级对象和显示。
2. 初始化音频服务，注册回调。
3. 联网并从 OTA/服务端拿配置。
4. 根据配置选择 `MqttProtocol` 或 `WebsocketProtocol`。
5. 建立音频通道，开始语音交互。
6. 处理服务端 JSON 消息、音频流和 MCP 消息。
7. 空闲时可检查固件或资源更新。

## 关键耦合点

- 协议层和音频服务通过发送队列、解码队列衔接。
- 显示层几乎贯穿所有状态变更，用来展示提示词、情绪和系统消息。
- OTA 不只是升级，还影响激活、协议配置和版本有效性校验。

## 阅读建议

- 第一遍先看初始化和回调注册，不要一上来钻板级细节。
- 第二遍重点看 `OnIncomingJson`、音频通道开关、状态迁移。
- 第三遍再顺着具体板型看硬件实现。

## 待确认

- `Schedule(...)` 背后的线程模型和事件调度策略。
- 音频链路中编码、回声消除、唤醒词之间的切换时机。
