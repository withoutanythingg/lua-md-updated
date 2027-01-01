---
expanded: true
---

# Melatonin Lua API

## Runtime model

1. The standard Lua libraries and Melatonin libraries are registered.
2. The current file is executed once.
3. `on_frame(dt)` runs once per rendered frame when it is defined.
4. Pressing Execute again stops the previous state and clears its callbacks.

Scripts are UTF-8 `.lua` files in the `scripts` directory next to `main.exe`.

## Libraries

### Core

* [Thread (`thread.*`)](runtime.md)
* [Game (`game`, `Players`, `Workspace`)](game.md)
* [World (`explorer.*`)](world.md)
* [Instance (`Instance` userdata)](instance.md)
* [Vector3 (`Vector3.*`)](vector3.md)
* [Camera (`camera` methods)](camera.md)

### Rendering and interaction

* [Draw (`draw.*`)](drawing.md)
* [Windows and controls](ui.md)
* [Input and projection](input.md)

### Data and reference

* [Writing values](writes.md)
* [Complete API reference](lua-api.md)

## Minimal script

## Minimal script

```lua
-- on_frame is called once per rendered frame.
function on_frame(dt)
    -- Clear commands from the previous frame before drawing new ones.
    draw.Clear()

    local white = { R = 235, G = 240, B = 245, A = 255 }
    draw.Text(30, 30, "Lua is running: " .. string.format("%.3f s", dt), white, 14)
end
```

## Recommended frame pattern

```lua
function on_frame(dt)
    draw.Clear()

    -- Read state, update local variables, then draw the current frame.
    -- Keep widget IDs stable between frames.
end
```
