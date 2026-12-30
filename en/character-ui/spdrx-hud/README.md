---
description: "Dual HUD (clasico / g6) with speedometer, aircraft telemetry, /settings editor, automatic weapon icons, and 3D sprite markers."
---

# `spdrx_hud`

**Category:** Character, UI & Comms · **Version:** `3.0.2` · **Author:** Code  
**Frameworks:** `Qbox` `QBCore` `ESX` `Standalone` (via [`Codeutils`](../../free/codeutils/README.md)) · **Namespace:** `CodeHUD` / `Codehud`

{% hint style="success" %}
**Sections for this script:** [Exports & Events](exports.md)
{% endhint %}

## Core Features

* **Two UI styles:** `clasico` and `g6` (KVP `estilo_ui`).
* **Full telemetry:** health, armor, hunger, thirst, stamina, oxygen, nitro/engine, speedometer, aircraft telemetry (altitude, AGL, pitch, roll, heading, vSpeed, gear, rotor/tail), compass/streets, clock, ID, job, bank, radio, voice (`pma-voice` / `SaltyChat`), cinematic bars, and safe-zone indicator.
* **40+ weapon icons (`weapons/`):** auto-resolved by model, hash, or base weapon (`_mk2`).
* **3D marker sprites (`chapi_markers`):** types `2`, `20`, `21`, `23`–`30`.
* **Smart auto-hide:** hides during `spdrx_multi`, `jg-mechanic`, duels (`inDuel`), and `hideHud`.

## Installation

```cfg
ensure ox_lib
ensure Codeutils    # Required before spdrx_hud
ensure spdrx_hud
```

* **Commands:** `/settings`, `/hud`, `/map` (`/radar`), `/fixhud` (`/showhud`), `/fixminimapa` (`/fixmap`).
* **Locale note:** `en.json` currently contains Spanish text values.
