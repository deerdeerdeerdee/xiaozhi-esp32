---
title: 文档写作规范
status: active
summary: 统一 develop-docs 的命名、结构、元信息和交叉引用方式，兼顾人读和 agent 检索。
keywords: [docs, rules, metadata, indexing, template]
source_files: [develop-docs/]
updated: 2026-04-18
---

# 文档写作规范

## 默认读者画像

- `develop-docs/` 的默认读者，不假设有嵌入式开发背景。
- 优先按“有软件开发经验，但不熟 ESP-IDF / GPIO / I2C / I2S / LCD / FreeRTOS”的读者来写，尤其要照顾 `Java Web`、后端或全栈背景的理解路径。
- 写文档时，先回答“这个模块在系统里相当于什么、职责边界是什么”，再进入硬件、线程、驱动和寄存器细节。
- 如果一个术语更容易用软件系统概念类比，就先给类比，再给原始术语。

## 文件命名

- 目录名: `数字前缀 + 主题`，例如 `04-modules`
- 文件名: 小写 `kebab-case`，例如 `audio-pipeline.md`
- 一个文件只讨论一个清晰主题

## 元信息

每篇文档开头都使用 YAML 头：

```yaml
---
title: 文档标题
status: seed | active | deprecated
summary: 一句话摘要
keywords: [keyword1, keyword2]
source_files: [main/application.cc, main/ota.cc]
updated: 2026-04-16
---
```

## 推荐正文结构

```text
# 标题
## 如果你是软件开发者，先这样理解
## 核心结论
## 关键文件
## 调用链 / 数据流
## 修改点 / 扩展点
## 待确认
```

不是所有小节都必须有，但顺序尽量稳定。

其中 `## 如果你是软件开发者，先这样理解` 建议至少回答下面 2 到 4 件事：

- 这个主题在系统里更像什么
- 可以类比到哪些常见软件概念
- 阅读这篇文档时应该先抓什么，再补什么
- 哪些嵌入式细节现在可以先略过

## 写作要求

- 尽量先讲角色和边界，再讲实现细节。
- 不要默认读者已经理解 `Board`、`Protocol`、`AFE`、`AEC`、`LVGL`、`sdkconfig` 这类术语。
- 首次出现高门槛术语时，优先补一句“可以先把它理解成什么”。
- 如果某篇文档主要服务后续实现，也要先给非嵌入式开发者一个“为什么这篇值得看”的入口。

## 引用规则

- 优先引用具体文件路径，不要只写“某个模块”。
- 结论要尽量附带证据来源。
- 涉及猜测时，明确写进 `待确认`。

## 交叉链接

- 新文档必须补到 `00-index.md`
- 文档之间尽量用相对路径互链
- 如果一个主题同时属于架构和模块，主文档放在 `02-architecture/`
