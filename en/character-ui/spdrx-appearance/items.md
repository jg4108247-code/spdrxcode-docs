---
description: "Usable clothes item and illenium-appearance, qb-clothing, and esx_skin compatibility for spdrx_appearance."
icon: box-open
---

# `spdrx_appearance` Items & Compatibility

## Packed Outfit Item (`Config.outfitItem`)

`spdrx_appearance` doesn't ship a pre-built item file. Register **`clothes`** in your inventory to enable wearable packed outfits:

```lua
-- Example for ox_inventory/data/items.lua
['clothes'] = {
    label = 'Clothing Outfit',
    weight = 250,
    stack = false,
    close = true,
    description = 'Saved clothing outfit.',
},
```

## Built-in Compatibility

* **`illenium-appearance`:** intercepts `__cfx_export_illenium-appearance_*` (`startPlayerCustomization`, `setPedHeadBlend`, `setPedFaceFeatures`, `setPedHeadOverlays`, `setPedHair`, `setPedEyeColor`, `setPedComponent(s)`, `setPedProp(s)`, `setPedAppearance`, `setPedTattoos`).
* **QBCore / Qbox:** `qb-clothing:client:loadPlayerClothing`, `qb-clothes:client:CreateFirstCharacter`, `qb-clothing:client:openOutfitMenu`.
* **ESX:** `skinchanger:loadSkin`, `skinchanger:loadSkin2`, `skinchanger:getSkin`, `esx_skin:openSaveableMenu`, `esx_skin:resetFirstSpawn`, `esx_skin:playerRegistered`.

{% hint style="warning" %}
Verify `RemovedClothing` bare IDs (`Pants = 195`, `Shoes = 321`) in `data/clothing_remove_config.lua` match your clothing pack.
{% endhint %}
