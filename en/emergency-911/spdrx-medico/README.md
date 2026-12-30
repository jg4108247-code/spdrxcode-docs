---
description: "Advanced medical system for Qbox, QBCore, and ESX featuring 2-stage death, bone injuries, custom stretcher, insurance, ECG monitor, and Admin Studio."
---

# `spdrx_medico`

**Category:** Emergency Services (911) · **Version:** `1.14.2` · **Author:** Spdrx Group  
**Frameworks:** `Qbox` `QBCore` `ESX` (via `code_bridge`) · **Locales:** `es`, `en`

{% hint style="success" %}
**Sections for this script:** [Items (16)](items.md) · [Exports & Events](exports.md)
{% endhint %}

## Core Features

* **2-stage death system (5 screen styles, default Type 4 Obsidian):**
  1. **Bleedout (`RespawnTimer`, 4 min):** live ECG wave, heartbeat, `[G]` EMS call, optional crawl.
  2. **Dead (`BleedoutTimer`, 14 min):** hospital/bed respawn (`Hold [E]`).
  * **Anti-combatlog** (`Config.AntiCombatLog`): restores critical state if a player disconnects while dead.
* **Bone & weapon injuries (`shared/injuries.lua`):** 9 anatomical zones, 4 categories (`shot`, `stabbed`, `beat`, `burned`), and 7 painkillers.
* **Live Admin Studio (`/medicoadmin`):** edit timers, death screen style, check-ins, beds, supplies, garage/heli, cloakroom, lockers, boss menu, and insurance plans. **Triple persistence:** MySQL (`spdrx_medico_settings`) + server KVP + `data/medicoadmin.json`.
* **EMS Boss Menu (`/bossmedico`):** society balance, custom ranks/salaries, granular permissions, shift/sales logs, and clinical records (up to 15 entries).
* **Medical Insurance (`/seguromedico`):** Basic (`$1,500`, 7d, `50%` discount) and VIP (`$3,500`, 14d, `85%` discount, `+35%` bed recovery speed).
* **ECG Monitor (`/monitormedico`):** live `<canvas>` ECG oscilloscope with Web Audio pulse tones and asystole alert.
* **Custom Stretcher (`spdrx_stretcher`):** pickup, drop, push, place/remove patients, attach to EMS vehicles (`Config.EmsVehicleOffsets`).
* **Optional `ox_lib` Radial Menu** (`Config.UseRadialMenu = false`) and **`txAdmin` heal integration**.

## Requirements & Installation

* **Required:** `oxmysql`, [`code_bridge`](../../free/code-bridge/README.md), `ox_lib`
* **Optional:** `ox_inventory`, `ox_target`, [`sleepless_interact`](../../free/sleepless-interact/README.md)

{% code title="server.cfg" %}
```cfg
ensure oxmysql
ensure ox_lib
ensure code_bridge
ensure spdrx_medico
```
{% endcode %}

1. **Database:** `spdrx_medico_settings` auto-creates on startup (manual option: `install/sql/spdrx_medico.sql`).
2. **Items & icons:** see **[Items (16)](items.md)**.
3. **Live settings:** edit `Config.EmsJobs` and `Config.EmsVehicleOffsets` in `config/config.lua`; locations and timers are managed live inside `/medicoadmin`.

## Key Configuration (`config/config.lua`)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.Language` | `string` | `'es'` | `'es'` or `'en'` |
| `Config.UIColor` | `string` | `'#AD1113'` | Accent color hex |
| `Config.DeathScreenType` | `int` | `4` | Style `1`–`5` (`4` = Obsidian) |
| `Config.LastStand` | `bool` | `true` | Enable 2-stage death |
| `Config.RespawnTimer` / `BleedoutTimer` | `int` | `240000` / `840000` | Stage 1 & Stage 2 durations (ms) |
| `Config.EmsJobs` | `table` | `{'ems'}` | Authorized EMS jobs |
| `Config.jobMenu` | `string` | `'F6'` | EMS menu keybind |
| `Config.UseRadialMenu` | `bool` | `false` | Enable `ox_lib` radial menu |
| `Config.BedInteractMode` | `string` | `'textui'` | `'textui'`, `'ox_target'`, `'sleepless_interact'` |
| `Config.policeCanTreat` | `table` | `enabled=true`, `{'police'}` | Allow police treatment |
| `Config.KnockoutFeature.enabled` | `bool` | `false` | Melee knockout |
| `Config.ReviveRewards` | `table` | `enabled=true`, `$1500–$4000` | EMS revive payout |
| `Config.AntiCombatLog.enabled` | `bool` | `true` | Restore dead state on reconnect |

## Commands & Keybinds

| Command | Key | Access | Description |
| :--- | :--- | :--- | :--- |
| `/medicoadmin` / `/adminmedico` | — | Admin | Live Admin Studio |
| `/bossmedico` / `/jefemedico` | — | EMS Boss | Boss Menu & clinical records |
| `/seguromedico` | — | Everyone | Medical insurance UI *(config comment says `/seguro`, actual command is `/seguromedico`)* |
| `/monitormedico` | — | EMS / Everyone | Toggle ECG monitor |
| `/emsJobMenu` | `F6` | EMS | EMS quick job menu |
| `/revive`, `/reviveall`, `/revivearea`, `/kill` | — | Admin | Framework commands (`server/customize.lua`) |
