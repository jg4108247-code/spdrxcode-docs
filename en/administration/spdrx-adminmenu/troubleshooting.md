---
description: "Troubleshooting notes and fixes for spdrx_adminmenu."
icon: wrench
---

# Troubleshooting — `spdrx_adminmenu`

* **Keybind collisions (`F2`/`F3`/`F6`):** rebind in **Settings → Keys**.
* **Spawned vehicles vanish:** check `sv_entityLockdown inactive`.
* **`ox_inventory` stash won't open:** only registered stashes work.
* **Qbox CK:** FKs delete `player_vehicles`; `adminpanel_ck` backs up only `players`.
* **Reports & staff chat:** in-memory only (cleared on restart).
