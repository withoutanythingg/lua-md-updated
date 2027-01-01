---
description: Draggable Lua windows, buttons, hit boxes, toggles, and sliders.
---

# Windows & controls (draw.\*)

The UI layer is immediate-mode: call the controls every frame, keep IDs stable, and use the position returned by `BeginWindow`.

## `draw.BeginWindow` → boolean, number, number, number, number

Creates or updates a draggable window and returns its current state.

### Signature

```lua
function draw.BeginWindow(id, x?, y?, width?, height?, title?)
    -> open, current_x, current_y, current_width, current_height
```

### Parameters

* `id` — stable short string identifier
* `x`, `y` — initial position
* `width`, `height` — initial size
* `title` — optional header title

The initial values are used only on the first call for an ID. The header can be dragged and collapsed.

### Example

```lua
local open, x, y, width, height = draw.BeginWindow(
    "settings", 40, 40, 360, 240, "Settings")

if open then
    draw.Text(x + 16, y + 48, "Content follows the window", teal, 13)
end

draw.EndWindow()
```

## `draw.EndWindow` → void

Ends the current window scope.

```lua
draw.EndWindow()
```

Always call it after `BeginWindow`, including when the window is closed.

## `draw.Button` → boolean

Draws a button and returns `true` on the click frame.

### Signature

```lua
function draw.Button(id, label, x, y, width, height) -> boolean
```

### Example

```lua
if draw.Button("run", "Run", x + 16, y + 80, 100, 28) then
    print("clicked")
end
```

## `draw.HitBox` → boolean, boolean

Provides an invisible interaction rectangle for custom controls.

### Signature

```lua
function draw.HitBox(id, x, y, width, height) -> pressed, hovered
```

### Example

```lua
local pressed, hovered = draw.HitBox("custom", x + 16, y + 120, 160, 28)
if hovered then
    draw.RectFilled(x + 16, y + 120, 160, 28, teal, 6)
end
if pressed then print("custom pressed") end
```

## `draw.Toggle` → boolean

Draws a checkbox-like toggle.

### Signature

```lua
function draw.Toggle(id, label, x, y, width, height, default) -> boolean
```

The `default` value is used only when the ID is first seen.

### Example

```lua
enabled = draw.Toggle("enabled", "Enabled", x + 16, y + 160, 300, 24, enabled)
```

## `draw.Slider` → number

Draws a horizontal slider and returns its retained value.

### Signature

```lua
function draw.Slider(id, label, x, y, width, minimum, maximum, initial) -> number
```

### Example

```lua
amount = draw.Slider("amount", "Amount", x + 16, y + 205, 300, 0, 100, amount)
```

The `initial` value is used only on first creation. Keep `id` stable between frames.

## `draw.SetWindowOpen` → void

Opens or closes a window by ID.

```lua
draw.SetWindowOpen("settings", false)
```

## `draw.IsWindowOpen` → boolean

Returns whether a window is currently open.

```lua
if draw.IsWindowOpen("settings") then
    print("visible")
end
```

## Complete controls example

```lua
local enabled = false
local amount = 50

function on_frame()
    draw.Clear()
    local open, x, y = draw.BeginWindow("demo", 80, 80, 380, 260, "Demo")
    if open then
        enabled = draw.Toggle("demo.enabled", "Enabled", x + 16, y + 70, 300, 24, enabled)
        amount = draw.Slider("demo.amount", "Amount", x + 16, y + 120, 300, 0, 100, amount)
        if draw.Button("demo.log", "Log value", x + 16, y + 180, 110, 30) then
            print(enabled, amount)
        end
    end
    draw.EndWindow()
end
```
