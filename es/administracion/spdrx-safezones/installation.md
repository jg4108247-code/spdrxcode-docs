---
description: "Requisitos, orden en server.cfg e instalación de spdrx_safezones."
icon: download
---

# Instalación — `spdrx_safezones`

## Dependencias

* `oxmysql`, `ox_lib`, `qbx_core`

## Orden en `server.cfg`

```cfg
ensure oxmysql
ensure ox_lib
ensure qbx_core
ensure spdrx_safezones

add_ace resource.ox_lib command.add_ace allow
add_ace resource.ox_lib command.remove_ace allow
add_ace group.admin spdrx_safezones.admin allow
```

## Base de datos

Las tablas `spdrx_safezones` y `spdrx_safezones_logs` se **auto-crean** al iniciar (`sql/spdrx_safezones.sql` opcional) e importan una vez `data/zones.json` si la tabla está vacía.
