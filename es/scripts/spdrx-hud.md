---
description: HUD dual (clasico / g6) con velocímetro, telemetría aérea, editor /settings, auto-detección de iconos de armas y sistema de marcadores 3D.
---

# `spdrx_hud`

**Autor:** Code · **Versión:** `3.0.2` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Frameworks (vía `Codeutils`):** `Qbox`, `QBCore`, `ESX`, `standalone` · **Namespace interno:** `CodeHUD` / `Codehud`

## Características principales

* **Dos estilos visuales:** `clasico` y `g6` (guardado en KVP `estilo_ui`).
* **Indicadores completos:** salud, chaleco, hambre, sed, estamina, oxígeno, motor/nitro, velocímetro, telemetría de aeronaves (altitud, AGL, pitch, roll, rumbo, velocidad vertical, tren, salud de rotor/cola), brújula/calles, reloj, ID, trabajo/rango, banco, radio, voz (`pma-voice` / `SaltyChat`), barras cinematográficas y zona segura (`inSafeZone`).
* **Iconos de armas automáticos (`weapons/`):** incluye 40+ PNGs y resuelve imágenes dinámicamente por nombre, hash o modelo base (`_mk2` → arma base) con soporte `.png`, `.webp`, `.svg`, `.jpg`, `.jpeg`.
* **Marcadores 3D por sprites (`client/markers.lua`):** carga el TXD `chapi_markers` y dibuja sprites flotantes adaptativos (`AddMarker` / `RemoveMarker`) para barbería (`2`), ropa (`20`), garaje (`21`), jefe (`23`), tienda (`24`), stash (`25`), banco (`26`), pvp (`27`), gym (`28`), mecánico (`29`), atm (`30`).
* **Auto-ocultado inteligente:** se oculta durante multicharacter (`spdrx_multi`, `um-ronin-multicharacter`), `jg-mechanic`, duelos (`inDuel`) y statebags (`hideHud`, `isLoggedIn`, etc.).
* **Sincronización de necesidades y daño por inanición (`server/core.lua`):** consulta hambre/sed cada 5s en QB/QBX/ESX y aplica `Codehud:starvationDamage` si llegan a `<= 0`.

## Dependencias e instalación

* **Obligatoria:** [`Codeutils`](../dependencias/codeutils.md)
* **Orden en `server.cfg`:**

```cfg
ensure ox_lib
ensure Codeutils
ensure spdrx_hud
```

* **Base de datos / Ítems:** ninguno requerido.
* **Nota de idioma:** `en.json` contiene actualmente los textos en **español**.

## Configuración (`config.lua`)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.SettingsEnabled` | `bool` | `true` | Habilita el editor `/settings` |
| `Config.AutoHide.Multicharacter` | `bool` | `true` | Oculta el HUD en selección de personaje |
| `Config.AutoHide.MulticharacterResources` | `table` | `{'um-ronin-multicharacter','spdrx_multi'}` | Recursos de multicharacter detectados |
| `Config.AutoHide.JgMechanic` | `bool` | `true` | Oculta el HUD en `jg-mechanic` |
| `Config.Markers.Enabled` | `bool` | `true` | Activa el cargador TXD `chapi_markers` |
| `Config.Markers.Defaults` | `table` | `maxDistance=8.0`, `alpha=180` | Tamaño, altura, bobbing y distancia |

## Comandos

| Comando | Descripción |
| :--- | :--- |
| `/settings` | Abre el editor visual del HUD (si `SettingsEnabled = true`) |
| `/hud` | Muestra / oculta el HUD |
| `/map` / `/radar` | Muestra / oculta el minimapa |
| `/fixhud` / `/showhud` | Reinicializa el HUD y limpia bloqueos externos |
| `/fixminimapa` / `/fixmap` | Restablece el tamaño y posición del minimapa |

## Exports

### Cliente

```lua
exports['spdrx_hud']:HideHud('mi_script')
exports['spdrx_hud']:ShowHud('mi_script')
exports['spdrx_hud']:SetHudHidden('mi_script', true)
local oculto = exports['spdrx_hud']:IsHudHidden()
local estilo = exports['spdrx_hud']:GetEstiloUI() -- 'clasico' | 'g6'
exports['spdrx_hud']:ToggleHud()
exports['spdrx_hud']:SendRadioNUI(payload)

-- Marcadores 3D
exports['spdrx_hud']:AddMarker('tienda_1', 24, x, y, z)
exports['spdrx_hud']:RemoveMarker('tienda_1')
```

### Servidor

```lua
local needs = exports['spdrx_hud']:GetPlayerNeeds(source) -- { hunger, thirst }
```
