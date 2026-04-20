# develop-docs 文档库

## 如果你是软件开发者，先这样理解

- 如果你来自 Java Web 或其他后端开发背景，可以先把这个仓库理解成“运行在 ESP32 上的单体应用”，只是把数据库、消息队列、前端页面换成了显示、音频、按键和网络外设。
- `Application` 更像总编排服务，`Protocol` 更像传输适配层，`Board` 更像基础设施装配层，`scripts/` 则更像构建、打包和发布工具链。
- 阅读时优先抓“系统角色、边界和调用链”，再进入驱动和引脚细节，会轻松很多。

`develop-docs/` 用来沉淀我们对 `xiaozhi-esp32` 的学习结果、二次开发方案和实现决策。

目标只有两个：

1. 人能快速找到“这块代码是干什么的、从哪里看起、改哪里”。
2. agent 能稳定索引“主题、关键文件、调用链、约束、待确认项”。

## 目录约定

```text
develop-docs/
├─ 00-index.md                  总索引，先看这里
├─ 01-overview/                 项目地图、术语、学习路径
├─ 02-architecture/             架构、流程、模块关系
├─ 03-development/              构建、烧录、调试、发布
├─ 04-modules/                  单模块拆解
├─ 05-customization/            二开方案、扩展点、板级适配
├─ 06-decisions/                ADR / 关键技术决策
├─ 98-rules/                    文档规范
└─ 99-templates/                模板
```

## 写作原则

- 一个文件只讲一个主题，避免“大而全”。
- 文件名使用小写 `kebab-case`，目录用数字前缀保证稳定顺序。
- 每篇文档都写清楚：`summary`、`keywords`、`source_files`、`status`。
- 优先记录“结论 + 证据 + 代码位置”，不要只写感受。
- 未确认内容单独放进 `待确认` 小节，避免和已验证结论混在一起。

## 建议阅读顺序

1. [00-index.md](./00-index.md)
2. [01-overview/project-map.md](./01-overview/project-map.md)
3. [01-overview/java-web-developer-onboarding.md](./01-overview/java-web-developer-onboarding.md)
4. [01-overview/global-architecture-roadmap.md](./01-overview/global-architecture-roadmap.md)
5. [02-architecture/runtime-architecture.md](./02-architecture/runtime-architecture.md)
6. [02-architecture/ai-capabilities-and-mcp-implementation.md](./02-architecture/ai-capabilities-and-mcp-implementation.md)
7. [04-modules/application.md](./04-modules/application.md)
8. [04-modules/audio-pipeline.md](./04-modules/audio-pipeline.md)
9. [04-modules/protocol-layer.md](./04-modules/protocol-layer.md)
10. [04-modules/display-system.md](./04-modules/display-system.md)
11. [04-modules/board-framework.md](./04-modules/board-framework.md)
12. [04-modules/settings-and-activation.md](./04-modules/settings-and-activation.md)
13. [05-customization/custom-board-workflow.md](./05-customization/custom-board-workflow.md)
14. [05-customization/assets-and-ui-customization.md](./05-customization/assets-and-ui-customization.md)
15. [05-customization/assets-index-json-workflow.md](./05-customization/assets-index-json-workflow.md)
16. [05-customization/build-default-assets-script-design.md](./05-customization/build-default-assets-script-design.md)
17. [05-customization/mcp-tool-extension.md](./05-customization/mcp-tool-extension.md)
18. [05-customization/ai-farm-demo-agent-architecture.md](./05-customization/ai-farm-demo-agent-architecture.md)
19. [05-customization/no-hardware-preflight.md](./05-customization/no-hardware-preflight.md)
20. [05-customization/productization-cutting-guide.md](./05-customization/productization-cutting-guide.md)
21. [05-customization/sku-config-draft.md](./05-customization/sku-config-draft.md)
22. [05-customization/custom-board-layout-draft.md](./05-customization/custom-board-layout-draft.md)
23. [05-customization/board-task-breakdown.md](./05-customization/board-task-breakdown.md)
24. [05-customization/board-scaffold-draft.md](./05-customization/board-scaffold-draft.md)
25. [03-development/windows-build-and-env-isolation.md](./03-development/windows-build-and-env-isolation.md)
26. [03-development/build-flash-debug.md](./03-development/build-flash-debug.md)

## 当前结构建议

- `01-overview/`: 回答“这个项目是什么、从哪里看起”
- `02-architecture/`: 回答“运行时大链路如何串起来”
- `03-development/`: 回答“怎么编、怎么烧、怎么调”
- `04-modules/`: 回答“某个模块内部怎么工作”
- `05-customization/`: 回答“如果我要改、我要接板、我要二开，该怎么下手”

其中 `05-customization/` 是从“读懂项目”走向“开始动手”的桥接层，后续优先在这里沉淀板级接入、脚手架设计、MCP 工具扩展、资源定制、产品裁剪类文档。

## 后续补充策略

- 每学完一个模块，就在 `04-modules/` 新增一篇模块文档。
- 每确认一个稳定的二开套路，就在 `05-customization/` 固化成工作流文档。
- 每做一次较大改动，就在 `06-decisions/` 记录设计决策和取舍。
- 每次文档引用代码，都尽量写出具体路径，例如 `main/application.cc`。
