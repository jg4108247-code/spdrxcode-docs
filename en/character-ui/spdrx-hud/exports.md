---
description: "Client/server exports, 3D markers, and events for spdrx_hud."
icon: code
---

# `spdrx_hud` Exports & Events

## Client Exports

```lua
exports['spdrx_hud']:HideHud('my_script')
exports['spdrx_hud']:ShowHud('my_script')
exports['spdrx_hud']:SetHudHidden('my_script', true)
local hidden = exports['spdrx_hud']:IsHudHidden()
local style = exports['spdrx_hud']:GetEstiloUI() -- 'clasico' | 'g6'
exports['spdrx_hud']:ToggleHud()
exports['spdrx_hud']:SendRadioNUI(payload)

-- 3D markers (TXD chapi_markers)
-- Types: 2=barber, 20=clothes, 21=garage, 23=boss, 24=shop, 25=stash, 26=bank, 27=pvp, 28=gym, 29=mechanic, 30=atm
exports['spdrx_hud']:AddMarker('shop_1', 24, x, y, z)
exports['spdrx_hud']:RemoveMarker('shop_1')
local ready = exports['spdrx_hud']:IsMarkersReady()
```

## Server Export

```lua
local needs = exports['spdrx_hud']:GetPlayerNeeds(source) -- { hunger, thirst }
```

## Events & Callbacks

* **Callbacks:** `Codehud:getNeeds`, `420hud:getNeeds`
* **Client events:** `Codehud:syncNeeds`, `Codehud:starvationDamage`, `Codehud:toggleHud`, `Codehud:setHidden`, `Codehud:jgMechanicState`, `Codehud:multicharacterState` (plus `420hud:*` aliases).
