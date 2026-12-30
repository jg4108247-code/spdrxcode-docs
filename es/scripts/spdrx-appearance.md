---
description: Menú completo de apariencia, tatuajes, outfits compartibles, migración de skins y módulo integrado para quitar/poner ropa.
---

# `spdrx_appearance`

**Autor:** Code Network · **Versión:** `1.3.5` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Frameworks (vía `code_bridge`):** `ESX`, `QBCore`, `Qbox` · **Locales (9):** `bg`, `da`, `de`, `en`, `es`, `fr`, `nl`, `np`, `ptbr`

{% hint style="info" %}
El `README.md` incluido en el recurso corresponde al proyecto base original (`bl_appearance` / `bl_bridge`). Esta implementación real utiliza **`code_bridge`**, **`bl_sprites`** y añade la interfaz Studio Pro + módulo integrado **Code Clothing Remove**.
{% endhint %}

## Características principales

* **Tipos de menú (`data/menus.lua`):** `appearance` (8 pestañas: `heritage`, `hair`, `clothes`, `accessories`, `face`, `makeup`, `outfits`, `tattoos`), `clothing`, `barber`, `surgeon`, `tattoos`, `outfits`.
* **Creación inicial aislada:** usa routing buckets temporales (`bl_appearance:server:setroutingbucket` / `resetroutingbucket`).
* **Personalización detallada:** mezcla facial de 3 padres, modelos de ped, peinados/maquillaje, catálogo de tatuajes (`data/tattoos.lua`) y listas negras por trabajo/banda o allowlist por personaje (`data/blacklist.lua`).
* **Outfits avanzados:** guardar, renombrar, eliminar, importar/compartir por ID de BD, uniformes por trabajo/rango (`jobname`, `jobrank`) e ítem usable para ropa empaquetada (`Config.outfitItem = 'clothes'`).
* **Tiendas y sprites (`data/zones.lua`):** 16 tiendas de ropa, 8 barberías y 7 estudios de tatuajes con marcadores `bl_sprites` o fallback `textUI`.
* **Migración automática (`/migrate`):** importa datos previos desde `illenium`, `qb`, `esx` o `fivem-appearance`.
* **Módulo integrado `Clothing Remove`:** activa/desactiva 9 prendas (`Top`, `Shirt`, `Pants`, `Shoes`, `Vest`, `Gloves`, `Mask`, `Neck`, `Bagoff`) y 4 accesorios (`Glasses`, `Watch`, `Ear`, `Hat`) con animaciones, presets y posición arrastrable.
* **Compatibilidad heredada:** soporta eventos de `qb-clothing`/`qb-clothes`, `esx_skin`/`skinchanger` y exports `__cfx_export_illenium-appearance_*`.

## Dependencias

* **Obligatorias:** `ox_lib`, `code_bridge`, `bl_sprites` (si `bl_sprites` no está iniciado, cae en `textUI`).
* **Inventarios soportados (vía `code_bridge`):** `ox_inventory`, `qb_inventory`, `qs_inventory`, `core_inventory`, `codem_inventory`, `esx_inventory`.
* **HUD opcional:** oculta automáticamente `Codehud` (`spdrx_hud`) o el radar en `qb-hud`.

## Instalación

1. Orden en `server.cfg`:

```cfg
ensure oxmysql
ensure ox_lib
ensure code_bridge
ensure bl_sprites
ensure spdrx_appearance
```

2. **Base de datos:** importa `appearance.sql` (también se verifica automáticamente al iniciar con `ensureTablesExist()`). Tablas:
   * `appearance` (`id`, `skin`, `clothes`, `tattoos`)
   * `outfits` (`id`, `player_id`, `label`, `outfit`, `jobname`, `jobrank`)
3. **Ítem:** si deseas usar outfits como ítem en inventario, crea el ítem `clothes` (nombre definido en `Config.outfitItem`).

## Configuración

### `data/config.lua`

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.locale` | `string` | `'es'` | Idioma de la interfaz |
| `Config.openControl` | `string` | `'E'` | Tecla para abrir tiendas |
| `Config.previousClothing` | `string` | `'qb'` | Origen para `/migrate`: `'illenium'`, `'qb'`, `'esx'`, `'fivem-appearance'` |
| `Config.textUi` | `bool` | `false` | `true` = textUI, `false` = `bl_sprites` |
| `Config.spriteShape` | `string` | `'hex'` | `'hex'`, `'circle'`, `'square'` |
| `Config.spriteIndicator` | `bool` | `true` | Punto indicador a distancia |
| `Config.spriteColour` | `int[4]` | `{ 255, 191, 0, 255 }` | Color RGBA del sprite |
| `Config.outfitItem` | `string` | `'clothes'` | Nombre del ítem usable para outfits |

### `data/clothing_remove_config.lua`

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Command` | `string` | `'removeropa'` | Comando para abrir/cerrar |
| `Keybind` | `string\|nil` | `nil` | Tecla opcional |
| `MenuPosition` | `string` | `'left'` | `'left'`, `'right'`, `'center'` |
| `ResetCommand` | `string` | `'reloadskin'` | Comando ejecutado al resetear |
| `RemoveDuration` | `int` | `1000` | Duración de animación (ms) |
| `RemovedClothing` | `table` | `Pants=195`, `Shoes=321`, `Gloves=15`, otros `0` | Drawables usados al quitarse una prenda |

{% hint style="warning" %}
Verifica que los IDs en `RemovedClothing` (`Pants = 195`, `Shoes = 321`) coincidan con el pack de ropa de tu servidor.
{% endhint %}

## Comandos y teclas

| Comando | Acceso | Descripción |
| :--- | :--- | :--- |
| `/skin [target] [type]` | `group.admin` | Abre menú (`appearance`, `outfits`, `tattoos`, `clothes`, `accessories`, `face`, `makeup`, `heritage`) |
| `/reloadskin` | Todos | Recarga la apariencia guardada |
| `/migrate` | Restringido | Migra datos desde `Config.previousClothing` |
| `/removeropa` | Todos | Abre/cierra el panel de quitar ropa |
| `/chaqueta`, `/pantalon`, `/zapatos`, `/chaleco`, `/mask`, `/lentes`, `/guantes`, `/reloj`, `/arete`, `/cadena`, `/mochila`, `/gorra` | Todos | Alterna cada prenda/accesorio |
| `/ropapos [left\|right\|center]`, `/resetropapos` | Todos | Ajusta la posición del menú (guardado en memoria de servidor) |
| `/setropapos [id] [pos]` | Restringido | Cambia la posición del menú de un jugador |

**Keybind:** `OpenAppearance` (`E` por defecto).

## Exports principales

### Cliente

* **Menú y ciclo:** `OpenMenu(zone, creation)`, `InitialCreation(cb)`, `SetPlayerPedAppearance(appearance)`, `GetPlayerPedAppearance(frameworkID)`, `hideHud(state)`
* **Clothing Remove:** `OpenClothingRemoveMenu()`, `CloseClothingRemoveMenu()`, `ToggleClothingRemoveMenu()`
* **Getters:** `GetPedHairColor`, `GetPedHeadBlend`, `GetPedHeadOverlay`, `GetPedHeadStructure`, `GetPedDrawables`, `GetPedProps`, `GetPedAppearance`, `GetPedClothes`, `GetPedSkin`, `GetPlayerTattoos`
* **Setters:** `SetPedDrawable`, `SetPedProp`, `SetPedModel`, `SetPedFaceFeature`, `SetPedFaceFeatures`, `SetPedHeadBlend`, `SetPedHeadOverlay`, `SetPedClothes`, `SetPedSkin`, `SetPedTattoos`, `SetPedHairColors`, `SetPedAppearance`
* **Compatibilidad `illenium-appearance`:** `startPlayerCustomization`, `setPedHeadBlend`, `setPedFaceFeatures`, `setPedHeadOverlays`, `setPedHair`, `setPedEyeColor`, `setPedComponent`, `setPedComponents`, `setPedProp`, `setPedProps`, `setPedAppearance`, `setPedTattoos`.

### Servidor

* **Apariencia:** `SavePlayerSkin`, `SavePlayerClothes`, `SavePlayerTattoos`, `SavePlayerAppearance`, `GetPlayerSkin`, `GetPlayerClothes`, `GetPlayerTattoos`, `GetPlayerAppearance`
* **Outfits:** `GetOutfits`, `RenameOutfit`, `DeleteOutfit`, `SaveOutfit`, `FetchOutfit`, `ImportOutfit`
