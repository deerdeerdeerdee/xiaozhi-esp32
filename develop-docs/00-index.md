---
title: develop-docs 总索引
status: active
summary: 作为 develop-docs 的入口页，维护学习路径、文档导航和当前覆盖范围。
keywords: [index, overview, architecture, development, modules, customization]
source_files: [README.md, CLAUDE.md, main/, scripts/, docs/]
updated: 2026-04-20
---

# develop-docs 总索引

## 如果你是软件开发者，先这样理解

- 这份索引默认按“系统分层 -> 模块职责 -> 二次开发”组织，不按嵌入式外设难度排序。
- 你可以先把 `Application / Protocol / Board / Assets` 分别类比成总编排器、传输适配层、基础设施装配层和静态资源包。
- 阅读时先走主链路，再回头补 GPIO、I2C、I2S、LCD 这类硬件细节，会更容易建立全局感。

## 学习路径

1. 项目地图: [01-overview/project-map.md](./01-overview/project-map.md)
2. Java Web 开发者入门总览: [01-overview/java-web-developer-onboarding.md](./01-overview/java-web-developer-onboarding.md)
3. 全局认识与分层协作总览: [01-overview/global-architecture-roadmap.md](./01-overview/global-architecture-roadmap.md)
4. 运行架构: [02-architecture/runtime-architecture.md](./02-architecture/runtime-architecture.md)
5. 分层职责地图: [02-architecture/layered-responsibility-map.md](./02-architecture/layered-responsibility-map.md)
6. AI 能力与 MCP 总览: [02-architecture/ai-capabilities-and-mcp-implementation.md](./02-architecture/ai-capabilities-and-mcp-implementation.md)
7. Application 总控: [04-modules/application.md](./04-modules/application.md)
8. 音频链路: [04-modules/audio-pipeline.md](./04-modules/audio-pipeline.md)
9. 协议层: [04-modules/protocol-layer.md](./04-modules/protocol-layer.md)
10. 显示系统: [04-modules/display-system.md](./04-modules/display-system.md)
11. 板级框架: [04-modules/board-framework.md](./04-modules/board-framework.md)
12. 配置、激活与 OTA: [04-modules/settings-and-activation.md](./04-modules/settings-and-activation.md)
13. 自定义板型工作流: [05-customization/custom-board-workflow.md](./05-customization/custom-board-workflow.md)
14. 资源与 UI 定制: [05-customization/assets-and-ui-customization.md](./05-customization/assets-and-ui-customization.md)
15. Assets Index.json 工作流: [05-customization/assets-index-json-workflow.md](./05-customization/assets-index-json-workflow.md)
16. 默认资源脚本设计稿: [05-customization/build-default-assets-script-design.md](./05-customization/build-default-assets-script-design.md)
17. MCP 工具扩展: [05-customization/mcp-tool-extension.md](./05-customization/mcp-tool-extension.md)
18. AI 农业 Demo 架构: [05-customization/ai-farm-demo-agent-architecture.md](./05-customization/ai-farm-demo-agent-architecture.md)
19. 无硬件阶段准备: [05-customization/no-hardware-preflight.md](./05-customization/no-hardware-preflight.md)
20. 产品化裁剪: [05-customization/productization-cutting-guide.md](./05-customization/productization-cutting-guide.md)
21. 目标 SKU 草案: [05-customization/sku-config-draft.md](./05-customization/sku-config-draft.md)
22. 自定义板目录草图: [05-customization/custom-board-layout-draft.md](./05-customization/custom-board-layout-draft.md)
23. 板级任务拆解: [05-customization/board-task-breakdown.md](./05-customization/board-task-breakdown.md)
24. 目标板脚手架草案: [05-customization/board-scaffold-draft.md](./05-customization/board-scaffold-draft.md)
25. Windows 构建与环境隔离: [03-development/windows-build-and-env-isolation.md](./03-development/windows-build-and-env-isolation.md)
26. 开发流程: [03-development/build-flash-debug.md](./03-development/build-flash-debug.md)
27. 文档规范: [98-rules/document-writing-rules.md](./98-rules/document-writing-rules.md)

## 当前已有文档

- `01-overview/project-map.md`: 仓库结构、核心入口、推荐阅读顺序。
- `01-overview/java-web-developer-onboarding.md`: 把 Java Web 开发者迁移到 ESP32 固件项目时最容易混淆的核心概念、运行链路、分层、初始化、硬件控制路径和学习方法收成一篇总览。
- `01-overview/global-architecture-roadmap.md`: 从整机视角、分层视角和协作链路视角建立对项目的全局认识，并给出从总览进入模块深挖的阅读路线。
- `02-architecture/runtime-architecture.md`: 启动流程和运行时主链路。
- `02-architecture/layered-responsibility-map.md`: 面向 Java Web 开发者的职责分层地图，说明构建、启动、编排、能力模块和板级适配各自负责什么，以及不同需求应落到哪一层。
- `02-architecture/ai-capabilities-and-mcp-implementation.md`: 从 AI 主链路、消息类型、MCP 调用路径、板级工具扩展方式几个角度，串起这个项目里“对话能力如何落到设备动作”。
- `03-development/build-flash-debug.md`: ESP-IDF 构建、烧录、串口调试、板型构建。
- `04-modules/application.md`: `Application` 总控模块的事件模型、状态机、并发约束和二开落点。
- `04-modules/audio-pipeline.md`: 音频输入、处理、唤醒、编解码、播放和 AEC/VAD 关系。
- `04-modules/protocol-layer.md`: 协议抽象层、WebSocket、MQTT+UDP、hello 握手与控制消息语义。
- `04-modules/display-system.md`: `Display` 抽象、LVGL/OLED/LCD/Emote 分层、状态栏与主题资源链路。
- `04-modules/board-framework.md`: 板级抽象、公共基类、板型选择机制与自定义板接入路径。
- `04-modules/settings-and-activation.md`: `Settings`、`Ota`、激活、协议配置落盘和升级链路。
- `05-customization/custom-board-workflow.md`: 新增板型时该改哪些文件、职责怎么放、验证怎么做。
- `05-customization/assets-and-ui-customization.md`: `assets.bin`、`index.json`、字体/表情/背景/皮肤字段和 UI 生效路径。
- `05-customization/assets-index-json-workflow.md`: 私有 manifest、`index.json` 合并策略、背景图资源格式和推荐脚本改造边界。
- `05-customization/build-default-assets-script-design.md`: `build_default_assets.py` 和 `main/CMakeLists.txt` 的改造设计、CLI 参数、函数重构和兼容要求。
- `05-customization/mcp-tool-extension.md`: 设备侧 MCP 工具的注册方式、参数模型、线程语义和设计建议。
- `05-customization/ai-farm-demo-agent-architecture.md`: 面向农业 demo 的设备端 raw MCP tools、后端网关、调度器、Agent 护栏和视觉/灌溉/气候调节边界设计。
- `05-customization/no-hardware-preflight.md`: 没有硬件时的学习路径、可验证范围和预交付物。
- `05-customization/productization-cutting-guide.md`: 从芯片、Flash、分区、显示风格、唤醒词、协议和资源包多个维度收敛产品 SKU 的裁剪方法。
- `05-customization/sku-config-draft.md`: 为后续二开收敛一个可执行的 ESP32-S3 目标 SKU 草案，并把 8MB 过渡模板与 16MB 主力模板分开。
- `05-customization/custom-board-layout-draft.md`: 自定义板目录的最小骨架、扩展拆分方式以及 `CMake` 自动编译边界。
- `05-customization/board-task-breakdown.md`: 把目标自定义板按文件、阶段和是否依赖硬件拆成可执行任务清单。
- `05-customization/board-scaffold-draft.md`: 把目标板收束成可落文件的脚手架草案，覆盖 `config.json`、`config.h`、板级 `.cc`、`README`、`Kconfig` 和 `CMake` 映射。
- `03-development/windows-build-and-env-isolation.md`: Windows 下的 ESP-IDF 交叉编译、Python/uv 环境隔离和最短跑通路径。
- `98-rules/document-writing-rules.md`: 统一的写法、命名和索引约定。
- `99-templates/tech-note-template.md`: 技术笔记模板。
- `99-templates/adr-template.md`: 决策记录模板。

## 当前推荐学习顺序

如果目标是“真正熟悉并能动手改，后面做二次开发”，建议按下面顺序推进：

1. 先吃透主链路：`project-map -> java-web-developer-onboarding -> global-architecture-roadmap -> runtime-architecture -> layered-responsibility-map -> ai-capabilities-and-mcp-implementation -> application -> audio-pipeline -> protocol-layer`
2. 再补齐设备感知与呈现链路：`display-system -> board-framework -> settings-and-activation`
3. 然后进入真正的二开视角：`custom-board-workflow -> assets-and-ui-customization -> assets-index-json-workflow -> build-default-assets-script-design -> mcp-tool-extension -> ai-farm-demo-agent-architecture -> no-hardware-preflight -> productization-cutting-guide -> sku-config-draft -> custom-board-layout-draft -> board-task-breakdown -> board-scaffold-draft`
4. 最后再按你的目标挑专题深挖，例如显示系统、MCP 工具扩展、自定义板实现

## 下一步可补的主题

- `05-customization/board-implementation-sequence.md`

## 维护规则

- 新文档先挂到本页，再逐步充实内容。
- 如果文档跨多个模块，优先写在 `02-architecture/`，不要直接塞进模块文档。
- 若结论依赖具体代码版本，注明 `source_files` 和验证日期。
