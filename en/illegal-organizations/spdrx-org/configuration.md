---
description: "Configuration options and defaults for spdrx_org."
icon: sliders
---

# Configuration — `spdrx_org`

### Configuration Files

| File | Key options |
| :--- | :--- | 
| `config/main.lua` | `Config.Locale` (`"en"`), `Config.Debug` (`true` → set `false`), `Config.AdminPanelPlayers`, `Config.AdminCommandsPlayers`, `Config.GarageScript`, `Config.DirtyMoney.itemName`, `Config.Tablet.*`, `Config.AirDrop.*`, `Config.MoneyLaundry.*` |
| `config/server.lua` *(server-only)* | `SteamApiKey`, `DiscordWebHook`, `DiscordWebHookAdmin`, `EnableQBgangsIntegrations` |
| `config/turf.lua` | `DisableTurfZones`, `Rivalry.*`, `Graffiti.*`, `Racketeering.*`, `DrugSelling.*` |
| `config/raids.lua` | `allowedJobs` (`police`, min grade `2`), `raidCooldownPerJob`/`Gang` (`0.0167` test → `2` & `24` h), `raidDuration` (`30`) |
| `config/criminal_ops.lua` | `TacticalPing`, `BunkerSecurity`, `Workshop`, `Contracts`, `Diplomacy` |
| `config/graffiti.lua` | Blacklisted material hashes for graffiti placement |
| `config/clothing.lua` | Cloakroom and laundry outfit settings |
