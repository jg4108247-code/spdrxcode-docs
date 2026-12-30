---
description: "Requisitos, orden en server.cfg e instalación de code_bridge."
icon: download
---

# Instalación — `code_bridge`

## Orden en `server.cfg`

```cfg
ensure ox_lib
ensure qbx_core          # o qb-core / es_extended
ensure ox_inventory
ensure sleepless_interact
ensure code_bridge       # SIEMPRE antes de spdrx_appearance y spdrx_medico
```

Incluye `@code_bridge/import.lua` y `imports/ox_inventory/{shared,client,server}.lua`.
