---
description: "Requirements, server.cfg order, and installation for spdrx_org."
icon: download
---

# Installation — `spdrx_org`

## Dependencies

* **Required:** `ox_lib`, `oxmysql`, `PolyZone`
* **Supported adapters:** `ox_inventory`, `qb-inventory`, `qs-inventory`, `origen_inventory`, `codem-inventory`, `tgiann_inventory`, `jg-advancedgarages`, `illenium-appearance`, `rcore_clothing`, `sleepless_interact`, `drugs_creator`, `envi-trap-phone`, etc.

## `server.cfg` Order

```cfg
ensure ox_lib
ensure oxmysql
ensure PolyZone
ensure spdrx_org
```

## Database (Auto-SQL)

`server/database.lua` **auto-creates and migrates all 27 tables** on startup (manual option: `install/spdrx_org.sql`).

## Items & Icons

Register the **7 items** from [Items (7)](items.md) and copy PNGs from `spdrx_org/install/icons/` to your inventory.
