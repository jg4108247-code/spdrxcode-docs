---
description: "Client exports, server exports, and server-only API events for spdrx_org."
icon: code
---

# `spdrx_org` Exports & Events

## Client Exports

| Export | Return | Description |
| :--- | :--- | :--- |
| `openCrimeTablet()` / `openTablet()` | — | Open tablet (used by `org_tablet` in `ox_inventory`) |
| `getPlayerOrganisation()` | `table \| false` | `{ id, label, color, entranceCoords }` |
| `playerGaragePermission(callback)` | — | Check garage access |
| `openHandcuffsMenu()` | — | Open handcuffs/actions menu |
| `useSpray()` | — | Start 3D graffiti placement |
| `useRemover()` | — | Start rival graffiti removal |
| `isInTurfZone()` | `zone \| nil` | Current turf zone |

## Server Exports

| Export | Return | Description |
| :--- | :--- | :--- |
| `getOrganisationsListforQb()` | `table` | QB/Qbox compatible gang map |
| `getPlayerOrganisationForQB(identifier)` | `table` | QB-style gang object |
| `getPlayerOrganisation(identifier)` | `table \| false` | `{ orgIndex, player, orgData }` |
| `getOrganisation(id)` | `table \| false` | Organization data |
| `getOrganisationsList()` | `table` | `{ { identifier, label }, ... }` |
| `getGaragesToCreate()` | `table` | Garage coords & labels |
| `checkPermissions(source, permission)` | `boolean` | Verify member permission |
| `getPlayerTurfZone(source)` | `index \| nil` | Player's current turf zone |
| `isTurfZoneInRivalry(zoneIndex)` | `boolean` | Whether zone is in commercial rivalry |
| `isPlayerTurfOwner(source, zoneIndex)` | `boolean` | Whether player's org owns the zone |
| `increaseZoneLoyality(...)` / `increaseSelected(...)` / `decreaseSelected(...)` | — | Modify turf loyalty |
| `GetRealPlate(plate)` | `string` | Real plate behind a fake plate |

## Server-Only API Events (`AddEventHandler`)

```lua
TriggerEvent('spdrx_org:addOrganisationEXP', orgId, 150)
TriggerEvent('spdrx_org:addOrganisationMoney', orgId, 10000, 'balance')    -- or 'dirtymoney'
TriggerEvent('spdrx_org:removeOrganisationMoney', orgId, 5000, 'dirtymoney')
TriggerEvent('spdrx_org:addOrgMissionsDone', orgId, 1)
TriggerEvent('spdrx_org:addZonesCaptured', orgId, 1)
TriggerEvent('spdrx_org:drugSold', source, turfId, finalPrice)
```
