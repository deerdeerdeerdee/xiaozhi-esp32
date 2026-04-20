---
title: 默认资源构建脚本改造设计稿
status: active
summary: 把 assets manifest 方案进一步收敛为 build_default_assets.py 的具体改造设计，明确 CMake 传参、CLI 变更、函数拆分、字段白名单、冲突校验和分阶段实施顺序。
keywords: [build-default-assets, design, manifest, assets, index-json, cmake, cli, compatibility]
source_files: [scripts/build_default_assets.py, main/CMakeLists.txt, main/assets.cc, scripts/spiffs_assets/spiffs_assets_gen.py]
updated: 2026-04-18
---

# 默认资源构建脚本改造设计稿

## 如果你是软件开发者，先这样理解

- 这篇设计稿更像一次 build plugin / 打包链路改造方案，不是运行时功能设计。
- `main/CMakeLists.txt` 提供构建期参数，`build_default_assets.py` 负责把资源编译成产物，运行时只消费这个产物。
- 所以阅读时可以套用你熟悉的“构建契约设计”思路：输入是什么、输出是什么、兼容性怎么保证。

## 核心结论

- 这一步的目标已经不是“继续分析概念”，而是把后面真正要动的脚本改造方案定稿。
- 当前最合适的实施对象只有两个：
  - `scripts/build_default_assets.py`
  - `main/CMakeLists.txt`
- 第一阶段改造应该严格限制在：
  - 新增 manifest 参数
  - 从 manifest 合并 `skin` 和 `hide_subtitle`
  - 复制 manifest 引用的预转换背景图资源
  - 对最终 `index.json` 做白名单合并和冲突校验
- 第一阶段不要做：
  - 自动把 PNG 背景图转成 `.bin`
  - 修改运行时代码去兼容更多图片格式
  - 重写当前默认字体、emoji、模型打包逻辑

## 这篇设计稿解决什么问题

前一篇 [assets-index-json-workflow.md](./assets-index-json-workflow.md) 解决的是：

- 方向应该怎么选

这一篇要解决的是：

- 如果下一步开始改代码，具体该怎么改，先动哪两个文件，新增哪些参数，新增哪些函数，哪些行为必须保持兼容

也就是把“方向”收缩成“实施设计”。

## 改造目标

这次设计稿只服务一个明确目标：

- 在不破坏现有默认资源构建链的前提下，让 `build_default_assets.py` 能稳定生成带 `skin` 和 `hide_subtitle` 的 `index.json`

换句话说，后面我们要做到的是：

```text
board / product manifest
  -> build_default_assets.py
  -> merged index.json
  -> assets.bin
  -> Assets::Apply()
```

## 不在本次范围内的内容

为了避免方案继续发散，这次明确排除以下内容：

- 不改 `main/assets.cc`
- 不改 `main/display/lcd_display.cc`
- 不支持自动 PNG/JPG 背景图转换
- 不把 manifest 扩展成“所有资源字段都能覆盖”的万能入口
- 不把 board layout、icon collection、EAF 资源并入默认脚本

这些内容以后可以继续拆，但不该和这一步混在一起。

## 当前调用链复盘

当前默认资源构建链是：

```text
main/CMakeLists.txt
  -> build_default_assets_bin()
  -> python scripts/build_default_assets.py
  -> build_assets_integrated(...)
  -> generate_index_json(...)
  -> pack_assets_simple(...)
```

### 当前 CMake 侧已经会传的参数

- `--sdkconfig`
- `--output`
- `--builtin_text_font`
- `--emoji_collection`
- `--extra_files`
- `--esp_sr_model_path`
- `--xiaozhi_fonts_path`

### 当前脚本内部的关键节点

- `process_sr_models(...)`
- `process_text_font(...)`
- `process_emoji_collection(...)`
- `process_extra_files(...)`
- `generate_index_json(...)`
- `build_assets_integrated(...)`

这说明：

- 当前脚本已经是天然的 orchestration 层
- 最合理的改法是继续在这个层级扩，而不是另起一套入口

## 第一阶段的实施对象

## 文件 1: `main/CMakeLists.txt`

这里的职责只应该是：

- 增加一个新的可选变量
- 在 `build_default_assets_bin()` 里把它传给 Python 脚本

不应该在这里写任何资源合并逻辑。

## 文件 2: `scripts/build_default_assets.py`

这里的职责应该是：

- 读取 manifest
- 校验 manifest
- 复制 manifest 引用资源到 `assets_dir`
- 把 manifest 转成运行时可消费的 `index.json` 字段
- 和现有自动生成字段合并

## 推荐新增的 CMake 变量

建议新增：

- `DEFAULT_ASSETS_MANIFEST_JSON`

### 命名理由

- 与现有：
  - `DEFAULT_EMOJI_COLLECTION`
  - `DEFAULT_ASSETS_EXTRA_FILES`
- 风格一致
- 一眼能看出它只是默认资源构建链的一个可选输入

### 推荐用法

如果某块板未来要接私有资源 manifest，可以在对应板型分支里写：

```cmake
set(DEFAULT_ASSETS_MANIFEST_JSON
    "${PROJECT_DIR}/main/boards/<board>/assets/manifest.json")
```

### CMake 侧实际改动建议

在 `build_default_assets_bin()` 里增加一段：

```cmake
if(DEFAULT_ASSETS_MANIFEST_JSON)
    list(APPEND BUILD_ARGS "--manifest_json" "${DEFAULT_ASSETS_MANIFEST_JSON}")
endif()
```

### 为什么不建议直接叫 `ASSETS_MANIFEST_JSON`

因为当前这条链是：

- 默认构建链

不是全局所有 assets 来源的统一入口。

保留 `DEFAULT_` 前缀，语义更准确，也能避免以后和 `CONFIG_CUSTOM_ASSETS_FILE` 混淆。

## 推荐新增的 CLI 参数

建议 `build_default_assets.py` 新增：

- `--manifest_json`

### 参数语义

- 可选参数
- 指向一份构建期 manifest 文件
- 仅当用户或 CMake 明确提供时才生效

### 第一阶段不要新增的参数

- `--background_dir`
- `--skin_json`
- `--hide_subtitle`
- `--manifest_root`

这些都可以从 `manifest_json` 自身推导，不需要现在把 CLI 拆碎。

## manifest v1 结构建议

为了和前一篇文档保持一致，第一阶段建议使用最小 schema：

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

### v1 只允许哪些字段

- `hide_subtitle`
- `skin.light.text_color`
- `skin.light.background_color`
- `skin.light.background_image`
- `skin.dark.text_color`
- `skin.dark.background_color`
- `skin.dark.background_image`

### v1 明确不允许哪些字段

- `emoji_collection`
- `text_font`
- `srmodels`
- `multinet_model`
- `extra_files`
- 任意自定义业务字段

### 为什么要这么收敛

因为这些字段当前已经有稳定来源：

- 字体来自 `BUILTIN_TEXT_FONT`
- emoji 来自 `DEFAULT_EMOJI_COLLECTION`
- 模型来自 `sdkconfig`
- extra files 来自 `DEFAULT_ASSETS_EXTRA_FILES`

如果第一阶段就允许 manifest 覆盖它们，后面排查“到底谁是最终来源”会非常痛苦。

## 推荐的函数拆分

当前脚本已经比较长，所以这次改造一定要顺手把新增逻辑拆成独立函数。

## 建议新增函数 1: `load_manifest_json(manifest_json_path)`

### 职责

- 读取 manifest 文件
- 解析 JSON
- 返回 dict

### 错误行为

- 文件不存在: 直接报错并退出
- JSON 非法: 直接报错并退出

### 原则

- 既然 manifest 是显式传入，就不应该静默降级

## 建议新增函数 2: `validate_manifest_schema(manifest_data)`

### 职责

- 做字段白名单校验
- 做类型校验
- 做基础格式校验

### 最低校验项

- `hide_subtitle` 必须是 bool
- `skin` 必须是 object
- `skin.light` / `skin.dark` 若存在必须是 object
- `text_color` / `background_color` 若存在必须是 `#RRGGBB`
- `background_image` 若存在必须是 string

### 为什么要单独拆出来

因为这一步是后面最容易不断膨胀的地方，单独封装后，未来再扩 schema 时更稳。

## 建议新增函数 3: `copy_manifest_background_assets(manifest_data, manifest_dir, assets_dir)`

### 职责

- 查找 manifest 中声明的 `background_image`
- 将对应文件复制到 `assets_dir`
- 返回一份“已重写成目标文件名”的 manifest runtime 片段

### 输入

- `manifest_data`
- `manifest_dir`
- `assets_dir`

### 输出

建议返回结构：

```python
{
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
    "hide_subtitle": True
}
```

也就是说：

- 输入允许写相对路径
- 输出必须改写成运行时实际引用名

### 第一阶段文件格式校验

建议直接限制：

- `background_image` 文件后缀必须是 `.bin`

如果不是：

- 直接报错

这样可以把“自动图像转换”明确留给后续阶段。

## 建议新增函数 4: `check_asset_name_conflicts(collected_names)`

### 职责

- 校验所有最终打包文件名是否冲突

### 为什么必须加

因为当前默认脚本复制资源时是：

- 平铺到 `assets_dir`

这意味着下面两种资源一旦重名就会互相覆盖：

- `emoji/happy.png`
- `backgrounds/happy.png`

或者：

- `extra/config.json`
- 其他同名文件

### 第一阶段建议校验的范围

至少包括：

- 字体文件名
- emoji 文件名
- extra_files 文件名
- manifest 背景图文件名
- `index.json`

如果发现重名：

- 直接报错并退出

### 这一步很重要

这是第一阶段最值回票价的“安全措施”之一。

## 建议新增函数 5: `merge_manifest_into_index(index_data, manifest_runtime_data)`

### 职责

- 把 manifest 经过处理后的运行时字段并入最终 `index_data`

### 合并策略

- 只允许写入：
  - `skin`
  - `hide_subtitle`

### 禁止覆盖项

manifest 不允许覆盖：

- `version`
- `srmodels`
- `text_font`
- `emoji_collection`
- `extra_files`
- `multinet_model`

### 为什么这里还要再做一次白名单

即使前面已经校验过 schema，这里仍然建议做一层最终写入白名单。

原因很简单：

- “校验” 和 “写入” 最好双保险

## 推荐的脚本重构点

在当前脚本结构里，最合适的接入点是：

## 1. `argparse`

新增：

- `parser.add_argument('--manifest_json', help='Path to optional assets manifest json')`

## 2. `build_assets_integrated(...)`

建议把签名改成：

```python
def build_assets_integrated(
    wakenet_model_paths,
    multinet_model_paths,
    text_font_path,
    emoji_collection_path,
    extra_files_path,
    output_path,
    multinet_model_info=None,
    manifest_json_path=None
):
```

### 在这里新增的处理顺序建议

```text
process_sr_models
process_text_font
process_emoji_collection
process_extra_files
load_manifest_json
validate_manifest_schema
copy_manifest_background_assets
generate_index_json
merge_manifest_into_index
pack_assets_simple
```

### 为什么 manifest 处理要放在 `generate_index_json` 前后之间

因为它不是独立资源源头，而是：

- 对最终 `index.json` 的补充输入

最自然的方式是：

1. 先生成基础 index_data
2. 再把 manifest 结果合并进去

而不是让 manifest 反过来控制整个资源构建流程。

## 3. `generate_index_json(...)`

建议不要让它继续只接受零散字段。

可以改成两种方式之一。

### 方案 A: 保留现状，加一个附加参数

```python
def generate_index_json(..., manifest_runtime_data=None):
```

### 方案 B: 直接改成接受完整 `index_data`

```python
def write_index_json(assets_dir, index_data):
```

### 当前更推荐 B

因为脚本已经开始变复杂，继续堆 positional 参数只会越来越难维护。

推荐拆成：

- `build_base_index_data(...)`
- `merge_manifest_into_index(...)`
- `write_index_json(...)`

这样职责更清楚。

## 推荐的最终内部数据流

我建议后面实际改造时把脚本内部数据流整理成：

```text
auto generated sources
  -> base_index_data

manifest_json
  -> validated_manifest
  -> manifest_runtime_data

base_index_data + manifest_runtime_data
  -> final_index_data
  -> write index.json
```

这比当前“直接在 `generate_index_json()` 里顺手拼 dict”更容易长期维护。

## 第一阶段建议保留的兼容策略

## 1. manifest 缺省时行为不变

如果没有传：

- `--manifest_json`

则构建行为应与当前完全一致。

这是本次改造最重要的兼容要求。

## 2. 老板型不需要改任何配置

如果板型没有私有 manifest，就不应该强迫它新增：

- `assets/`
- `manifest.json`

## 3. 输出文件名和输出路径不变

第一阶段不改：

- `generated_assets.bin`
- `temp_build/`
- `assets_dir`

这样可以避免额外影响现有 CI 和构建习惯。

## 建议补的错误提示

这部分虽然小，但很重要，后面能大幅减少排查成本。

### 建议新增的报错场景

- manifest 文件不存在
- manifest JSON 非法
- manifest 出现未允许字段
- `background_image` 文件不存在
- `background_image` 不是 `.bin`
- manifest 资源文件名和现有资源重名
- 颜色格式不是合法 `#RRGGBB`

### 报错风格建议

尽量保持当前脚本风格：

- 打印清晰原因
- 直接 `sys.exit(1)`

不用在第一阶段引入太复杂的异常层次。

## 实施顺序建议

如果下一步进入实际编码，我建议严格按下面顺序来。

1. 先改 `build_default_assets.py` 的内部函数结构
2. 先让“不带 manifest 的旧流程”继续通过
3. 再加 `--manifest_json`
4. 再加 manifest 读取和 schema 校验
5. 再加背景图复制与名字改写
6. 最后补 `main/CMakeLists.txt` 的参数透传

### 为什么 CMake 放最后

因为 Python 脚本本身更容易单独验证。

先把脚本逻辑定住，再接回 CMake，调试成本更低。

## 无硬件阶段的验证策略

这一步虽然不跑固件，但已经可以做很像“准实现”的验证了。

## 建议的验证样例 1: 纯旧流程

- 不传 `--manifest_json`
- 确认输出的 `index.json` 不变
- 确认 `assets.bin` 正常生成

## 建议的验证样例 2: 最小 manifest

只包含：

- `hide_subtitle`
- `skin.light.text_color`
- `skin.dark.text_color`

确认：

- `index.json` 包含新字段
- 其他字段仍正常保留

## 建议的验证样例 3: 背景图 manifest

包含：

- `backgrounds/light_bg.bin`
- `backgrounds/dark_bg.bin`

确认：

- 文件被复制到 `assets_dir`
- `index.json` 引用的是目标文件名而不是原始相对路径
- 没有名字冲突

## 建议的验证样例 4: 故障场景

故意传：

- 非法颜色
- 缺失背景图
- 非 `.bin` 背景图
- 未知字段

确认脚本能直接失败并打印清晰错误。

## 这份设计稿落地后意味着什么

一旦我们接受这份设计，下一步就已经不是“继续想”，而是可以直接进入：

- Python 脚本实现
- CMake 参数透传
- 最小样例 manifest 验证

也就是说，学习阶段会正式跨到：

- 可控的小步实现阶段

## 一句话总结

下一步如果要真正动手改，这次最稳的落点不是碰运行时，而是先给 `build_default_assets.py` 加一个严格收敛的 manifest 入口，把 `skin` 和 `hide_subtitle` 以白名单方式并入 `index.json`，同时用文件名冲突校验把默认构建链的兼容性守住。
