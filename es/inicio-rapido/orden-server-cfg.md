---
description: Orden recomendado de carga en server.cfg, dependencias obligatorias y permisos ACE base.
icon: server
---

# Orden en `server.cfg` y dependencias

Para evitar errores de exports nulos o tablas faltantes, respeta este orden exacto en tu `server.cfg`.

## Orden recomendado

{% code title="server.cfg" %}
```cfg
# 1. OneSync y librerías base
set onesync on
ensure oxmysql
ensure ox_lib
ensure PolyZone

# 2. Framework (elige el tuyo)
ensure qbx_core        # Qbox (o qb-core / es_extended)

# 3. Voz e inventario
ensure pma-voice
ensure ox_inventory    # (u otro inventario compatible según script)

# 4. Target / Interacción y sprites
ensure sleepless_interact   # Reemplaza ox_target / qtarget (NO usar ambos a la vez)
ensure bl_sprites           # Opcional/recomendado para spdrx_appearance

# 5. Bridges y utilidades Spdrx (SIEMPRE antes de los scripts que los usan)
ensure code_bridge
ensure Codeutils

# 6. Assets de streaming
ensure spdrx_chipeo_assets

# 7. Scripts principales Spdrx
ensure spdrx_adminmenu
ensure spdrx_anuncios
ensure spdrx_appearance
ensure spdrx_banking
ensure spdrx_chat           # Reemplaza el recurso default `chat`
ensure spdrx_chipeo
ensure spdrx_hud
ensure spdrx_medico
ensure spdrx_multi          # Reemplaza qbx_multicharacter / qb-multicharacter
ensure spdrx_org
ensure spdrx_radio
ensure spdrx_safezones
```
{% endcode %}

## Matriz de dependencias por recurso

| Recurso | Dependencias obligatorias | Integraciones opcionales | Reemplaza a |
| :--- | :--- | :--- | :--- |
| `code_bridge` | `ox_lib` (y `/assetpacks` en manifest) | Frameworks, inventarios, targets, ropa, garajes, ambulancias | `wasabi_bridge` |
| `Codeutils` | `ox_lib` | `oxmysql` (para `/giveveh`), `ox_inventory`, `wasabi_ambulance`, `wasabi_crutch` | `420utils` / `CodeUtilidades` |
| `sleepless_interact` | `ox_lib` | `es_extended`, `qbx_core`, `qb-core`, `ox_core`, `nd_core` | `ox_target`, `qtarget` |
| `spdrx_chipeo_assets` | Ninguna | Usado por `spdrx_chipeo` | — |
| `spdrx_adminmenu` | `oxmysql`, `/onesync` | `screenshot-basic`, `spdrx_anuncios`, `spdrx_medico` | — |
| `spdrx_anuncios` | `oxmysql`, `ox_lib` | `spdrx_adminmenu` | — |
| `spdrx_appearance` | `ox_lib`, `code_bridge`, `bl_sprites` | `Codehud` (`spdrx_hud`) | `bl_appearance`, `illenium-appearance` |
| `spdrx_banking` | `ox_lib`, `oxmysql`, `ox_inventory` | `lb-phone`, `ox_target`, `sleepless_interact` | — |
| `spdrx_chat` | Ninguna | `op-crime`, `ox_inventory` | `chat` |
| `spdrx_chipeo` | `ox_lib`, `oxmysql`, `ox_inventory`, `spdrx_chipeo_assets` | `ox_target`, `sleepless_interact` | — |
| `spdrx_hud` | `Codeutils` | `pma-voice`, `SaltyChat`, `spdrx_multi`, `jg-mechanic` | — |
| `spdrx_medico` | `oxmysql`, `code_bridge`, `ox_lib` | `ox_inventory`, `ox_target`, `sleepless_interact`, `adminpanel_members` | — |
| `spdrx_multi` | `/server:7290`, `/onesync`, `ox_lib`, `oxmysql`, `qbx_core` | `spdrx_appearance`, `spdrx_hud`, `ox_inventory`, `um-idcard`, `bl_idcard` | `qb-multicharacter`, `qbx_multicharacter` |
| `spdrx_org` | `ox_lib`, `oxmysql`, `PolyZone` | Inventarios, ropa, garajes, llaves, combustible, `sleepless_interact`, venta de drogas | — |
| `spdrx_radio` | `qb-core`, `ox_lib`, `pma-voice` | — | — |
| `spdrx_safezones` | `oxmysql`, `ox_lib`, `qbx_core` | `spdrx_adminmenu`, `ox_inventory` | — |

## Permisos ACE base recomendados

```cfg
# Permitir a ox_lib gestionar ACEs dinámicos (necesario para spdrx_safezones)
add_ace resource.ox_lib command.add_ace allow
add_ace resource.ox_lib command.remove_ace allow

# spdrx_adminmenu
add_ace group.superadmin adminpanel.superadmin allow
add_ace group.admin adminpanel.admin allow
add_ace group.mod adminpanel.mod allow
add_ace group.helper adminpanel.helper allow

# spdrx_anuncios / spdrx_banking / spdrx_chipeo / spdrx_safezones
add_ace group.admin anuncios.admin allow
add_ace group.admin spdrx_banking.admin allow
add_ace group.admin spdrx.chipeo.admin allow
add_ace group.admin spdrx_safezones.admin allow
```

{% hint style="warning" %}
**Conflictos comunes:** no ejecutes simultáneamente `ox_target` o `qtarget` junto con `sleepless_interact`, ni `chat` junto con `spdrx_chat`, ni `qbx_multicharacter`/`qb-multicharacter` junto con `spdrx_multi`.
{% endhint %}
