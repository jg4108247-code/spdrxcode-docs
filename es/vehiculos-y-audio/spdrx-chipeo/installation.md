---
description: "Requisitos, orden en server.cfg e instalación de spdrx_chipeo."
icon: download
---

# Instalación — `spdrx_chipeo`

## Dependencias

* **Obligatorias:** `ox_lib`, `oxmysql`, `ox_inventory`, [`spdrx_chipeo_assets`](dependencias.md)

## Orden en `server.cfg`

```cfg
ensure ox_lib
ensure oxmysql
ensure ox_inventory
ensure spdrx_chipeo_assets    # Ver apartado Dependencias
ensure spdrx_chipeo

add_ace group.admin spdrx.chipeo.admin allow
```

## Base de datos e ítems

* Las 3 tablas (`spdrx_chipeo_vehicles`, `spdrx_chipeo_usbs`, `spdrx_chipeo_tracks`) se **auto-crean al iniciar** (`sql/install.sql` opcional).
* Registra los **28 ítems** desde [Ítems (28)](items.md) y copia las 28 imágenes PNG a `ox_inventory/web/images/`.
