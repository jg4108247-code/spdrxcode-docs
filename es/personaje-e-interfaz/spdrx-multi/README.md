---
description: "Loading Screen y Multicharacter unificados para Qbox (qbx_core) con precarga rápida, escenas preset y slots por roles de Discord."
---

# `spdrx_multi`

**Categoría:** Personaje, Interfaz y Comunicación · **Versión:** `5.2.0-qbox` · **Autor:** Spdrx (Qbox Edition)  
**Framework:** `Qbox` (`qbx_core`) · **Reemplaza:** `qb-multicharacter`, `qbx_multicharacter` · **Locales (7):** `de`, `en`, `es`, `fr`, `pt`, `tr`, `zh`

{% hint style="success" %}
**Apartados de este script:** [Configuración y eventos](eventos.md)
{% endhint %}

## Características principales

* **Loading screen + Handover unificado:** fondo (`youtube`/`video`/`image`), música (`Space` silenciar), precarga y botón `START`.
* **Selector de personajes:** precarga durante loading, 5 escenas preset (`config/coords.lua`), postura (`side`/`front`), vehículo principal, antigüedad, efectivo/banco, trabajo y playtime.
* **Slots por roles de Discord:** si `slots.discordRoles` tiene entradas, consulta la API v10 de Discord (`defaultSlot + mejorExtra`).
* **Registro y borrado seguro:** validación de nombre, DOB, altura y backstory; borrado transaccional en las tablas de `config/tablelist.lua`.
* **Routing buckets y anti-exploit:** bucket `src + 1000` hasta iniciar sesión y `DropPlayer` ante intentos no autorizados.

## Instalación

```cfg
ensure ox_lib
ensure oxmysql
ensure qbx_core
ensure spdrx_multi

# Convars opcionales
setr spdrx:NewPlayerApartmentInsideStart "false"
set spdrx:DISCORD_GUILD_ID "YOUR_GUILD_ID"
set spdrx:DISCORD_BOT_TOKEN "YOUR_BOT_TOKEN"
```

* Desactiva `qbx_multicharacter` / `qb-multicharacter`. No requiere SQL propio.
* **Comandos:** `/relog` (y `/logout`), `/getbucketCheck` (`group.admin`), tecla `Space` en loading screen.

{% hint style="warning" %}
Mantén `loadscreen_manual_shutdown 'yes'` intacto en `fxmanifest.lua`.
{% endhint %}
