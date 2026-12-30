---
description: "Client/server exports and callbacks for spdrx_safezones."
icon: code
---

# `spdrx_safezones` Exports & Events

## Client Exports

```lua
local inSafe = exports['spdrx_safezones']:IsInSafeZone()
local zones = exports['spdrx_safezones']:GetCurrentZones()
local noDriveBy = exports['spdrx_safezones']:IsDriveByBlocked()
exports['spdrx_safezones']:OpenPanel()
```

## Server Exports

```lua
local all = exports['spdrx_safezones']:GetZones()
local zone = exports['spdrx_safezones']:GetZone(id)
```

## Callbacks & Events

* **`lib.callback`:** `spdrx_safezones:getData`, `spdrx_safezones:saveZone`, `spdrx_safezones:deleteZone`
* **Client events:** `spdrx_safezones:open`, `spdrx_safezones:sync`
