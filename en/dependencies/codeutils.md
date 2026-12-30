---
description: Centralized multi-framework utilities (Qbox, QBCore, ESX, standalone) with player/inventory wrappers, 3D DUI, 3D disconnects, world tweaks, and RP actions.
---

# `Codeutils`

**Author:** Code · **Version:** `1.1.0` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Dependency:** `ox_lib` · **Required by:** `spdrx_hud`

## Core Features

* **Multi-framework wrappers:** `qbx_core`, `qb-core`, `es_extended`, and `standalone` (includes a client-side `GetESX()` shim on QB/Qbox).
* **Anti-StateBag Overflow:** detects key/value strings `>= 131072` bytes (`reserved == 0`) and drops offending clients.
* **3D Disconnect Indicator:** renders 3D world text where a player disconnected and optionally posts a Discord embed (`disconnect` webhook).
* **3D DUI (`dui3d.lua`):** renders local NUI pages onto 3D quads (`1920x1080`, `DrawSpritePoly`), cleaned up on `onResourceStop`.
* **World tweaks (`mundo.lua`):** mutes ambient audio/radios/Vanilla Unicorn, disables AFK camera, flight music, and automatic motorcycle helmets.
* **Gameplay utilities:** `/carry`, `/piggyback` (`H` release), `/takehostage` (`G` release, `H` kill), `/showid` (3D IDs within `30m`), disables melee pistol-whip (`cl_cashasos`), disables vehicle collision damage (`cl_nodemage`), zeroes NPC density (`cl_npc`), golden scissors crutch removal (`useTijerasDoradas`), and `/giveveh` (QBCore only).

## Installation

```cfg
ensure ox_lib
ensure oxmysql      # required if using /giveveh on QBCore
ensure Codeutils    # ALWAYS before spdrx_hud
```

* Optional Discord webhooks live in `server/discord-token.lua` (`default`, `disconnect`, `chat`, `admin` — empty by default).

## Configuration (`shared/config.lua`)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.Framework` | `string` | `'auto'` | `'auto'`, `'qbx'`, `'qb'`, `'esx'` |
| `Config.AntiStateBagOverflow` | `bool` | `true` | Enable statebag overflow guard |
| `Config.Disconnect.Radius` / `Timeout` | `float` / `int` | `70.0` / `60000` | Draw radius (m) & lifetime (ms) |
| `Config.Mundo.silenciarAmbiente` | `bool` | `true` | Mute ambient scenes & radios |
| `Config.Mundo.quitarCamaraReposo` | `bool` | `true` | Disable idle/AFK camera |
| `Config.Mundo.desactivarRadioVehiculo` | `bool` | `true` | Disable vehicle radio |
| `Config.Mundo.quitarCascoDeMoto` | `bool` | `true` | Disable auto motorcycle helmet |

## Commands & Key Exports

* **Commands:** `/showid`, `/carry`, `/piggyback`, `/takehostage`, `/testdisconnect`, `/giveveh <id|all> <model>` (QBCore `god`).
* **Client exports:** `GetFramework`, `GetCore`, `GetESX`, `Player_GetData`, `Player_GetIdentifier`, `Player_GetName`, `Player_GetJob`, `Player_GetGang`, `Notify_Show`, `Ambulance_IsAvailable`, `Ambulance_IsPlayerDead`, `Ambulance_IsPlayerDown`, `Ambulance_IsPlayerLastStand`, `Ambulance_Revive`, `Ambulance_Heal`, `Crutch_IsActive`, `Crutch_Remove`, `useTijerasDoradas`, `Inventory_GetItemList`, `Inventory_SetDisabled`, `Inventory_Search`, `CreateSpritePoly3D`, `RemoveSpritePoly3D`, `GetSpritePolyDui`.
* **Server exports:** `GetFramework`, `GetCore`, `GetPlayer`, `GetPlayers`, `Inventory_HasItem`, `Inventory_AddItem`, `Inventory_RemoveItem`, `Ambulance_Revive`, `Network_TriggerClient`, `Network_TriggerLatentClient`, `Server_Notify_Show`, `Server_Player_GetIdentifier`, `Server_Player_GetName`, `Server_Player_GetJob`, `Server_Player_GetGang`, `Security_SanitizeString`, `Security_CheckRateLimit`, `Discord_Send`.

{% hint style="warning" %}
**Security & performance notes:** `Codeutils:server:revivePlayer` and `TakeHostage:*` do not validate permissions or distance server-side. `cl_npc.lua`, `cl_carry.lua`, and `cl_takehostage.lua` also run continuous `Wait(0)` loops.
{% endhint %}
