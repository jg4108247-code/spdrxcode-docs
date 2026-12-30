---
description: "Safe & general zone panel for Qbox with MySQL persistence, FreeCam polygon creator, rules/exceptions, 26 sounds, and custom banners."
---

# `spdrx_safezones`

**Author:** Spdrx Group · **Version:** `1.0.0` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Framework:** `qbx_core` (Qbox) · **UI Language:** Spanish

{% hint style="warning" %}
The included `README.md` is outdated (it mentions JSON-only storage and `/safezone`). The **actual code** uses **MySQL (`oxmysql`)** with one-time migration from `data/zones.json`, and the registered command is **`/crearsafezone`**.
{% endhint %}

## Core Features

* **Admin panel (`/crearsafezone`):** map view, zone list, create/edit/delete, smart teleport, GPS waypoint, active toggle, wireframe debug volume, and audit metadata (`createdBy`, `updatedBy`).
* **Zone types & shapes:** `safe` (enforces rules) or `general` (banner/sound/notifications only); `circle` (`1–2000m`) or `poly` (`3–100` points) with `minZ`/`maxZ` bounds. Overlapping `safe` zones combine rules and enforce the lowest non-zero speed limit.
* **Rules & exceptions:** `invincible`, `noWeapons` (sets `LocalPlayer.state.canUseWeapons = false` for `ox_inventory`), `noDriveBy`, `noCollision` (`40m`), `speedLimit` (`0–400 km/h`, excludes aircraft), and `blockedControls` (up to 30). Up to 20 exceptions per zone by `job` or ACE `group`.
* **World FreeCam polygon creator (`client/creator.lua`):** `WASD` move, `Q`/`E` height, `Shift` x4 / `Alt` x0.25, LMB add point, RMB undo, Wheel ceiling (`maxZ`), Up/Down floor (`minZ`), `Enter` confirm (≥3 pts), `Backspace` cancel.
* **Custom banners & audio:** up to 8 colored text segments, 8 positions, 9 fonts, 16 layouts, 36 finishes, 4 animations, and **26 `.wav` sounds** in `ui/sounds/` with volume control (`0–100`).

## Dependencies & Installation

* **Required:** `oxmysql`, `ox_lib`, `qbx_core`

```cfg
ensure oxmysql
ensure ox_lib
ensure qbx_core
ensure spdrx_safezones

add_ace resource.ox_lib command.add_ace allow
add_ace resource.ox_lib command.remove_ace allow
add_ace group.admin spdrx_safezones.admin allow
```

* **Database:** `spdrx_safezones` and `spdrx_safezones_logs` auto-create on startup (`sql/spdrx_safezones.sql` optional). One-time auto-migration imports `data/zones.json` if the table is empty.
* **Admin check accepts:** `spdrx_safezones.admin`, `adminpanel.superadmin`, `adminpanel.admin`, `command`, or `exports.spdrx_adminmenu:IsAdmin(source, 3)`.

## Configuration (`config.lua`)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.Command` | `string` | `'crearsafezone'` | Admin panel command |
| `Config.AdminGroup` | `string` | `'group.admin'` | ACE group granted `spdrx_safezones.admin` |
| `Config.CheckInterval` | `int` | `300` | Zone check interval (ms) |
| `Config.DebugDistance` | `float` | `400.0` | Debug volume draw distance |
| `Config.CameraSpeed` | `float` | `20.0` | FreeCam speed (m/s) |

## Exports

* **Client:** `IsInSafeZone()`, `GetCurrentZones()`, `IsDriveByBlocked()`, `OpenPanel()`.
* **Server:** `GetZones()`, `GetZone(id)`.

## Technical Notes

* **Panel map background:** `ui/img/map.webp` exists on disk but is **not listed in `files`** inside `fxmanifest.lua` — add `'ui/img/*.webp'` if the map image is missing in-game.
* **Map blips:** currently forced off (`enabled = false`) in both `server/main.lua` and `client/main.lua`.
