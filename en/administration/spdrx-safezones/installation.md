---
description: "Requirements, server.cfg order, and installation for spdrx_safezones."
icon: download
---

# Installation — `spdrx_safezones`

## Dependencies

* `oxmysql`, `ox_lib`, `qbx_core`

## `server.cfg` Order

```cfg
ensure oxmysql
ensure ox_lib
ensure qbx_core
ensure spdrx_safezones

add_ace resource.ox_lib command.add_ace allow
add_ace resource.ox_lib command.remove_ace allow
add_ace group.admin spdrx_safezones.admin allow
```

## Database

Tables `spdrx_safezones` and `spdrx_safezones_logs` **auto-create** on startup (`sql/spdrx_safezones.sql` optional) and migrate `data/zones.json` once if empty.
