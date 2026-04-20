---
title: AI 农业 Demo 的 Agent 与设备协同架构
status: active
summary: 面向土壤、空气、CO2、光照、叶温、摄像头、泵、补光灯和风扇的软硬件一体化农业 demo，给出基于 xiaozhi-esp32 的设备端、网关端、调度端和云端 Agent 的分层设计。
keywords: [ai-farm, agent, mcp, crop, irrigation, sensor, camera, pump, fan, grow-light, scheduler]
source_files: [main/application.cc, main/mcp_server.cc, main/protocols/websocket_protocol.cc, main/protocols/mqtt_protocol.cc, main/boards/common/board.h, main/boards/common/esp_video.cc, docs/mcp-usage.md, docs/mcp-protocol.md, "D:/develop_folder/my_code/ai_farm/develop-docs/01_软件架构总览.md", "D:/develop_folder/my_code/ai_farm/develop-docs/04_Agent工具与控制闭环规范.md", "D:/develop_folder/my_code/ai_farm/develop-docs/15_基于xiaozhi二次开发的分工计划与最小Demo.md", "D:/develop_folder/my_code/ai_farm/develop-docs/specs/xiaozhi-esp32-v1-mvp/01-technical-plan.md"]
updated: 2026-04-20
---

# AI 农业 Demo 的 Agent 与设备协同架构

## 如果你是软件开发者，先这样理解

- 这份方案不是在重新发明一套农场平台，而是在现有 `xiaozhi-esp32` 设备端能力上，补一层“网关 + 调度 + Agent + 护栏”来做农业 demo。
- 设备端继续负责“采样、执行、MCP 暴露”，后端负责“上下文整理、规则约束、会话管理、追踪”，云端 Agent 负责“理解和决策”。
- 对这个场景来说，最重要的不是把所有传感器都塞给 LLM，而是把“事实快照、可调用动作、风险边界”整理成稳定契约。

## 核心结论

- 在当前 `xiaozhi-esp32` 架构下，完全可以做出一个“云端 Agent 基于多传感器上下文，决定是否控制灌溉、补光、通风”的农业 demo。
- 设备端最适合扮演 `raw MCP server`，把农业硬件能力暴露成稳定的 `self.*` tools。
- 真正面向 Agent 的，不建议直接是所有 raw device tools，而应该是一层由后端提供的 `agent-facing tools`，这样规则校验、冷却时间、幂等和执行日志都能收口。
- 对“自主巡检 + 自主控制”这个目标，控制面更推荐走 `MQTT` 常驻连接；如果继续走当前默认 WebSocket 形态，则要先把控制链路改成常驻。
- `USB 摄像头` 在这个仓库里不是空想能力，`esp_video` 已支持 USB UVC 分支，但它是板级和芯片能力强相关的，建议作为 P1 视觉能力，而不是让它阻塞 P0 控制闭环。

## 已知硬件，应该怎样分层

### 1. 环境传感层

- 土壤温湿度传感器
- 空气温湿度传感器
- 二氧化碳传感器
- 光照传感器
- 叶片温度传感器

这类硬件的共同特点是：

- 只产出观测值
- 最适合统一汇总成一个环境快照
- 不应该让后端每次都逐个调单独传感器 tool

### 2. 视觉观察层

- USB 摄像头

这层和环境传感器不同：

- 它产出的是图像，不是单值 telemetry
- 更适合做“按需采集”或“低频巡检”，不适合高频定时抓帧
- 在 Agent 上下文里通常应提供“最近一张图”或“视觉分析摘要”，而不是原始视频流

### 3. 灌溉执行层

- 水泵
- 滴灌管

这里有一个建模边界要先定清楚：

- 如果现在是单路滴灌，滴灌管只是水路末端，不是单独设备，不需要单独 MCP tool
- 如果未来变成多路滴灌或多分区灌溉，那真正需要新增的是“电磁阀 / zone valve”抽象，而不是把“滴灌管”本身当成设备

### 4. 气候调节层

- LED 植物补光灯
- 直流风扇

它们的特点是：

- 都是动作型执行器
- 都适合做“短时受控动作”而不是无上限持续运行
- 都需要设备侧超时保护和后端侧策略约束

## 最终目标和 Demo 交付目标要分开

### 最终目标

你的长期目标是：

- Agent 能读多传感器上下文
- Agent 能结合时间、历史、图像和规则做决策
- Agent 能主动下发灌溉、补光、通风动作
- 系统能做复检、日志、解释和人工接管

### 第一版 Demo 建议边界

为了保证能在当前架构下稳定做出闭环，建议按两阶段推进：

#### P0：先跑通控制闭环

- 土壤温湿度
- 空气温湿度
- 二氧化碳
- 光照
- 叶片温度
- 水泵
- LED 补光灯
- 直流风扇

目标是：

- 能形成一个结构化环境快照
- Agent 能基于快照做浇水 / 开灯 / 通风决策
- 系统能执行、复检、记日志

#### P1：再加视觉观察

- USB 摄像头

原因不是它不重要，而是它会引入：

- 板级摄像头选型和驱动适配
- 图像采集频率与网络开销
- 视觉模型调用链路
- 视觉结果如何纳入 Agent 上下文

仓库里的 `esp_video` 已经支持 USB UVC 分支，但是否能在你的目标板上稳定落地，要看：

- 芯片能力
- USB Host 支持
- 板级供电
- 目标 camera 的兼容性

所以建议把摄像头列为 P1，不让它阻塞 P0 的农业控制闭环。

## 设备端、后端、Agent 的职责切分

```mermaid
flowchart TD
    A["ESP32 Device<br/>xiaozhi-esp32 custom board"] --> B["Raw MCP Server<br/>self.* tools"]
    C["Backend Gateway"] --> B
    C --> D["Snapshot Store / Run Log"]
    C --> E["Scheduler"]
    C --> F["Validator / Guardrails"]
    C --> G["Agent Tool Gateway"]
    H["Cloud Agent"] --> G
    I["Dashboard / Operator"] --> C

    subgraph Device
      A1["sensor sampler"]
      A2["actuator controller"]
      A3["camera capture optional"]
    end

    subgraph Backend
      C1["device session manager"]
      C2["context builder"]
      C3["command executor"]
      C4["history / trend query"]
    end
```

### 设备端负责

- 采样真实硬件
- 缓存最近一次环境快照
- 提供摄像头拍照入口
- 控制水泵、补光灯、风扇
- 暴露 raw MCP tools
- 做本地超时保护、默认关断和最低限度的故障拦截

### 后端负责

- 维护设备在线会话
- 定时拉取快照
- 存储历史和执行日志
- 组装 Agent 上下文
- 做规则校验和护栏控制
- 把 Agent 的建议转成真实设备调用

### Agent 负责

- 阅读上下文
- 解释当前环境
- 决定是否需要动作
- 给出结构化建议

Agent 不负责：

- 直接控制 GPIO
- 跳过校验直接下命令
- 自己拼底层设备协议

## 推荐采用“两层工具面”

这是这套架构里最重要的设计点。

### 第一层：设备侧 raw MCP tools

这层就是 `xiaozhi-esp32` 设备端暴露给后端网关的工具。

建议示例：

#### 查询类

- `self.crop.get_environment_snapshot`
- `self.crop.get_actuator_state`
- `self.crop.get_device_health`
- `self.crop.capture_observation`

#### 动作类

- `self.irrigation.dispense_water`
- `self.irrigation.stop`
- `self.climate.set_fill_light`
- `self.climate.set_fan_level`
- `self.system.stop_all_actuators`

#### 用户侧调试类

- `self.crop.set_calibration`
- `self.crop.set_control_profile`

这类建议做成 user-only，不让 AI 直接看到。

### 第二层：Agent-facing tools

这层不是直接暴露设备原始动作，而是由后端统一提供给 Agent 的稳定工具。

建议示例：

- `get_latest_zone_context(zone_id)`
- `query_zone_history(zone_id, metric, window)`
- `get_latest_zone_image(zone_id)`
- `validate_proposed_action(action)`
- `execute_zone_action(action)`
- `list_recent_runs(zone_id, limit)`

也就是说：

- Agent 看到的是“区域语义”
- 后端看到的是“设备语义”
- 设备执行的是“底层动作语义”

这能避免 Agent 直接面向太多碎片化硬件接口。

## 为什么不建议把所有 raw device tools 直接给 Agent

你最开始设想的是：

- 把硬件 tools 直接放进 Agent 上下文
- 再让 Agent 自主决定是否继续 MCP 调用

这个思路不是不能做，但直接这样做，风险会很快变大：

1. Agent 会看到太多低层动作
2. 冷却时间、审批、幂等会散落在 prompt 里
3. 不同设备型号一多，Agent 工具面会快速膨胀
4. 后续很难把“单盆 demo”演进成“多 zone 平台”

所以更稳的方案是：

- raw MCP tools 保留在 device <-> backend 之间
- Agent 只通过后端工具层访问这些能力

如果你想在 demo 里展示“Agent 也知道底层有哪些硬件能力”，可以把 raw tools 摘要转成上下文说明，但不建议直接把所有 raw tools 当成 Agent 的可执行工具集合。

## 设备端应该优先提供一个“聚合快照”工具

农业场景下，最有价值的 device tool 通常不是“单传感器读取”，而是“一次性拿到当前作物环境事实”。

建议由设备端维护一个本地缓存的快照对象，至少包含：

```json
{
  "ts": "2026-04-20T10:30:00+08:00",
  "site_id": "demo-site-001",
  "zone_id": "zone-a",
  "soil_temperature_c": 22.4,
  "soil_moisture_percent": 37.0,
  "air_temperature_c": 24.6,
  "air_humidity_percent": 61.2,
  "co2_ppm": 842,
  "light_lux": 8300,
  "leaf_temperature_c": 23.5,
  "pump_status": "idle",
  "fill_light_status": "off",
  "fan_level": 0,
  "quality": "good"
}
```

这样带来的好处是：

- 调度器一轮只调一个观测 tool
- Agent 上下文更稳定
- 历史存储结构更统一
- 后面要接新的传感器，只是在快照里补字段

## raw MCP tool 设计建议

### 1. 环境查询

#### `self.crop.get_environment_snapshot`

返回：

- 土壤温度
- 土壤湿度
- 空气温度
- 空气湿度
- CO2
- 光照
- 叶温
- 最近采样时间
- 质量标记

### 2. 执行器状态

#### `self.crop.get_actuator_state`

返回：

- `pump_status`
- `fill_light_status`
- `fill_light_level`
- `fan_status`
- `fan_level`
- `last_irrigation_at`

### 3. 灌溉动作

#### `self.irrigation.dispense_water`

建议参数：

- `duration_sec`
- `reason`

建议不要第一版就用 `ml` 作为参数，因为没有流量计时，`ml` 只是伪精确。第一版建议统一用 `duration_sec`。

#### `self.irrigation.stop`

无参数，立即停泵。

### 4. 补光动作

#### `self.climate.set_fill_light`

建议参数：

- `enabled`
- `brightness_pct`
- `duration_sec`

如果当前硬件只支持开关，不支持 PWM，就先保留：

- `enabled`
- `duration_sec`

### 5. 通风动作

#### `self.climate.set_fan_level`

建议参数：

- `level`
- `duration_sec`

如果当前风扇只能开关，则把 `level` 简化成：

- `enabled`
- `duration_sec`

### 6. 摄像头观察

#### `self.crop.capture_observation`

建议参数：

- `question`

它的职责应该是：

- 采一张图
- 返回图像引用或分析结果

如果当前板型上 USB 摄像头还没打通，可以先做成：

- tool 定义保留
- 在不支持的板型上不注册

## 推荐的后端模块

建议按 `ai_farm` 参考设计，先做一个模块化单体，而不是一开始拆微服务。

```text
backend/
  device_gateway/
  scheduler/
  context_builder/
  decision_service/
  validator/
  run_log/
  dashboard_api/
```

### `device_gateway`

职责：

- 维护设备连接
- 管理 `initialize / tools/list / tools/call`
- 提供统一 `call_tool(device_id, tool_name, args)` 封装

### `scheduler`

职责：

- 周期巡检
- 动作后的延迟复检
- 异常重试

### `context_builder`

职责：

- 读取最新快照
- 汇总历史趋势
- 汇总最近动作
- 汇总最近图像摘要
- 构造 Agent 输入上下文

### `decision_service`

职责：

- 调用云端 Agent
- 强制返回结构化输出
- 不直接做设备调用

### `validator`

职责：

- 校验动作是否合法
- 是否命中冷却时间
- 是否超出单次运行上限
- 是否超出日累计上限
- 是否需要人工确认

### `run_log`

职责：

- 存储每一轮上下文摘要
- 存储 Agent 输出
- 存储实际执行动作
- 存储复检结果

### `dashboard_api`

职责：

- 给页面提供状态
- 给页面提供日志
- 给人工接管入口提供动作 API

## 推荐的调度与决策闭环

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant G as Backend Gateway
    participant D as Device MCP Server
    participant A as Cloud Agent
    participant V as Validator
    participant R as Run Log

    S->>G: start scheduled run
    G->>D: tools/call self.crop.get_environment_snapshot
    D-->>G: snapshot
    opt camera enabled
        G->>D: tools/call self.crop.capture_observation
        D-->>G: image / analysis
    end
    G->>A: context + tool availability + rules summary
    A-->>G: structured proposed action
    G->>V: validate proposed action
    alt allowed
        G->>D: tools/call action tool
        D-->>G: accepted / result
        G->>D: delayed recheck snapshot
        D-->>G: post-action snapshot
    else blocked
        G-->>R: persist blocked run
    end
    G-->>R: persist full run trace
```

## 建议给 Agent 的输入，不是原始协议，而是“上下文包”

建议让后端给 Agent 的是一个结构化 context bundle，而不是让 Agent 自己理解底层设备协议。

示例：

```json
{
  "zone_id": "zone-a",
  "now": "2026-04-20T10:30:00+08:00",
  "latest_snapshot": {
    "soil_moisture_percent": 37.0,
    "air_temperature_c": 24.6,
    "air_humidity_percent": 61.2,
    "co2_ppm": 842,
    "light_lux": 8300,
    "leaf_temperature_c": 23.5
  },
  "recent_history_summary": {
    "soil_moisture_1h_trend": "down",
    "air_temperature_1h_trend": "stable",
    "last_irrigation_at": "2026-04-20T07:12:00+08:00",
    "daily_irrigation_count": 2
  },
  "actuator_state": {
    "pump_status": "idle",
    "fill_light_status": "off",
    "fan_level": 0
  },
  "available_actions": [
    "irrigate",
    "set_fill_light",
    "set_fan_level"
  ],
  "guardrails": {
    "max_irrigation_duration_sec": 12,
    "irrigation_cooldown_minutes": 30,
    "max_daily_irrigation_count": 6
  }
}
```

Agent 输出则建议统一为：

```json
{
  "diagnosis": "soil_moisture_low",
  "confidence": 0.84,
  "proposed_actions": [
    {
      "action": "irrigate",
      "args": {
        "duration_sec": 4
      }
    }
  ],
  "reason": [
    "soil moisture below threshold",
    "last irrigation passed cooldown window"
  ]
}
```

## 必须有的护栏

农业 demo 最大的风险不在 LLM 理解错一句话，而在“硬件一旦真的执行，会不会连着跑、重复跑、跑太久”。

所以至少要有下面这些护栏。

### 后端护栏

- 单次浇水最大时长
- 浇水冷却时间
- 每日累计浇水次数 / 时长上限
- 低电量或设备异常时禁止动作
- 传感器过期或质量异常时禁止动作
- 高风险动作需人工确认

### 设备端护栏

- 泵、灯、风扇都有默认超时关断
- 设备重启后默认恢复到安全关闭状态
- `stop_all_actuators` 永远可调用
- 动作 tool 内部仍要做参数范围校验

### Agent 护栏

- Agent 只能输出结构化建议
- Agent 不能直接持有数据库写权限
- Agent 不能跳过 `validate_action`

## 关于 USB 摄像头的现实建议

当前仓库的 camera 抽象不是只支持板载摄像头。

从 `main/boards/common/esp_video.cc` 看，`esp_video` 已经有：

- DVP
- MIPI CSI
- SPI
- USB UVC

这意味着：

- “USB 摄像头”这条路在架构上是可兼容的
- 但它仍然是强板级、强芯片、强供电的能力

所以更稳的建议是：

- P0 把 camera 当成可选，不阻塞闭环
- 如果目标板已经确定支持 UVC，再把 `capture_observation` 接进来
- 如果目标板暂时不适合接 UVC，则可以在 P1 用单独视觉网关代替

## 为什么推荐 MQTT 作为自主巡检期的控制面

这个 demo 的核心不是“语音交互”，而是“Agent 能在无人发起对话时也主动巡检并控制设备”。

从当前代码看：

- `WebSocket` 默认偏按需打开音频通道
- `MQTT` 更接近常驻控制连接

所以如果你要做：

- 定时巡检
- 空闲时主动拉快照
- 不依赖用户唤醒

更推荐：

- 设备侧走 `MQTT` 控制面
- 后端维护设备会话并发起 MCP 请求

如果必须继续走 WebSocket，就要先把 WebSocket 改成常驻控制通道。

## 针对当前硬件清单的推荐落地顺序

### 第一步：打通环境快照

先接：

- 土壤温湿度
- 空气温湿度
- CO2
- 光照
- 叶温

目标：

- `self.crop.get_environment_snapshot` 可稳定返回

### 第二步：打通灌溉动作

接：

- 水泵
- 单路滴灌

目标：

- `self.irrigation.dispense_water`
- `self.irrigation.stop`
- `self.system.stop_all_actuators`

### 第三步：打通气候调节

接：

- 补光灯
- 风扇

目标：

- `self.climate.set_fill_light`
- `self.climate.set_fan_level`

### 第四步：接入视觉

接：

- USB 摄像头

目标：

- `self.crop.capture_observation`
- 后端把图像摘要纳入 Agent 上下文

## 一句话总结

对这个农业 demo，最稳的架构不是“让云端 Agent 直接看到并调用所有底层硬件 tool”，而是“设备端做 raw MCP server，后端做网关与护栏，Agent 只通过受控工具做决策”；这样既能复用 `xiaozhi-esp32` 现有能力，又能把农业控制真正做成可解释、可审计、可扩展的软硬件闭环。
