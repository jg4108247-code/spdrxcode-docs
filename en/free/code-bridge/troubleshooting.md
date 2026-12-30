---
description: "Troubleshooting notes and fixes for code_bridge."
icon: wrench
---

# Troubleshooting — `code_bridge`

* **Parameter order:** `ChargeMoney(src, amount, account)` swaps the last two parameters vs `RemoveMoney(src, account, amount)`.
* **Security:** `code_bridge:server:cuxialRevive`, `wasabiV2Revive`, and `revivePlayer` lack server-side permission checks.
