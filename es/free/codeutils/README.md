---
description: "Recurso gratuito de utilidades centralizadas multi-framework (Qbox, QBCore, ESX, standalone) requerido por spdrx_hud."
---

# `Codeutils`

**Categoría:** Free (Recursos Gratuitos) · **Versión:** `1.1.0` · **Autor:** Code  
**Frameworks:** `Qbox` `QBCore` `ESX` `Standalone` · **Requerido por:** `spdrx_hud`

{% hint style="success" %}
**Apartados de este recurso:** [Exports y eventos](exports.md)
{% endhint %}

## Características principales

* **Wrappers multi-framework:** `qbx_core`, `qb-core`, `es_extended` y `standalone` (incluye shim `GetESX()` en cliente).
* **Anti-StateBag Overflow:** detecta claves/valores `>= 131072` bytes y desconecta al cliente.
* **Indicador 3D de desconexión** (opcional con webhook Discord `disconnect`).
* **DUI 3D (`dui3d.lua`):** renderiza NUI locales en el mundo (`1920x1080`, `DrawSpritePoly`).
* **Ajustes de mundo (`mundo.lua`):** silencia audio ambiente/Vanilla Unicorn/radios, quita cámara AFK, música de vuelo y casco automático de moto.
* **Utilidades gameplay:** `/carry`, `/piggyback` (`H`), `/takehostage` (`G`/`H`), `/showid` (3D `30m`), desactivar culatazos, sin daño por choque en coches, densidad NPC en `0`, tijeras doradas (`useTijerasDoradas`) y `/giveveh` (QBCore `god`).

## Instalación

```cfg
ensure ox_lib
ensure oxmysql      # necesario solo para /giveveh en QBCore
ensure Codeutils    # SIEMPRE antes de spdrx_hud
```

## Configuración (`shared/config.lua`)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.Framework` | `string` | `'auto'` | `'auto'`, `'qbx'`, `'qb'`, `'esx'` |
| `Config.AntiStateBagOverflow` | `bool` | `true` | Protección anti-overflow |
| `Config.Disconnect.Radius` / `Timeout` | `float` / `int` | `70.0` / `60000` | Radio (m) y duración (ms) |
| `Config.Mundo.silenciarAmbiente` | `bool` | `true` | Silencia escenas y radios |
| `Config.Mundo.quitarCamaraReposo` | `bool` | `true` | Desactiva cámara AFK |
| `Config.Mundo.desactivarRadioVehiculo` | `bool` | `true` | Desactiva radio del coche |
| `Config.Mundo.quitarCascoDeMoto` | `bool` | `true` | Desactiva casco automático |

{% hint style="warning" %}
**Auditoría:** `Codeutils:server:revivePlayer` y `TakeHostage:*` no validan permisos/distancia en servidor. Además `cl_npc.lua`, `cl_carry.lua` y `cl_takehostage.lua` ejecutan bucles `Wait(0)` continuos.
{% endhint %}
