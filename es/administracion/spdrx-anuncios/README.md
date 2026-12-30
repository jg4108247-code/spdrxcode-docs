---
description: "Panel táctico de anuncios con 22 plantillas personalizables, 15 sonidos, permisos por trabajo y MySQL."
---

# `spdrx_anuncios`

**Categoría:** Administración y Seguridad · **Versión:** `2.1.0` · **Autor:** Spdrx Group  
**Frameworks:** `Qbox` `QBCore` `ESX` `Standalone` · **Locales:** `es`, `en`

{% hint style="success" %}
**Apartados de este script:** [Exports y eventos](exports.md)
{% endhint %}

## Características principales

* **Estudio visual (`/crearanuncios`):** crea, edita, borra y previsualiza plantillas en vivo.
* **22 estilos visuales**, **8 posiciones**, **10 animaciones de entrada**, **4 animaciones de logo**, **8 fuentes**, **7 efectos de título**, **8 efectos de fondo** y **15 sonidos** (más archivos propios en `ui/sounds/`).
* **Publicador por trabajo (`/anuncio`):** filtra por `trabajo` y grado mínimo con temporizador de cooldown.
* **Toggle jugador (`/veranuncios`):** oculta/muestra anuncios localmente (KVP).
* **Seguridad de imágenes:** solo permite HTTPS de `Config.HostsImagen` (`r2.fivemanage.com`, `fivemanage.com`).

## Instalación

```cfg
ensure oxmysql
ensure ox_lib
ensure spdrx_anuncios

add_ace group.admin anuncios.admin allow
```

* **Base de datos:** importa `sql/spdrx_anuncios.sql` (también se auto-crea con migración KVP→SQL).

{% hint style="danger" %}
Reemplaza la URL de webhook en `config/sv_config.lua` por la tuya antes de abrir tu servidor.
{% endhint %}

## Comandos

| Comando | Acceso | Descripción |
| :--- | :--- | :--- |
| `/crearanuncios` | Admin | Abre el gestor visual de plantillas |
| `/anuncio` | Trabajos autorizados / Admin | Abre el publicador |
| `/veranuncios` | Todos | Oculta/muestra anuncios localmente |
| `anuncios_reset` | Consola (`src == 0`) | Reinicia `spdrx_anuncios` desde `Config.Anuncios` |
