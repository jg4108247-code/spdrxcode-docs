---
description: "FiveM admin panel (ESX, QBCore, Qbox & standalone) with Duty Mode, reports, sanctions, RBAC roles, logs, and 11 categories."
---

# `spdrx_adminmenu`

**Category:** Administration & Security · **Version:** `1.0.0` · **Author:** Spdrx Group  
**Frameworks:** `Qbox` `QBCore` `ESX` `Standalone` · **UI Language:** Spanish

{% hint style="success" %}
**Sections for this script:** [Exports & RPC](exports.md)
{% endhint %}

{% hint style="info" %}
The resource name is `spdrx_adminmenu`, while internal SQL tables, event prefixes, and ACE permissions retain `adminpanel` (e.g. `adminpanel_bans`, `adminpanel.superadmin`).
{% endhint %}

## Core Features

* **Mandatory Duty Mode** to execute actions/keybinds (off-duty is read-only).
* **`Ctrl + K` command palette** and Web Audio API synthesized UI sounds.
* **11 action categories (`shared/actions.lua`):** Staff Mode (`noclip`, `invisible`, `god`, `semigod`, `names`, `blips`, `jump`, `ammo`, `staffVehicle`, `coords`, `giveStaff`), Assist (`spectate`, `revive*`, `heal*`, `removeStress*`, `openClothes`), Travel (`goto`, `bring`, `sendBack`, `bringMany`, `waypoint`, `gotoCoords`), Discipline (`warn`, `freeze`, `kick`, `ban` without IP, `clearInv`, `ck`), Deliver (`giveJob`, `giveGang`, `givePlayerMoney`, `giveItem`, `giveVehicle`, `vehicleKeys`, `changeModel`), Storage (`openInv`, `stash`, `trunk`, `glovebox`), Garage (`spawnVehicle`, `repair`, `refuel`, `maxMods`, `cleanVehicle`, `flip`, `changePlate`), City (`announce`, `adsManager`, `restartNotice`, `time`, `weather`, `blackout`, `clearChat`), Cleanup, My Character, and Troll (36 pranks).
* **Extra tabs:** Players, Sanctions, Reports (with screenshots & 1–5★ rating in `adminpanel_ratings`), Staff Chat, categorized Logs, and custom RBAC Roles.

## Installation

```cfg
set onesync on
ensure oxmysql
ensure spdrx_adminmenu

add_ace group.superadmin adminpanel.superadmin allow
add_principal identifier.license:YOUR_LICENSE group.superadmin
add_ace group.admin adminpanel.admin allow
add_ace group.mod adminpanel.mod allow
add_ace group.helper adminpanel.helper allow
```

* **Database:** all 7 tables auto-create on startup (`adminpanel_bans`, `adminpanel_warns`, `adminpanel_logs`, `adminpanel_ratings`, `adminpanel_ck`, `adminpanel_roles`, `adminpanel_members`).
* **Webhooks:** configure `server/config_server.lua` (empty by default).

## Key Configuration (`config.lua`)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.Framework` / `Inventory` | `string` | `'auto'` | Auto-detection |
| `Config.Ranks` | `table[]` | 4 ranks | `superadmin` (4), `admin` (3), `mod` (2), `helper` (1) |
| `Config.Commands` | `table` | `admin` / `report` | Panel & report commands |
| `Config.Keys` | `table` | `F9`/`F2`/`F3`/`F4`/`F6` | Panel / Noclip / God / Invisible / Blips |
| `Config.MaxMoney` / `MaxItems` | `int` | `10000000` / `1000` | Per-action limits |
| `Config.WarnReadSeconds` | `int` | `6` | Mandatory warn lock time |
| `Config.ReportCooldown` | `int` | `30` | Cooldown (s) per license |
| `Config.DefaultGarage` | `string` | `'pillboxgarage'` | Garage for `giveVehicle` |
