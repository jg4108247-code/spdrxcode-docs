---
description: "Solución de problemas y avisos técnicos de spdrx_banking."
icon: wrench
---

# Solución de problemas — `spdrx_banking`

* **Comentario viejo sobre cheques:** `shared/config.lua` comenta que los cheques vienen apagados, pero el código real tiene `Config.cheques.enabled = true`.
* **ATM sin interacción:** verifica que `Config.atmProps.interact` coincida con tu target (`'auto'`, `'ox_target'`, `'sleepless_interact'` o `'prompt'`).
* **Imágenes faltantes en inventario:** copia `spdrx_debitcard.png`, `spdrx_cheque.png` y `spdrx_receipt.png` a `ox_inventory/web/images/`.
