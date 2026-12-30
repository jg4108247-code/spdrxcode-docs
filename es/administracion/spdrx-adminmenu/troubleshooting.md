---
description: "Solución de problemas y avisos técnicos de spdrx_adminmenu."
icon: wrench
---

# Solución de problemas — `spdrx_adminmenu`

* **Teclas `F2`, `F3`, `F6` chocan:** cámbialas desde **Ajustes → Teclas** en el panel.
* **Vehículos desaparecen:** verifica `sv_entityLockdown inactive`.
* **Stash no abre en `ox_inventory`:** solo abre stashes previamente registrados.
* **CK en Qbox:** las FKs eliminan `player_vehicles`; `adminpanel_ck` guarda solo `players`.
* **Reportes/chat staff:** viven en RAM (se limpian al reiniciar).
