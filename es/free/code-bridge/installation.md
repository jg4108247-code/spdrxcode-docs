---
description: "Requisitos, orden en server.cfg e instalación de code_bridge."
icon: download
---

# Instalación — `code_bridge`

{% hint style="success" %}
**Descarga directa:** [Descargar `code_bridge.zip` (`v1.2.9`)](https://github.com/jg4108247-code/spdrxcode-docs/releases/latest/download/code_bridge.zip) — descomprime la carpeta `code_bridge/` dentro de tu directorio `resources/`.
{% endhint %}

## Orden en `server.cfg`

```cfg
ensure ox_lib
ensure qbx_core          # o qb-core / es_extended
ensure ox_inventory
ensure sleepless_interact
ensure code_bridge       # SIEMPRE antes de spdrx_appearance y spdrx_medico
```

Incluye `@code_bridge/import.lua` y `imports/ox_inventory/{shared,client,server}.lua`.
