---
description: Panel de administración para FiveM (ESX, QBCore, Qbox y standalone) con Duty Mode, reportes, sanciones, roles RBAC, logs y 11 categorías de acciones.
---

# `spdrx_adminmenu`

**Autor:** Spdrx Group · **Versión:** `1.0.0` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Frameworks:** `ESX`, `QBCore`, `Qbox`, `standalone` (detección automática) · **Idioma UI:** Español

{% hint style="info" %}
El nombre de la carpeta y del recurso es `spdrx_adminmenu`, aunque los prefijos internos de tablas SQL, eventos y permisos ACE conservan `adminpanel` (por ejemplo `adminpanel_bans`, `adminpanel.superadmin`).
{% endhint %}

## Características principales

* **Duty Mode obligatorio:** el staff debe activar el servicio dentro del panel para ejecutar acciones o atajos de teclado; fuera de duty el panel permanece en modo solo lectura.
* **Paleta de comandos `Ctrl + K`** y sonidos UI sintetizados con Web Audio API (volumen ajustable por usuario).
* **11 categorías de herramientas (`shared/actions.lua`):**
  1. **Modo staff:** `noclip` (invisible en red vía state bag `adminNoclip`, compatible con vehículos, control de velocidad con `Z`/rueda/`+`/`-`/`PgUp`/`PgDn`), `invisible`, `god`, `semigod`, `names` (`250m`, indicador de voz, HP/AP/muerto), `blips`, `jump`, `ammo` (munición infinita con recarga de metadata en `ox_inventory`), `staffVehicle` (full mods), `coords` (`vec3`/`vec4`/`json`/`heading`), `giveStaff` (solo owner).
  2. **Asistencia:** `spectate` (OneSync-safe, captura silenciosa con `F9`, salir con `Esc`), `revivePlayer`, `healPlayer`, `removeStressPlayer`, `reviveRadius`, `openClothes`, `reviveAll`, `removeStressAll`.
  3. **Viajes:** `goto`, `bring`, `sendBack` (restaura posición y routing bucket), `bringMany`, `waypoint`, `gotoCoords`.
  4. **Disciplina:** `warn` (bloqueado en pantalla durante `Config.WarnReadSeconds`), `freeze`, `kick`, `ban` (por identificadores y hardware tokens; **no banea IP**), `clearInv`, `ck` (expulsa, espera 6s de guardado, respalda fila en `adminpanel_ck` y elimina el personaje).
  5. **Entregas:** `giveJob`, `giveGang` (en ESX mapea a `job`/`job2`), `givePlayerMoney` (`cash`/`bank`/`black`), `giveItem`, `giveVehicle` (`owned_vehicles`/`player_vehicles`), `vehicleKeys`, `changeModel`.
  6. **Almacenes:** `openInv`, `stash`, `trunk`, `glovebox`.
  7. **Taller:** `spawnVehicle`, `repair`, `refuel`, `maxMods`, `cleanVehicle`, `flip`, `changePlate` (actualiza BD y `ox_inventory:UpdateVehicle`).
  8. **Ciudad:** `announce`, `adsManager` (abre `spdrx_anuncios`), `restartNotice`, `time`, `weather` (15 climas + `AUTO`), `blackout`, `clearChat`.
  9. **Limpieza:** `clearArea`, `delVehicles` (radio), `delEmpty` (todo el mapa).
  10. **Mi personaje:** `heal`, `revive`, `removeStress`, `clothing` (`menu`/`random`/`restore`), `giveMoney`, `drunk`, `fire`, `pee`, `poop`.
  11. **Troll:** 36 acciones de broma (`trollSlap`, `trollLaunch`, `trollRagdoll`, `trollSpin`, `trollDrunk`, `trollBlind`, `trollScare`, `trollReverse`, `trollSlowmo`, `trollFart`, `trollPee`, `trollPoop`, `trollFire`, `trollStrip`, `trollBrake`, `trollClone`, `trollUFO`, `trollQuake`, `trollDance`, `trollBalloon`, `trollChicken`, `trollFlashbang`, `trollSlippery`, `trollCrazyCar`, `trollBeep`, `trollBunny`, `trollMirrorCam`, `trollFakeBan`, `trollCough`, `trollCement`, `trollMonkey`, `trollNeonCar`, `trollShrink`, `trollTase`, `trollBees`, `trollFumble`).
* **Pestañas adicionales:** Jugadores (identificadores restringidos por `tab:identifiers`), Sanciones (bans/warns/unban), Reportes (tickets en memoria con imágenes en chunks, reclamar/liberar/transferir/cerrar y valoración 1–5★ guardada en `adminpanel_ratings`), Chat Staff (últimos 100 mensajes en memoria), Logs categorizados (`staff`, `kills`, `connections`, `economy`, `reports`) y Roles RBAC personalizados (solo superadmin; `tab:roles` y acciones `owner` no son delegables).

## Dependencias e integraciones

* **Obligatorias:** `oxmysql`, `/onesync`
* **Inventarios:** `auto`, `ox_inventory`, `qs-inventory`, `ps-inventory`, `qb-inventory`, `framework`
* **Médico (auto-detect):** `spdrx_medico`, `wasabi_ambulance`, `ars_ambulancejob`, `qbx_medical`, `qb-ambulancejob`, `esx_ambulancejob` (+ `Config.CustomRevive`)
* **Llaves de vehículo:** `qbx_vehiclekeys`, `qb-vehiclekeys`, `Renewed-Vehiclekeys`, `wasabi_carlock`, `qs-vehiclekeys` (+ `Config.CustomKeys`)
* **Combustible:** `ox_fuel`, `LegacyFuel`, `cdn-fuel`, `ps-fuel`, `lj-fuel`, `qb-fuel`
* **Clima/Hora:** `qb-weathersync`, `Renewed-Weathersync`
* **Otras:** `screenshot-basic` (capturas en reportes y spectate silencioso), `spdrx_anuncios`

## Instalación

1. Asegúrate de iniciar `spdrx_adminmenu` después de `oxmysql`, tu framework y tu inventario:

```cfg
set onesync on
ensure oxmysql
ensure spdrx_adminmenu

# Permisos ACE
add_ace group.superadmin adminpanel.superadmin allow
add_principal identifier.license:TU_LICENCIA group.superadmin
add_ace group.admin adminpanel.admin allow
add_ace group.mod adminpanel.mod allow
add_ace group.helper adminpanel.helper allow
```

2. **Base de datos:** las 7 tablas se crean **automáticamente al iniciar** (no requiere archivo `.sql` manual):
   `adminpanel_bans`, `adminpanel_warns`, `adminpanel_logs` (auto-migra columna `category`), `adminpanel_ratings`, `adminpanel_ck`, `adminpanel_roles`, `adminpanel_members`.
3. **Ítems:** ninguno requerido.

## Configuración

### `config.lua` (compartido/cliente)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.Framework` | `string` | `'auto'` | `'auto'`, `'esx'`, `'qb'`, `'qbx'`, `'standalone'` |
| `Config.Inventory` | `string` | `'auto'` | `'auto'`, `'ox_inventory'`, `'qb-inventory'`, `'ps-inventory'`, `'qs-inventory'`, `'framework'` |
| `Config.Ranks` | `table[]` | 4 rangos | `superadmin` (4), `admin` (3), `mod` (2), `helper` (1). Admite `aces`, `groups` y `discords` |
| `Config.ActionRank` | `table` | `{}` | Sobrescribe el rango mínimo por acción (ej. `{ giveMoney = 'superadmin' }`) |
| `Config.ProtectStaff` | `bool` | `false` | Evita que acciones con `protect = true` afecten a staff de igual o mayor rango |
| `Config.TabRank` | `table` | Ver desc. | `players='helper'`, `sanctions='mod'`, `unban='admin'`, `reports='helper'`, `chat='helper'`, `logs='admin'`, `roles='superadmin'`, `identifiers='admin'` |
| `Config.Commands` | `table` | `{ panel='admin', report='report' }` | Comandos para panel y reporte |
| `Config.Keys` | `table` | `F9`/`F2`/`F3`/`F4`/`F6` | Atajos por defecto (`panel='F9'`, `noclip='F2'`, `god='F3'`, `invisible='F4'`, `blips='F6'`), editables por usuario en KVP `adminpanel_keys` |
| `Config.StaffVehicle` | `string` | `'sultanrs'` | Modelo del vehículo de staff |
| `Config.StaffVehiclePlate` | `string` | `'STAFF'` | Matrícula del vehículo de staff |
| `Config.MaxMoney` | `int` | `10000000` | Tope de dinero por acción |
| `Config.MaxItems` | `int` | `1000` | Tope de cantidad por `giveItem` |
| `Config.DrunkSeconds` | `int` | `40` | Duración del efecto borracho |
| `Config.FeedInterval` | `int` | `500` | Intervalo (ms) de envío de blips/nombres |
| `Config.NamesDistance` | `float` | `250.0` | Distancia máxima para nombres 3D |
| `Config.WarnReadSeconds` | `int` | `6` | Tiempo mínimo antes de poder cerrar un warn |
| `Config.ReportCooldown` | `int` | `30` | Cooldown (s) entre reportes por licencia |
| `Config.DefaultGarage` | `string` | `'pillboxgarage'` | Garaje usado por `giveVehicle` en QB/Qbox |
| `Config.ReportCategories` | `string[]` | 5 categorías | `'Jugador'`, `'Bug'`, `'Pérdida de objetos'`, `'Duda'`, `'Otro'` |
| `Config.WeatherTypes` | `string[]` | 15 climas | Tipos de clima GTA permitidos |
| `Config.CustomRevive` | `fn(target)` | retorna `false` | Hook servidor; retorna `true` para omitir revive interno |
| `Config.CustomKeys` | `fn(target, plate, veh)` | retorna `false` | Hook servidor de llaves |
| `Config.CustomClothing` | `fn()` | retorna `false` | Hook cliente de menú de ropa |

### `server/config_server.lua` (solo servidor)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `ServerConfig.Webhook` | `string` | `''` (`YOUR_WEBHOOK_URL`) | Webhook de respaldo para logs |
| `ServerConfig.WebhookName` | `string` | `'Spdrx · Logs'` | Nombre del bot en Discord |
| `ServerConfig.Webhooks` | `table` | vacíos | URLs por categoría: `ban`, `kick`, `warn`, `giveMoney`, `giveItem`, `report`, `kills`, `connections`, `rating`, `economy`, `staff` |
| `ServerConfig.BanFooter` | `string` | Texto en español | Pie mostrado a jugadores baneados al conectar |
| `ServerConfig.LogDays` | `int` | `60` | Días de retención de logs SQL (`0` = infinito) |

## Comandos y atajos de teclado

| Comando | Tecla por defecto | Acceso | Descripción |
| :--- | :--- | :--- | :--- |
| `/admin` | `F9` | Staff | Abre el panel de administración |
| `/report` (alias `/reporte`) | — | Todos | Abre la interfaz de reportes con soporte de capturas |
| — | `F2` / `F3` / `F4` / `F6` | Staff en duty | Noclip / God / Invisible / Blips |
| — | `F9` / `Esc` (en spectate) | Staff en duty | Captura silenciosa / Salir de spectate |
| — | `Ctrl + K` | Staff (panel abierto) | Paleta de búsqueda rápida |

## Exports y RPC

### Export de servidor

```lua
local isStaff = exports['spdrx_adminmenu']:IsAdmin(source, 3) -- minLevel por defecto: 3
```

### Arquitectura de red

Todas las acciones cliente→servidor pasan por un único canal con rate limit (**40 req / 2s**):
* `adminpanel:rpc` → respuesta vía `adminpanel:rpcResult`.
* Eventos servidor→cliente principales: `adminpanel:do`, `adminpanel:toast`, `adminpanel:announce`, `adminpanel:myReport`, `adminpanel:chat`, `adminpanel:report`, `adminpanel:duty`, `adminpanel:permissions`, `adminpanel:warn`, `adminpanel:feed`, `adminpanel:clock`.

## Solución de problemas

* **Las teclas `F2`, `F3`, `F6` chocan con otros scripts:** cámbialas desde **Ajustes → Teclas** en el panel o en `Config.Keys`.
* **Los vehículos spawneados desaparecen:** verifica que `sv_entityLockdown` esté en `inactive`.
* **En `ox_inventory` no abre un stash:** solo puede abrir stashes que ya estén registrados.
* **En Qbox el CK borra vehículos:** las llaves foráneas eliminan `player_vehicles`; `adminpanel_ck` respalda únicamente la fila de `players`.
* **Reportes y chat staff se limpian al reiniciar:** se almacenan solo en memoria RAM (los reportes cerrados se purgan tras 1 hora).
