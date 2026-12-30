---
description: "Exports de cliente, exports de servidor y eventos API internos de spdrx_org."
icon: code
---

# Exports y eventos de `spdrx_org`

## Exports de cliente

| Export | Retorno / Uso | Descripción |
| :--- | :--- | :--- |
| `openCrimeTablet()` / `openTablet()` | — | Abre la tablet (usado por `org_tablet` en `ox_inventory`) |
| `getPlayerOrganisation()` | `table \| false` | `{ id, label, color, entranceCoords }` |
| `playerGaragePermission(callback)` | — | Comprueba acceso al garaje |
| `openHandcuffsMenu()` | — | Abre menú de esposas/acciones |
| `useSpray()` | — | Inicia proyección de graffiti 3D |
| `useRemover()` | — | Inicia limpieza de graffiti enemigo |
| `isInTurfZone()` | `zone \| nil` | Zona turf actual |

## Exports de servidor

| Export | Retorno | Descripción |
| :--- | :--- | :--- |
| `getOrganisationsListforQb()` | `table` | Mapa de bandas compatible QB/Qbox (`['gang_' .. id]`) |
| `getPlayerOrganisationForQB(identifier)` | `table` | Objeto banda estilo QB |
| `getPlayerOrganisation(identifier)` | `table \| false` | `{ orgIndex, player, orgData }` |
| `getOrganisation(id)` | `table \| false` | Datos de la organización |
| `getOrganisationsList()` | `table` | Lista `{ { identifier, label }, ... }` |
| `getGaragesToCreate()` | `table` | Coordenadas y etiquetas de garajes |
| `checkPermissions(source, permission)` | `boolean` | Verifica permiso del miembro |
| `getPlayerTurfZone(source)` | `index \| nil` | Zona turf donde está el jugador |
| `isTurfZoneInRivalry(zoneIndex)` | `boolean` | Si la zona está en rivalidad comercial |
| `isPlayerTurfOwner(source, zoneIndex)` | `boolean` | Si la org del jugador controla la zona |
| `increaseZoneLoyality(...)` / `increaseSelected(...)` / `decreaseSelected(...)` | — | Modifica lealtad de territorio |
| `GetRealPlate(plate)` | `string` | Devuelve la matrícula real detrás de una matrícula falsa |

## Eventos API solo servidor (`AddEventHandler`)

```lua
TriggerEvent('spdrx_org:addOrganisationEXP', orgId, 150)
TriggerEvent('spdrx_org:addOrganisationMoney', orgId, 10000, 'balance')    -- o 'dirtymoney'
TriggerEvent('spdrx_org:removeOrganisationMoney', orgId, 5000, 'dirtymoney')
TriggerEvent('spdrx_org:addOrgMissionsDone', orgId, 1)
TriggerEvent('spdrx_org:addZonesCaptured', orgId, 1)
TriggerEvent('spdrx_org:drugSold', source, turfId, finalPrice)
```
