---
description: Tactical car audio system (Chipeo) with 6-band parametric EQ, persistent USB libraries, 19 mountable props, hydraulic walls, RGB LEDs, and 3D cabled Medusas.
---

# `spdrx_chipeo`

**Author:** Spdrx Group · **Version:** `1.0.0` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Frameworks:** `Qbox`, `QBCore`, `ESX`, `standalone` · **Inventory:** `ox_inventory` · **Locales:** `es`, `en`

## Core Features

* **Installable vehicle audio console (`spdrx_chipeo`):** bound per vehicle license plate and persisted in MySQL.
* **Audio sources:** **YouTube URLs** (iframe) and **direct audio links** (`.mp3`, `.ogg`, `.wav`, `.m4a`, `.aac`, `.flac`, `.opus`, `.webm`). Optional `Config.AudioProxyUrl` enables full Web Audio DSP on YouTube; direct URLs always have live DSP.
* **6-band Parametric EQ:** `60`, `170`, `350`, `1k`, `3.5k`, `10k Hz` (`-12` to `+12 dB`), 9 built-in presets + 5 user slots (`P1`–`P5`).
* **Bass Engine:** gain, LPF, slope (`12/24 dB`), subsonic, punch, boostFreq, warmth, phase (`0/180°`), modes (`normal`/`deep`/`punch`/`competition`), limiter, WaveShaper analog saturation, and **FFT-driven camera bass shake**.
* **Spatial & cabin acoustics:** `32.0m` base radius (expands up to `75.0m` with mounted props), window/door/trunk/convertible muffling, and distance ambient lowpass/reverb.
* **Persistent USB sticks:** unique metadata IDs (`SPX-<tier>-<ts>-<rand>`): `spdrx_usb_128` (128 GB / 28 tracks), `spdrx_usb_512` (512 GB / 110 tracks), `spdrx_usb_1tb` (1 TB / 250 tracks).
* **19 mountable 3D props (max 8 per vehicle):** FreeCam editor, **7 animated hydraulic walls** (`spdrx_monaa4/3/2`, `spdrx_mona_verde/roja/plata/azul`), **live TXD recoloring** (`spdrx_monaa2/3/4`), and **addressable RGB LED strips** with 8 effects (`solid`, `rainbow`, `rainbow_sync`, `wave`, `breath`, `strobe`, `police`, `scanner`).
* **Portable Medusas, La Chukiada & Neverita:** placeable consoles (`spdrx_medusa_1/2/3`, `spdrx_la_chukiada`) linked by a **3D Speakon cable** to the vehicle (`20.0m` max) with public/private mode; `spdrx_nevera_chipeo` links to a placed Medusa (`12.0m` max).
* **Vehicle Control Panel:** engine, lights, highbeams, interior, neon, locks, hazards, doors, windows, and extras (`0–20`).

## Dependencies & Installation

* **Required:** `ox_lib`, `oxmysql`, `ox_inventory`, [`spdrx_chipeo_assets`](../dependencies/spdrx-chipeo-assets.md)

```cfg
ensure ox_lib
ensure oxmysql
ensure ox_inventory
ensure spdrx_chipeo_assets
ensure spdrx_chipeo

add_ace group.admin spdrx.chipeo.admin allow
```

1. **Database:** all 3 tables auto-create on startup (`sql/install.sql` optional): `spdrx_chipeo_vehicles`, `spdrx_chipeo_usbs`, `spdrx_chipeo_tracks`.
2. **Items (28 total):** use `install/items/ox_inventory.lua` (wires `useRadio`, `useUsb`, `useMedusa`, `useNevera`) and copy all 28 PNG icons from `install/images/` to `ox_inventory/web/images/`.
   *(Snippets for QB/QS/Codem/ESX are included, though `bridge/server.lua` only implements `ox_inventory`.)*

## Configuration

### `shared/config.lua`

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.Locale` | `string` | `'es'` | `'es'` or `'en'` |
| `Config.OpenKey` / `OpenCommand` | `string` | `'F4'` / `'chipeo'` | Console toggle keybind/command |
| `Config.MaxDistanceBase` / `WithProps` | `float` | `32.0` / `75.0` | Base and capped audio radius (m) |
| `Config.MaxPropsPerVehicle` | `int` | `8` | Max props per vehicle |
| `Config.PropOffsetLimit` | `float` | `3.5` | Max offset from vehicle center (m) |
| `Config.BassEffects.enabled` | `bool` | `true` | Camera shake & saturation |
| `Config.MedusaMaxCableDistance` | `float` | `20.0` | Max Medusa → vehicle cable (m) |
| `Config.MedusaInteract` | `string` | `'auto'` | `'auto'`, `'ox_target'`, `'sleepless_interact'`, `'textui'` |
| `Config.NeveraMaxCableDistance` | `float` | `12.0` | Max Neverita → Medusa cable (m) |
| `Config.AudioProxyUrl` | `string` | `''` | Optional CORS proxy for YouTube DSP |

### `server/sv_config.lua` (server-only)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `ServerConfig.Webhook` | `string` | `''` | Optional Discord webhook |
| `ServerConfig.AdminAce` | `string` | `'spdrx.chipeo.admin'` | Admin ACE permission |
| `ServerConfig.Cooldowns` | `table` | `450–2500ms` | Per-action rate limits |

## Commands, Exports & Garage Hook

* **`/chipeo` (`F4`)** — toggle console in an installed vehicle.
* **`/installchipeo`** (admin) — free-install Chipeo on current vehicle.
* **Server exports (`ox_inventory`):** `useRadio`, `useUsb`, `useMedusa`, `useNevera`.
* **Garage stop-audio hook:**

```lua
TriggerServerEvent('spdrx_chipeo:server:vehicleStored', plate)
```
