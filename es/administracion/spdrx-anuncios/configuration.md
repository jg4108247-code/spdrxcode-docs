---
description: "Opciones de configuración y valores por defecto de spdrx_anuncios."
icon: sliders
---

# Configuración — `spdrx_anuncios`

### `config/config.lua`

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.Locale` | `string` | `'es'` | `'es'` o `'en'` |
| `Config.Framework` | `string` | `'auto'` | `'auto'`, `'esx'`, `'qbcore'`, `'qbox'`, `'standalone'` |
| `Config.AceAdmin` | `string` | `'anuncios.admin'` | ACE principal |
| `Config.UsarAdminMenu` / `AdminMinLevel` | `bool` / `int` | `true` / `3` | Delegación a `spdrx_adminmenu` |
| `Config.Cooldown` / `CooldownGlobal` | `int` / `bool` | `30` / `true` | Cooldown (s) global o por trabajo |
| `Config.MaxMensaje` / `MaxTitulo` | `int` | `180` / `28` | Longitudes máximas |
| `Config.DuracionMin` / `DuracionMax` | `int` | `5` / `20` | Límites de duración (s) |
| `Config.HostsImagen` | `string[]` | FiveManage | Dominios HTTPS permitidos |

### `config/sv_config.lua` (solo servidor)

`Activado`, `Consola`, `Webhook` (`YOUR_WEBHOOK_URL`), `NombreBot`, `Avatar`, `Color`, `IncluirCambiosAdmin`.
