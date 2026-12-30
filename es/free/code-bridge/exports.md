---
description: "Exports cliente/servidor y capa de compatibilidad wasabi_bridge (WSB) de code_bridge."
icon: code
---

# Exports y compatibilidad WSB de `code_bridge`

## Exports de cliente

* **Detección:** `GetFramework`, `GetInventory`, `GetTarget`, `GetAmbulance`, `GetNotify`, `GetClothing`, `GetGarage`
* **Jugador y UI:** `GetPlayerData`, `GetPlayerName`, `GetPlayerIdentifier`, `IsPlayerLoaded`, `GetPlayerJob`, `GetPlayerGang`, `Notify`, `SendNotify`, `ShowTextUI`, `HideTextUI`, `ProgressBar`, `ProgressCircle`
* **Target / Médico / Ropa / Garaje:** `AddTargetEntity`, `RemoveTargetEntity`, `AddTargetModel`, `RemoveTargetModel`, `AddBoxZone`, `AddSphereZone`, `RemoveZone`, `RevivePlayer`, `IsPlayerDead`, `OpenClothingMenu`, `OpenGarage`
* **Drag-Give y WSB:** `StartInventoryDragGive`, `StopInventoryDragGive`, `GetHoveredGivePlayer`, `ValidateAndGiveItem`, `IsDragGiveEnabled`, `GetBridgeObject`, `giveCarKeys`, `removeCarKeys`, `disableTarget`

## Exports de servidor

* **Jugador y dinero:** `GetPlayer`, `GetPlayerIdentifier`, `GetPlayerDiscord`, `GetPlayerSteam`, `GetPlayerName`, `IsPlayerLoaded`, `GetPlayerJob`, `GetPlayerGang`, `GetPlayerMoney`, `AddMoney`, `RemoveMoney`, `ChargeMoney`, `IsAdmin`
* **Inventario:** `AddItem`, `RemoveItem`, `HasItem`, `GetItemCount`, `GetItem`, `GetItems`, `CanCarryItem`, `AddWeapon`, `RemoveWeapon`, `GetWeapons`, `ClearInventory`
* **Utilidades:** `Notify`, `SendNotify`, `RevivePlayer`, `GetBridgeObject`

{% hint style="warning" %}
**Cuidado con el orden de parámetros:** `ChargeMoney(src, amount, account)` invierte los 2 últimos parámetros respecto a `RemoveMoney(src, account, amount)`.  
**Seguridad:** `code_bridge:server:cuxialRevive`, `code_bridge:wasabiV2Revive` y `code_bridge:server:revivePlayer` no verifican permisos EMS/admin en servidor.
{% endhint %}
