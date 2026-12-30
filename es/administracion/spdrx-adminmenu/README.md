---
description: "Panel de administración para FiveM (ESX, QBCore, Qbox y standalone) con Duty Mode, reportes, sanciones, roles RBAC, logs y 11 categorías."
---

# `spdrx_adminmenu`

**Categoría:** Administración y Seguridad · **Versión:** `1.0.0` · **Autor:** Spdrx Group  
**Frameworks:** `Qbox` `QBCore` `ESX` `Standalone` · **Idioma UI:** Español

{% hint style="success" %}
**Apartados de este script:** [Exports y RPC](exports.md)
{% endhint %}

{% hint style="info" %}
El recurso se llama `spdrx_adminmenu`, aunque los prefijos internos de tablas SQL, eventos y ACEs conservan `adminpanel` (por ejemplo `adminpanel_bans`, `adminpanel.superadmin`).
{% endhint %}

## Características principales

* **Duty Mode obligatorio** para ejecutar acciones/atajos (fuera de servicio el panel es solo lectura).
* **Paleta `Ctrl + K`** y sonidos UI sintetizados con Web Audio API.
* **11 categorías de acciones (`shared/actions.lua`):** Modo staff (`noclip`, `invisible`, `god`, `semigod`, `names`, `blips`, `jump`, `ammo`, `staffVehicle`, `coords`, `giveStaff`), Asistencia (`spectate`, `revive*`, `heal*`, `removeStress*`, `openClothes`), Viajes (`goto`, `bring`, `sendBack`, `bringMany`, `waypoint`, `gotoCoords`), Disciplina (`warn`, `freeze`, `kick`, `ban` sin IP, `clearInv`, `ck`), Entregas (`giveJob`, `giveGang`, `givePlayerMoney`, `giveItem`, `giveVehicle`, `vehicleKeys`, `changeModel`), Almacenes (`openInv`, `stash`, `trunk`, `glovebox`), Taller (`spawnVehicle`, `repair`, `refuel`, `maxMods`, `cleanVehicle`, `flip`, `changePlate`), Ciudad (`announce`, `adsManager`, `restartNotice`, `time`, `weather`, `blackout`, `clearChat`), Limpieza, Mi personaje y Troll (36 bromas).
* **Pestañas extra:** Jugadores, Sanciones, Reportes (con capturas y valoración 1–5★ en `adminpanel_ratings`), Chat Staff, Logs categorizados y Roles RBAC personalizados.

## Instalación

```cfg
set onesync on
ensure oxmysql
ensure spdrx_adminmenu

add_ace group.superadmin adminpanel.superadmin allow
add_principal identifier.license:TU_LICENCIA group.superadmin
add_ace group.admin adminpanel.admin allow
add_ace group.mod adminpanel.mod allow
add_ace group.helper adminpanel.helper allow
```

* **Base de datos:** las 7 tablas (`adminpanel_bans`, `adminpanel_warns`, `adminpanel_logs`, `adminpanel_ratings`, `adminpanel_ck`, `adminpanel_roles`, `adminpanel_members`) se auto-crean al iniciar.
* **Webhooks:** configura tus URLs en `server/config_server.lua` (todas vienen vacías por defecto).

## Configuración clave (`config.lua`)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.Framework` / `Inventory` | `string` | `'auto'` | Detección automática |
| `Config.Ranks` | `table[]` | 4 rangos | `superadmin` (4), `admin` (3), `mod` (2), `helper` (1) |
| `Config.Commands` | `table` | `admin` / `report` | Comandos de panel y reporte |
| `Config.Keys` | `table` | `F9`/`F2`/`F3`/`F4`/`F6` | Panel / Noclip / God / Invisible / Blips |
| `Config.MaxMoney` / `MaxItems` | `int` | `10000000` / `1000` | Límites por acción |
| `Config.WarnReadSeconds` | `int` | `6` | Tiempo obligatorio de lectura de warn |
| `Config.ReportCooldown` | `int` | `30` | Cooldown (s) entre reportes |
| `Config.DefaultGarage` | `string` | `'pillboxgarage'` | Garaje para `giveVehicle` |

## Comandos y teclas

| Comando | Tecla | Acceso | Descripción |
| :--- | :--- | :--- | :--- |
| `/admin` | `F9` | Staff | Abre el panel de administración |
| `/report` (alias `/reporte`) | — | Todos | Abre la interfaz de reportes |
| — | `F2` / `F3` / `F4` / `F6` | Staff en duty | Noclip / God / Invisible / Blips |
| — | `Ctrl + K` | Staff | Paleta rápida |
