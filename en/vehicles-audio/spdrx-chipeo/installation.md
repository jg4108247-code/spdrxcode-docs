---
description: "Requirements, server.cfg order, and installation for spdrx_chipeo."
icon: download
---

# Installation — `spdrx_chipeo`

## Dependencies

* **Required:** `ox_lib`, `oxmysql`, `ox_inventory`, [`spdrx_chipeo_assets`](dependencies.md)

## `server.cfg` Order

```cfg
ensure ox_lib
ensure oxmysql
ensure ox_inventory
ensure spdrx_chipeo_assets    # See Dependencies page
ensure spdrx_chipeo

add_ace group.admin spdrx.chipeo.admin allow
```

## Database & Items

* All 3 tables (`spdrx_chipeo_vehicles`, `spdrx_chipeo_usbs`, `spdrx_chipeo_tracks`) **auto-create on startup** (`sql/install.sql` optional).
* Register all **28 items** from [Items (28)](items.md) and copy all 28 PNG icons into `ox_inventory/web/images/`.
