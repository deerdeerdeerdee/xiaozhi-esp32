---
title: 目标板脚手架草案
status: active
summary: 把前面的 SKU、目录结构和任务拆解收束成一份可直接照着建文件的自定义板脚手架草案，覆盖 config.json、config.h、板级 .cc、README、Kconfig 和 CMake 映射。
keywords: [board, scaffold, custom-board, config.json, config.h, cmake, kconfig, esp32s3, draft]
source_files: [develop-docs/05-customization/sku-config-draft.md, develop-docs/05-customization/custom-board-layout-draft.md, develop-docs/05-customization/board-task-breakdown.md, main/boards/waveshare/esp32-s3-lcd-0.85/config.json, main/boards/waveshare/esp32-s3-lcd-0.85/config.h, main/boards/waveshare/esp32-s3-lcd-0.85/esp32-s3-lcd-0.85.cc, main/boards/aipi-lite/config.json, main/boards/aipi-lite/config.h, main/boards/aipi-lite/aipi-lite.cc, main/Kconfig.projbuild, main/CMakeLists.txt]
updated: 2026-04-18
---

# 目标板脚手架草案

## 如果你是软件开发者，先这样理解

- 这篇文档相当于一个新的基础设施适配模块脚手架模板，先把文件、接口和构建接入点定下来，再等真实参数回填。
- 它回答的是“新板最小可落文件集长什么样”，很像一个新模块的 scaffold 设计，而不是最终实现说明。
- 阅读时重点放在文件职责和接入顺序，不要要求这里一次把所有硬件值写准。

## 核心结论

- 到这一步，最有价值的已经不是继续泛泛分析“怎么接板”，而是把我们前面收敛出的结论压成一份真正可执行的板级脚手架草案。
- 这份草案默认服务于我们当前的目标板假设：
  - 目录名：`main/boards/my-s3-voice-screen/`
  - 芯片：`ESP32-S3`
  - 学习模板：`8MB + v2/8m.csv`
  - 主力目标：`16MB + v2/16m.csv + zh-CN + default style + no camera + no emote`
- 这份草案不是最终硬件定稿，它的价值是先把下面几件事固定住：
  - 文件应该有哪些
  - 每个文件先写到什么程度
  - `Kconfig` 和 `CMake` 怎么接
  - 哪些内容现在就能写，哪些必须等硬件到手

如果只保留一句最重要的话，那就是：

- 现在先把“板型身份、构建链路、文件骨架、接口占位”全部建起来；
- GPIO、屏幕方向、音频参数、AEC、功耗这些真实收敛项，硬件到手后再补。

## 为什么现在要写这份文档

前面的几篇文档分别解决了不同层面的问题：

- `sku-config-draft.md` 解决“目标 SKU 应该长什么样”
- `custom-board-layout-draft.md` 解决“目录应该怎么组织”
- `board-task-breakdown.md` 解决“事情该按什么顺序做”

但后面真正开始动手时，还缺最后一步：

- 把这些结论压成一个“可以照着新建文件”的脚手架包

也就是说，这篇文档的目标不是再讲一遍原理，而是给我们一份后续可以直接照着落地的首版模板。

## 当前默认假设

为了让脚手架可执行，这里先固定下面这些默认值。

### 1. 目录与命名

- 板目录：`main/boards/my-s3-voice-screen/`
- 板类文件：`my_s3_voice_screen.cc`
- Kconfig 开关：`CONFIG_BOARD_TYPE_MY_S3_VOICE_SCREEN`
- 首版构建名：
  - `my-s3-voice-screen-8m`
  - `my-s3-voice-screen-16m`

### 2. 首版功能边界

- 网络路线：Wi-Fi
- 显示路线：LCD + `default` style
- 资源路线：默认先走 `FLASH_DEFAULT_ASSETS`
- 默认语言：`zh-CN`
- 不做相机
- 不做 `emote`
- 不在第一版写死 `AEC`

### 3. 参考板

这份草案主要综合下面几块板来取长补短：

- `waveshare/esp32-s3-lcd-0.85`
  - 适合学小屏 LCD + 电池 + 基本按键 + `8MB`
- `aipi-lite`
  - 适合学 `16MB`、扁平结构、较清爽的最小板级实现
- `esp-box-3`
  - 适合提醒我们 `AEC` 是第二阶段能力，不要第一版先写死

## 首版应该先建哪些文件

建议第一阶段先固定为下面这四个文件：

```text
main/boards/my-s3-voice-screen/
├─ config.h
├─ config.json
├─ my_s3_voice_screen.cc
└─ README.md
```

这是当前最适合我们的最小骨架。

原因很简单：

- 文件太少，后面可以快速进入构建验证
- 文件又不至于少到所有职责都堆在一个地方
- 仍然符合仓库当前“板目录根层扁平展开”的构建方式

如果后面硬件到手后复杂度上来，再按职责拆出：

- `power_manager.h/.cc`
- `mcp_controller.cc`
- `custom_lcd_display.h/.cc`
- `custom_audio_codec.h/.cc`
- `pin_config.h`

## `config.json` 草案

### 设计原则

- 第一版建议把 `8MB` 和 `16MB` 两个 build 都写进同一个 `config.json`
- `8MB` 用来做最保守的学习模板
- `16MB` 用来作为我们后续主力 SKU 的收口方向
- 不要在这里提前塞进 `AEC`、相机、`emote` 这类高不确定项

### 推荐草案

```json
{
  "target": "esp32s3",
  "builds": [
    {
      "name": "my-s3-voice-screen-8m",
      "sdkconfig_append": [
        "CONFIG_ESPTOOLPY_FLASHSIZE_8MB=y",
        "CONFIG_PARTITION_TABLE_CUSTOM_FILENAME=\"partitions/v2/8m.csv\"",
        "CONFIG_LANGUAGE_ZH_CN=y"
      ]
    },
    {
      "name": "my-s3-voice-screen-16m",
      "sdkconfig_append": [
        "CONFIG_ESPTOOLPY_FLASHSIZE_16MB=y",
        "CONFIG_PARTITION_TABLE_CUSTOM_FILENAME=\"partitions/v2/16m.csv\"",
        "CONFIG_LANGUAGE_ZH_CN=y",
        "CONFIG_USE_MULTILINE_CHAT_MESSAGE=y"
      ]
    }
  ]
}
```

### 这份草案为什么这样写

- `target` 先固定为 `esp32s3`
  - 这和我们当前主线结论一致，也最适合后续二开
- `8MB` 和 `16MB` 同时保留
  - 这样我们现在既能学“保守模板”，也能保留后续产品化主线
- 默认语言直接固定为 `zh-CN`
  - 这和我们当前使用场景一致，也能少掉无谓变量
- `16MB` 版先加 `CONFIG_USE_MULTILINE_CHAT_MESSAGE=y`
  - 更贴近后续小屏可读性优化方向
- 故意不加 `CONFIG_USE_DEVICE_AEC=y`
  - 因为 `Kconfig` 里这个选项有板型白名单依赖，自定义板后面要不要开，必须等硬件和板型接入一起判断

## `config.h` 草案

### 设计原则

- `config.h` 只放“硬件事实”
- 不在这里写初始化流程
- 当前不知道的引脚先允许占位，但必须明显标记为待确认
- 第一版目标不是一次写对所有数值，而是先把“需要哪些宏”列完整

### 推荐草案

下面这份更接近“首版模板”，不是最终硬件定值：

```cpp
#ifndef _BOARD_CONFIG_H_
#define _BOARD_CONFIG_H_

#include <driver/gpio.h>
#include <driver/spi_master.h>

#define AUDIO_INPUT_SAMPLE_RATE 24000
#define AUDIO_OUTPUT_SAMPLE_RATE 24000

// TODO: 按真实原理图替换
#define AUDIO_I2S_GPIO_MCLK GPIO_NUM_NC
#define AUDIO_I2S_GPIO_WS GPIO_NUM_NC
#define AUDIO_I2S_GPIO_BCLK GPIO_NUM_NC
#define AUDIO_I2S_GPIO_DIN GPIO_NUM_NC
#define AUDIO_I2S_GPIO_DOUT GPIO_NUM_NC

// TODO: 按真实 codec 型号和地址替换
#define AUDIO_CODEC_PA_PIN GPIO_NUM_NC
#define AUDIO_CODEC_I2C_SDA_PIN GPIO_NUM_NC
#define AUDIO_CODEC_I2C_SCL_PIN GPIO_NUM_NC
#define AUDIO_CODEC_ES8311_ADDR ES8311_CODEC_DEFAULT_ADDR

// TODO: 没有 LED 可以保持 GPIO_NUM_NC
#define BUILTIN_LED_GPIO GPIO_NUM_NC

// 建议先至少保留一个主交互按键
#define BOOT_BUTTON_GPIO GPIO_NUM_0

// TODO: 按屏幕规格替换
#define DISPLAY_WIDTH 240
#define DISPLAY_HEIGHT 240
#define DISPLAY_MIRROR_X false
#define DISPLAY_MIRROR_Y false
#define DISPLAY_SWAP_XY false
#define DISPLAY_INVERT_COLOR false
#define DISPLAY_RGB_ORDER LCD_RGB_ELEMENT_ORDER_BGR

#define DISPLAY_OFFSET_X 0
#define DISPLAY_OFFSET_Y 0

// TODO: 按屏幕接口替换
#define DISPLAY_SPI_SCLK_PIN GPIO_NUM_NC
#define DISPLAY_SPI_MOSI_PIN GPIO_NUM_NC
#define DISPLAY_SPI_CS_PIN GPIO_NUM_NC
#define DISPLAY_SPI_DC_PIN GPIO_NUM_NC
#define DISPLAY_SPI_RESET_PIN GPIO_NUM_NC
#define DISPLAY_SPI_MODE 0
#define DISPLAY_SPI_SCLK_HZ (40 * 1000 * 1000)

// TODO: 没有背光则保持 GPIO_NUM_NC
#define DISPLAY_BACKLIGHT_PIN GPIO_NUM_NC
#define DISPLAY_BACKLIGHT_OUTPUT_INVERT false

#endif  // _BOARD_CONFIG_H_
```

### 这份草案的意义

它的重点不是“数值已经对”，而是：

- 后面真正接板时，我们知道必须补齐哪些宏
- 板级 `.cc` 不会临时去发明新的引脚常量
- `config.h` 可以作为“硬件事实表”独立阅读

如果后面确认这块板还带电池、电源键、充电检测，再追加：

- `POWER_BUTTON_GPIO`
- `POWER_CONTROL_PIN`
- `POWER_CHARGE_DETECT_PIN`
- `BATTERY_ADC_PIN`

不要在现在无硬件阶段就把这些值拍死。

## `my_s3_voice_screen.cc` 草案

### 先说清一个边界

下面这份代码更适合作为“结构模板”而不是“马上可编译通过的最终实现”。

原因是：

- 屏驱型号还没定
- 真实屏幕引脚还没定
- 真实音频 codec 还没定

但它已经足够回答后面最关键的问题：

- 板类怎么组织
- 初始化顺序怎么拆
- 哪些 override 需要先占位
- `MCP` 工具和按键行为放哪里

### 推荐骨架

```cpp
#include <driver/i2c_master.h>
#include <driver/spi_master.h>
#include <esp_lcd_panel_io.h>
#include <esp_lcd_panel_ops.h>
#include <esp_lcd_panel_vendor.h>
#include <esp_log.h>

#include "application.h"
#include "button.h"
#include "codecs/es8311_audio_codec.h"
#include "config.h"
#include "display/lcd_display.h"
#include "led/single_led.h"
#include "mcp_server.h"
#include "wifi_board.h"

#define TAG "my_s3_voice_screen"

class MyS3VoiceScreen : public WifiBoard {
private:
    i2c_master_bus_handle_t i2c_bus_ = nullptr;
    Button boot_button_;
    LcdDisplay* display_ = nullptr;

    void InitializeI2c() {
        i2c_master_bus_config_t i2c_bus_cfg = {
            .i2c_port = (i2c_port_t)0,
            .sda_io_num = AUDIO_CODEC_I2C_SDA_PIN,
            .scl_io_num = AUDIO_CODEC_I2C_SCL_PIN,
            .clk_source = I2C_CLK_SRC_DEFAULT,
            .glitch_ignore_cnt = 7,
            .intr_priority = 0,
            .trans_queue_depth = 0,
            .flags = {
                .enable_internal_pullup = 1,
            },
        };
        ESP_ERROR_CHECK(i2c_new_master_bus(&i2c_bus_cfg, &i2c_bus_));
    }

    void InitializeSpi() {
        spi_bus_config_t buscfg = {};
        buscfg.mosi_io_num = DISPLAY_SPI_MOSI_PIN;
        buscfg.miso_io_num = GPIO_NUM_NC;
        buscfg.sclk_io_num = DISPLAY_SPI_SCLK_PIN;
        buscfg.quadwp_io_num = GPIO_NUM_NC;
        buscfg.quadhd_io_num = GPIO_NUM_NC;
        buscfg.max_transfer_sz = DISPLAY_WIDTH * DISPLAY_HEIGHT * sizeof(uint16_t);
        ESP_ERROR_CHECK(spi_bus_initialize(SPI3_HOST, &buscfg, SPI_DMA_CH_AUTO));
    }

    void InitializeDisplay() {
        esp_lcd_panel_io_handle_t panel_io = nullptr;
        esp_lcd_panel_handle_t panel = nullptr;

        esp_lcd_panel_io_spi_config_t io_config = {};
        io_config.cs_gpio_num = DISPLAY_SPI_CS_PIN;
        io_config.dc_gpio_num = DISPLAY_SPI_DC_PIN;
        io_config.spi_mode = DISPLAY_SPI_MODE;
        io_config.pclk_hz = DISPLAY_SPI_SCLK_HZ;
        io_config.trans_queue_depth = 10;
        io_config.lcd_cmd_bits = 8;
        io_config.lcd_param_bits = 8;
        ESP_ERROR_CHECK(esp_lcd_new_panel_io_spi(SPI3_HOST, &io_config, &panel_io));

        esp_lcd_panel_dev_config_t panel_config = {};
        panel_config.reset_gpio_num = DISPLAY_SPI_RESET_PIN;
        panel_config.rgb_ele_order = DISPLAY_RGB_ORDER;
        panel_config.bits_per_pixel = 16;

        // TODO: 如果不是 ST7789，请替换成真实屏驱初始化函数
        ESP_ERROR_CHECK(esp_lcd_new_panel_st7789(panel_io, &panel_config, &panel));

        esp_lcd_panel_reset(panel);
        esp_lcd_panel_init(panel);
        esp_lcd_panel_invert_color(panel, DISPLAY_INVERT_COLOR);
        esp_lcd_panel_swap_xy(panel, DISPLAY_SWAP_XY);
        esp_lcd_panel_mirror(panel, DISPLAY_MIRROR_X, DISPLAY_MIRROR_Y);

        display_ = new SpiLcdDisplay(
            panel_io,
            panel,
            DISPLAY_WIDTH,
            DISPLAY_HEIGHT,
            DISPLAY_OFFSET_X,
            DISPLAY_OFFSET_Y,
            DISPLAY_MIRROR_X,
            DISPLAY_MIRROR_Y,
            DISPLAY_SWAP_XY
        );
    }

    void InitializeButtons() {
        boot_button_.OnClick([this]() {
            auto& app = Application::GetInstance();
            app.ToggleChatState();
        });

        boot_button_.OnLongPress([this]() {
            EnterWifiConfigMode();
        });
    }

    void InitializeTools() {
        auto& mcp_server = McpServer::GetInstance();
        mcp_server.AddTool(
            "self.system.reconfigure_wifi",
            "Reboot the device and enter WiFi configuration mode.\n"
            "**CAUTION** You must ask the user to confirm this action.",
            PropertyList(),
            [this](const PropertyList& properties) {
                EnterWifiConfigMode();
                return true;
            }
        );
    }

public:
    MyS3VoiceScreen() : boot_button_(BOOT_BUTTON_GPIO) {
        InitializeI2c();
        InitializeSpi();
        InitializeDisplay();
        InitializeButtons();
        InitializeTools();

        if (GetBacklight() != nullptr) {
            GetBacklight()->RestoreBrightness();
        }
    }

    AudioCodec* GetAudioCodec() override {
        static Es8311AudioCodec audio_codec(
            i2c_bus_,
            I2C_NUM_0,
            AUDIO_INPUT_SAMPLE_RATE,
            AUDIO_OUTPUT_SAMPLE_RATE,
            AUDIO_I2S_GPIO_MCLK,
            AUDIO_I2S_GPIO_BCLK,
            AUDIO_I2S_GPIO_WS,
            AUDIO_I2S_GPIO_DOUT,
            AUDIO_I2S_GPIO_DIN,
            AUDIO_CODEC_PA_PIN,
            AUDIO_CODEC_ES8311_ADDR,
            false
        );
        return &audio_codec;
    }

    Led* GetLed() override {
        if (BUILTIN_LED_GPIO == GPIO_NUM_NC) {
            return nullptr;
        }
        static SingleLed led(BUILTIN_LED_GPIO);
        return &led;
    }

    Display* GetDisplay() override {
        return display_;
    }

    Backlight* GetBacklight() override {
        if (DISPLAY_BACKLIGHT_PIN == GPIO_NUM_NC) {
            return nullptr;
        }
        static PwmBacklight backlight(DISPLAY_BACKLIGHT_PIN, DISPLAY_BACKLIGHT_OUTPUT_INVERT);
        return &backlight;
    }
};

DECLARE_BOARD(MyS3VoiceScreen);
```

### 这份骨架为什么这样设计

它借鉴了仓库里的两个稳定模式：

- `waveshare/esp32-s3-lcd-0.85`
  - 适合看 LCD 初始化、`MCP` 工具注册、按键和背光恢复
- `aipi-lite`
  - 适合看更清爽的最小 `WifiBoard` 组织方式

同时它刻意做了几件对我们更有利的事：

- 第一版不带 `PowerManager`
  - 因为电池和关机逻辑必须等硬件
- 第一版只保留一个主交互按键
  - 这样最容易先把聊天状态和配网切换打通
- 第一版直接预留 `InitializeTools()`
  - 避免后面 `MCP` 工具又被塞回构造函数

## `README.md` 草案

这个文件很值得一开始就建出来，因为后面板多了以后，`README.md` 就是最快的“板级说明卡片”。

### 推荐草案

````md
# my-s3-voice-screen

## 定位

- 自定义 ESP32-S3 屏幕语音板
- 当前目标：先完成板级骨架和构建链路，再等待硬件到手后做真实 Bring-up

## 当前状态

- 已建立 `config.h`
- 已建立 `config.json`
- 已建立 `my_s3_voice_screen.cc` 骨架
- 已接入 `Kconfig` / `CMake`
- 尚未完成真实硬件参数校准

## 构建变体

- `my-s3-voice-screen-8m`
- `my-s3-voice-screen-16m`

## 推荐验证命令

```powershell
python scripts/release.py --list-boards --json
python scripts/release.py my-s3-voice-screen --name my-s3-voice-screen-8m
python scripts/release.py my-s3-voice-screen --name my-s3-voice-screen-16m
```

## 待硬件确认

- I2S / I2C / SPI 引脚
- 屏幕驱动型号
- 屏幕方向和偏移
- codec 型号和地址
- 背光控制方式
- 是否有电池和电源键
- 是否保留设备侧 AEC
````

## `Kconfig` 增量草案

### 需要加什么

在 `main/Kconfig.projbuild` 的 `choice BOARD_TYPE` 里新增一项：

```kconfig
config BOARD_TYPE_MY_S3_VOICE_SCREEN
    bool "My S3 Voice Screen"
    depends on IDF_TARGET_ESP32S3
```

### 我们要记住的边界

- `BOARD_TYPE` 只是“让这块板出现在构建系统里”
- 它不等于 `config.json`
- `config.json` 管的是 release 变体和 `sdkconfig_append`
- `Kconfig` 管的是本项目主构建系统能否识别并选择这块板

也就是说，这两处都要接，缺一不可。

## `CMake` 映射草案

### 需要加什么

在 `main/CMakeLists.txt` 的板型映射 `elseif` 链里增加：

```cmake
elseif(CONFIG_BOARD_TYPE_MY_S3_VOICE_SCREEN)
    set(BOARD_TYPE "my-s3-voice-screen")
    set(BUILTIN_TEXT_FONT font_puhui_basic_16_4)
    set(BUILTIN_ICON_FONT font_awesome_16_4)
    set(DEFAULT_EMOJI_COLLECTION twemoji_32)
endif()
```

### 为什么先用这组内置资源

- `font_puhui_basic_16_4`
  - 对“小屏但不是极小屏”的首版假设更稳妥
- `font_awesome_16_4`
  - 和文本字号先保持同档
- `twemoji_32`
  - 资源更保守，适合先走 `8MB` 和 `16MB` 双模板

如果后面硬件确认是更大的屏，例如 `320x240`、`320x172`、`480x320` 这类，再考虑升级到：

- `font_puhui_basic_20_4`
- `font_awesome_20_4`
- `twemoji_64`

## 第一阶段和第二阶段怎么切

### 第一阶段：现在就该完成

- 新建板目录
- 写 `config.json`
- 写 `config.h`
- 写 `my_s3_voice_screen.cc` 骨架
- 在 `Kconfig` 增加 `BOARD_TYPE`
- 在 `CMake` 增加映射
- 跑 `release.py --list-boards --json`

### 第二阶段：等硬件再完成

- 校准 I2S / I2C / SPI / GPIO
- 确认 LCD 驱动型号和方向
- 确认音频 codec 是否真的是 `ES8311`
- 确认背光是否可 PWM 控制
- 判断是否需要 `PowerManager`
- 判断是否需要 `PowerSaveTimer`
- 判断是否进入 `AEC` 白名单和真实开启 `CONFIG_USE_DEVICE_AEC`

## 现在最推荐的实际落地顺序

如果我们后面开始真的建这块板，建议按下面顺序：

1. 先建 `main/boards/my-s3-voice-screen/`
2. 先放 `config.json`
3. 再放 `config.h`
4. 再放 `my_s3_voice_screen.cc`
5. 接 `Kconfig`
6. 接 `CMake`
7. 跑 `release.py`
8. 最后再决定是否拆 `power_manager.*`

这个顺序的好处是：

- 先打通“板型身份”
- 再打通“代码骨架”
- 不会太早陷入硬件细节

## 当前推荐结论

这份脚手架草案的真正作用，是把我们已经分析出来的结论压成一份“后面可以直接照着建文件”的模板。

所以到这一步，我们后续真正进入实现时，最合理的动作不再是重新想“板目录怎么组织”，而是直接：

1. 按这份草案把 `my-s3-voice-screen` 建出来。
2. 先让构建系统识别到它。
3. 等硬件到手后，再把占位宏和初始化细节逐项替换成真实参数。
