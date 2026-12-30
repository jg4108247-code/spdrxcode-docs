---
description: 3D DUI world interaction library with 11 themes, 38 indicators, and drop-in compatibility for ox_target, qb-target, qtarget, and interact.
---

# `sleepless_interact`

**Author:** Sleepless Development (Spdrx build) · **Version:** `2.6.2` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Dependency:** `ox_lib` · **Replaces:** `ox_target`, `qtarget` (`provides`)

## Core Features

* **Drop-in compatibility (`client/compat/resources/`):** automatically intercepts exports from `ox_target`, `qtarget`, `qb-target`, and `interact`.
* **Supported frameworks:** `esx`, `nd`, `ox`, `qb`, `qbx`.
* **11 web themes (`web/themes/`):** `spdrx` (default crimson `#ad1113`), `legacy`, `modern`, `minimal`, `light`, `retro`, `cyber`, `vice`, `kawaii`, `industrial`, `fantasy`.
* **38 distant indicators (`web/indicators/`):** `ripple` (default), `atom`, `pulse`, `sonar`, `ring`, `orbit`, `dial`, etc.
* **Built-in features:** LOS checks with wall-ATM tolerance (`losShellDepth = 2.0`), auto-centering, compact expandable row, `holdTime`, cooldowns, and default vehicle door toggles (`client/defaults.lua`).

## Installation

```cfg
ensure ox_lib
ensure sleepless_interact   # Do NOT run ox_target or qtarget alongside it

# Optional primary accent convars
setr sleepless:ui:primary "#31a4fc"
setr sleepless_interact:ui:primary "#ad1113"
```

## Configuration (`client/modules/config.lua`)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `maxInteractDistance` | `number` | `5.9` | Max indicator draw distance |
| `maxIndicators` | `int` | `8` | Max simultaneous indicators |
| `requireLookAt` / `lookRadius` | `bool` / `number` | `true` / `0.05` | Require aiming/looking at target |
| `requireLos` | `bool` | `true` | Hide occluded options |
| `theme` | `string` | `'spdrx'` | Active prompt theme |
| `indicator` | `string` | `'ripple'` | Distant indicator style |
| `compactOptions` | `bool` | `true` | Collapse options into single row until opened |
| `defaultInteractKey` | `string` | `'E'` | Default interaction key |
| `useShowKeyBind` | `bool` | `false` | Require show/hide keybind (`LMENU`) |

## Commands & Client Exports

* **Commands:** `/interact_debug`, `/interact_los`
* **Client exports:** `disableInteract`, `addCoords`, `removeCoords`, `addGlobalPed`, `removeGlobalPed`, `addGlobalVehicle`, `removeGlobalVehicle`, `addGlobalObject`, `removeGlobalObject`, `addGlobalPlayer`, `removeGlobalPlayer`, `addModel`, `removeModel`, `addEntity`, `removeEntity`, `addLocalEntity`, `removeLocalEntity`.
