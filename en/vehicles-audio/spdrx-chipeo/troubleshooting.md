---
description: "Troubleshooting notes and fixes for spdrx_chipeo."
icon: wrench
---

# Troubleshooting — `spdrx_chipeo`

* **Hard `ox_inventory` backend:** `bridge/server.lua` only calls `exports.ox_inventory`.
* **YouTube lacks live DSP:** without `Config.AudioProxyUrl`, CEF CORS blocks Web Audio DSP on YouTube iframes; direct URLs get 100% real-time DSP.
* **Missing props:** start [`spdrx_chipeo_assets`](dependencies.md) **before** `spdrx_chipeo`.
* **Audio continues after storing vehicle:** trigger `TriggerServerEvent('spdrx_chipeo:server:vehicleStored', plate)` from your garage script.
