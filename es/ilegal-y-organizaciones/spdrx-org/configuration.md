---
description: "Opciones de configuración y valores por defecto de spdrx_org."
icon: sliders
---

# Configuración — `spdrx_org`

### Archivos de configuración

| Archivo | Opciones clave |
| :--- | :--- |
| `config/main.lua` | `Config.Locale` (`"en"`), `Config.Debug` (`true` → poner `false`), `Config.AdminPanelPlayers`, `Config.AdminCommandsPlayers`, `Config.GarageScript`, `Config.DirtyMoney.itemName`, `Config.Tablet.*`, `Config.AirDrop.*`, `Config.MoneyLaundry.*` |
| `config/server.lua` *(solo servidor)* | `SteamApiKey`, `DiscordWebHook`, `DiscordWebHookAdmin`, `EnableQBgangsIntegrations` |
| `config/turf.lua` | `DisableTurfZones`, `Rivalry.*`, `Graffiti.*`, `Racketeering.*`, `DrugSelling.*` |
| `config/raids.lua` | `allowedJobs` (`police`, min grade `2`), `raidCooldownPerJob`/`Gang` (`0.0167` prueba → `2` y `24` h), `raidDuration` (`30`) |
| `config/criminal_ops.lua` | `TacticalPing`, `BunkerSecurity`, `Workshop`, `Contracts`, `Diplomacy` |
| `config/graffiti.lua` | Lista negra de hashes de materiales donde no se puede pintar |
| `config/clothing.lua` | Ajustes de vestuario y uniforme de lavado |
