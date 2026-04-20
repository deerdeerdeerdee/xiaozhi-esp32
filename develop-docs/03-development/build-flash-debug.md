---
title: 构建、烧录与调试
status: seed
summary: 记录本项目的 ESP-IDF 开发环境、常用构建命令、板型构建方式和调试入口。
keywords: [build, flash, debug, esp-idf, release.py, board]
source_files: [.github/workflows/build.yml, main/idf_component.yml, scripts/release.py, README.md]
updated: 2026-04-18
---

# 构建、烧录与调试

## 如果你是软件开发者，先这样理解

- `idf.py` 可以先类比成 `mvn` 或 `gradle` 这样的任务入口，只不过它最终产出的是芯片固件，不是 JVM 包。
- `sdkconfig`、板型选择和 `release.py` 变体，更像 build profile / release flavor，而不是运行时配置文件。
- `flash monitor` 可以先理解成“把构建产物部署到目标设备并持续看日志”。

## 环境基线

- ESP-IDF: `>= 5.5.2`
- Python 3
- 推荐使用 ESP-IDF 插件或已配置好的终端环境
- 如果你在 Windows 下开发，建议同时参考 `windows-build-and-env-isolation.md`，把 ESP-IDF 环境和仓库 Python 工具环境分开管理

## 常用命令

```bash
idf.py set-target esp32s3
idf.py build
idf.py flash monitor
idf.py fullclean
```

说明：

- `set-target`: 选择芯片目标
- `build`: 当前配置下编译
- `flash monitor`: 烧录并查看串口日志
- `fullclean`: 切换板型或配置前做彻底清理

## 板型构建

CI 走的是 `scripts/release.py`，本地验证板型改动时也优先用它：

```bash
python scripts/release.py --list-boards --json
python scripts/release.py <board> --name <variant>
```

输出重点关注 `build/merged-binary.bin`。

## 调试入口

- 串口日志: `idf.py monitor`
- 音频调试: `python scripts/audio_debug_server.py`
- 声学检查: `python scripts/acoustic_check/main.py`

## 实战建议

- 改 `main/boards/` 时，至少构建对应板型。
- 改 `main/` 下通用逻辑但不在 `main/boards/` 内时，默认影响所有板型，验证标准要提高。
- 切板型后若出现奇怪问题，先 `idf.py fullclean`。
