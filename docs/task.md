---
description: Frame-safe deferred and delayed callbacks built on the cooperative scheduler.
---

# Task (task.\*)

`task` is a small frame-safe convenience layer. It uses the same cooperative render-thread scheduler as `thread`, so callbacks may safely use Explorer objects and `draw`. It does not create native worker threads.

## `task.spawn` / `task.defer` → integer

Schedules a callback for the next available frame and returns its task ID. `defer` is an alias.

```lua
local id = task.spawn(function()
    print("ran on the scheduler")
end)
```

## `task.delay` → integer

Schedules a one-shot callback after a delay in milliseconds.

```lua
local id = task.delay(500, function()
    melatonin.log("half a second elapsed")
end)
```

The callback is automatically removed after it runs once.

## `task.cancel` → void

Cancels a scheduled callback. Unknown IDs are ignored.

```lua
task.cancel(id)
```

## `task.is_running` → boolean

Checks whether an ID is still active.

```lua
if task.is_running(id) then
    task.cancel(id)
end
```

For recurring work, use `thread.Create(callback, interval_ms)`. Do not call blocking sleeps from a callback; the host must keep the render thread responsive.
