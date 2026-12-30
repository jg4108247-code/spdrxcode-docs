---
description: "Complete organization & gang system with tablet, turfs, 3D DUI graffiti, illegal workshop, contracts, diplomacy, bunker CCTV, and airdrops."
---

# `spdrx_org`

**Category:** Illegal & Organizations · **Version:** `2.2.0` · **Author:** Spdrx  
**Frameworks:** `Qbox` `QBCore` `ESX` · **Locales:** `es`, `en` (default `"en"` in `config/main.lua`)

{% hint style="success" %}
**Sections for this script:** [Items (7)](items.md) · [Exports & Events](exports.md)
{% endhint %}

## Included Modules (21)

* **Admin Panel (`/orgadmin`):** 3-step creation wizard (identity/boss/color/graffiti, doors/garage/helipad, instanced or exterior interior). Minimize with `RSHIFT`.
* **Boss Menu:** dashboard (level, EXP, clean/dirty balances, charts), members, up to `5` custom ranks with granular permissions, vehicle shop, and upgrades.
* **Tablet (`org_tablet` / `/orgtablet`):** cooperative missions, DarkChat, Season Pass, Ranking, tactical Map, and Criminal Ops.
* **PVP & Turf Zones (`config/turf.lua`):** loyalty control (drugs, racketeering, graffiti) and commercial rivalries (1h, `$5,000` dirty, `+50%` drug bonus, `+250 EXP`).
* **3D DUI Graffiti (`config/graffiti.lua`):** `spray_can` & `spray_remover` (auto-clean every `24h`).
* **Police Raids (`/startraid [gangId]`):** police grade ≥ 2, `30 min`, optional admin approval (`/approveraid`).
* **Racketeering & Money Laundry:** extortion (`30 min` cooldown) and `boxville4` runs (`$20,000` dirty/stop, `15%` fee).
* **Illegal Workshop & Chop Shop (`config/criminal_ops.lua`):** 2 bays (`La Mesa`, `Sandy Shores`), tablet-booked: fake plates (`$15,000` dirty, `60 min`) and step-by-step Chop Shop via [`sleepless_interact`](../../free/sleepless-interact/README.md) (`$8,500–$18,500` dirty + `45 EXP`).
* **Contracts & Diplomacy:** escrowed contracts (`$5,000–$500,000`, `5%` fee), alliances (max 2), and wagered wars (`$25,000–$2,000,000`).
* **Bunker Security (CCTV & Alarm):** up to `4` FreeCam cameras (`cctv_camera`, `$75,000`) and perimeter alarm (`bunker_alarm`, `$60,000`).
* **Airdrops, Extra Stashes (max `10`), SQL Garages, Helipad, Cloakroom, Illegal Medic, Handcuffs (`F6`), and Tactical Ping (`/orgping`).**

## Requirements & Installation

{% code title="server.cfg" %}
```cfg
ensure ox_lib
ensure oxmysql
ensure PolyZone
ensure spdrx_org
```
{% endcode %}

1. **Database:** `server/database.lua` **auto-creates and migrates all 27 tables** on startup (manual option: `install/spdrx_org.sql`).
2. **Items & icons:** see **[Items (7)](items.md)** (`ox_inventory`, `QBCore/Qbox`, `ESX`).
3. **Staff & secrets:** replace sample IDs in `Config.AdminPanelPlayers` / `Config.AdminCommandsPlayers` and configure `config/server.lua`.

{% hint style="warning" %}
**Pre-production checklist:** set `Config.Debug = false`, check `Config.Locale`, replace default admin identifiers, and raise `config/raids.lua` cooldowns from `0.0167` h to `2` / `24` hours.
{% endhint %}

## Commands & Keybinds

| Command / Key | Access | Description |
| :--- | :--- | :--- |
| `/orgadmin` (`RSHIFT` minimize) | `AdminPanelPlayers` | Admin panel |
| `/setorgjob [id] [orgId] [rank]` | `AdminCommandsPlayers` | Assign member/boss |
| `/addorgcar [model] [orgId]` | `AdminCommandsPlayers` | Add org vehicle |
| `/firemember [id]`, `/resetgangstats` | `AdminCommandsPlayers` | Fire member / reset stats |
| `/startAirDrop` | Admin / Console | Spawn manual airdrop |
| `/approveraid [job] [gangId]` | Admin | Approve raid (`adminMode`) |
| `transferVehicles` | Console (`source == 0`) | Vehicle migration |
| `/orgtablet` | Members | Open tablet (`tabletASItem = false`) |
| `/interaccion` / `/rope` (`F6`) | Members | Handcuffs/actions menu |
| `/orgping` | Members | Tactical ping (`85m`, `45s`) |
| `/startraid [gangId]` | Police (grade ≥ 2) | Start raid |
| `GRAVE` | Everyone | Hands up (`handsup`) |
