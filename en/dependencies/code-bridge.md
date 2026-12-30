---
description: Unified multi-framework bridge with built-in NUI, ox_inventory drag-give, and full wasabi_bridge (wsb / SpdrxBridge) compatibility.
---

# `code_bridge`

**Author:** Code Network · **Version:** `1.2.9` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Used by:** `spdrx_appearance`, `spdrx_medico` (and any script loading `@code_bridge/import.lua`)

## Supported Systems (Auto-Detected)

* **Frameworks:** `esx`, `qbcore`, `qbox`, `standalone`
* **Inventories:** `ox_inventory`, `qb-inventory`, `ps-inventory`, `lj-inventory`, `qs-inventory`, `core_inventory`, `codem-inventory`, `esx`, `qb`, `none` (server also detects `jaksam_inventory`)
* **Targets:** `ox_target`, `sleepless_interact`, `qb-target`, `qtarget`, `none`
* **Notifications / TextUI:** `code` (built-in NUI), `ox_lib`, `okok`, `esx`, `qb`, `native`
* **Clothing:** `CodeAppearance`, `illenium-appearance`, `fivem-appearance`, `bl_appearance`, `qb-clothing`, `esx_skin`, `skinchanger`, `codem-appearance`, `ox_appearance`, `wasabi_clothing`, `rcore_clothing`, `none`
* **Garages:** `qs-advancedgarages`, `jg-advancedgarages`, `cd_garage`, `okokGarage`, `qb-garages`, `loaf_garage`, `ak47_qb_garage`, `renzu_garage`, `ND_Garage`, `mGarage`, `none`
* **Ambulance / Dispatch:** `spdrx_medico`, `cuxial_medical`, `p_ambulancejob`, `ak47_ambulancejob`, `ak47_qb_ambulancejob`, `qbx_medical`, `wasabi_ambulance_v2`, `wasabi_ambulance`, `brutal_ambulance`, `esx_ambulancejob`, `qb-ambulancejob`, `ars_ambulancejob`, `cd_dispatch`, `ps-dispatch`, `none`

## Key Features

* **Drop-in import (`@code_bridge/import.lua`):** exposes globals `wsb`, `WSB`, and `SpdrxBridge` (`wasabi_bridge` compat version `'169'`).
* **`ox_inventory` Drag-Give:** `imports/ox_inventory/{shared,client,server}.lua` enables dragging items directly onto nearby players.
* **Hot re-detection:** listens to `onResourceStart` for frameworks, inventories, and `cuxial_medical`.

## Installation

```cfg
ensure ox_lib
ensure qbx_core        # or qb-core / es_extended
ensure ox_inventory
ensure sleepless_interact
ensure code_bridge     # ALWAYS before spdrx_appearance & spdrx_medico
```

* **Note:** `fxmanifest.lua` declares `dependency '/assetpacks'` and uses `@ox_lib/init.lua` — start `ox_lib` first.

## Configuration (`config.lua` → `BridgeConfig`)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Framework` | `string` | `'auto'` | `'auto'`, `'esx'`, `'qbcore'`, `'qbox'`, `'standalone'` |
| `Inventory` / `Target` / `Clothing` / `Garage` / `Ambulance` | `string` | `'auto'` | Manual or auto-detected adapter |
| `Notify` | `string` | `'code'` | `'code'`, `'ox_lib'`, `'okok'`, `'esx'`, `'qb'`, `'native'` |
| `TextUIPosition` | `string` | `'right-center'` | TextUI screen position |
| `DragGive.Enabled` | `bool` | `true` | Enable drag-to-player transfers |
| `DragGive.MaxDistance` | `float` | `4.0` | Client raycast distance (server validates `<= 15.0`) |
| `DragGive.ScreenRadius` | `float` | `0.085` | Cursor snap radius |

## Key Exports

* **Client:** `GetFramework`, `GetInventory`, `GetTarget`, `GetAmbulance`, `GetNotify`, `GetClothing`, `GetGarage`, `GetPlayerData`, `GetPlayerName`, `GetPlayerIdentifier`, `IsPlayerLoaded`, `GetPlayerJob`, `GetPlayerGang`, `Notify`, `ShowTextUI`, `HideTextUI`, `ProgressBar`, `ProgressCircle`, `AddTargetEntity`, `AddTargetModel`, `AddBoxZone`, `AddSphereZone`, `RemoveZone`, `RevivePlayer`, `IsPlayerDead`, `OpenClothingMenu`, `OpenGarage`, `GetBridgeObject`, `StartInventoryDragGive`, `StopInventoryDragGive`, `giveCarKeys`, `removeCarKeys`.
* **Server:** `GetPlayer`, `GetPlayerIdentifier`, `GetPlayerDiscord`, `GetPlayerSteam`, `GetPlayerName`, `IsPlayerLoaded`, `GetPlayerJob`, `GetPlayerGang`, `GetPlayerMoney`, `AddMoney`, `RemoveMoney`, `ChargeMoney`, `IsAdmin`, `AddItem`, `RemoveItem`, `HasItem`, `GetItemCount`, `GetItem`, `GetItems`, `CanCarryItem`, `AddWeapon`, `RemoveWeapon`, `GetWeapons`, `ClearInventory`, `Notify`, `RevivePlayer`, `GetBridgeObject`.

{% hint style="warning" %}
**Parameter order gotcha:** `ChargeMoney(src, amount, account)` swaps the last two arguments compared to `RemoveMoney(src, account, amount)`.  
**Security note:** `code_bridge:server:cuxialRevive`, `code_bridge:wasabiV2Revive`, and `code_bridge:server:revivePlayer` do not check EMS/admin permissions server-side.
{% endhint %}
