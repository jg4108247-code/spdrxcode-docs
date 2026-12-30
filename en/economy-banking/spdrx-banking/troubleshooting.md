---
description: "Troubleshooting notes and fixes for spdrx_banking."
icon: wrench
---

# Troubleshooting — `spdrx_banking`

* **Outdated cheque comment:** `shared/config.lua` claims cheques ship off, but `Config.cheques.enabled` is actually `true`.
* **ATM not responding:** check `Config.atmProps.interact` matches your interaction system.
* **Missing item icons:** copy `spdrx_debitcard.png`, `spdrx_cheque.png`, and `spdrx_receipt.png` into `ox_inventory/web/images/`.
