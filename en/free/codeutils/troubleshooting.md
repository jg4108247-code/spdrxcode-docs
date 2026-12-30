---
description: "Troubleshooting notes and fixes for codeutils."
icon: wrench
---

# Troubleshooting — `codeutils`

* **Security:** `Codeutils:server:revivePlayer` and `TakeHostage:*` lack server-side permission/distance validation.
* **Performance:** `cl_npc.lua`, `cl_carry.lua`, and `cl_takehostage.lua` run continuous `Wait(0)` loops.
