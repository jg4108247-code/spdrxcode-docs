---
description: "Exports cliente/servidor, callbacks y eventos principales de spdrx_medico."
icon: code
---

# Exports y eventos de `spdrx_medico`

## Exports de cliente

| Export | Retorno | Descripción |
| :--- | :--- | :--- |
| `isPlayerDead()` | `boolean` | Devuelve si el jugador local está muerto/abatido |
| `diagnosePlayer()` | — | Abre diagnóstico del paciente cercano |
| `reviveTarget()` | — | Inicia reanimación del objetivo cercano |
| `healTarget()` | — | Cura al paciente cercano |
| `useSedative()` | — | Aplica sedante al objetivo |
| `NearestVehicle()` | `entity` | Vehículo más cercano |
| `openOutfits()` | — | Abre vestuario EMS |
| `treatPatient()` | — | Trata lesión específica del paciente |
| `clearPlayerInjury()` | — | Limpia síntomas/lesiones locales |
| `toggleStretcher()` | — | Saca/guarda camilla |
| `deleteStretcherFromVehicle()` | — | Quita camilla de un vehículo EMS |
| `deleteAllStretchers()` | — | Elimina todas las camillas locales |
| `isPlayerUsingStretcher()` | `boolean` | Indica si el jugador lleva camilla |

## Exports de servidor

```lua
-- Revivir jugador (limpia statebags dead, laststand, isDead)
exports['spdrx_medico']:RevivePlayer(target, noAnim, adminSrc)

-- Curar jugador
exports['spdrx_medico']:HealPlayer(target, full, quiet)

-- Limpiar lesiones
exports['spdrx_medico']:clearPlayerInjury(target)

-- Diagnosticar paciente
local injuries = exports['spdrx_medico']:diagnosePatient(target) -- table | false
```

## Callbacks `lib.callback` principales

* `spdrx_medico:admin:getConfig`, `spdrx_medico:admin:getSyncedConfig`
* `spdrx_medico:boss:getState`, `spdrx_medico:getMyPermissions`, `spdrx_medico:getClinicalRecord`
* `spdrx_medico:insurance:getStatus`, `spdrx_medico:getVitalsSnapshot`
* `spdrx_medico:requestBed`, `spdrx_medico:server:requestSpecificBed`
* `spdrx_medico:isPlayerDead`, `spdrx_medico:diagnosePatient`, `spdrx_medico:getNearestEms`
* `spdrx_medico:itemCheck`, `spdrx_medico:removeItem`, `spdrx_medico:gItem`

## Eventos clave

* `spdrx_medico:revive`, `spdrx_medico:heal`, `spdrx_medico:killPlayer`, `spdrx_medico:clearPlayerInjury`
* `spdrx_medico:diagnosePatient`, `spdrx_medico:reviveTarget`, `spdrx_medico:healTarget`, `spdrx_medico:useSedative`
* `spdrx_medico:placeInVehicle`, `spdrx_medico:billPatient`, `spdrx_medico:dispatchMenu`, `spdrx_medico:emsJobMenu`
* `spdrx_medico:toggleStretcher`, `spdrx_medico:placePlayerOnStretcher`, `spdrx_medico:removePlayerFromStretcher`
* `txAdmin:events:healedPlayer` (validado contra `GetInvokingResource() == 'monitor'`)
