---
description: Dual HUD (clasico / g6) with speedometer, aircraft telemetry, /settings editor, automatic weapon icons, and 3D sprite markers.
---

# `spdrx_hud`

**Author:** Code · **Version:** `3.0.2` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Frameworks (via `Codeutils`):** `Qbox`, `QBCore`, `ESX`, `standalone` · **Internal Namespace:** `CodeHUD` / `Codehud`

## Core Features

* **Dual UI styles:** `clasico` and `g6` (saved in KVP `estilo_ui`).
* **Full telemetry:** health, armor, hunger, thirst, stamina, oxygen, engine/nitro, speedometer, aircraft telemetry (altitude, AGL, pitch, roll, heading, vSpeed, landing gear, rotor/tail health), compass/streets, clock, ID, job/grade, bank, radio, voice (`pma-voice` / `SaltyChat`), cinematic bars, and safe-zone indicator (`inSafeZone`).
* **Automatic weapon icons (`weapons/`):** ships 40+ PNGs and resolves icons dynamically by model, hash, or base weapon (`_mk2` → base) across `.png`, `.webp`, `.svg`, `.jpg`, `.jpeg`.
* **3D marker sprites (`client/markers.lua`):** streams TXD `chapi_markers` and draws bobbing sprites (`AddMarker` / `RemoveMarker`) for barber (`2`), clothes (`20`), garage (`21`), boss (`23`), shop (`24`), stash (`25`), bank (`26`), pvp (`27`), gym (`28`), mechanic (`29`), atm (`30`).
* **Smart auto-hide:** automatically hides during multicharacter (`spdrx_multi`, `um-ronin-multicharacter`), `jg-mechanic`, duels (`inDuel`), and `hideHud`/`isLoggedIn` statebags.
* **Needs & starvation damage (`server/core.lua`):** polls hunger/thirst every 5s across QB/QBX/ESX and fires `Codehud:starvationDamage` when `<= 0`.

## Dependencies & Installation

* **Required:** [`Codeutils`](../dependencies/codeutils.md)

```cfg
ensure ox_lib
ensure Codeutils
ensure spdrx_hud
```

* **Database / Items:** none required.
* **Locale note:** `en.json` currently contains **Spanish** text values.

## Configuration (`config.lua`)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.SettingsEnabled` | `bool` | `true` | Enables `/settings` editor |
| `Config.AutoHide.Multicharacter` | `bool` | `true` | Auto-hide during multicharacter |
| `Config.AutoHide.JgMechanic` | `bool` | `true` | Auto-hide inside `jg-mechanic` |
| `Config.Markers.Enabled` | `bool` | `true` | Enables `chapi_markers` TXD loader |
| `Config.Markers.Defaults` | `table` | `maxDistance=8.0`, `alpha=180` | Marker sprite dimensions/bobbing |

## Commands & Exports

* **Commands:** `/settings`, `/hud`, `/map` (`/radar`), `/fixhud` (`/showhud`), `/fixminimapa` (`/fixmap`).
* **Client exports:** `HideHud(reason)`, `ShowHud(reason)`, `SetHudHidden(reason, hidden)`, `IsHudHidden()`, `GetEstiloUI()`, `ToggleHud()`, `SendRadioNUI(payload)`, `AddMarker(id, markerType, x, y, z)`, `RemoveMarker(id)`, `IsMarkersReady()`.
* **Server export:** `GetPlayerNeeds(source)` → `{ hunger, thirst }`.
