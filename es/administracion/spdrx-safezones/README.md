---
description: "Zonas seguras y generales para Qbox con MySQL, creador poligonal FreeCam, reglas/excepciones, 26 sonidos y banners personalizables."
---

# `spdrx_safezones`

**Categoría:** Administración y Seguridad · **Versión:** `1.0.0` · **Autor:** Spdrx Group  
**Framework:** `Qbox` (`qbx_core`) · **Idioma UI:** Español

{% hint style="success" %}
**Apartados de este script:** [Exports y eventos](exports.md)
{% endhint %}

{% hint style="warning" %}
El `README.md` antiguo del recurso menciona JSON y `/safezone`. El **código real** usa **MySQL (`oxmysql`)** (con migración única desde `data/zones.json`) y el comando **`/crearsafezone`**.
{% endhint %}

## Características principales

* **Panel admin (`/crearsafezone`):** mapa, listado, CRUD, teleport inteligente, waypoint GPS, activar/desactivar, debug wireframe y auditoría.
* **Tipos y formas:** `safe` (aplica reglas) o `general` (solo banner/sonido); circular (`1–2000m`) o poligonal (`3–100` puntos) con `minZ`/`maxZ`.
* **Reglas y excepciones:** `invincible`, `noWeapons` (fija `LocalPlayer.state.canUseWeapons = false`), `noDriveBy`, `noCollision`, `speedLimit` (`0–400 km/h`), `blockedControls` y hasta 20 excepciones por `job` o grupo ACE.
* **Creador poligonal FreeCam:** `WASD`, `Q`/`E`, `Shift`/`Alt`, Click Izq. punto, Click Der. deshacer, Rueda techo (`maxZ`), Flechas suelo (`minZ`), `Enter` confirmar, `Backspace` cancelar.
* **Banners y audio:** 8 segmentos de texto, 8 posiciones, 9 fuentes, 16 layouts, 36 acabados y **26 sonidos `.wav`**.

## Instalación

```cfg
ensure oxmysql
ensure ox_lib
ensure qbx_core
ensure spdrx_safezones

add_ace resource.ox_lib command.add_ace allow
add_ace resource.ox_lib command.remove_ace allow
add_ace group.admin spdrx_safezones.admin allow
```

* **Base de datos:** `spdrx_safezones` y `spdrx_safezones_logs` se auto-crean al iniciar.
* **Nota de manifest:** añade `'ui/img/*.webp'` a `files` en `fxmanifest.lua` si el mapa `ui/img/map.webp` no carga en el juego.
* **Blips:** actualmente forzados a `enabled = false` en código.

## Configuración (`config.lua`)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.Command` | `string` | `'crearsafezone'` | Comando admin |
| `Config.AdminGroup` | `string` | `'group.admin'` | Grupo ACE admin |
| `Config.CheckInterval` | `int` | `300` | Intervalo de comprobación (ms) |
| `Config.DebugDistance` | `float` | `400.0` | Distancia wireframe debug |
| `Config.CameraSpeed` | `float` | `20.0` | Velocidad FreeCam (m/s) |
