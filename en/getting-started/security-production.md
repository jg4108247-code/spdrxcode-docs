---
description: Critical pre-production review covering webhooks, permissions, debug flags, and code-verified audit notes.
icon: shield-halved
---

# Security & Production Checklist

Review every item on this checklist before going live. All findings below were verified directly against the current source code.

{% hint style="danger" %}
**Immediate action — Webhooks & credentials:**
Never commit live Discord webhooks, bot tokens, or Steam API keys to public repositories. Replace any pre-populated URL before deployment.
{% endhint %}

## 1. Webhooks & Secrets

* **`spdrx_anuncios` (`config/sv_config.lua`):** this unlocked package contains a pre-populated Discord webhook URL. **Rotate or replace it with your own webhook before launching.**
* **`spdrx_org` (`config/server.lua`):** configure your own `SteamApiKey`, `DiscordWebHook`, and `DiscordWebHookAdmin`.
* **`spdrx_multi` (`config/webhooks.lua` & convars):** keep `spdrx:DISCORD_GUILD_ID` and `spdrx:DISCORD_BOT_TOKEN` strictly in `server.cfg` (never in `shared/` or `client/` files).
* **`spdrx_adminmenu` (`server/config_server.lua`):** configure per-category webhook URLs (all ship empty by default).
* **`spdrx_banking` (`core/server/sv_config.lua`), `spdrx_chipeo` (`server/sv_config.lua`), `spdrx_medico` (`config/logs.lua`):** keep webhooks strictly server-side.

## 2. Default Identifiers & Test Values

| Resource | File | What to review before production |
| :--- | :--- | :--- |
| `spdrx_org` | `config/main.lua` | Replace sample staff identifiers in `Config.AdminPanelPlayers` and `Config.AdminCommandsPlayers`. |
| `spdrx_org` | `config/main.lua` | Change `Config.Debug = true` to `false` and verify `Config.Locale` (`"es"` or `"en"`). |
| `spdrx_org` | `config/raids.lua` | `raidCooldownPerJob` and `raidCooldownPerGang` default to `0.0167` h (~1 min test value). Raise to `2` and `24` hours for production. |
| `spdrx_radio` | `client/*.lua` | Debug commands (`/testbot`, `/testoutline`, `/testnativeoutline`, `/outlinemode`, `/radiodebug`) have no ACE restriction. Restrict or remove them in production. |
| `spdrx_radio` | `fxmanifest.lua` | `server/canales.lua` is **not loaded**, meaning job-restricted radio channels are inactive in this build. |
| `spdrx_adminmenu` | `config.lua` | Check keybind collisions (`F2`, `F3`, `F6`) and `/admin` command conflicts. |
| `spdrx_safezones` | `fxmanifest.lua` | Add `'ui/img/*.webp'` to `files` if the panel map background doesn't load in-game (`ui/img/map.webp` exists on disk but is omitted from the manifest). |
| `spdrx_appearance` | `data/clothing_remove_config.lua` | Verify bare clothing IDs (`Pants = 195`, `Shoes = 321`) match your server's clothing pack. |

## 3. Server Events to Monitor (Client-Trust Audit)

* **`Codeutils`:** `Codeutils:server:revivePlayer` and `420utils:server:revivePlayer` execute revives without job/permission checks or cooldowns. `TakeHostage:*` does not validate distance or hostage ownership server-side.
* **`code_bridge`:** `code_bridge:server:cuxialRevive`, `code_bridge:wasabiV2Revive`, and `code_bridge:server:revivePlayer` allow client-triggered revives without EMS/admin permission checks.
* **`spdrx_org`:** the `getgangslist` command in `bridge/server/qbox.lua` has no `source == 0` or ACE check.
* **`spdrx_radio`:** in `server/sv_radio.lua`, `sendPing` accepts a client-supplied `clientChannel` fallback when the server channel is unset.

## 4. Performance (`resmon`)

* **`Codeutils`:** `client/cl_npc.lua`, `client/cl_carry.lua`, and `client/cl_takehostage.lua` run continuous `Wait(0)` loops.
* **`spdrx_chipeo_assets`:** streams ~**89.61 MB** (60 files). Ensure reliable CDN/download speeds for players.
* **`spdrx_medico`:** `Config.KnockoutFeature.enabled` ships as `false` (keep it off if you want to avoid its `Wait(0)` loop).
