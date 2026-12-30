---
description: "Free centralized multi-framework utility resource (Qbox, QBCore, ESX, standalone) required by spdrx_hud."
---

# `Codeutils`

**Category:** Free Resources · **Version:** `1.1.0` · **Author:** Code  
**Frameworks:** `Qbox` `QBCore` `ESX` `Standalone` · **Required by:** `spdrx_hud`

{% hint style="success" %}
**Sections for this resource:** [Exports & Events](exports.md)
{% endhint %}

## Core Features

* **Multi-framework wrappers:** `qbx_core`, `qb-core`, `es_extended`, and `standalone` (includes client `GetESX()` shim).
* **Anti-StateBag Overflow:** drops clients sending key/value strings `>= 131072` bytes.
* **3D Disconnect Indicator** (optional Discord `disconnect` webhook).
* **3D DUI (`dui3d.lua`):** renders local NUI pages in world space (`1920x1080`, `DrawSpritePoly`).
* **World tweaks (`mundo.lua`):** mutes ambient scenes/Vanilla Unicorn/radios, disables AFK camera, flight music, and auto motorcycle helmets.
* **Gameplay utilities:** `/carry`, `/piggyback` (`H`), `/takehostage` (`G`/`H`), `/showid` (3D `30m`), disables melee pistol-whip, disables vehicle collision damage, zeroes NPC density, golden scissors (`useTijerasDoradas`), and `/giveveh` (QBCore `god`).

## Installation

```cfg
ensure ox_lib
ensure oxmysql      # required only for /giveveh on QBCore
ensure Codeutils    # ALWAYS before spdrx_hud
```

## Configuration (`shared/config.lua`)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.Framework` | `string` | `'auto'` | `'auto'`, `'qbx'`, `'qb'`, `'esx'` |
| `Config.AntiStateBagOverflow` | `bool` | `true` | Overflow guard |
| `Config.Disconnect.Radius` / `Timeout` | `float` / `int` | `70.0` / `60000` | Radius (m) & lifetime (ms) |
| `Config.Mundo.silenciarAmbiente` | `bool` | `true` | Mute ambient scenes & radios |
| `Config.Mundo.quitarCamaraReposo` | `bool` | `true` | Disable AFK camera |
| `Config.Mundo.desactivarRadioVehiculo` | `bool` | `true` | Disable vehicle radio |
| `Config.Mundo.quitarCascoDeMoto` | `bool` | `true` | Disable auto helmet |

{% hint style="warning" %}
**Audit note:** `Codeutils:server:revivePlayer` and `TakeHostage:*` do not validate permissions/distance server-side. `cl_npc.lua`, `cl_carry.lua`, and `cl_takehostage.lua` also run continuous `Wait(0)` loops.
{% endhint %}
