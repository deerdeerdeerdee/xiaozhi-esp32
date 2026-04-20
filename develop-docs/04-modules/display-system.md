---
title: 显示系统深度拆解
status: active
summary: 解释 Display 抽象、LvglDisplay/OledDisplay/LcdDisplay/EmoteDisplay 的分层关系，以及状态栏、消息、情绪、主题和资源如何贯穿运行时。
keywords: [display, lvgl, oled, lcd, emote, theme, assets, ui]
source_files: [main/display/display.h, main/display/display.cc, main/display/lvgl_display/lvgl_display.h, main/display/lvgl_display/lvgl_display.cc, main/display/oled_display.h, main/display/oled_display.cc, main/display/lcd_display.h, main/display/lcd_display.cc, main/display/emote_display.h, main/display/emote_display.cc, main/display/lvgl_display/lvgl_theme.h, main/display/lvgl_display/lvgl_theme.cc, main/assets.cc]
updated: 2026-04-18
---

# 显示系统深度拆解

## 如果你是软件开发者，先这样理解

- 显示层可以先理解成设备端的 view/render 层，负责把运行时状态投影成用户可见的界面反馈。
- `LvglDisplay` 更像共享 UI 框架层，`OledDisplay`、`LcdDisplay`、`EmoteDisplay` 像不同渲染实现或不同界面路线。
- 阅读这篇时先看“系统状态如何映射到 UI”，不要一开始就陷入面板驱动或图片格式细节。

## 核心结论

- 显示层不是单纯的“画屏幕”，而是整个设备运行时状态的主要可视化出口，几乎所有关键状态切换最后都会反映到 `Display` 接口。
- `Display` 只是稳定抽象；真正有行为的是它下面的两条实现路线：`LVGL` 路线和 `Emote` 路线。
- `LvglDisplay` 负责统一状态栏、通知、低电量提示、锁与电源管理；`OledDisplay` 和 `LcdDisplay` 只是在它上面做不同尺寸和不同 UI 组织方式。
- `LcdDisplay` 内部其实有两种 UI 风格分支，取决于编译配置；消息区、底栏、图片预览、表情/GIF 的行为并不是唯一实现。
- 主题、字体、表情和背景图并不是写死在显示代码里，而是由 `Assets::Apply()` 注入到 `LvglTheme`，再通过 `display->SetTheme(...)` 刷到当前 UI。

## 关键文件

- `main/display/display.h` / `display.cc`: 显示抽象基类与默认空实现。
- `main/display/lvgl_display/lvgl_display.h` / `.cc`: LVGL 路线的公共行为。
- `main/display/oled_display.h` / `.cc`: 单色 OLED 的 UI 实现。
- `main/display/lcd_display.h` / `.cc`: 彩屏 LCD 的 UI 实现。
- `main/display/emote_display.h` / `.cc`: `esp_emote_expression` 路线的实现。
- `main/display/lvgl_display/lvgl_theme.h` / `.cc`: 主题、字体、表情集合、背景图模型。
- `main/assets.cc`: 资源分区加载、主题刷新、表情集和背景图注入。

## 显示层在系统中的位置

从运行时看，显示层位于 `Application` 的正下方：

```text
Application
  -> Board::GetDisplay()
  -> Display::SetStatus / SetEmotion / SetChatMessage / ShowNotification
  -> 具体显示实现
     -> LVGL or Emote
     -> Panel IO / LCD / OLED
```

这意味着：

- `Application` 决定什么时候显示什么
- `Display` 决定这些状态如何投影到屏幕

显示层不负责业务决策，但几乎承接了所有业务结果的视觉表现。

## 顶层抽象：`Display`

`Display` 提供的核心接口很少，但都非常关键：

- `SetStatus(...)`
- `ShowNotification(...)`
- `SetEmotion(...)`
- `SetChatMessage(...)`
- `ClearChatMessages()`
- `SetTheme(...)`
- `UpdateStatusBar(...)`
- `SetPowerSaveMode(...)`
- `SetupUI()`

### 这个抽象的意义

它让 `Application` 不关心：

- 当前是 OLED 还是 LCD
- 是否使用 LVGL
- 是否使用 `EmoteDisplay`
- UI 是聊天气泡风格还是单行字幕风格

它只关心：

- 设备当前在听、说、报错、升级还是待机

## `SetupUI()` 的生命周期很重要

这里有一个容易踩坑的点：

- 显示对象通常在板级构造函数里就创建了
- 但 `SetupUI()` 是在 `Application::Initialize()` 里统一调用的

所以对象“已经存在”不代表 UI “已经可用”。

这也是为什么 `LvglDisplay::SetStatus()`、`ShowNotification()`、`LcdDisplay::SetChatMessage()`、`SetEmotion()` 等函数里都显式检查：

- `setup_ui_called_`

并在未初始化时打印：

- message will be lost

### 这条规则对二开非常重要

如果你在板级构造函数里过早调用：

- `GetDisplay()->SetStatus(...)`
- `GetDisplay()->SetEmotion(...)`

它很可能只是日志输出，不会真正显示出来。

## 公共 LVGL 层：`LvglDisplay`

`LvglDisplay` 是所有 LVGL 风格显示的公共基类，主要负责四类事情。

### 1. 锁和线程安全约束

`DisplayLockGuard` 会调用 `Lock()` / `Unlock()`，而 `LvglDisplay` 的具体子类通常最终走：

- `lvgl_port_lock(timeout_ms)`
- `lvgl_port_unlock()`

这说明：

- LVGL 对象更新不是随便乱调的
- 当前实现已经在显示层内部做了最基本的串行保护

### 2. 通知与状态栏

`LvglDisplay` 统一维护：

- `status_label_`
- `notification_label_`
- `network_label_`
- `mute_label_`
- `battery_label_`
- `low_battery_popup_`

并提供：

- `SetStatus(...)`
- `ShowNotification(...)`
- `UpdateStatusBar(...)`

### 3. 电源管理

构造函数里会创建：

- `esp_pm_lock`

用于状态栏更新时临时提升 APB 频率相关锁，避免显示更新和系统省电策略冲突。

### 4. 快照能力

`SnapshotToJpeg(...)` 基于 `lv_snapshot_take(...)` 抓当前 screen，再转成 JPEG。

这也是 `McpServer` 里：

- `self.screen.snapshot`

能工作的基础。

## `UpdateStatusBar()` 真正干了什么

这是显示层最像“运行时面板”的地方。它会更新：

### 静音图标

通过 `codec->output_volume()` 判断是否静音，并切换 `mute_label_`。

### 时钟

在 `idle` 状态下，如果距离上次状态更新时间超过 10 秒，就尝试把状态栏替换成当前时间。

### 电池

通过 `board.GetBatteryLevel(...)` 更新：

- 电池图标
- 低电量弹窗
- 低电量提示音

### 网络图标

通过 `board.GetNetworkStateIcon()` 更新网络状态，但不是每次 tick 都刷新，而是周期性更新，且会避开某些不合适的运行状态。

这一层说明：

- 显示层本身也会主动读一点板级状态
- 它不只是被动接收 `Application` 的文本

## `OledDisplay` 路线

`OledDisplay` 继承 `LvglDisplay`，但它的主题和布局相对克制。

### 初始化特点

- 使用 `lvgl_port_add_disp(...)`
- `monochrome = true`
- 默认只注册 `dark` 主题

### 两种布局

根据高度不同，会走：

- `SetupUI_128x64()`
- `SetupUI_128x32()`

这说明 OLED 不是一套自适应布局，而是至少有两套固定结构。

### 视觉模型

它的特点更偏“信息面板”：

- 顶栏/状态栏
- 情绪图标
- 简短消息滚动

非常适合小屏、低分辨率设备。

## `LcdDisplay` 路线

`LcdDisplay` 是显示系统里最复杂的一层。

### 它其实封装了三种硬件接入方式

- `SpiLcdDisplay`
- `RgbLcdDisplay`
- `MipiLcdDisplay`

它们共享同一套 UI 行为，但 LVGL port 的初始化参数不同。

### 它比 OLED 多出的能力

- 聊天气泡或字幕区
- 预览图片
- Emoji/GIF 动画
- 背景图
- 主题切换

### 主题初始化

`InitializeLcdThemes()` 默认先注册：

- `light`
- `dark`

这两套主题包含：

- 背景色
- 文本色
- 用户/助手/系统消息气泡色
- 边框色
- 低电量提示色
- 字体

然后再从 `Settings("display")` 读当前主题名。

这意味着：

- 彩屏默认就支持主题切换
- 主题不是只存在于资源分区里，本地代码先提供了基线

## `LcdDisplay` 的两种 UI 风格

### 1. WeChat 风格

启用 `CONFIG_USE_WECHAT_MESSAGE_STYLE` 时，UI 更像聊天窗口：

- 顶栏状态
- 中间消息流
- 不同角色不同对齐和气泡颜色
- `system` 消息居中
- `user` 消息右对齐
- `assistant` 消息左对齐

`SetChatMessage(...)` 在这个模式下不是“替换一条字幕”，而是“追加一条消息对象”。

它还额外处理了：

- 最多消息数限制
- 系统消息折叠
- 自动滚动到最新消息

### 2. 非 WeChat 风格

关闭 `CONFIG_USE_WECHAT_MESSAGE_STYLE` 时，更像：

- 中间表情区
- 顶栏状态
- 底部单行或多行字幕

这时 `SetChatMessage(...)` 更接近“更新当前字幕文本”。

### 3. 多行字幕开关

`CONFIG_USE_MULTILINE_CHAT_MESSAGE` 会影响底栏高度和文本换行策略。

所以彩屏 UI 并不是单一固定实现，而是至少有：

- 聊天气泡风格
- 单行/多行字幕风格

## 消息、表情和图片在 LCD 里怎么表现

### 消息

在 WeChat 风格下：

- `SetChatMessage(role, content)` 会创建新的消息气泡
- 按角色设置颜色和对齐
- 系统消息会做折叠

在非 WeChat 风格下：

- 只是更新 `chat_message_label_`
- 根据内容是否为空决定是否隐藏 `bottom_bar_`

### 表情

`SetEmotion(...)` 会先看当前主题是否有对应 emoji 资源：

1. 如果能从 `emoji_collection` 找到图片，就显示图片
2. 如果是 GIF，就走 `LvglGif`
3. 如果没有图片资源，再回退到 `font_awesome_get_utf8(...)`

这说明：

- 表情不是固定图标
- 它支持资源化替换

### 图片预览

`SetPreviewImage(...)` 用于显示中间层预览图：

- 有图时隐藏表情区
- 无图时恢复表情区/GIF
- 自动启动一个定时器，几秒后恢复默认状态

这也是一些拍照、视觉解释或图片预览能力的基础。

## `EmoteDisplay` 路线

如果启用了 `CONFIG_USE_EMOTE_MESSAGE_STYLE`，就不走 LVGL，而走 `EmoteDisplay`。

### 这条路线的特点

- 不定义 `HAVE_LVGL`
- 基于 `esp_emote_expression`
- 更偏动画/表情驱动显示

### 它实现的接口更轻

虽然仍实现了 `Display`，但很多函数只是转发到 emote 事件：

- `SetEmotion(...)`
- `SetStatus(...)`
- `SetChatMessage(...)`
- `ShowNotification(...)`

其核心不在复杂布局，而在：

- `emote_set_anim_emoji(...)`
- `emote_set_event_msg(...)`

### 适用场景

更适合：

- 表情主导型设备
- 预定义状态动画
- 不强调自由排版聊天窗口的设备

## 板级代码如何接显示对象

板级代码通常自己决定创建哪种 `Display`：

- OLED 板创建 `OledDisplay`
- 彩屏板创建 `SpiLcdDisplay` / `RgbLcdDisplay` / `MipiLcdDisplay`
- 某些板在编译开关下创建 `EmoteDisplay`

这意味着显示系统的选择主要发生在：

- 板级初始化
- 编译配置

而不是运行时动态切换。

## 资源和主题如何注入显示层

这部分是显示层最容易被忽略、但对二开最重要的地方。

### `Assets::Apply()` 在 LVGL 路线里会做什么

`Assets::LvglStrategy::Apply()` 会从资源分区解析：

- `text_font`
- `emoji_collection`
- `skin.light`
- `skin.dark`
- `hide_subtitle`

然后把这些内容写入：

- `LvglTheme`
- `EmojiCollection`
- 背景图

最后如果 `refresh_display_theme = true`，会：

1. 取当前 `display->GetTheme()`
2. 再调用一次 `display->SetTheme(current_theme)`

这一步很关键，它等于把“内存里的主题模型”重新刷到当前屏幕对象。

### `SetTheme(...)` 不只是保存设置

`Display::SetTheme(...)` 会把主题名写进 `Settings("display")`。

而 `LcdDisplay::SetTheme(...)` / `OledDisplay::SetTheme(...)` 还会真正把：

- 文本色
- 背景
- 图标
- 气泡颜色
- 背景图

应用到现有 UI 对象上。

### Emote 路线的资源挂载

`Assets::EmoteStrategy` 不走 `LvglTheme`，而是：

- `emote_mount_assets(...)`
- `emote_load_assets(...)`

也就是说：

- LVGL 路线偏“把资源注入主题模型”
- Emote 路线偏“把资源挂进 emote 引擎”

## 对二次开发最有价值的修改点

### 适合改显示层的场景

- 新的 UI 风格
- 新的主题字段
- 背景图和表情资源展示方式
- 状态栏信息显示策略
- 图片预览、字幕显示、消息样式

### 不适合直接改显示层的场景

- 什么时候进入 listening/speaking
- 协议握手和网络重连
- 板级引脚与总线初始化策略

这些仍应留在：

- `Application`
- `Protocol`
- `Board`

## 风险点与待确认

- 很多显示更新函数在 `SetupUI()` 前调用会直接丢消息，板级代码里要特别注意初始化顺序。
- `LcdDisplay` 内部有多套编译期 UI 分支，后续做主题或消息改造时要先确认当前板型走的是哪一条。
- `EmoteDisplay` 和 `LVGL` 两条路线共享 `Display` 抽象，但可定制能力并不对等，后续写 UI/资源定制文档时需要分开讲。
- 主题和资源目前主要在 `Assets::Apply()` 时刷新；如果后续需要运行时热切主题，可能还要补更明确的刷新流程。

## 一句话总结

显示系统是这个项目把“设备状态、对话内容、表情资源和主题皮肤”统一投影到屏幕上的一层，而 `Display` 抽象只是入口，真正的复杂度都藏在 `LvglDisplay`、`LcdDisplay`、`OledDisplay` 和 `EmoteDisplay` 的分层与资源注入路径里。
