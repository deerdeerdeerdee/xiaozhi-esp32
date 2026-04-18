---
title: develop-docs 总索引
status: active
summary: 作为 develop-docs 的入口页，维护学习路径、文档导航和当前覆盖范围。
keywords: [index, overview, architecture, development, modules, customization]
source_files: [README.md, CLAUDE.md, main/, scripts/, docs/]
updated: 2026-04-18
---

# develop-docs 总索引

## 学习路径

1. 项目地图: [01-overview/project-map.md](./01-overview/project-map.md)
2. 运行架构: [02-architecture/runtime-architecture.md](./02-architecture/runtime-architecture.md)
3. Application 总控: [04-modules/application.md](./04-modules/application.md)
4. 音频链路: [04-modules/audio-pipeline.md](./04-modules/audio-pipeline.md)
5. 协议层: [04-modules/protocol-layer.md](./04-modules/protocol-layer.md)
6. 板级框架: [04-modules/board-framework.md](./04-modules/board-framework.md)
7. 配置、激活与 OTA: [04-modules/settings-and-activation.md](./04-modules/settings-and-activation.md)
8. 自定义板型工作流: [05-customization/custom-board-workflow.md](./05-customization/custom-board-workflow.md)
9. 无硬件阶段准备: [05-customization/no-hardware-preflight.md](./05-customization/no-hardware-preflight.md)
10. 开发流程: [03-development/build-flash-debug.md](./03-development/build-flash-debug.md)
11. 文档规范: [98-rules/document-writing-rules.md](./98-rules/document-writing-rules.md)

## 当前已有文档

- `01-overview/project-map.md`: 仓库结构、核心入口、推荐阅读顺序。
- `02-architecture/runtime-architecture.md`: 启动流程和运行时主链路。
- `03-development/build-flash-debug.md`: ESP-IDF 构建、烧录、串口调试、板型构建。
- `04-modules/application.md`: `Application` 总控模块的事件模型、状态机、并发约束和二开落点。
- `04-modules/audio-pipeline.md`: 音频输入、处理、唤醒、编解码、播放和 AEC/VAD 关系。
- `04-modules/protocol-layer.md`: 协议抽象层、WebSocket、MQTT+UDP、hello 握手与控制消息语义。
- `04-modules/board-framework.md`: 板级抽象、公共基类、板型选择机制与自定义板接入路径。
- `04-modules/settings-and-activation.md`: `Settings`、`Ota`、激活、协议配置落盘和升级链路。
- `05-customization/custom-board-workflow.md`: 新增板型时该改哪些文件、职责怎么放、验证怎么做。
- `05-customization/no-hardware-preflight.md`: 没有硬件时的学习路径、可验证范围和预交付物。
- `98-rules/document-writing-rules.md`: 统一的写法、命名和索引约定。
- `99-templates/tech-note-template.md`: 技术笔记模板。
- `99-templates/adr-template.md`: 决策记录模板。

## 当前推荐学习顺序

如果目标是“真正熟悉并能动手改，后面做二次开发”，建议按下面顺序推进：

1. 先吃透主链路：`project-map -> runtime-architecture -> application -> audio-pipeline -> protocol-layer`
2. 再补齐设备接入链路：`board-framework -> settings-and-activation`
3. 然后进入真正的二开视角：`custom-board-workflow -> no-hardware-preflight`
4. 最后再按你的目标挑专题深挖，例如显示系统、MCP 工具扩展、产品化裁剪

## 近期优先补齐的主题

- `04-modules/display-system.md`
- `05-customization/mcp-tool-extension.md`
- `05-customization/assets-and-ui-customization.md`

## 维护规则

- 新文档先挂到本页，再逐步充实内容。
- 如果文档跨多个模块，优先写在 `02-architecture/`，不要直接塞进模块文档。
- 若结论依赖具体代码版本，注明 `source_files` 和验证日期。
