---
description: "Configuration options and defaults for spdrx_adminmenu."
icon: sliders
---

# Configuration — `spdrx_adminmenu`

### `config.lua`

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.Framework` / `Inventory` | `string` | `'auto'` | Auto-detected |
| `Config.Ranks` | `table[]` | 4 ranks | `superadmin` (4), `admin` (3), `mod` (2), `helper` (1) |
| `Config.Commands` | `table` | `admin` / `report` | Commands |
| `Config.Keys` | `table` | `F9`/`F2`/`F3`/`F4`/`F6` | Panel / Noclip / God / Invisible / Blips |
| `Config.MaxMoney` / `MaxItems` | `int` | `10000000` / `1000` | Per-action limits |
| `Config.WarnReadSeconds` | `int` | `6` | Mandatory read time |
| `Config.ReportCooldown` | `int` | `30` | Cooldown (s) per license |
| `Config.DefaultGarage` | `string` | `'pillboxgarage'` | Garage for `giveVehicle` |

### `server/config_server.lua` (server-only)

Per-category webhooks (empty by default) and `LogDays = 60`.
