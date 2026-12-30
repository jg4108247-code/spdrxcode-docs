---
description: "Configuration options and defaults for spdrx_anuncios."
icon: sliders
---

# Configuration — `spdrx_anuncios`

### `config/config.lua`

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.Locale` | `string` | `'es'` | `'es'` or `'en'` |
| `Config.Framework` | `string` | `'auto'` | `'auto'`, `'esx'`, `'qbcore'`, `'qbox'`, `'standalone'` |
| `Config.AceAdmin` | `string` | `'anuncios.admin'` | Primary admin ACE |
| `Config.UsarAdminMenu` / `AdminMinLevel` | `bool` / `int` | `true` / `3` | Delegates to `spdrx_adminmenu` |
| `Config.Cooldown` / `CooldownGlobal` | `int` / `bool` | `30` / `true` | Cooldown (s) global or per job |
| `Config.MaxMensaje` / `MaxTitulo` | `int` | `180` / `28` | Max UTF-8 lengths |
| `Config.DuracionMin` / `DuracionMax` | `int` | `5` / `20` | Duration bounds (s) |
| `Config.HostsImagen` | `string[]` | FiveManage | Whitelisted HTTPS domains |

### `config/sv_config.lua` (server-only)

`Activado`, `Consola`, `Webhook` (`YOUR_WEBHOOK_URL`), `NombreBot`, `Avatar`, `Color`, `IncluirCambiosAdmin`.
