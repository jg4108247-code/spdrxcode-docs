---
description: "Configuration options and defaults for spdrx_chipeo."
icon: sliders
---

# Configuration — `spdrx_chipeo`

### `shared/config.lua`

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.Locale` | `string` | `'es'` | `'es'` or `'en'` |
| `Config.OpenKey` / `OpenCommand` | `string` | `'F4'` / `'chipeo'` | Keybind & command |
| `Config.MaxDistanceBase` / `WithProps` | `float` | `32.0` / `75.0` | Base & capped radius (m) |
| `Config.MaxPropsPerVehicle` | `int` | `8` | Max props per car |
| `Config.MedusaMaxCableDistance` | `float` | `20.0` | Max Medusa cable length |
| `Config.MedusaInteract` | `string` | `'auto'` | `'auto'`, `'ox_target'`, `'sleepless_interact'`, `'textui'` |
| `Config.NeveraMaxCableDistance` | `float` | `12.0` | Max Neverita cable length |
| `Config.AudioProxyUrl` | `string` | `''` | Optional CORS proxy for YouTube DSP |

### `server/sv_config.lua` (server-only)

`ServerConfig.Webhook` (empty), `ServerConfig.AdminAce = 'spdrx.chipeo.admin'`, and per-action `Cooldowns` (`450–2500ms`).
