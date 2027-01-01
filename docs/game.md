---
description: DataModel, services, Players, Workspace, and game identifiers.
---

# Game (game.\*)

The bridge exposes the DataModel as `game` and the two commonly used services as global values: `workspace`/`Workspace` and `Players`/`players`.

## Global objects

```lua
local root = game
local ws = workspace
local players = Players
```

| Global                   | Type     | Meaning                    |
| ------------------------ | -------- | -------------------------- |
| `game`                   | Instance | DataModel root.            |
| `workspace`, `Workspace` | Instance | Workspace service.         |
| `Players`, `players`     | Instance | Players service.           |
| `Vector3`                | Library  | Vector constructor.        |
| `draw`                   | Library  | Drawing and UI primitives. |
| `thread`                 | Library  | Scheduled callbacks.       |
| `explorer`               | Library  | Root and path lookups.     |

## `game:GameID` → integer

Returns the universe/game ID stored on the current DataModel.

### Signature

```lua
function game:GameID() -> integer
```

### Example

```lua
print("GameId:", game:GameID())
```

`GameID` is also available as the read-only `game.GameId` property.

## `game:PlaceID` → integer

Returns the place ID stored on the current DataModel.

### Signature

```lua
function game:PlaceID() -> integer
```

### Example

```lua
print("PlaceId:", game:PlaceID())
```

`PlaceID` is also available as the read-only `game.PlaceId` property.

## `game:GetService` → Instance?

Returns a supported service by name. `Workspace` and `Players` are the core services exposed by the current external bridge.

### Signature

```lua
function game:GetService(name: string) -> Instance?
```

### Example

```lua
local ws = game:GetService("Workspace")
local players = game:GetService("Players")

if ws then
    print(ws:GetName())
end
```

Unknown services return `nil`; check the result before using it.

## `game:GetGameId` / `game:GetPlaceId` → integer

Readable aliases for `GameID()` and `PlaceID()`.

```lua
print(game:GetGameId())
print(game:GetPlaceId())
```

## `game:GetWorkspace` → Instance

Returns the cached Workspace root.

```lua
local ws = game:GetWorkspace()
```

## `game:GetPlayers` → Instance

Returns the Players service. Use `Players:GetPlayerList()` when an array of current Player instances is needed.

```lua
local playersService = game:GetPlayers()
```

## `game:GetTerrain` → Instance?

Returns the cached Workspace Terrain object when it is available.

```lua
local terrain = game:GetTerrain()
if terrain then print(terrain:GetFullName()) end
```

## `game:GetTeams` → Instance?

Finds the Teams service through the DataModel.

```lua
local teams = game:GetTeams()
```

## `Players:GetPlayerList` → table

Returns current Player instances as a one-indexed Lua array.

```lua
for _, player in ipairs(Players:GetPlayerList()) do
    print(player:GetName(), player:GetUserId())
end
```

`GetPlayersTable()` is an alias.

## `Players:GetPlayerCount` → integer

Returns the number of current Player children.

```lua
print("players:", Players:GetPlayerCount())
```

## `Players:GetPlayerByName` → Instance?

Finds a player by username or display name.

```lua
local player = Players:GetPlayerByName("PlayerName")
```

## `Players:GetPlayerByUserId` → Instance?

Finds a player by numeric user ID.

```lua
local player = Players:GetPlayerByUserId(123456)
```

## `Players:GetLocalPlayer` → Instance?

Returns the local Player instance when the player cache is ready.

### Signature

```lua
function Players:GetLocalPlayer() -> Instance?
```

### Example

```lua
local localPlayer = Players:GetLocalPlayer()
if localPlayer then
    print(localPlayer:GetName(), localPlayer:GetUserId())
end
```

## Player helpers

These methods are available on a Player instance:

```lua
local player = Players:GetLocalPlayer()
local character = player and player:GetCharacter()
local humanoid = player and player:GetHumanoid()

if player then
    print(player:GetDisplayName())
    print(player:GetHumanoidDisplayName())
    print(player:GetUserId())
    print(player:GetModelInstance())
end
```

| Method                     | Return                       |
| -------------------------- | ---------------------------- |
| `GetCharacter()`           | Character Instance or `nil`. |
| `GetHumanoid()`            | Humanoid Instance or `nil`.  |
| `GetUserId()`              | Integer.                     |
| `GetDisplayName()`         | String.                      |
| `GetHumanoidDisplayName()` | String.                      |
| `GetModelInstance()`       | Model Instance or `nil`.     |
| `GetRootPart()`            | Root body part or `nil`.     |
| `GetBodyPart(name)`        | Named body part or `nil`.    |
| `IsLocalPlayer()`          | Boolean.                     |
| `IsAlive()`                | Boolean.                     |
| `GetHealthPercent()`       | Number from `0..1` or `nil`. |

## Game status example

```lua
local color = { R = 80, G = 210, B = 191, A = 255 }

function on_frame()
    draw.Clear()
    draw.Text(24, 24, "GameId: " .. tostring(game:GameID()), color, 14)
    draw.Text(24, 48, "PlaceId: " .. tostring(game:PlaceID()), color, 14)
end
```
