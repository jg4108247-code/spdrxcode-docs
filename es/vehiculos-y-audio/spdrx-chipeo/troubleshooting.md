---
description: "Solución de problemas y avisos técnicos de spdrx_chipeo."
icon: wrench
---

# Solución de problemas — `spdrx_chipeo`

* **Solo `ox_inventory` nativo:** aunque trae snippets para otros inventarios, `bridge/server.lua` requiere `ox_inventory`.
* **YouTube sin EQ/bajos en vivo:** sin `Config.AudioProxyUrl`, CEF bloquea Web Audio DSP sobre iframes de YouTube; usa enlaces directos (`.mp3`/`.ogg`/`.wav`) para 100% DSP.
* **Modelos invisibles:** asegúrate de iniciar [`spdrx_chipeo_assets`](dependencias.md) **antes** de `spdrx_chipeo`.
* **Audio sigue sonando al guardar el coche:** dispara `TriggerServerEvent('spdrx_chipeo:server:vehicleStored', plate)` desde tu garaje.
