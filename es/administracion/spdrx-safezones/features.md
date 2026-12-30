---
description: "Guía de funciones y módulos de spdrx_safezones."
icon: book-open
---

# Guía de funciones — `spdrx_safezones`

* **Panel admin (`/crearsafezone`):** vista de mapa, CRUD, teleport inteligente, GPS, toggle activo, modo debug wireframe y auditoría.
* **Tipos y formas:** `safe` (aplica reglas) o `general` (solo banner/sonido); circular (`1–2000m`) o poligonal (`3–100` pts) con `minZ`/`maxZ`.
* **Reglas y excepciones:** `invincible`, `noWeapons` (`LocalPlayer.state.canUseWeapons = false`), `noDriveBy`, `noCollision`, `speedLimit` (`0–400 km/h`), `blockedControls` y hasta 20 excepciones por `job` o ACE `group`.
* **Banners y audio:** 8 segmentos de texto, 8 posiciones, 9 fuentes, 16 layouts, 36 acabados y **26 sonidos `.wav`**.
