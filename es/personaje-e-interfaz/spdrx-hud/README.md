---
description: "HUD dual (clasico / g6) con velocímetro, telemetría aérea, editor /settings, iconos de armas automáticos y marcadores 3D."
---

# `spdrx_hud`

**Categoría:** Personaje, Interfaz y Comunicación · **Versión:** `3.0.2` · **Autor:** Code  
**Frameworks:** `Qbox` `QBCore` `ESX` `Standalone` (vía [`Codeutils`](../../free/codeutils/README.md)) · **Namespace:** `CodeHUD` / `Codehud`

{% hint style="success" %}
**Apartados de este script:** [Exports y eventos](exports.md)
{% endhint %}

## Características principales

* **Dos estilos visuales:** `clasico` y `g6` (KVP `estilo_ui`).
* **Indicadores y telemetría:** salud, chaleco, hambre, sed, estamina, oxígeno, nitro/motor, velocímetro, telemetría aérea (altitud, AGL, pitch, roll, rumbo, vSpeed, tren, rotor/cola), brújula/calles, reloj, ID, trabajo, banco, radio, voz (`pma-voice` / `SaltyChat`), barras cinematográficas y zona segura.
* **40+ iconos de armas (`weapons/`):** auto-detección por modelo, hash o modelo base (`_mk2`).
* **Marcadores 3D por sprites (`chapi_markers`):** tipos `2`, `20`, `21`, `23`–`30`.
* **Auto-ocultado:** se oculta durante `spdrx_multi`, `jg-mechanic`, duelos (`inDuel`) y `hideHud`.

## Instalación

```cfg
ensure ox_lib
ensure Codeutils    # Obligatorio antes de spdrx_hud
ensure spdrx_hud
```

* **Comandos:** `/settings`, `/hud`, `/map` (`/radar`), `/fixhud` (`/showhud`), `/fixminimapa` (`/fixmap`).
* **Nota de idioma:** `en.json` contiene actualmente los textos en español.
