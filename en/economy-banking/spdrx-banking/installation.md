---
description: "Requirements, server.cfg order, and installation for spdrx_banking."
icon: download
---

# Installation — `spdrx_banking`

## Dependencies

* **Required:** `ox_lib`, `oxmysql`, `ox_inventory`
* **Optional:** `lb-phone`, `ox_target`, [`sleepless_interact`](../../free/sleepless-interact/README.md)

## `server.cfg` Order

```cfg
ensure ox_lib
ensure oxmysql
ensure ox_inventory
ensure spdrx_banking

add_ace group.admin spdrx_banking.admin allow
```

## Database

Import `sql/spdrx_banking.sql` (**13 tables**): `spdrx_banking_accounts`, `loans`, `transactions`, `cheques`, `contacts`, `joint_accounts`, `joint_members`, `invoices`, `societies`, `society_logs`, `investments`, `scheduled`, `points`.

## Items & Icons

Add the **3 items** from [Items (3)](items.md) and copy `spdrx_debitcard.png`, `spdrx_cheque.png`, and `spdrx_receipt.png` into `ox_inventory/web/images/`.
