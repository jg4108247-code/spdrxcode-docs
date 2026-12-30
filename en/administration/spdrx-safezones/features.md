---
description: "Features guide and modules for spdrx_safezones."
icon: book-open
---

# Features guide — `spdrx_safezones`

* **Admin panel (`/crearsafezone`):** map view, CRUD, smart teleport, GPS waypoint, active toggle, debug wireframe, and audit log.
* **Types & shapes:** `safe` (rules) or `general` (banner/sound only); `circle` (`1–2000m`) or `poly` (`3–100` pts) with `minZ`/`maxZ`.
* **Rules & exceptions:** `invincible`, `noWeapons` (`LocalPlayer.state.canUseWeapons = false`), `noDriveBy`, `noCollision`, `speedLimit` (`0–400 km/h`), `blockedControls`, and up to 20 exceptions by `job` or ACE `group`.
* **Banners & audio:** 8 text segments, 8 positions, 9 fonts, 16 layouts, 36 finishes, and **26 `.wav` sounds**.
