# 图形 / Graphics

[← 首页](Home) · 中文 | [English ↓](#english)

本页列出 ez fw 在图形与渲染层的**新增 API**、**需要迁移的改动**与**零改收益**。不含代码示例。

> 分类标签：**新增** / **迁移** / **零改**。

---

## 中文

### 新增 API

| API | 命名空间 | 用途 |
|---|---|---|
| `BackdropBlurDrawable` | `Graphics` | 局部毛玻璃：复用显式捕获源的当帧 draw node，对指定子树做高斯虚化。公开成员：`EffectEnabled`、`BlurSigma`、`BlurRotation`、`FrameBufferScale`、`CaptureTarget`、`CaptureTargets`、`CaptureSourceProvider` |
| `AcrylicBackdropDrawable` | `Graphics` | 全局亚克力：内容无关地虚化「自身矩形下方已渲染内容」，直接采样下层离屏缓冲。公开成员：`EffectEnabled`、`BlurSigma`、`BlurRotation`、`FrameBufferScale` |
| `IBackdropCaptureSourceProvider` | `Graphics` | 捕获源提供者抽象，暴露 `CaptureSources`，供毛玻璃类容器消费 |
| `CopyBackbufferRegionEvent` | `Graphics.Rendering.Deferred.Events` | 延迟渲染管线中的「后备缓冲区域拷贝」事件，支撑 D3D11 下的亚克力快照 |
| `GraphicsPipelineState` | `Graphics.Veldrid.Pipelines` | 帧中管线状态描述，用于在区域拷贝前后恢复管线状态，避免破坏渲染 |

### 透视着色

| API | 命名空间 | 用途 |
|---|---|---|
| `BufferedContainer.VerticalPerspective` | `Graphics.Containers` | 垂直透视强度（真透视 shader），用于轨道等 2.5D 效果 |
| `BufferedContainer.PerspectiveScale` | `Graphics.Containers` | 透视缩放中心（`Vector2`） |
| `BufferedContainer.PerspectiveVerticalOffset` | `Graphics.Containers` | 透视垂直偏移 |
| `FragmentShaderDescriptor.PERSPECTIVE` | `Graphics.Shaders` | 透视 shader 描述符；对应资源 `sh_Perspective.fs` |

### 修改的上游类型

| 类型 | 标签 | 说明 |
|---|---|---|
| `IRenderer` | **迁移** | 新增 `CurrentFrameBuffer`、`SupportsBackbufferRegionCopy`、`PrepareBackbufferRegionSnapshot(RectangleI)`；自定义渲染后端实现必须补齐这三个成员 |
| `Renderer` / `VeldridRenderer` / `VeldridDevice` | 零改 | 实现后备缓冲区域快照与当前帧缓冲暴露；D3D11 下避免亚克力闪烁与管线状态破坏 |
| `GraphicsPipeline` / `DeferredRenderer` / `EventProcessor` / `RenderEvent` / `RenderEventType` | 零改 | 接入区域拷贝事件类型与管线状态恢复 |
| `BufferedContainer`（含 `DrawNode`） | 新增 | 新增透视属性；其余为配合 shader 的绘制节点改动 |
| `TextureAtlas` | 零改 | 溢出时**新增一页而非丢弃旧页**，货架状态改为 O(1) 维护；新增内部 `Label`（用于溢出日志归因）与 `PageCount` |
| `TextureStore` | 新增（源兼容） | 构造函数新增可选 `preferredAtlasSize`、`atlasLabel`；新增 `ClearCache(bool disposeAtlas)`。图集命名让溢出日志可归因到具体纹理池 |
| `WaveformGraph` | 零改 | 跳过 0 点重采样、布局与波形相关修复 |
| `SpriteText` / `SpriteText.DrawNode` | 零改 | 彩色字形（如 emoji）不参与染色与阴影，按原色绘制 |
| `TextBox` | 零改 | 支持代理对（surrogate pair）输入与光标移动 |
| `TargetGroupingTransformTracker` | 零改 | 目标分组变换追踪的相关修复/优化 |

### 相关配置与资源

| 名称 | 位置 | 说明 |
|---|---|---|
| `sh_Perspective.fs` | `osu.Framework/Resources/Shaders/` | 透视片元着色器资源 |
| `FragmentShaderDescriptor.PERSPECTIVE` | `Graphics.Shaders.ShaderManager` | shader 名称常量 `"Perspective"` |
| 无新增图形 ini 键 | — | 亚克力/毛玻璃等由宿主自行暴露设置 |

### 一句话结论

- **新增**：局部毛玻璃、全局亚克力、透视着色、图集命名与首选尺寸、`ClearCache`。
- **迁移**：`IRenderer` 新增三个成员（自定义渲染后端必须实现）；`TextureAtlas` / `TextureStore` 构造函数新增可选参数（源兼容）。
- **零改**：图集溢出不再浪费旧页、溢出日志可归因、彩色字形正确渲染、代理对文本、波形修复。

---

<a id="english"></a>

## English

### Added APIs

| API | Namespace | Purpose |
|---|---|---|
| `BackdropBlurDrawable` | `Graphics` | Local frosted glass: reuses explicitly captured sources' current-frame draw nodes and Gaussian-blurs a subtree. Members: `EffectEnabled`, `BlurSigma`, `BlurRotation`, `FrameBufferScale`, `CaptureTarget`, `CaptureTargets`, `CaptureSourceProvider` |
| `AcrylicBackdropDrawable` | `Graphics` | Content-agnostic acrylic blurring whatever is already rendered under its rect by sampling the offscreen buffer beneath. Members: `EffectEnabled`, `BlurSigma`, `BlurRotation`, `FrameBufferScale` |
| `IBackdropCaptureSourceProvider` | `Graphics` | Capture-source provider abstraction exposing `CaptureSources` for blur containers |
| `CopyBackbufferRegionEvent` | `Graphics.Rendering.Deferred.Events` | Deferred-pipeline "copy backbuffer region" event backing D3D11 acrylic snapshots |
| `GraphicsPipelineState` | `Graphics.Veldrid.Pipelines` | Mid-frame pipeline state description used to restore state around region copies without corrupting rendering |

### Perspective shader

| API | Namespace | Purpose |
|---|---|---|
| `BufferedContainer.VerticalPerspective` | `Graphics.Containers` | Vertical perspective strength (true perspective shader) for 2.5D track effects |
| `BufferedContainer.PerspectiveScale` | `Graphics.Containers` | Perspective scale centre (`Vector2`) |
| `BufferedContainer.PerspectiveVerticalOffset` | `Graphics.Containers` | Perspective vertical offset |
| `FragmentShaderDescriptor.PERSPECTIVE` | `Graphics.Shaders` | Perspective shader descriptor; backs `sh_Perspective.fs` |

### Modified upstream types

| Type | Class | Notes |
|---|---|---|
| `IRenderer` | **Migrate** | New `CurrentFrameBuffer`, `SupportsBackbufferRegionCopy`, `PrepareBackbufferRegionSnapshot(RectangleI)`; custom renderer backends must implement all three |
| `Renderer` / `VeldridRenderer` / `VeldridDevice` | Drop-in | Implement backbuffer region snapshots and current-framebuffer exposure; avoids acrylic flicker / pipeline corruption on D3D11 |
| `GraphicsPipeline` / `DeferredRenderer` / `EventProcessor` / `RenderEvent` / `RenderEventType` | Drop-in | Wire the region-copy event type and pipeline-state restore |
| `BufferedContainer` (incl. `DrawNode`) | Added | New perspective properties; draw-node changes to drive the shader |
| `TextureAtlas` | Drop-in | On overflow it **adds a page instead of discarding the old one**; shelf state maintained O(1); internal `Label` (overflow log attribution) and `PageCount` added |
| `TextureStore` | Added (source-compatible) | Ctor gained optional `preferredAtlasSize`, `atlasLabel`; new `ClearCache(bool disposeAtlas)`. Atlas naming attributes overflow logs to a specific texture pool |
| `WaveformGraph` | Drop-in | Skips 0-point resampling; layout/waveform fixes |
| `SpriteText` / `SpriteText.DrawNode` | Drop-in | Colour glyphs (e.g. emoji) skip tint and shadow and draw in their native colours |
| `TextBox` | Drop-in | Surrogate-pair input and caret movement |
| `TargetGroupingTransformTracker` | Drop-in | Fixes/optimisation for grouping transform tracking |

### Related config and resources

| Name | Location | Notes |
|---|---|---|
| `sh_Perspective.fs` | `osu.Framework/Resources/Shaders/` | Perspective fragment shader resource |
| `FragmentShaderDescriptor.PERSPECTIVE` | `Graphics.Shaders.ShaderManager` | Shader name constant `"Perspective"` |
| No new graphics ini keys | — | Acrylic/blur toggles are exposed by the host |

### Summary

- **Added**: local frosted glass, global acrylic, perspective shader, atlas naming/preferred size, `ClearCache`.
- **Migrate**: `IRenderer` gained three members (custom backends must implement); `TextureAtlas` / `TextureStore` ctors gained optional params (source-compatible).
- **Drop-in**: atlas overflow no longer wastes old pages, attributable overflow logs, correct colour-glyph rendering, surrogate-pair text, waveform fixes.

---

[← 音频 Audio](Audio-音频) · [输入 Input →](Input-输入)
