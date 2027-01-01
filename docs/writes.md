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
