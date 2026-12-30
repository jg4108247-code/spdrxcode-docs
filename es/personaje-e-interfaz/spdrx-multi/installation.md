---
description: "Requisitos, orden en server.cfg e instalación de spdrx_multi."
icon: download
---

# Instalación — `spdrx_multi`

## Dependencias

* `/server:7290`, `/onesync`, `ox_lib`, `oxmysql`, `qbx_core`
* **Desactiva** `qbx_multicharacter` y `qb-multicharacter` (`provides`).

## Orden en `server.cfg`

```cfg
ensure ox_lib
ensure oxmysql
ensure qbx_core
ensure spdrx_multi

# Convars opcionales
setr spdrx:NewPlayerApartmentInsideStart "false"
set spdrx:DISCORD_GUILD_ID "YOUR_GUILD_ID"
set spdrx:DISCORD_BOT_TOKEN "YOUR_BOT_TOKEN"
```

No requiere SQL propio (usa las tablas estándar de Qbox).
