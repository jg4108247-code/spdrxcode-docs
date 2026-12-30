---
description: "Requisitos, orden en server.cfg e instalación de spdrx_medico."
icon: download
---

# Instalación — `spdrx_medico`

## Dependencias

* **Obligatorias:** `oxmysql`, `ox_lib`, [`code_bridge`](../../free/code-bridge/README.md)
* **Opcionales:** `ox_inventory`, `ox_target`, [`sleepless_interact`](../../free/sleepless-interact/README.md)

## Orden en `server.cfg`

```cfg
ensure oxmysql
ensure ox_lib
ensure code_bridge
ensure spdrx_medico
```

## Base de datos

La tabla `spdrx_medico_settings` se **crea automáticamente** al iniciar cuando `oxmysql` está activo. Si prefieres importarla manualmente, ejecuta `install/sql/spdrx_medico.sql`.

## Ítems e iconos

Registra los **16 ítems** desde el apartado [Ítems (16)](items.md) y copia los **15 PNG** de `spdrx_medico/install/images/` a `ox_inventory/web/images/`.
