---
description: Puente multi-framework unificado con NUI integrada, drag-give para ox_inventory y capa completa de compatibilidad wasabi_bridge (wsb / SpdrxBridge).
---

# `code_bridge`

**Autor:** Code Network · **Versión:** `1.2.9` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Usado por:** `spdrx_appearance`, `spdrx_medico` (y cualquier script con `@code_bridge/import.lua`)

## Sistemas soportados (detección automática)

* **Frameworks:** `esx`, `qbcore`, `qbox`, `standalone`
* **Inventarios:** `ox_inventory`, `qb-inventory`, `ps-inventory`, `lj-inventory`, `qs-inventory`, `core_inventory`, `codem-inventory`, `esx`, `qb`, `none` (servidor también detecta `jaksam_inventory`)
* **Targets:** `ox_target`, `sleepless_interact`, `qb-target`, `qtarget`, `none`
* **Notificaciones / TextUI:** `code` (NUI propia), `ox_lib`, `okok`, `esx`, `qb`, `native`
* **Ropa:** `CodeAppearance`, `illenium-appearance`, `fivem-appearance`, `bl_appearance`, `qb-clothing`, `esx_skin`, `skinchanger`, `codem-appearance`, `ox_appearance`, `wasabi_clothing`, `rcore_clothing`, `none`
* **Garajes:** `qs-advancedgarages`, `jg-advancedgarages`, `cd_garage`, `okokGarage`, `qb-garages`, `loaf_garage`, `ak47_qb_garage`, `renzu_garage`, `ND_Garage`, `mGarage`, `none`
* **Ambulancia / Dispatch:** `spdrx_medico`, `cuxial_medical`, `p_ambulancejob`, `ak47_ambulancejob`, `ak47_qb_ambulancejob`, `qbx_medical`, `wasabi_ambulance_v2`, `wasabi_ambulance`, `brutal_ambulance`, `esx_ambulancejob`, `qb-ambulancejob`, `ars_ambulancejob`, `cd_dispatch`, `ps-dispatch`, `none`

## Características destacadas

* **Import directo (`@code_bridge/import.lua`):** expone los globals `wsb`, `WSB` y `SpdrxBridge` con compatibilidad `wasabi_bridge` (versión `'169'`).
* **Integración `ox_inventory` Drag-Give:** archivos en `imports/ox_inventory/{shared,client,server}.lua` para arrastrar ítems directamente sobre jugadores cercanos.
* **Re-detección en caliente:** escucha `onResourceStart` para frameworks, inventarios y `cuxial_medical` y reaplica los adaptadores automáticamente.

## Instalación

```cfg
ensure ox_lib
ensure qbx_core        # o qb-core / es_extended
ensure ox_inventory
ensure sleepless_interact
ensure code_bridge     # SIEMPRE antes de spdrx_appearance y spdrx_medico
```

* **Nota:** `fxmanifest.lua` declara `dependency '/assetpacks'` y usa `@ox_lib/init.lua` (asegúrate de iniciar `ox_lib` antes).

## Configuración (`config.lua` → `BridgeConfig`)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Framework` | `string` | `'auto'` | `'auto'`, `'esx'`, `'qbcore'`, `'qbox'`, `'standalone'` |
| `Inventory` / `Target` / `Clothing` / `Garage` / `Ambulance` | `string` | `'auto'` | Selección manual o automática |
| `Notify` | `string` | `'code'` | `'code'`, `'ox_lib'`, `'okok'`, `'esx'`, `'qb'`, `'native'` |
| `TextUIPosition` | `string` | `'right-center'` | Posición del TextUI |
| `DragGive.Enabled` | `bool` | `true` | Activa transferencia drag-give |
| `DragGive.MaxDistance` | `float` | `4.0` | Distancia raycast cliente (servidor valida `<= 15.0`) |
| `DragGive.ScreenRadius` | `float` | `0.085` | Radio de selección en pantalla |

## Exports clave

* **Cliente:** `GetFramework`, `GetInventory`, `GetTarget`, `GetAmbulance`, `GetNotify`, `GetClothing`, `GetGarage`, `GetPlayerData`, `GetPlayerName`, `GetPlayerIdentifier`, `IsPlayerLoaded`, `GetPlayerJob`, `GetPlayerGang`, `Notify`, `ShowTextUI`, `HideTextUI`, `ProgressBar`, `ProgressCircle`, `AddTargetEntity`, `AddTargetModel`, `AddBoxZone`, `AddSphereZone`, `RemoveZone`, `RevivePlayer`, `IsPlayerDead`, `OpenClothingMenu`, `OpenGarage`, `GetBridgeObject`, `StartInventoryDragGive`, `StopInventoryDragGive`, `giveCarKeys`, `removeCarKeys`.
* **Servidor:** `GetPlayer`, `GetPlayerIdentifier`, `GetPlayerDiscord`, `GetPlayerSteam`, `GetPlayerName`, `IsPlayerLoaded`, `GetPlayerJob`, `GetPlayerGang`, `GetPlayerMoney`, `AddMoney`, `RemoveMoney`, `ChargeMoney`, `IsAdmin`, `AddItem`, `RemoveItem`, `HasItem`, `GetItemCount`, `GetItem`, `GetItems`, `CanCarryItem`, `AddWeapon`, `RemoveWeapon`, `GetWeapons`, `ClearInventory`, `Notify`, `RevivePlayer`, `GetBridgeObject`.

{% hint style="warning" %}
**Cuidado con el orden de parámetros:** `ChargeMoney(src, amount, account)` invierte los últimos 2 argumentos respecto a `RemoveMoney(src, account, amount)`.  
**Seguridad:** los eventos `code_bridge:server:cuxialRevive`, `code_bridge:wasabiV2Revive` y `code_bridge:server:revivePlayer` no verifican permisos EMS/admin en servidor.
{% endhint %}
