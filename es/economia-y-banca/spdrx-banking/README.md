---
description: "Banca táctica Obsidian con ATMs animados, préstamos, cheques, recibos, cuentas conjuntas, inversiones, app LB-Phone y panel /bankadmin."
---

# `spdrx_banking`

**Categoría:** Economía y Banca · **Versión:** `2.1.0` · **Autor:** Spdrx Group  
**Frameworks:** `Qbox` `QBCore` `ESX` · **Inventario:** `ox_inventory` · **Locales:** `es`, `en`

{% hint style="success" %}
**Apartados de este script:** [Ítems (3)](items.md) · [Exports y callbacks](exports.md)
{% endhint %}

## Características principales

* **Banca principal:** cuenta corriente, ahorros, depósitos, retiros, transferencias por número de cuenta/jugador e historial completo.
* **Tarjeta de débito y PIN** (`Config.debitCard.enabled = false` por defecto): emisión (`debitcard`), PIN, límite de intentos, congelación y límite diario en ATM.
* **ATMs animados:** detecta props (`prop_atm_01/02/03`, `prop_fleeca_atm`) y coordenadas manuales; soporta `ox_target`, [`sleepless_interact`](../../free/sleepless-interact/README.md), ambos o prompt `[E]`.
* **Préstamos y Credit Score:** puntuación (`low`/`good`/`high`), 8 planes (`$200–$50,000`, `10%–25%` interés), pagos parciales y cooldown progresivo.
* **Cheques (`spdrx_cheque`) y recibos (`spdrx_receipt`):** ítems físicos con vista de documento en UI.
* **Módulos avanzados:** contactos, cuentas conjuntas, facturas, cuentas de sociedad (por trabajo), inversiones CD (`12h/3%`, `24h/6%`, `72h/12%`) y pagos programados automáticos.
* **App `Fleeca Banking` para `lb-phone`:** Face ID, saldos, transferencias, ahorros y canje de cheques.
* **Economy Admin Dashboard (`/bankadmin`):** métricas globales, edición online/offline, crédito, tarjetas, cheques, préstamos, sociedades y **creación en vivo de bancos/ATMs** (`spdrx_banking_points`).

## Requisitos e instalación

{% code title="server.cfg" %}
```cfg
ensure ox_lib
ensure oxmysql
ensure ox_inventory
ensure spdrx_banking

add_ace group.admin spdrx_banking.admin allow
```
{% endcode %}

1. **Base de datos:** importa `sql/spdrx_banking.sql` (**13 tablas**): `spdrx_banking_accounts`, `spdrx_banking_loans`, `spdrx_banking_transactions`, `spdrx_banking_cheques`, `spdrx_banking_contacts`, `spdrx_banking_joint_accounts`, `spdrx_banking_joint_members`, `spdrx_banking_invoices`, `spdrx_banking_societies`, `spdrx_banking_society_logs`, `spdrx_banking_investments`, `spdrx_banking_scheduled`, `spdrx_banking_points`.
2. **Ítems e iconos:** consulta el apartado **[Ítems](items.md)**.

## Configuración (`shared/config.lua` y `core/server/sv_config.lua`)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.Locale` | `string` | `'es'` | `'es'` o `'en'` |
| `Config.Framework` | `string` | `'auto'` | `'auto'`, `'esx'`, `'qb'`, `'qbox'` |
| `Config.maxTransaction` | `int` | `1000000` | Límite por operación |
| `Config.debitCard.enabled` | `bool` | `false` | Requiere tarjeta física y PIN |
| `Config.savingsAccount.enabled` | `bool` | `true` | Habilita cuenta de ahorros |
| `Config.loans.enabled` | `bool` | `true` | Préstamos con Credit Score (`startingCredit=130`) |
| `Config.phoneApp.enabled` | `bool` | `true` | App `fleeca-banking` en `lb-phone` |
| `Config.cheques.enabled` / `receipts.enabled` | `bool` | `true` / `true` | Cheques (`$10–$500,000`) y recibos imprimibles |
| `Config.atmProps.interact` | `string` | `'auto'` | `'auto'`, `'both'`, `'ox_target'`, `'sleepless_interact'`, `'prompt'` |
| `SVConfig.Webhooks.enabled` | `bool` | `false` | Logs en Discord (solo servidor) |

## Comando y permisos

* **`/bankadmin`** — requiere ACE (`spdrx_banking.admin`, `command.bankadmin`, `command`), permiso QB/Qbox (`admin`/`god`) o grupo ESX (`admin`/`superadmin`).
