---
description: "Radio táctica con pma-voice, panel NUI, bolita GPS, contorno corporal nativo, blips de frecuencia, pings tácticos y animaciones."
---

# `spdrx_radio`

**Categoría:** Personaje, Interfaz y Comunicación · **Versión:** `2.0.0` · **Autor:** Code Network  
**Dependencias:** `qb-core` (compat `Qbox`), `ox_lib`, `pma-voice` · **Idioma UI:** Español

{% hint style="success" %}
**Apartados de este script:** [Exports y eventos](exports.md)
{% endhint %}

{% hint style="warning" %}
`server/canales.lua` no está cargado en `fxmanifest.lua`, por lo que actualmente **no hay restricción de canales por trabajo**, y los comandos `/test*` están abiertos a todos.
{% endhint %}

## Características principales

* **Canales y volumen (`pma-voice`):** indicativo editable (`callsign`, máx. 20 caracteres, KVP), indicador de voz y volumen (`0–100`).
* **Bolita GPS y contorno nativo:** punto sobre la cabeza (`50m`) y contorno `SetEntityDrawOutline` (`250m`, `#FCB616`). Se desactiva durante `inDuel`.
* **Blips de frecuencia en mapa:** sync cada `1500ms`, parpadea y escala `1.3x` al hablar.
* **Ping táctico (`MOUSE_MIDDLE` / `/ping`):** raycast `250m` (`3500m` apuntando), marcador 3D y blip por `60s`.
* **Animaciones y prop (`prop_cs_hand_radio`):** 3 presets (`radio1`, `radio2`, `radio3`).

## Instalación y comandos

```cfg
ensure qb-core
ensure ox_lib
ensure pma-voice
ensure spdrx_radio
```

| Comando / Tecla | Descripción |
| :--- | :--- |
| `/radio` | Abre el panel NUI |
| `/gps`, `/puntico`, `/bolita` | Activa/desactiva bolita y contorno |
| `/radioping`, `/marcar`, `/ping` (`MOUSE_MIDDLE`) | Ping táctico |
| `/removemarcador`, `/borrarmarcador`, `/quitarping` | Borra pings |
| `/testbot`, `/testoutline`, `/testnativeoutline`, `/outlinemode`, `/radiodebug` | Debug *(restringir en producción)* |
