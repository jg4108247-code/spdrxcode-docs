---
description: "Exports propios de cliente, compatibilidad target y comandos debug de sleepless_interact."
icon: code
---

# Exports y compatibilidad de `sleepless_interact`

* **Repositorio oficial:** [github.com/Sleepless-Development/sleepless_interact](https://github.com/Sleepless-Development/sleepless_interact)

## Exports de cliente

* `disableInteract(state)`
* `addCoords(coords, options)` / `removeCoords(id, remove?)`
* `addGlobalPed` / `removeGlobalPed`
* `addGlobalVehicle` / `removeGlobalVehicle`
* `addGlobalObject` / `removeGlobalObject`
* `addGlobalPlayer` / `removeGlobalPlayer`
* `addModel` / `removeModel`
* `addEntity` / `removeEntity`
* `addLocalEntity` / `removeLocalEntity`

## Compatibilidad interceptada (`__cfx_export_*`)

* **`ox_target`:** `disableTargeting`, `addGlobal*`, `removeGlobal*`, `addModel`, `addEntity`, `addLocalEntity`, `addSphereZone`, `addBoxZone`, `addPolyZone`, `removeZone`.
* **`qb-target`:** `AddBoxZone`, `AddPolyZone`, `AddCircleZone`, `RemoveZone`, `AddTargetBone`, `AddTargetEntity`, `AddTargetModel`, `AddGlobal*`, `AddEntityZone`.
* **`qtarget`:** `AddBoxZone`, `AddPolyZone`, `AddCircleZone`, `RemoveZone`, `AddTargetBone`, `AddTargetEntity`, `AddTargetModel`, `Ped`, `Vehicle`, `Object`, `Player`.
* **`interact`:** `AddInteraction`, `AddLocalEntityInteraction`, `AddEntityInteraction`, `AddGlobalVehicleInteraction`, `addGlobalPlayerInteraction`, `AddModelInteraction` y sus `Remove*`.

## Comandos debug

`/interact_debug` y `/interact_los` (sin restricción ACE).
