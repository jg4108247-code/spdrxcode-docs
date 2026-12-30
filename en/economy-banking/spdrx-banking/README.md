---
description: "Obsidian tactical banking with animated ATMs, loans, cheques, receipts, joint accounts, investments, LB-Phone app, and /bankadmin."
---

# `spdrx_banking`

**Category:** Economy & Banking · **Version:** `2.1.0` · **Author:** Spdrx Group  
**Frameworks:** `Qbox` `QBCore` `ESX` · **Inventory:** `ox_inventory` · **Locales:** `es`, `en`

{% hint style="success" %}
**Sections for this script:** [Items (3)](items.md) · [Exports & Callbacks](exports.md)
{% endhint %}

## Core Features

* **Core banking:** checking, savings, deposits, withdrawals, transfers by account number/player, and transaction ledger.
* **Debit card & PIN** (`Config.debitCard.enabled = false` default): issue `debitcard`, PIN verification, max attempts, freeze, and daily ATM limits.
* **Animated ATMs:** detects props (`prop_atm_01/02/03`, `prop_fleeca_atm`) + manual coords; supports `ox_target`, [`sleepless_interact`](../../free/sleepless-interact/README.md), both, or `[E]` prompt.
* **Loans & Credit Score:** tiered score, 8 loan packages (`$200–$50,000`, `10%–25%` interest), partial payments, streak cooldowns.
* **Physical cheques & receipts:** inspectable paper UI items (`spdrx_cheque`, `spdrx_receipt`).
* **Advanced modules:** contacts, joint accounts, invoices, job societies, CD investments (`12h/3%`, `24h/6%`, `72h/12%`), and scheduled payments.
* **`lb-phone` custom app (`Fleeca Banking`):** Face ID, balances, transfers, savings, and cheque redemption.
* **Economy Admin Dashboard (`/bankadmin`):** server KPIs, online/offline balance edits, credit score, card freezes, cheques, loans, societies, and **live dynamic bank/ATM placement** (`spdrx_banking_points`).

## Requirements & Installation

{% code title="server.cfg" %}
```cfg
ensure ox_lib
ensure oxmysql
ensure ox_inventory
ensure spdrx_banking

add_ace group.admin spdrx_banking.admin allow
```
{% endcode %}

1. **Database:** import `sql/spdrx_banking.sql` (**13 tables**).
2. **Items & icons:** see **[Items (3)](items.md)**.

## Key Configuration (`shared/config.lua` & `core/server/sv_config.lua`)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.Locale` | `string` | `'es'` | `'es'` or `'en'` |
| `Config.Framework` | `string` | `'auto'` | `'auto'`, `'esx'`, `'qb'`, `'qbox'` |
| `Config.maxTransaction` | `int` | `1000000` | Single-transaction cap |
| `Config.debitCard.enabled` | `bool` | `false` | Require physical debit card & PIN |
| `Config.savingsAccount.enabled` | `bool` | `true` | Enable savings account |
| `Config.loans.enabled` | `bool` | `true` | Loans & credit score (`startingCredit=130`) |
| `Config.phoneApp.enabled` | `bool` | `true` | `lb-phone` app (`fleeca-banking`) |
| `Config.cheques.enabled` / `receipts.enabled` | `bool` | `true` / `true` | Cheques (`$10–$500,000`) & receipts |
| `Config.atmProps.interact` | `string` | `'auto'` | `'auto'`, `'both'`, `'ox_target'`, `'sleepless_interact'`, `'prompt'` |
| `SVConfig.Webhooks.enabled` | `bool` | `false` | Discord logs (server-only) |

## Command & Permissions

* **`/bankadmin`** — requires ACE (`spdrx_banking.admin`, `command.bankadmin`, `command`), QB/Qbox `admin`/`god`, or ESX `admin`/`superadmin`.
