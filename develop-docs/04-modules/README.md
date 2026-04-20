# 模块文档

## 如果你是软件开发者，先这样理解

- 这一组模块文档默认优先回答“模块在系统里扮演什么角色、和谁协作、边界在哪里”，再进入硬件或线程细节。
- 推荐阅读方式不是从自己最熟的语法下手，而是先挑总控、协议、显示、板级这些角色明确的模块建立整体心智模型。
- 只要先看懂职责分层，你即使没有嵌入式经验，也能较顺地把后面的外设和并发细节补起来。

这里按“一个模块一篇文档”沉淀实现细节。

建议优先补：

- `application.md`
- `audio-pipeline.md`
- `protocol-layer.md`
- `board-framework.md`

当前已完成：

- [application.md](./application.md): `Application` 总控模块深度拆解。
- [audio-pipeline.md](./audio-pipeline.md): 音频链路、任务模型、唤醒词和 AEC/VAD 深度拆解。
- [protocol-layer.md](./protocol-layer.md): 协议抽象、握手、消息语义和传输差异。
- [display-system.md](./display-system.md): 显示抽象、LVGL/OLED/LCD/Emote 分层、状态栏与资源主题链路。
- [board-framework.md](./board-framework.md): 板级抽象、基类复用和选板构建链路。
- [settings-and-activation.md](./settings-and-activation.md): `Settings`、`Ota`、激活和协议配置落盘链路。
