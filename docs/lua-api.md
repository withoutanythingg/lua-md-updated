---
description: Full method index for every library exposed by the Lua bridge.
---

# Complete API reference

This is the final index of the bridge. Detailed explanations and examples are split into the library tabs in the sidebar.

## Runtime and globals

| API                       | Return | Notes                                      |
| ------------------------- | ------ | ------------------------------------------ |
| `on_frame(dt)`            | —      | Optional callback once per rendered frame. |
| `print(...)`              | —      | Informational Console entry.               |
| `melatonin.version`       | string | Bridge version.                            |
| `melatonin.script_name()` | string | Current script name.                       |
| `melatonin.log(...)`      | —      | Informational Console entry.               |
| `melatonin.warn(...)`     | —      | Warning Console entry.                     |
| `melatonin.error(...)`    | —      | Error Console entry.                       |

## Thread (`thread.*`)

| Method               | Return  | Signature                        |
| -------------------- | ------- | -------------------------------- |
| `thread.Create`      | integer | `Create(callback, interval_ms?)` |
| `thread.Stop`        | —       | `Stop(id)`                       |
| `thread.StopAll`     | —       | `StopAll()`                      |
| `thread.IsRunning`   | boolean | `IsRunning(id)`                  |
| `thread.SetInterval` | —       | `SetInterval(id, interval_ms)`   |

Aliases: `create`, `stop`, `stop_all`, `is_running`, `set_interval`.

## Task (`task.*`)

| Method            | Return  | Signature                       |
| ----------------- | ------- | ------------------------------- |
| `task.spawn`      | integer | `spawn(callback)`               |
| `task.defer`      | integer | Alias for `spawn(callback)`     |
| `task.delay`      | integer | `delay(milliseconds, callback)` |
| `task.cancel`     | —       | `cancel(id)`                    |
| `task.is_running` | boolean | `is_running(id)`                |

## Game (`game`, `Workspace`, `Players`)

| Method/property                   | Return    | Description                   |
| --------------------------------- | --------- | ----------------------------- |
| `game:GameID()` / `game.GameId`   | integer   | Universe/game ID.             |
| `game:PlaceID()` / `game.PlaceId` | integer   | Current place ID.             |
| `game:GetGameId()`                | integer   | Alias for `GameID()`.         |
| `game:GetPlaceId()`               | integer   | Alias for `PlaceID()`.        |
| `game:GetService(name)`           | Instance? | Supported service lookup.     |
| `game:GetWorkspace()`             | Instance  | Cached Workspace.             |
| `game:GetPlayers()`               | Instance  | Players service.              |
| `game:GetTerrain()`               | Instance? | Workspace Terrain.            |
| `game:GetTeams()`                 | Instance? | Teams service.                |
| `Players:GetLocalPlayer()`        | Instance? | Local player.                 |
| `Players:GetPlayerList()`         | table     | Current Player instances.     |
| `Players:GetPlayersTable()`       | table     | Alias for `GetPlayerList()`.  |
| `Players:GetPlayerCount()`        | integer   | Number of players.            |
| `Players:GetPlayerByName(name)`   | Instance? | Username/display-name search. |
| `Players:GetPlayerByUserId(id)`   | Instance? | User ID search.               |
| `player:GetCharacter()`           | Instance? | Character model.              |
| `player:GetHumanoid()`            | Instance? | Humanoid object.              |
| `player:GetUserId()`              | integer   | User ID.                      |
| `player:GetDisplayName()`         | string    | Player display name.          |
| `player:GetHumanoidDisplayName()` | string    | Humanoid display name.        |
| `player:GetModelInstance()`       | Instance? | Model instance.               |
| `player:GetRootPart()`            | Instance? | Root body part.               |
| `player:GetBodyPart(name)`        | Instance? | Named body part.              |
| `player:IsLocalPlayer()`          | boolean   | Local-player check.           |
| `player:IsAlive()`                | boolean   | Humanoid health check.        |
| `player:GetHealthPercent()`       | number?   | Normalized health.            |
| `player:GetDistanceTo(target)`    | number?   | Distance to Instance/Vector3. |

Globals: `game`, `workspace`, `Workspace`, `Players`, and `players`.

## World (`explorer.*`)

| Method                 | Return    | Aliases                      |
| ---------------------- | --------- | ---------------------------- |
| `explorer.root()`      | Instance  | `get_root`, `Root`           |
| `explorer.workspace()` | Instance  | `get_workspace`, `Workspace` |
| `explorer.players()`   | Instance  | `get_players`, `Players`     |
| `explorer.find(path)`  | Instance? | `Find`                       |

Paths accept `.` or `/` separators.

## Instance identity and hierarchy

| Method                                      | Return                  |
| ------------------------------------------- | ----------------------- |
| `GetName()`                                 | string                  |
| `GetClassName()` / `GetClass()`             | string                  |
| `GetFullName()`                             | string                  |
| `GetParent()`                               | Instance?               |
| `GetAddress()`                              | integer                 |
| `GetChildren()`                             | table                   |
| `GetChildCount()`                           | integer                 |
| `GetChildrenOfClass(className, inherited?)` | table                   |
| `WaitForChild(name)`                        | Instance?; non-blocking |
| `GetDescendants()`                          | table                   |
| `FindFirstChild(name, recursive?)`          | Instance?               |
| `FindFirstChildOfClass(className)`          | Instance?               |
| `FindFirstChildWhichIsA(className)`         | Instance?               |
| `FindFirstDescendant(name)`                 | Instance?               |
| `FindFirstDescendantOfClass(className)`     | Instance?               |
| `FindFirstDescendantWhichIsA(className)`    | Instance?               |
| `FindFirstAncestor(name)`                   | Instance?               |
| `FindFirstAncestorOfClass(className)`       | Instance?               |
| `FindFirstAncestorWhichIsA(className)`      | Instance?               |
| `IsA(className)`                            | boolean                 |
| `IsDescendantOf(ancestor)`                  | boolean                 |
| `IsAncestorOf(descendant)`                  | boolean                 |
| `HasChildren()`                             | boolean                 |
| `IsValid()`                                 | boolean                 |
| `GetService(name)`                          | Instance?               |

Common aliases: `Name`, `name`, `ClassName`, `class_name`, `FullName`, `path`, `parent`, `address`, `children`, `get_descendants`, `find_child`, `find_class`, `find_descendant`, `valid`, and `get_service`.

## Instance readers

| Method                      | Property        | Result       |
| --------------------------- | --------------- | ------------ |
| `GetPosition()`             | `Position`      | Vector3      |
| `GetSize()`                 | `Size`          | Vector3      |
| `GetVelocity()`             | `Velocity`      | Vector3      |
| `GetRotation()`             | `Rotation`      | 3x3 table    |
| `GetPartRotation()`         | —               | 3x3 table    |
| `GetMoveDirection()`        | `MoveDirection` | Vector3      |
| `GetColor3()`               | `Color3`        | packed color |
| `GetCanCollide()`           | `CanCollide`    | boolean      |
| `GetAnchored()`             | `Anchored`      | boolean      |
| `GetHealth()`               | `Health`        | number       |
| `GetMaxHealth()`            | `MaxHealth`     | number       |
| `GetRigType()`              | `RigType`       | number       |
| `GetText()`                 | `Text`          | string       |
| `GetDimensions()`           | `Dimensions`    | Vector3      |
| `GetViewMatrix()`           | `ViewMatrix`    | matrix table |
| `GetTickRate()`             | `TickRate`      | number       |
| `GetAttribute(name)`        | —               | number/value |
| `GetAttributeFloat(name)`   | —               | number       |
| `GetMeshId()`               | `MeshId`        | string/value |
| `GetSpecialMeshId()`        | `SpecialMeshId` | string/value |
| `GetPrimaryPart()`          | —               | Instance?    |
| `FindEquippedWeaponModel()` | —               | Instance?    |
| `GetModelInstance()`        | —               | Instance?    |
| `GetAdornee()`              | —               | Instance?    |
| `GetCamera()`               | —               | Instance?    |
| `Get(property)`             | —               | any          |
| `Read(property)`            | —               | any          |

## Camera methods

| Method                         | Return       |
| ------------------------------ | ------------ |
| `GetCameraPosition()`          | Vector3      |
| `GetCameraRotation()`          | matrix table |
| `GetDimensions()`              | Vector3      |
| `GetViewMatrix()`              | matrix table |
| `SetCameraPosition(vector)`    | boolean      |
| `SetCameraType(type)`          | boolean      |
| `SetCameraSubject(instance)`   | boolean      |
| `WriteCameraRotations(matrix)` | boolean      |
| `SetFOV(value)`                | boolean      |
| `SetFieldOfView(value)`        | boolean      |

## Vector3 (`Vector3.*`)

| API                                | Return  |
| ---------------------------------- | ------- |
| `Vector3.New(x?, y?, z?)`          | Vector3 |
| `Vector3.new(x?, y?, z?)`          | Vector3 |
| `vector.X`, `vector.Y`, `vector.Z` | number  |
| `vector.x`, `vector.y`, `vector.z` | number  |
| `vector.Magnitude`                 | number  |
| `vector.Unit`                      | Vector3 |
| `vector:Dot(other)`                | number  |
| `vector:Cross(other)`              | Vector3 |
| `vector:Lerp(goal, alpha)`         | Vector3 |

Operators: `+`, `-`, scalar `*`, scalar `/`, unary `-`, and `==`.

## Vector2 (`Vector2.*`)

| API                                   | Return  |
| ------------------------------------- | ------- |
| `Vector2.New(x?, y?)` / `Vector2.new` | Vector2 |
| `vector.X`, `vector.Y`                | number  |
| `vector.Magnitude`                    | number  |
| `vector.Unit`                         | Vector2 |
| `vector:Dot(other)`                   | number  |
| `vector:Lerp(goal, alpha)`            | Vector2 |

Operators: `+`, `-`, scalar/component `*`, scalar/component `/`, unary `-`, and `==`.

## Color3 (`Color3.*`)

| API                                        | Return                             |
| ------------------------------------------ | ---------------------------------- |
| `Color3.New(r?, g?, b?, a?)`               | Color3, normalized components      |
| `Color3.FromRGB(r, g, b, a?)`              | Color3, `0..255` components        |
| `Color3.FromHex(value)`                    | Color3 from `RRGGBB` or `RRGGBBAA` |
| `color.R`, `color.G`, `color.B`, `color.A` | number                             |
| `color:Lerp(other, alpha)`                 | Color3                             |
| `color:ToTable()`                          | RGBA table                         |

Color3 userdata can be passed directly to Drawing methods.

## CFrame (`CFrame.*`)

| API                                           | Return          |
| --------------------------------------------- | --------------- |
| `CFrame.New(x?, y?, z?)` / `CFrame.new`       | CFrame          |
| `CFrame.New(Vector3)`                         | CFrame          |
| `CFrame.LookAt(position, target)`             | CFrame          |
| `frame.Position`                              | Vector3         |
| `frame.RightVector`, `UpVector`, `LookVector` | Vector3         |
| `frame:Lerp(goal, alpha)`                     | CFrame          |
| `frame:ToMatrix()`                            | 12-number table |

`Instance.CFrame`, `Instance:GetCFrame()`, and `Instance:SetCFrame` are available for supported geometry and camera objects.

## Draw primitives (`draw.*`)

| Method                                | Signature                                                            |
| ------------------------------------- | -------------------------------------------------------------------- |
| `draw.Line`                           | `Line(x1, y1, x2, y2, color, thickness?)`                            |
| `draw.DashedLine` / `draw.LineDashed` | `DashedLine(x1, y1, x2, y2, color, dash?, gap?, thickness?)`         |
| `draw.Arrow`                          | `Arrow(x1, y1, x2, y2, color, size?, thickness?)`                    |
| `draw.Crosshair`                      | `Crosshair(x, y, size, color, thickness?, gap?, radius?)`            |
| `draw.Rect`                           | `Rect(x, y, w, h, color, radius?, thickness?)`                       |
| `draw.RoundRect`                      | Alias for `Rect`                                                     |
| `draw.RectFilled`                     | `RectFilled(x, y, w, h, color, radius?)`                             |
| `draw.RoundRectFilled`                | Alias for `RectFilled`                                               |
| `draw.GradientRect`                   | `GradientRect(x, y, w, h, color1, color2, radius?)`                  |
| `draw.ShadowRect`                     | `ShadowRect(x, y, w, h, shadow, blur?, radius?, fill?)`              |
| `draw.CornerBox`                      | `CornerBox(x, y, w, h, color, corner?, thickness?)`                  |
| `draw.Grid`                           | `Grid(x, y, w, h, cell, color, thickness?)`                          |
| `draw.Separator`                      | `Separator(x, y, width, color, thickness?)`                          |
| `draw.Circle`                         | `Circle(x, y, r, color, segments?, thickness?)`                      |
| `draw.Ring`                           | Alias for `Circle`                                                   |
| `draw.CircleFilled`                   | `CircleFilled(x, y, r, color, segments?)`                            |
| `draw.FOVCircle`                      | `FOVCircle(radius, color, segments?, thickness?)`                    |
| `draw.Triangle`                       | `Triangle(x1, y1, x2, y2, x3, y3, color, thickness?)`                |
| `draw.TriangleFilled`                 | `TriangleFilled(x1, y1, x2, y2, x3, y3, color)`                      |
| `draw.Text`                           | `Text(x, y, text, color, size?)`                                     |
| `draw.Label`                          | Alias for `Text`                                                     |
| `draw.OutlinedText`                   | `OutlinedText(x, y, text, color, size?, outline?)`                   |
| `draw.ProgressBar`                    | `ProgressBar(x, y, w, h, value, color, background?, radius?)`        |
| `draw.Poly`                           | `Poly(points, color, thickness?, closed?)`                           |
| `draw.TrackPlayer`                    | `TrackPlayer(player, color?, scale?)`                                |
| `draw.TrackLocalPlayer`               | `TrackLocalPlayer(color?, scale?)`                                   |
| `draw.WorldLine`                      | `WorldLine(first, second, color, thickness?)` or numeric coordinates |
| `draw.WorldText`                      | `WorldText(position, text, color, size?, outlined?, outline?)`       |
| `draw.WorldCircle`                    | `WorldCircle(position, radius, color, segments?, thickness?)`        |
| `draw.WorldMarker`                    | `WorldMarker(position, color, label?, size?)`                        |
| `draw.Clear`                          | `Clear()`                                                            |
| `draw.Count`                          | `Count() -> integer`                                                 |
| `draw.GetTextSize`                    | `GetTextSize(text, size?) -> width, height`                          |
| `draw.GetScreenCenter`                | `GetScreenCenter() -> x, y`                                          |

## Draw windows and controls

| Method                                               | Return             |
| ---------------------------------------------------- | ------------------ |
| `draw.BeginWindow(id, x?, y?, w?, h?, title?)`       | `open, x, y, w, h` |
| `draw.EndWindow()`                                   | —                  |
| `draw.Button(id, label, x, y, w, h)`                 | boolean            |
| `draw.HitBox(id, x, y, w, h)`                        | `pressed, hovered` |
| `draw.Toggle(id, label, x, y, w, h, default)`        | boolean            |
| `draw.Slider(id, label, x, y, w, min, max, initial)` | number             |
| `draw.SetWindowOpen(id, open)`                       | —                  |
| `draw.IsWindowOpen(id)`                              | boolean            |

IDs must remain stable between frames.

## Input and projection

| Method                         | Return        |
| ------------------------------ | ------------- |
| `draw.IsKeyPressed(key)`       | boolean       |
| `draw.IsKeyDown(key)`          | boolean       |
| `draw.GetScreenSize()`         | width, height |
| `input.GetScreenSize()`        | width, height |
| `input.GetScreenCenter()`      | x, y          |
| `draw.GetMousePosition()`      | x, y          |
| `input.GetMousePosition()`     | x, y          |
| `draw.WorldToScreen(Vector3)`  | x, y, visible |
| `draw.WorldToScreen(x, y, z)`  | x, y, visible |
| `input.WorldToScreen(Vector3)` | x, y, visible |
| `input.WorldToScreen(x, y, z)` | x, y, visible |

## Writable values

### Geometry and physics

`SetPosition`, `SetPartPosition`, `SetSize`, `SetPartSize`, `SetVelocity`, `SetPartVelocity`, `SetRotation`, `SetCFrame`, `SetCanCollide`, `SetPartCanCollide`, `SetAnchored`, `SetColor3`, `SetMaterial`, `SetTransparency`, and `SetReflectance`.

### Humanoid and player

`SetHealth`, `SetMaxHealth`, `SetWalkSpeed`, `SetJumpPower`, `SetJumpHeight`, `SetHipHeight`, `SetAutoRotate`, `SetPlatformStand`, `SetSit`, `SetUseJumpPower`, and `SetTeam`.

### Camera and engine

`SetCameraPosition`, `SetCameraType`, `SetCameraSubject`, `WriteCameraRotations`, `SetFOV`, `SetFieldOfView`, `SetTickRate`, and `SetGravity`.

### Identity, GUI, assets, audio, and interaction

`SetName`, `SetParent`, `SetDisplayName`, `SetText`, `SetImage`, `SetMeshId`, `SetTexture`, `SetToolTextureId`, `SetMouseIcon`, `SetTemplate`, `SetAnimationId`, `SetColorMap`, `SetNormalMap`, `SetRoughnessMap`, `SetMetalnessMap`, `SetEmissiveMaskContent`, `SetSkyboxBk`, `SetSkyboxDn`, `SetSkyboxFt`, `SetSkyboxLf`, `SetSkyboxRt`, `SetSkyboxUp`, `SetMoonTextureId`, `SetSunTextureId`, `SetSoundId`, `SetVolume`, `SetPlaybackSpeed`, `SetLooped`, `SetEnabled`, `SetPromptEnabled`, `SetActionText`, `SetObjectText`, `SetHoldDuration`, `SetMaxActivationDistance`, `SetRequiresLineOfSight`, `SetToolEnabled`, `SetCanBeDropped`, `SetManualActivationOnly`, `SetTooltip`, `SetCanQuery`, `SetCanTouch`, `SetCastShadow`, `SetLocked`, `SetMassless`, `SetRichText`, `SetScreenGuiEnabled`, `SetLayoutOrder`, `SetVisible`, `SetBackgroundTransparency`, `SetTextColor3`, `SetZIndex`, `SetGuiRotation`, `SetAttribute`, `SetAttributeFloat`, `SetMaxSpeed`, `SetSteerFloat`, `SetThrottleFloat`, `SetTorque`, and `SetTurnSpeed`.

### Compact write

```lua
object:Set(property, value)
object:Write(property, value)
```

`Write` is an alias for `Set`.

## Safety and errors

* Optional Explorer lookups return `nil`; check them before indexing.
* `draw.Clear()` should run once at the beginning of each frame.
* Keep `thread` callbacks short because they share the render thread.
* A Lua error is written to Console and stops the affected execution path.
* The runtime enforces an instruction budget for runaway scripts.
