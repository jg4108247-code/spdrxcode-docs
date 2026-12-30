---
description: "Client exports, target compatibility mappings, and debug commands for sleepless_interact."
icon: code
---

# `sleepless_interact` Exports & Compatibility

* **Official GitHub:** [github.com/Sleepless-Development/sleepless_interact](https://github.com/Sleepless-Development/sleepless_interact)

## Client Exports

* `disableInteract(state)`
* `addCoords(coords, options)` / `removeCoords(id, remove?)`
* `addGlobalPed` / `removeGlobalPed`
* `addGlobalVehicle` / `removeGlobalVehicle`
* `addGlobalObject` / `removeGlobalObject`
* `addGlobalPlayer` / `removeGlobalPlayer`
* `addModel` / `removeModel`
* `addEntity` / `removeEntity`
* `addLocalEntity` / `removeLocalEntity`

## Intercepted Target Compatibility (`__cfx_export_*`)

* **`ox_target`:** `disableTargeting`, `addGlobal*`, `removeGlobal*`, `addModel`, `addEntity`, `addLocalEntity`, `addSphereZone`, `addBoxZone`, `addPolyZone`, `removeZone`.
* **`qb-target`:** `AddBoxZone`, `AddPolyZone`, `AddCircleZone`, `RemoveZone`, `AddTargetBone`, `AddTargetEntity`, `AddTargetModel`, `AddGlobal*`, `AddEntityZone`.
* **`qtarget`:** `AddBoxZone`, `AddPolyZone`, `AddCircleZone`, `RemoveZone`, `AddTargetBone`, `AddTargetEntity`, `AddTargetModel`, `Ped`, `Vehicle`, `Object`, `Player`.
* **`interact`:** `AddInteraction`, `AddLocalEntityInteraction`, `AddEntityInteraction`, `AddGlobalVehicleInteraction`, `addGlobalPlayerInteraction`, `AddModelInteraction`, and matching `Remove*`.

## Debug Commands

`/interact_debug` and `/interact_los` (unrestricted).
