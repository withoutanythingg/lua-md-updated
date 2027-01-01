---
description: Position and orientation values for geometry and camera helpers.
---

# CFrame (CFrame.\*)

`CFrame` stores a position and three basis vectors. It is useful when a script needs to preserve orientation instead of writing only a Part position.

## Construction

```lua
local origin = CFrame.new(0, 5, 0)
local fromVector = CFrame.new(Vector3.new(10, 2, -4))
local aimed = CFrame.LookAt(Vector3.new(0, 5, 0), Vector3.new(0, 5, -20))
```

```lua
function CFrame.New(x?: number, y?: number, z?: number) -> CFrame
function CFrame.New(position: Vector3) -> CFrame
function CFrame.LookAt(position: Vector3, target: Vector3) -> CFrame
```

`CFrame.new` and `CFrame.lookAt` are aliases.

## Properties

```lua
print(aimed.Position)
print(aimed.RightVector, aimed.UpVector, aimed.LookVector)
```

Properties are `Position`, `RightVector`, `UpVector`, and `LookVector`.

## Methods and operators

```lua
local blended = origin:Lerp(aimed, 0.25)
local matrix = blended:ToMatrix()
local combined = origin * aimed
```

| Method/operator           | Return          |
| ------------------------- | --------------- |
| `frame:Lerp(goal, alpha)` | CFrame          |
| `frame:ToMatrix()`        | 12-number table |
| `frame * other`           | CFrame          |
| `frame == other`          | boolean         |

`Instance:SetCFrame` accepts either a `CFrame` or a `Vector3`. `Instance.CFrame` and `Instance:GetCFrame()` expose the current geometry transform when the underlying object is a supported Part or Camera.
