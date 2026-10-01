# 字体与文本 / Text & Fonts

[← 首页](Home) · 中文 | [English ↓](#english)

本页列出 ez fw 在文本与字体层的**新增 API**、**需要迁移的改动**与**零改收益**。不含代码示例。

> 分类标签：**新增** / **迁移** / **零改**。

---

## 中文

### 背景

上游自合并 TrueType/OpenType 支持后，字形链路仍是 `char`（UTF-16 码元）语义。ez fw 将字形链路扩展为 **`int` 码点**，从而支持补充平面字符（emoji、罕见 CJK 等），并在此之上补齐 **FreeType 轮廓字体**、**可变字体实例**与 **OT-SVG 彩色 emoji**。

### 新增 API

| API | 命名空间 | 用途 |
|---|---|---|
| `OutlineFont` | `Text` | 基于 FreeType 的轮廓字体：加载、族名探测、码点覆盖探测、字形索引/度量/字距、栅格化为 `TextureUpload`、可变字体实例解码、彩色字形标记。静态 `TryGetFamilyName`、`TryHasAnyCodepoint` |
| `OutlineFontStore` | `IO.Stores` | 轮廓字体存储（`FontStore` 子类），支持按**具名实例**或 `FontVariation` 添加实例 |
| `OutlineGlyphStore` | `IO.Stores` | 轮廓字形存储（`IGlyphStore` + `IResourceStore<TextureUpload>`），支持从资源、文件路径、`OutlineFont` + 可变实例构造 |
| `FileResourceStore` | `IO.Stores` | 从绝对文件路径加载字体字节的资源存储，供系统字体接入 |
| `FontVariation` | `Text` | 可变字体实例描述：具名实例（`NamedInstance`）或轴值集合（`Axes`），并可生成实例名 |
| `RawFontVariation` | `Text` | 解码后的可变字体轴值载荷，供 FreeType 调用使用 |
| `NativePlutoSvgFt` | `Text` | PlutoSVG FreeType hooks 的 P/Invoke 封装；随 `ez2lazer.Framework` 的 `runtimes/*/native` 分发，用于 OT-SVG 彩色 emoji 栅格化 |

### 注册入口（`Game`）

| API | 用途 |
|---|---|
| `Game.AddOutlineFont(ResourceStore<byte[]> store, string assetName, FontStore target = null)` | 注册轮廓字体（可指定目标 `FontStore`） |
| `Game.AddOutlineFontFromFile(string filePath, string fontName, int faceIndex = 0, FontStore target = null)` | 从绝对路径注册系统字体（按 face 索引） |
| `Game.AddVariableFont(ResourceStore<byte[]> store, string assetName, FontStore target = null)` | 注册可变字体并返回 `OutlineFontStore`，可继续添加具名/轴值实例 |

### 修改的上游类型

| 类型 | 标签 | 说明 |
|---|---|---|
| `ICharacterGlyph` | **迁移** | 新增 `int Codepoint`；`char Character` 保留（非 BMP 码点返回 `'\0'`）。自定义实现必须补齐 `Codepoint` |
| `CharacterGlyph` | **迁移** | 构造函数首参由 `char character` 改为 `int codepoint`（`char` 可隐式转换，调用点大多源兼容）；新增 `HasColour`；`Character` 变为派生属性 |
| `IGlyphStore` | **迁移** | 新增 `int GetKerning(int leftCodepoint, int rightCodepoint)` 重载；自定义字形存储必须实现 |
| `ITexturedGlyphLookupStore` | **迁移（可选）** | 新增 `int` 码点重载 `Get` / `GetAsync`，默认实现回退到 `char` 版本；实现方可按需覆写 |
| `ITexturedCharacterGlyph` / `TexturedCharacterGlyph` | 零改 | 随 `ICharacterGlyph` 的码点扩展同步 |
| `GlyphStore` | 零改 | 支持 `HasGlyph(int)`、`Get(int)`、`GetKerning(int,int)`；保留 `char` 重载 |
| `FontStore` | 零改 | 接入轮廓字体/可变实例与字形缓存淘汰 |
| `TextBuilder` / `TextBuilderGlyph` | 零改 | 文本布局改按码点处理，支持代理对与补充平面 |
| `SpriteText` | 零改 | 彩色字形不染色/不阴影（见[图形页](Graphics-图形)） |

### 资源与分发

| 名称 | 位置 | 说明 |
|---|---|---|
| `plutosvgft` | `osu.Framework/runtimes/win-x64/native/plutosvgft.dll`、`linux-x64/native/libplutosvgft.so` | OT-SVG hooks 原生库，随 NuGet 分发；缺 RID 时 hooks 注册失败并回退 BMFont，不应导致启动崩溃 |
| `sh_Perspective`（无关） | — | 见图形页 |

### 一句话结论

- **新增**：FreeType 轮廓字体、可变字体实例、OT-SVG 彩色 emoji、从文件路径加载字体、`Game.AddOutlineFont*` 注册入口。
- **迁移**：`ICharacterGlyph` / `IGlyphStore` 新增成员；`CharacterGlyph` 构造函数首参改为 `int` 码点；字形链路由 `char` 转向 `int` 码点。
- **零改**：emoji/补充平面字符可显示、彩色字形按原色绘制、文本布局支持代理对。

---

<a id="english"></a>

## English

### Background

After upstream merged TrueType/OpenType support, the glyph pipeline still used `char` (UTF-16 code-unit) semantics. ez fw extends the pipeline to **`int` codepoints**, enabling supplementary-plane characters (emoji, rare CJK, etc.), and builds **FreeType outline fonts**, **variable-font instances** and **OT-SVG colour emoji** on top.

### Added APIs

| API | Namespace | Purpose |
|---|---|---|
| `OutlineFont` | `Text` | FreeType outline font: loading, family-name probing, codepoint coverage probing, glyph index/metrics/kerning, rasterisation to `TextureUpload`, variable-instance decoding, colour-glyph flag. Statics `TryGetFamilyName`, `TryHasAnyCodepoint` |
| `OutlineFontStore` | `IO.Stores` | Outline font store (`FontStore` subclass); adds instances by **named instance** or `FontVariation` |
| `OutlineGlyphStore` | `IO.Stores` | Outline glyph store (`IGlyphStore` + `IResourceStore<TextureUpload>`); constructible from resources, a file path, or an `OutlineFont` + variable instance |
| `FileResourceStore` | `IO.Stores` | Resource store loading font bytes from an absolute file path, for system fonts |
| `FontVariation` | `Text` | Variable-font instance description: named instance (`NamedInstance`) or axis values (`Axes`), plus instance-name generation |
| `RawFontVariation` | `Text` | Decoded variable-font axis payload used by FreeType calls |
| `NativePlutoSvgFt` | `Text` | P/Invoke wrapper for PlutoSVG FreeType hooks, shipped under `runtimes/*/native` in `ez2lazer.Framework`, used for OT-SVG colour emoji |

### Registration entry points (`Game`)

| API | Purpose |
|---|---|
| `Game.AddOutlineFont(ResourceStore<byte[]> store, string assetName, FontStore target = null)` | Registers an outline font (optional target `FontStore`) |
| `Game.AddOutlineFontFromFile(string filePath, string fontName, int faceIndex = 0, FontStore target = null)` | Registers a system font from an absolute path (by face index) |
| `Game.AddVariableFont(ResourceStore<byte[]> store, string assetName, FontStore target = null)` | Registers a variable font and returns `OutlineFontStore` for further named/axis instances |

### Modified upstream types

| Type | Class | Notes |
|---|---|---|
| `ICharacterGlyph` | **Migrate** | New `int Codepoint`; `char Character` kept (returns `'\0'` for non-BMP). Custom implementations must add `Codepoint` |
| `CharacterGlyph` | **Migrate** | Ctor first parameter changed from `char character` to `int codepoint` (`char` converts implicitly, so most call sites stay source-compatible); new `HasColour`; `Character` is now derived |
| `IGlyphStore` | **Migrate** | New `int GetKerning(int leftCodepoint, int rightCodepoint)` overload; custom glyph stores must implement it |
| `ITexturedGlyphLookupStore` | **Migrate (optional)** | New `int`-codepoint `Get` / `GetAsync` overloads with default fallbacks to the `char` versions; implementers may override |
| `ITexturedCharacterGlyph` / `TexturedCharacterGlyph` | Drop-in | Follow the codepoint extension of `ICharacterGlyph` |
| `GlyphStore` | Drop-in | Supports `HasGlyph(int)`, `Get(int)`, `GetKerning(int,int)`; keeps `char` overloads |
| `FontStore` | Drop-in | Wires outline fonts/variable instances and glyph cache eviction |
| `TextBuilder` / `TextBuilderGlyph` | Drop-in | Layout now works on codepoints; supports surrogate pairs and supplementary planes |
| `SpriteText` | Drop-in | Colour glyphs skip tint/shadow (see [Graphics](Graphics-图形)) |

### Resources and distribution

| Name | Location | Notes |
|---|---|---|
| `plutosvgft` | `osu.Framework/runtimes/win-x64/native/plutosvgft.dll`, `linux-x64/native/libplutosvgft.so` | OT-SVG hooks native library shipped via NuGet; a missing RID soft-fails hooks registration and falls back to BMFont — must not crash startup |

### Summary

- **Added**: FreeType outline fonts, variable-font instances, OT-SVG colour emoji, loading fonts from file paths, `Game.AddOutlineFont*` registration.
- **Migrate**: `ICharacterGlyph` / `IGlyphStore` gained members; `CharacterGlyph` ctor first param is now an `int` codepoint; the glyph pipeline moves from `char` to `int` codepoints.
- **Drop-in**: emoji/supplementary-plane characters render, colour glyphs draw natively, text layout supports surrogate pairs.

---

[← 输入 Input](Input-输入) · [平台与其他 Platform & Misc →](Platform-Misc-平台与其他)
