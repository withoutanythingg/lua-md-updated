---
description: Keyboard state, mouse coordinates, screen size, and projection.
---

# Input (input.\*)

Input helpers are available both as `input.*` and as aliases under `draw.*`. They use the same screen coordinate system as the drawing and control functions.

```lua
input.IsKeyPressed(45)
input.IsKeyDown(0x20)
input.GetScreenSize()
input.GetScreenCenter()
input.GetMousePosition()
input.WorldToScreen(Vector3.new(0, 5, 0))
```

## `draw.IsKeyPressed` → boolean

Returns `true` on the transition where a virtual key is pressed.

### Signature

```lua
function draw.IsKeyPressed(key: integer) -> boolean
```

### Example

```lua
if draw.IsKeyPressed(45) then -- VK_INSERT
    draw.SetWindowOpen("menu", not draw.IsWindowOpen("menu"))
end
```

## `draw.IsKeyDown` → boolean

Returns `true` while a virtual key is held.

### Signature

```lua
function draw.IsKeyDown(key: integer) -> boolean
```

### Example

```lua
if draw.IsKeyDown(0x20) then -- VK_SPACE
    print("space is held")
end
```

Key values are Windows virtual-key codes from `0` to `255`.

## `draw.GetScreenSize` → number, number

Returns the current game window width and height in pixels.

```lua
local width, height = draw.GetScreenSize()
print(width, height)
```

The same method is available as `input.GetScreenSize()`.

## `input.GetScreenCenter` → number, number

Returns the center of the current game window.

```lua
local centerX, centerY = input.GetScreenCenter()
draw.Circle(centerX, centerY, 20, { R = 255, G = 255, B = 255, A = 255 }, 24, 2)
```

`draw.GetScreenCenter()` is an alias.

## `draw.GetMousePosition` → number, number

Returns the current mouse position in the same coordinate system as draw calls.

```lua
local mouseX, mouseY = draw.GetMousePosition()
draw.CircleFilled(mouseX, mouseY, 4, { R = 255, G = 255, B = 255, A = 255 }, 16)
```

The same method is available as `input.GetMousePosition()`.

## `draw.WorldToScreen` → number, number, boolean

Projects a world position to screen coordinates.

### Signatures

```lua
function draw.WorldToScreen(position: Vector3) -> x, y, visible
function draw.WorldToScreen(x, y, z) -> screen_x, screen_y, visible
```

### Example

```lua
local x, y, visible = draw.WorldToScreen(Vector3.new(0, 5, 0))
if visible then
    draw.OutlinedText(x, y, "point",
        { R = 255, G = 255, B = 255, A = 255 }, 13)
end
```

When the visual engine is unavailable, the function returns `-1, -1, false`.

The same projection method is available as `input.WorldToScreen(...)`.

## Key-controlled window

```lua
local menu = true

function on_frame()
    draw.Clear()
    if draw.IsKeyPressed(45) then menu = not menu end

    if menu then
        local open, x, y = draw.BeginWindow("menu", 60, 60, 280, 150, "Menu")
        if open then
            draw.Text(x + 16, y + 52, "Press Insert to hide",
                { 1, 1, 1, 1 }, 14)
        end
        draw.EndWindow()
    end
end
```
