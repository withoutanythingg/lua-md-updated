---
description: Typed setters, compact property writes, and read-back verification.
---

# Writing values (Set\*)

Writable methods are exposed on `Instance` userdata. A typed setter returns a boolean when it can verify the requested value. Invalid or unsupported writes raise a Lua error.

## Geometry setters

```lua
part:SetPosition(Vector3.new(0, 10, 0))
part:SetPartPosition(Vector3.new(0, 10, 0)) -- alias
part:SetSize(Vector3.new(4, 2, 4))
part:SetPartSize(Vector3.new(4, 2, 4)) -- alias
part:SetVelocity(Vector3.new(0, 0, 0))
part:SetPartVelocity(Vector3.new(0, 0, 0)) -- alias
part:SetRotation(rotationTable)
part:SetCFrame(Vector3.new(0, 10, 0))
part:SetCanCollide(false)
part:SetPartCanCollide(false) -- alias
part:SetAnchored(true)
part:SetColor3(0xff00ffff)
part:SetMaterial(0)
```

## Humanoid setters

```lua
humanoid:SetHealth(100)
humanoid:SetMaxHealth(100)
humanoid:SetWalkSpeed(16)
humanoid:SetJumpPower(50)
humanoid:SetJumpHeight(7.2)
humanoid:SetHipHeight(2)
humanoid:SetAutoRotate(true)
humanoid:SetPlatformStand(false)
humanoid:SetSit(false)
humanoid:SetUseJumpPower(true)
```

## Camera and engine setters

```lua
camera:SetCameraPosition(Vector3.new(0, 10, 0))
camera:SetCameraType(0)
camera:SetCameraSubject(character)
camera:WriteCameraRotations(rotationTable)
camera:SetFOV(70)
camera:SetFieldOfView(70) -- alias

workspace:SetTickRate(60)
workspace:SetGravity(196.2)
```

## Lighting read/write bridge

The Lighting service is available through any of these forms:

```lua
local lighting = game:GetService("Lighting")
local lighting = Lighting
local lighting = explorer.lighting()
```

The bridge covers the current Lighting offsets. Every setter validates its input and performs a read-back check, returning `true` only when the requested value was written successfully.

### Colors

```lua
lighting:SetAmbient(0xff202020)
lighting:SetOutdoorAmbient({ 32, 32, 40, 255 })
lighting:SetFogColor(Color3.FromRGB(18, 24, 32))
lighting:SetColorShiftTop({ R = 40, G = 50, B = 70, A = 255 })
lighting:SetColorShiftBottom(0xff101010)
lighting:SetGradientTop(0xff304050)
lighting:SetGradientBottom(0xff080808)
lighting:SetLightColor(Color3.FromRGB(255, 240, 220))
```

Color setters accept a raw packed integer, `Color3` userdata, or a table with `R/G/B[/A]` fields. Lowercase and array forms are accepted as well.

Available color methods:

* `GetAmbient` / `SetAmbient`
* `GetOutdoorAmbient` / `SetOutdoorAmbient`
* `GetColorShiftTop` / `SetColorShiftTop`
* `GetColorShiftBottom` / `SetColorShiftBottom`
* `GetFogColor` / `SetFogColor`
* `GetGradientTop` / `SetGradientTop`
* `GetGradientBottom` / `SetGradientBottom`
* `GetLightColor` / `SetLightColor`

The underscore aliases `GetColorShift_Top`, `SetColorShift_Top`, `GetColorShift_Bottom`, and `SetColorShift_Bottom` are also available. Color getters return the raw packed 32-bit value stored by the engine.

### Fog, time, and environment

```lua
local oldFogStart = lighting:GetFogStart()
local oldFogEnd = lighting.FogEnd

lighting:SetFogStart(25.0)
lighting:SetFogEnd(1500.0)
lighting:SetBrightness(2.0)
lighting:SetClockTime(18.5)
lighting:SetExposureCompensation(-0.25)
lighting:SetEnvironmentDiffuseScale(0.5)
lighting:SetEnvironmentSpecularScale(0.75)
lighting:SetGeographicLatitude(41.0)
```

Available scalar methods:

* `GetFogStart` / `SetFogStart`
* `GetFogEnd` / `SetFogEnd`
* `GetBrightness` / `SetBrightness`
* `GetClockTime` / `SetClockTime`
* `GetExposureCompensation` / `SetExposureCompensation`
* `GetEnvironmentDiffuseScale` / `SetEnvironmentDiffuseScale`
* `GetEnvironmentSpecularScale` / `SetEnvironmentSpecularScale`
* `GetGeographicLatitude` / `SetGeographicLatitude`

NaN and infinity are rejected. Fog distances and brightness must be non-negative; environment scales are limited to `0..1`; clock time is limited to `0..24`; latitude is limited to `-90..90`; exposure is limited to `-100..100`.

### Shadows and sun/moon vectors

```lua
lighting:SetGlobalShadows(true)
local direction = lighting:GetLightDirection()
lighting:SetLightDirection(Vector3.new(0, 1, 0))
lighting:SetSunPosition(Vector3.new(0, 1, 0))
lighting:SetMoonPosition(Vector3.new(0, -1, 0))
```

Methods:

* `GetGlobalShadows` / `SetGlobalShadows`
* `GetLightDirection` / `SetLightDirection`
* `GetSunPosition` / `SetSunPosition`
* `GetMoonPosition` / `SetMoonPosition`

Vector setters accept `Vector3` userdata or a table with `X/Y/Z` fields. The internal `Sky` and `Source` pointer fields are intentionally not exposed as raw writes; Sky texture setters remain available on `Sky` instances.

Compact property access works for the same fields:

```lua
lighting:Set("Ambient", 0xff202020)
lighting:Write("FogEnd", 1500.0)
print(lighting:Read("ClockTime"))
print(lighting.GlobalShadows)
```

## Identity and attributes

```lua
object:SetName("Renamed")
object:SetParent(workspace)
object:SetDisplayName("Display")
object:SetAttribute("Score", 10)
object:SetAttributeFloat("Weight", 1.5)
```

## GUI setters

```lua
label:SetText("Hello")
label:SetImage("asset-id")
label:SetVisible(true)
label:SetBackgroundTransparency(1)
label:SetTextColor3(0xffffffff)
label:SetZIndex(10)
label:SetGuiRotation(0)
label:SetRichText(false)
label:SetScreenGuiEnabled(true)
label:SetLayoutOrder(1)
```

## Asset and media setters

| Methods                                                                                  |
| ---------------------------------------------------------------------------------------- |
| `SetMeshId`, `SetTexture`, `SetToolTextureId`, `SetMouseIcon`                            |
| `SetTemplate`, `SetAnimationId`                                                          |
| `SetColorMap`, `SetNormalMap`, `SetRoughnessMap`, `SetMetalnessMap`                      |
| `SetEmissiveMaskContent`                                                                 |
| `SetSkyboxBk`, `SetSkyboxDn`, `SetSkyboxFt`, `SetSkyboxLf`, `SetSkyboxRt`, `SetSkyboxUp` |
| `SetMoonTextureId`, `SetSunTextureId`                                                    |
| `SetSoundId`, `SetVolume`, `SetPlaybackSpeed`, `SetLooped`                               |
| `SetTransparency`, `SetReflectance`                                                      |

## Interaction setters

| Methods                                                                         |
| ------------------------------------------------------------------------------- |
| `SetEnabled`, `SetPromptEnabled`, `SetActionText`, `SetObjectText`              |
| `SetHoldDuration`, `SetMaxActivationDistance`, `SetRequiresLineOfSight`         |
| `SetToolEnabled`, `SetCanBeDropped`, `SetManualActivationOnly`, `SetTooltip`    |
| `SetMaxSpeed`, `SetSteerFloat`, `SetThrottleFloat`, `SetTorque`, `SetTurnSpeed` |
| `SetCanQuery`, `SetCanTouch`, `SetCastShadow`, `SetLocked`, `SetMassless`       |
| `SetTeam`                                                                       |

## `object:Set` / `object:Write` → boolean

Writes a supported property through the compact dispatcher. `Write` is an alias for `Set`.

### Signature

```lua
function object:Set(property: string, value: any) -> boolean
function object:Write(property: string, value: any) -> boolean
```

### Example

```lua
local ok = part:Set("Anchored", true)
part:Write("CanCollide", false)
print("verified:", ok, part:Read("Anchored"))
```

Prefer explicit typed setters when the property is known. The compact form is useful for generic tools and inspectors.

## Safe write pattern

```lua
local part = explorer.find("Workspace.Map.Part")
if part and part:IsValid() then
    local requested = Vector3.new(0, 10, 0)
    local ok = part:SetPosition(requested)
    local actual = part:GetPosition()
    print("write verified:", ok, actual)
end
```
