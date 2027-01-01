---
description: Screen primitives, text, polygons, player tracking, and draw state.
---

# Draw (draw.\*)

`draw` queues screen-space commands for the current script. Call `draw.Clear()` once at the start of `on_frame` and then add the commands for the new frame.

## Color values

Most methods accept RGBA tables in either format:

```lua
local teal = { R = 80, G = 210, B = 191, A = 255 }
local red = { 1.0, 0.2, 0.2, 1.0 }
```

Named fields use `0..255`; array values use `0..1`.

## `draw.Line` → void

Draws a line between two screen points.

### Signature

```lua
function draw.Line(x1, y1, x2, y2, color, thickness?: number)
```

### Example

```lua
draw.Line(20, 20, 220, 20, teal, 2)
```

## `draw.Rect` → void

Draws a rectangle outline.

### Signature

```lua
function draw.Rect(x, y, width, height, color, radius?: number, thickness?: number)
```

### Example

```lua
draw.Rect(40, 50, 180, 80, teal, 8, 2)
```

## `draw.RectFilled` → void

Draws a filled rectangle.

### Signature

```lua
function draw.RectFilled(x, y, width, height, color, radius?: number)
```

### Example

```lua
draw.RectFilled(50, 60, 160, 60, { R = 28, G = 33, B = 39, A = 230 }, 8)
```

## Rounded, gradient, and shadow panels

`RoundRect` and `RoundRectFilled` are readable aliases for the rectangle methods. `GradientRect` interpolates two RGBA colors horizontally. `ShadowRect` adds a soft layered shadow and can optionally draw a fill color as its eighth argument.

```lua
draw.RoundRectFilled(40, 50, 260, 100, teal, 12)
draw.GradientRect(40, 170, 260, 12, teal, { R = 50, G = 100, B = 255, A = 255 }, 6)
draw.ShadowRect(40, 205, 260, 100, { R = 0, G = 0, B = 0, A = 220 }, 18, 10,
    { R = 20, G = 25, B = 30, A = 245 })
```

```lua
function draw.RoundRect(x, y, width, height, color, radius?, thickness?)
function draw.RoundRectFilled(x, y, width, height, color, radius?)
function draw.GradientRect(x, y, width, height, firstColor, secondColor, radius?)
function draw.ShadowRect(x, y, width, height, shadowColor, blur?, radius?, fillColor?)
```

## `draw.Circle` / `draw.CircleFilled` → void

Draws an outline or filled circle.

### Signatures

```lua
function draw.Circle(x, y, radius, color, segments?: integer, thickness?: number)
function draw.CircleFilled(x, y, radius, color, segments?: integer)
```

### Example

```lua
draw.Circle(300, 180, 32, teal, 32, 2)
draw.CircleFilled(420, 180, 18, red, 24)
```

`draw.Ring` is an alias for `draw.Circle`. `draw.FOVCircle(radius, color, segments?, thickness?)` places an outlined circle at the current screen center.

## `draw.DashedLine`, `draw.Arrow`, and `draw.Crosshair` → void

These are composed primitives for HUDs, markers, and aim indicators. They use the same screen coordinates and color format as `draw.Line`.

```lua
draw.DashedLine(40, 340, 300, 340, teal, 10, 6, 2)
draw.Arrow(320, 340, 420, 290, teal, 10, 2)
draw.Crosshair(500, 300, 18, { R = 255, G = 255, B = 255, A = 230 }, 2, 4, 12)
```

```lua
function draw.DashedLine(x1, y1, x2, y2, color, dash?, gap?, thickness?)
function draw.Arrow(x1, y1, x2, y2, color, size?, thickness?)
function draw.Crosshair(x, y, size, color, thickness?, gap?, radius?)
```

`LineDashed` is an alias for `DashedLine`.

## `draw.CornerBox`, `draw.Grid`, and `draw.Separator` → void

Useful layout primitives for panels and markers without manually queuing every segment.

```lua
draw.CornerBox(40, 380, 160, 90, teal, 22, 2)
draw.Grid(230, 380, 180, 90, 18, { R = 255, G = 255, B = 255, A = 30 })
draw.Separator(430, 425, 120, { R = 80, G = 210, B = 191, A = 180 }, 1)
```

```lua
function draw.CornerBox(x, y, width, height, color, corner?, thickness?)
function draw.Grid(x, y, width, height, cell, color, thickness?)
function draw.Separator(x, y, width, color, thickness?)
```

## `draw.Triangle` / `draw.TriangleFilled` → void

Draws an outline or filled triangle from three screen points.

### Signatures

```lua
function draw.Triangle(x1, y1, x2, y2, x3, y3, color, thickness?: number)
function draw.TriangleFilled(x1, y1, x2, y2, x3, y3, color)
```

### Example

```lua
draw.Triangle(100, 100, 140, 160, 60, 160, teal, 2)
draw.TriangleFilled(220, 100, 260, 160, 180, 160, red)
```

## `draw.Text` → void

Draws plain text.

### Signature

```lua
function draw.Text(x, y, text, color, size?: number)
```

### Example

```lua
draw.Text(30, 30, "Lua is running", teal, 14)
```

## `draw.OutlinedText` → void

Draws text with an outline color.

### Signature

```lua
function draw.OutlinedText(x, y, text, color, size?: number, outlineColor?: color)
```

### Example

```lua
draw.OutlinedText(30, 55, "Target", { R = 255, G = 255, B = 255, A = 255 }, 14,
    { R = 0, G = 0, B = 0, A = 220 })
```

## `draw.ProgressBar` → void

Draws a progress bar. `value` is normalized to `0..1`.

### Signature

```lua
function draw.ProgressBar(x, y, width, height, value, color, background?: color, radius?: number)
```

### Example

```lua
draw.ProgressBar(30, 90, 220, 8, 0.75, teal, { R = 28, G = 33, B = 39, A = 230 }, 4)
```

## `draw.Poly` → void

Draws a polyline or closed polygon.

### Signature

```lua
function draw.Poly(points: table, color, thickness?: number, closed?: boolean)
```

`points` contains `{ X = ..., Y = ... }` or `{ x, y }` entries. Between `2` and `512` points are accepted.

### Example

```lua
local points = {
    { X = 100, Y = 100 },
    { X = 160, Y = 120 },
    { X = 130, Y = 180 }
}
draw.Poly(points, teal, 2, true)
```

`draw.Label` is an alias for `draw.Text`.

## `draw.TrackPlayer` → void

Queues a live marker for a Player Instance.

### Signature

```lua
function draw.TrackPlayer(player: Instance, color?: color, scale?: number)
```

### Example

```lua
local player = Players:GetLocalPlayer()
if player then
    draw.TrackPlayer(player, teal, 1.0)
end
```

## `draw.TrackLocalPlayer` → void

Queues a live marker for the local player.

### Signature

```lua
function draw.TrackLocalPlayer(color?: color, scale?: number)
```

### Example

```lua
draw.TrackLocalPlayer(teal, 1.0)
```

The scale is clamped to `0.25..4.0`.

## `draw.Clear` → void

Removes the current script's queued draw and control commands.

### Example

```lua
function on_frame()
    draw.Clear()
    draw.Text(20, 20, "fresh frame", teal, 14)
end
```

## `draw.Count` → integer

Returns the number of queued draw commands.

```lua
print("queued:", draw.Count())
```

## `draw.GetTextSize` → number, number

Measures text using the current editor font. The optional size scales the measured result.

### Signature

```lua
function draw.GetTextSize(text: string, size?: number) -> width, height
```

### Example

```lua
local width, height = draw.GetTextSize("Target", 14)
draw.Rect(100, 100, width + 12, height + 8, teal, 4, 1)
```

## `draw.GetScreenCenter` → number, number

Returns the center of the screen.

```lua
local centerX, centerY = draw.GetScreenCenter()
draw.Circle(centerX, centerY, 20, teal, 24, 2)
```

The same helpers are available through the global `input` library.

## World-space drawing

World helpers read the current VisualEngine dimensions and view matrix, then queue a screen-space primitive only when the projected point is on screen. Positions may be a `Vector3`, a `{ X, Y, Z }` table, or numeric coordinates.

### `draw.WorldLine` → void

```lua
draw.WorldLine(a, b, teal, 2)
draw.WorldLine(0, 5, 0, 20, 5, 0, red, 1)
```

```lua
function draw.WorldLine(first: Vector3, second: Vector3, color, thickness?)
function draw.WorldLine(x1, y1, z1, x2, y2, z2, color, thickness?)
```

### `draw.WorldText` → void

```lua
draw.WorldText(position, "Target", teal, 14, true)
draw.WorldText(0, 5, 0, "Origin", teal, 13, true, { R = 0, G = 0, B = 0, A = 220 })
```

The optional boolean enables an outline; the next color overrides the default dark outline.

### `draw.WorldCircle` → void

```lua
draw.WorldCircle(position, 18, teal, 32, 2)
draw.WorldCircle(0, 5, 0, 12, red, 24, 1)
```

### `draw.WorldMarker` → void

Draws a cross marker, a small ring, and an optional label at a projected point.

```lua
draw.WorldMarker(position, teal, "Supply crate", 10)
```

```lua
function draw.WorldMarker(position: Vector3, color, label?: string, size?: number)
```

## Complete overlay

```lua
local white = { R = 235, G = 240, B = 245, A = 255 }
local teal = { R = 80, G = 210, B = 191, A = 255 }

function on_frame(dt)
    draw.Clear()
    draw.Text(24, 24, string.format("dt %.3f", dt), teal, 14)
    draw.TrackLocalPlayer(teal, 1.0)

    local x, y, visible = draw.WorldToScreen(Vector3.new(0, 5, 0))
    if visible then
        draw.Circle(x, y, 24, white, 32, 2)
        draw.OutlinedText(x + 30, y - 8, "world point", white, 13)
    end
end
```
