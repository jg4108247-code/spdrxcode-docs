---
description: "Requirements, server.cfg order, and installation for spdrx_appearance."
icon: download
---

# Installation — `spdrx_appearance`

## Dependencies

* `ox_lib`, `code_bridge`, `bl_sprites` (falls back to `textUI`)

## `server.cfg` Order

```cfg
ensure oxmysql
ensure ox_lib
ensure code_bridge
ensure bl_sprites
ensure spdrx_appearance
```

## Database

Import `appearance.sql` (auto-checked on startup): `appearance` and `outfits`.
