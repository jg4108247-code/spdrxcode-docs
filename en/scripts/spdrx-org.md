---
description: "Complete organization & gang system with tablet, turfs, 3D DUI graffiti, police raids, illegal workshop, contracts, diplomacy, bunker CCTV, and airdrops."
---

# `spdrx_org`

**Author:** Spdrx · **Version:** `2.2.0` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Frameworks:** `Qbox`, `QBCore`, `ESX` · **Locales:** `en`, `es` (`Config.Locale = "en"` default)

## Core Features (21 Modules)

* **Admin Panel (`/orgadmin`):** 3-step creation wizard (identity, door/garage/helipad coords, instanced interior or exterior `realCoords`), manages garages, illegal medics, vehicle catalog, upgrades, PVP zones, turfs, racketeering, season pass, and logs. Minimize with `RSHIFT`.
* **Boss Menu:** dashboard (level, EXP, clean/dirty balances, monthly charts), member management, up to `5` custom ranks with granular permissions (`bossmenu_access`, `garage_access`, `storage_access`, `blackmedic_access`, `moneylaundry_access`, `stash_<id>`), vehicle shop, and upgrades.
* **Tablet (`org_tablet` / `/orgtablet`):** cooperative missions (`config/missions/`), DarkChat, Season Pass (free/premium), Ranking, tactical Map, and Criminal Ops.
* **PVP & Turf Zones (`config/turf.lua`):** loyalty-based control (drug sales, racketeering, graffiti) and commercial rivalries (1h, `$5,000` dirty money, `+50%` drug bonus, `+250 EXP`).
* **3D DUI Graffiti (`config/graffiti.lua`):** paint org logos onto valid surfaces (`spray_can`), remove enemy graffiti (`spray_remover`), auto-cleans every `24h`.
* **Police Raids (`/startraid [gangId]`):** authorized jobs (`police`, grade ≥ 2), `30 min` raid duration, optional admin approval (`/approveraid`).
* **Racketeering & Money Laundry:** extortion points (`30 min` cooldown) and `boxville4` delivery runs (`$20,000` dirty/stop, `15%` fee).
* **Illegal Workshop & Chop Shop (`config/criminal_ops.lua`):** 2 bays (`La Mesa`, `Sandy Shores`), tablet-booked: **fake plates** (`$15,000` dirty, `60 min`, `GetRealPlate` export) and **step-by-step Chop Shop** via `sleepless_interact` (`$8,500–$18,500` dirty + `45 EXP`).
* **Contracts & Diplomacy:** escrowed anonymous contracts (`$5,000–$500,000`, `5%` fee), alliances (max 2 active), and wagered wars (`$25,000–$2,000,000`).
* **Bunker Security (CCTV & Alarm):** FreeCam-placed cameras (max `4`, `cctv_camera`, `$75,000`) with live night vision/zoom and perimeter alarm (`bunker_alarm`, `$60,000`).
* **Airdrops, Extra Stashes, Garages, Helipad, Cloakroom, Illegal Medic, Handcuffs (`F6`), and Tactical Ping (`/orgping`):** up to `10` extra custom stashes per org (`stash_<id>`), SQL garages with live 3D preview, comms cutting (`15 min`), and NPC revive medic.

## Dependencies & Installation

* **Required:** `ox_lib`, `oxmysql`, `PolyZone`
* **Adapters:** `ox_inventory`, `qb-inventory`, `old-qb-inventory`, `origen_inventory`, `qs-inventory`, `codem-inventory`, `tgiann_inventory`, `illenium-appearance`, `rcore_clothing`, `jg-advancedgarages`, `drugs_creator`, `envi-trap-phone`, `sleepless_interact`, etc.

```cfg
ensure ox_lib
ensure oxmysql
ensure PolyZone
ensure spdrx_org
```

1. **Database:** `server/database.lua` **auto-creates and migrates all 27 tables** on startup (manual option: `install/spdrx_org.sql`).
2. **Items & Icons (`install/items.txt`, `install/icons/*.png`):** register `org_tablet` (client export `spdrx_org.openCrimeTablet`), `rope`, `spray_can`, `spray_remover`, `dirty_money`, `cctv_camera`, `bunker_alarm` and copy the 7 PNG icons.
3. **Staff identifiers:** replace sample entries in `Config.AdminPanelPlayers` and `Config.AdminCommandsPlayers` in `config/main.lua`.
4. **Server secrets (`config/server.lua`):** configure `SteamApiKey`, `DiscordWebHook`, and `DiscordWebHookAdmin`.

{% hint style="warning" %}
**Production checklist:** set `Config.Debug = false`, verify `Config.Locale`, replace default admin identifiers, and raise `config/raids.lua` cooldowns from test value `0.0167` h to `2` / `24` hours.
{% endhint %}

## Commands, Exports & Server API Events

* **Admin commands:** `/orgadmin` (`RSHIFT` minimize), `/setorgjob`, `/addorgcar`, `/firemember`, `/resetgangstats`, `/startAirDrop`, `/approveraid`, `transferVehicles` (console only).
* **Player commands:** `/orgtablet`, `/interaccion` / `/rope` (`F6`), `/orgping`, `/startraid [gangId]`, `GRAVE` (`handsup`).
* **Client exports:** `openCrimeTablet`, `openTablet`, `playerGaragePermission`, `getPlayerOrganisation`, `openHandcuffsMenu`, `useRemover`, `useSpray`, `isInTurfZone`.
* **Server exports:** `getOrganisationsListforQb`, `getPlayerOrganisationForQB`, `getPlayerOrganisation`, `getOrganisation`, `getOrganisationsList`, `getGaragesToCreate`, `checkPermissions`, `getPlayerTurfZone`, `isTurfZoneInRivalry`, `isPlayerTurfOwner`, `increaseZoneLoyality`, `increaseSelected`, `decreaseSelected`, `GetRealPlate`.
* **Server-only `AddEventHandler` API:** `spdrx_org:addOrganisationEXP`, `spdrx_org:addOrganisationMoney`, `spdrx_org:removeOrganisationMoney`, `spdrx_org:addOrgMissionsDone`, `spdrx_org:addZonesCaptured`, `spdrx_org:drugSold`.
