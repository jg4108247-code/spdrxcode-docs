---
description: "Free 3D DUI world interaction library with direct GitHub link, official release download, and drop-in target compatibility."
---

# `sleepless_interact`

**Category:** Free Resources · **Version:** `2.6.2` · **Author:** Sleepless Development  
**Dependency:** `ox_lib` · **Replaces:** `ox_target`, `qtarget` (`provides`)

{% hint style="success" %}
**Official Direct Links:**
* **GitHub Repository:** [https://github.com/Sleepless-Development/sleepless_interact](https://github.com/Sleepless-Development/sleepless_interact)
* **Direct Download (Latest Release ZIP):** [https://github.com/Sleepless-Development/sleepless_interact/releases/latest/download/sleepless_interact.zip](https://github.com/Sleepless-Development/sleepless_interact/releases/latest/download/sleepless_interact.zip)
* **Official Documentation:** [https://sleeplessdevelopment.dev/docs/interact](https://sleeplessdevelopment.dev/docs/interact)
{% endhint %}

{% hint style="info" %}
**Sections:** [Exports & Compatibility](exports.md)
{% endhint %}

## Core Features

* **Universal compatibility:** intercepts exports for `ox_target`, `qtarget`, `qb-target`, and `interact`.
* **Frameworks:** `esx`, `nd`, `ox`, `qb`, `qbx`.
* **11 web themes:** `spdrx` (default `#ad1113`), `legacy`, `modern`, `minimal`, `light`, `retro`, `cyber`, `vice`, `kawaii`, `industrial`, `fantasy`.
* **38 distant indicators:** `ripple` (default), `atom`, `pulse`, `sonar`, `ring`, `orbit`, `dial`, etc.
* **Extras:** LOS with wall-ATM allowance (`losShellDepth = 2.0`), compact expandable row, `holdTime`, cooldowns, and default vehicle door toggles.

## Installation

```cfg
ensure ox_lib
ensure sleepless_interact   # Do NOT run ox_target or qtarget alongside it

# Optional accent convars
setr sleepless:ui:primary "#31a4fc"
setr sleepless_interact:ui:primary "#ad1113"
```

## Configuration (`client/modules/config.lua`)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `maxInteractDistance` / `maxIndicators` | `number` / `int` | `5.9` / `8` | Max draw distance & count |
| `requireLookAt` / `lookRadius` | `bool` / `number` | `true` / `0.05` | Require looking at target |
| `requireLos` | `bool` | `true` | Hide occluded options |
| `theme` / `indicator` | `string` | `'spdrx'` / `'ripple'` | Prompt theme & indicator |
| `compactOptions` | `bool` | `true` | Collapse options until opened |
| `defaultInteractKey` | `string` | `'E'` | Default interaction key |
