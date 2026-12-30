---
description: "Server exports (ox_inventory), callbacks, events, and garage stop-audio hook for spdrx_chipeo."
icon: code
---

# `spdrx_chipeo` Exports & Events

## Server Exports (`ox_inventory`)

| Export | Purpose |
| :--- | :--- |
| `useRadio(event, item, inventory, slot)` | Install radio in current vehicle (atomic consume) |
| `useUsb(event, item, inventory, slot)` | Open console straight on USB Library tab |
| `useMedusa(event, item, inventory, slot)` | Start Medusa / La Chukiada placement (consumed on confirm) |
| `useNevera(event, item, inventory, slot)` | Start Neverita placement (requires nearby Medusa) |

## Garage Stop-Audio Hook

```lua
TriggerServerEvent('spdrx_chipeo:server:vehicleStored', plate)
```

## `lib.callback` Endpoints (`spdrx_chipeo:server:*`)

`getAllProps`, `getAllActiveAudio`, `checkInstalled`, `getVehicleState`, `uninstallRadio`, `insertUsb`, `ejectUsb`, `addTrack`, `deleteTrack`, `mountProp`, `removeProp`, `updatePropOffset`, `togglePropLift`, `updatePropColors`, `updatePropLeds`, `saveEqPresets`, `saveSettings`, `getAllMedusas`, `getMyId`, `findOwnedChipeoPlates`, `placeMedusa`, `moveMedusa`, `toggleMedusaPublic`, `pickupMedusa`, `getAllNeveras`, `placeNevera`, `moveNevera`, `pickupNevera`, `getMedusaVehicleState`.

## Main Events

* **Server:** `spdrx_chipeo:server:play`, `control`, `closeMedusaSession`, `vehicleStored`.
* **Client:** `spdrx_chipeo:client:notify`, `openOnLibrary`, `openFromMedusa`, `syncAudio`, `syncProps`, `playPropLift`, `syncPropColors`, `syncPropLeds`, `startMedusaPlace`, `syncMedusa`, `startNeveraPlace`, `syncNevera`.
