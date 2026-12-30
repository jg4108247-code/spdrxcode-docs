---
description: "Client/server exports and wasabi_bridge (WSB) compatibility layer for code_bridge."
icon: code
---

# `code_bridge` Exports & WSB Compatibility

## Client Exports

* **Detection:** `GetFramework`, `GetInventory`, `GetTarget`, `GetAmbulance`, `GetNotify`, `GetClothing`, `GetGarage`
* **Player & UI:** `GetPlayerData`, `GetPlayerName`, `GetPlayerIdentifier`, `IsPlayerLoaded`, `GetPlayerJob`, `GetPlayerGang`, `Notify`, `SendNotify`, `ShowTextUI`, `HideTextUI`, `ProgressBar`, `ProgressCircle`
* **Target / Medical / Clothing / Garage:** `AddTargetEntity`, `RemoveTargetEntity`, `AddTargetModel`, `RemoveTargetModel`, `AddBoxZone`, `AddSphereZone`, `RemoveZone`, `RevivePlayer`, `IsPlayerDead`, `OpenClothingMenu`, `OpenGarage`
* **Drag-Give & WSB:** `StartInventoryDragGive`, `StopInventoryDragGive`, `GetHoveredGivePlayer`, `ValidateAndGiveItem`, `IsDragGiveEnabled`, `GetBridgeObject`, `giveCarKeys`, `removeCarKeys`, `disableTarget`

## Server Exports

* **Player & money:** `GetPlayer`, `GetPlayerIdentifier`, `GetPlayerDiscord`, `GetPlayerSteam`, `GetPlayerName`, `IsPlayerLoaded`, `GetPlayerJob`, `GetPlayerGang`, `GetPlayerMoney`, `AddMoney`, `RemoveMoney`, `ChargeMoney`, `IsAdmin`
* **Inventory:** `AddItem`, `RemoveItem`, `HasItem`, `GetItemCount`, `GetItem`, `GetItems`, `CanCarryItem`, `AddWeapon`, `RemoveWeapon`, `GetWeapons`, `ClearInventory`
* **Utilities:** `Notify`, `SendNotify`, `RevivePlayer`, `GetBridgeObject`

{% hint style="warning" %}
**Parameter order gotcha:** `ChargeMoney(src, amount, account)` swaps the last two parameters compared to `RemoveMoney(src, account, amount)`.  
**Security note:** `code_bridge:server:cuxialRevive`, `code_bridge:wasabiV2Revive`, and `code_bridge:server:revivePlayer` do not check EMS/admin permissions server-side.
{% endhint %}
