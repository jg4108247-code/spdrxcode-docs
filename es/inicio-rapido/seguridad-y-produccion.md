---
description: "Revisión crítica antes de abrir tu servidor en producción: webhooks, permisos, debug y hallazgos detectados en el código."
icon: shield-halved
---

# Checklist de seguridad y producción

Antes de pasar tus recursos a un servidor en producción, revisa cada punto de esta lista. Todos estos hallazgos provienen directamente de la auditoría del código actual.

{% hint style="danger" %}
**Acción inmediata — Webhooks y secretos:**
Nunca subas webhooks de Discord, tokens de bot ni Steam API Keys a repositorios públicos. Reemplaza cualquier URL preexistente antes de desplegar.
{% endhint %}

## 1. Webhooks y credenciales

* **`spdrx_anuncios` (`config/sv_config.lua`):** el paquete contiene una URL de webhook de Discord preconfigurada. **Sustitúyela o rótala antes de abrir el servidor.**
* **`spdrx_org` (`config/server.lua`):** configura tu propia `SteamApiKey`, `DiscordWebHook` y `DiscordWebHookAdmin`.
* **`spdrx_multi` (`config/webhooks.lua` y convars):** configura `spdrx:DISCORD_GUILD_ID` y `spdrx:DISCORD_BOT_TOKEN` únicamente en `server.cfg` (no en archivos `shared/` o `client/`).
* **`spdrx_adminmenu` (`server/config_server.lua`):** define tus URLs de webhook por categoría (todas vienen vacías por defecto).
* **`spdrx_banking` (`core/server/sv_config.lua`), `spdrx_chipeo` (`server/sv_config.lua`), `spdrx_medico` (`config/logs.lua`):** mantén los webhooks únicamente del lado servidor.

## 2. Identificadores y valores de prueba por defecto

| Recurso | Archivo | Ajuste a revisar antes de producción |
| :--- | :--- | :--- |
| `spdrx_org` | `config/main.lua` | Reemplaza los identificadores de ejemplo en `Config.AdminPanelPlayers` y `Config.AdminCommandsPlayers` por los de tu staff. |
| `spdrx_org` | `config/main.lua` | Cambia `Config.Debug = true` a `false` y ajusta `Config.Locale` (`"es"` o `"en"`). |
| `spdrx_org` | `config/raids.lua` | `raidCooldownPerJob` y `raidCooldownPerGang` vienen en `0.0167` h (~1 min, modo prueba). Súbelos a `2` y `24` horas en producción. |
| `spdrx_radio` | `client/*.lua` | Los comandos de prueba (`/testbot`, `/testoutline`, `/testnativeoutline`, `/outlinemode`, `/radiodebug`) no tienen restricción ACE. Restríngelos o desactívalos en producción. |
| `spdrx_radio` | `fxmanifest.lua` | `server/canales.lua` **no está cargado**, por lo que no hay restricción de canales por trabajo activa en esta versión. |
| `spdrx_adminmenu` | `config.lua` | Revisa conflictos de teclas (`F2`, `F3`, `F6`) y del comando `/admin` si usas otros paneles. |
| `spdrx_safezones` | `fxmanifest.lua` | Añade `'ui/img/*.webp'` a `files` si el fondo del mapa del panel no carga en el juego (`ui/img/map.webp` existe en disco pero falta en el manifest). |
| `spdrx_appearance` | `data/clothing_remove_config.lua` | Verifica que los IDs desnudos (`Pants = 195`, `Shoes = 321`) coincidan con tu pack de ropa. |

## 3. Eventos servidor a vigilar (auditoría de confianza en cliente)

Si vas a endurecer el servidor al máximo, ten presentes estos puntos detectados en el código:

* **`Codeutils`:** los eventos `Codeutils:server:revivePlayer` y `420utils:server:revivePlayer` ejecutan un revive sin validar trabajo/permisos ni cooldown. Además, `TakeHostage:*` no valida distancia ni propiedad del rehén en servidor.
* **`code_bridge`:** `code_bridge:server:cuxialRevive`, `code_bridge:wasabiV2Revive` y `code_bridge:server:revivePlayer` permiten disparar revives desde cliente sin verificar permisos EMS/admin.
* **`spdrx_org`:** el comando `getgangslist` en `bridge/server/qbox.lua` no comprueba `source == 0` ni permisos ACE.
* **`spdrx_radio`:** en `server/sv_radio.lua`, `sendPing` acepta un `clientChannel` como respaldo si el canal del servidor no está fijado.

## 4. Rendimiento (`resmon`)

* **`Codeutils`:** `client/cl_npc.lua`, `client/cl_carry.lua` y `client/cl_takehostage.lua` contienen bucles `Wait(0)` continuos. Tenlo en cuenta si tu objetivo es `0.00ms–0.01ms` idle en cliente.
* **`spdrx_chipeo_assets`:** ocupa ~**89.61 MB** (60 archivos stream). Asegúrate de tener buena descarga/CDN para tus jugadores.
* **`spdrx_medico`:** `Config.KnockoutFeature.enabled` viene en `false` por defecto (manténlo así si quieres evitar su bucle de `Wait(0)`).
