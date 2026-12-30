---
description: "Tactical car audio (Chipeo) with 6-band EQ, persistent USB libraries, 19 mountable props, hydraulic walls, RGB LEDs, and 3D cabled Medusas."
---

# `spdrx_chipeo`

**Category:** Vehicles & Audio · **Version:** `1.0.0` · **Author:** Spdrx Group  
**Frameworks:** `Qbox` `QBCore` `ESX` `Standalone` · **Inventory:** `ox_inventory` · **Locales:** `es`, `en`

{% hint style="success" %}
**Sections for this script:** [Dependencies (`spdrx_chipeo_assets`)](dependencies.md) · [Items (28)](items.md) · [Exports & Events](exports.md)
{% endhint %}

## Core Features

* **Persistent vehicle console (`spdrx_chipeo`):** bound by license plate in MySQL.
* **YouTube & direct audio:** `.mp3`, `.ogg`, `.wav`, `.m4a`, `.aac`, `.flac`, `.opus`, `.webm` with full live DSP; optional `Config.AudioProxyUrl` enables Web Audio DSP for YouTube.
* **6-band Parametric EQ:** `60`, `170`, `350`, `1k`, `3.5k`, `10k Hz` (`-12` to `+12 dB`), 9 built-in presets + 5 user slots (`P1`–`P5`).
* **Bass Engine:** gain, LPF, slope (`12/24 dB`), subsonic, punch, boostFreq, warmth, phase (`0/180°`), modes, limiter, WaveShaper saturation, and FFT camera shake.
* **Spatial & cabin acoustics:** `32.0m` base (up to `75.0m` with rigs), window/door/trunk/convertible muffling, and distance lowpass/reverb.
* **Persistent USB libraries:** `spdrx_usb_128` (28 tracks), `spdrx_usb_512` (110 tracks), `spdrx_usb_1tb` (250 tracks).
* **19 mountable 3D props (max 8/vehicle):** FreeCam editor, **7 animated hydraulic walls**, **live TXD recoloring** (`spdrx_monaa2/3/4`), and **addressable RGB LED strips** (8 effects).
* **Medusas, La Chukiada & Neverita:** 3D Speakon cable to vehicle (`20m` max) and Neverita linked to a Medusa (`12m` max).
* **Vehicle Control Panel:** engine, lights, interior, neon, locks, hazards, doors, windows, and extras (`0–20`).

## Requirements & Installation

{% code title="server.cfg" %}
```cfg
ensure ox_lib
ensure oxmysql
ensure ox_inventory
ensure spdrx_chipeo_assets    # See Dependencies subpage
ensure spdrx_chipeo

add_ace group.admin spdrx.chipeo.admin allow
```
{% endcode %}

1. **Required asset pack:** see **[Dependencies (`spdrx_chipeo_assets`)](dependencies.md)**.
2. **Database:** all 3 tables auto-create on startup (`sql/install.sql` optional): `spdrx_chipeo_vehicles`, `spdrx_chipeo_usbs`, `spdrx_chipeo_tracks`.
3. **Items (28):** see **[Items (28)](items.md)**.

## Key Configuration (`shared/config.lua` & `server/sv_config.lua`)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.OpenKey` / `OpenCommand` | `string` | `'F4'` / `'chipeo'` | Console toggle keybind/command |
| `Config.MaxDistanceBase` / `WithProps` | `float` | `32.0` / `75.0` | Base & capped radius (m) |
| `Config.MaxPropsPerVehicle` | `int` | `8` | Max props per vehicle |
| `Config.MedusaMaxCableDistance` | `float` | `20.0` | Max Medusa → vehicle cable |
| `Config.MedusaInteract` | `string` | `'auto'` | `'auto'`, `'ox_target'`, `'sleepless_interact'`, `'textui'` |
| `Config.NeveraMaxCableDistance` | `float` | `12.0` | Max Neverita → Medusa cable |
| `Config.AudioProxyUrl` | `string` | `''` | Optional CORS proxy for YouTube DSP |
| `ServerConfig.AdminAce` | `string` | `'spdrx.chipeo.admin'` | Admin ACE for `/installchipeo` |

## Commands & Keybinds

* **`/chipeo` (`F4`)** — open console inside an installed vehicle.
* **`/installchipeo`** (admin) — free-install on current vehicle.
