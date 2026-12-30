---
description: "Puente gratuito multi-framework con NUI integrada, drag-give para ox_inventory y compatibilidad wasabi_bridge."
---

# `code_bridge`

**Categoría:** Free (Recursos Gratuitos) · **Versión:** `1.2.9` · **Autor:** Code Network  
**Usado por:** `spdrx_appearance`, `spdrx_medico` (y cualquier script con `@code_bridge/import.lua`)

{% hint style="success" %}
**Apartados de este recurso:** [Exports y compatibilidad WSB](exports.md)
{% endhint %}

## Sistemas soportados (auto-detect)

* **Frameworks:** `esx`, `qbcore`, `qbox`, `standalone`
* **Inventarios:** `ox_inventory`, `qb-inventory`, `ps-inventory`, `lj-inventory`, `qs-inventory`, `core_inventory`, `codem-inventory`, `esx`, `qb`, `jaksam_inventory` (server)
* **Targets:** `ox_target`, `sleepless_interact`, `qb-target`, `qtarget`
* **Notificaciones:** `code` (NUI propia), `ox_lib`, `okok`, `esx`, `qb`, `native`
* **Ropa:** `CodeAppearance`, `illenium-appearance`, `fivem-appearance`, `bl_appearance`, `qb-clothing`, `esx_skin`, `skinchanger`, `codem-appearance`, `ox_appearance`, `wasabi_clothing`, `rcore_clothing`
* **Garajes:** `qs-advancedgarages`, `jg-advancedgarages`, `cd_garage`, `okokGarage`, `qb-garages`, `loaf_garage`, `ak47_qb_garage`, `renzu_garage`, `ND_Garage`, `mGarage`
* **Ambulancia / Dispatch:** `spdrx_medico`, `cuxial_medical`, `p_ambulancejob`, `ak47_ambulancejob`, `qbx_medical`, `wasabi_ambulance(_v2)`, `brutal_ambulance`, `esx_ambulancejob`, `qb-ambulancejob`, `ars_ambulancejob`, `cd_dispatch`, `ps-dispatch`

## Instalación

```cfg
ensure ox_lib
ensure qbx_core          # o qb-core / es_extended
ensure ox_inventory
ensure sleepless_interact
ensure code_bridge       # SIEMPRE antes de spdrx_appearance y spdrx_medico
```

* Incluye `@code_bridge/import.lua` (expone `wsb`, `WSB` y `SpdrxBridge` compat v`169`) y `imports/ox_inventory/{shared,client,server}.lua` para arrastrar ítems a jugadores cercanos.

## Configuración (`config.lua` → `BridgeConfig`)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Framework` / `Inventory` / `Target` / `Clothing` / `Garage` / `Ambulance` | `string` | `'auto'` | Manual o detección automática |
| `Notify` | `string` | `'code'` | `'code'`, `'ox_lib'`, `'okok'`, `'esx'`, `'qb'`, `'native'` |
| `TextUIPosition` | `string` | `'right-center'` | Posición del TextUI |
| `DragGive.Enabled` / `MaxDistance` | `bool` / `float` | `true` / `4.0` | Drag-give a jugadores (servidor valida `<= 15.0`) |
