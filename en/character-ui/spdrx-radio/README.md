---
description: "Tactical pma-voice radio with NUI panel, GPS head dot, native teammate outline, frequency map blips, pings, and animations."
---

# `spdrx_radio`

**Category:** Character, UI & Comms · **Version:** `2.0.0` · **Author:** Code Network  
**Dependencies:** `qb-core` (`Qbox` compat), `ox_lib`, `pma-voice` · **UI Language:** Spanish

{% hint style="success" %}
**Sections for this script:** [Exports & Events](exports.md)
{% endhint %}

{% hint style="warning" %}
`server/canales.lua` is not loaded in `fxmanifest.lua`, so **job-based channel restrictions are inactive**, and `/test*` commands have no ACE check.
{% endhint %}

## Core Features

* **Channels & volume (`pma-voice`):** editable callsign (max 20 chars, KVP), talking indicator, and volume slider (`0–100`).
* **GPS head dot & native outline:** head marker (`50m`) and `SetEntityDrawOutline` (`250m`, `#FCB616`). Automatically disabled during `inDuel`.
* **Frequency map blips:** syncs every `1500ms`; flashes & scales `1.3x` when talking.
* **Tactical ping (`MOUSE_MIDDLE` / `/ping`):** raycast `250m` (`3500m` aiming), 3D marker & blip for `60s`.
* **Animations & prop (`prop_cs_hand_radio`):** 3 presets (`radio1`, `radio2`, `radio3`).

## Installation & Commands

```cfg
ensure qb-core
ensure ox_lib
ensure pma-voice
ensure spdrx_radio
```

| Command / Key | Description |
| :--- | :--- |
| `/radio` | Open NUI panel |
| `/gps`, `/puntico`, `/bolita` | Toggle head-dot & outline |
| `/radioping`, `/marcar`, `/ping` (`MOUSE_MIDDLE`) | Tactical ping |
| `/removemarcador`, `/borrarmarcador`, `/quitarping` | Clear pings |
| `/testbot`, `/testoutline`, `/testnativeoutline`, `/outlinemode`, `/radiodebug` | Debug *(restrict in prod)* |
