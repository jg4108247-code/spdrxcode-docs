---
description: "Client/server exports and commands for Codeutils."
icon: code
---

# `Codeutils` Exports & Events

## Client Exports

* **Framework & player:** `GetFramework`, `GetCore`, `GetESX`, `Player_GetData`, `Player_GetIdentifier`, `Player_GetName`, `Player_GetJob`, `Player_GetGang`
* **Notify & medical:** `Notify_Show`, `Ambulance_IsAvailable`, `Ambulance_IsPlayerDead`, `Ambulance_IsPlayerDown`, `Ambulance_IsPlayerLastStand`, `Ambulance_Revive`, `Ambulance_Heal`, `Crutch_IsActive`, `Crutch_Remove`, `useTijerasDoradas`
* **Inventory & 3D DUI:** `Inventory_GetItemList`, `Inventory_SetDisabled`, `Inventory_Search`, `CreateSpritePoly3D`, `RemoveSpritePoly3D`, `GetSpritePolyDui`

## Server Exports

* **Framework & player:** `GetFramework`, `GetCore`, `GetPlayer`, `GetPlayers`, `Server_Player_GetIdentifier`, `Server_Player_GetName`, `Server_Player_GetJob`, `Server_Player_GetGang`, `Server_Notify_Show`
* **Inventory & medical:** `Inventory_HasItem`, `Inventory_AddItem`, `Inventory_RemoveItem`, `Ambulance_Revive`
* **Network, security & Discord:** `Network_TriggerClient`, `Network_TriggerLatentClient`, `Security_SanitizeString`, `Security_CheckRateLimit`, `Discord_Send`

## Commands

`/showid`, `/carry`, `/piggyback`, `/takehostage`, `/testdisconnect`, `/giveveh <id|all> <model>` (QBCore `god`).
