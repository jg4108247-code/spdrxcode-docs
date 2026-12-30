---
description: "Requisitos, orden en server.cfg e instalación de spdrx_banking."
icon: download
---

# Instalación — `spdrx_banking`

## Dependencias

* **Obligatorias:** `ox_lib`, `oxmysql`, `ox_inventory`
* **Opcionales:** `lb-phone`, `ox_target`, [`sleepless_interact`](../../free/sleepless-interact/README.md)

## Orden en `server.cfg`

```cfg
ensure ox_lib
ensure oxmysql
ensure ox_inventory
ensure spdrx_banking

add_ace group.admin spdrx_banking.admin allow
```

## Base de datos

Importa `sql/spdrx_banking.sql` (**13 tablas**): `spdrx_banking_accounts`, `loans`, `transactions`, `cheques`, `contacts`, `joint_accounts`, `joint_members`, `invoices`, `societies`, `society_logs`, `investments`, `scheduled`, `points`.

## Ítems e iconos

Añade los **3 ítems** desde [Ítems (3)](items.md) y copia `spdrx_debitcard.png`, `spdrx_cheque.png` y `spdrx_receipt.png` a `ox_inventory/web/images/`.
