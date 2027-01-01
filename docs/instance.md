---
description: Identity, hierarchy, search, player helpers, and read-only state.
---

# Instance (Instance userdata)

All objects returned by the bridge use the `Instance` userdata. Methods use Roblox-style colon syntax. Properties are read-only views; setters are listed in [Writing values](writes.md).

## Identity methods

```lua
print(object:GetName())
print(object:GetClassName())
print(object:GetFullName())
print(object:GetParent())
print(object:GetAddress())
```

| Method                          | Return                    |
| ------------------------------- | ------------------------- |
| `GetName()`                     | String.                   |
| `GetClassName()` / `GetClass()` | String.                   |
| `GetFullName()`                 | Full path string.         |
| `GetParent()`                   | Parent Instance or `nil`. |
| `GetAddress()`                  | Numeric memory address.   |

Aliases: `Name`, `name`, `ClassName`, `class_name`, `FullName`, `path`, `parent`, and `address`.

## `GetChildren` → table

Returns direct children as a one-indexed Lua array.

### Example

```lua
for _, child in ipairs(object:GetChildren()) do
    print(child:GetName())
end
```

Alias: `children()`.

## Child collection helpers

```lua
print(object:GetChildCount())
local parts = object:GetChildrenOfClass("Part")
local maybeHead = character:WaitForChild("Head")
```

| Method                                      | Return                             |
| ------------------------------------------- | ---------------------------------- |
| `GetChildCount()`                           | Number of direct children.         |
| `GetChildrenOfClass(className, inherited?)` | Array of matching direct children. |
| `WaitForChild(name)`                        | Matching child or `nil`.           |

`WaitForChild` is deliberately non-blocking in the external bridge. Poll it on the next frame when an object may not exist yet; it never freezes the host.

## `GetDescendants` → table

Returns all descendants recursively as a one-indexed Lua array.

### Example

```lua
for _, descendant in ipairs(workspace:GetDescendants()) do
    if descendant:IsA("BasePart") then
        print(descendant:GetFullName())
    end
end
```

Alias: `get_descendants()`.

## Child and descendant search

```lua
local child = object:FindFirstChild("Target", false)
local recursive = object:FindFirstChild("Target", true)
local part = object:FindFirstChildOfClass("Part")
local gui = object:FindFirstChildWhichIsA("GuiObject")
local deep = object:FindFirstDescendant("Target")
local deepPart = object:FindFirstDescendantOfClass("BasePart")
local deepGui = object:FindFirstDescendantWhichIsA("GuiObject")
```

Methods:

* `FindFirstChild(name, recursive?)`
* `FindFirstChildOfClass(className)`
* `FindFirstChildWhichIsA(className)`
* `FindFirstDescendant(name)`
* `FindFirstDescendantOfClass(className)`
* `FindFirstDescendantWhichIsA(className)`

The methods return `nil` if no object matches.

## Ancestor search

```lua
local model = part:FindFirstAncestor("Character")
local character = part:FindFirstAncestorOfClass("Model")
local container = part:FindFirstAncestorWhichIsA("Folder")
```

Methods: `FindFirstAncestor`, `FindFirstAncestorOfClass`, and `FindFirstAncestorWhichIsA`.

## Relationship methods

```lua
if part:IsA("BasePart") and part:IsValid() then
    print(part:HasChildren())
end

print(part:IsDescendantOf(workspace))
print(workspace:IsAncestorOf(part))
```

| Method                     | Return                     |
| -------------------------- | -------------------------- |
| `IsA(className)`           | Boolean.                   |
| `IsDescendantOf(ancestor)` | Boolean.                   |
| `IsAncestorOf(descendant)` | Boolean.                   |
| `HasChildren()`            | Boolean.                   |
| `IsValid()`                | Boolean.                   |
| `GetService(name)`         | Service Instance or `nil`. |

Aliases: `valid()` and `get_service(name)`.

## Read-only properties

```lua
local name = object.Name
local className = object.ClassName
local parent = object.Parent
local address = object.Address
local fullName = object.FullName
```

The bridge also exposes context properties when supported by the object: `Character`, `Humanoid`, `Team`, `DisplayName`, `UserId`, `Position`, `Size`, `CFrame`, `Velocity`, `Rotation`, `MoveDirection`, `CanCollide`, `Anchored`, `Color3`, `RigType`, `Text`, `MeshId`, `SpecialMeshId`, `Dimensions`, `ViewMatrix`, `TickRate`, `Health`, `MaxHealth`, `GameId`, and `PlaceId`.

## Geometry and state readers

```lua
part:GetPosition()
part:GetSize()
part:GetVelocity()
part:GetRotation()
part:GetPartRotation()
part:GetMoveDirection()
part:GetColor3()
part:GetCanCollide()
part:GetAnchored()
part:GetHealth()
part:GetMaxHealth()
part:GetRigType()
```

Other readers include `GetCFrame`, `GetText`, `GetDimensions`, `GetViewMatrix`, `GetTickRate`, `GetAttribute`, `GetAttributeFloat`, `GetMeshId`, `GetSpecialMeshId`, `GetPrimaryPart`, `FindEquippedWeaponModel`, `GetModelInstance`, `GetAdornee`, and `GetCamera`.

## Player helpers

```lua
local player = Players:GetLocalPlayer()
local character = player and player:GetCharacter()
local humanoid = player and player:GetHumanoid()

if player then
    print(player:GetUserId(), player:GetDisplayName())
end
```

The player-specific methods are `GetLocalPlayer`, `GetCharacter`, `GetHumanoid`, `GetUserId`, `GetDisplayName`, and `GetHumanoidDisplayName`.

## `GetRootPart` → Instance?

Returns the first available root part using this order: `HumanoidRootPart`, `UpperTorso`, `Torso`, `LowerTorso`.

```lua
local root = player:GetRootPart()
if root then
    print(root:GetPosition())
end
```

The method can be called on a Player or a character Model.

## `GetBodyPart` → Instance?

Finds a named part inside a Player character or Model.

```lua
local head = player:GetBodyPart("Head")
local torso = character:GetBodyPart("UpperTorso")
```

## `IsLocalPlayer` → boolean

Checks whether the object is the current local Player.

```lua
if player:IsLocalPlayer() then
    print("local player")
end
```

## `IsAlive` → boolean

Checks the Humanoid health of a Player, Model, or Humanoid object.

```lua
if player:IsAlive() then
    print("alive")
end
```

## `GetHealthPercent` → number?

Returns normalized health from `0..1`.

```lua
local ratio = player:GetHealthPercent()
if ratio then print(math.floor(ratio * 100) .. "%") end
```

## `GetDistanceTo` → number?

Returns Euclidean distance from a Player/Model/Part/Camera to another Instance or a Vector3.

```lua
local localRoot = Players:GetLocalPlayer():GetRootPart()
local targetRoot = player:GetRootPart()
if localRoot and targetRoot then
    print(localRoot:GetDistanceTo(targetRoot))
end

local distanceToPoint = targetRoot and targetRoot:GetDistanceTo(Vector3.new(0, 0, 0))
```

## `Get` / `Read` → any

Reads a property by name through the compact dispatcher.

### Signature

```lua
function object:Get(property: string) -> any
function object:Read(property: string) -> any
```

### Example

```lua
local anchored = part:Read("Anchored")
local position = part:Get("Position")
```

Unsupported properties return `nil`.
