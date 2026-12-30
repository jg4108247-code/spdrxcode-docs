---
description: "Client/server exports, callbacks, and main events for spdrx_medico."
icon: code
---

# `spdrx_medico` Exports & Events

## Client Exports

| Export | Return | Description |
| :--- | :--- | :--- |
| `isPlayerDead()` | `boolean` | Returns whether the local player is dead/down |
| `diagnosePlayer()` | — | Diagnose nearby patient |
| `reviveTarget()` | — | Revive nearby patient |
| `healTarget()` | — | Heal nearby patient |
| `useSedative()` | — | Apply sedative to target |
| `NearestVehicle()` | `entity` | Closest vehicle |
| `openOutfits()` | — | Open EMS cloakroom |
| `treatPatient()` | — | Treat specific patient injury |
| `clearPlayerInjury()` | — | Clear local injury symptoms |
| `toggleStretcher()` | — | Toggle stretcher |
| `deleteStretcherFromVehicle()` | — | Remove stretcher from EMS vehicle |
| `deleteAllStretchers()` | — | Delete all local stretchers |
| `isPlayerUsingStretcher()` | `boolean` | Whether player is pushing a stretcher |

## Server Exports

```lua
exports['spdrx_medico']:RevivePlayer(target, noAnim, adminSrc)
exports['spdrx_medico']:HealPlayer(target, full, quiet)
exports['spdrx_medico']:clearPlayerInjury(target)
local injuries = exports['spdrx_medico']:diagnosePatient(target) -- table | false
```

## Main `lib.callback` Endpoints

* `spdrx_medico:admin:getConfig`, `spdrx_medico:admin:getSyncedConfig`
* `spdrx_medico:boss:getState`, `spdrx_medico:getMyPermissions`, `spdrx_medico:getClinicalRecord`
* `spdrx_medico:insurance:getStatus`, `spdrx_medico:getVitalsSnapshot`
* `spdrx_medico:requestBed`, `spdrx_medico:server:requestSpecificBed`
* `spdrx_medico:isPlayerDead`, `spdrx_medico:diagnosePatient`, `spdrx_medico:getNearestEms`
* `spdrx_medico:itemCheck`, `spdrx_medico:removeItem`, `spdrx_medico:gItem`

## Key Events

* `spdrx_medico:revive`, `spdrx_medico:heal`, `spdrx_medico:killPlayer`, `spdrx_medico:clearPlayerInjury`
* `spdrx_medico:diagnosePatient`, `spdrx_medico:reviveTarget`, `spdrx_medico:healTarget`, `spdrx_medico:useSedative`
* `spdrx_medico:placeInVehicle`, `spdrx_medico:billPatient`, `spdrx_medico:dispatchMenu`, `spdrx_medico:emsJobMenu`
* `spdrx_medico:toggleStretcher`, `spdrx_medico:placePlayerOnStretcher`, `spdrx_medico:removePlayerFromStretcher`
* `txAdmin:events:healedPlayer` (verified `GetInvokingResource() == 'monitor'`)
