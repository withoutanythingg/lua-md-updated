---
description: Scheduled callbacks, frame callbacks, logging, and script lifecycle.
---

# Thread (thread.\*)

`thread` is a cooperative callback scheduler. It does not create native worker threads: callbacks are pumped on the render thread, where it is safe to use the Lua state, Explorer objects, and `draw`.

## `thread.Create` → integer

Registers a recurring callback and returns an integer ID.

### Signature

```lua
function thread.Create(callback: function, interval_ms?: integer) -> integer
```

### Parameters

* `callback` — function with no required arguments
* `interval_ms` — optional interval in milliseconds; default `100`

The interval is clamped to `1..3_600_000` milliseconds. A script can have at most `64` active callbacks.

### Example

```lua
local id = thread.Create(function()
    print("tick")
end)

local slowId = thread.Create(function()
    print("slow tick")
end, 500)
```

## `thread.Stop` → void

Stops the callback with the given ID and releases its Lua function reference. An unknown ID is a silent no-op.

### Signature

```lua
function thread.Stop(id: integer)
```

### Example

```lua
local id = thread.Create(function()
    print("running")
end)

thread.Stop(id)
```

## `thread.StopAll` → void

Stops all callbacks owned by the current script. It is called automatically when a script is executed again, deleted, or stopped after an error.

### Signature

```lua
function thread.StopAll()
```

### Example

```lua
thread.StopAll()
```

## `thread.IsRunning` → boolean

Returns `true` when the ID belongs to an active callback.

### Signature

```lua
function thread.IsRunning(id: integer) -> boolean
```

### Example

```lua
local id = thread.Create(function() end, 1000)
print(thread.IsRunning(id)) -- true

thread.Stop(id)
print(thread.IsRunning(id)) -- false
```

## `thread.SetInterval` → void

Changes the interval of an existing callback and resets its next deadline. Unknown IDs are ignored.

### Signature

```lua
function thread.SetInterval(id: integer, interval_ms: integer)
```

### Example

```lua
local id = thread.Create(function()
    print("poll")
end, 100)

thread.SetInterval(id, 1000)
```

## Naming aliases

Lowercase aliases are registered for scripts that prefer snake-free names:

```lua
thread.create
thread.stop
thread.stop_all
thread.is_running
thread.set_interval
```

## `on_frame` → callback

Sets the per-frame callback by assigning a global function. `dt` is the current frame delta in seconds.

### Example

```lua
local elapsed = 0

function on_frame(dt)
    elapsed = elapsed + dt
    draw.Clear()
    draw.Text(24, 24, string.format("time: %.2f", elapsed),
        { R = 235, G = 240, B = 245, A = 255 }, 14)
end
```

Keep this function short. For slower work, use `thread.Create` with a sensible interval instead of scanning everything every frame.

## Standard `coroutine` library

The standard Lua 5.4 libraries are opened for every script. `coroutine` is a cooperative Lua feature, not a native thread and not a way to call the bridge concurrently.

```lua
local task = coroutine.create(function()
    print("started")
    coroutine.yield()
    print("resumed")
end)

function on_frame()
    if coroutine.status(task) ~= "dead" then
        local ok, err = coroutine.resume(task)
        if not ok then error(err) end
    end
end
```

## Logging globals

### `print` → void

Writes an informational entry to the Console.

```lua
print("loaded", 123)
```

### `melatonin.log` → void

Writes an informational Console entry.

```lua
melatonin.log("script started", melatonin.script_name())
```

### `melatonin.warn` → void

Writes a warning Console entry.

```lua
melatonin.warn("optional object was not found")
```

### `melatonin.error` → void

Writes an error Console entry.

```lua
melatonin.error("operation failed")
```

### Runtime values

| Value                     | Result                     |
| ------------------------- | -------------------------- |
| `melatonin.version`       | Lua bridge version string. |
| `melatonin.script_name()` | Current `.lua` file name.  |

## Runtime limits

* A Lua error is written to Console with its message and stops the current execution path.
* A runaway script is stopped after the instruction budget is exceeded.
* Thread callbacks are cleared when the Lua state is closed.
* Blocking the render thread with a long native sleep is not supported; use a larger `thread.SetInterval` value instead.
