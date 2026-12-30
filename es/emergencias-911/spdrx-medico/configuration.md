---
description: "Opciones de configuración y valores por defecto de spdrx_medico."
icon: sliders
---

# Configuración — `spdrx_medico`

### `config/config.lua`

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.Language` | `string` | `'es'` | `'es'` o `'en'` |
| `Config.UIColor` | `string` | `'#AD1113'` | Color principal de acento |
| `Config.DeathScreenType` | `int` | `4` | Estilo `1`–`5` (`4` = Obsidian) |
| `Config.LastStand` | `bool` | `true` | Muerte en 2 etapas |
| `Config.RespawnTimer` / `BleedoutTimer` | `int` | `240000` / `840000` | Duración Etapa 1 y 2 (ms) |
| `Config.EmsJobs` | `table` | `{'ems'}` | Trabajos EMS autorizados |
| `Config.jobMenu` | `string` | `'F6'` | Tecla menú EMS |
| `Config.UseRadialMenu` | `bool` | `false` | Activa radial `ox_lib` |
| `Config.BedInteractMode` | `string` | `'textui'` | `'textui'`, `'ox_target'`, `'sleepless_interact'` |
| `Config.policeCanTreat` | `table` | `enabled=true`, `{'police'}` | Permite curar a policías |
| `Config.KnockoutFeature.enabled` | `bool` | `false` | Knockout por golpes |
| `Config.ReviveRewards` | `table` | `enabled=true`, `$1500–$4000` | Recompensa EMS al revivir |
| `Config.AntiCombatLog.enabled` | `bool` | `true` | Restaura estado crítico al reconectar |

### `config/logs.lua` (solo servidor)

Define `SConfig.deathLogs.webhook` y `SConfig.reviveLogs.webhook` (vacíos por defecto — usa `YOUR_WEBHOOK_URL`).
