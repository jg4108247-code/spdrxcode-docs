---
description: "Troubleshooting notes and fixes for spdrx_safezones."
icon: wrench
---

# Troubleshooting — `spdrx_safezones`

* **Outdated README:** claims JSON-only and `/safezone`; real code uses **MySQL + `/crearsafezone`**.
* **Missing map background:** `ui/img/map.webp` is missing from `files` in `fxmanifest.lua` (add `'ui/img/*.webp'`).
* **Blips:** forced `enabled = false` in code.
