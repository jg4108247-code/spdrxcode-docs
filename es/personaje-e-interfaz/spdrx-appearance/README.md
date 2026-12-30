---
description: "Editor de apariencia, tatuajes, outfits compartibles, migración de skins y módulo integrado Clothing Remove."
---

# `spdrx_appearance`

**Categoría:** Personaje, Interfaz y Comunicación · **Versión:** `1.3.5` · **Autor:** Code Network  
**Frameworks:** `Qbox` `QBCore` `ESX` (vía `code_bridge`) · **Locales (9):** `bg`, `da`, `de`, `en`, `es`, `fr`, `nl`, `np`, `ptbr`

{% hint style="success" %}
**Apartados de este script:** [Ítems y compatibilidad](items.md) · [Exports y eventos](exports.md)
{% endhint %}

## Características principales

* **6 tipos de menú:** `appearance` (8 pestañas), `clothing`, `barber`, `surgeon`, `tattoos` y `outfits`.
* **Outfits avanzados:** guardar, renombrar, borrar, importar por ID, uniformes por trabajo/rango e ítem usable (`clothes`).
* **16 tiendas de ropa, 8 barberías y 7 estudios de tatuajes** con marcadores `bl_sprites` o fallback `textUI`.
* **Migración (`/migrate`):** desde `illenium`, `qb`, `esx` o `fivem-appearance`.
* **Módulo integrado `Clothing Remove`:** quita/pone 9 prendas y 4 accesorios con animaciones, presets y posición arrastrable.

## Instalación

```cfg
ensure oxmysql
ensure ox_lib
ensure code_bridge
ensure bl_sprites
ensure spdrx_appearance
```

* **Base de datos:** importa `appearance.sql` (también se verifica automáticamente al iniciar): tablas `appearance` y `outfits`.
* **Comandos:** `/skin [target] [type]` (`group.admin`), `/reloadskin`, `/migrate`, `/removeropa`, `/chaqueta`, `/pantalon`, `/zapatos`, `/chaleco`, `/mask`, `/lentes`, `/guantes`, `/reloj`, `/arete`, `/cadena`, `/mochila`, `/gorra`, `/ropapos`, `/resetropapos`.
* **Keybind:** `E` (`Config.openControl`).
