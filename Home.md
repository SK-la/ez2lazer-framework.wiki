# Ez2Lazer Framework Wiki

本 Wiki 记录 [ez2lazer-framework](https://github.com/SK-la/ez2lazer-framework)（`ez2lazer.Framework`，`ppy/osu-framework` 的 Ez2Lazer 专用 fork）**相对上游新增的 API 与改动**，以及在 [Ez2Lazer](https://github.com/SK-la/Ez2Lazer) 主仓中的**应用位置索引**。不收录具体代码示例，只做导航、清单与对照。

This wiki documents the **APIs added on top of upstream** by the [ez2lazer-framework](https://github.com/SK-la/ez2lazer-framework) fork (`ez2lazer.Framework`, a fork of `ppy/osu-framework`), and an **index of where Ez2Lazer consumes them**. No code samples — navigation, inventory and cross-reference only.

> 图例 / Legend
> - **新增 (Added)**：fork 新增的公开 API，上游不存在，按需选用。 / Public API added by the fork; opt-in.
> - **迁移 (Migrate)**：从官方 `ppy/osu-framework` 切到 ez fw 时需要改代码或改配置的不兼容改动。 / Incompatible changes that require code/config edits when moving from official upstream.
> - **零改 (Drop-in)**：不改代码即可受益的行为、性能或稳定性改进。 / Behaviour, performance or stability gains that need no code changes.

---

## 导航树（中文）

- 🏠 **首页**（本页）
- 📐 **总览**
  - 仓库定位与三仓关系
  - 改动分类：新增 / 迁移 / 零改
- 🔊 **[音频 Audio](Audio-音频)**
  - ASIO 输出：`EzAsioDeviceManager`、`EzAsioFormatOption`
  - 输出模式：`AudioOutputMode`（Default / WasapiShared / WasapiExclusive / Asio）、`AudioOutputDefaults`、`IAudioBackend`
  - Windows 默认输出：NAudio shared WASAPI（`NAudioWasapiOutput`、`BassMixerWaveProvider`、`WasapiReadStats`）
  - WASAPI 原型：`WasapiAudioBackend`、`WasapiAudioMixer`、`TrackWasapi`、`SampleWasapi`、`SampleChannelWasapi`、`SampleWasapiFactory`
  - 延迟测量 **EzLatency**：`EzLatencyManager`、`EzLatencyAnalyzer`、`EzLatencyService`、`EzLatencyRecord`、`EzLatencyStatistics`、`EzLatencyInputData`、`EzLatencyHardwareData`
  - 延迟测量接口：`IEzLatencyTracker`、`BasicEzLatencyTracker`、`IEzLatencyPlayback`、`IEzLatencyLogger`、`EzLoggerAdapter`、`IHwTimestampProvider`、`NullHwTimestampProvider`
  - 声学闭环：`AcousticClosedLoopProbe`、`OutputPathAcousticProbe`、`AcousticLevelMath`、`DigitalLevelDetector`
  - 设备格式查询：`HostAudioFormatQuery`、`HostDeviceMatcher`、`WindowsAudioFormatQuery`、`LinuxHostAudioFormatQuery`、`MacOSHostAudioFormatQuery`
  - 修改：`AudioManager`、`AudioThread`、`BassAudioMixer`、`BassAmplitudeProcessor`、`ChannelAmplitudes`、`SampleStore`（LRU）、`SampleChannel`、`TrackBass`
- 🎨 **[图形 Graphics](Graphics-图形)**
  - 局部毛玻璃：`BackdropBlurDrawable`、`IBackdropCaptureSourceProvider`
  - 全局亚克力：`AcrylicBackdropDrawable`
  - D3D11 后备缓冲快照：`IRenderer.CurrentFrameBuffer`、`IRenderer.SupportsBackbufferRegionCopy`、`IRenderer.PrepareBackbufferRegionSnapshot`、`CopyBackbufferRegionEvent`、`GraphicsPipelineState`
  - 透视着色：`BufferedContainer.VerticalPerspective` / `PerspectiveScale` / `PerspectiveVerticalOffset`、`FragmentShaderDescriptor.PERSPECTIVE`（`sh_Perspective.fs`）
  - 图集：`TextureAtlas`（多页溢出 + `Label`）、`TextureStore`（`preferredAtlasSize` / `atlasLabel` / `ClearCache`）
  - 其它：`WaveformGraph`、`SpriteText`（彩色字形）、`TextBox`（代理对）
- 🕹 **[输入 Input](Input-输入)**
  - 逐设备摇杆轴：`JoystickDeviceAxis`、`JoystickHandler.DeviceAxisChanged`、`JoystickHandler.SetContinuousAxes`、`JoystickButtonExtensions`
  - 亚帧时间戳：`InputManager.EzSubFrameTimestamp`、`KeyboardKeyInput.WallTimestamp`、`MouseButtonInput.WallTimestamp`
  - 行为改动：`FrameworkActionContainer`（`LAlt+Enter` / `F11`）、`KeyBindingContainer` / `KeyCombination` 过滤 `InputKey.None`
- 🔤 **[字体与文本 Text / Fonts](Text-Fonts-字体与文本)**
  - 轮廓字体：`OutlineFont`、`OutlineFontStore`、`OutlineGlyphStore`、`FileResourceStore`
  - 可变字体：`FontVariation`、`RawFontVariation`
  - OT-SVG 彩色 emoji：`NativePlutoSvgFt`（`plutosvgft`）
  - 注册入口：`Game.AddOutlineFont`、`Game.AddOutlineFontFromFile`、`Game.AddVariableFont`
  - 码点扩展：`ICharacterGlyph.Codepoint`、`CharacterGlyph`、`IGlyphStore.GetKerning(int,int)`、`TextBuilder`
- 🧩 **[平台与其他 Platform & Misc](Platform-Misc-平台与其他)**
  - `GameHost`：无边框/全屏允许撕裂、帧统计按需采集
  - `FrameworkEnvironment.LogHandledInputEvents`（`OSU_LOG_INPUT`）
  - `IniConfigManager` 默认文件名 `game.ini` → `Ez2game.ini`
  - `FrameworkConfigManager`：`FrameworkSetting.AsioUseExternalPCM`
  - `PerformanceMonitor` 按需采集、`SampleStore` LRU、`SDL3Window` 清理超时
- 🔧 **[迁移与兼容 Migration](Migration-迁移与兼容)**
  - 需要迁移的破坏性改动清单
  - 零改收益清单
- 🗺️ **[游戏侧应用索引 Game Usage](Game-Usage-游戏侧应用索引)**
  - 音频 / 图形 / 输入 / 字体 / 平台 各符号 → Ez2Lazer 文件路径

---

## Navigation tree (English)

- 🏠 **Home** (this page)
- 📐 **Overview**
  - Repository positioning and the three-repo relationship
  - Change classes: Added / Migrate / Drop-in
- 🔊 **[Audio](Audio-音频)**
  - ASIO output: `EzAsioDeviceManager`, `EzAsioFormatOption`
  - Output mode: `AudioOutputMode` (Default / WasapiShared / WasapiExclusive / Asio), `AudioOutputDefaults`, `IAudioBackend`
  - Windows default output: NAudio shared WASAPI (`NAudioWasapiOutput`, `BassMixerWaveProvider`, `WasapiReadStats`)
  - WASAPI prototypes: `WasapiAudioBackend`, `WasapiAudioMixer`, `TrackWasapi`, `SampleWasapi`, `SampleChannelWasapi`, `SampleWasapiFactory`
  - Latency measurement **EzLatency**: `EzLatencyManager`, `EzLatencyAnalyzer`, `EzLatencyService`, `EzLatencyRecord`, `EzLatencyStatistics`, `EzLatencyInputData`, `EzLatencyHardwareData`
  - Latency interfaces: `IEzLatencyTracker`, `BasicEzLatencyTracker`, `IEzLatencyPlayback`, `IEzLatencyLogger`, `EzLoggerAdapter`, `IHwTimestampProvider`, `NullHwTimestampProvider`
  - Acoustic closed loop: `AcousticClosedLoopProbe`, `OutputPathAcousticProbe`, `AcousticLevelMath`, `DigitalLevelDetector`
  - Device format queries: `HostAudioFormatQuery`, `HostDeviceMatcher`, `WindowsAudioFormatQuery`, `LinuxHostAudioFormatQuery`, `MacOSHostAudioFormatQuery`
  - Modified: `AudioManager`, `AudioThread`, `BassAudioMixer`, `BassAmplitudeProcessor`, `ChannelAmplitudes`, `SampleStore` (LRU), `SampleChannel`, `TrackBass`
- 🎨 **[Graphics](Graphics-图形)**
  - Local frosted glass: `BackdropBlurDrawable`, `IBackdropCaptureSourceProvider`
  - Global acrylic: `AcrylicBackdropDrawable`
  - D3D11 backbuffer snapshot: `IRenderer.CurrentFrameBuffer`, `IRenderer.SupportsBackbufferRegionCopy`, `IRenderer.PrepareBackbufferRegionSnapshot`, `CopyBackbufferRegionEvent`, `GraphicsPipelineState`
  - Perspective shader: `BufferedContainer.VerticalPerspective` / `PerspectiveScale` / `PerspectiveVerticalOffset`, `FragmentShaderDescriptor.PERSPECTIVE` (`sh_Perspective.fs`)
  - Atlases: `TextureAtlas` (multi-page overflow + `Label`), `TextureStore` (`preferredAtlasSize` / `atlasLabel` / `ClearCache`)
  - Misc: `WaveformGraph`, `SpriteText` (colour glyphs), `TextBox` (surrogate pairs)
- 🕹 **[Input](Input-输入)**
  - Per-device joystick axes: `JoystickDeviceAxis`, `JoystickHandler.DeviceAxisChanged`, `JoystickHandler.SetContinuousAxes`, `JoystickButtonExtensions`
  - Sub-frame timestamps: `InputManager.EzSubFrameTimestamp`, `KeyboardKeyInput.WallTimestamp`, `MouseButtonInput.WallTimestamp`
  - Behaviour changes: `FrameworkActionContainer` (`LAlt+Enter` / `F11`), `KeyBindingContainer` / `KeyCombination` filtering `InputKey.None`
- 🔤 **[Text / Fonts](Text-Fonts-字体与文本)**
  - Outline fonts: `OutlineFont`, `OutlineFontStore`, `OutlineGlyphStore`, `FileResourceStore`
  - Variable fonts: `FontVariation`, `RawFontVariation`
  - OT-SVG colour emoji: `NativePlutoSvgFt` (`plutosvgft`)
  - Registration entry points: `Game.AddOutlineFont`, `Game.AddOutlineFontFromFile`, `Game.AddVariableFont`
  - Codepoint extension: `ICharacterGlyph.Codepoint`, `CharacterGlyph`, `IGlyphStore.GetKerning(int,int)`, `TextBuilder`
- 🧩 **[Platform & Misc](Platform-Misc-平台与其他)**
  - `GameHost`: tearing in borderless/fullscreen, on-demand frame statistics
  - `FrameworkEnvironment.LogHandledInputEvents` (`OSU_LOG_INPUT`)
  - `IniConfigManager` default filename `game.ini` → `Ez2game.ini`
  - `FrameworkConfigManager`: `FrameworkSetting.AsioUseExternalPCM`
  - `PerformanceMonitor` on-demand collection, `SampleStore` LRU, `SDL3Window` cleanup timeout
- 🔧 **[Migration & Compatibility](Migration-迁移与兼容)**
  - Breaking changes that require migration
  - Zero-change benefits
- 🗺️ **[Game-side usage index](Game-Usage-游戏侧应用索引)**
  - Symbol → Ez2Lazer file paths for audio / graphics / input / text / platform

---

## 仓库关系 / Repository relationship

```
SK-la/ez2lazer-framework   →  NuGet: ez2lazer.Framework   （本 Wiki 的主角 / the subject of this wiki）
SK-la/ez2lazer-resources   →  NuGet: ez2lazer.Game.Resources
SK-la/Ez2Lazer             →  游戏本体 / the game
```

- 主仓通过 `Ez2Lazer.Dependencies.props` 引用 NuGet；设 `UseEz2LazerLocalFrameworkProject=true` 可切同级工程引用。
- `upstream`（`ppy/osu-framework`）仅作只读同步源，**不往上推送**。
- The game references NuGet via `Ez2Lazer.Dependencies.props`; set `UseEz2LazerLocalFrameworkProject=true` for sibling project references.
- `upstream` (`ppy/osu-framework`) is a read-only sync source; **never push to it**.

## 页面速查 / Page quick reference

| 主题 / Topic | 页面 / Page | 核心内容 / Contents |
|---|---|---|
| 音频 / Audio | [Audio-音频](Audio-音频) | ASIO、WASAPI、EzLatency、设备格式查询、音频行为改动 |
| 图形 / Graphics | [Graphics-图形](Graphics-图形) | 毛玻璃、亚克力、透视、图集、波形、文本渲染 |
| 输入 / Input | [Input-输入](Input-输入) | 逐设备摇杆轴、亚帧时间戳、按键/热键改动 |
| 字体文本 / Text & Fonts | [Text-Fonts-字体与文本](Text-Fonts-字体与文本) | 轮廓字体、可变字体、OT-SVG emoji、码点扩展 |
| 平台与其他 / Platform & Misc | [Platform-Misc-平台与其他](Platform-Misc-平台与其他) | 宿主帧策略、配置、SDL3、性能采集 |
| 迁移与兼容 / Migration | [Migration-迁移与兼容](Migration-迁移与兼容) | 迁移清单 + 零改收益清单 |
| 游戏侧应用 / Game usage | [Game-Usage-游戏侧应用索引](Game-Usage-游戏侧应用索引) | 符号到 Ez2Lazer 文件路径的索引 |

上游常规能力（UI、输入、VisualTests、跨平台宿主等）保持可用，详见 [ppy/osu-framework](https://github.com/ppy/osu-framework)。
Core upstream capabilities (UI, input, VisualTests, cross-platform host, etc.) remain available — see [ppy/osu-framework](https://github.com/ppy/osu-framework).
