---
description: Sistema completo de organizaciones, bandas, territorios, tablet, graffitis DUI 3D, redadas, taller ilegal, contratos, diplomacia, cámaras CCTV y airdrops.
---

# `spdrx_org`

**Autor:** Spdrx · **Versión:** `2.2.0` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Frameworks:** `Qbox`, `QBCore`, `ESX` · **Locales:** `en`, `es` (por defecto `"en"` en `config/main.lua`)

## Características principales (21 módulos)

* **Panel Admin (`/orgadmin`):** asistente de 3 pasos para crear organizaciones (identidad, puertas/garaje/helipuerto, interior instanciado o real), gestionar garajes, médicos ilegales, catálogo de vehículos, mejoras, zonas PVP, turfs, racketeering, pase de temporada y logs. Minimizar con `RSHIFT`.
* **Boss Menu:** dashboard con nivel/EXP/saldo limpio y sucio, gráficas mensuales, gestión de miembros, hasta `5` rangos con permisos granulares (`bossmenu_access`, `garage_access`, `storage_access`, `blackmedic_access`, `moneylaundry_access`, `stash_<id>`), tienda de vehículos y mejoras.
* **Tablet (`org_tablet` / `/orgtablet`):** misiones cooperativas (`config/missions/`), DarkChat, Pase de temporada (free/premium), Ranking, Mapa táctico y Criminal Ops.
* **Zonas PVP y Turf Zones (`config/turf.lua`):** captura con lealtad (venta de drogas, racketeering y graffitis) y rivalidades comerciales (1h, `$5,000` dinero sucio, `+50%` bono drogas, `+250 EXP`).
* **Graffiti DUI 3D (`config/graffiti.lua`):** proyecta el logo sobre superficies válidas con `spray_can` y bórralo con `spray_remover` (autolimpieza cada `24h`).
* **Redadas policiales (`/startraid [gangId]`):** trabajos autorizados (`police` grado ≥ 2), duración `30 min`, modo de aprobación admin opcional (`/approveraid`).
* **Racketeering y Lavado de dinero:** extorsión periódica (`30 min` cooldown) y entregas de furgoneta (`boxville4`, `$20,000` sucio/parada, `15%` comisión).
* **Taller ilegal y desguace (`config/criminal_ops.lua`):** 2 bahías (`La Mesa`, `Sandy Shores`) con reserva desde tablet: **matrículas falsas** (`$15,000` sucio, `60 min`, export `GetRealPlate`) y **Chop Shop** paso a paso usando `sleepless_interact` (`$8,500–$18,500` sucio + `45 EXP`).
* **Contratos y Diplomacia:** contratos anónimos en escrow (`$5,000–$500,000`, `5%` comisión), alianzas (máx. 2 activas) y guerras con apuesta (`$25,000–$2,000,000`).
* **Seguridad del búnker (CCTV y alarma):** coloca hasta `4` cámaras FreeCam (`cctv_camera`, `$75,000`) con visión nocturna/zoom en vivo y alarma perimetral (`bunker_alarm`, `$60,000`).
* **Airdrops, Stashes extras, Garajes, Helipuerto, Vestuario, Médico ilegal, Esposas (`F6`) y Ping táctico (`/orgping`):** hasta `10` stashes extra por organización (`stash_<id>`), vehículos persistentes en SQL con preview 3D, corte de comunicaciones (`15 min`) y médico NPC revividor.

## Dependencias e integraciones

* **Obligatorias:** `ox_lib`, `oxmysql`, `PolyZone`
* **Inventarios:** `ox_inventory`, `qb-inventory`, `old-qb-inventory`, `origen_inventory`, `qs-inventory`, `codem-inventory`, `tgiann_inventory`, `none`
* **Ropa:** `skinchanger`, `illenium-appearance`, `fivem-appearance`, `17mov_CharacterSystem`, `rcore_clothing`, `crm-appearance`, `tgiann-clothing`, `0r-clothingv2`, `qs-appearance`, `none`
* **Garajes / Llaves / Fuel / Target:** interno SQL o `jg-advancedgarages`; amplia compatibilidad de llaves (`cuxial_garages`, `qbx_vehiclekeys`, `qb-vehiclekeys`, etc.), fuel (`ox_fuel`, `cdn-fuel`, `LegacyFuel`, etc.), `ox_target`/`qb-target` y `sleepless_interact`.
* **Venta de drogas:** `drugs_creator` (`jaksam_drugs`), `envi-trap-phone` (entre otros vía adapters).

## Instalación

```cfg
ensure ox_lib
ensure oxmysql
ensure PolyZone
ensure spdrx_org
```

1. **Base de datos:** `server/database.lua` **crea y migra automáticamente las 27 tablas** al iniciar (importación manual opcional: `install/spdrx_org.sql`).
2. **Ítems e iconos (`install/items.txt`, `install/icons/*.png`):** registra `org_tablet` (export cliente `spdrx_org.openCrimeTablet`), `rope`, `spray_can`, `spray_remover`, `dirty_money`, `cctv_camera`, `bunker_alarm` y copia sus 7 iconos PNG.
3. **Permisos staff:** reemplaza los identificadores de ejemplo en `Config.AdminPanelPlayers` y `Config.AdminCommandsPlayers` dentro de `config/main.lua`.
4. **Secretos servidor (`config/server.lua`):** configura `SteamApiKey`, `DiscordWebHook` y `DiscordWebHookAdmin`.

{% hint style="warning" %}
**Checklist de producción:** cambia `Config.Debug = true` a `false`, revisa `Config.Locale` (viene en `"en"`), reemplaza los identificadores admin de muestra y sube los cooldowns de `config/raids.lua` (`0.0167` h es valor de prueba → usa `2` y `24` horas en producción).
{% endhint %}

## Comandos y teclas

| Comando / Tecla | Acceso | Descripción |
| :--- | :--- | :--- |
| `/orgadmin` (`RSHIFT` minimiza) | `AdminPanelPlayers` | Panel de administración |
| `/setorgjob [id] [orgId] [rango]` | `AdminCommandsPlayers` | Asigna miembro/jefe |
| `/addorgcar [model] [orgId]` | `AdminCommandsPlayers` | Añade vehículo a una org |
| `/firemember [id]`, `/resetgangstats` | `AdminCommandsPlayers` | Expulsa miembro / reinicia stats |
| `/startAirDrop` | Admin / Consola | Lanza un airdrop manual |
| `/approveraid [job] [gangId]` | Admin | Aprueba redada (`adminMode`) |
| `transferVehicles` | Solo consola (`source == 0`) | Migración de vehículos |
| `/orgtablet` | Miembros | Abre tablet (si `tabletASItem = false`) |
| `/interaccion` / `/rope` (`F6`) | Miembros | Menú de esposas/acciones |
| `/orgping` | Miembros | Envía ping táctico (`85m`, `45s`) |
| `/startraid [gangId]` | Policía (grado ≥ 2) | Inicia redada |
| `GRAVE` | Todos | Levantar manos (`handsup`) |

## Exports y eventos públicos

### Cliente

`openCrimeTablet()`, `openTablet()`, `playerGaragePermission(cb)`, `getPlayerOrganisation()`, `openHandcuffsMenu()`, `useRemover()`, `useSpray()`, `isInTurfZone()`.

### Servidor

`getOrganisationsListforQb()`, `getPlayerOrganisationForQB(identifier)`, `getPlayerOrganisation(identifier)`, `getOrganisation(id)`, `getOrganisationsList()`, `getGaragesToCreate()`, `checkPermissions(source, permission)`, `getPlayerTurfZone(source)`, `isTurfZoneInRivalry(zoneIndex)`, `isPlayerTurfOwner(source, zoneIndex)`, `increaseZoneLoyality(...)`, `increaseSelected(...)`, `decreaseSelected(...)`, `GetRealPlate(plate)`.

### Eventos servidor (API interna `AddEventHandler`)

* `spdrx_org:addOrganisationEXP(orgId, amount)`
* `spdrx_org:addOrganisationMoney(orgId, amount, account)` (`"balance"` / `"dirtymoney"`)
* `spdrx_org:removeOrganisationMoney(orgId, amount, account)`
* `spdrx_org:addOrgMissionsDone(orgId, amount)`
* `spdrx_org:addZonesCaptured(orgId, amount)`
* `spdrx_org:drugSold(source, turfId, finalPrice)`
