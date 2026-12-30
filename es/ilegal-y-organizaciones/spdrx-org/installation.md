---
description: "Requisitos, orden en server.cfg e instalación de spdrx_org."
icon: download
---

# Instalación — `spdrx_org`

## Dependencias

* **Obligatorias:** `ox_lib`, `oxmysql`, `PolyZone`
* **Adaptadores soportados:** `ox_inventory`, `qb-inventory`, `qs-inventory`, `origen_inventory`, `codem-inventory`, `tgiann_inventory`, `jg-advancedgarages`, `illenium-appearance`, `rcore_clothing`, `sleepless_interact`, `drugs_creator`, `envi-trap-phone`, etc.

## Orden en `server.cfg`

```cfg
ensure ox_lib
ensure oxmysql
ensure PolyZone
ensure spdrx_org
```

## Base de datos (Auto-SQL)

`server/database.lua` **crea y migra automáticamente las 27 tablas** al iniciar (importación manual opcional: `install/spdrx_org.sql`).

## Ítems e iconos

Registra los **7 ítems** desde [Ítems (7)](items.md) y copia los PNG de `spdrx_org/install/icons/` a tu inventario.
