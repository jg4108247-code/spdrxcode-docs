---
description: "Safe & general zones for Qbox with MySQL, FreeCam polygon creator, rules/exceptions, 26 sounds, and custom banners."
---

# `spdrx_safezones`

**Category:** Administration & Security · **Version:** `1.0.0` · **Author:** Spdrx Group  
**Framework:** `Qbox` (`qbx_core`) · **UI Language:** Spanish

{% hint style="success" %}
**Sections for this script:** [Exports & Events](exports.md)
{% endhint %}

{% hint style="warning" %}
The included `README.md` is outdated (mentions JSON-only and `/safezone`). The **actual code** uses **MySQL (`oxmysql`)** (with one-time migration from `data/zones.json`) and command **`/crearsafezone`**.
{% endhint %}

## Core Features

* **Admin panel (`/crearsafezone`):** map view, CRUD, smart teleport, GPS waypoint, active toggle, debug wireframe, and audit metadata.
* **Types & shapes:** `safe` (rules) or `general` (banner/sound only); `circle` (`1–2000m`) or `poly` (`3–100` pts) with `minZ`/`maxZ`.
* **Rules & exceptions:** `invincible`, `noWeapons` (`LocalPlayer.state.canUseWeapons = false`), `noDriveBy`, `noCollision`, `speedLimit` (`0–400 km/h`), `blockedControls`, and up to 20 exceptions by `job` or ACE `group`.
* **FreeCam polygon creator:** `WASD`, `Q`/`E`, `Shift`/`Alt`, LMB add, RMB undo, Wheel `maxZ`, Arrows `minZ`, `Enter` confirm, `Backspace` cancel.
* **Banners & audio:** 8 text segments, 8 positions, 9 fonts, 16 layouts, 36 finishes, and **26 `.wav` sounds**.

## Installation

```cfg
ensure oxmysql
ensure ox_lib
ensure qbx_core
ensure spdrx_safezones

add_ace resource.ox_lib command.add_ace allow
add_ace resource.ox_lib command.remove_ace allow
add_ace group.admin spdrx_safezones.admin allow
```

* **Database:** `spdrx_safezones` and `spdrx_safezones_logs` auto-create on startup.
* **Manifest note:** add `'ui/img/*.webp'` to `files` in `fxmanifest.lua` if the panel map image doesn't load in-game.
* **Blips:** currently forced to `enabled = false` in code.

## Configuration (`config.lua`)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.Command` | `string` | `'crearsafezone'` | Admin command |
| `Config.AdminGroup` | `string` | `'group.admin'` | Admin ACE group |
| `Config.CheckInterval` | `int` | `300` | Zone check interval (ms) |
| `Config.DebugDistance` | `float` | `400.0` | Wireframe debug distance |
| `Config.CameraSpeed` | `float` | `20.0` | FreeCam speed (m/s) |
