---
description: "Requisitos, orden en server.cfg e instalación de spdrx_appearance."
icon: download
---

# Instalación — `spdrx_appearance`

## Dependencias

* `ox_lib`, `code_bridge`, `bl_sprites` (fallback a `textUI` si no está)

## Orden en `server.cfg`

```cfg
ensure oxmysql
ensure ox_lib
ensure code_bridge
ensure bl_sprites
ensure spdrx_appearance
```

## Base de datos

Importa `appearance.sql` (también se verifica al iniciar): tablas `appearance` y `outfits`.
