---
description: Utilidades centralizadas multi-framework (Qbox, QBCore, ESX, standalone) con wrappers de jugador/inventario, DUI 3D, desconexión 3D, mundo y acciones RP.
---

# `Codeutils`

**Autor:** Code · **Versión:** `1.1.0` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Dependencia:** `ox_lib` · **Requerido por:** `spdrx_hud`

## Características principales

* **Wrappers multi-framework:** `qbx_core`, `qb-core`, `es_extended` y `standalone` (incluye shim `GetESX()` en cliente para servidores QB/Qbox).
* **Anti-StateBag Overflow:** detecta claves/valores `>= 131072` bytes (`reserved == 0`) y desconecta al atacante.
* **Indicador 3D de desconexión:** muestra texto 3D en el punto donde salió un jugador y opcionalmente envía un embed al webhook `disconnect`.
* **DUI 3D (`dui3d.lua`):** renderiza interfaces NUI locales en el mundo (`1920x1080`, `DrawSpritePoly`) con limpieza automática en `onResourceStop`.
* **Ajustes de mundo (`mundo.lua`):** silencia escenas de audio/radios/Vanilla Unicorn, desactiva cámara AFK, música de vuelo y casco automático de moto.
* **Utilidades gameplay:** `/carry`, `/piggyback` (`H` soltar), `/takehostage` (`G` soltar, `H` ejecutar), `/showid` (IDs 3D a `30m`), desactivar culatazos (`cl_cashasos`), sin daño por choque en coches (`cl_nodemage`), densidad NPC en 0 (`cl_npc`), tijeras doradas para muletas (`useTijerasDoradas`) y `/giveveh` (solo QBCore).

## Instalación

```cfg
ensure ox_lib
ensure oxmysql      # necesario si usas /giveveh en QBCore
ensure Codeutils    # SIEMPRE antes de spdrx_hud
```

* Webhooks opcionales en `server/discord-token.lua` (`default`, `disconnect`, `chat`, `admin` — vacíos por defecto).

## Configuración (`shared/config.lua`)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.Framework` | `string` | `'auto'` | `'auto'`, `'qbx'`, `'qb'`, `'esx'` |
| `Config.AntiStateBagOverflow` | `bool` | `true` | Protección anti-overflow de statebags |
| `Config.Disconnect.Radius` / `Timeout` | `float` / `int` | `70.0` / `60000` | Radio (m) y duración (ms) del texto 3D |
| `Config.Mundo.silenciarAmbiente` | `bool` | `true` | Silencia escenas y radios ambientales |
| `Config.Mundo.quitarCamaraReposo` | `bool` | `true` | Desactiva cámara AFK |
| `Config.Mundo.desactivarRadioVehiculo` | `bool` | `true` | Desactiva la radio del coche |
| `Config.Mundo.quitarCascoDeMoto` | `bool` | `true` | Desactiva casco automático en moto |

## Comandos

| Comando | Acceso | Descripción |
| :--- | :--- | :--- |
| `/showid` | Todos (keymapping sin tecla por defecto) | Muestra IDs 3D durante 5s (cooldown 10s) |
| `/carry` / `/piggyback` / `/takehostage` | Todos | Interacciones RP cercanas (`3.0m`) |
| `/testdisconnect` | Todos | Muestra un texto 3D de desconexión de prueba |
| `/giveveh <id\|all> <model>` | QBCore `god` | Inserta un vehículo en `player_vehicles` |

## Exports principales

* **Cliente:** `GetFramework`, `GetCore`, `GetESX`, `Player_GetData`, `Player_GetIdentifier`, `Player_GetName`, `Player_GetJob`, `Player_GetGang`, `Notify_Show`, `Ambulance_IsAvailable`, `Ambulance_IsPlayerDead`, `Ambulance_IsPlayerDown`, `Ambulance_IsPlayerLastStand`, `Ambulance_Revive`, `Ambulance_Heal`, `Crutch_IsActive`, `Crutch_Remove`, `useTijerasDoradas`, `Inventory_GetItemList`, `Inventory_SetDisabled`, `Inventory_Search`, `CreateSpritePoly3D`, `RemoveSpritePoly3D`, `GetSpritePolyDui`.
* **Servidor:** `GetFramework`, `GetCore`, `GetPlayer`, `GetPlayers`, `Inventory_HasItem`, `Inventory_AddItem`, `Inventory_RemoveItem`, `Ambulance_Revive`, `Network_TriggerClient`, `Network_TriggerLatentClient`, `Server_Notify_Show`, `Server_Player_GetIdentifier`, `Server_Player_GetName`, `Server_Player_GetJob`, `Server_Player_GetGang`, `Security_SanitizeString`, `Security_CheckRateLimit`, `Discord_Send`.

{% hint style="warning" %}
**Notas de seguridad y rendimiento:** `Codeutils:server:revivePlayer` y `TakeHostage:*` no validan permisos/distancia en servidor. Además, `cl_npc.lua`, `cl_carry.lua` y `cl_takehostage.lua` usan bucles `Wait(0)` continuos.
{% endhint %}
