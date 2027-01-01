---
description: Two-dimensional vectors for screen coordinates and UI math.
---

# Vector2 (Vector2.\*)

## Construction

```lua
local point = Vector2.new(120, 80)
local origin = Vector2.New()
print(point.X, point.y)
```

```lua
function Vector2.New(x?: number, y?: number) -> Vector2
```

`Vector2.new` is an alias. Missing components default to `0`.

## Properties and operators

Available properties are `X`/`x`, `Y`/`y`, `Magnitude`, and `Unit`.

```lua
local a = Vector2.new(10, 20)
local b = Vector2.new(4, 5)
local sum = a + b
local delta = a - b
local scaled = a * 2
local normalized = a.Unit
```

Supported operators are `+`, `-`, scalar or component-wise `*`, scalar or component-wise `/`, unary `-`, and `==`.

## Methods

```lua
local dot = a:Dot(b)
local middle = a:Lerp(b, 0.5)
```

| Method                     | Return  |
| -------------------------- | ------- |
| `vector:Dot(other)`        | number  |
| `vector:Lerp(goal, alpha)` | Vector2 |

Vector2 values can be passed to custom UI code; world projection expects `Vector3` because it needs a depth coordinate.
