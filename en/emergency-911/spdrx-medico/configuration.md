---
description: "Configuration options and defaults for spdrx_medico."
icon: sliders
---

# Configuration — `spdrx_medico`

### `config/config.lua`

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.Language` | `string` | `'es'` | `'es'` or `'en'` |
| `Config.UIColor` | `string` | `'#AD1113'` | Primary accent hex |
| `Config.DeathScreenType` | `int` | `4` | Style `1`–`5` (`4` = Obsidian) |
| `Config.LastStand` | `bool` | `true` | Enable 2-stage death |
| `Config.RespawnTimer` / `BleedoutTimer` | `int` | `240000` / `840000` | Stage 1 & 2 duration (ms) |
| `Config.EmsJobs` | `table` | `{'ems'}` | Authorized EMS jobs |
| `Config.jobMenu` | `string` | `'F6'` | EMS menu keybind |
| `Config.UseRadialMenu` | `bool` | `false` | Enable `ox_lib` radial |
| `Config.BedInteractMode` | `string` | `'textui'` | `'textui'`, `'ox_target'`, `'sleepless_interact'` |
| `Config.policeCanTreat` | `table` | `enabled=true`, `{'police'}` | Allow police treatment |
| `Config.KnockoutFeature.enabled` | `bool` | `false` | Melee knockout |
| `Config.ReviveRewards` | `table` | `enabled=true`, `$1500–$4000` | EMS revive payout |
| `Config.AntiCombatLog.enabled` | `bool` | `true` | Restore dead state on reconnect |

### `config/logs.lua` (server-only)

Sets `SConfig.deathLogs.webhook` and `SConfig.reviveLogs.webhook` (empty by default — use `YOUR_WEBHOOK_URL`).
