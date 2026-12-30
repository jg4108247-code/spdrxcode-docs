---
description: Radio táctica con pma-voice, panel NUI, bolita GPS sobre la cabeza, contorno corporal nativo, blips de frecuencia, pings tácticos y animaciones.
---

# `spdrx_radio`

**Autor:** Code Network · **Versión:** `2.0.0` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Dependencias:** `qb-core` (Qbox compat), `ox_lib`, `pma-voice` · **Idioma UI:** Español

{% hint style="warning" %}
El recurso contiene archivos heredados en disco (`shared.lua`, `web/*`, `server/canales.lua`, `server/radiolist.lua`, `client/main.lua`, `client/ping.lua`, etc.) que **no están cargados en `fxmanifest.lua`**. Como `server/canales.lua` no se carga, actualmente **no hay restricción de canales por trabajo**.
{% endhint %}

## Características principales (archivos activos)

* **Canales y volumen (`pma-voice`):** lista de jugadores en frecuencia con indicativo editable (`callsign`, máx. 20 caracteres, guardado en KVP `tokkyo_radio:name`), indicador de quién habla y control de volumen (`0–100`).
* **Bolita GPS y contorno nativo:** proyecta un punto de color sobre la cabeza de compañeros en la misma frecuencia (máx. `50m`) y contorno corporal GTA V (`SetEntityDrawOutline`, máx. `250m`, color personalizable `#FCB616` por defecto). Se desactiva automáticamente si `LocalPlayer.state.inDuel ~= nil`.
* **Blips de frecuencia en mapa:** actualiza coordenadas/rumbo cada `1500ms`; el blip parpadea y escala `1.3x` cuando el compañero habla.
* **Ping táctico (`MOUSE_MIDDLE` o `/ping`):** raycast desde la vista/mira (`250m` sin apuntar, `3500m` apuntando), envía marcador 3D y blip parpadeante (`60s` o hasta llegar a `3.5m`) a todos en el canal.
* **Animaciones y prop (`prop_cs_hand_radio`):** 3 presets activos (`radio1`, `radio2`, `radio3` — este último usa `stream/anim@male@holding_radio.ycd`) con vista previa de `3.5s`.

## Instalación

```cfg
ensure qb-core
ensure ox_lib
ensure pma-voice
ensure spdrx_radio
```

* **Base de datos / Ítems / ACE:** ninguno requerido.

## Configuración (`config.lua`)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.BolitaMaxDistance` | `number` | `50.0` | Distancia máxima de la bolita sobre la cabeza |
| `Config.GpsDefaultEnabled` | `bool` | `true` | GPS/bolita activo al entrar |
| `Config.GpsTogglesMapBlips` | `bool` | `false` | Si `/gps` también oculta los blips de mapa |
| `Config.EnableTeammateOutline` | `bool` | `true` | Activa el contorno nativo de compañeros |
| `Config.OutlineIncludeDead` | `bool` | `true` | Muestra contorno en compañeros caídos |
| `Config.OutlineStyle` | `string` | `'independent'` | `'independent'` / `'custom'` \| `'synced'` / `'hud'` |
| `Config.OutlineMaxDistance` | `number` | `250.0` | Distancia máxima del contorno |
| `Config.EnableRadioBlips` | `bool` | `true` | Activa blips de frecuencia en minimapa |
| `Config.RadioBlipSyncInterval` | `int` | `1500` | Intervalo de sincronización (ms) |
| `Config.EnablePingSystem` | `bool` | `true` | Habilita pings tácticos |
| `Config.PingKey` | `string` | `'MOUSE_MIDDLE'` | Tecla de ping |
| `Config.PingDuration` / `Cooldown` | `int` | `60000` / `1500` | Duración y cooldown del ping (ms) |

## Comandos y teclas

| Comando / Tecla | Descripción |
| :--- | :--- |
| `/radio` | Abre el panel NUI de radio |
| `/gps`, `/puntico`, `/bolita` | Activa/desactiva bolita y contornos |
| `/radioping`, `/marcar`, `/ping` (`MOUSE_MIDDLE`) | Envía un ping táctico al canal |
| `/removemarcador`, `/borrarmarcador`, `/clearmarker`, `/quitarping` | Borra pings |
| `/testbot`, `/testoutline`, `/testnativeoutline`, `/outlinemode`, `/radiodebug` | Comandos de prueba **sin restricción ACE** *(se recomienda restringir/quitar en producción)* |

## Exports de cliente

`setRadioChannel(channel)`, `getRadioChannel()`, `setRadioVolume(volume)`, `getCurrentAnim()`, `setCurrentAnim(animId)`, `previewAnimation(animId)`, `isGpsEnabled()`, `setGpsEnabled(enabled)`, `toggleGps()`.
