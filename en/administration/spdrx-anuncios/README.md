---
description: "Tactical announcement studio with 22 customizable templates, 15 sounds, job permissions, and MySQL."
---

# `spdrx_anuncios`

**Category:** Administration & Security · **Version:** `2.1.0` · **Author:** Spdrx Group  
**Frameworks:** `Qbox` `QBCore` `ESX` `Standalone` · **Locales:** `es`, `en`

{% hint style="success" %}
**Sections for this script:** [Exports & Events](exports.md)
{% endhint %}

## Core Features

* **Visual studio (`/crearanuncios`):** create, edit, delete, and live-preview templates.
* **22 visual styles**, **8 positions**, **10 entrance animations**, **4 logo animations**, **8 fonts**, **7 title effects**, **8 background effects**, and **15 sounds** (plus custom files in `ui/sounds/`).
* **Job publisher (`/anuncio`):** filters by `trabajo` and minimum grade with live cooldown timer.
* **Player toggle (`/veranuncios`):** hides/shows announcements locally (KVP).
* **Image security:** only allows HTTPS URLs from `Config.HostsImagen` (`r2.fivemanage.com`, `fivemanage.com`).

## Installation

```cfg
ensure oxmysql
ensure ox_lib
ensure spdrx_anuncios

add_ace group.admin anuncios.admin allow
```

* **Database:** import `sql/spdrx_anuncios.sql` (also auto-creates with KVP→SQL migration).

{% hint style="danger" %}
Replace the pre-populated Discord webhook URL in `config/sv_config.lua` before going live.
{% endhint %}

## Commands

| Command | Access | Description |
| :--- | :--- | :--- |
| `/crearanuncios` | Admin | Open visual template studio |
| `/anuncio` | Authorized job / Admin | Open publisher |
| `/veranuncios` | Everyone | Toggle local visibility |
| `anuncios_reset` | Console (`src == 0`) | Reset `spdrx_anuncios` from `Config.Anuncios` |
