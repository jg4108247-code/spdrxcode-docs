---
description: "Opciones de configuración y valores por defecto de spdrx_adminmenu."
icon: sliders
---

# Configuración — `spdrx_adminmenu`

### `config.lua`

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.Framework` / `Inventory` | `string` | `'auto'` | Auto-detección |
| `Config.Ranks` | `table[]` | 4 rangos | `superadmin` (4), `admin` (3), `mod` (2), `helper` (1) |
| `Config.Commands` | `table` | `admin` / `report` | Comandos |
| `Config.Keys` | `table` | `F9`/`F2`/`F3`/`F4`/`F6` | Panel / Noclip / God / Invisible / Blips |
| `Config.MaxMoney` / `MaxItems` | `int` | `10000000` / `1000` | Límites por acción |
| `Config.WarnReadSeconds` | `int` | `6` | Tiempo mínimo de lectura |
| `Config.ReportCooldown` | `int` | `30` | Cooldown (s) por licencia |
| `Config.DefaultGarage` | `string` | `'pillboxgarage'` | Garaje para `giveVehicle` |

### `server/config_server.lua` (solo servidor)

Webhooks por categoría (`ban`, `kick`, `warn`, `giveMoney`, `giveItem`, `report`, `kills`, `connections`, `rating`, `economy`, `staff`) y `LogDays = 60`.
