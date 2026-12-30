---
description: "Opciones de configuración y valores por defecto de spdrx_chipeo."
icon: sliders
---

# Configuración — `spdrx_chipeo`

### `shared/config.lua`

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.Locale` | `string` | `'es'` | `'es'` o `'en'` |
| `Config.OpenKey` / `OpenCommand` | `string` | `'F4'` / `'chipeo'` | Tecla y comando |
| `Config.MaxDistanceBase` / `WithProps` | `float` | `32.0` / `75.0` | Radio base y máximo (m) |
| `Config.MaxPropsPerVehicle` | `int` | `8` | Tope de props por coche |
| `Config.MedusaMaxCableDistance` | `float` | `20.0` | Largo máximo cable Medusa |
| `Config.MedusaInteract` | `string` | `'auto'` | `'auto'`, `'ox_target'`, `'sleepless_interact'`, `'textui'` |
| `Config.NeveraMaxCableDistance` | `float` | `12.0` | Largo máximo cable Neverita |
| `Config.AudioProxyUrl` | `string` | `''` | Proxy CORS opcional para DSP en YouTube |

### `server/sv_config.lua` (solo servidor)

`ServerConfig.Webhook` (vacío), `ServerConfig.AdminAce = 'spdrx.chipeo.admin'` y `Cooldowns` por acción (`450–2500ms`).
