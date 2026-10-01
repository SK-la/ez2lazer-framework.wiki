# 游戏侧应用索引 / Game-side Usage Index

[← 首页](Home)

本页是 **框架定制符号 → Ez2Lazer 主仓文件路径** 的简单索引，按类别分组。路径相对 Ez2Lazer 仓库根。仅作定位，不含代码。符号定义见对应的框架主题页：”[音频](Audio-音频)“、”[图形](Graphics-图形)“、”[输入](Input-输入)“、”[字体文本](Text-Fonts-字体与文本)“、”[平台与其他](Platform-Misc-平台与其他)“。

This page is a simple index of **framework symbols → Ez2Lazer file paths**, grouped by category. Paths are relative to the Ez2Lazer repo root. For symbol definitions see the framework topic pages: “[Audio](Audio-音频)”, “[Graphics](Graphics-图形)”, “[Input](Input-输入)”, “[Text & Fonts](Text-Fonts-字体与文本)”, “[Platform & Misc](Platform-Misc-平台与其他)”.

---

## 1. 音频 / Audio

| 框架符号 / Symbol | Ez2Lazer 文件 / File | 用途（中 / EN） |
|---|---|---|
| `EzLatencyManager`、`EzLatencyRecord`、`EzLatencyAnalyzer`、`EzLatencyStatistics` | `osu.Game/EzOsuGame/Audio/InputAudioLatencyTracker.cs` | 延迟追踪核心桥接；订阅记录、读写开关、生成汇总 / Latency tracking bridge; subscribe records, toggle, build summaries |
| `InputAudioLatencyTracker`（游戏侧封装） | `osu.Game/Screens/Play/Player.cs`、`osu.Game/Screens/Play/SubmittingPlayer.cs` | 按设置创建/初始化/启动、局末生成报告、提交时汇总 / Create/init/start per setting, report at end, summarise on submit |
| 列按下打点 | `osu.Game.Rulesets.Mania/UI/Column.cs` | Mania 列按下上报 / Report Mania column presses |
| `Ez2Setting.InputAudioLatencyTracker` | `osu.Game/EzOsuGame/Configuration/Ez2ConfigManager.cs` | 延迟追踪开关（默认关闭）/ Latency tracker toggle (default off) |
| 延迟追踪 UI | `osu.Game/EzOsuGame/Overlays/EzExperimentalSettings.cs` | 「输入音频延迟追踪器」开关 / Tracker toggle UI |
| `EzAsioDeviceManager`、`EzAsioFormatOption` | `osu.Game/EzOsuGame/Audio/AudioExtensions.cs` | 解析设备选择、构造格式选项 / Parse device selection, build format options |
| `EzAsioDeviceManager`、`EzAsioFormatOption`、`AudioOutputDefaults` | `osu.Game/Overlays/Settings/Sections/Audio/AudioDevicesSettings.cs` | ASIO 采样率/位深/缓冲、格式下拉、能力刷新、状态注记 / ASIO rate/depth/buffer, format dropdown, capability refresh, status notes |
| `AsioUseExternalPCM` | `osu.Game/EzOsuGame/Configuration/Ez2ConfigManager.cs`、`osu.Game/Overlays/Settings/Sections/Audio/AudioDevicesSettings.cs` | ASIO 直通设置与复选框 / ASIO passthrough setting and checkbox |
| `AudioManager.UseExperimentalWasapi` | `osu.Game/Overlays/Settings/Sections/Audio/AudioDevicesSettings.cs`、`osu.Game/OsuGame.cs`、`osu.Game/Beatmaps/FramedBeatmapClock.cs` | 共享/独占 WASAPI 开关、平台默认值、偏移计算 / Shared/exclusive WASAPI toggle, platform defaults, offset calc |
| `EzAsioAudioDefaults`（游戏侧） | `osu.Game/EzOsuGame/Audio/EzAsioAudioDefaults.cs` | 虚拟 ASIO 宿主预热名模式 / Virtual ASIO host warm-up patterns |
| 框架内部（无游戏直接引用）/ internal only | `WasapiAudioBackend`、`TrackWasapi`、`SampleWasapi`、`IAudioBackend`、`AudioOutputMode` | 经 `AudioManager` 间接使用 / Used indirectly via `AudioManager` |

## 2. 图形 / Graphics

| 框架符号 / Symbol | Ez2Lazer 文件 / File | 用途（中 / EN） |
|---|---|---|
| `AcrylicBackdropDrawable` | `osu.Game/EzOsuGame/HUD/EzBoxElement.cs`、`osu.Game/EzOsuGame/UI/EzAcrylicPanelBackground.cs`、`osu.Game/EzOsuGame/UI/EzSongSelectWedgeBackground.cs`、`osu.Game/EzOsuGame/HUD/EzHUDScoreCompareBars.cs` | 圆角框/面板/楔形背景/对比条亚克力 / Acrylic for boxes, panels, wedge background, compare bars |
| `AcrylicBackdropDrawable`（采集控制）/ capture control | `osu.Game/EzOsuGame/Acrylic/EzAcrylicCaptureController.cs`、`AcrylicCaptureScope.cs`、`IAcrylicCaptureRegistrar.cs`、`IAcrylicBackdropConsumer.cs` | acquire/release、离屏捕获作用域、开关与模糊强度 / acquire/release, offscreen capture scope, toggle and blur strength |
| `AcrylicBackdropDrawable`（宿主装配）/ host wiring | `osu.Game/OsuGame.cs` | 包裹 `ScreenStack` 的捕获作用域并缓存注册器 / Wrap `ScreenStack` in a capture scope and cache the registrar |
| `BackdropBlurDrawable` | `osu.Game.Rulesets.Mania/UI/Stage.cs` | Mania 舞台列模糊 / Mania stage column blur |
| `IBackdropCaptureSourceProvider` | `osu.Game/Screens/Play/Player.cs`、`osu.Game.Rulesets.Mania/UI/Stage.cs` | 提供背景/故事板捕获源 / Provide background/storyboard capture sources |
| 透视（`VerticalPerspective` / `PerspectiveScale` / `PerspectiveVerticalOffset`） | `osu.Game.Rulesets.Mania/UI/ManiaPlayfieldAdjustmentContainer.cs` | Mania 伪 3D 透视，绑定 `ManiaPseudo3DRotation` / Mania pseudo-3D perspective, bound to `ManiaPseudo3DRotation` |
| `TextureStore`（图集/命名/首选尺寸） | `osu.Game/EzOsuGame/EzResourceStore.cs`、`osu.Game/EzOsuGame/EzTextureUsage.cs` | 多纹理池划分（Atlas/AnimationSafe/Large/Glyph 2048/Badge）/ Texture pool partitioning |
| 图集划分测试 / atlas partitioning test | `osu.Game.Tests/EzOsuGame/Textures/TestSceneEzTextureAtlasPartitioning.cs` | 断言各池图集页独立与溢出日志 / Assert per-pool atlas pages and overflow logs |
| `WaveformGraph` | `osu.Game/Screens/Edit/Compose/Components/Timeline/Timeline.cs`、`osu.Game/Screens/Edit/Timing/WaveformComparisonDisplay.cs` | 编辑器时间线波形、双行波形对比 / Editor timeline waveform, comparison display |
| 亚克力设置 / acrylic settings | `osu.Game/EzOsuGame/Overlays/EzUISettings.cs`、`UI/EzAcrylicStyle.cs`、`UI/EzAcrylicOverlayAlpha.cs` | 开关/模糊强度/覆盖层透明度 / Toggle, blur strength, overlay alpha |
| 亚克力消费方 / acrylic consumers | `osu.Game/Screens/Select/`（多个 `Panel*`、`BeatmapCarousel`、`SongSelect`）、`osu.Game/Screens/Footer/ScreenFooter.cs`、`osu.Game/Overlays/Mods/ShearedOverlayContainer.cs`、`osu.Game/EzOsuGame/Performance/EzTurboMode.cs` | 读取亚克力配置；极速模式强制关闭 / Read acrylic config; turbo mode force-disables |
| `CopyBackbufferRegionEvent` | 无游戏直接引用 / no direct game reference | 框架内部，亚克力登记器路径改用 registrar / internal; acrylic uses registrar path |

## 3. 输入 / Input

| 框架符号 / Symbol | Ez2Lazer 文件 / File | 用途（中 / EN） |
|---|---|---|
| `JoystickDeviceAxis`、`JoystickHandler.DeviceAxisChanged` | `osu.Game/EzOsuGame/Input/ScratchAxisDeviceTracker.cs` | 按 `Guid`/`AxisIndex` 维护轴值并转发 / Track axes by `Guid`/`AxisIndex` and forward |
| 逐设备轴 / per-device axes | `osu.Game/EzOsuGame/Overlays/EzScratchAxisSettings.cs` | 轴学习/预览 UI / Axis learning/preview UI |
| `JoystickButtonExtensions`（轴虚拟键范围）/ axis pseudo-button range | `osu.Game.Rulesets.Mania/ManiaInputManager.cs`、`osu.Game.Rulesets.Mania/ManiaInputManager.ScratchAxis.cs`、`osu.Game.Rulesets.Catch/CatchInputManager.cs`、`osu.Game.Rulesets.Catch/CatchInputManager.ScratchAxis.cs` | 屏蔽轴虚拟键 / Suppress axis pseudo-buttons |
| `KeyCombination.FromJoystickButton` / `FromInputState` / `UpdateKeyCombination` | `osu.Game/Overlays/Settings/Sections/Input/KeyBindingRow.cs`、`KeyBindingRow.KeyButton.cs`、`osu.Game.Rulesets.Mania/UI/DrawableManiaRuleset.cs` | 键位录入与读取 / Key binding capture and read |
| `JoystickButtonInput` | `osu.Game/Rulesets/UI/RulesetInputManager.cs` | 应用手柄按键状态变更 / Apply joystick button state changes |
| 转盘轴游戏侧实现 / game-side turntable axis | `osu.Game/EzOsuGame/Input/ScratchAxisBinding.cs`、`ScratchAxisProcessor.cs`、`ScratchAxisPair.cs`、`ScratchAxisDirection.cs`、`osu.Game.Rulesets.Catch/CatchScratchAxisResolver.cs`、`osu.Game/OsuGameBase.cs` | 轴处理/绑定/注册 / Axis processing, binding, registration |
| 转盘轴设置 / turntable axis settings | `osu.Game/EzOsuGame/Configuration/Ez2ConfigManager.cs`、`osu.Game/EzOsuGame/Overlays/EzScratchAxisSettings.cs`、`EzGameModeSettings.cs` | 死区/停转阈值/左右启用 / Deadzone, stop threshold, L/R enable |
| `LAlt+Enter` 窗口热键 | 无游戏直接引用 / no direct game reference | 框架 `FrameworkActionContainer`；游戏把 `LAlt` 当 UI 修饰键 / framework-only; game uses `LAlt` as a UI modifier (`EzDisplay.*`、`EzSongSelectKeyboardHandler.cs`、`EzModFooterAltHint.cs` 等) |

## 4. 字体与文本 / Text & Fonts

| 框架符号 / Symbol | Ez2Lazer 文件 / File | 用途（中 / EN） |
|---|---|---|
| `OutlineFont.TryGetFamilyName` / `TryHasAnyCodepoint` | `osu.Game/EzOsuGame/Fonts/EzSystemFontCatalog.cs` | 扫描系统字体族名与 emoji 覆盖 / Scan system font families and emoji coverage |
| `OutlineGlyphStore` | `osu.Game/EzOsuGame/Overlays/EzFontSettingsOverlay.cs` | 字体预览，按 `path+faceIndex` 建轮廓字形存储 / Font preview, build outline glyph store by `path+faceIndex` |
| `Game.AddOutlineFont` | `osu.Game/OsuGameBase.cs` | 注册 Twemoji / NotoColorEmoji / NotoEmoji 兜底 / Register fallback outline fonts |
| `Game.AddOutlineFontFromFile` | `osu.Game/EzOsuGame/Fonts/EzUiFontBootstrap.cs` | 按文件路径注册系统 CJK/emoji/英文 / Register system fonts by file path |
| Emoji（`NotoColorEmoji`） | `osu.Game/OsuGameBase.cs`、`osu.Game/EzOsuGame/Fonts/EzSystemFontCatalog.cs`、`EzUiFontBootstrap.cs` | emoji 轮廓兜底与纹理源、各平台路径探测 / Emoji outline fallback, texture source, per-platform paths |
| 字形图集 / glyph atlas | `osu.Game/EzOsuGame/EzResourceStore.cs` | glyph 独立 2048 页 / Dedicated 2048 glyph page |
| Emoji 渲染测试 / emoji test | `osu.Game.Tests/Visual/Fonts/TestSceneEmojiRendering.cs` | emoji 渲染验证 / Emoji rendering check |
| 字体设置 / font settings | `osu.Game/EzOsuGame/Configuration/Ez2ConfigManager.cs`、`osu.Game/EzOsuGame/Overlays/EzFontSettingsOverlay.cs` | `UiFont*` 设置与 UI / `UiFont*` settings and UI |
| `FontVariation` / `RawFontVariation` / `NativePlutoSvgFt` | 无游戏 C# 直接引用 / no direct game C# reference | `NativePlutoSvgFt` 仅见 `Directory.Build.targets` 原生库拷贝 / `NativePlutoSvgFt` only in `Directory.Build.targets` native copy |

## 5. 平台与其他 / Platform & Misc

| 框架符号 / Symbol | Ez2Lazer 文件 / File | 用途（中 / EN） |
|---|---|---|
| SDL3 | `osu.Desktop/Program.cs`、`osu.Desktop/OsuGameDesktop.cs`、`osu.Desktop/SDL3BatteryInfo.cs` | 用 SDL3 报错弹窗、按 `UseSDL3` 选择电量实现 / SDL3 message box, select battery impl by `UseSDL3` |
| SDL3 文案 / SDL3 hints | `osu.Game/Overlays/Settings/Sections/Graphics/LayoutSettings.cs`、`osu.Game/Overlays/Settings/Sections/Input/MouseSettings.cs` | 按 `UseSDL3` 调整提示 / Adjust hints by `UseSDL3` |
| `plutosvgft` 原生库布局 / native layout | `Directory.Build.targets` | framework natives 拷贝 / Copy framework natives |
| `SampleStore` LRU | `osu.Game/OsuGameBase.cs`、`osu.Game/Rulesets/UI/DrawableRulesetDependencies.cs`、`osu.Game/EzOsuGame/EzResourceStore.cs`、`osu.Game/Skinning/Skin.cs`、`osu.Game/Skinning/ResourceStoreBackedSkin.cs`、`osu.Game/Overlays/Toolbar/ToolbarRulesetSelector.cs`、`osu.Game.Rulesets.BMS/Audio/BmsKeysoundManager.cs` | 各取独立 `ISampleStore` 并设并发 / Independent sample stores with concurrency |
| `IniConfigManager`（子类化）/ subclassing | `osu.Game/EzOsuGame/Configuration/Ez2ConfigManager.cs`、`osu.Game/Configuration/OsuConfigManager.cs`、`osu.Game/Configuration/StorageConfigManager.cs`、`osu.Game.Tournament/Configuration/TournamentConfigManager.cs`、`osu.Game.Tournament/Screens/Drawings/Components/DrawingsConfigManager.cs` | Ez 设置总表与各配置管理 / Ez settings table and config managers |
| `FrameworkConfigManager` | `osu.Game/OsuGameBase.cs`、`osu.Game/OsuGame.cs`、`osu.Game/Overlays/Settings/Sections/**`（Graphics/Input/General/Debug 等）、`osu.Game/Screens/Utility/LatencyCertifierScreen.cs`、`osu.Game/Input/ConfineMouseTracker.cs` 等 | 窗口模式、帧限制、渲染器、语言、内存等设置 / Window mode, frame limits, renderer, language, memory settings |
| `DebugUtils` | `osu.Game/OsuGameBase.cs`、`osu.Game/Rulesets/UI/FrameStabilityContainer.cs`、`osu.Game/Database/RealmAccess.cs`、`osu.Game/Database/BackgroundDataStoreProcessor.cs`、`osu.Game/Screens/Loader.cs`、`osu.Game/Overlays/Login/LoginForm.cs`、`osu.Game/Screens/Select/SongSelect.cs`、`osu.Game/Online/API/APIAccess.cs`、`osu.Game/Online/Chat/MessageFormatter.cs`、`osu.Game/Utils/SentryLogger.cs`、`osu.Desktop/Program.cs`、`osu.Android/OsuGameAndroid.cs` 等 | 调试/测试环境判定 / Debug/test environment detection |
| storyboard/预览 LRU（游戏侧）/ storyboard & preview LRU (game-side) | `osu.Game/EzOsuGame/Audio/EzPreviewTrackManager.cs` | 自建调度表 LRU（非框架 API）/ In-house scheduler LRU (not a framework API) |
| `PerformanceMonitor` 按需采集 / on-demand collection | 无游戏直接引用 / no direct game reference | 框架 `Game`/`GameHost` 内部 / internal to `Game`/`GameHost` |

---

## 相关索引 / Related

- [音频 Audio](Audio-音频) · [图形 Graphics](Graphics-图形) · [输入 Input](Input-输入) · [字体与文本 Text & Fonts](Text-Fonts-字体与文本) · [平台与其他 Platform & Misc](Platform-Misc-平台与其他) · [迁移与兼容 Migration](Migration-迁移与兼容)
- [← 返回首页 / Back to Home](Home)
