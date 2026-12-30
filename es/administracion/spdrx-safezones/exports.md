---
description: "Exports de cliente/servidor y callbacks de spdrx_safezones."
icon: code
---

# Exports y eventos de `spdrx_safezones`

## Exports de cliente

```lua
local inSafe = exports['spdrx_safezones']:IsInSafeZone()
local zones = exports['spdrx_safezones']:GetCurrentZones()
local noDriveBy = exports['spdrx_safezones']:IsDriveByBlocked()
exports['spdrx_safezones']:OpenPanel()
```

## Exports de servidor

```lua
local all = exports['spdrx_safezones']:GetZones()
local zone = exports['spdrx_safezones']:GetZone(id)
```

## Callbacks y eventos

* **Callbacks `lib.callback`:** `spdrx_safezones:getData`, `spdrx_safezones:saveZone`, `spdrx_safezones:deleteZone`
* **Eventos cliente:** `spdrx_safezones:open`, `spdrx_safezones:sync`
