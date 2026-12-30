---
description: "Requirements, server.cfg order, and installation for spdrx_medico."
icon: download
---

# Installation — `spdrx_medico`

## Dependencies

* **Required:** `oxmysql`, `ox_lib`, [`code_bridge`](../../free/code-bridge/README.md)
* **Optional:** `ox_inventory`, `ox_target`, [`sleepless_interact`](../../free/sleepless-interact/README.md)

## `server.cfg` Order

```cfg
ensure oxmysql
ensure ox_lib
ensure code_bridge
ensure spdrx_medico
```

## Database

The `spdrx_medico_settings` table is **auto-created** on startup when `oxmysql` is active. Manual import option: `install/sql/spdrx_medico.sql`.

## Items & Icons

Add all **16 items** from [Items (16)](items.md) and copy the **15 PNG icons** from `spdrx_medico/install/images/` into `ox_inventory/web/images/`.
