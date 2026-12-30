---
description: Advanced medical system featuring 2-stage death, bone injuries, custom stretcher, medical insurance, ECG monitor, boss menu, and live Admin Studio.
---

# `spdrx_medico`

**Author:** Spdrx Group · **Version:** `1.14.2` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Frameworks (via `code_bridge`):** `Qbox`, `QBCore`, `ESX` · **Locales:** `es`, `en`

## Core Features

* **2-Stage death system (5 screen styles, default Type 4 Obsidian):**
  1. **Bleedout (`RespawnTimer`, 4 min):** live ECG wave, heartbeat, `[G]` EMS call, optional crawl.
  2. **Dead (`BleedoutTimer`, 14 min):** hospital/bed respawn (`Hold [E]`).
  * Includes **anti-combatlog** (`Config.AntiCombatLog`) to restore critical state on reconnect.
* **Bone & weapon injuries (`shared/injuries.lua`):** 9 anatomical zones, 4 categories (`shot`/`tweezers`, `stabbed`/`suturekit`, `beat`/`icepack`, `burned`/`burncream`), and 7 painkillers (`morphine30/15`, `perc30/10/5`, `vic10/5`).
* **Live Admin Studio (`/medicoadmin` / `/adminmedico`):** edit timers, death screen style, check-ins, beds, supplies, garage/heli, cloakroom, lockers, boss menu, and insurance plans in real time. **Triple-layer persistence:** MySQL (`spdrx_medico_settings`) + server KVP + `data/medicoadmin.json`.
* **EMS Boss Menu & clinical records (`/bossmedico` / `/jefemedico`):** society balance, custom ranks/salaries, granular permissions, shift/sales logs, and patient charts (up to 15 entries).
* **Medical Insurance (`/seguromedico`):** Basic (`$1,500`, 7d, `50%` discount) and VIP (`$3,500`, 14d, `85%` discount, `+35%` bed recovery speed).
* **Vital Signs ECG Monitor (`/monitormedico`):** live `<canvas>` ECG with Web Audio pulse tones and asystole alarm.
* **Custom Stretcher (`spdrx_stretcher`):** pickup, drop, push, place/remove patients, and attach to EMS vehicles (`Config.EmsVehicleOffsets`).
* **Optional `ox_lib` Radial Menu** (`Config.UseRadialMenu = false` default) & **`txAdmin` heal integration**.

## Dependencies & Installation

* **Required:** `oxmysql`, [`code_bridge`](../dependencies/code-bridge.md), `ox_lib`
* **Optional:** `ox_inventory`, `ox_target`, `sleepless_interact`, `adminpanel_members` table.

```cfg
ensure oxmysql
ensure ox_lib
ensure code_bridge
ensure spdrx_medico
```

1. **Database:** `spdrx_medico_settings` auto-creates on startup (manual option: `install/sql/spdrx_medico.sql`).
2. **`ox_inventory` items:** add `install/ox_inventory_items.lua` (16 items including `recoveredbullet`) and copy the 15 PNG icons from `install/images/`. *(Note: `recoveredbullet` has no PNG icon.)*

## Key Configuration (`config/config.lua`)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.Language` | `string` | `'es'` | `'es'` or `'en'` |
| `Config.UIColor` | `string` | `'#AD1113'` | Primary accent hex |
| `Config.DeathScreenType` | `int` | `4` | Style 1–5 (`4` = Obsidian) |
| `Config.LastStand` | `bool` | `true` | Enable 2-stage death |
| `Config.RespawnTimer` / `BleedoutTimer` | `int` | `240000` / `840000` | Stage 1 & Stage 2 durations (ms) |
| `Config.EmsJobs` | `table` | `{'ems'}` | Authorized EMS jobs |
| `Config.jobMenu` | `string` | `'F6'` | EMS menu keybind |
| `Config.UseRadialMenu` | `bool` | `false` | Enable `ox_lib` radial menu |
| `Config.BedInteractMode` | `string` | `'textui'` | `'textui'`, `'ox_target'`, `'sleepless_interact'` |
| `Config.policeCanTreat` | `table` | `enabled=true`, `{'police'}` | Allow police treatment |
| `Config.KnockoutFeature.enabled` | `bool` | `false` | Melee knockout |
| `Config.ReviveRewards` | `table` | `enabled=true`, `$1500–$4000` | EMS revive payouts |
| `Config.AntiCombatLog.enabled` | `bool` | `true` | Anti-combatlog restore |

## Commands & Exports

* **Commands:** `/medicoadmin` (`/adminmedico`), `/bossmedico` (`/jefemedico`), `/seguromedico` *(note: config comment mentions `/seguro`, actual command is `/seguromedico`)*, `/monitormedico`, `/emsJobMenu` (`F6`), `/revive`, `/reviveall`, `/revivearea`, `/kill`.
* **Client exports:** `isPlayerDead`, `diagnosePlayer`, `reviveTarget`, `healTarget`, `useSedative`, `NearestVehicle`, `openOutfits`, `treatPatient`, `clearPlayerInjury`, `toggleStretcher`, `deleteStretcherFromVehicle`, `deleteAllStretchers`, `isPlayerUsingStretcher`.
* **Server exports:** `RevivePlayer(target, noAnim, adminSrc)`, `HealPlayer(target, full, quiet)`, `clearPlayerInjury(target)`, `diagnosePatient(target)`.

{% hint style="info" %}
Changes saved via **`/medicoadmin`** are stored in MySQL + KVP + JSON and **override** `config/config.lua` at runtime.
{% endhint %}
