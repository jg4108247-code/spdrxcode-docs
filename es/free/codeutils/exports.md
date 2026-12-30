---
description: "Exports de cliente/servidor y eventos públicos de Codeutils."
icon: code
---

# Exports y eventos de `Codeutils`

## Exports de cliente

* **Framework y jugador:** `GetFramework`, `GetCore`, `GetESX`, `Player_GetData`, `Player_GetIdentifier`, `Player_GetName`, `Player_GetJob`, `Player_GetGang`
* **Notificaciones y médico:** `Notify_Show`, `Ambulance_IsAvailable`, `Ambulance_IsPlayerDead`, `Ambulance_IsPlayerDown`, `Ambulance_IsPlayerLastStand`, `Ambulance_Revive`, `Ambulance_Heal`, `Crutch_IsActive`, `Crutch_Remove`, `useTijerasDoradas`
* **Inventario y DUI 3D:** `Inventory_GetItemList`, `Inventory_SetDisabled`, `Inventory_Search`, `CreateSpritePoly3D`, `RemoveSpritePoly3D`, `GetSpritePolyDui`

## Exports de servidor

* **Framework y jugador:** `GetFramework`, `GetCore`, `GetPlayer`, `GetPlayers`, `Server_Player_GetIdentifier`, `Server_Player_GetName`, `Server_Player_GetJob`, `Server_Player_GetGang`, `Server_Notify_Show`
* **Inventario y médico:** `Inventory_HasItem`, `Inventory_AddItem`, `Inventory_RemoveItem`, `Ambulance_Revive`
* **Red, seguridad y Discord:** `Network_TriggerClient`, `Network_TriggerLatentClient`, `Security_SanitizeString`, `Security_CheckRateLimit`, `Discord_Send`

## Comandos

`/showid`, `/carry`, `/piggyback`, `/takehostage`, `/testdisconnect`, `/giveveh <id|all> <model>` (QBCore `god`).
