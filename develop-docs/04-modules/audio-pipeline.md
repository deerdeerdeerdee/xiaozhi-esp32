---
title: 音频链路深度拆解
status: active
summary: 解释 AudioService 如何组织音频采集、唤醒词检测、语音处理、Opus 编解码、播放队列以及 AEC/VAD/功耗策略。
keywords: [audio-service, audio-pipeline, wake-word, aec, vad, opus, ogg, resampler, power-management]
source_files: [main/audio/audio_service.h, main/audio/audio_service.cc, main/audio/audio_codec.h, main/audio/audio_processor.h, main/audio/processors/afe_audio_processor.cc, main/audio/processors/no_audio_processor.cc, main/audio/wake_word.h, main/audio/wake_words/afe_wake_word.cc, main/audio/wake_words/custom_wake_word.cc, main/audio/wake_words/esp_wake_word.cc, main/audio/demuxer/ogg_demuxer.h, main/assets.cc]
updated: 2026-04-19
---

# 音频链路深度拆解

## 如果你是软件开发者，先这样理解

- `AudioService` 可以先看成一个高并发媒体子系统，而不是普通工具类；它内部是明确的 producer-consumer pipeline。
- 采集、处理、播放拆成多任务和多队列，和后端里把接入、处理、下游输出拆成独立阶段是同一种工程思路。
- 阅读时先抓“输入 -> 处理 -> 输出”的主链路，再看 `AFE / VAD / AEC` 这类音频算法术语。

## 核心结论

- `AudioService` 是音频域的总调度器，负责把音频设备、唤醒词、音频处理器、Opus 编解码和播放队列组合起来。
- 它采用“三任务 + 多队列”模型：采集、播放、编解码分离，避免单任务里同时做 I/O 和算法。
- 上行和下行链路都统一经过 `AudioService`，因此语音交互、提示音播放、音频测试、AEC 都在同一个系统里协调。
- 唤醒词实现不是固定一种，而是由目标芯片和已加载模型共同决定。
- `Application` 不直接处理 PCM，它只控制 `AudioService` 的模式切换，例如“开唤醒、开语音处理、开始播放、重置解码器”。

## 关键文件

- `main/audio/audio_service.*`: 音频总控、任务、队列、模式切换。
- `main/audio/audio_codec.h`: 音频硬件抽象层，封装 I2S 输入输出。
- `main/audio/audio_processor.h`: 语音处理接口。
- `main/audio/processors/afe_audio_processor.cc`: 基于 ESP AFE 的处理器，实现 VAD、NS、AEC。
- `main/audio/processors/no_audio_processor.cc`: 无 AFE 时的直通处理器。
- `main/audio/wake_word.h`: 唤醒词统一接口。
- `main/audio/wake_words/*.cc`: 三种唤醒实现。
- `main/audio/demuxer/ogg_demuxer.h`: OGG/Opus 提示音解封装。
- `main/assets.cc`: 把 `srmodels.bin` 注入 `AudioService`，决定唤醒模型来源。

## 模块定位

从系统职责看，`AudioService` 是 `Application` 下面最重要的子系统之一：

```text
Application
  -> AudioService
     -> AudioCodec
     -> WakeWord
     -> AudioProcessor
     -> Opus Encoder / Decoder
     -> OggDemuxer
```

`Application` 只决定“现在该听、该说、该播、该升级”，真正的音频时序、队列和编解码都在 `AudioService` 内部完成。

## 用 Java Web 背景做一层角色映射

如果你来自 `Java Web` 或常规后端开发背景，可以先把音频模块拆成熟悉的几个角色，而不是直接把它看成“DSP 黑盒”：

| 你熟悉的软件概念 | 在这个项目里的近似对应 | 先怎么理解 |
| --- | --- | --- |
| 一个独立的高并发子系统 | `AudioService` | 管音频采集、处理、编码、播放的总调度器 |
| 接入层 / 输入适配器 | `AudioCodec` | 负责和硬件麦克风、喇叭打交道 |
| 流式处理中间件 | `AudioProcessor` | 对上行 PCM 做清洗、VAD、AEC 等处理 |
| 规则触发器 / 检测器 | `WakeWord` | 监听音频流里的唤醒词事件 |
| 编解码 worker | `OpusCodecTask` | 负责把 PCM 和 Opus 互转 |
| 上下游队列 | `audio_*_queue_` | 让采集、处理、发送、播放解耦 |
| 上层编排者 | `Application` | 只切模式，不碰 PCM 处理细节 |

最值得先记住的是：

- `AudioService` 不是“某个音频算法类”。
- 它更像一个设备侧媒体运行时。
- 里面的算法、唤醒词、编解码、播放，只是这个运行时里的几个处理阶段。

## 第一次读源码时的最小抓手

第一次看 `audio/`，建议不要从某个唤醒词实现开始啃。最推荐先盯下面 8 个入口：

1. `main/audio/audio_service.h`
2. `main/audio/audio_service.cc` 里的 `Initialize()`
3. `main/audio/audio_service.cc` 里的 `Start()`
4. `main/audio/audio_service.cc` 里的 `AudioInputTask()`
5. `main/audio/audio_service.cc` 里的 `OpusCodecTask()`
6. `main/audio/audio_service.cc` 里的 `EnableWakeWordDetection()`
7. `main/audio/audio_service.cc` 里的 `EnableVoiceProcessing()`
8. `main/application.cc` 里的 `Initialize()` / `HandleWakeWordDetectedEvent()`

这样读的原因很简单：

- `audio_service.h` 回答“音频子系统对外到底暴露什么能力”
- `Initialize()` 回答“音频子系统启动时把哪些部件装起来”
- `Start()` 回答“真正跑起来时创建了哪些任务”
- `AudioInputTask()` 回答“麦克风数据是怎么被分发的”
- `OpusCodecTask()` 回答“PCM 和 Opus 是在哪里互转的”
- `EnableWakeWordDetection()` / `EnableVoiceProcessing()` 回答“`Application` 切状态时，音频子系统内部到底切了什么”
- `application.cc` 里的两个入口回答“音频子系统怎样反向影响上层状态机”

如果你先把这 8 个点读顺，后面再去看 `AfeWakeWord`、`CustomWakeWord`、`AfeAudioProcessor`，难度会下降很多。

## 第一次阅读时不要卡住的点

下面这些词第一次看时，只要知道“它们属于哪一层”就够，不要先深挖：

- `AFE`
  - 先把它当成 ESP 提供的音频前处理框架
- `VAD`
  - 先把它当成“有没有人在说话”的检测信号
- `AEC`
  - 先把它当成“消回声”的能力，不用先研究实现细节
- `WakeNet` / `MultiNet`
  - 先把它们当成两种不同的唤醒/命令词模型路线
- `esp_ae_rate_cvt`
  - 先把它当成重采样工具
- `Opus`
  - 先把它当成音频传输格式，而不是先研究编码参数

第一次读音频模块，最应该抓的不是算法名词，而是：

- 音频数据从哪里进来
- 进来之后走了哪条分支
- 什么情况下进唤醒词，什么情况下进语音处理
- 最终是谁把音频送给 `Application` 和 `Protocol`

## 用一条“从唤醒词到开始上传音频”链路串着读

如果你更习惯像排查后端请求链路那样读代码，最适合先顺下面这条：

```text
Application::HandleStateChangedEvent()
  -> AudioService::EnableWakeWordDetection(true)

AudioInputTask
  -> ReadAudioData()
  -> wake_word_->Feed(data)
  -> on_wake_word_detected callback
  -> Application 收到 MAIN_EVENT_WAKE_WORD_DETECTED
  -> HandleWakeWordDetectedEvent()
  -> EncodeWakeWord()
  -> ContinueWakeWordInvoke()
  -> EnableVoiceProcessing(true)

AudioInputTask
  -> audio_processor_->Feed(...)
  -> AudioProcessor 输出 60ms PCM
  -> audio_encode_queue_
  -> OpusCodecTask 编码
  -> audio_send_queue_
  -> Application::PopPacketFromSendQueue()
  -> Protocol::SendAudio()
```

这条链路非常适合建立第一层理解，因为它把音频模块最关键的四件事都串起来了：

- 音频模式切换
- 唤醒词检测
- PCM 到 Opus 的编码路径
- `AudioService` 和 `Application` / `Protocol` 的边界

你把这条链路看顺以后，再去看“服务端 TTS 怎么播放回来”就容易很多。

## 三任务并发模型

`AudioService::Start()` 会启动三个核心任务：

| 任务 | 优先级 | 责任 |
| --- | --- | --- |
| `AudioInputTask` | 8 | 从硬件读 PCM，并分发给唤醒词或语音处理器 |
| `AudioOutputTask` | 4 | 把待播 PCM 送给硬件输出 |
| `OpusCodecTask` | 2 | 统一处理 Opus 编码和解码 |

### 为什么这样拆

- 输入和输出都可能阻塞硬件 I/O，不适合和编解码混在一起。
- Opus 编解码比较耗 CPU，单独放 worker task 更稳定。
- `Application` 不需要感知音频线程细节，只消费上行发送队列和控制模式。

## 队列模型

`AudioService` 内部的关键队列如下：

| 队列 | 数据类型 | 方向 | 作用 |
| --- | --- | --- | --- |
| `audio_encode_queue_` | PCM frame | 上行 | 等待编码为 Opus |
| `audio_send_queue_` | Opus packet | 上行 | 等待 `Application` 发给服务端 |
| `audio_decode_queue_` | Opus packet | 下行 | 等待解码为 PCM |
| `audio_playback_queue_` | PCM frame | 下行 | 等待喇叭播放 |
| `audio_testing_queue_` | Opus packet | 测试 | 录音测试完成后回灌播放 |
| `timestamp_queue_` | timestamp | AEC | 服务端 AEC 下把下行播放时间戳回灌到上行 |

一个关键设计是：主存储队列尽量放 Opus 包而不是 PCM，减轻内存压力。

## 上行链路

正常对话时的上行流程如下：

```text
MIC
 -> AudioCodec::InputData()
 -> AudioInputTask
 -> AudioProcessor::Feed()
 -> AudioProcessor 输出 60ms PCM
 -> audio_encode_queue_
 -> OpusCodecTask 编码
 -> audio_send_queue_
 -> Application::PopPacketFromSendQueue()
 -> Protocol::SendAudio()
```

### 关键细节

- `ReadAudioData()` 会尽量把输入统一整理为 `16kHz`，这是语音处理和 Opus 上行的基线采样率。
- 如果硬件输入采样率不是 `16kHz`，会先走 `input_resampler_`。
- `AfeAudioProcessor` 的输出最终被切成与 `OPUS_FRAME_DURATION_MS` 一致的 60ms 帧，再进入编码队列。
- `Application` 不是被动轮询，而是依赖 `on_send_queue_available` 回调触发 `MAIN_EVENT_SEND_AUDIO`。

## 下行链路

服务端 TTS 音频的本地播放流程如下：

```text
Protocol 收到 Opus
 -> Application::OnIncomingAudio()
 -> AudioService::PushPacketToDecodeQueue()
 -> OpusCodecTask 解码
 -> 必要时 output_resampler_
 -> audio_playback_queue_
 -> AudioOutputTask
 -> AudioCodec::OutputData()
 -> Speaker
```

### 关键细节

- 只有设备处于 `speaking` 状态时，`Application` 才会把下行音频交给 `AudioService`。
- 服务端采样率和本地输出采样率不一致时，会动态重建 Opus 解码器和输出重采样器。
- `ResetDecoder()` 会同时清空解码、播放、测试和时间戳队列，用来在状态切换时快速截断旧音频。

## 提示音与本地音频播放

`PlaySound()` 走的是一条特殊但很重要的本地播放路径：

```text
内置 OGG 字节流
 -> OggDemuxer
 -> 产出 Opus packet
 -> PushPacketToDecodeQueue(wait = true)
 -> 复用普通下行解码和播放链路
```

这说明提示音、激活码播报、升级提示等并没有单独做 PCM 播放器，而是复用了统一的 Opus 下行链路。

如果用后端系统的视角理解：

- 提示音播放不是另一套播放器
- 它更像“把本地资源伪装成一段标准下行音频流”
- 然后复用和服务端 TTS 一样的解码、播放通道

## 音频模式切换

`AudioService` 对外暴露了四个最重要的控制开关：

| 方法 | 作用 |
| --- | --- |
| `EnableWakeWordDetection(bool)` | 开关唤醒词检测 |
| `EnableVoiceProcessing(bool)` | 开关语音处理链路 |
| `EnableAudioTesting(bool)` | 开关录音测试模式 |
| `EnableDeviceAec(bool)` | 开关设备侧 AEC |

### 1. 唤醒词模式

打开 `EnableWakeWordDetection(true)` 时：

- 首次会初始化唤醒词引擎
- 重置输入重采样器，避免前一模式残留缓存导致 feed size 不匹配
- 启动 wake word runner，并设置 `AS_EVENT_WAKE_WORD_RUNNING`

关闭时会停止引擎并清空运行位。

### 2. 语音处理模式

打开 `EnableVoiceProcessing(true)` 时：

- 首次初始化 `AudioProcessor`
- 先 `ResetDecoder()`，避免旧播放队列影响会话开始
- 设置 `audio_input_need_warmup_`，给输入链路一个短暂预热时间
- 同样重置输入重采样器
- 启动处理器，设置 `AS_EVENT_AUDIO_PROCESSOR_RUNNING`

这解释了为什么切入 listening 态前经常伴随一次解码器重置。

### 3. 录音测试模式

录音测试不会直接把 PCM 原样播放，而是：

- 先把录到的音频编码成 Opus 放入 `audio_testing_queue_`
- 关闭测试时把 `audio_testing_queue_` 整体转移给 `audio_decode_queue_`
- 再复用普通下行解码/播放链路回放

这意味着录音测试本质上是在验证“采集 + 编码 + 解码 + 播放”整条链路，而不是只测麦克风。

这个点对二开很重要，因为它意味着：

- 录音测试不是一个“孤立的小工具”
- 它实际覆盖的是音频主链路的大部分关键环节
- 后续如果你改了编码参数、播放队列或解码链路，录音测试会成为一个很好的回归验证入口

## AFE、VAD、AEC 的关系

### `AfeAudioProcessor`

启用 `CONFIG_USE_AUDIO_PROCESSOR` 时，`AudioProcessor` 实现是 `AfeAudioProcessor`。它基于 ESP AFE，承担：

- 语音前处理
- VAD 状态检测
- 可选噪声抑制
- 可选设备侧 AEC

### VAD

`AfeAudioProcessor::AudioProcessorTask()` 会监听 `res->vad_state`：

- `VAD_SPEECH` -> `on_vad_change(true)`
- `VAD_SILENCE` -> `on_vad_change(false)`

`AudioService` 再把这个状态回传给 `Application`，后者用于更新 `voice_detected_` 和 LED 反馈。

### 设备侧 AEC

`EnableDeviceAec(true)` 最终会调用 `AfeAudioProcessor::EnableDeviceAec(true)`。

有一个重要细节：

- 开启设备侧 AEC 时，AFE 会关闭 VAD、开启 AEC
- 关闭设备侧 AEC 时，AFE 会关闭 AEC、重新启用 VAD

这说明设备侧 AEC 和 VAD 并不是完全独立的两个开关。

### 服务端 AEC

启用 `CONFIG_USE_SERVER_AEC` 时：

1. `AudioOutputTask` 在播放下行音频时记录 `task->timestamp`
2. 这些时间戳进入 `timestamp_queue_`
3. 上行 PCM 进入 `PushTaskToEncodeQueue()` 时，从 `timestamp_queue_` 取一个时间戳附加到即将发送的上行音频包

这条时间戳回灌链路就是服务端 AEC 的关键上下文。

## 唤醒词实现矩阵

`AudioService::SetModelsList()` 会根据芯片和模型内容选择唤醒实现。

### 选择规则

- `ESP32S3 / ESP32P4`
  - 若模型里有 `ESP_MN_PREFIX`，选择 `CustomWakeWord`
  - 否则若有 `ESP_WN_PREFIX`，选择 `AfeWakeWord`
  - 否则不启用唤醒
- 其他芯片
  - 若有 `ESP_WN_PREFIX`，选择 `EspWakeWord`
  - 否则不启用唤醒

### 三种实现的差异

| 实现 | 适用场景 | 检测方式 | 是否支持导出唤醒前音频 |
| --- | --- | --- | --- |
| `CustomWakeWord` | S3/P4 且有 Multinet 命令模型 | 命令词识别 | 支持 |
| `AfeWakeWord` | S3/P4 且有 WakeNet 模型 | AFE 内部唤醒检测 | 支持 |
| `EspWakeWord` | 非 S3/P4 平台 | 传统 WakeNet | 不支持 |

### `CustomWakeWord`

- 既可来自 `CONFIG_CUSTOM_WAKE_WORD`，也可来自资产分区 `index.json`
- 使用 `multinet` 命令词识别，不是单纯的 WakeNet
- 命中后会把文本展示词记到 `last_detected_wake_word_`

### `AfeWakeWord`

- 通过 AFE 的 `fetch_with_delay()` 返回的 `wakeup_state` 检测
- 会维护约 2 秒的 PCM 环形片段，用于后续编码上传

### `EspWakeWord`

- 逻辑最简单，直接走传统 `detect()`
- `EncodeWakeWordData()` 和 `GetWakeWordOpus()` 实际为空实现
- 这意味着某些平台上即使能检测唤醒词，也不能上传唤醒前音频片段

## 唤醒前音频片段怎么上传

`AfeWakeWord` 和 `CustomWakeWord` 都支持：

1. 平时持续缓存最近约 2 秒 PCM
2. 唤醒命中后停止检测
3. `EncodeWakeWordData()` 异步把缓存 PCM 编码成一串 Opus 包
4. `GetWakeWordOpus()` 逐包吐出数据，最后用一个空包作为结束标记

这个设计和 `Application::ContinueWakeWordInvoke()` 配合，允许设备把“唤醒瞬间前后的音频上下文”发给服务端。

## 音频设备抽象

`AudioCodec` 是音频硬件抽象层，向上提供：

- 输入/输出开关
- 音量和增益
- 输入/输出采样率
- 单/双声道信息
- 是否全双工
- 是否带参考声道

对 `AudioService` 来说，板级差异应尽量止步于 `AudioCodec` 实现层。只要 `InputData()` / `OutputData()` 行为稳定，上层链路不应感知具体 codec 芯片。

如果你来自软件开发背景，可以先把 `AudioCodec` 当成：

- “音频硬件 HAL”
- 或者“设备侧的音频 driver facade”

这层最重要的职责不是做业务决策，而是把真实硬件差异压到统一输入/输出接口后面。

## 重采样策略

存在两类重采样：

### 输入重采样

- 发生在 `ReadAudioData()`
- 目标是把硬件输入统一成 `16kHz`
- 这是上行处理、唤醒词、Opus 编码的基础

### 输出重采样

- 发生在 `OpusCodecTask` 解码之后
- 当服务端采样率与本地喇叭输出采样率不同才启用
- 会随解码器配置变化动态重建

## 功耗策略

`AudioService` 有一套独立的输入/输出电源门控逻辑：

- 首次录音或播放时，会自动打开对应的 codec 输入或输出
- `audio_power_timer_` 周期检查最近输入/输出时间
- 超过 `AUDIO_POWER_TIMEOUT_MS` 后会关闭闲置通道
- 若是全双工且输入仍活跃，会保留输出时钟，避免部分板型 RX 卡死

这说明音频域本身就带了一层细粒度省电策略，不完全依赖 `Application` 的全局功耗模式。

## 与 `Application` 的协作边界

`Application` 和 `AudioService` 的边界可以概括为：

- `Application` 决定模式
- `AudioService` 负责执行

具体来说：

- `Application` 调 `EnableWakeWordDetection()` / `EnableVoiceProcessing()` / `ResetDecoder()`
- `AudioService` 负责跑任务、管队列、做编码和播放
- `Application` 只从 `audio_send_queue_` 取包，不碰 PCM 内部细节

这个边界很重要。后续二开时，如果你发现自己准备在 `Application` 里直接处理 PCM，通常说明层次已经开始混乱。

再压缩成一句更适合记忆的话：

- `Application` 决定“什么时候听和说”
- `AudioService` 决定“怎么把声音处理成可传输、可播放的数据”
- `AudioCodec` 决定“怎么和真实音频硬件打交道”

## 二次开发落点

### 适合改 `AudioService` / `audio/` 的场景

- 更换上行帧长、缓冲策略、编码参数
- 接入新的 VAD / NS / AEC 算法
- 自定义唤醒词引擎
- 修改录音测试或本地提示音播放机制
- 优化功耗和延迟

### 不适合直接改 `AudioService` 的场景

- 业务状态切换规则
- 服务端消息协议
- UI 状态同步

这些应该改在 `Application` 或协议层。

## 风险点与待确认

- `AudioInputTask` 同时服务唤醒和语音处理，两者 feed size 可能不同，所以代码里专门重置输入重采样器；这块后续若改采样策略，极易引入边界 bug。
- `OpusCodecTask` 同时负责编码和解码，当前用同一个 worker 做双向处理，后续若增加更重的本地音频能力，可能成为瓶颈。
- `ResetDecoder()` 会清空 `audio_testing_queue_`，如果未来测试模式与普通会话并存，需要重新设计隔离策略。
- `CustomWakeWord` / `AfeWakeWord` 的唤醒片段编码是额外开任务异步完成的，若后续把唤醒片段做得更长，需要重新评估内存占用。

## 一句话总结

`Application` 决定设备什么时候听和说，`AudioService` 决定它具体怎么听、怎么说、怎么省电、怎么把声音变成可传输的数据。
