---
description: "Solución de problemas y avisos técnicos de spdrx_radio."
icon: wrench
---

# Solución de problemas — `spdrx_radio`

* **Sin restricción de canales:** `server/canales.lua` no está cargado en `fxmanifest.lua`.
* **Comandos `/test*` públicos:** desactívalos o protégelos antes de producción.
* **Archivos heredados:** `shared.lua`, `web/*`, `client/main.lua`, etc. están inactivos en disco.
