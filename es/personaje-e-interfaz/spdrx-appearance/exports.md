---
description: "Exports de cliente y servidor de spdrx_appearance."
icon: code
---

# Exports y eventos de `spdrx_appearance`

## Exports de cliente

* **Menú y ciclo:** `OpenMenu(zone, creation)`, `InitialCreation(cb)`, `SetPlayerPedAppearance(appearance)`, `GetPlayerPedAppearance(frameworkID)`, `hideHud(state)`
* **Clothing Remove:** `OpenClothingRemoveMenu()`, `CloseClothingRemoveMenu()`, `ToggleClothingRemoveMenu()`
* **Getters:** `GetPedHairColor`, `GetPedHeadBlend`, `GetPedHeadOverlay`, `GetPedHeadStructure`, `GetPedDrawables`, `GetPedProps`, `GetPedAppearance`, `GetPedClothes`, `GetPedSkin`, `GetPlayerTattoos`
* **Setters:** `SetPedDrawable`, `SetPedProp`, `SetPedModel`, `SetPedFaceFeature`, `SetPedFaceFeatures`, `SetPedHeadBlend`, `SetPedHeadOverlay`, `SetPedClothes`, `SetPedSkin`, `SetPedTattoos`, `SetPedHairColors`, `SetPedAppearance`

## Exports de servidor

* **Apariencia:** `SavePlayerSkin`, `SavePlayerClothes`, `SavePlayerTattoos`, `SavePlayerAppearance`, `GetPlayerSkin`, `GetPlayerClothes`, `GetPlayerTattoos`, `GetPlayerAppearance`
* **Outfits:** `GetOutfits`, `RenameOutfit`, `DeleteOutfit`, `SaveOutfit`, `FetchOutfit`, `ImportOutfit`

## Eventos clave

* `bl_appearance:client:open`, `useZone`, `useOutfitItem`, `reloadSkin`
* `bl_appearance:server:setroutingbucket`, `resetroutingbucket`
* `Code X:openMenu`, `closeMenu`, `setPosition`, `loadPosition`
