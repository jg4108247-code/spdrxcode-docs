---
description: "Librería gratuita de interacción DUI 3D con enlace directo a GitHub, descarga oficial y compatibilidad drop-in para ox_target, qb-target, qtarget e interact."
---

# `sleepless_interact`

**Categoría:** Free (Recursos Gratuitos) · **Versión:** `2.6.2` · **Autor:** Sleepless Development  
**Dependencia:** `ox_lib` · **Reemplaza:** `ox_target`, `qtarget` (`provides`)

{% hint style="success" %}
**Enlaces oficiales directos:**
* **Repositorio en GitHub:** [https://github.com/Sleepless-Development/sleepless_interact](https://github.com/Sleepless-Development/sleepless_interact)
* **Descarga directa (última release ZIP):** [https://github.com/Sleepless-Development/sleepless_interact/releases/latest/download/sleepless_interact.zip](https://github.com/Sleepless-Development/sleepless_interact/releases/latest/download/sleepless_interact.zip)
* **Documentación oficial:** [https://sleeplessdevelopment.dev/docs/interact](https://sleeplessdevelopment.dev/docs/interact)
{% endhint %}

{% hint style="info" %}
**Apartados:** [Exports y compatibilidad](exports.md)
{% endhint %}

## Características principales

* **Compatibilidad universal:** intercepta exports de `ox_target`, `qtarget`, `qb-target` e `interact`.
* **Frameworks:** `esx`, `nd`, `ox`, `qb`, `qbx`.
* **11 temas visuales:** `spdrx` (por defecto, `#ad1113`), `legacy`, `modern`, `minimal`, `light`, `retro`, `cyber`, `vice`, `kawaii`, `industrial`, `fantasy`.
* **38 indicadores a distancia:** `ripple` (por defecto), `atom`, `pulse`, `sonar`, `ring`, `orbit`, `dial`, etc.
* **Extras:** LOS con tolerancia para ATMs de pared (`losShellDepth = 2.0`), menú compacto desplegable, `holdTime`, cooldowns y puertas de vehículo por defecto.

## Instalación

```cfg
ensure ox_lib
ensure sleepless_interact   # NO ejecutes ox_target ni qtarget al mismo tiempo

# Convars opcionales de acento
setr sleepless:ui:primary "#31a4fc"
setr sleepless_interact:ui:primary "#ad1113"
```

## Configuración (`client/modules/config.lua`)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `maxInteractDistance` / `maxIndicators` | `number` / `int` | `5.9` / `8` | Distancia y máximo de indicadores |
| `requireLookAt` / `lookRadius` | `bool` / `number` | `true` / `0.05` | Exige mirar al objetivo |
| `requireLos` | `bool` | `true` | Oculta opciones detrás de paredes |
| `theme` / `indicator` | `string` | `'spdrx'` / `'ripple'` | Tema e indicador |
| `compactOptions` | `bool` | `true` | Fila única desplegable |
| `defaultInteractKey` | `string` | `'E'` | Tecla de interacción |
