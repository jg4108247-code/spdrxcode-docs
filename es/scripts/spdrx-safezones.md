---
description: Panel de zonas seguras y generales para Qbox con persistencia MySQL, creador poligonal FreeCam, reglas/excepciones, 26 sonidos y banners personalizables.
---

# `spdrx_safezones`

**Autor:** Spdrx Group · **Versión:** `1.0.0` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Framework:** `qbx_core` (Qbox) · **Idioma UI:** Español

{% hint style="warning" %}
El `README.md` original de la carpeta está desactualizado (menciona solo JSON y `/safezone`). El **código real** usa **MySQL (`oxmysql`)** con migración única desde `data/zones.json`, y el comando oficial es **`/crearsafezone`**.
{% endhint %}

## Características principales

* **Panel admin (`/crearsafezone`):** vista de mapa, listado, creación/edición/eliminación, teleport inteligente, waypoint GPS, activar/desactivar, modo debug de volumen y auditoría (`createdBy`, `updatedBy`).
* **Tipos y formas:** zonas `safe` (aplican reglas) o `general` (solo banner/notificación/sonido); circulares (`1–2000m`) o poligonales (`3–100` puntos) con límites `minZ`/`maxZ`. En zonas superpuestas se combinan reglas y gana el límite de velocidad no-cero más bajo.
* **Reglas configurables:** `invincible`, `noWeapons` (fija `LocalPlayer.state.canUseWeapons = false` para `ox_inventory`), `noDriveBy`, `noCollision` (`40m`), `speedLimit` (`0–400 km/h`, excluye aeronaves) y `blockedControls` (hasta 30 controles).
* **Excepciones por zona (hasta 20):** por `job` (`name`, `minGrade`, `onDuty`) o grupo ACE (`spdrx_safezones.group.<name>`).
* **Creador poligonal FreeCam (`client/creator.lua`):** `WASD` mover, `Q`/`E` subir/bajar, `Shift` x4 / `Alt` x0.25, Click Izq. añadir punto, Click Der. deshacer, Rueda techo (`maxZ`), Flechas Arriba/Abajo suelo (`minZ`), `Enter` confirmar (≥3 pts), `Backspace` cancelar.
* **Banners y sonidos personalizados:** hasta 8 segmentos de texto con colores, 8 posiciones, 9 fuentes, 16 layouts, 36 acabados, 4 animaciones y **26 sonidos `.wav`** en `ui/sounds/` con volumen ajustable (`0–100`).

## Dependencias e instalación

* **Obligatorias:** `oxmysql`, `ox_lib`, `qbx_core`
* **Permisos en `server.cfg` / `permissions.cfg`:**

```cfg
ensure oxmysql
ensure ox_lib
ensure qbx_core
ensure spdrx_safezones

add_ace resource.ox_lib command.add_ace allow
add_ace resource.ox_lib command.remove_ace allow
add_ace group.admin spdrx_safezones.admin allow
```

* **Base de datos:** las tablas `spdrx_safezones` y `spdrx_safezones_logs` se auto-crean al iniciar (`sql/spdrx_safezones.sql` opcional). Si la tabla está vacía y `data/zones.json` tiene zonas, las migra una sola vez.
* **Acceso admin aceptado:** `spdrx_safezones.admin`, `adminpanel.superadmin`, `adminpanel.admin`, `command` o `exports.spdrx_adminmenu:IsAdmin(source, 3)`.

## Configuración (`config.lua`)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.Command` | `string` | `'crearsafezone'` | Comando del panel admin |
| `Config.AdminGroup` | `string` | `'group.admin'` | Grupo ACE con `spdrx_safezones.admin` |
| `Config.CheckInterval` | `int` | `300` | Intervalo (ms) de comprobación de zona |
| `Config.DebugDistance` | `float` | `400.0` | Distancia de dibujado en modo debug |
| `Config.CameraSpeed` | `float` | `20.0` | Velocidad del FreeCam (m/s) |

## Exports

### Cliente

```lua
local inSafe = exports['spdrx_safezones']:IsInSafeZone()
local zones = exports['spdrx_safezones']:GetCurrentZones()
local noDriveBy = exports['spdrx_safezones']:IsDriveByBlocked()
exports['spdrx_safezones']:OpenPanel()
```

### Servidor

```lua
local all = exports['spdrx_safezones']:GetZones()
local zone = exports['spdrx_safezones']:GetZone(id)
```

## Notas técnicas

* **Imagen del mapa en el panel:** `ui/img/map.webp` existe en disco pero **no está listada en `files`** dentro de `fxmanifest.lua`; añade `'ui/img/*.webp'` si no carga el fondo en el juego.
* **Blips de mapa:** actualmente están forzados a `enabled = false` tanto en `server/main.lua` como en `client/main.lua`.
