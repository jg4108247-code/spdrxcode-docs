---
description: "Exports de cliente/servidor, marcadores 3D y eventos de spdrx_hud."
icon: code
---

# Exports y eventos de `spdrx_hud`

## Exports de cliente

```lua
exports['spdrx_hud']:HideHud('mi_script')
exports['spdrx_hud']:ShowHud('mi_script')
exports['spdrx_hud']:SetHudHidden('mi_script', true)
local oculto = exports['spdrx_hud']:IsHudHidden()
local estilo = exports['spdrx_hud']:GetEstiloUI() -- 'clasico' | 'g6'
exports['spdrx_hud']:ToggleHud()
exports['spdrx_hud']:SendRadioNUI(payload)

-- Marcadores 3D (TXD chapi_markers)
-- Tipos: 2=barber, 20=ropa, 21=garage, 23=boss, 24=tienda, 25=stash, 26=bank, 27=pvp, 28=gym, 29=mecanico, 30=atm
exports['spdrx_hud']:AddMarker('tienda_1', 24, x, y, z)
exports['spdrx_hud']:RemoveMarker('tienda_1')
local ready = exports['spdrx_hud']:IsMarkersReady()
```

## Export de servidor

```lua
local needs = exports['spdrx_hud']:GetPlayerNeeds(source) -- { hunger, thirst }
```

## Eventos y callbacks

* **Callbacks:** `Codehud:getNeeds`, `420hud:getNeeds`
* **Eventos cliente:** `Codehud:syncNeeds`, `Codehud:starvationDamage`, `Codehud:toggleHud`, `Codehud:setHidden`, `Codehud:jgMechanicState`, `Codehud:multicharacterState` (más aliases `420hud:*`).
