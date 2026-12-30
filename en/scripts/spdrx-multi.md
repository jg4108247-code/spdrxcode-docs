---
description: Unified loading screen and multicharacter for Qbox (qbx_core) with fast prefetching, preset scenes, Discord role slots, and anti-exploit guards.
---

# `spdrx_multi`

**Author:** Spdrx (Qbox Edition) · **Version:** `5.2.0-qbox` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Framework:** `qbx_core` (Qbox) · **Replaces:** `qb-multicharacter`, `qbx_multicharacter` · **Locales (7):** `de`, `en`, `es`, `fr`, `pt`, `tr`, `zh`

## Core Features

* **Unified loading screen + handover:** `server/handover.lua` passes player name to `loading/js/config.js`; supports `youtube`, `video`, or `image` backgrounds, music (`Space` toggle), precaching, and seamless handoff to the `START` gate.
* **Character selection:** prefetches characters via `lib.callback` during loading; 5 preset scenes (`config/coords.lua`), posture (`side`/`front`), animations (`texting`, `idle3`, `smoke2`), FOV, FPS/blur/cinematic modes, primary vehicle showcase, server tenure badge, cash/bank, job, dead status, and playtime.
* **Extra slots & Discord role slots:** when `slots.discordRoles` (`config/extraslot.lua`) is populated, Discord API v10 lookup computes `defaultSlot + highestExtra` (bypassing `slots.list`).
* **Registration & validation:** validates name, calendar DOB (`DD-MM-YYYY`), gender, height (`120–230`), nationality, and backstory (max 300 chars).
* **Safe character deletion:** controlled by `deleteButtonForEveryone` or `slots.deleteCharacterAccess`; validates ownership, offline state, lock/cooldown, and deletes across existing tables in `config/tablelist.lua` inside a MySQL transaction.
* **Starter items (`config/starteritems.lua`):** supports `ox_inventory`, `um-idcard`, and `bl_idcard`.
* **Routing buckets & anti-exploit:** isolates selecting players in bucket `src + 1000`; kicks unauthorized `citizenid` loads/deletes or duplicate logins.
* **Auto-detected integrations:** `spdrx_appearance`, `illenium-appearance`, `fivem-appearance`, `rcore_clothing`, `qb-clothing`, `qbx_properties`, `ps-housing`, `um-spawn`, `okokSpawnSelector`, etc.

## Dependencies & Installation

* **Required:** `/server:7290`, `/onesync`, `ox_lib`, `oxmysql`, `qbx_core`
* Remove/disable competing `qbx_multicharacter` / `qb-multicharacter`.

```cfg
ensure ox_lib
ensure oxmysql
ensure qbx_core
ensure spdrx_multi

# Optional convars
setr spdrx:NewPlayerApartmentInsideStart "false"
set spdrx:DISCORD_GUILD_ID "YOUR_GUILD_ID"
set spdrx:DISCORD_BOT_TOKEN "YOUR_BOT_TOKEN"
```

* **Database:** no custom SQL required — uses standard Qbox tables.

## Configuration Overview

| File | Key options |
| :--- | :--- |
| `config/main.lua` | `lang='es'`, `defaultSlot=3`, `onlyLastLocationNoSpawnMenu=true`, `randomCoords=true`, `deleteButtonForEveryone=false`, `apartmentStart` (convar), `weatherAndTimeForce` (`CLEAR`, `22:30`), `logs` (`discord`/`ox`), `relog` (`command='relog'`, `cooldownSeconds=30`, `deadCheck=true`) |
| `config/coords.lua` | 5 preset scene/camera locations |
| `config/extraslot.lua` *(server-only)* | `slots.list`, `slots.discordRoles`, `slots.deleteCharacterAccess` |
| `config/register.lua` | `name`, `dob` (`1950–2007`), `height`, `backstory`, nationality list |
| `config/starteritems.lua` *(server-only)* | Starter items (`water` x1 default; supports `customExport`) |
| `config/tablelist.lua` | 15 cleanup tables on character deletion |
| `config/webhooks.lua` *(server-only)* | `playgame`, `logout`, `exploit`, `createcharacter`, `deletecharacter`, `tebex` (empty by default) |
| `loading/js/config.js` | Theme, welcome text, music, background, `discordCode` |

## Commands & Keybinds

* `/relog` (and `/logout`) — return to character selection (`deadCheck` & `30s` cooldown).
* `/getbucketCheck` (`group.admin`) — prints current routing bucket.
* `Space` (loading screen) — toggle music mute/play.

{% hint style="warning" %}
Keep `loadscreen_manual_shutdown 'yes'` intact in `fxmanifest.lua`; `spdrx_multi` manually shuts down the loading screen during its gate handoff.
{% endhint %}
