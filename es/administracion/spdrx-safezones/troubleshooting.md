---
description: "Solución de problemas y avisos técnicos de spdrx_safezones."
icon: wrench
---

# Solución de problemas — `spdrx_safezones`

* **README antiguo:** menciona solo JSON y `/safezone`; el código real usa **MySQL + `/crearsafezone`**.
* **Mapa no carga:** `ui/img/map.webp` existe en disco pero falta en `files` de `fxmanifest.lua` (añade `'ui/img/*.webp'`).
* **Blips:** están forzados a `enabled = false` en `server/main.lua` y `client/main.lua`.
