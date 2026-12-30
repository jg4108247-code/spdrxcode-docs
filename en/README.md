---
description: Official English documentation for FiveM resources created by Spdrx Group.
---

# Welcome — Spdrx Group

Welcome to the official documentation for **Spdrx Group** FiveM resources. Here you will find installation guides, configuration references, permissions, SQL schemas, inventory items, commands, exports, and troubleshooting notes for every resource in the `unlocked` package.

## Scripts Catalog

| Script | Version | Frameworks | Key Dependencies | Description |
| :--- | :--- | :--- | :--- | :--- |
| [spdrx_adminmenu](scripts/spdrx-adminmenu.md) | `1.0.0` | ESX / QB / Qbox / Standalone | `oxmysql`, `/onesync` | Staff panel with Duty Mode, reports, sanctions, RBAC roles, logs & 11 categories |
| [spdrx_anuncios](scripts/spdrx-anuncios.md) | `2.1.0` | ESX / QB / Qbox / Standalone | `oxmysql`, `ox_lib` | Tactical announcement studio with 22 templates & job permissions |
| [spdrx_appearance](scripts/spdrx-appearance.md) | `1.3.5` | ESX / QB / Qbox | `ox_lib`, `code_bridge`, `bl_sprites` | Appearance editor, tattoos, shareable outfits & clothing remove menu |
| [spdrx_banking](scripts/spdrx-banking.md) | `2.1.0` | ESX / QB / Qbox | `ox_lib`, `oxmysql`, `ox_inventory` | Obsidian banking, animated ATMs, loans, cheques, LB-Phone app & `/bankadmin` |
| [spdrx_chat](scripts/spdrx-chat.md) | `1.0.0` | ESX / QB / Qbox / OX / Standalone | — (`provide 'chat'`) | RP chat with 3D head bubbles, typing FX & auto `ox_inventory` `/me` |
| [spdrx_chipeo](scripts/spdrx-chipeo.md) | `1.0.0` | ESX / QB / Qbox / Standalone | `ox_lib`, `oxmysql`, `ox_inventory`, `spdrx_chipeo_assets` | Car audio, parametric EQ, USB libraries, hydraulic walls, LEDs & Medusas |
| [spdrx_hud](scripts/spdrx-hud.md) | `3.0.2` | ESX / QB / Qbox / Standalone | `Codeutils` | Dual HUD (`clasico`/`g6`), aircraft telemetry, `/settings` editor & 3D markers |
| [spdrx_medico](scripts/spdrx-medico.md) | `1.14.2` | ESX / QB / Qbox | `oxmysql`, `code_bridge`, `ox_lib` | Advanced medical system with stretchers, insurance, ECG monitor & Admin Studio |
| [spdrx_multi](scripts/spdrx-multi.md) | `5.2.0-qbox` | Qbox (`qbx_core`) | `ox_lib`, `oxmysql`, `qbx_core`, `/onesync` | Unified loading screen + multicharacter with Discord role slots |
| [spdrx_org](scripts/spdrx-org.md) | `2.2.0` | ESX / QB / Qbox | `ox_lib`, `oxmysql`, `PolyZone` | Organizations, gangs, tablet, turfs, 3D DUI graffiti, chop shop & raids |
| [spdrx_radio](scripts/spdrx-radio.md) | `2.0.0` | QBCore (Qbox compat) | `qb-core`, `ox_lib`, `pma-voice` | Tactical radio with GPS head dot, native outline, blips & pings |
| [spdrx_safezones](scripts/spdrx-safezones.md) | `1.0.0` | Qbox (`qbx_core`) | `oxmysql`, `ox_lib`, `qbx_core` | SQL safe/general zones with FreeCam polygon creator & custom banners |

## Dependencies & Assets

| Resource | Version | Type | Description |
| :--- | :--- | :--- | :--- |
| [code_bridge](dependencies/code-bridge.md) | `1.2.9` | Bridge | Multi-framework bridge with `wasabi_bridge` compatibility & drag-give |
| [Codeutils](dependencies/codeutils.md) | `1.1.0` | Utilities | Centralized utility resource (required by `spdrx_hud`) |
| [sleepless_interact](dependencies/sleepless-interact.md) | `2.6.2` | Interact / Target | 3D DUI interaction system compatible with `ox_target`, `qb-target`, `qtarget` & `interact` |
| [spdrx_chipeo_assets](dependencies/spdrx-chipeo-assets.md) | `2.5.3` | Asset Pack | 25 `.ydr`/`.ytd` models & 9 hydraulic `.ycd` animations for `spdrx_chipeo` |

{% hint style="info" %}
Installing multiple resources together? Start with [server.cfg Load Order & Dependencies](getting-started/server-cfg-order.md).
{% endhint %}
