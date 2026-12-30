---
description: "Appearance editor, tattoos, shareable outfits, skin migration, and integrated Clothing Remove module."
---

# `spdrx_appearance`

**Category:** Character, UI & Comms · **Version:** `1.3.5` · **Author:** Code Network  
**Frameworks:** `Qbox` `QBCore` `ESX` (via `code_bridge`) · **Locales (9):** `bg`, `da`, `de`, `en`, `es`, `fr`, `nl`, `np`, `ptbr`

{% hint style="success" %}
**Sections for this script:** [Items & Compatibility](items.md) · [Exports & Events](exports.md)
{% endhint %}

## Core Features

* **6 menu types:** `appearance` (8 tabs), `clothing`, `barber`, `surgeon`, `tattoos`, and `outfits`.
* **Outfits system:** save, rename, delete, import by DB ID, job uniforms, and usable packed item (`clothes`).
* **16 clothing stores, 8 barbershops, and 7 tattoo studios** with `bl_sprites` or `textUI` fallback.
* **Migration (`/migrate`):** from `illenium`, `qb`, `esx`, or `fivem-appearance`.
* **Integrated `Clothing Remove` UI:** toggle 9 components & 4 props with animations, presets, and draggable position.

## Installation

```cfg
ensure oxmysql
ensure ox_lib
ensure code_bridge
ensure bl_sprites
ensure spdrx_appearance
```

* **Database:** import `appearance.sql` (also auto-verified on startup): `appearance` and `outfits`.
* **Commands:** `/skin [target] [type]` (`group.admin`), `/reloadskin`, `/migrate`, `/removeropa`, `/chaqueta`, `/pantalon`, `/zapatos`, `/chaleco`, `/mask`, `/lentes`, `/guantes`, `/reloj`, `/arete`, `/cadena`, `/mochila`, `/gorra`, `/ropapos`, `/resetropapos`.
* **Keybind:** `E` (`Config.openControl`).
