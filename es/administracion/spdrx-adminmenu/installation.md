---
description: "Requisitos, orden en server.cfg e instalación de spdrx_adminmenu."
icon: download
---

# Instalación — `spdrx_adminmenu`

## Dependencias

* **Obligatorias:** `oxmysql`, `/onesync`
* **Opcionales:** `screenshot-basic`, `spdrx_anuncios`, `spdrx_medico`

## Orden en `server.cfg`

```cfg
set onesync on
ensure oxmysql
ensure spdrx_adminmenu

add_ace group.superadmin adminpanel.superadmin allow
add_principal identifier.license:TU_LICENCIA group.superadmin
add_ace group.admin adminpanel.admin allow
add_ace group.mod adminpanel.mod allow
add_ace group.helper adminpanel.helper allow
```

## Base de datos

Las **7 tablas** (`adminpanel_bans`, `warns`, `logs`, `ratings`, `ck`, `roles`, `members`) se **auto-crean al iniciar**.
