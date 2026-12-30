---
title: Lua API reference
description: Explorer, Vector3, drawing, windows, input, and logging APIs.
---

# Lua API reference

## Conventions

Colors are tables with either `0..255` or `0..1` components:

```lua
local teal = { R = 80, G = 210, B = 191, A = 255 }
local red = { 1.0, 0.2, 0.2, 1.0 } -- array form also works
```

Most methods use Roblox-style colon syntax:

```lua
local part = workspace:FindFirstChild("SomePart")
local name = part and part:GetName()
```

Invalid Explorer lookups return `nil`. Check the result before calling a
method on it.

## Runtime and logging

### `on_frame(dt)`

Optional global callback. `dt` is the current frame delta in seconds.

```lua
function on_frame(dt)
    draw.Clear()
    -- draw the current state here
end
```

### `melatonin`

| API | Description |
| --- | --- |
| `melatonin.version` | Lua bridge version (`"5.4"`). |
| `melatonin.log(...)` | Writes an informational Console entry. |
| `melatonin.warn(...)` | Writes a warning Console entry. |
| `melatonin.error(...)` | Writes an error Console entry. |
| `melatonin.script_name()` | Returns the current `.lua` file name. |

The standard `print(...)` function also writes to Console.

## Explorer roots

All of these return an Explorer `Instance` userdata:

```lua
local gameRoot = explorer.root()
local workspace = explorer.workspace()
local players = explorer.players()

-- Equivalent global roots:
local sameWorkspace = workspace
local samePlayers = Players

local part = explorer.find("Workspace.Map.Spawn")
```

`explorer.find(path)` accepts `.` or `/` separators. `game`, `DataModel`,
`Workspace`, and `Players` may be used as the first path segment.

## Instance properties

These properties are read-only views. Use the explicit setters below when a
script needs to write a value.

| Property | Result |
| --- | --- |
| `Name`, `ClassName`, `FullName`, `Parent`, `Address` | Identity/path data |
| `Character`, `Humanoid`, `Team`, `DisplayName`, `UserId` | Player/model data |
| `Position`, `Size`, `Velocity`, `Rotation`, `MoveDirection` | Geometry data |
| `CanCollide`, `Anchored`, `Color3`, `RigType` | Part/humanoid state |
| `Health`, `MaxHealth` | Humanoid health |
| `Text`, `MeshId`, `SpecialMeshId` | UI/mesh data |
| `Dimensions`, `ViewMatrix`, `TickRate` | Camera/engine data |

Example:

```lua
local localPlayer = Players.LocalPlayer
local character = localPlayer and localPlayer.Character
local root = character and character:FindFirstChild("HumanoidRootPart")

if root then
    print(root.Name, root.Position, root.Velocity)
end
```

## Instance methods

### Search and hierarchy

```lua
instance:GetName()
instance:GetClassName()                 -- also GetClass()
instance:GetFullName()
instance:GetParent()
instance:GetChildren()
instance:GetDescendants()
instance:FindFirstChild(name, recursive)
instance:FindFirstChildOfClass(className)
instance:FindFirstChildWhichIsA(className)
instance:FindFirstDescendant(name)
instance:FindFirstDescendantOfClass(className)
instance:FindFirstDescendantWhichIsA(className)
instance:FindFirstAncestor(name)
instance:FindFirstAncestorOfClass(className)
instance:FindFirstAncestorWhichIsA(className)
instance:IsA(className)
instance:IsDescendantOf(ancestor)
instance:IsAncestorOf(descendant)
instance:HasChildren()
instance:IsValid()
```

`GetChildren()` and `GetDescendants()` return Lua arrays indexed from `1`.

### Player, camera, and game helpers

```lua
game:GetService("Workspace")
Players:GetLocalPlayer()
player:GetCharacter()
model:GetHumanoid()
player:GetUserId()
player:GetDisplayName()
part:GetPosition()
part:GetSize()
part:GetVelocity()
part:GetRotation()
workspace:GetCamera()
game:GameID()
game:PlaceID()
```

The same values are also available through properties such as
`Players.LocalPlayer`, `player.Character`, and `part.Position`.

### Attributes and special data

```lua
local value = instance:GetAttribute("SomeValue")
local numberValue = instance:GetAttributeFloat("SomeNumber")
local primary = model:GetPrimaryPart()
local weapon = character:FindEquippedWeaponModel()
local mesh = part:GetMeshId()
local text = label:GetText()
```

### Writes

Typed setters return `true` when the write and read-back verification succeed.

```lua
local ok = part:SetPosition(Vector3.new(0, 10, 0))
part:SetAnchored(true)
part:SetCanCollide(false)
part:SetColor3(0xff00ffff)
humanoid:SetWalkSpeed(16)
label:SetText("Updated")
```

Available setter groups include:

- `SetName`, `SetParent`, `SetDisplayName`, `SetText`, `SetImage`
- `SetPosition`, `SetSize`, `SetVelocity`, `SetRotation`, `SetCFrame`
- `SetCanCollide`, `SetAnchored`, `SetColor3`, `SetMaterial`
- `SetHealth`, `SetMaxHealth`, `SetWalkSpeed`, `SetJumpPower`, `SetJumpHeight`
- `SetAutoRotate`, `SetPlatformStand`, `SetSit`, `SetUseJumpPower`
- `SetVisible`, `SetBackgroundTransparency`, `SetTextColor3`, `SetZIndex`
- `SetFOV` / `SetFieldOfView`, `SetCameraPosition`, `SetCameraType`,
  `SetCameraSubject`
- `SetSoundId`, `SetVolume`, `SetPlaybackSpeed`, `SetLooped`
- `SetEnabled`, `SetPromptEnabled`, `SetActionText`, `SetObjectText`
- `SetAttribute`, `SetAttributeFloat`, `SetTickRate`, `SetGravity`

Compact property access is also supported:

```lua
part:Set("Anchored", true)
local position = part:Read("Position")
```

## Vector3

```lua
local a = Vector3.new(1, 2, 3)
local b = Vector3.New(4, 5, 6)

local sum = a + b
local delta = b - a
local scaled = a * 2
local length = a.Magnitude
local direction = a.Unit
local dot = a:Dot(b)
local cross = a:Cross(b)
local middle = a:Lerp(b, 0.5)
```

Components are available as `X`, `Y`, and `Z` (lowercase aliases also work).

## Drawing API

All drawing commands use screen coordinates. Call `draw.Clear()` at the start
of `on_frame` so the script redraws only the current frame.

```lua
draw.Line(x1, y1, x2, y2, color, thickness?)
draw.Rect(x, y, width, height, color, radius?, thickness?)
draw.RectFilled(x, y, width, height, color, radius?)
draw.Circle(x, y, radius, color, segments?, thickness?)
draw.CircleFilled(x, y, radius, color, segments?)
draw.Triangle(x1, y1, x2, y2, x3, y3, color, thickness?)
draw.TriangleFilled(x1, y1, x2, y2, x3, y3, color)
draw.Text(x, y, text, color, size?)
draw.OutlinedText(x, y, text, color, size?, outlineColor?)
draw.ProgressBar(x, y, width, height, value, color, background?, radius?)
draw.Poly(points, color, thickness?, closed?)
```

`draw.Poly` expects points like `{ { X = 10, Y = 10 }, { 40, 20 } }`.

### Player tracking

```lua
draw.TrackLocalPlayer(color?, scale?)
draw.TrackPlayer(playerInstance, color?, scale?)
```

These add a live marker command. They can be called every frame or left as a
tracked command after the script has initialized.

### Windows and controls

```lua
local open, x, y, width, height = draw.BeginWindow(
    "window_id", 40, 40, 360, 240, "Window title")

if open then
    -- Coordinates returned by BeginWindow are the window's current position.
    draw.Text(x + 16, y + 48, "Content", color, 13)
    local clicked = draw.Button("button_id", "Run", x + 16, y + 80, 100, 28)
    local pressed, hovered = draw.HitBox("custom_id", x + 16, y + 120, 160, 28)
    enabled = draw.Toggle("toggle_id", "Enabled", x + 16, y + 160, 300, 24, enabled)
    amount = draw.Slider("slider_id", "Amount", x + 16, y + 205, 300, 0, 100, amount)
end

draw.EndWindow()
```

The first argument of `Button`, `HitBox`, `Toggle`, and `Slider` is a stable
control ID. Do not generate a new ID every frame.

```lua
draw.SetWindowOpen("window_id", false)
local isOpen = draw.IsWindowOpen("window_id")
```

The window header can be dragged. Its built-in controls handle close and
collapse. `SetWindowOpen` is useful for a hotkey or another custom button.

### Input and projection

```lua
if draw.IsKeyPressed(45) then -- VK_INSERT
    draw.SetWindowOpen("window_id", not draw.IsWindowOpen("window_id"))
end

if draw.IsKeyDown(0x20) then -- space
    -- key is currently held
end

local width, height = draw.GetScreenSize()
local mouseX, mouseY = draw.GetMousePosition()
local screenX, screenY, visible = draw.WorldToScreen(Vector3.new(0, 5, 0))
```

`draw.Count()` returns the number of queued draw commands. `draw.Clear()` removes
the queued commands and control commands for the current script.

## Complete example: Explorer + overlay

```lua
local color = { R = 80, G = 210, B = 191, A = 255 }
local show = true

function on_frame(dt)
    draw.Clear()

    if draw.IsKeyPressed(45) then
        show = not show
    end

    local root = explorer.root()
    local placeId = root and root.PlaceId or 0
    draw.Text(24, 24, "PlaceId: " .. tostring(placeId), color, 14)

    local localPlayer = Players.LocalPlayer
    local character = localPlayer and localPlayer.Character
    local humanoid = character and character.Humanoid
    if humanoid then
        draw.Text(24, 48, "Health: " .. tostring(humanoid.Health), color, 13)
    end

    if show and localPlayer then
        draw.TrackPlayer(localPlayer, color, 1.0)
    end
end
```

## Common errors

- `attempt to index a nil value`: a lookup returned `nil`; check every optional
  child before indexing it.
- Controls do not respond: call `draw.Clear()` once per frame and keep control
  IDs constant.
- The window moves but widgets lag: use the `x` and `y` returned by
  `draw.BeginWindow`, not the original startup coordinates.
- Nothing is visible: ensure `on_frame` runs, `draw.Clear()` is not called after
  drawing, and the window is still open.
