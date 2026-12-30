---
description: "Solución de problemas y avisos técnicos de spdrx_medico."
icon: wrench
---

# Solución de problemas — `spdrx_medico`

* **Edito `config/config.lua` y no cambia nada:** `/medicoadmin` guarda la configuración en MySQL + KVP + JSON y **sobrescribe** el archivo `config/config.lua`. Edita tiempos y coordenadas desde el propio `/medicoadmin`.
* **`/seguro` no existe:** aunque un comentario en config menciona `/seguro`, el comando real es **`/seguromedico`**.
* **Trabajo EMS distinto a `ems`:** si tu servidor usa `ambulance`, actualiza `Config.EmsJobs`, `Config.EmsVehicleOffsets` y `Config.Locations.Pillbox.Vehicles`.
* **Icono faltante de `recoveredbullet`:** el ítem no incluye PNG en `install/images/` (puedes añadir uno propio).
* **Knockout (`resmon`):** mantén `Config.KnockoutFeature.enabled = false` si no lo necesitas para evitar su bucle `Wait(0)`.
