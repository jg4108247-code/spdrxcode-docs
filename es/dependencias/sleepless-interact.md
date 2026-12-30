---
description: Librería de interacción DUI 3D con 11 temas visuales, 38 indicadores y compatibilidad drop-in para ox_target, qb-target, qtarget e interact.
---

# `sleepless_interact`

**Autor:** Sleepless Development (personalizado Spdrx) · **Versión:** `2.6.2` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Dependencia:** `ox_lib` · **Reemplaza:** `ox_target`, `qtarget` (`provides`)

## Características principales

* **Compatibilidad universal (`client/compat/resources/`):** intercepta automáticamente los exports de `ox_target`, `qtarget`, `qb-target` e `interact`.
* **Frameworks soportados:** `esx`, `nd`, `ox`, `qb`, `qbx`.
* **11 temas visuales (`web/themes/`):** `spdrx` (por defecto, acento carmesí `#ad1113`), `legacy`, `modern`, `minimal`, `light`, `retro`, `cyber`, `vice`, `kawaii`, `industrial`, `fantasy`.
* **38 indicadores a distancia (`web/indicators/`):** `ripple` (por defecto), `atom`, `pulse`, `sonar`, `ring`, `orbit`, `dial`, etc.
* **Funciones integradas:** comprobación LOS con tolerancia para ATMs de pared (`losShellDepth = 2.0`), auto-centrado, menú compacto desplegable, mantener pulsado (`holdTime`), cooldowns y puertas de vehículos por defecto (`client/defaults.lua`).

## Instalación

```cfg
ensure ox_lib
ensure sleepless_interact   # NO ejecutes ox_target ni qtarget al mismo tiempo

# Convars opcionales de color primario
setr sleepless:ui:primary "#31a4fc"
setr sleepless_interact:ui:primary "#ad1113"
```

## Configuración (`client/modules/config.lua`)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `maxInteractDistance` | `number` | `5.9` | Distancia máxima del indicador |
| `maxIndicators` | `int` | `8` | Máximo de indicadores simultáneos |
| `requireLookAt` / `lookRadius` | `bool` / `number` | `true` / `0.05` | Exige mirar al objetivo |
| `requireLos` | `bool` | `true` | Oculta opciones detrás de paredes |
| `theme` | `string` | `'spdrx'` | Tema activo |
| `indicator` | `string` | `'ripple'` | Indicador a distancia |
| `compactOptions` | `bool` | `true` | Muestra una sola fila hasta expandir |
| `defaultInteractKey` | `string` | `'E'` | Tecla de interacción |
| `useShowKeyBind` | `bool` | `false` | Activa tecla para mostrar/ocultar (`LMENU`) |

## Comandos y exports de cliente

* **Comandos:** `/interact_debug`, `/interact_los`
* **Exports propios:** `disableInteract`, `addCoords`, `removeCoords`, `addGlobalPed`, `removeGlobalPed`, `addGlobalVehicle`, `removeGlobalVehicle`, `addGlobalObject`, `removeGlobalObject`, `addGlobalPlayer`, `removeGlobalPlayer`, `addModel`, `removeModel`, `addEntity`, `removeEntity`, `addLocalEntity`, `removeLocalEntity`.
