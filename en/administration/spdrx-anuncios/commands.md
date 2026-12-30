---
description: "Commands, keybinds, and permissions for spdrx_anuncios."
icon: terminal
---

# Commands & permissions — `spdrx_anuncios`

## Commands & Permissions

| Command | Permission / Access | Description |
| :--- | :--- | :--- |
| `/crearanuncios` | ACE `anuncios.admin` · `adminpanel.*` · `command` · `spdrx_adminmenu:IsAdmin` | Open visual manager |
| `/anuncio` | Authorized job/grade or Admin | Job publisher |
| `/veranuncios` | Everyone | Toggle local visibility |
| `anuncios_reset` | Console (`src == 0`) | Reset table from `Config.Anuncios` |
