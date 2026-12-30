---
description: "Requisitos, orden en server.cfg e instalación de codeutils."
icon: download
---

# Instalación — `Codeutils`

{% hint style="success" %}
**Descarga directa:** [Descargar `Codeutils.zip` (`v1.1.0`)](https://github.com/jg4108247-code/spdrxcode-docs/releases/latest/download/Codeutils.zip) — descomprime la carpeta `Codeutils/` dentro de tu directorio `resources/`.
{% endhint %}

## Orden en `server.cfg`

```cfg
ensure ox_lib
ensure oxmysql      # necesario solo para /giveveh en QBCore
ensure Codeutils    # SIEMPRE antes de spdrx_hud
```

Webhooks opcionales en `server/discord-token.lua` (vacíos por defecto).
