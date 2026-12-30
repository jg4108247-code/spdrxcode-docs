---
description: "Client and server exports and key events for spdrx_appearance."
icon: code
---

# `spdrx_appearance` Exports & Events

## Client Exports

* **Menu & lifecycle:** `OpenMenu(zone, creation)`, `InitialCreation(cb)`, `SetPlayerPedAppearance(appearance)`, `GetPlayerPedAppearance(frameworkID)`, `hideHud(state)`
* **Clothing Remove:** `OpenClothingRemoveMenu()`, `CloseClothingRemoveMenu()`, `ToggleClothingRemoveMenu()`
* **Getters:** `GetPedHairColor`, `GetPedHeadBlend`, `GetPedHeadOverlay`, `GetPedHeadStructure`, `GetPedDrawables`, `GetPedProps`, `GetPedAppearance`, `GetPedClothes`, `GetPedSkin`, `GetPlayerTattoos`
* **Setters:** `SetPedDrawable`, `SetPedProp`, `SetPedModel`, `SetPedFaceFeature`, `SetPedFaceFeatures`, `SetPedHeadBlend`, `SetPedHeadOverlay`, `SetPedClothes`, `SetPedSkin`, `SetPedTattoos`, `SetPedHairColors`, `SetPedAppearance`

## Server Exports

* **Appearance:** `SavePlayerSkin`, `SavePlayerClothes`, `SavePlayerTattoos`, `SavePlayerAppearance`, `GetPlayerSkin`, `GetPlayerClothes`, `GetPlayerTattoos`, `GetPlayerAppearance`
* **Outfits:** `GetOutfits`, `RenameOutfit`, `DeleteOutfit`, `SaveOutfit`, `FetchOutfit`, `ImportOutfit`

## Key Events

* `bl_appearance:client:open`, `useZone`, `useOutfitItem`, `reloadSkin`
* `bl_appearance:server:setroutingbucket`, `resetroutingbucket`
* `Code X:openMenu`, `closeMenu`, `setPosition`, `loadPosition`
