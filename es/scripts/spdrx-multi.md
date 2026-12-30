---
description: Loading Screen y Multicharacter unificados para Qbox (qbx_core) con precarga rápida, escenas configurables, slots por roles de Discord y protección anti-exploit.
---

# `spdrx_multi`

**Autor:** Spdrx (Qbox Edition) · **Versión:** `5.2.0-qbox` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Framework:** `qbx_core` (Qbox) · **Reemplaza:** `qb-multicharacter`, `qbx_multicharacter` · **Locales (7):** `de`, `en`, `es`, `fr`, `pt`, `tr`, `zh`

## Características principales

* **Loading screen + Handover unificado:** `server/handover.lua` envía el nombre al loading screen (`loading/js/config.js`), con fondo configurable (`youtube`, `video` o `image`), música (`Space` para silenciar), precarga y transición fluida al botón `START`.
* **Selector de personajes avanzado:** precarga personajes vía `lib.callback` durante la pantalla de carga; 5 escenas predeterminadas (`config/coords.lua`), postura (`side`/`front`), animaciones (`texting`, `idle3`, `smoke2`), FOV, FPS/blur/cinemática, vehículo principal, antigüedad en el servidor, efectivo/banco, trabajo, estado y tiempo jugado.
* **Slots extra y por roles de Discord:** si `slots.discordRoles` (`config/extraslot.lua`) tiene entradas, consulta la API v10 de Discord (`defaultSlot + mejorExtra`). Si está vacío, usa `slots.list` (por `license`/`license2`).
* **Registro y validación estricta:** valida nombre, fecha de nacimiento (`DD-MM-YYYY`), género, altura (`120–230`), nacionalidad y backstory (máx. 300 caracteres).
* **Eliminación segura de personajes:** controlada por `deleteButtonForEveryone` o `slots.deleteCharacterAccess`; valida propiedad, estado offline, lock/cooldown y limpia en transacción MySQL todas las tablas existentes de `config/tablelist.lua`.
* **Ítems iniciales (`config/starteritems.lua`):** compatible con `ox_inventory`, `um-idcard` y `bl_idcard`.
* **Routing buckets y anti-exploit:** aísla a cada jugador en bucket `src + 1000` hasta iniciar sesión; expulsa con `DropPlayer` ante intentos no autorizados de cargar/borrar `citizenid` ajeno o doble conexión.
* **Integración automática:** auto-detecta `spdrx_appearance`, `illenium-appearance`, `fivem-appearance`, `rcore_clothing`, `qb-clothing`, etc.; y spawns (`qbx_properties`, `ps-housing`, `qbx_apartments`, `um-spawn`, `okokSpawnSelector`, etc.).

## Dependencias e instalación

* **Obligatorias:** `/server:7290`, `/onesync`, `ox_lib`, `oxmysql`, `qbx_core`
* **Desactiva** `qbx_multicharacter` o `qb-multicharacter` (este recurso declara `provides`).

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

* **Base de datos:** no requiere SQL propio; usa las tablas estándar de Qbox (`players`, `player_vehicles`, etc.).

## Configuración

| Archivo | Opciones clave |
| :--- | :--- |
| `config/main.lua` | `lang='es'`, `defaultSlot=3`, `onlyLastLocationNoSpawnMenu=true`, `randomCoords=true`, `deleteButtonForEveryone=false`, `apartmentStart` (convar), `weatherAndTimeForce` (`CLEAR`, `22:30`), `logs` (`discord`/`ox`), `relog` (`command='relog'`, `cooldownSeconds=30`, `deadCheck=true`) |
| `config/coords.lua` | 5 escenas/cámaras preset para mostrar personajes |
| `config/extraslot.lua` *(solo servidor)* | `slots.list`, `slots.discordRoles`, `slots.deleteCharacterAccess` |
| `config/register.lua` | Reglas de `name`, `dob` (`1950–2007`), `height`, `backstory` y lista de nacionalidades |
| `config/starteritems.lua` *(solo servidor)* | Ítems iniciales (`water` x1 por defecto; soporta `customExport`) |
| `config/tablelist.lua` | 15 tablas limpiadas al borrar un personaje |
| `config/webhooks.lua` *(solo servidor)* | `playgame`, `logout`, `exploit`, `createcharacter`, `deletecharacter`, `tebex` (vacíos por defecto) |
| `loading/js/config.js` | Tema, texto de bienvenida, música, fondo, `discordCode` |

## Comandos y teclas

| Comando / Tecla | Acceso | Descripción |
| :--- | :--- | :--- |
| `/relog` (y `/logout`) | Todos (configurable) | Vuelve al selector de personajes (respeta `deadCheck` y cooldown `30s`) |
| `/getbucketCheck` | `group.admin` | Muestra el routing bucket actual |
| `Space` (en loading screen) | Todos | Silencia/activa la música |

{% hint style="warning" %}
Mantén `loadscreen_manual_shutdown 'yes'` intacto en `fxmanifest.lua`; `spdrx_multi` cierra la pantalla de carga manualmente durante la transición al botón `START`.
{% endhint %}
