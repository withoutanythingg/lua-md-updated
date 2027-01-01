---
description: Typed colors accepted directly by the Drawing API.
---

# Color3 (Color3.\*)

`Color3` is a userdata color value. It can be passed directly to every `draw` method that accepts a color; RGBA tables remain supported for compatibility.

## Construction

```lua
local teal = Color3.new(0.31, 0.82, 0.75)
local red = Color3.FromRGB(235, 80, 80)
local dark = Color3.FromHex("#101820")
local translucent = Color3.FromHex("101820cc")
```

```lua
function Color3.New(r?: number, g?: number, b?: number, a?: number) -> Color3
function Color3.FromRGB(r, g, b, a?: number) -> Color3
function Color3.FromHex(value: string) -> Color3
```

`Color3.New` uses normalized `0..1` components. `FromRGB` uses `0..255` and `FromHex` accepts `RRGGBB` or `RRGGBBAA`, with an optional leading `#`.

## Properties and methods

```lua
print(teal.R, teal.G, teal.B, teal.A)
local faded = teal:Lerp(Color3.new(0, 0, 0), 0.25)
local rgba = faded:ToTable()
```

Properties have uppercase and lowercase aliases: `R`/`r`, `G`/`g`, `B`/`b`, and `A`/`a`.

| Method                     | Return     |
| -------------------------- | ---------- |
| `color:Lerp(other, alpha)` | Color3     |
| `color:ToTable()`          | RGBA table |

```lua
draw.ShadowRect(40, 40, 260, 100, Color3.new(0, 0, 0, 0.7), 16, 10, teal)
draw.Text(50, 55, "typed color", teal, 14)
```
