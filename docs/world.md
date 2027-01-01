---
description: Root access, path lookup, Workspace traversal, and world objects.
---

# World (explorer.\*)

`explorer` provides stable entry points into the live DataModel. It returns the same `Instance` userdata used by `game`, `workspace`, and `Players`.

## `explorer.root` → Instance

Returns the DataModel root.

### Signature

```lua
function explorer.root() -> Instance
```

### Aliases

```lua
explorer.get_root()
explorer.Root()
```

### Example

```lua
local root = explorer.root()
print(root:GetName(), root:PlaceID())
```

## `explorer.workspace` → Instance

Returns the Workspace root.

### Signature

```lua
function explorer.workspace() -> Instance
```

### Aliases

```lua
explorer.get_workspace()
explorer.Workspace()
```

### Example

```lua
local ws = explorer.workspace()
for _, child in ipairs(ws:GetChildren()) do
    print(child:GetName(), child:GetClassName())
end
```

## `explorer.players` → Instance

Returns the Players service root.

### Signature

```lua
function explorer.players() -> Instance
```

### Aliases

```lua
explorer.get_players()
explorer.Players()
```

## `explorer.find` → Instance?

Resolves a path from the DataModel. Both `.` and `/` separators are accepted.

### Signature

```lua
function explorer.find(path: string) -> Instance?
```

### Parameters

* `path` — path such as `Workspace.Map.Spawn` or `Workspace/Map/Spawn`

The first segment may be `game`, `DataModel`, `Workspace`, or `Players`.

### Aliases

```lua
explorer.Find(path)
```

### Example

```lua
local spawn = explorer.find("Workspace.Map.Spawn")
if spawn and spawn:IsValid() then
    print(spawn:GetFullName(), spawn:GetPosition())
end
```

## Traversing Workspace

```lua
local ws = explorer.workspace()
local map = ws:FindFirstChild("Map")

if map then
    for _, child in ipairs(map:GetChildren()) do
        print(child:GetName(), child:GetClassName())
    end

    for _, object in ipairs(map:GetDescendants()) do
        if object:IsA("BasePart") then
            print(object:GetFullName(), object:GetPosition())
        end
    end
end
```

`GetChildren()` and `GetDescendants()` return one-indexed Lua arrays.

## World object readers

```lua
local part = explorer.find("Workspace.Map.Spawn")
if part then
    print(part:GetPosition())
    print(part:GetSize())
    print(part:GetVelocity())
    print(part:GetRotation())
    print(part:GetCanCollide())
    print(part:GetAnchored())
end
```

For hierarchy searches see [Instance](instance.md). For writes see [Writing values](writes.md).
