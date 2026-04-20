---
title: 资源分区与 UI 定制
status: active
summary: 解释 assets 分区的构建、下载、应用与显示链路，重点说明字体、表情、主题皮肤、背景图和字幕开关的定制方式，以及无硬件阶段能先做什么。
keywords: [assets, ui, theme, emoji, font, background, hide-subtitle, lvgl, emote]
source_files: [main/assets.h, main/assets.cc, main/application.cc, main/mcp_server.cc, main/display/lvgl_display/lvgl_theme.h, main/display/lvgl_display/lvgl_image.h, main/display/lvgl_display/emoji_collection.h, main/display/lcd_display.h, main/display/lcd_display.cc, main/audio/wake_words/custom_wake_word.cc, main/boards/esp-hi/emoji_display.cc, main/CMakeLists.txt, scripts/build_default_assets.py, scripts/spiffs_assets/build.py]
updated: 2026-04-18
---

# 资源分区与 UI 定制

## 如果你是软件开发者，先这样理解

- `assets.bin` 可以先类比成一个静态资源包，`index.json` 则像资源 manifest，运行时再把这些资源应用到当前主题和界面上。
- 这篇文档讲的不是单纯“改 UI 代码”，而是“资源声明 -> 打包 -> 下载/加载 -> 运行时应用”的完整链路。
- 如果你做过前端静态资源管理或主题系统，这篇会很好理解。

## 核心结论

- 这个项目里的“UI 定制”本质上不是只改 `lcd_display.cc`，而是同时涉及 `assets.bin` 的构建、`index.json` 的字段设计，以及运行时 `Assets::Apply()` 如何把资源注入显示系统。
- `assets` 分区不只是放图片，它还能携带字体、表情、背景图、语音模型、额外文件，甚至自定义唤醒词配置。
- `LVGL` 路线和 `Emote` 路线都使用 `assets` 分区，但定制方式不同。
- 真正和 UI 直接相关、最值得优先掌握的字段是：
  - `text_font`
  - `emoji_collection`
  - `skin.light`
  - `skin.dark`
  - `hide_subtitle`
- 一个很关键的实现事实是：运行时代码支持 `skin` 和 `hide_subtitle`，但默认的 `scripts/build_default_assets.py` 并不会自动生成这两个字段；如果你要做完整主题定制，必须把 `index.json` 生成策略一起纳入二开方案。

## 关键文件

- `main/assets.h` / `main/assets.cc`: 资源分区发现、内存映射、解析、应用和下载更新。
- `main/application.cc`: 资源应用时机，尤其是 `CheckAssetsVersion()`。
- `main/mcp_server.cc`: `self.assets.set_download_url` 工具入口。
- `main/display/lvgl_display/lvgl_theme.h`: 主题模型，包含颜色、字体、表情集合、背景图。
- `main/display/lvgl_display/lvgl_image.h`: `LvglRawImage` 与 `LvglCBinImage` 的差异。
- `main/display/lcd_display.h` / `.cc`: 主题刷到当前 UI 对象的方式，以及 `hide_subtitle` 的实际表现。
- `scripts/build_default_assets.py`: 默认资源包构建流程。
- `scripts/spiffs_assets/build.py`: 更偏“板级资源包”的打包脚本，支持 `layout`、`icon_collection`、`.eaf` 等字段。

## 先建立正确心智模型

资源链路可以先粗看成下面这条：

```text
main/CMakeLists.txt
  -> DEFAULT_EMOJI_COLLECTION / BUILTIN_TEXT_FONT / DEFAULT_ASSETS_EXTRA_FILES
  -> scripts/build_default_assets.py
  -> 生成 assets.bin 和 index.json
  -> 烧进 assets 分区
  -> Application::CheckAssetsVersion()
  -> Assets::Apply()
  -> LvglTheme / Emote 引擎
  -> Display::SetTheme() / SetEmotion()
```

如果你以后要改字体、表情、背景、皮肤，真正要同时看的是：

1. 构建时资源怎么进包
2. 运行时哪些字段会被解析
3. 显示层最终怎么把这些字段刷到屏幕对象

## assets 分区里到底装了什么

从 `assets.cc` 和脚本可以确认，这个分区至少能承载下面几类内容。

### 1. `srmodels`

这是语音模型包，最终会被 `Assets::LoadSrmodelsFromIndex()` 载入，并交给 `AudioService`。

它和 UI 没直接关系，但说明 `assets` 不是单纯的静态皮肤包。

### 2. `text_font`

这是给 `LvglTheme` 注入文本字体的入口。

加载后会同时写入：

- `light_theme->set_text_font(...)`
- `dark_theme->set_text_font(...)`

### 3. `emoji_collection`

这是 UI 表情资源入口。

在 `LVGL` 路线下，它会被转成 `EmojiCollection`，之后 `LcdDisplay::SetEmotion()` 会按 emotion 名称查找。

### 4. `skin`

运行时代码目前只识别：

- `skin.light`
- `skin.dark`

每个 skin 里当前会读：

- `text_color`
- `background_color`
- `background_image`

### 5. `hide_subtitle`

这是一个布尔开关，运行时会尝试转发给 `LcdDisplay::SetHideSubtitle(...)`。

### 6. `extra_files`

默认构建脚本会把它们打包进分区，但不会自动应用。

这类资源适合给：

- 板级私有显示逻辑
- 自定义播放器
- 你自己新增的业务模块

通过 `Assets::GetAssetData(name, ptr, size)` 自行读取。

### 7. `multinet_model`

这个字段会被 `CustomWakeWord` 读取，用于自定义唤醒词。

这进一步说明：资源分区既是“皮肤入口”，也是“部分可热更新配置入口”。

## 默认资源包是怎么构建出来的

## CMake 入口

`main/CMakeLists.txt` 会为不同板型设置：

- `BUILTIN_TEXT_FONT`
- `DEFAULT_EMOJI_COLLECTION`
- `DEFAULT_ASSETS_EXTRA_FILES`

然后统一调用 `build_default_assets_bin()`，再转到：

- `scripts/build_default_assets.py`

## 默认脚本会做什么

`scripts/build_default_assets.py` 会：

1. 从 `sdkconfig` 推导要打包的语音模型
2. 根据 `BUILTIN_TEXT_FONT` 推导真实字体文件
3. 根据 `DEFAULT_EMOJI_COLLECTION` 找到表情目录
4. 可选复制 `extra_files`
5. 生成一个基础版 `index.json`
6. 再把所有文件打包成 `assets.bin`

它自动生成的 `index.json` 重点字段只有：

- `version`
- `srmodels`
- `text_font`
- `emoji_collection`
- `extra_files`
- `multinet_model`

### 这里有一个非常重要的限制

默认脚本不会生成：

- `skin`
- `hide_subtitle`

也就是说，如果你只改默认构建脚本的参数，通常只能做到：

- 换字体
- 换表情集
- 带上额外文件

但还不能完整表达：

- 深浅色主题颜色
- 背景图
- 是否隐藏字幕

如果后面要做这类定制，你要么：

1. 修改 `scripts/build_default_assets.py`
2. 要么在打包前后自己补写 `index.json`
3. 要么另起一条私有资源打包流程

## 资源包的二次打包路径不止一条

除了默认脚本，还有：

- `scripts/spiffs_assets/build.py`

这条脚本更偏板级资源，支持：

- `icon_collection`
- `layout`
- 带 `eaf` 属性的表情项

它更适合：

- 做厂商私有表情资源包
- 做特定板型布局资源
- 做非通用 UI 资源

但也要注意：

- `assets.cc` 的 `LVGL` 默认应用逻辑并不会自动消费 `icon_collection` 和 `layout`
- 这些字段通常要配合板级私有显示代码一起使用

## 运行时什么时候应用资源

从 `Application::Initialize()` 和 `CheckAssetsVersion()` 可以梳理出资源生效时机：

```text
Application::Initialize()
  -> display->SetupUI()
  -> 启动网络
  -> 激活任务 ActivationTask()
     -> CheckAssetsVersion()
        -> 如有 download_url 则先下载新 assets.bin
        -> assets.Apply()
```

这说明几个事实：

- UI 对象会先被创建
- 资源通常在激活阶段才真正应用
- 所以主题、字体、表情的最终表现，并不是板级构造时就已经固定死的

### 资源更新入口

如果设备支持 `assets` 分区，`McpServer` 会暴露：

- `self.assets.set_download_url`

它做的事很简单：

- 把下载地址写入 `Settings("assets")`

下次激活流程走到 `CheckAssetsVersion()` 时，会：

1. 读取 `download_url`
2. 下载新的 `assets.bin`
3. 擦写 `assets` 分区
4. 再执行 `assets.Apply()`

这意味着资源是支持“脱离固件主二进制单独更新”的。

## `Assets::Apply()` 在 LVGL 路线里到底做了什么

这一段是 UI 定制最核心的代码。

## 1. 解析 `index.json`

先拿到：

- `index.json`

然后检查：

- `version`

如果版本号大于 1，当前固件直接拒绝应用。

## 2. 注入文本字体

如果有 `text_font`，就会创建 `LvglCBinFont`，并写回：

- `light` 主题
- `dark` 主题

这意味着字体切换目前是“同时替换所有主题的文本字体”，而不是每个主题独立一套。

## 3. 注入表情集合

如果有 `emoji_collection`，就会新建一个 `EmojiCollection`，按名字绑定到图像对象。

之后 `LcdDisplay::SetEmotion("happy")` 这类调用就会优先查这个集合。

### 表情查找的回退逻辑

`LcdDisplay::SetEmotion()` 的优先级是：

1. 先查 `emoji_collection`
2. 查不到再回退到 `font_awesome_get_utf8(...)`

这说明：

- 你可以用资源包覆盖默认表情
- 但名字必须和运行时 emotion 名称对得上

## 4. 注入 `skin.light` / `skin.dark`

运行时代码只会更新这几项：

- `text_color`
- `background_color`
- `background_image`

并把它们写回到当前主题模型里。

## 5. 刷新当前显示主题

如果 `refresh_display_theme = true`，会执行：

1. `display->GetTheme()`
2. `display->SetTheme(current_theme)`

这一步非常关键。

因为前面只是把新资源写进了内存里的 `LvglTheme` 对象，真正让屏幕立刻更新，还得靠这次“重新刷主题”。

## 6. 处理 `hide_subtitle`

最后会尝试把这个布尔值转给：

- `LcdDisplay::SetHideSubtitle(...)`

它的效果是直接控制底部字幕栏显隐。

## `LcdDisplay` 里真正会被 UI 感知到什么

单看 `assets.cc` 还不够，最终要落到 `lcd_display.cc`。

## 1. `SetTheme(...)`

这一层会把主题模型真正刷到当前对象：

- 文本字体
- 图标字体
- 顶栏颜色
- 背景色或背景图
- 聊天气泡颜色
- 边框颜色
- 低电量弹窗颜色

所以如果你改的是主题视觉效果，最终要验证的是这里有没有把新字段真正用起来。

## 2. `SetEmotion(...)`

这层会根据当前 emotion：

- 优先显示自定义表情资源
- GIF 则走 `LvglGif`
- 如果没有图，再退回内置图标字体

这也是为什么“替换表情包”通常是最值得优先做的 UI 二开入口。

## 3. `SetHideSubtitle(...)`

这层控制的是：

- `bottom_bar_`

也就是非 WeChat 风格 UI 里的底部字幕栏。

### 这个字段的边界要特别注意

`hide_subtitle` 当前只对 `LcdDisplay` 这条字幕栏路径有效。

它不是全局“所有消息都隐藏”的总开关，也不是 WeChat 风格消息流的总开关。

## 资源格式上的几个关键差异

这是后面最容易踩坑的地方。

## 1. 表情图片和背景图不是同一种加载路径

表情资源在 `LVGL` 路线下走的是：

- `LvglRawImage(ptr, size)`

背景图走的是：

- `LvglCBinImage(ptr)`

这意味着：

- 表情资源更像“原始图片文件直读”
- 背景图更像“已经转成 CBin/LVGL 专用格式的资源”

### 结论

不要想当然地把一个普通 PNG 直接写进 `skin.light.background_image` 就期待它能工作。

从当前代码看，背景图更应该是预先转换好的 CBin 图像资源。

## 2. 资源名长度不是无限制

打包脚本里 `mmap_assets_table.asset_name` 固定为 32 字节。

也就是说资源文件名和索引名不要取得太长。

## 3. 资源包里每个文件都会带 `0x5A5A` 前缀

运行时 `GetAssetData()` 会检查这个魔数。

所以不要手工随便拼一个文件就往分区里写，应该走项目已有的打包脚本。

## LVGL 路线和 Emote 路线的差异

## LVGL 路线

特点是：

- 资源通过 `Assets::Apply()` 注入 `LvglTheme`
- 再由 `Display::SetTheme()` 刷到当前 UI
- 可定制点集中在字体、表情、背景、颜色

如果你后面想做：

- 主题皮肤
- 表情包
- 字幕开关
- 背景图

优先看 `LVGL` 路线。

## Emote 路线

特点是：

- `Assets::EmoteStrategy` 不是改 `LvglTheme`
- 而是 `emote_mount_assets(...)` 和 `emote_load_assets(...)`

这类路线更偏：

- 动画驱动
- 预定义资源驱动
- `esp_emote_expression` 资源格式

它的定制自由度不等于 `LVGL` 主题系统，思路也不一样。

### 一个实际例子

`main/boards/esp-hi/emoji_display.cc` 就是通过：

- `Assets::GetAssetData(...)`

直接拿 `.aaf` 动画资源来驱动播放。

这类资源不是 `LvglTheme` 自动消费的，而是板级代码自己消费。

## 哪些事现在就能做，哪些必须等硬件

## 现在就能做

- 梳理目标板到底走 `LVGL` 还是 `Emote`
- 选好默认字体和默认表情集
- 设计你自己的 emotion 名称映射
- 设计 `index.json` 的完整字段
- 决定是否需要补 `skin` / `hide_subtitle`
- 准备背景图和表情资源
- 设计额外资源文件如何由板级代码读取
- 如有需要，先改造 `scripts/build_default_assets.py`

## 必须等硬件

- 背景图是否拖慢显示刷新
- GIF 占用是否过高
- 不同字号在真实屏幕上的可读性
- 字幕隐藏后交互是否仍然合理
- 不同屏幕尺寸上的边距和裁切问题

所以无硬件阶段最合理的目标不是“验证效果像不像”，而是先把：

- 资源结构
- 构建脚本
- 主题字段
- emotion 命名

这几件最难返工的事情先定下来。

## 推荐的落地顺序

如果后面我们要正式做资源/UI 二开，我建议按这个顺序推进：

1. 先确认目标板走的是 `LVGL` 还是 `Emote`
2. 盘点当前板型在 `main/CMakeLists.txt` 里默认用的字体和 emoji 集
3. 决定要不要继续沿用 `light/dark` 两主题模型
4. 补一个私有的 `index.json` 生成策略，至少支持 `skin` 和 `hide_subtitle`
5. 再准备背景图、表情、额外资源文件
6. 最后才进入具体屏幕上的视觉微调

## 最容易踩的坑

- 以为改了资源文件就够了，但 `index.json` 里没有对应字段，运行时根本不会应用。
- 以为默认打包脚本支持完整主题字段，实际上默认只覆盖了字体、表情、模型和额外文件。
- 把普通图片直接拿来做 `background_image`，但当前代码路径要求的是 `LvglCBinImage` 可读资源。
- 误以为 `hide_subtitle` 会影响所有消息展示，实际上它主要影响 `LcdDisplay` 的字幕栏。
- 忽略 emotion 名称映射，导致资源包里明明有图，但运行时一直查不到。
- 把 `extra_files` 当成自动生效资源；实际上它们只是被打包进分区，还需要你的代码主动读取。
- 把 `layout`、`icon_collection` 这样的板级字段当成通用字段；默认 `Assets::Apply()` 并不会自动消费它们。

## 一句话总结

这个项目里的资源/UI 定制，本质上是“构建时定义资源包结构，运行时由 `Assets::Apply()` 把资源注入显示系统”，而不是单纯改几行显示代码；真正稳定的二开入口是同时掌握 `assets.bin`、`index.json`、`LvglTheme` 和 `LcdDisplay` 这四层之间的关系。
