---
description: "Requirements, server.cfg order, and installation for spdrx_adminmenu."
icon: download
---

# Installation — `spdrx_adminmenu`

## Dependencies

* **Required:** `oxmysql`, `/onesync`
* **Optional:** `screenshot-basic`, `spdrx_anuncios`, `spdrx_medico`

## `server.cfg` Order

```cfg
set onesync on
ensure oxmysql
ensure spdrx_adminmenu

add_ace group.superadmin adminpanel.superadmin allow
add_principal identifier.license:YOUR_LICENSE group.superadmin
add_ace group.admin adminpanel.admin allow
add_ace group.mod adminpanel.mod allow
add_ace group.helper adminpanel.helper allow
```

## Database

All **7 tables** (`adminpanel_bans`, `warns`, `logs`, `ratings`, `ck`, `roles`, `members`) **auto-create on startup**.
