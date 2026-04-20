# 二次开发

## 如果你是软件开发者，先这样理解

- 这一组文档不是在讲“嵌入式奇技淫巧”，而是在讲一个软件团队怎样把现有系统做成可二开的产品工程。
- 这里的主题基本都能类比成你熟悉的工程活动：新环境接入、资源打包、配置矩阵、功能裁剪、脚手架设计和实施清单。
- 阅读时可以先把“板级、资源、MCP、SKU”看成不同的工程工作流，而不是分散的硬件知识点。

这里记录与本项目二次开发直接相关的内容：

- 自定义板型接入
- MCP 工具扩展
- 资源、协议、UI 定制
- 产品化配置和裁剪策略

当前已完成：

- [custom-board-workflow.md](./custom-board-workflow.md): 从模板板、构建链路、职责放置到验证清单的完整接板工作流。
- [assets-and-ui-customization.md](./assets-and-ui-customization.md): 资源分区、字体/表情/背景/主题字段、`index.json` 生成限制与无硬件阶段的 UI 定制准备。
- [assets-index-json-workflow.md](./assets-index-json-workflow.md): 把 `skin`、`hide_subtitle`、背景图接进 `assets.bin` 的推荐工作流，以及 manifest 和脚本扩展边界。
- [build-default-assets-script-design.md](./build-default-assets-script-design.md): `build_default_assets.py` 和 `main/CMakeLists.txt` 的具体改造设计、CLI 参数、函数拆分、兼容策略与验证顺序。
- [mcp-tool-extension.md](./mcp-tool-extension.md): 设备侧 MCP 工具的扩展方式、参数与返回值模型、错误和线程语义。
- [ai-farm-demo-agent-architecture.md](./ai-farm-demo-agent-architecture.md): 面向农业 demo 的软硬件协同架构，明确设备 raw MCP tools、后端网关、调度器、Agent 护栏和各类传感器/执行器的接入边界。
- [no-hardware-preflight.md](./no-hardware-preflight.md): 没有硬件时先做哪些准备，哪些能验证，哪些必须等真机。
- [productization-cutting-guide.md](./productization-cutting-guide.md): 从芯片、分区、显示、唤醒词、协议、资源包到真机联调边界的产品化裁剪指南。
- [sku-config-draft.md](./sku-config-draft.md): 基于现有板型证据收敛出的目标 SKU 草案，明确 8MB 过渡模板和 16MB 主力模板。
- [custom-board-layout-draft.md](./custom-board-layout-draft.md): 自定义板目录结构草图，明确最小骨架、推荐拆分方式和辅助文件何时拆出。
- [board-task-breakdown.md](./board-task-breakdown.md): 面向目标板的执行清单，按文件、按阶段、按是否需要硬件把任务拆开。
- [board-scaffold-draft.md](./board-scaffold-draft.md): 把目标板进一步压成可落文件的脚手架草案，覆盖 `config.json`、`config.h`、板级 `.cc`、`README`、`Kconfig` 和 `CMake` 映射。

建议继续往下补：

- 目标板的实现顺序与 Bring-up 路线图
