---
description: "Requirements, server.cfg order, and installation for spdrx_multi."
icon: download
---

# Installation — `spdrx_multi`

## Dependencies

* `/server:7290`, `/onesync`, `ox_lib`, `oxmysql`, `qbx_core`
* **Disable** `qbx_multicharacter` and `qb-multicharacter` (`provides`).

## `server.cfg` Order

```cfg
ensure ox_lib
ensure oxmysql
ensure qbx_core
ensure spdrx_multi

# Optional convars
setr spdrx:NewPlayerApartmentInsideStart "false"
set spdrx:DISCORD_GUILD_ID "YOUR_GUILD_ID"
set spdrx:DISCORD_BOT_TOKEN "YOUR_BOT_TOKEN"
```

No custom SQL required (uses standard Qbox tables).
