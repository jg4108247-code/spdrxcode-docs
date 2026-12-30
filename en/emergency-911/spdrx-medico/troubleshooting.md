---
description: "Troubleshooting notes and fixes for spdrx_medico."
icon: wrench
---

# Troubleshooting — `spdrx_medico`

* **Edits to `config/config.lua` don't apply:** `/medicoadmin` persists live settings in MySQL + KVP + JSON and **overrides** `config/config.lua`. Edit timers and locations inside `/medicoadmin`.
* **`/seguro` doesn't work:** a config comment mentions `/seguro`, but the actual command is **`/seguromedico`**.
* **EMS job named `ambulance` instead of `ems`:** update `Config.EmsJobs`, `Config.EmsVehicleOffsets`, and `Config.Locations.Pillbox.Vehicles`.
* **Missing `recoveredbullet` icon:** no PNG ships in `install/images/`.
* **Knockout (`resmon`):** leave `Config.KnockoutFeature.enabled = false` to avoid its `Wait(0)` loop.
