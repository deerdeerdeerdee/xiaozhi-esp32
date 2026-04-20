---
title: Assets Index.json 扩展工作流
status: active
summary: 面向后续二次开发，说明如何在不破坏现有资源打包链路的前提下，为 assets.bin 增加 skin、hide_subtitle、背景图等完整 UI 字段，并给出推荐的目录结构、脚本扩展方向和无硬件验证方法。
keywords: [assets, index-json, workflow, skin, hide-subtitle, background-image, build-default-assets, spiffs-assets]
source_files: [main/assets.cc, main/display/lvgl_display/lvgl_image.cc, main/display/lcd_display.cc, main/CMakeLists.txt, scripts/build_default_assets.py, scripts/spiffs_assets/build.py, scripts/spiffs_assets/spiffs_assets_gen.py, scripts/Image_Converter/README.md]
updated: 2026-04-18
---

# Assets Index.json 扩展工作流

## 如果你是软件开发者，先这样理解

- 这篇文档本质上是在设计一条“资源 manifest -> 构建产物 -> 运行时消费”的资产编译链路，和前端 asset pipeline 很像。
- 私有 manifest 可以先看成源配置，最终生成的 `index.json` 则是给运行时消费的编译产物。
- 阅读时先关注 source of truth 放在哪里、由谁生成、谁来消费，而不是先纠结图片转换细节。

## 核心结论

- 当前固件运行时已经支持 `skin`、`hide_subtitle`、`background_image` 这类 UI 字段，但默认资源构建脚本还没有把它们纳入标准输出。
- 如果我们后面真的要做“可长期维护的 UI 二开”，最合适的做法不是直接改运行时代码，而是先补一层稳定的资源清单和 `index.json` 生成工作流。
- 现阶段最推荐的方案是：
  - 保留 `scripts/build_default_assets.py` 作为主入口
  - 增加一个私有 manifest 或 metadata 文件
  - 由它统一驱动 `index.json` 的生成
  - 背景图优先使用预转换好的 `.bin` 资源，而不是直接让运行时去兼容普通 PNG
- 这样做的好处是：
  - 改动面小
  - 不破坏现有板型默认构建
  - 没有硬件时也能把资源结构和未来落地方案先定清楚

## 这篇文档要解决什么问题

上一篇 [assets-and-ui-customization.md](./assets-and-ui-customization.md) 已经把资源链路解释清楚了，但还差最后一步：

- 如果我们想真正落地一个“可维护的私有 UI 资源包”，应该怎么设计 `index.json` 生成流程？

这个问题必须提前解决，因为它直接决定后面：

- 资源目录怎么组织
- 背景图格式怎么准备
- 脚本改造改到哪一层最合适
- 哪些字段应该放资源清单，哪些不该塞进运行时代码

## 先确认当前链路的真实边界

从源码可以确认当前系统分成两半。

## 运行时已经支持的字段

`main/assets.cc` 在 `LVGL` 路线下已经会消费：

- `text_font`
- `emoji_collection`
- `skin.light.text_color`
- `skin.light.background_color`
- `skin.light.background_image`
- `skin.dark.text_color`
- `skin.dark.background_color`
- `skin.dark.background_image`
- `hide_subtitle`
- `multinet_model`

也就是说，运行时“读字段”的能力已经比默认构建脚本更完整。

## 默认构建脚本当前会输出的字段

`scripts/build_default_assets.py` 当前只会稳定生成：

- `version`
- `srmodels`
- `text_font`
- `emoji_collection`
- `extra_files`
- `multinet_model`

这就是目前最大的错位点：

```text
runtime can read more
build script writes less
```

所以真正要补的，不是“资源解析逻辑”，而是“资源描述生成逻辑”。

## 背景图为什么是这条链路里最关键的坑

这部分单独拿出来，是因为它最容易让后续方案走偏。

## 运行时的要求

`main/assets.cc` 给背景图走的是：

- `LvglCBinImage(ptr)`

而 `LvglCBinImage` 内部调用的是：

- `cbin_img_dsc_create(...)`

这说明背景图当前期望的是：

- LVGL/CBin 可识别的二进制图像资源

而不是普通 PNG 在运行时直接解码。

## 默认脚本的问题

`scripts/build_default_assets.py` 当前用的是简化版 `pack_assets_simple(...)`。

它会：

- 复制文件
- 打包文件

但不会：

- 把 PNG 自动转换成 LVGL 原始 `.bin`

所以如果你只是把：

- `bg.png`

复制进 `assets_dir`

再在 `skin.light.background_image` 里写：

- `bg.png`

从当前实现看，这条路径大概率不成立。

## 仓库里其实已经有更完整的图像转换能力

这一点很关键，说明我们不需要从零设计工具链。

### 现有能力来源

- `scripts/spiffs_assets/spiffs_assets_gen.py`
- `scripts/Image_Converter/LVGLImage.py`

`spiffs_assets_gen.py` 已经支持：

- 复制资源文件
- 识别 `.png` / `.jpg`
- 在开启 `support_raw` 时转成 LVGL 原始 BIN
- 或转成 `.spng` / `.sjpg` / `.sqoi`

这说明：

- “图像转换能力”已经存在
- 问题只是默认主构建链路还没把它接进来

## 我们现在有哪几条实现路线

从二次开发成本和风险看，当前可以分成三条路线。

## 路线 A：最小侵入 manifest 路线

### 做法

- 保留 `scripts/build_default_assets.py`
- 增加一个私有 manifest，例如：
  - `main/boards/<board>/assets/manifest.json`
  - 或 `main/boards/<board>/assets/index.template.json`
- 构建脚本在已有字段基础上，再把 manifest 里的 UI 字段合并进最终 `index.json`
- 背景图要求提前转成 `.bin`

### 优点

- 改动最小
- 对现有板型最安全
- 不需要一开始就重构整个打包链
- 非常适合当前“无硬件但要先把方案定下来”的阶段

### 缺点

- 背景图需要额外预处理
- 多了一层 manifest 维护成本

## 路线 B：把默认资源脚本升级为完整图像构建链

### 做法

- 在 `scripts/build_default_assets.py` 里接入 `spiffs_assets_gen.py` 的 raw image 转换能力
- 允许直接把 `png/jpg` 背景图放进资源目录
- 打包时自动转换并回写最终引用名

### 优点

- 后续资源准备更顺手
- 更接近“产品化资源流水线”

### 缺点

- 改造面明显更大
- 需要处理“输入文件名”和“输出文件名”映射
- 需要更细致验证不同板型已有资源是否受影响

## 路线 C：直接扩运行时代码去兼容 PNG 背景图

### 做法

- 修改 `assets.cc` 或 `LvglImage`，让背景图也像 emoji 一样接受原始图片

### 不推荐原因

- 这会把“构建期格式责任”转嫁到运行时
- 增加显示路径复杂度
- 更容易引入内存和性能问题

这个方向不是不能做，但对我们当前目标不划算。

## 当前最推荐的方案

### 结论

当前阶段优先采用：

- 路线 A

也就是：

- 先补 manifest 和 `index.json` 合并能力
- 背景图先用预转换 `.bin`
- 等后面真的开始做私有产品分支，再考虑是否升级到路线 B

### 为什么这是最适合我们当前目标的

我们的原始目标是：

- 真正熟悉项目
- 后续能动手改、做二次开发
- 当前还没有硬件

在这个前提下，最重要的不是立刻做“最自动化”的脚本，而是：

- 先把资源结构、字段边界、推荐目录和未来改造面固定下来

路线 A 最符合这个阶段性目标。

## 推荐目录结构

如果后面我们要给某个板型做私有 UI 资源，我建议用下面这种结构：

```text
main/boards/<board>/
├─ config.h
├─ config.json
├─ <board>.cc
└─ assets/
   ├─ manifest.json
   ├─ backgrounds/
   │  ├─ light_bg.bin
   │  └─ dark_bg.bin
   ├─ emoji/
   │  ├─ happy.gif
   │  ├─ neutral.png
   │  └─ thinking.png
   └─ extra/
      └─ vendor_notice.json
```

这样分层的意义是：

- `manifest.json` 只负责描述
- `backgrounds/` 放真正被 `skin.*.background_image` 引用的资源
- `emoji/` 放 emotion 资源
- `extra/` 放板级私有额外文件

## 推荐的 manifest 设计

这里不要直接把它设计成运行时唯一格式，而是把它视为：

- 构建期输入

例如：

```json
{
  "hide_subtitle": true,
  "skin": {
    "light": {
      "text_color": "#101418",
      "background_color": "#F5F7FA",
      "background_image": "backgrounds/light_bg.bin"
    },
    "dark": {
      "text_color": "#F4F7FB",
      "background_color": "#111418",
      "background_image": "backgrounds/dark_bg.bin"
    }
  }
}
```

### 为什么只先放这些字段

因为这些字段已经被当前运行时代码消费：

- 风险小
- 价值高
- 不需要马上改固件逻辑

不要一开始就把下面这些也混进去：

- 新的聊天气泡颜色字段
- 新的布局语义字段
- 板级业务配置字段

这些更适合等后面真的要实现时，再单独扩。

## 推荐的最终 index.json 生成策略

最终打包时，建议由脚本把默认字段和 manifest 字段合并成运行时真正使用的 `index.json`。

### 最终结构示例

```json
{
  "version": 1,
  "text_font": "font_puhui_common_20_4.bin",
  "emoji_collection": [
    { "name": "happy", "file": "happy.gif" },
    { "name": "neutral", "file": "neutral.png" },
    { "name": "thinking", "file": "thinking.png" }
  ],
  "extra_files": [
    "vendor_notice.json"
  ],
  "skin": {
    "light": {
      "text_color": "#101418",
      "background_color": "#F5F7FA",
      "background_image": "light_bg.bin"
    },
    "dark": {
      "text_color": "#F4F7FB",
      "background_color": "#111418",
      "background_image": "dark_bg.bin"
    }
  },
  "hide_subtitle": true
}
```

### 一个实现细节要特别注意

`index.json` 里最终引用的文件名，应该是：

- 打包进 `assets_dir` 之后的文件名

而不是原始资源目录里的相对路径。

例如：

- 输入可能是 `backgrounds/light_bg.bin`
- 最终 `index.json` 最稳妥写法应是 `light_bg.bin`

否则后面如果脚本做了平铺复制，运行时就会找不到文件。

## 我建议脚本改造控制在什么范围

为了不破坏当前主链路，我建议脚本改造只做下面三件事。

## 1. 新增 manifest 参数

例如给 `scripts/build_default_assets.py` 增加：

- `--manifest_json`

它只负责读取一份额外描述，不改变已有参数语义。

## 2. 合并生成 index.json

保留现有：

- `srmodels`
- `text_font`
- `emoji_collection`
- `extra_files`
- `multinet_model`

再把 manifest 中允许的字段合并进去：

- `skin`
- `hide_subtitle`

### 这里建议加白名单

不要直接把 manifest 整个原样塞进 `index.json`。

建议只允许：

- `skin`
- `hide_subtitle`

这样更稳，也不容易把构建期私有元数据误带到运行时。

## 3. 背景图先要求预转换

当前阶段建议不要在 `build_default_assets.py` 里直接自动把 PNG 转成 raw BIN。

更稳妥的做法是：

- 背景图先离线转换好
- 再由 manifest 引用 `.bin`

这样脚本改造足够小，也更容易排查问题。

## 如果未来要升级到自动图像转换，应该怎么做

这不是当前第一优先级，但可以先把方向记住。

## 升级目标

让下面这类输入直接成立：

- `backgrounds/light_bg.png`
- `backgrounds/dark_bg.jpg`

打包脚本自动完成：

1. 复制到临时目录
2. 调 `spiffs_assets_gen.py` 的 raw conversion
3. 产出 `.bin`
4. 把 `index.json` 里的 `background_image` 自动改写成新文件名

## 升级时最需要小心的点

- 原文件名和目标文件名映射
- 是否只对背景图做 raw conversion，而不是误处理所有 PNG
- 现有 emoji PNG 是否应该继续保留原图路径

### 一个关键判断

背景图和 emoji 不应该默认共用同一套转换策略。

因为当前运行时就是两条不同路径：

- emoji: `LvglRawImage`
- background: `LvglCBinImage`

如果后面做自动化转换，也应该继续按资源类别分开处理。

## 没有硬件时现在就能做的准备

这部分和我们的初始目标直接相关。

## 现在就能完成

1. 为目标板设计 `assets/manifest.json`
2. 约定 emotion 名称集合
3. 选定 light/dark 两套基础色
4. 准备背景图的目标尺寸和命名规范
5. 设计脚本新增参数和输出结构
6. 写一份“资源打包输入目录规范”

## 现在先不要急着做

- 针对实际屏幕做视觉微调
- 盲目改运行时图片解码逻辑
- 一开始就把默认主构建链彻底重写

## 一条很实用的无硬件验证清单

如果后面开始真正改脚本，我建议用下面这套清单做第一轮纯软件验证：

1. 构建脚本能产出带 `skin` 和 `hide_subtitle` 的 `index.json`
2. `assets.bin` 能正常生成
3. 生成后的文件名不超过 32 字节
4. `background_image` 引用名能在打包目录里实际找到
5. `emoji_collection` 中所有 `file` 都能在打包目录里找到
6. 不带 manifest 时旧板型仍能走原流程

这 6 条不依赖硬件，但足以先把脚本层质量守住。

## 当前最值得记住的设计边界

- `index.json` 是运行时消费格式，不应该和构建期私有 manifest 完全绑定。
- `build_default_assets.py` 当前更像 orchestration 脚本，现阶段最好继续保持这个定位。
- 背景图和 emoji 是两条不同的资源路径，不要混成一个“统一图片处理”方案。
- `extra_files` 只是打包入口，不代表运行时会自动使用。
- 如果要长期维护私有 UI 资源，先稳定 manifest 和目录规范，比先改显示代码更重要。

## 一句话总结

对这个项目来说，下一步最正确的资源二开方向不是继续堆显示层改动，而是先补一条稳定的 `manifest -> index.json -> assets.bin` 工作流，把 `skin`、`hide_subtitle` 和背景图这种运行时已支持但构建期还没接好的字段正式纳入资源系统。
