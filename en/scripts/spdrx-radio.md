---
description: Tactical pma-voice radio with NUI panel, GPS head dot, native teammate outline, frequency map blips, tactical pings, and custom animations.
---

# `spdrx_radio`

**Author:** Code Network · **Version:** `2.0.0` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Dependencies:** `qb-core` (Qbox compat), `ox_lib`, `pma-voice` · **UI Language:** Spanish

{% hint style="warning" %}
Legacy files exist on disk (`shared.lua`, `web/*`, `server/canales.lua`, `server/radiolist.lua`, `client/main.lua`, `client/ping.lua`, etc.) that are **NOT loaded in `fxmanifest.lua`**. Because `server/canales.lua` is unloaded, there are currently **no job restrictions on radio channels**.
{% endhint %}

## Core Features (Active Files)

* **Channels & volume (`pma-voice`):** active channel member list with editable callsign (max 20 chars, KVP `tokkyo_radio:name`), speaking indicator, and volume slider (`0–100`).
* **GPS head dot & native outline:** renders head markers above same-channel teammates (max `50m`) and GTA V `SetEntityDrawOutline` (max `250m`, default `#FCB616`). Automatically disabled when `LocalPlayer.state.inDuel ~= nil`.
* **Frequency map blips:** syncs every `1500ms`; flashes and scales `1.3x` when talking.
* **Tactical ping (`MOUSE_MIDDLE` or `/ping`):** raycasts up to `250m` (`3500m` aiming), broadcasts 3D marker & flashing blip (`60s` or arrival `<= 3.5m`) to same-channel teammates.
* **Custom animations & prop (`prop_cs_hand_radio`):** 3 presets (`radio1`, `radio2`, `radio3` using `stream/anim@male@holding_radio.ycd`) with `3.5s` preview.

## Installation

```cfg
ensure qb-core
ensure ox_lib
ensure pma-voice
ensure spdrx_radio
```

* **Database / Items / ACE:** none required.

## Configuration (`config.lua`)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.BolitaMaxDistance` | `number` | `50.0` | Max head-dot distance |
| `Config.GpsDefaultEnabled` | `bool` | `true` | Enable GPS head-dot on join |
| `Config.GpsTogglesMapBlips` | `bool` | `false` | Whether `/gps` also toggles map blips |
| `Config.EnableTeammateOutline` | `bool` | `true` | Enable native teammate outline |
| `Config.OutlineIncludeDead` | `bool` | `true` | Outline dead teammates |
| `Config.OutlineStyle` | `string` | `'independent'` | `'independent'`/`'custom'` \| `'synced'`/`'hud'` |
| `Config.OutlineMaxDistance` | `number` | `250.0` | Max outline render distance |
| `Config.EnableRadioBlips` | `bool` | `true` | Enable frequency map blips |
| `Config.RadioBlipSyncInterval` | `int` | `1500` | Sync interval (ms) |
| `Config.EnablePingSystem` | `bool` | `true` | Enable tactical pings |
| `Config.PingKey` | `string` | `'MOUSE_MIDDLE'` | Ping keybind |
| `Config.PingDuration` / `Cooldown` | `int` | `60000` / `1500` | Ping lifetime and cooldown (ms) |

## Commands & Exports

* **Commands:** `/radio`, `/gps` (`/puntico`, `/bolita`), `/radioping` (`/marcar`, `/ping`, `MOUSE_MIDDLE`), `/removemarcador` (`/borrarmarcador`, `/clearmarker`, `/quitarping`).
* **Unrestricted test commands:** `/testbot`, `/testoutline`, `/testnativeoutline`, `/outlinemode`, `/radiodebug` *(restrict or remove in production)*.
* **Client exports:** `setRadioChannel`, `getRadioChannel`, `setRadioVolume`, `getCurrentAnim`, `setCurrentAnim`, `previewAnimation`, `isGpsEnabled`, `setGpsEnabled`, `toggleGps`.
