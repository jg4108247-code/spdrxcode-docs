---
description: "FiveM administration panel (ESX, QBCore, Qbox & standalone) with Duty Mode, reports, sanctions, RBAC roles, logs, and 11 action categories."
---

# `spdrx_adminmenu`

**Author:** Spdrx Group · **Version:** `1.0.0` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Frameworks:** `ESX`, `QBCore`, `Qbox`, `standalone` (auto-detected) · **UI Language:** Spanish

{% hint style="info" %}
The folder and resource name is `spdrx_adminmenu`, while internal SQL table names, event prefixes, and ACE permissions retain `adminpanel` (e.g. `adminpanel_bans`, `adminpanel.superadmin`).
{% endhint %}

## Core Features

* **Mandatory Duty Mode:** staff must clock on duty inside the panel to execute actions or keybind shortcuts; otherwise the panel remains read-only.
* **`Ctrl + K` command palette** and Web Audio API synthesized UI sounds (per-user volume).
* **11 action categories (`shared/actions.lua`):**
  1. **Staff Mode:** `noclip` (network-invisible via `adminNoclip` state bag, vehicle-compatible, speed control via `Z`/scroll/`+`/`-`/`PgUp`/`PgDn`), `invisible`, `god`, `semigod`, `names` (`250m`, talking indicator, HP/AP/dead), `blips`, `jump`, `ammo` (infinite ammo w/ `ox_inventory` metadata refill), `staffVehicle` (max mods), `coords` (`vec3`/`vec4`/`json`/`heading`), `giveStaff` (owner-only).
  2. **Assist:** `spectate` (OneSync-safe, `F9` silent screenshot capture, `Esc` exit), `revivePlayer`, `healPlayer`, `removeStressPlayer`, `reviveRadius`, `openClothes`, `reviveAll`, `removeStressAll`.
  3. **Travel:** `goto`, `bring`, `sendBack` (restores position & routing bucket), `bringMany`, `waypoint`, `gotoCoords`.
  4. **Discipline:** `warn` (locked on screen for `Config.WarnReadSeconds`), `freeze`, `kick`, `ban` (identifiers + hardware tokens; **IP intentionally excluded**), `clearInv`, `ck` (kicks, waits 6s for save, backs up row to `adminpanel_ck`, deletes character).
  5. **Deliver:** `giveJob`, `giveGang` (maps to `job`/`job2` on ESX), `givePlayerMoney` (`cash`/`bank`/`black`), `giveItem`, `giveVehicle` (`owned_vehicles`/`player_vehicles`), `vehicleKeys`, `changeModel`.
  6. **Storage:** `openInv`, `stash`, `trunk`, `glovebox`.
  7. **Garage:** `spawnVehicle`, `repair`, `refuel`, `maxMods`, `cleanVehicle`, `flip`, `changePlate` (updates DB & `ox_inventory:UpdateVehicle`).
  8. **City:** `announce`, `adsManager` (opens `spdrx_anuncios`), `restartNotice`, `time`, `weather` (15 types + `AUTO`), `blackout`, `clearChat`.
  9. **Cleanup:** `clearArea`, `delVehicles` (radius), `delEmpty` (map-wide).
  10. **My Character:** `heal`, `revive`, `removeStress`, `clothing` (`menu`/`random`/`restore`), `giveMoney`, `drunk`, `fire`, `pee`, `poop`.
  11. **Troll:** 36 prank actions (`trollSlap` through `trollFumble`).
* **Additional tabs:** Players (identifiers gated by `tab:identifiers`), Sanctions (bans/warns/unban), Reports (in-memory tickets with chunked image upload, claim/release/transfer/close, 1–5★ rating stored in `adminpanel_ratings`), Staff Chat (last 100 msgs in memory), categorized Logs (`staff`, `kills`, `connections`, `economy`, `reports`), and custom RBAC Roles (superadmin-only; `tab:roles` and `owner` actions cannot be delegated).

## Dependencies & Integrations

* **Required:** `oxmysql`, `/onesync`
* **Inventories:** `auto`, `ox_inventory`, `qs-inventory`, `ps-inventory`, `qb-inventory`, `framework`
* **Medical (auto-detected):** `spdrx_medico`, `wasabi_ambulance`, `ars_ambulancejob`, `qbx_medical`, `qb-ambulancejob`, `esx_ambulancejob` (+ `Config.CustomRevive`)
* **Vehicle keys:** `qbx_vehiclekeys`, `qb-vehiclekeys`, `Renewed-Vehiclekeys`, `wasabi_carlock`, `qs-vehiclekeys` (+ `Config.CustomKeys`)
* **Fuel:** `ox_fuel`, `LegacyFuel`, `cdn-fuel`, `ps-fuel`, `lj-fuel`, `qb-fuel`
* **Weather/Time:** `qb-weathersync`, `Renewed-Weathersync`
* **Other:** `screenshot-basic`, `spdrx_anuncios`

## Installation

1. Start `spdrx_adminmenu` after `oxmysql`, your framework, and your inventory:

```cfg
set onesync on
ensure oxmysql
ensure spdrx_adminmenu

# ACE Permissions
add_ace group.superadmin adminpanel.superadmin allow
add_principal identifier.license:YOUR_LICENSE group.superadmin
add_ace group.admin adminpanel.admin allow
add_ace group.mod adminpanel.mod allow
add_ace group.helper adminpanel.helper allow
```

2. **Database:** all 7 tables are **auto-created on startup** (no manual `.sql` file required):
   `adminpanel_bans`, `adminpanel_warns`, `adminpanel_logs` (auto-migrates `category`), `adminpanel_ratings`, `adminpanel_ck`, `adminpanel_roles`, `adminpanel_members`.
3. **Items:** none required.

## Configuration

### `config.lua` (shared/client)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.Framework` | `string` | `'auto'` | `'auto'`, `'esx'`, `'qb'`, `'qbx'`, `'standalone'` |
| `Config.Inventory` | `string` | `'auto'` | `'auto'`, `'ox_inventory'`, `'qb-inventory'`, `'ps-inventory'`, `'qs-inventory'`, `'framework'` |
| `Config.Ranks` | `table[]` | 4 ranks | `superadmin` (4), `admin` (3), `mod` (2), `helper` (1). Supports `aces`, `groups`, `discords` |
| `Config.ActionRank` | `table` | `{}` | Override minimum rank per action ID |
| `Config.ProtectStaff` | `bool` | `false` | Protects equal/higher staff from `protect = true` actions |
| `Config.TabRank` | `table` | See desc. | `players='helper'`, `sanctions='mod'`, `unban='admin'`, `reports='helper'`, `chat='helper'`, `logs='admin'`, `roles='superadmin'`, `identifiers='admin'` |
| `Config.Commands` | `table` | `{ panel='admin', report='report' }` | Commands for panel and report UI |
| `Config.Keys` | `table` | `F9`/`F2`/`F3`/`F4`/`F6` | Defaults (`panel='F9'`, `noclip='F2'`, `god='F3'`, `invisible='F4'`, `blips='F6'`), customizable per staff in KVP `adminpanel_keys` |
| `Config.StaffVehicle` / `Plate` | `string` | `'sultanrs'` / `'STAFF'` | Staff vehicle model and plate |
| `Config.MaxMoney` / `MaxItems` | `int` | `10000000` / `1000` | Per-action limits |
| `Config.DrunkSeconds` | `int` | `40` | Drunk effect duration |
| `Config.FeedInterval` | `int` | `500` | Feed broadcast interval (ms) |
| `Config.NamesDistance` | `float` | `250.0` | Max 3D name distance |
| `Config.WarnReadSeconds` | `int` | `6` | Mandatory warning display time |
| `Config.ReportCooldown` | `int` | `30` | Cooldown (s) per license |
| `Config.DefaultGarage` | `string` | `'pillboxgarage'` | Garage used by `giveVehicle` (QB/Qbox) |
| `Config.CustomRevive` / `CustomKeys` / `CustomClothing` | `fn` | returns `false` | Extension hooks |

### `server/config_server.lua` (server-only)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `ServerConfig.Webhook` | `string` | `''` (`YOUR_WEBHOOK_URL`) | Fallback Discord webhook URL |
| `ServerConfig.WebhookName` | `string` | `'Spdrx · Logs'` | Bot username |
| `ServerConfig.Webhooks` | `table` | empty | Per-category URLs: `ban`, `kick`, `warn`, `giveMoney`, `giveItem`, `report`, `kills`, `connections`, `rating`, `economy`, `staff` |
| `ServerConfig.BanFooter` | `string` | Spanish text | Footer displayed to banned players on deferral |
| `ServerConfig.LogDays` | `int` | `60` | DB log retention days (`0` = keep forever) |

## Commands & Keybinds

| Command | Default Key | Access | Description |
| :--- | :--- | :--- | :--- |
| `/admin` | `F9` | Staff | Opens admin panel |
| `/report` (alias `/reporte`) | — | Everyone | Opens report UI with screenshot upload |
| — | `F2` / `F3` / `F4` / `F6` | On-duty staff | Noclip / God / Invisible / Blips |
| — | `F9` / `Esc` (spectate) | On-duty staff | Silent screenshot / Exit spectate |
| — | `Ctrl + K` | Staff (panel open) | Quick command palette |

## Exports & RPC

### Server Export

```lua
local isStaff = exports['spdrx_adminmenu']:IsAdmin(source, 3) -- default minLevel = 3
```

### Network Architecture

All client→server actions route through a single rate-limited (**40 req / 2s**) event: `adminpanel:rpc` → replies via `adminpanel:rpcResult`.

## Troubleshooting

* **`F2`, `F3`, `F6` collide with other scripts:** rebind inside **Settings → Keys** or `Config.Keys`.
* **Spawned vehicles vanish:** ensure `sv_entityLockdown` is set to `inactive`.
* **`ox_inventory` stash won't open:** only already-registered stashes can be opened.
* **Qbox CK removes vehicles:** foreign keys cascade-delete `player_vehicles`; `adminpanel_ck` backs up only the `players` row.
* **Reports and staff chat clear on restart:** stored in RAM only (closed reports purge after 1 hour).
