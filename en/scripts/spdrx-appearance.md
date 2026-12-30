---
description: Full appearance menu, tattoos, shareable outfits, skin migration, and integrated Clothing Remove UI.
---

# `spdrx_appearance`

**Author:** Code Network · **Version:** `1.3.5` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Frameworks (via `code_bridge`):** `ESX`, `QBCore`, `Qbox` · **Locales (9):** `bg`, `da`, `de`, `en`, `es`, `fr`, `nl`, `np`, `ptbr`

{% hint style="info" %}
The included `README.md` comes from upstream `bl_appearance` / `bl_bridge`. This actual build uses **`code_bridge`**, **`bl_sprites`**, the Studio Pro UI, and an integrated **Code Clothing Remove** module.
{% endhint %}

## Core Features

* **Menu types (`data/menus.lua`):** `appearance` (8 tabs: `heritage`, `hair`, `clothes`, `accessories`, `face`, `makeup`, `outfits`, `tattoos`), `clothing`, `barber`, `surgeon`, `tattoos`, `outfits`.
* **Isolated character creation:** uses temporary routing buckets (`bl_appearance:server:setroutingbucket` / `resetroutingbucket`).
* **Deep customization:** 3-parent face blend, ped models, hair/makeup, tattoo catalog (`data/tattoos.lua`), job/gang blacklists, and character allowlists (`data/blacklist.lua`).
* **Outfits system:** save, rename, delete, import/share by DB ID, job uniforms (`jobname`, `jobrank`), and wearable outfit item (`Config.outfitItem = 'clothes'`).
* **Store zones (`data/zones.lua`):** 16 clothing stores, 8 barbershops, and 7 tattoo studios with `bl_sprites` markers or `textUI` fallback.
* **Legacy migration (`/migrate`):** imports from `illenium`, `qb`, `esx`, or `fivem-appearance`.
* **Integrated Clothing Remove UI:** toggles 9 components (`Top`, `Shirt`, `Pants`, `Shoes`, `Vest`, `Gloves`, `Mask`, `Neck`, `Bagoff`) and 4 props (`Glasses`, `Watch`, `Ear`, `Hat`) with animations, presets, and draggable position.
* **Backward compatibility:** handles `qb-clothing`/`qb-clothes`, `esx_skin`/`skinchanger`, and `__cfx_export_illenium-appearance_*` exports.

## Dependencies & Installation

* **Required:** `ox_lib`, `code_bridge`, `bl_sprites` (falls back to `textUI` if absent).

```cfg
ensure oxmysql
ensure ox_lib
ensure code_bridge
ensure bl_sprites
ensure spdrx_appearance
```

1. **Database:** import `appearance.sql` (also auto-checked at startup). Tables: `appearance` and `outfits`.
2. **Item:** create the `clothes` item (matching `Config.outfitItem`) in your inventory if you want usable packed outfits.

## Configuration

### `data/config.lua`

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.locale` | `string` | `'es'` | UI locale |
| `Config.openControl` | `string` | `'E'` | Keybind to open store zones |
| `Config.previousClothing` | `string` | `'qb'` | Source for `/migrate`: `'illenium'`, `'qb'`, `'esx'`, `'fivem-appearance'` |
| `Config.textUi` | `bool` | `false` | `true` = textUI, `false` = `bl_sprites` |
| `Config.spriteShape` | `string` | `'hex'` | `'hex'`, `'circle'`, `'square'` |
| `Config.spriteColour` | `int[4]` | `{ 255, 191, 0, 255 }` | RGBA sprite color |
| `Config.outfitItem` | `string` | `'clothes'` | Usable packed outfit item |

### `data/clothing_remove_config.lua`

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Command` | `string` | `'removeropa'` | Toggle command |
| `MenuPosition` | `string` | `'left'` | `'left'`, `'right'`, `'center'` |
| `ResetCommand` | `string` | `'reloadskin'` | Command used by reset button |
| `RemoveDuration` | `int` | `1000` | Animation duration (ms) |
| `RemovedClothing` | `table` | `Pants=195`, `Shoes=321`, `Gloves=15` | Bare drawable fallbacks |

{% hint style="warning" %}
Verify `RemovedClothing` IDs (`Pants = 195`, `Shoes = 321`) match your server's clothing pack.
{% endhint %}

## Commands & Keybinds

| Command | Access | Description |
| :--- | :--- | :--- |
| `/skin [target] [type]` | `group.admin` | Open menu (`appearance`/`outfits`/`tattoos`/`clothes`/`accessories`/`face`/`makeup`/`heritage`) |
| `/reloadskin` | Everyone | Reload saved appearance |
| `/migrate` | Restricted | Migrate from `Config.previousClothing` |
| `/removeropa` | Everyone | Toggle Clothing Remove UI |
| `/chaqueta`, `/pantalon`, `/zapatos`, `/chaleco`, `/mask`, `/lentes`, `/guantes`, `/reloj`, `/arete`, `/cadena`, `/mochila`, `/gorra` | Everyone | Toggle individual clothing/prop |
| `/ropapos [left\|right\|center]`, `/resetropapos` | Everyone | Set UI position (in-memory on server) |
| `/setropapos [id] [pos]` | Restricted | Set another player's menu position |

**Keybind:** `OpenAppearance` (`E` default).

## Key Exports

* **Client:** `OpenMenu`, `InitialCreation`, `SetPlayerPedAppearance`, `GetPlayerPedAppearance`, `hideHud`, `OpenClothingRemoveMenu`, `CloseClothingRemoveMenu`, `ToggleClothingRemoveMenu`, ped getters/setters, plus `illenium-appearance` compatibility handlers.
* **Server:** `SavePlayerSkin`, `SavePlayerClothes`, `SavePlayerTattoos`, `SavePlayerAppearance`, `GetPlayerSkin`, `GetPlayerClothes`, `GetPlayerTattoos`, `GetPlayerAppearance`, `GetOutfits`, `RenameOutfit`, `DeleteOutfit`, `SaveOutfit`, `FetchOutfit`, `ImportOutfit`.
