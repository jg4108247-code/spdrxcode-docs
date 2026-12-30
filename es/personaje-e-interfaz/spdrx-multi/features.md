---
description: "Guía de funciones y módulos de spdrx_multi."
icon: book-open
---

# Guía de funciones — `spdrx_multi`

* **Loading screen + Handover unificado:** fondo (`youtube`/`video`/`image`), música (`Space`), precarga y botón `START`.
* **Selector de personajes:** 5 escenas preset (`config/coords.lua`), postura (`side`/`front`), vehículo principal, antigüedad, dinero, trabajo y playtime.
* **Slots por roles de Discord:** consulta API v10 (`defaultSlot + mejorExtra`).
* **Registro y borrado seguro:** validación de nombre/DOB/altura/backstory y limpieza transaccional en 15 tablas.
* **Routing buckets y anti-exploit:** bucket `src + 1000` hasta login y `DropPlayer` ante accesos no autorizados.
