---
description: "Troubleshooting notes and fixes for spdrx_radio."
icon: wrench
---

# Troubleshooting — `spdrx_radio`

* **No channel restrictions:** `server/canales.lua` is unloaded in `fxmanifest.lua`.
* **Public `/test*` commands:** restrict/remove before production.
* **Legacy files:** `shared.lua`, `web/*`, `client/main.lua`, etc. are unused on disk.
