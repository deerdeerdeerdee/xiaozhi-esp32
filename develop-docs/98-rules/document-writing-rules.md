---
title: 文档写作规范
status: active
summary: 统一 develop-docs 的命名、结构、元信息和交叉引用方式，兼顾人读和 agent 检索。
keywords: [docs, rules, metadata, indexing, template]
source_files: [develop-docs/]
updated: 2026-04-16
---

# 文档写作规范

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
## 核心结论
## 关键文件
## 调用链 / 数据流
## 修改点 / 扩展点
## 待确认
```

不是所有小节都必须有，但顺序尽量稳定。

## 引用规则

- 优先引用具体文件路径，不要只写“某个模块”。
- 结论要尽量附带证据来源。
- 涉及猜测时，明确写进 `待确认`。

## 交叉链接

- 新文档必须补到 `00-index.md`
- 文档之间尽量用相对路径互链
- 如果一个主题同时属于架构和模块，主文档放在 `02-architecture/`
