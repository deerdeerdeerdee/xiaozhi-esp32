# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

XiaoZhi AI is an MCP-based voice chatbot for ESP32 devices that leverages large language models (Qwen/DeepSeek) for voice interaction. It supports 70+ open-source hardware boards and provides multi-terminal control via the MCP protocol.

**Current Version**: v2.2.5 (incompatible with v1 partition table - cannot OTA upgrade from v1 to v2)

**Key Technologies**:
- Streaming ASR + LLM + TTS architecture
- ESP-SR for offline voice wake-up
- OPUS audio codec
- WebSocket or MQTT+UDP communication protocols
- Device-side and cloud-side MCP for IoT control

## Development Environment

**Required Tools**:
- ESP-IDF SDK version 5.4 or above
- Python 3.x
- Cursor or VSCode with ESP-IDF plugin

**Platform Notes**:
- Linux is preferred over Windows for faster compilation and fewer driver issues
- Code style: Google C++ (enforced via `.clang-format`)

## Build Commands

### Build Firmware for Specific Board

```bash
# List all available boards
python scripts/release.py --list-boards

# Build firmware for a specific board
python scripts/release.py [board-directory-name]

# Example: Build for ESP32-S3-BOX3
python scripts/release.py esp-box-3
```

### Standard ESP-IDF Commands

```bash
# Configure project (opens menuconfig)
idf.py menuconfig

# Build project
idf.py build

# Flash to device
idf.py flash

# Monitor serial output
idf.py monitor

# Flash and monitor
idf.py flash monitor

# Clean build
idf.py fullclean
```

### Asset Generation

```bash
# Build default assets based on configuration
python scripts/build_default_assets.py --sdkconfig sdkconfig --output assets.bin

# Generate language configuration
python scripts/gen_lang.py --language zh-CN --output main/assets/lang_config.h
```

## Architecture Overview

### Core Components

**Audio Pipeline** (`main/audio/`):
- `audio_service.cc` - Main audio service orchestration
- `audio_codec.cc` - Audio codec abstraction layer
- `codecs/` - Hardware codec drivers (ES8311, ES8374, ES8388, ES8389)
- `processors/` - Audio processing (AFE for noise reduction, echo cancellation)
- `wake_words/` - Wake word detection (ESP-SR integration)
- `demuxer/` - OGG demuxer for audio playback

**Board Abstraction** (`main/boards/`):
- `common/` - Shared board functionality (WiFi, 4G, battery, buttons, I2C devices)
- `[board-name]/` - Board-specific implementations with `config.h` and `*_board.cc`
- Each board defines hardware pin mappings, display configuration, and initialization

**Display System** (`main/display/`):
- `display.cc` - Display abstraction interface
- `lcd_display.cc` / `oled_display.cc` - Hardware display drivers
- `lvgl_display/` - LVGL-based UI with emoji, fonts, and themes
- `emote_display.cc` - Emoji/emotion display system

**Communication Protocols** (`main/protocols/`):
- `websocket_protocol.cc` - WebSocket-based communication
- `mqtt_protocol.cc` - MQTT+UDP hybrid protocol
- See `docs/websocket.md` and `docs/mqtt-udp.md` for protocol details

**MCP Server** (`main/mcp_server.cc`):
- Device-side MCP implementation for IoT control
- Exposes device capabilities (speaker, LED, servo, GPIO) to LLM
- See `docs/mcp-protocol.md` and `docs/mcp-usage.md` for details

**Application Layer**:
- `main/application.cc` - Main application logic
- `main/device_state_machine.cc` - Device state management
- `main/settings.cc` - Configuration management
- `main/ota.cc` - Over-the-air update handling

### Multi-Language Support

The project supports 30+ languages with localized audio prompts in `main/assets/locales/[language-code]/`. Language selection is configured via Kconfig during build time. Missing audio files automatically fall back to English (en-US).

### Partition Tables

- **v1**: Legacy partition table (stable version 1.9.2 on `v1` branch, maintained until Feb 2026)
- **v2**: Current partition table with assets partition for fonts, emojis, and wake words
- Located in `partitions/v1/` and `partitions/v2/`

## Adding a New Board

**CRITICAL**: Never overwrite existing board configurations. Always create a new board type or use different `name` and `sdkconfig` macros in `config.json`.

### Steps to Add Custom Board

1. **Create board directory**: `main/boards/[brand-name]-[board-type]/`

2. **Create `config.h`**: Define hardware pin mappings
   - Audio I2S pins (MCLK, WS, BCLK, DIN, DOUT)
   - Audio codec I2C pins and address
   - Button GPIO pins
   - Display pins (SPI/I2C) and parameters
   - LED pins
   - Battery monitoring pins

3. **Create `config.json`**: Define build configuration
   ```json
   {
     "target": "esp32s3",
     "builds": [{
       "name": "my-board-name",
       "sdkconfig_append": ["CONFIG_ESPTOOLPY_FLASHSIZE_8MB=y"]
     }]
   }
   ```

4. **Create `[board-name]_board.cc`**: Implement board initialization
   - Inherit from appropriate base class (WifiBoard, Ml307Board, etc.)
   - Initialize hardware components (audio codec, display, buttons, LEDs)
   - Override virtual methods as needed

5. **Add to CMakeLists.txt**: Add board type configuration in `main/CMakeLists.txt`
   - Add `elseif(CONFIG_BOARD_TYPE_MY_BOARD)` block
   - Set `BOARD_TYPE`, fonts, and emoji collection

6. **Add to Kconfig**: Add board option in `main/Kconfig.projbuild`

See `docs/custom-board.md` for detailed guide with examples.

## Important Development Notes

### Code Style
- Follow Google C++ code style (enforced by `.clang-format`)
- Use `clang-format` before committing code

### Testing Hardware
- Use breadboard prototypes for initial development (see docs/v1/wiring2.jpg)
- Test audio input/output, display, buttons, and network connectivity
- Verify wake word detection and voice interaction flow

### Debugging
- Use `idf.py monitor` for serial output
- Audio debugging server available: `python scripts/audio_debug_server.py`
- Check acoustic quality: `python scripts/acoustic_check/main.py`

### Assets and Resources
- Custom assets generator: https://github.com/78/xiaozhi-assets-generator
- Supports custom wake words, fonts, emojis, and chat backgrounds
- Assets are stored in the `assets` partition (v2 only)

### OTA Updates
- Each board has unique identifier and firmware upgrade channel
- Never reuse board identifiers to avoid OTA conflicts
- Test OTA updates thoroughly before deployment

## Common Issues

### Build Errors
- Ensure ESP-IDF version is 5.4 or above
- Check that all submodules are initialized: `git submodule update --init --recursive`
- Clean build if switching boards: `idf.py fullclean`

### Flash Size
- Most boards require 8MB or 16MB flash
- Configure in `config.json` via `CONFIG_ESPTOOLPY_FLASHSIZE_*MB=y`

### Audio Issues
- Verify I2S pin configuration matches hardware
- Check audio codec I2C address (use `i2cdetect` equivalent)
- Ensure sample rates match codec capabilities

## Related Projects

**Server Implementations**:
- Python: xinnan-tech/xiaozhi-esp32-server
- Java: joey-zhou/xiaozhi-esp32-server-java
- Go: AnimeAIChat/xiaozhi-server-go, hackers365/xiaozhi-esp32-server-golang

**Client Implementations**:
- Python: huangjunsen0406/py-xiaozhi
- Android: TOM88812/xiaozhi-android-client
- Linux: 100askTeam/xiaozhi-linux

## Resources

- Official server: https://xiaozhi.me (free Qwen real-time model for personal use)
- Documentation: https://ccnphfhqs21z.feishu.cn/wiki/F5krwD16viZoF0kKkvDcrZNYnhb
- Discord: https://discord.gg/C759fGMBcZ
- QQ Group: 994694848
- License: MIT (free for commercial use)
