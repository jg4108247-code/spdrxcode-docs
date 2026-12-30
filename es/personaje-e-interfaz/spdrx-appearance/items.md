---
description: "Ítem usable clothes y compatibilidad con illenium-appearance, qb-clothing y esx_skin para spdrx_appearance."
icon: box-open
---

# Ítems y compatibilidad de `spdrx_appearance`

## Ítem de outfits empaquetados (`Config.outfitItem`)

`spdrx_appearance` no incluye un archivo SQL/Lua de ítem prearmado. Si quieres usar la función de ropa empaquetada como ítem, registra **`clothes`** en tu inventario (o cambia `Config.outfitItem` en `data/config.lua`):

```lua
-- Ejemplo para ox_inventory/data/items.lua
['clothes'] = {
    label = 'Conjunto de Ropa',
    weight = 250,
    stack = false,
    close = true,
    description = 'Conjunto de ropa guardado.',
},
```

## Compatibilidad integrada

* **`illenium-appearance`:** intercepta `__cfx_export_illenium-appearance_*` (`startPlayerCustomization`, `setPedHeadBlend`, `setPedFaceFeatures`, `setPedHeadOverlays`, `setPedHair`, `setPedEyeColor`, `setPedComponent(s)`, `setPedProp(s)`, `setPedAppearance`, `setPedTattoos`).
* **QBCore / Qbox:** `qb-clothing:client:loadPlayerClothing`, `qb-clothes:client:CreateFirstCharacter`, `qb-clothing:client:openOutfitMenu`.
* **ESX:** `skinchanger:loadSkin`, `skinchanger:loadSkin2`, `skinchanger:getSkin`, `esx_skin:openSaveableMenu`, `esx_skin:resetFirstSpawn`, `esx_skin:playerRegistered`.

{% hint style="warning" %}
Verifica en `data/clothing_remove_config.lua` que los IDs desnudos (`Pants = 195`, `Shoes = 321`) coincidan con tu pack de ropa.
{% endhint %}
