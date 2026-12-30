---
description: "Solución de problemas y avisos técnicos de codeutils."
icon: wrench
---

# Solución de problemas — `codeutils`

* **Seguridad:** `Codeutils:server:revivePlayer` y `TakeHostage:*` no validan permisos/distancia en servidor.
* **Rendimiento:** `cl_npc.lua`, `cl_carry.lua` y `cl_takehostage.lua` usan bucles `Wait(0)` continuos.
