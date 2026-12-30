---
description: Tactical announcement studio with 22 customizable templates, sounds, job permissions, MySQL storage, and server export.
---

# `spdrx_anuncios`

**Author:** Spdrx Group · **Version:** `2.1.0` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Frameworks:** `ESX`, `QBCore`, `Qbox`, `standalone` · **Locales:** `es`, `en`

## Core Features

* **Visual template manager (`/crearanuncios`):** create, edit, delete, and live-preview reusable job or server announcement templates.
* **22 visual styles:** `clasico`, `moderno`, `lateral`, `cinta`, `compacto`, `minimal`, `neon`, `terminal`, `banner`, `tarjeta`, `contorno`, `noticia`, `ticket`, `alerta`, `cristal`, `diagonal`, `esquinas`, `degradado`, `burbuja`, `cyber`, `radio`, `movil`.
* **8 screen positions:** `sup-izq`, `sup-centro`, `sup-der`, `centro-izq`, `centro-der`, `inf-izq`, `inf-centro`, `inf-der` (respects `Config.AlturaMinimapa`).
* **10 entrance animations:** `deslizar`, `aparecer`, `zoom`, `rebote`, `voltear`, `expandir`, `caida`, `inclinado`, `rotar`, `destello`.
* **Full customization:** 4 logo animations, 3 logo layers, 8 fonts, 7 title effects, 8 background effects, color/opacity controls, and 15 built-in sound presets (plus custom files in `ui/sounds/`).
* **Job publisher (`/anuncio`):** filters templates by `trabajo` and minimum grade, displaying a live cooldown timer.
* **Player visibility toggle (`/veranuncios`):** persists hide/show preference locally in KVP (`ocultos`).
* **Image IP-leak protection:** whitelists only HTTPS URLs from `Config.HostsImagen` (`r2.fivemanage.com`, `fivemanage.com`).

## Dependencies & Installation

* **Required:** `oxmysql`, `ox_lib`
* **Optional:** `spdrx_adminmenu` (delegates admin checks via `IsAdmin(src, Config.AdminMinLevel)` when `Config.UsarAdminMenu = true`).

```cfg
ensure oxmysql
ensure ox_lib
ensure spdrx_anuncios

add_ace group.admin anuncios.admin allow
```

1. **Database:** import `sql/spdrx_anuncios.sql` (also auto-created on `MySQL.ready`, including column auto-migration and one-time KVP→SQL migration). Table: `spdrx_anuncios`.
2. **Items:** none required.
3. **Webhook:** open `config/sv_config.lua` and **replace the pre-populated webhook URL with your own** before launching.

{% hint style="danger" %}
**Security:** `config/sv_config.lua` in this unlocked package contains a live Discord webhook URL. Rotate or replace it with `YOUR_WEBHOOK_URL` before production use.
{% endhint %}

## Configuration

### `config/config.lua` (shared)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.Locale` | `string` | `'es'` | `'es'` or `'en'` |
| `Config.Framework` | `string` | `'auto'` | `'auto'`, `'esx'`, `'qbcore'`, `'qbox'`, `'standalone'` |
| `Config.ComandoGestor` | `string` | `'crearanuncios'` | Admin studio command |
| `Config.ComandoPublicar` | `string` | `'anuncio'` | Job publisher command |
| `Config.ComandoOcultar` | `string` | `'veranuncios'` | Player toggle command |
| `Config.AceAdmin` | `string` | `'anuncios.admin'` | Primary admin ACE |
| `Config.UsarAdminMenu` | `bool` | `true` | Delegates check to `spdrx_adminmenu:IsAdmin` |
| `Config.AdminMinLevel` | `int` | `3` | Minimum `spdrx_adminmenu` level (`1`–`4`) |
| `Config.Cooldown` | `int` | `30` | Cooldown seconds between announcements |
| `Config.CooldownGlobal` | `bool` | `true` | `true` = server-wide, `false` = per job |
| `Config.CooldownIgnorarAdmins` | `bool` | `false` | Allow admins to bypass cooldown |
| `Config.MaxMensaje` / `MaxTitulo` | `int` | `180` / `28` | Max UTF-8 lengths |
| `Config.DuracionMin` / `DuracionMax` | `int` | `5` / `20` | Duration bounds (seconds) |
| `Config.Sonido` | `bool` | `true` | Global audio master toggle |
| `Config.AlturaMinimapa` | `int` | `22` | `%` screen offset above minimap |
| `Config.HostsImagen` | `string[]` | FiveManage | `{'r2.fivemanage.com', 'fivemanage.com'}` |

### `config/sv_config.lua` (server-only)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `ServerConfig.Logs.Activado` | `bool` | `true` | Master logging switch |
| `ServerConfig.Logs.Consola` | `bool` | `true` | Print logs to console |
| `ServerConfig.Logs.Webhook` | `string` | `YOUR_WEBHOOK_URL` | Discord webhook URL *(replace)* |
| `ServerConfig.Logs.NombreBot` | `string` | `'Spdrx Anuncios'` | Bot username |
| `ServerConfig.Logs.IncluirCambiosAdmin` | `bool` | `true` | Log admin template CRUD actions |

## Commands

| Command | Access | Description |
| :--- | :--- | :--- |
| `/crearanuncios` | Admin | Open visual template studio |
| `/anuncio` | Authorized job / Admin | Open job announcement publisher |
| `/veranuncios` | Everyone | Hide/show announcements locally |
| `anuncios_reset` | Console only (`src == 0`) | Wipe `spdrx_anuncios` and re-import `Config.Anuncios` |

## Exports

### Client

```lua
exports['spdrx_anuncios']:AbrirGestor()
```

### Server

```lua
-- job: string ('' for global/server template), message: string, overrides?: table
local ok = exports['spdrx_anuncios']:Anunciar('police', 'Traffic checkpoint active at Legion.', {
    duracion = 10
})
```
