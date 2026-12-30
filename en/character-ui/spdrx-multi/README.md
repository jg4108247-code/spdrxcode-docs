---
description: "Unified loading screen and multicharacter for Qbox (qbx_core) with fast prefetching, preset scenes, and Discord role slots."
---

# `spdrx_multi`

**Category:** Character, UI & Comms · **Version:** `5.2.0-qbox` · **Author:** Spdrx (Qbox Edition)  
**Framework:** `Qbox` (`qbx_core`) · **Replaces:** `qb-multicharacter`, `qbx_multicharacter` · **Locales (7):** `de`, `en`, `es`, `fr`, `pt`, `tr`, `zh`

{% hint style="success" %}
**Sections for this script:** [Config & Events](events.md)
{% endhint %}

## Core Features

* **Unified loading screen + handover:** background (`youtube`/`video`/`image`), music (`Space` toggle), precaching, and `START` gate.
* **Character selector:** prefetches during loading, 5 preset scenes (`config/coords.lua`), posture (`side`/`front`), primary vehicle showcase, tenure, cash/bank, job, and playtime.
* **Discord role slots:** when `slots.discordRoles` has entries, queries Discord API v10 (`defaultSlot + highestExtra`).
* **Registration & safe deletion:** validates name, DOB, height, and backstory; transactional deletion across `config/tablelist.lua`.
* **Routing buckets & anti-exploit:** isolates selecting players in bucket `src + 1000` and kicks unauthorized requests.

## Installation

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

* Disable `qbx_multicharacter` / `qb-multicharacter`. No custom SQL required.
* **Commands:** `/relog` (`/logout`), `/getbucketCheck` (`group.admin`), `Space` key on loading screen.

{% hint style="warning" %}
Keep `loadscreen_manual_shutdown 'yes'` intact in `fxmanifest.lua`.
{% endhint %}
