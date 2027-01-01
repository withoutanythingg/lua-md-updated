---
description: Vector construction, components, operators, and geometry methods.
---

# Vector3 (Vector3.\*)

## `Vector3.New` → Vector3

Creates a Vector3 userdata. Missing components default to `0`.

### Signature

```lua
function Vector3.New(x?: number, y?: number, z?: number) -> Vector3
```

`Vector3.new` is an alias.

### Example

```lua
local origin = Vector3.New()
local point = Vector3.new(10, 5, -2)
print(point)
```

## Components

Each component has uppercase and lowercase aliases:

```lua
local point = Vector3.new(1, 2, 3)
print(point.X, point.Y, point.Z)
print(point.x, point.y, point.z)
```

## Arithmetic operators

```lua
local a = Vector3.new(1, 2, 3)
local b = Vector3.new(4, 5, 6)

local sum = a + b
local delta = b - a
local scaled = a * 2
local divided = b / 2
local negative = -a
local equal = (a == b)
```

Scalar multiplication and division are supported. Use `Dot` and `Cross` for vector products.

## `vector.Magnitude` → number

Returns the vector length.

```lua
local length = Vector3.new(3, 4, 0).Magnitude
print(length) -- 5
```

## `vector.Unit` → Vector3

Returns a normalized vector.

```lua
local direction = Vector3.new(0, 0, 10).Unit
print(direction.Z) -- 1
```

## `vector:Dot` → number

Returns the dot product of two vectors.

### Signature

```lua
function vector:Dot(other: Vector3) -> number
```

### Example

```lua
local forward = Vector3.new(0, 0, 1)
local right = Vector3.new(1, 0, 0)
print(forward:Dot(right)) -- 0
```

## `vector:Cross` → Vector3

Returns the cross product.

```lua
local up = Vector3.new(0, 1, 0)
local right = Vector3.new(1, 0, 0)
local normal = up:Cross(right)
print(normal)
```

## `vector:Lerp` → Vector3

Linearly interpolates toward another vector.

### Signature

```lua
function vector:Lerp(goal: Vector3, alpha: number) -> Vector3
```

### Example

```lua
local a = Vector3.new(0, 0, 0)
local b = Vector3.new(10, 0, 0)
local middle = a:Lerp(b, 0.5)
print(middle.X) -- 5
```
