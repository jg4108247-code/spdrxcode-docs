---
description: "Free multi-framework bridge with built-in NUI, ox_inventory drag-give, and wasabi_bridge compatibility."
---

# `code_bridge`

**Category:** Free Resources · **Version:** `1.2.9` · **Author:** Code Network  
**Used by:** `spdrx_appearance`, `spdrx_medico` (and any script loading `@code_bridge/import.lua`)

{% hint style="success" %}
**Sections for this resource:** [Exports & WSB Compatibility](exports.md)
{% endhint %}

## Supported Systems (Auto-Detected)

* **Frameworks:** `esx`, `qbcore`, `qbox`, `standalone`
* **Inventories:** `ox_inventory`, `qb-inventory`, `ps-inventory`, `lj-inventory`, `qs-inventory`, `core_inventory`, `codem-inventory`, `esx`, `qb`, `jaksam_inventory` (server)
* **Targets:** `ox_target`, `sleepless_interact`, `qb-target`, `qtarget`
* **Notifications:** `code` (built-in NUI), `ox_lib`, `okok`, `esx`, `qb`, `native`
* **Clothing:** `CodeAppearance`, `illenium-appearance`, `fivem-appearance`, `bl_appearance`, `qb-clothing`, `esx_skin`, `skinchanger`, `codem-appearance`, `ox_appearance`, `wasabi_clothing`, `rcore_clothing`
* **Garages:** `qs-advancedgarages`, `jg-advancedgarages`, `cd_garage`, `okokGarage`, `qb-garages`, `loaf_garage`, `ak47_qb_garage`, `renzu_garage`, `ND_Garage`, `mGarage`
* **Ambulance / Dispatch:** `spdrx_medico`, `cuxial_medical`, `p_ambulancejob`, `ak47_ambulancejob`, `qbx_medical`, `wasabi_ambulance(_v2)`, `brutal_ambulance`, `esx_ambulancejob`, `qb-ambulancejob`, `ars_ambulancejob`, `cd_dispatch`, `ps-dispatch`

## Installation

```cfg
ensure ox_lib
ensure qbx_core          # or qb-core / es_extended
ensure ox_inventory
ensure sleepless_interact
ensure code_bridge       # ALWAYS before spdrx_appearance & spdrx_medico
```

* Includes `@code_bridge/import.lua` (exposes `wsb`, `WSB`, and `SpdrxBridge` compat v`169`) and `imports/ox_inventory/{shared,client,server}.lua` for drag-to-player transfers.

## Configuration (`config.lua` → `BridgeConfig`)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Framework` / `Inventory` / `Target` / `Clothing` / `Garage` / `Ambulance` | `string` | `'auto'` | Manual or auto-detected |
| `Notify` | `string` | `'code'` | `'code'`, `'ox_lib'`, `'okok'`, `'esx'`, `'qb'`, `'native'` |
| `TextUIPosition` | `string` | `'right-center'` | TextUI position |
| `DragGive.Enabled` / `MaxDistance` | `bool` / `float` | `true` / `4.0` | Drag-give distance (server validates `<= 15.0`) |
