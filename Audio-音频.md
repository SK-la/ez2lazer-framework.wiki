# 音频 / Audio

[← 首页](Home) · 中文 | [English ↓](#english)

本页列出 ez fw 在音频层的**新增 API**、**需要迁移的改动**与**零改收益**，并给出对应源码目录。不含代码示例。

> 分类标签：**新增** / **迁移** / **零改**。

---

## 中文

### 目录与命名空间

| 命名空间 | 目录 | 内容 |
|---|---|---|
| `osu.Framework.Audio.Asio` | `osu.Framework/Audio/Asio/` | ASIO 设备管理与格式选项 |
| `osu.Framework.Audio.EzLatency` | `osu.Framework/Audio/EzLatency/` | 延迟测量框架、输出模式枚举、声学探针 |
| `osu.Framework.Audio.Wasapi` | `osu.Framework/Audio/Wasapi/` | Windows 默认输出的 NAudio 实现与诊断 |
| `osu.Framework.Audio.Mixing.Wasapi` | `osu.Framework/Audio/Mixing/Wasapi/` | WASAPI 混音器（原型） |
| `osu.Framework.Audio.Sample.Wasapi` | `osu.Framework/Audio/Sample/Wasapi/` | WASAPI 样本通道（原型） |
| `osu.Framework.Audio.Host` / `osu.Framework.Audio.Windows` | `osu.Framework/Audio/Host/`、`osu.Framework/Audio/Windows/` | 跨平台设备播放格式只读查询 |
| `osu.Framework.Audio` | `osu.Framework/Audio/` | `AudioOutputDefaults`、`IAudioBackend` |

### 新增 API

| API | 命名空间 | 用途 |
|---|---|---|
| `EzAsioDeviceManager`（静态） | `Audio.Asio` | ASIO 设备的初始化、启动、释放、能力探测与全局面重配置；含采样率/位深/缓冲换算、虚拟宿主预热、状态查询 |
| `EzAsioFormatOption`（`readonly struct`） | `Audio.Asio` | 表示一个「采样率 + 位深」组合，含常用采样率与受支持位深常量 |
| `AudioOutputMode`（`enum`） | `Audio.EzLatency` | 统一输出后端：`Default`、`WasapiShared`、`WasapiExclusive`、`Asio` |
| `AudioOutputDefaults`（静态） | `Audio` | 集中定义音频默认值：默认/次选采样率、ASIO 缓冲、WASAPI 独占缓冲与周期、NAudio 目标延迟与 MMCSS 任务名 |
| `IAudioBackend` | `Audio` | 可选音频后端的抽象：初始化、切换设备、设备时间、硬件时间戳、调试信息 |
| `NAudioWasapiOutput` | `Audio.Wasapi` | Windows 默认输出实现：BASS 解码混音器 + NAudio shared WASAPI 写入器，低延迟/事件同步/MMCSS 协商 |
| `BassMixerWaveProvider` | `Audio.Wasapi` | 把 BASS 解码混音器拉成 NAudio `IWaveProvider`，并在拉取点挂接 `WasapiReadStats` 与 EzLatency |
| `WasapiReadStats`（静态） | `Audio.Wasapi` | NAudio 渲染线程拉取间隔/请求拍数的挂钟统计，默认关闭，含 `Snapshot` 结构 |
| `WasapiAudioBackend` | `Audio.Wasapi` | 保留的硬件时间戳实验后端（默认播放已改走 NAudio） |
| `WasapiAudioMixer` / `SampleWasapi` / `SampleChannelWasapi` / `SampleWasapiFactory` / `TrackWasapi` | `Audio.Mixing.Wasapi`、`Audio.Sample.Wasapi`、`Audio.Track` | WASAPI 原型后端的最小实现；解码未完成，官方路径不选用 |
| `HostAudioFormatQuery`（静态） | `Audio.Host` | 跨平台只读查询设备上报的播放格式（不做候选探测） |
| `HostDeviceMatcher`（静态） | `Audio.Host` | 把逻辑设备名（如 ASIO）映射到 BASS 播放设备名 |
| `WindowsAudioFormatQuery`（静态） | `Audio.Windows` | Windows Core Audio 端点解析与格式查询 |
| `LinuxHostAudioFormatQuery` / `MacOSHostAudioFormatQuery` | `Audio.Host` | PulseAudio/PipeWire、Core Audio 的只读格式查询 |

#### EzLatency 延迟测量框架

| API | 用途 |
|---|---|
| `EzLatencyManager` | 延迟测量总入口（`GLOBAL` 单例），桥接输入/判定/播放/硬件时间戳；含运行开关、声学阈值、统计读写、游戏内测试会话、记录器工厂 |
| `EzLatencyAnalyzer` | 单槽无锁地记录「输入→判定→播放」时间戳，并在超时后补全记录 |
| `EzLatencyService` | 进程级测量记录总线（`Instance` 单例 + `OnMeasurement`） |
| `EzLatencyRecord` | 单条测量记录（各阶段时间戳、差值、数据载荷、完成标志） |
| `EzLatencyStatistics` | 聚合统计 DTO（均值/极值、声学往返、记录数） |
| `EzLatencyInputData` / `EzLatencyHardwareData` | 输入侧与硬件时间戳侧的结构化载荷 |
| `IEzLatencyTracker` / `BasicEzLatencyTracker` | 追踪器抽象与基础实现（`Start`/`Stop`/`SetSampleRate`/`OnMeasurement`） |
| `IEzLatencyPlayback` | 测试音播放抽象（`PlayTestTone`/`StopTestTone`/`SetSampleRate`） |
| `IEzLatencyLogger` / `EzLoggerAdapter` | 记录落盘抽象与默认适配器 |
| `IHwTimestampProvider` / `NullHwTimestampProvider` | 硬件时间戳提供者与默认空实现 |
| `AcousticClosedLoopProbe` | WASAPI loopback 回环 + RMS 阈值的声学检测探针（仅 Windows） |
| `OutputPathAcousticProbe` | 在输出驱动拉取点做 RMS 检测的「输入→声学」探针 |
| `AcousticLevelMath`（静态） | RMS 计算与采样格式枚举（`IeeeFloat32`/`Pcm16`/`Unsupported`） |
| `DigitalLevelDetector` | 上面两个探针共用的 Arm/忽略窗/RMS 逻辑 |

### 修改的上游类型

| 类型 | 标签 | 说明 |
|---|---|---|
| `AudioManager` | 新增 | 新增 Bindable：`SampleRate`、`AsioBufferSize`、`AsioBitDepth`、`AsioUseExternalPCM`；新增事件：`OnAsioDeviceInitialized`、`OnAsioDeviceConfigurationChanged`、`OnAsioOutputUnavailable`；新增方法：`SetPreferredAsioSampleRate`、`SetAsioBufferSize`、`SetAsioFormat`、`SetAsioUseExternalPCM`、`ReloadCurrentAudioDevice`、`GetAsioSupportedFormats`、`GetAsioSupportedBufferSizes`、`ConfigureAsioVirtualHostWarmUpNamePatterns`、`RequestAsioCapabilitiesRefresh`、`IsAsioOutputActive`、`GetOutputDeviceStatusNote`、`GetAsioStatusNote`；新增记录结构 `WindowsOutputRuntimeInfo`、`AsioStatusNote` |
| `AudioManager.AudioDeviceNames` / `AudioDevice` | **迁移** | Windows 上设备名现在会带 ` (WASAPI Exclusive)`、` (ASIO)` 后缀条目；假定其为纯 BASS 名的逻辑需适配；旧值 ` (BASS)` / ` (WASAPI Shared)` 会被自动迁移回写 |
| Windows 默认输出 | **迁移** | Default 输出改为 NAudio shared WASAPI（BASS 仅做解码），音频同步偏移可能与历史不同，需重新校准 |
| `AudioThread` | 迁移（内部） | `InitDevice` 签名改为携带 `AudioOutputMode`、期望采样率与位深；仅供框架内部/友元使用 |
| `AudioThread.AmplitudeProcessingHz` | 零改 | 振幅分析频率与音频控制频率解耦，低延迟下控制可高频运行、分析按刷新率节流 |
| `BassAudioMixer` | 零改 | 使用全局混音器实际采样率创建，避免采样率不匹配；在加通道时 best-effort 采集硬件时间戳 |
| `BassAmplitudeProcessor` | 零改 | 振幅/FFT 不再每音频帧执行，按 `AmplitudeProcessingHz` 节流，并产出时域波形数据 |
| `ChannelAmplitudes` | 新增（源兼容） | 新增 `WAVEFORM_SIZE` 常量与 `WaveformSamples`（时域 PCM 采样，供环形波形可视化）；构造函数新增可选波形参数 |
| `SampleChannel` | 零改 | `Play()` 时上报 EzLatency 播放事件（开关关闭时零开销） |
| `SampleChannelBass` / `TrackBass` | 零改 | 增加混音器空值守卫、调整启动时序，修复设备切换/初始化顺序导致的异常 |
| `SampleStore` | 零改 | 引入 LRU 样本缓存（`MaxCachedSamples`，默认 2048），按需淘汰不可用工厂，降低常驻内存 |
| `SampleBassFactory` | 零改 | 新增可淘汰判定，配合 `SampleStore` LRU |

### 配置键与默认值

| 名称 | 位置 | 类型 | 默认 | 说明 |
|---|---|---|---|---|
| `FrameworkSetting.AsioUseExternalPCM` | `Configuration/FrameworkConfigManager.cs` | 新增枚举成员 | `false` | 唯一新增的 `framework.ini` 键，绑定 `AudioManager.AsioUseExternalPCM` |
| `AudioManager.SampleRate` | `Audio/AudioManager.cs` | `Bindable<int>` | `48000` | ASIO 采样率，不入框架 ini，宿主自行持久化 |
| `AudioManager.AsioBufferSize` | 同上 | `Bindable<int>` | `128` | ASIO 缓冲，同上 |
| `AudioManager.AsioBitDepth` | 同上 | `Bindable<int>` | `24` | 仅允许 16/24，同上 |
| `EzLatencyManager.Enabled` | `Audio/EzLatency/EzLatencyManager.cs` | `BindableBool` | `false` | 运行时开关，非 ini 键 |
| `WasapiReadStats.Enabled` | `Audio/Wasapi/WasapiReadStats.cs` | 静态 `bool` | `false` | 诊断采集开关，非 ini 键 |
| `FrameworkSetting.AudioDevice` / `AudioUseExperimentalWasapi` | 上游已有 | — | — | 值语义扩展：新增 ` (WASAPI Exclusive)`、` (ASIO)` 后缀 |

### 一句话结论

- **新增**：完整 ASIO 链路、EzLatency 测量框架、声学闭环、跨平台设备格式查询、可插拔 `IAudioBackend`。
- **迁移**：设备名后缀语义、Windows 默认输出实现变更、`AudioThread.InitDevice`（内部）。
- **零改**：更低且更稳的默认延迟、振幅分析节流、样本 LRU、混音器空值防护。

---

<a id="english"></a>

## English

### Namespaces

| Namespace | Folder | Contents |
|---|---|---|
| `osu.Framework.Audio.Asio` | `osu.Framework/Audio/Asio/` | ASIO device manager and format option |
| `osu.Framework.Audio.EzLatency` | `osu.Framework/Audio/EzLatency/` | Latency measurement framework, output mode enum, acoustic probes |
| `osu.Framework.Audio.Wasapi` | `osu.Framework/Audio/Wasapi/` | NAudio-based default Windows output and diagnostics |
| `osu.Framework.Audio.Mixing.Wasapi` | `osu.Framework/Audio/Mixing/Wasapi/` | WASAPI mixer (prototype) |
| `osu.Framework.Audio.Sample.Wasapi` | `osu.Framework/Audio/Sample/Wasapi/` | WASAPI sample channel (prototype) |
| `osu.Framework.Audio.Host` / `osu.Framework.Audio.Windows` | `osu.Framework/Audio/Host/`, `osu.Framework/Audio/Windows/` | Cross-platform read-only playback-format queries |
| `osu.Framework.Audio` | `osu.Framework/Audio/` | `AudioOutputDefaults`, `IAudioBackend` |

### Added APIs

| API | Namespace | Purpose |
|---|---|---|
| `EzAsioDeviceManager` (static) | `Audio.Asio` | ASIO device init/start/release, capability probing and global reconfiguration; sample-rate/bit-depth/buffer helpers, virtual-host warm-up, status queries |
| `EzAsioFormatOption` (`readonly struct`) | `Audio.Asio` | A supported "sample rate + bit depth" pair with common-rate and supported-depth constants |
| `AudioOutputMode` (`enum`) | `Audio.EzLatency` | Unified output backend: `Default`, `WasapiShared`, `WasapiExclusive`, `Asio` |
| `AudioOutputDefaults` (static) | `Audio` | Central audio defaults: primary/secondary sample rate, ASIO buffer, WASAPI exclusive buffer/period, NAudio target latency and MMCSS task name |
| `IAudioBackend` | `Audio` | Abstraction for optional audio backends: init, device switch, device time, hardware timestamps, debug info |
| `NAudioWasapiOutput` | `Audio.Wasapi` | Windows default output: BASS decode mixer + NAudio shared WASAPI writer with low-latency/event-sync/MMCSS negotiation |
| `BassMixerWaveProvider` | `Audio.Wasapi` | Exposes the BASS decode mixer as an NAudio `IWaveProvider`; hooks `WasapiReadStats` and EzLatency at the pull point |
| `WasapiReadStats` (static) | `Audio.Wasapi` | Wall-clock stats of NAudio render-thread pull gaps/periods, off by default; includes `Snapshot` |
| `WasapiAudioBackend` | `Audio.Wasapi` | Retained hardware-timestamp prototype (default playback now uses NAudio) |
| `WasapiAudioMixer` / `SampleWasapi` / `SampleChannelWasapi` / `SampleWasapiFactory` / `TrackWasapi` | `Audio.Mixing.Wasapi`, `Audio.Sample.Wasapi`, `Audio.Track` | Minimal WASAPI prototype backend; decoding incomplete, not used by the official path |
| `HostAudioFormatQuery` (static) | `Audio.Host` | Cross-platform read-only query of device-reported playback formats |
| `HostDeviceMatcher` (static) | `Audio.Host` | Maps a logical device name (e.g. ASIO) to a host BASS playback device name |
| `WindowsAudioFormatQuery` (static) | `Audio.Windows` | Windows Core Audio endpoint resolution and format queries |
| `LinuxHostAudioFormatQuery` / `MacOSHostAudioFormatQuery` | `Audio.Host` | Read-only format queries for PulseAudio/PipeWire and Core Audio |

#### EzLatency measurement framework

| API | Purpose |
|---|---|
| `EzLatencyManager` | Central facade (`GLOBAL` singleton) wiring input/judge/playback/hardware timestamps; runtime toggle, acoustic threshold, statistics, in-game test sessions, logger factory |
| `EzLatencyAnalyzer` | Lock-free single-slot recorder of input→judge→playback timestamps with timeout completion |
| `EzLatencyService` | Process-wide measurement bus (`Instance` + `OnMeasurement`) |
| `EzLatencyRecord` | One measurement record (stage timestamps, deltas, payloads, completion flag) |
| `EzLatencyStatistics` | Aggregated statistics DTO (means/extremes, acoustic roundtrip, counts) |
| `EzLatencyInputData` / `EzLatencyHardwareData` | Structured payloads for input and hardware timestamps |
| `IEzLatencyTracker` / `BasicEzLatencyTracker` | Tracker abstraction and basic implementation |
| `IEzLatencyPlayback` | Test-tone playback abstraction |
| `IEzLatencyLogger` / `EzLoggerAdapter` | Record sink abstraction and default adapter |
| `IHwTimestampProvider` / `NullHwTimestampProvider` | Hardware timestamp provider and default no-op |
| `AcousticClosedLoopProbe` | WASAPI loopback + RMS-threshold acoustic detection (Windows only) |
| `OutputPathAcousticProbe` | Driver-pull-point RMS probe for "input→acoustic" |
| `AcousticLevelMath` (static) | RMS math and sample-format enum |
| `DigitalLevelDetector` | Shared arm/ignore-window/RMS logic for both probes |

### Modified upstream types

| Type | Class | Notes |
|---|---|---|
| `AudioManager` | Added | New bindables `SampleRate`, `AsioBufferSize`, `AsioBitDepth`, `AsioUseExternalPCM`; events `OnAsioDeviceInitialized`, `OnAsioDeviceConfigurationChanged`, `OnAsioOutputUnavailable`; methods `SetPreferredAsioSampleRate`, `SetAsioBufferSize`, `SetAsioFormat`, `SetAsioUseExternalPCM`, `ReloadCurrentAudioDevice`, `GetAsioSupportedFormats`, `GetAsioSupportedBufferSizes`, `ConfigureAsioVirtualHostWarmUpNamePatterns`, `RequestAsioCapabilitiesRefresh`, `IsAsioOutputActive`, `GetOutputDeviceStatusNote`, `GetAsioStatusNote`; record structs `WindowsOutputRuntimeInfo`, `AsioStatusNote` |
| `AudioManager.AudioDeviceNames` / `AudioDevice` | **Migrate** | On Windows device names now include ` (WASAPI Exclusive)` and ` (ASIO)` suffixed entries; logic assuming bare BASS names must adapt. Legacy ` (BASS)` / ` (WASAPI Shared)` values are auto-migrated |
| Windows default output | **Migrate** | Default output is now NAudio shared WASAPI (BASS decodes only); sync offset may differ from history and may need re-calibration |
| `AudioThread` | Migrate (internal) | `InitDevice` signature now carries `AudioOutputMode`, preferred sample rate and bit depth; internal/friend only |
| `AudioThread.AmplitudeProcessingHz` | Drop-in | Amplitude analysis is decoupled from audio-control rate; low-latency control can run fast while analysis is throttled |
| `BassAudioMixer` | Drop-in | Created with the global mixer's actual sample rate to avoid mismatch; best-effort hardware timestamps when adding channels |
| `BassAmplitudeProcessor` | Drop-in | Amplitude/FFT no longer runs every audio frame; throttled by `AmplitudeProcessingHz` and produces time-domain waveform data |
| `ChannelAmplitudes` | Added (source-compatible) | New `WAVEFORM_SIZE` constant and `WaveformSamples` time-domain PCM for ring-waveform visuals; ctor gained an optional waveform parameter |
| `SampleChannel` | Drop-in | Reports EzLatency playback events on `Play()` (zero cost when disabled) |
| `SampleChannelBass` / `TrackBass` | Drop-in | Mixer null guards and start-ordering fixes for device-switch/init races |
| `SampleStore` | Drop-in | LRU sample cache (`MaxCachedSamples`, default 2048) evicting unusable factories to bound memory |
| `SampleBassFactory` | Drop-in | New evictability check used by the `SampleStore` LRU |

### Configuration keys and defaults

| Name | Location | Type | Default | Notes |
|---|---|---|---|---|
| `FrameworkSetting.AsioUseExternalPCM` | `Configuration/FrameworkConfigManager.cs` | Added enum member | `false` | Only new `framework.ini` key; bound to `AudioManager.AsioUseExternalPCM` |
| `AudioManager.SampleRate` | `Audio/AudioManager.cs` | `Bindable<int>` | `48000` | ASIO sample rate; not persisted in framework ini |
| `AudioManager.AsioBufferSize` | same | `Bindable<int>` | `128` | ASIO buffer; not persisted |
| `AudioManager.AsioBitDepth` | same | `Bindable<int>` | `24` | 16/24 only; not persisted |
| `EzLatencyManager.Enabled` | `Audio/EzLatency/EzLatencyManager.cs` | `BindableBool` | `false` | Runtime toggle, not an ini key |
| `WasapiReadStats.Enabled` | `Audio/Wasapi/WasapiReadStats.cs` | static `bool` | `false` | Diagnostic toggle, not an ini key |

### Summary

- **Added**: full ASIO path, EzLatency framework, acoustic closed loop, cross-platform device format queries, pluggable `IAudioBackend`.
- **Migrate**: device-name suffix semantics, Windows default output change, `AudioThread.InitDevice` (internal).
- **Drop-in**: lower/safer default latency, throttled amplitude analysis, sample LRU, mixer null guards.

---

[← 首页](Home) · [图形 Graphics →](Graphics-图形)
