---
description: "Solución de problemas y avisos técnicos de spdrx_org."
icon: wrench
---

# Solución de problemas — `spdrx_org`

* **Reemplaza los identificadores de ejemplo:** `Config.AdminPanelPlayers` y `Config.AdminCommandsPlayers` vienen con licencias/IDs de muestra. Cámbialos por los de tu staff.
* **Valores de prueba en producción:** desactiva `Config.Debug = false` y sube los cooldowns de `config/raids.lua` de `0.0167` h (~1 min) a `2` y `24` horas.
* **Comando `getgangslist`:** existe en `bridge/server/qbox.lua` sin comprobación de permisos; tenlo presente si quieres restringirlo.
* **Export `getPlayerOrganisationForQB`:** devuelve `isboss = true` fijo para miembros en `adapters/server/utils/exports.lua`.
