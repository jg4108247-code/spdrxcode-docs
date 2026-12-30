---
description: "Requisitos, orden en server.cfg e instalación de codeutils."
icon: download
---

# Instalación — `Codeutils`

## Orden en `server.cfg`

```cfg
ensure ox_lib
ensure oxmysql      # necesario solo para /giveveh en QBCore
ensure Codeutils    # SIEMPRE antes de spdrx_hud
```

Webhooks opcionales en `server/discord-token.lua` (vacíos por defecto).
