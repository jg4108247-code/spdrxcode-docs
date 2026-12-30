---
description: "Troubleshooting notes and fixes for spdrx_org."
icon: wrench
---

# Troubleshooting — `spdrx_org`

* **Replace sample admin identifiers:** `Config.AdminPanelPlayers` and `Config.AdminCommandsPlayers` ship with pre-populated sample IDs.
* **Test defaults before launch:** set `Config.Debug = false` and raise `config/raids.lua` cooldowns from `0.0167` h (~1 min) to `2` / `24` hours.
* **`getgangslist` command:** registered in `bridge/server/qbox.lua` without ACE/console checks.
* **`getPlayerOrganisationForQB`:** returns `isboss = true` hardcoded for org members in `adapters/server/utils/exports.lua`.
