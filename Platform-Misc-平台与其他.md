# 平台与其他 / Platform & Misc

[← 首页](Home) · 中文 | [English ↓](#english)

本页列出 ez fw 在宿主、配置、性能统计与平台层的**新增 API**、**需要迁移的改动**与**零改收益**。不含代码示例。

> 分类标签：**新增** / **迁移** / **零改**。

---

## 中文

### 宿主与帧策略（`GameHost`）

| 类型 | 标签 | 说明 |
|---|---|---|
| `GameHost.AllowBenchmarkUnlimitedFrames` | 新增 | 允许基准测试场景不锁帧 |
| 撕裂策略 | 零改 | `Fullscreen` / `Borderless` 下允许撕裂，`Unlimited` 帧同步不再被合成器顶死；`Windowed` 仍禁止撕裂以避免窗口边缘伪影 |
| 帧统计按需采集 | 零改 | 新增内部 `FrameStatisticsConsumers`；仅当有消费者或开启性能日志时才采集每帧性能数据，无人查看时零开销 |
| 更新/绘制限速 | 零改 | 更新与绘制的限速解耦，低延迟音频控制可高频运行而渲染按自身节奏走 |

### 配置（`Configuration`）

| 类型 | 标签 | 说明 |
|---|---|---|
| `IniConfigManager<T>.Filename` | **迁移** | 默认文件名由 `game.ini` 改为 `Ez2game.ini`；**未覆写 `Filename` 的子类**会更换落盘文件，需要迁移或显式覆写。`FrameworkConfigManager` 仍用 `framework.ini` |
| `FrameworkSetting.AsioUseExternalPCM` | 新增 | 新增枚举成员，默认 `false`；绑定 `AudioManager.AsioUseExternalPCM`（见[音频页](Audio-音频)） |
| `AudioDevice` / `AudioUseExperimentalWasapi` 值语义 | **迁移** | 见[音频页](Audio-音频)：Windows 上新增 ` (WASAPI Exclusive)` / ` (ASIO)` 后缀条目 |

### 性能与诊断（`Statistics`、`Development`、`FrameworkEnvironment`）

| 类型 | 标签 | 说明 |
|---|---|---|
| `FrameworkEnvironment.LogHandledInputEvents` | 新增 | 打开后按 `Debug` 级别记录被处理的按键/绑键事件；可用环境变量 `OSU_LOG_INPUT=1` 或运行时置位 |
| `PerformanceMonitor` | 零改 | 配合 `GameHost` 的按需采集：无消费者时不采样 |
| `DebugUtils` | 零改 | 上游调试判定的小幅调整（`IsDebugBuild` / `IsNUnitRunning` 等语义保持） |
| `SampleStore` LRU | 零改 | 样本缓存引入 LRU（`MaxCachedSamples`，默认 2048）；详见[音频页](Audio-音频) |

### 平台（SDL2 / SDL3）

| 类型 | 标签 | 说明 |
|---|---|---|
| `SDL3Window` / `ISDLWindow` | 零改 | 退出时 native 清理超时直接退出，减轻关进程后后台僵持；逐设备轴事件上报 |
| `SDL2Window.Input` / `SDL3Window.Input` | 零改 | 逐设备轴事件与输入时间戳传递（见[输入页](Input-输入)） |

### 与主仓的配合

| 名称 | 位置 | 说明 |
|---|---|---|
| `Ez2ConfigManager` | `osu.Game/EzOsuGame/Configuration/` | 全部 Ez 定制设置所在（`IniConfigManager<Ez2Setting>` 子类） |
| `Ez2game.ini` | 游戏配置目录 | 默认配置文件（上游默认名为 `game.ini`） |

### 一句话结论

- **新增**：无边框/全屏撕裂开关语义、`FrameworkEnvironment.LogHandledInputEvents`、`FrameworkSetting.AsioUseExternalPCM`。
- **迁移**：`IniConfigManager` 默认文件名改为 `Ez2game.ini`；音频设备名后缀语义（跨页）。
- **零改**：Unlimited 不再被合成器顶死、性能统计按需采集零开销、SDL3 退出更干净、样本 LRU。

---

<a id="english"></a>

## English

### Host and frame policy (`GameHost`)

| Type | Class | Notes |
|---|---|---|
| `GameHost.AllowBenchmarkUnlimitedFrames` | Added | Lets benchmark scenes run uncapped |
| Tearing policy | Drop-in | Tearing allowed in `Fullscreen` / `Borderless` so `Unlimited` frame sync is not clamped by the compositor; `Windowed` keeps tearing disabled to avoid edge artifacts |
| On-demand frame statistics | Drop-in | New internal `FrameStatisticsConsumers`; per-frame performance data is sampled only when consumers exist or perf logging is on — zero cost when nothing observes it |
| Update/draw rate limiting | Drop-in | Update and draw rate limiting are decoupled; low-latency audio control can run fast while rendering follows its own cadence |

### Configuration (`Configuration`)

| Type | Class | Notes |
|---|---|---|
| `IniConfigManager<T>.Filename` | **Migrate** | Default filename changed from `game.ini` to `Ez2game.ini`; **subclasses that do not override `Filename`** will write a different file — migrate or override explicitly. `FrameworkConfigManager` still uses `framework.ini` |
| `FrameworkSetting.AsioUseExternalPCM` | Added | New enum member, default `false`; bound to `AudioManager.AsioUseExternalPCM` (see [Audio](Audio-音频)) |
| `AudioDevice` / `AudioUseExperimentalWasapi` value semantics | **Migrate** | See [Audio](Audio-音频): Windows gains ` (WASAPI Exclusive)` / ` (ASIO)` suffixed entries |

### Performance and diagnostics (`Statistics`, `Development`, `FrameworkEnvironment`)

| Type | Class | Notes |
|---|---|---|
| `FrameworkEnvironment.LogHandledInputEvents` | Added | Logs handled key/binding events at `Debug`; enable via `OSU_LOG_INPUT=1` or at runtime |
| `PerformanceMonitor` | Drop-in | Works with `GameHost`'s on-demand collection: no sampling when there are no consumers |
| `DebugUtils` | Drop-in | Minor upstream debug-detection tweaks (semantics of `IsDebugBuild` / `IsNUnitRunning` retained) |
| `SampleStore` LRU | Drop-in | LRU sample cache (`MaxCachedSamples`, default 2048); see [Audio](Audio-音频) |

### Platform (SDL2 / SDL3)

| Type | Class | Notes |
|---|---|---|
| `SDL3Window` / `ISDLWindow` | Drop-in | Native cleanup timeout on exit to reduce hung background processes; per-device axis reporting |
| `SDL2Window.Input` / `SDL3Window.Input` | Drop-in | Per-device axis events and input timestamps (see [Input](Input-输入)) |

### Game-side counterparts

| Name | Location | Notes |
|---|---|---|
| `Ez2ConfigManager` | `osu.Game/EzOsuGame/Configuration/` | All Ez settings (`IniConfigManager<Ez2Setting>` subclass) |
| `Ez2game.ini` | game config folder | Default config file (upstream default was `game.ini`) |

### Summary

- **Added**: borderless/fullscreen tearing semantics, `FrameworkEnvironment.LogHandledInputEvents`, `FrameworkSetting.AsioUseExternalPCM`.
- **Migrate**: `IniConfigManager` default filename is now `Ez2game.ini`; audio device-name suffix semantics (cross-page).
- **Drop-in**: Uncapped no longer clamped by the compositor, zero-cost on-demand stats, cleaner SDL3 exit, sample LRU.

---

[← 字体与文本 Text / Fonts](Text-Fonts-字体与文本) · [迁移与兼容 Migration →](Migration-迁移与兼容)
