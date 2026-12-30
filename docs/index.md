---
title: Lua scripting
description: How to write and run Lua scripts in Melatonin.
---

# Melatonin Lua scripting

Scripts run in the built-in Lua 5.4 editor. A script is loaded once when you
press **Execute**. If it defines `on_frame(dt)`, that function is called every
render frame until the script is stopped or replaced.

The full API is documented in [API reference](/lua-api).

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

## Script lifecycle

- **Execute** creates a fresh Lua state and runs the current file.
- The previous script state is stopped before the new one starts.
- `on_frame(dt)` is optional; without it the script can still inspect the game
  once during startup and draw persistent tracked commands.
- `print`, `melatonin.log`, `warn`, and `error` write to the Console panel.
- A runaway script is stopped after the instruction budget is exceeded.

Scripts are UTF-8 `.lua` files in the `scripts` directory next to `main.exe`.

## Recommended frame pattern

```lua
function on_frame(dt)
    draw.Clear()

    -- Read state, update local variables, then draw the current frame.
    -- Keep widget IDs stable between frames.
end
```
