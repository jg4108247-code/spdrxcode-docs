---
description: "Features guide and modules for spdrx_banking."
icon: book-open
---

# Features guide — `spdrx_banking`

* **Core banking:** checking, savings, deposits, withdrawals, transfers by account/ID, and ledger.
* **Debit card & PIN** (`enabled = false` default): issue `debitcard`, PIN verification, card freeze, and daily ATM limits.
* **Animated ATMs:** scans props (`prop_atm_01/02/03`, `prop_fleeca_atm`) and manual coords with full enter/idle/eject animations.
* **Credit Score & Loans:** 8 loan packages (`$200–$50,000`, `10%–25%` interest), partial payments, and streak cooldowns.
* **Physical cheques & receipts:** inspectable paper UI items (`spdrx_cheque`, `spdrx_receipt`).
* **Extra modules:** contacts, joint accounts, invoices, job societies, CD investments (`12h/3%`, `24h/6%`, `72h/12%`), and scheduled payments.
* **`Fleeca Banking` `lb-phone` app:** Face ID, balances, transfers, savings, and cheque redemption.
* **`/bankadmin` dashboard:** global KPIs, online/offline edits, credit score, card freezes, cheques, loans, societies, and **live dynamic bank/ATM placement**.
