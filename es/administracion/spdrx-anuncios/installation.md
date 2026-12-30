---
description: "Requisitos, orden en server.cfg e instalación de spdrx_anuncios."
icon: download
---

# Instalación — `spdrx_anuncios`

## Dependencias

* **Obligatorias:** `oxmysql`, `ox_lib`
* **Opcional:** `spdrx_adminmenu`

## Orden en `server.cfg`

```cfg
ensure oxmysql
ensure ox_lib
ensure spdrx_anuncios

add_ace group.admin anuncios.admin allow
```

## Base de datos

Importa `sql/spdrx_anuncios.sql` (también se auto-crea con migración KVP→SQL). Tabla: `spdrx_anuncios`.

{% hint style="danger" %}
Reemplaza la URL de webhook preconfigurada en `config/sv_config.lua` antes de abrir tu servidor.
{% endhint %}
