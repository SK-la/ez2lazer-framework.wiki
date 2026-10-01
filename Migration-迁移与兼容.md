# 迁移与兼容 / Migration & Compatibility

[← 首页](Home) · 中文 | [English ↓](#english)

本页面向**从官方 `ppy/osu-framework` 迁移到 ez fw 的代码**：先列需要改代码或改配置的**迁移项**，再列**无需改代码即可受益**的项。每条都给出判定依据与对应主题页。不含代码示例。

> 图例：`破坏性` = 必须改；`行为` = 能编译但行为/文件/数据有变；`源兼容` = 能编译、无需改（新增了可选参数/成员）。
> 仅供参考：本页描述的是 ez fw 相对**上游**的差异。官方 API 若不在下列清单中，通常保持兼容。

---

## 中文

### 一、需要迁移的改动（官方 → ez fw）

#### 1. 必须改代码的破坏性变更

| 类型 / API | 影响面 | 迁移动作 | 详见 |
|---|---|---|---|
| `IRenderer` 新增 `CurrentFrameBuffer`、`SupportsBackbufferRegionCopy`、`PrepareBackbufferRegionSnapshot(RectangleI)` | 自定义渲染后端实现 | 补齐三个成员；若不支持区域拷贝，`SupportsBackbufferRegionCopy` 返回 `false` 且快照返回 `null` | [图形](Graphics-图形) |
| `ICharacterGlyph` 新增 `int Codepoint` | 自定义字形实现 | 实现 `Codepoint`；`Character` 保留（非 BMP 返回 `'\0'`） | [字体文本](Text-Fonts-字体与文本) |
| `IGlyphStore` 新增 `int GetKerning(int,int)` | 自定义字形存储 | 实现该重载（保留 `char` 重载） | [字体文本](Text-Fonts-字体与文本) |
| `CharacterGlyph` 构造函数首参 `char` → `int codepoint` | 直接构造字形的代码 | 多数调用点因 `char` 隐式转换而源兼容；语义改为码点，注意非 BMP 行为 | [字体文本](Text-Fonts-字体与文本) |
| `ITexturedGlyphLookupStore` 新增 `int` 码点重载 | 自定义纹理字形查询实现 | 接口提供默认实现（回退 `char` 版本）；需支持补充平面时才覆写 | [字体文本](Text-Fonts-字体与文本) |
| `AudioThread.InitDevice` 签名变更（现携带 `AudioOutputMode` + 采样率 + 位深） | 框架内部 / friend 程序集 | 内部 API，通常无需处理；仅当直接调用时同步签名 | [音频](Audio-音频) |

#### 2. 能编译但行为 / 数据有变的变更

| 类型 / API | 影响 | 迁移动作 | 详见 |
|---|---|---|---|
| `AudioManager.AudioDeviceNames` / `AudioDevice` 值 | Windows 上新增 ` (WASAPI Exclusive)`、` (ASIO)` 后缀条目 | 不要假设为纯 BASS 设备名；旧值 ` (BASS)` / ` (WASAPI Shared)` 会被自动迁移回写 | [音频](Audio-音频) |
| Windows 默认输出实现（NAudio shared WASAPI） | 音频同步偏移可能与历史不同 | 重新校准音频/判定偏移；如仍要旧行为需显式选择后端 | [音频](Audio-音频) |
| `IniConfigManager<T>.Filename` 默认 `game.ini` → `Ez2game.ini` | 未覆写 `Filename` 的子类会更换落盘文件 | 显式覆写 `Filename`，或迁移旧配置文件 | [平台与其他](Platform-Misc-平台与其他) |
| `FrameworkActionContainer` 切窗口热键 | `LAlt+Enter`（保留 `F11`），不再响应 `RAlt` | 依赖 `RAlt` 触发的组合需改用 `LAlt`；游戏内 `RAlt` 回归普通修饰键 | [输入](Input-输入) |
| `KeyBindingContainer` / `KeyCombination` 入口过滤 `InputKey.None` | 无法映射的扫描码不再进入按下集合 | 移除对「None 参与匹配/占位」的依赖 | [输入](Input-输入) |
| `JoystickButton` 越界原始按钮被丢弃 | 超出 `Button128` 的原始按钮不再可绑定/保留 | 不再依赖越界按钮；轴/hat 合成伪键（`FirstAxisNegative` 起）不受影响 | [输入](Input-输入) |
| `SpriteText` 彩色字形不染色/不阴影 | 视觉行为变化 | 若曾对彩色字形做染色/阴影补偿，按需调整 | [图形](Graphics-图形) |
| `FrameworkSetting` 新增 `AsioUseExternalPCM` | 持久化设置与穷举 switch | 更新 `FrameworkSetting` 的穷举处理（如有）；旧配置文件仍可读 | [平台与其他](Platform-Misc-平台与其他) |

#### 3. 源兼容变更（能编译，无需改）

| 类型 / API | 说明 | 详见 |
|---|---|---|
| `TextureStore` 构造函数新增可选 `preferredAtlasSize`、`atlasLabel` | 按需使用图集命名/首选尺寸 | [图形](Graphics-图形) |
| `TextureAtlas` 构造函数新增可选 `label` | 溢出日志归因 | [图形](Graphics-图形) |
| `ChannelAmplitudes` 构造函数新增可选波形参数、新增 `WaveformSamples` | 需要时域波形时读取新属性 | [音频](Audio-音频) |
| `Game.AddOutlineFont` / `AddOutlineFontFromFile` / `AddVariableFont`、新增数据类型 | 纯新增，按需调用 | [字体文本](Text-Fonts-字体与文本) |
| 输入新增 `JoystickDeviceAxis` / `DeviceAxisChanged` / `SetContinuousAxes` / `IsRepresentable` / `EzSubFrameTimestamp` | 纯新增，按需订阅 | [输入](Input-输入) |
| 音频新增 `EzAsioDeviceManager` / `EzAsioFormatOption` / `AudioOutputMode` / `AudioOutputDefaults` / `IAudioBackend` / EzLatency 全家桶 | 纯新增，按需选用 | [音频](Audio-音频) |
| 图形新增 `BackdropBlurDrawable` / `AcrylicBackdropDrawable` / `IBackdropCaptureSourceProvider` / 透视属性 | 纯新增，按需选用 | [图形](Graphics-图形) |

### 二、无需修改即可受益的改动（零改收益）

| 改动 | 收益 | 详见 |
|---|---|---|
| Windows 默认输出改为 NAudio shared WASAPI（BASS 仅解码）+ MMCSS + 事件同步 | 更低且更稳的默认延迟 | [音频](Audio-音频) |
| 振幅分析按 `AmplitudeProcessingHz` 节流（默认 ≥120Hz） | FFT/电平分析不再每音频帧执行，降低音频线程负担 | [音频](Audio-音频) |
| 新增时域波形 `ChannelAmplitudes.WaveformSamples` | 环形波形可视化不再只能复用 FFT 频谱 | [音频](Audio-音频) |
| `SampleStore` LRU（默认上限 2048） | 限制常驻样本工厂数量，降低内存 | [音频](Audio-音频) |
| 混音器空值守卫、通道初始化/设备切换时序修复 | 减少设备切换与初始化竞态异常 | [音频](Audio-音频) |
| `TextureAtlas` 溢出改为「新增一页而非丢弃旧页」 | 避免浪费旧页、减少图集重建 | [图形](Graphics-图形) |
| 溢出日志带 `Label` 归因 | 快速定位是哪个纹理池溢出 | [图形](Graphics-图形) |
| 彩色字形不染色/不阴影 | emoji 正确显示 | [图形](Graphics-图形) |
| `TextBox` 支持代理对 | 补充平面字符输入/光标正确 | [图形](Graphics-图形) |
| `WaveformGraph` 修复（跳过 0 点重采样等） | 波形渲染更稳 | [图形](Graphics-图形) |
| 无边框/全屏允许撕裂 | `Unlimited` 帧同步不再被合成器顶死 | [平台与其他](Platform-Misc-平台与其他) |
| 帧统计按需采集 | 无人查看性能数据时零开销 | [平台与其他](Platform-Misc-平台与其他) |
| SDL3 退出清理超时直接退出 | 减轻关进程后后台僵持 | [平台与其他](Platform-Misc-平台与其他) |
| 逐设备摇杆轴隔离 | 多手柄/多转盘互不覆盖（BMS 转盘必需） | [输入](Input-输入) |
| `InputKey.None` 入口过滤 | 未映射扫描码不再破坏精确匹配组合 | [输入](Input-输入) |
| 越界手柄按钮过滤 | 不再污染按下集合、不再破坏键位 | [输入](Input-输入) |
| EzLatency 框架（默认关闭） | 需要时可直接接入输入–播放延迟测量 | [音频](Audio-音频) |
| OT-SVG 彩色 emoji（`plutosvgft`）与轮廓/可变字体 | 系统 emoji 与可变字体可显示（需配套注册） | [字体文本](Text-Fonts-字体与文本) |

### 三、迁移检查清单

1. 编译：处理 `IRenderer`、`ICharacterGlyph`、`IGlyphStore` 的新成员。
2. 配置：确认 `IniConfigManager` 子类的 `Filename`；确认 `Ez2game.ini` 落盘位置。
3. 音频：核对音频设备名后缀、Windows 默认输出与同步偏移。
4. 输入：核对 `RAlt` 相关快捷键、键位组合中是否混入 `InputKey.None`。
5. 文本：核对自定义字形/文本代码是否假定 `char` 语义。
6. 视觉：核对彩色字形的染色/阴影补偿。

---

<a id="english"></a>

## English

This page targets code **migrating from official `ppy/osu-framework` to ez fw**: first the **migration items** needing code/config edits, then the **drop-in benefits** requiring no code changes. Each row links to the topic page. No code samples.

> Legend: `Breaking` = must change; `Behaviour` = compiles but behaviour/file/data changes; `Source-compatible` = compiles as-is (optional params/members added).
> Scope note: this page describes ez fw's differences vs **upstream**. Official APIs not listed here are generally compatible.

### 1. Changes requiring migration (official → ez fw)

#### 1a. Breaking changes (must change code)

| Type / API | Affected | Migration | See |
|---|---|---|---|
| `IRenderer` gained `CurrentFrameBuffer`, `SupportsBackbufferRegionCopy`, `PrepareBackbufferRegionSnapshot(RectangleI)` | Custom renderer backends | Implement all three; return `false` / `null` if region copy is unsupported | [Graphics](Graphics-图形) |
| `ICharacterGlyph` gained `int Codepoint` | Custom glyph implementations | Implement `Codepoint`; `Character` is kept (returns `'\0'` for non-BMP) | [Text & Fonts](Text-Fonts-字体与文本) |
| `IGlyphStore` gained `int GetKerning(int,int)` | Custom glyph stores | Implement the overload (keep the `char` one) | [Text & Fonts](Text-Fonts-字体与文本) |
| `CharacterGlyph` ctor first param `char` → `int codepoint` | Code constructing glyphs | Mostly source-compatible via implicit `char`→`int`; semantics are now codepoints — mind non-BMP | [Text & Fonts](Text-Fonts-字体与文本) |
| `ITexturedGlyphLookupStore` gained `int` codepoint overloads | Custom textured-glyph lookups | Default implementations fall back to `char`; override only for supplementary planes | [Text & Fonts](Text-Fonts-字体与文本) |
| `AudioThread.InitDevice` signature (now `AudioOutputMode` + sample rate + bit depth) | Framework internals / friend assemblies | Internal API; sync only if you call it directly | [Audio](Audio-音频) |

#### 1b. Compiles but behaviour / data changes

| Type / API | Impact | Migration | See |
|---|---|---|---|
| `AudioManager.AudioDeviceNames` / `AudioDevice` values | Windows gains ` (WASAPI Exclusive)` and ` (ASIO)` suffixed entries | Don't assume bare BASS names; legacy ` (BASS)` / ` (WASAPI Shared)` values are auto-migrated | [Audio](Audio-音频) |
| Windows default output (NAudio shared WASAPI) | Sync offset may differ from history | Re-calibrate audio/judgement offset; opt into a backend explicitly for old behaviour | [Audio](Audio-音频) |
| `IniConfigManager<T>.Filename` default `game.ini` → `Ez2game.ini` | Subclasses not overriding `Filename` change their file | Override `Filename` explicitly, or migrate the old config file | [Platform & Misc](Platform-Misc-平台与其他) |
| `FrameworkActionContainer` window hotkey | `LAlt+Enter` (with `F11`); `RAlt` no longer responds | Change `RAlt`-based triggers to `LAlt`; `RAlt` returns to being a normal modifier in-game | [Input](Input-输入) |
| `KeyBindingContainer` / `KeyCombination` filter `InputKey.None` at entry | Unmapped scancodes no longer enter the pressed set | Remove reliance on "None participates/is a placeholder" | [Input](Input-输入) |
| Out-of-range raw `JoystickButton`s dropped | Buttons beyond `Button128` are no longer bindable/retained | Stop relying on out-of-range buttons; axis/hat pseudo-keys (from `FirstAxisNegative`) are unaffected | [Input](Input-输入) |
| `SpriteText` colour glyphs skip tint/shadow | Visual behaviour change | Adjust any tint/shadow compensation for colour glyphs | [Graphics](Graphics-图形) |
| `FrameworkSetting` gained `AsioUseExternalPCM` | Persisted settings and exhaustive switches | Update exhaustive `FrameworkSetting` handling if any; old config files still parse | [Platform & Misc](Platform-Misc-平台与其他) |

#### 1c. Source-compatible additions (no edits needed)

| Type / API | Notes | See |
|---|---|---|
| `TextureStore` ctor gained optional `preferredAtlasSize`, `atlasLabel` | Opt-in atlas naming / preferred size | [Graphics](Graphics-图形) |
| `TextureAtlas` ctor gained optional `label` | Overflow log attribution | [Graphics](Graphics-图形) |
| `ChannelAmplitudes` ctor gained optional waveform param; new `WaveformSamples` | Read the new property when time-domain waveform is needed | [Audio](Audio-音频) |
| `Game.AddOutlineFont` / `AddOutlineFontFromFile` / `AddVariableFont` and new types | Purely additive, opt-in | [Text & Fonts](Text-Fonts-字体与文本) |
| Input additions `JoystickDeviceAxis` / `DeviceAxisChanged` / `SetContinuousAxes` / `IsRepresentable` / `EzSubFrameTimestamp` | Purely additive, opt-in | [Input](Input-输入) |
| Audio additions `EzAsioDeviceManager` / `EzAsioFormatOption` / `AudioOutputMode` / `AudioOutputDefaults` / `IAudioBackend` / EzLatency suite | Purely additive, opt-in | [Audio](Audio-音频) |
| Graphics additions `BackdropBlurDrawable` / `AcrylicBackdropDrawable` / `IBackdropCaptureSourceProvider` / perspective properties | Purely additive, opt-in | [Graphics](Graphics-图形) |

### 2. Drop-in benefits (no code changes)

| Change | Benefit | See |
|---|---|---|
| Windows default output is NAudio shared WASAPI (BASS decodes only) + MMCSS + event sync | Lower, more stable default latency | [Audio](Audio-音频) |
| Amplitude analysis throttled by `AmplitudeProcessingHz` (≥120Hz) | FFT/level analysis no longer runs every audio frame | [Audio](Audio-音频) |
| New time-domain `ChannelAmplitudes.WaveformSamples` | Ring-waveform visuals no longer reuse FFT spectra only | [Audio](Audio-音频) |
| `SampleStore` LRU (default cap 2048) | Bounds resident sample factories, reduces memory | [Audio](Audio-音频) |
| Mixer null guards and channel-init/device-switch ordering fixes | Fewer device-switch/init race exceptions | [Audio](Audio-音频) |
| `TextureAtlas` overflow now adds a page instead of discarding the old one | Avoids wasting old pages / atlas rebuilds | [Graphics](Graphics-图形) |
| Overflow logs carry `Label` attribution | Quickly identify which texture pool overflowed | [Graphics](Graphics-图形) |
| Colour glyphs skip tint/shadow | Emoji render correctly | [Graphics](Graphics-图形) |
| `TextBox` supports surrogate pairs | Supplementary-plane input/caret correctness | [Graphics](Graphics-图形) |
| `WaveformGraph` fixes (skip 0-point resampling, etc.) | More robust waveform rendering | [Graphics](Graphics-图形) |
| Tearing allowed in borderless/fullscreen | `Unlimited` frame sync not clamped by the compositor | [Platform & Misc](Platform-Misc-平台与其他) |
| On-demand frame statistics | Zero cost when nothing observes perf data | [Platform & Misc](Platform-Misc-平台与其他) |
| SDL3 exit cleanup timeout | Fewer hung background processes after exit | [Platform & Misc](Platform-Misc-平台与其他) |
| Per-device joystick axis isolation | Multiple pads/turntables no longer overwrite each other | [Input](Input-输入) |
| `InputKey.None` entry filtering | Unmapped scancodes no longer break exact-match combinations | [Input](Input-输入) |
| Out-of-range joystick button filtering | No longer pollutes the pressed set or breaks bindings | [Input](Input-输入) |
| EzLatency framework (off by default) | Ready-to-use input→playback latency measurement | [Audio](Audio-音频) |
| OT-SVG colour emoji (`plutosvgft`) plus outline/variable fonts | System emoji and variable fonts become renderable (with registration) | [Text & Fonts](Text-Fonts-字体与文本) |

### 3. Migration checklist

1. Build: handle the new `IRenderer`, `ICharacterGlyph`, `IGlyphStore` members.
2. Config: confirm `IniConfigManager` subclass `Filename`; confirm the `Ez2game.ini` location.
3. Audio: verify device-name suffixes, Windows default output and sync offset.
4. Input: verify `RAlt` shortcuts and that key combinations never contain `InputKey.None`.
5. Text: check custom glyph/text code that assumes `char` semantics.
6. Visuals: check tint/shadow compensation for colour glyphs.

---

[← 平台与其他 Platform & Misc](Platform-Misc-平台与其他) · [游戏侧应用索引 Game Usage →](Game-Usage-游戏侧应用索引)
