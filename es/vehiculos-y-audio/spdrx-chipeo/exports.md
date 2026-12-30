---
description: "Exports de servidor (ox_inventory), callbacks, eventos y hook de garaje para spdrx_chipeo."
icon: code
---

# Exports y eventos de `spdrx_chipeo`

## Exports de servidor (`ox_inventory`)

| Export | Uso |
| :--- | :--- |
| `useRadio(event, item, inventory, slot)` | Instala la consola en el vehículo actual (consume el ítem de forma atómica) |
| `useUsb(event, item, inventory, slot)` | Abre la consola directamente en la pestaña de biblioteca USB |
| `useMedusa(event, item, inventory, slot)` | Inicia colocación de Medusa / La Chukiada (se consume al confirmar) |
| `useNevera(event, item, inventory, slot)` | Inicia colocación de Neverita (requiere Medusa cercana) |

## Hook para scripts de garaje

Para cortar el audio al instante cuando un jugador guarda el vehículo:

```lua
TriggerServerEvent('spdrx_chipeo:server:vehicleStored', plate)
```

## Callbacks `lib.callback` (`spdrx_chipeo:server:*`)

`getAllProps`, `getAllActiveAudio`, `checkInstalled`, `getVehicleState`, `uninstallRadio`, `insertUsb`, `ejectUsb`, `addTrack`, `deleteTrack`, `mountProp`, `removeProp`, `updatePropOffset`, `togglePropLift`, `updatePropColors`, `updatePropLeds`, `saveEqPresets`, `saveSettings`, `getAllMedusas`, `getMyId`, `findOwnedChipeoPlates`, `placeMedusa`, `moveMedusa`, `toggleMedusaPublic`, `pickupMedusa`, `getAllNeveras`, `placeNevera`, `moveNevera`, `pickupNevera`, `getMedusaVehicleState`.

## Eventos principales

* **Servidor:** `spdrx_chipeo:server:play`, `control`, `closeMedusaSession`, `vehicleStored`.
* **Cliente:** `spdrx_chipeo:client:notify`, `openOnLibrary`, `openFromMedusa`, `syncAudio`, `syncProps`, `playPropLift`, `syncPropColors`, `syncPropLeds`, `startMedusaPlace`, `syncMedusa`, `startNeveraPlace`, `syncNevera`.
