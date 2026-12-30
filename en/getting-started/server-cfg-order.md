---
description: Recommended server.cfg load order, required dependencies, and baseline ACE permissions.
icon: server
---

# `server.cfg` Load Order & Dependencies

To avoid missing export errors or database startup issues, follow this load order in your `server.cfg`.

## Recommended Order

{% code title="server.cfg" %}
```cfg
# 1. OneSync & core libraries
set onesync on
ensure oxmysql
ensure ox_lib
ensure PolyZone

# 2. Framework (choose yours)
ensure qbx_core        # Qbox (or qb-core / es_extended)

# 3. Voice & inventory
ensure pma-voice
ensure ox_inventory    # (or another supported inventory)

# 4. Target / Interaction & sprites
ensure sleepless_interact   # Replaces ox_target / qtarget (do NOT run both)
ensure bl_sprites           # Recommended for spdrx_appearance

# 5. Spdrx bridges & utilities (ALWAYS before dependent scripts)
ensure code_bridge
ensure Codeutils

# 6. Streaming assets
ensure spdrx_chipeo_assets

# 7. Spdrx core scripts
ensure spdrx_adminmenu
ensure spdrx_anuncios
ensure spdrx_appearance
ensure spdrx_banking
ensure spdrx_chat           # Replaces default `chat` resource
ensure spdrx_chipeo
ensure spdrx_hud
ensure spdrx_medico
ensure spdrx_multi          # Replaces qbx_multicharacter / qb-multicharacter
ensure spdrx_org
ensure spdrx_radio
ensure spdrx_safezones
```
{% endcode %}

## Dependency Matrix

| Resource | Required Dependencies | Optional Integrations | Replaces |
| :--- | :--- | :--- | :--- |
| `code_bridge` | `ox_lib` (`/assetpacks` in manifest) | Frameworks, inventories, targets, clothing, garages, ambulance | `wasabi_bridge` |
| `Codeutils` | `ox_lib` | `oxmysql` (for `/giveveh`), `ox_inventory`, `wasabi_ambulance`, `wasabi_crutch` | `420utils` / `CodeUtilidades` |
| `sleepless_interact` | `ox_lib` | `es_extended`, `qbx_core`, `qb-core`, `ox_core`, `nd_core` | `ox_target`, `qtarget` |
| `spdrx_chipeo_assets` | None | Used by `spdrx_chipeo` | — |
| `spdrx_adminmenu` | `oxmysql`, `/onesync` | `screenshot-basic`, `spdrx_anuncios`, `spdrx_medico` | — |
| `spdrx_anuncios` | `oxmysql`, `ox_lib` | `spdrx_adminmenu` | — |
| `spdrx_appearance` | `ox_lib`, `code_bridge`, `bl_sprites` | `Codehud` (`spdrx_hud`) | `bl_appearance`, `illenium-appearance` |
| `spdrx_banking` | `ox_lib`, `oxmysql`, `ox_inventory` | `lb-phone`, `ox_target`, `sleepless_interact` | — |
| `spdrx_chat` | None | `op-crime`, `ox_inventory` | `chat` |
| `spdrx_chipeo` | `ox_lib`, `oxmysql`, `ox_inventory`, `spdrx_chipeo_assets` | `ox_target`, `sleepless_interact` | — |
| `spdrx_hud` | `Codeutils` | `pma-voice`, `SaltyChat`, `spdrx_multi`, `jg-mechanic` | — |
| `spdrx_medico` | `oxmysql`, `code_bridge`, `ox_lib` | `ox_inventory`, `ox_target`, `sleepless_interact`, `adminpanel_members` | — |
| `spdrx_multi` | `/server:7290`, `/onesync`, `ox_lib`, `oxmysql`, `qbx_core` | `spdrx_appearance`, `spdrx_hud`, `ox_inventory`, `um-idcard`, `bl_idcard` | `qb-multicharacter`, `qbx_multicharacter` |
| `spdrx_org` | `ox_lib`, `oxmysql`, `PolyZone` | Inventories, clothing, garages, keys, fuel, `sleepless_interact`, drug selling | — |
| `spdrx_radio` | `qb-core`, `ox_lib`, `pma-voice` | — | — |
| `spdrx_safezones` | `oxmysql`, `ox_lib`, `qbx_core` | `spdrx_adminmenu`, `ox_inventory` | — |

## Baseline ACE Permissions

```cfg
# Allow ox_lib to manage dynamic ACEs (required by spdrx_safezones)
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
**Common conflicts:** never run `ox_target` or `qtarget` alongside `sleepless_interact`, `chat` alongside `spdrx_chat`, or `qbx_multicharacter`/`qb-multicharacter` alongside `spdrx_multi`.
{% endhint %}
