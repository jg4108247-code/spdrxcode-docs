---
description: "Solución de problemas y avisos técnicos de code_bridge."
icon: wrench
---

# Solución de problemas — `code_bridge`

* **Orden de parámetros:** `ChargeMoney(src, amount, account)` invierte los 2 últimos argumentos respecto a `RemoveMoney(src, account, amount)`.
* **Seguridad:** `code_bridge:server:cuxialRevive`, `wasabiV2Revive` y `revivePlayer` no verifican permisos EMS/admin en servidor.
