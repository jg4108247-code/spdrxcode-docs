---
description: Documentación oficial en español de los recursos FiveM creados por Spdrx Group.
---

# Bienvenida — Spdrx Group

Bienvenido a la documentación oficial de **Spdrx Group**. Aquí encontrarás guías de instalación, configuración, permisos, SQL, ítems, comandos, exports y solución de problemas para todos los scripts del paquete `unlocked`.

## Catálogo de Scripts

| Script | Versión | Frameworks | Dependencias clave | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| [spdrx_adminmenu](scripts/spdrx-adminmenu.md) | `1.0.0` | ESX / QB / Qbox / Standalone | `oxmysql`, `/onesync` | Panel staff con Duty Mode, reportes, roles, logs y 11 categorías |
| [spdrx_anuncios](scripts/spdrx-anuncios.md) | `2.1.0` | ESX / QB / Qbox / Standalone | `oxmysql`, `ox_lib` | Estudio táctico de anuncios con 22 plantillas y permisos por trabajo |
| [spdrx_appearance](scripts/spdrx-appearance.md) | `1.3.5` | ESX / QB / Qbox | `ox_lib`, `code_bridge`, `bl_sprites` | Editor de apariencia, tatuajes, outfits y menú de quitar ropa |
| [spdrx_banking](scripts/spdrx-banking.md) | `2.1.0` | ESX / QB / Qbox | `ox_lib`, `oxmysql`, `ox_inventory` | Banca táctica, ATM animado, préstamos, cheques, app LB-Phone y `/bankadmin` |
| [spdrx_chat](scripts/spdrx-chat.md) | `1.0.0` | ESX / QB / Qbox / OX / Standalone | — (`provide 'chat'`) | Chat RP con burbujas 3D, FX de escritura y `/me` automático de inventario |
| [spdrx_chipeo](scripts/spdrx-chipeo.md) | `1.0.0` | ESX / QB / Qbox / Standalone | `ox_lib`, `oxmysql`, `ox_inventory`, `spdrx_chipeo_assets` | Audio vehicular, EQ paramétrico, USB, muros hidráulicos, LEDs y Medusas |
| [spdrx_hud](scripts/spdrx-hud.md) | `3.0.2` | ESX / QB / Qbox / Standalone | `Codeutils` | HUD dual (`clasico`/`g6`), telemetría aérea, editor `/settings` y marcadores 3D |
| [spdrx_medico](scripts/spdrx-medico.md) | `1.14.2` | ESX / QB / Qbox | `oxmysql`, `code_bridge`, `ox_lib` | Sistema médico avanzado con camillas, seguro, monitor ECG y Admin Studio |
| [spdrx_multi](scripts/spdrx-multi.md) | `5.2.0-qbox` | Qbox (`qbx_core`) | `ox_lib`, `oxmysql`, `qbx_core`, `/onesync` | Loading screen + multicharacter unificados con slots por Discord |
| [spdrx_org](scripts/spdrx-org.md) | `2.2.0` | ESX / QB / Qbox | `ox_lib`, `oxmysql`, `PolyZone` | Organizaciones, bandas, tablet, territorios, graffitis DUI, talleres y redadas |
| [spdrx_radio](scripts/spdrx-radio.md) | `2.0.0` | QBCore (compat Qbox) | `qb-core`, `ox_lib`, `pma-voice` | Radio táctica con bolita GPS, contorno corporal, blips y pings |
| [spdrx_safezones](scripts/spdrx-safezones.md) | `1.0.0` | Qbox (`qbx_core`) | `oxmysql`, `ox_lib`, `qbx_core` | Zonas seguras/generales en SQL con FreeCam poligonal y banners |

## Dependencias y Assets

| Recurso | Versión | Tipo | Descripción |
| :--- | :--- | :--- | :--- |
| [code_bridge](dependencias/code-bridge.md) | `1.2.9` | Bridge | Puente multi-framework con compatibilidad `wasabi_bridge` y drag-give |
| [Codeutils](dependencias/codeutils.md) | `1.1.0` | Utilidades | Módulo central de utilidades (requerido por `spdrx_hud`) |
| [sleepless_interact](dependencias/sleepless-interact.md) | `2.6.2` | Interact / Target | Sistema DUI 3D compatible con `ox_target`, `qb-target`, `qtarget` e `interact` |
| [spdrx_chipeo_assets](dependencias/spdrx-chipeo-assets.md) | `2.5.3` | Asset Pack | 25 modelos `.ydr`/`.ytd` y 9 animaciones hidráulicas `.ycd` para `spdrx_chipeo` |

{% hint style="info" %}
Si vas a instalar varios recursos a la vez, empieza por [Orden en server.cfg y dependencias](inicio-rapido/orden-server-cfg.md).
{% endhint %}
