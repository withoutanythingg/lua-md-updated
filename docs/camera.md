---
description: Camera access, camera state, field of view, and projection.
---

# Camera (camera methods)

The active camera is returned by `Workspace:GetCamera()`. It is represented by the same Instance userdata as the rest of the bridge.

## `workspace:GetCamera` → Instance?

Returns the active camera object.

### Example

```lua
local camera = workspace:GetCamera()
if camera then
    print(camera:GetCameraPosition())
end
```

## `camera:GetCameraPosition` → Vector3

Returns the camera position.

```lua
local position = camera:GetCameraPosition()
print(position.X, position.Y, position.Z)
```

## `camera:GetCameraRotation` → table

Returns the camera rotation matrix.

```lua
local rotation = camera:GetCameraRotation()
```

## `camera:GetDimensions` → Vector3

Returns the visual engine dimensions.

```lua
local dimensions = camera:GetDimensions()
print(dimensions.X, dimensions.Y)
```

## `camera:GetViewMatrix` → table

Returns the current view matrix used by projection.

```lua
local view = camera:GetViewMatrix()
```

## `camera:SetCameraPosition` → boolean

Writes a camera position and returns the read-back verification result.

```lua
local ok = camera:SetCameraPosition(Vector3.new(0, 10, 0))
print("camera position:", ok)
```

## `camera:SetCameraType` → boolean

Writes the camera type integer.

```lua
camera:SetCameraType(0)
```

## `camera:SetCameraSubject` → boolean

Sets the camera subject. The argument must be an Instance userdata.

```lua
local character = Players:GetLocalPlayer():GetCharacter()
if character then
    camera:SetCameraSubject(character)
end
```

## `camera:WriteCameraRotations` → boolean

Writes a nine-number rotation matrix.

```lua
local rotation = {
    1, 0, 0,
    0, 1, 0,
    0, 0, 1
}
camera:WriteCameraRotations(rotation)
```

## `camera:SetFOV` / `SetFieldOfView` → boolean

Sets the field of view. `SetFieldOfView` is an alias.

```lua
camera:SetFOV(70)
camera:SetFieldOfView(70)
```

## Projection example

```lua
local point = Vector3.new(0, 5, 0)
local x, y, visible = draw.WorldToScreen(point)
if visible then
    draw.OutlinedText(x, y, "point", { R = 255, G = 255, B = 255, A = 255 }, 13)
end
```
