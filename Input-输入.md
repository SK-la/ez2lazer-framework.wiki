# 输入 / Input

[← 首页](Home) · 中文 | [English ↓](#english)

本页列出 ez fw 在输入层的**新增 API**、**需要迁移的改动**与**零改收益**。不含代码示例。

> 分类标签：**新增** / **迁移** / **零改**。

---

## 中文

### 新增 API

| API | 命名空间 | 用途 |
|---|---|---|
| `JoystickDeviceAxis`（`readonly struct`） | `Input` | 带设备标识的摇杆轴采样，避免多手柄/多转盘互相覆盖。字段：`InstanceId`（SDL 实例 ID）、`Guid`（设备 GUID 字符串，跨会话相对稳定）、`Name`、`AxisIndex`（0 基轴下标）、`Value`（约 `[-1, 1]`，未经死区重标定） |
| `JoystickHandler.DeviceAxisChanged` | `Input.Handlers.Joystick` | 逐设备轴变化事件（`Action<JoystickDeviceAxis>`） |
| `JoystickHandler.SetContinuousAxes` | `Input.Handlers.Joystick` | 把指定轴声明为连续轴，规避框架合成的方向虚拟键 |
| `JoystickButtonExtensions.IsRepresentable` | `Extensions` | 判定设备上报的原始按钮下标是否可被 `JoystickButton`（及 `InputKey`）表示；越界按钮在下沉点被丢弃，避免污染按下集合 |
| `InputManager.EzSubFrameTimestamp` | `Input` | 亚帧时间戳（静态 `long`），记录最近一次按键/鼠标按下事件到达时的挂钟时刻，供 EzLatency 做输入打点 |
| `KeyboardKeyInput.WallTimestamp` / `MouseButtonInput.WallTimestamp` | `Input.StateChanges` | 输入状态变更的挂钟时间戳（`init`） |

### 修改的上游类型

| 类型 | 标签 | 说明 |
|---|---|---|
| `FrameworkActionContainer` | **迁移** | 切窗口模式热键改为 `LAlt+Enter`（并保留 `F11`），不再用 `RAlt`，解决 mania 10k+ 玩家 RAlt 与游戏键冲突 |
| `KeyBindingContainer` / `KeyCombination` | **迁移（行为）** | 在入口丢弃 `InputKey.None`：无法映射的扫描码不再进入按下集合，也不再破坏精确匹配组合。依赖旧「None 参与匹配」行为的逻辑需调整 |
| `JoystickHandler` / `JoystickAxisEventManager` / `JoystickAxisInput` | 新增 | 逐设备轴事件接入 SDL2/SDL3 窗口；连续轴声明；轴虚拟键范围（`JoystickButton.FirstAxisNegative` 起） |
| `InputManager` | 零改 | 记录 `EzSubFrameTimestamp`；其余为轴事件路由 |
| `PassThroughInputManager` | 零改 | KeyDown（非重复）时向 EzLatency 上报输入事件 |
| `KeyDownEvent` / `ButtonEventManager` / `MouseButtonEventManager` | 零改 | 配合 `InputKey.None` 过滤与时间戳传递 |
| `JoystickButton`（枚举范围） | 迁移（边界） | 超出 `Button128` 的原始按钮不再被绑定/保留；轴与 hat 合成伪键（`FirstAxisNegative` 起）始终视为可表示 |
| SDL2/SDL3 窗口输入（`SDL2Window.Input`、`SDL3Window.Input`） | 零改 | 逐设备轴事件上报、窗口模式与退出清理相关修复 |

### 与主仓的配合（游戏侧，非框架 API）

| 名称 | 位置 | 说明 |
|---|---|---|
| `ScratchAxisDeviceTracker` | `osu.Game/EzOsuGame/Input/` | 订阅 `JoystickHandler.DeviceAxisChanged`，按 `Guid`/`AxisIndex` 维护轴值 |
| `ScratchAxisProcessor` / `ScratchAxisPair` / `ScratchAxisBinding` / `ScratchAxisDirection` | 同上 | 转盘轴的处理与绑定 |
| `EzScratchAxisSettings` | `osu.Game/EzOsuGame/Overlays/` | 轴学习/预览 UI |

### 一句话结论

- **新增**：逐设备摇杆轴（`JoystickDeviceAxis` + `DeviceAxisChanged` + `SetContinuousAxes`）、越界按钮判定、亚帧时间戳。
- **迁移**：切窗口热键 `LAlt+Enter`；`InputKey.None` 入口过滤；超范围手柄按钮不再可绑定。
- **零改**：多设备轴不再互相覆盖、越界按钮不再污染按下集合、输入事件带挂钟时间戳。

---

<a id="english"></a>

## English

### Added APIs

| API | Namespace | Purpose |
|---|---|---|
| `JoystickDeviceAxis` (`readonly struct`) | `Input` | Device-tagged joystick axis sample so multiple pads/turntables do not overwrite each other. Fields: `InstanceId` (SDL instance), `Guid` (session-stable device GUID string), `Name`, `AxisIndex` (0-based), `Value` (≈`[-1, 1]`, pre-deadzone) |
| `JoystickHandler.DeviceAxisChanged` | `Input.Handlers.Joystick` | Per-device axis change event (`Action<JoystickDeviceAxis>`) |
| `JoystickHandler.SetContinuousAxes` | `Input.Handlers.Joystick` | Declares axes as continuous to bypass the framework's synthesised direction pseudo-buttons |
| `JoystickButtonExtensions.IsRepresentable` | `Extensions` | Whether a raw device button index can be represented by `JoystickButton` (and `InputKey`); out-of-range buttons are dropped at the entry point instead of polluting the pressed set |
| `InputManager.EzSubFrameTimestamp` | `Input` | Sub-frame timestamp (static `long`) of the last key/mouse press arrival, used by EzLatency for input stamping |
| `KeyboardKeyInput.WallTimestamp` / `MouseButtonInput.WallTimestamp` | `Input.StateChanges` | Wall-clock timestamps on input state changes (`init`) |

### Modified upstream types

| Type | Class | Notes |
|---|---|---|
| `FrameworkActionContainer` | **Migrate** | Window-mode hotkey is now `LAlt+Enter` (with `F11` kept); `RAlt` no longer triggers it — fixes RAlt conflicts for mania 10k+ players |
| `KeyBindingContainer` / `KeyCombination` | **Migrate (behaviour)** | `InputKey.None` is dropped at the entry point: unmapped scancodes no longer enter the pressed set nor break exact-match combinations. Logic relying on the old "None participates" behaviour must adapt |
| `JoystickHandler` / `JoystickAxisEventManager` / `JoystickAxisInput` | Added | Per-device axis events from SDL2/SDL3 windows; continuous axes; axis pseudo-button range (from `JoystickButton.FirstAxisNegative`) |
| `InputManager` | Drop-in | Records `EzSubFrameTimestamp`; rest is axis routing |
| `PassThroughInputManager` | Drop-in | Reports input events to EzLatency on non-repeat KeyDown |
| `KeyDownEvent` / `ButtonEventManager` / `MouseButtonEventManager` | Drop-in | Support `InputKey.None` filtering and timestamp propagation |
| `JoystickButton` (enum range) | Migrate (boundary) | Raw buttons beyond `Button128` are no longer bindable/retained; synthesised axis/hat pseudo-keys (from `FirstAxisNegative`) are always representable |
| SDL2/SDL3 window input (`SDL2Window.Input`, `SDL3Window.Input`) | Drop-in | Per-device axis reporting and window-mode / exit-cleanup fixes |

### Game-side counterparts (not framework APIs)

| Name | Location | Notes |
|---|---|---|
| `ScratchAxisDeviceTracker` | `osu.Game/EzOsuGame/Input/` | Subscribes to `JoystickHandler.DeviceAxisChanged`, tracks axis values by `Guid`/`AxisIndex` |
| `ScratchAxisProcessor` / `ScratchAxisPair` / `ScratchAxisBinding` / `ScratchAxisDirection` | same | Turntable axis processing and binding |
| `EzScratchAxisSettings` | `osu.Game/EzOsuGame/Overlays/` | Axis learning/preview UI |

### Summary

- **Added**: per-device joystick axes (`JoystickDeviceAxis` + `DeviceAxisChanged` + `SetContinuousAxes`), representability check, sub-frame timestamps.
- **Migrate**: window hotkey `LAlt+Enter`; `InputKey.None` entry filtering; out-of-range joystick buttons no longer bindable.
- **Drop-in**: devices no longer overwrite each other's axes, out-of-range buttons no longer pollute the pressed set, input events carry wall-clock timestamps.

---

[← 图形 Graphics](Graphics-图形) · [字体与文本 Text / Fonts →](Text-Fonts-字体与文本)
