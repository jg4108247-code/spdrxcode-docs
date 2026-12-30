---
description: "Guía de funciones y módulos de spdrx_radio."
icon: book-open
---

# Guía de funciones — `spdrx_radio`

* **Canales y volumen (`pma-voice`):** indicativo editable (`callsign`, KVP), indicador de voz y volumen (`0–100`).
* **Bolita GPS y contorno nativo:** punto sobre la cabeza (`50m`) y `SetEntityDrawOutline` (`250m`, `#FCB616`). Se desactiva durante `inDuel`.
* **Blips de frecuencia en mapa:** sync cada `1500ms`; parpadea y escala `1.3x` al hablar.
* **Ping táctico (`MOUSE_MIDDLE` / `/ping`):** raycast `250m` (`3500m` apuntando), marcador 3D y blip por `60s`.
* **Animaciones y prop:** 3 presets (`radio1`, `radio2`, `radio3`).
