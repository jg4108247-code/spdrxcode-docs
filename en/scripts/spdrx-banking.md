---
description: Obsidian tactical banking system with animated ATMs, loans, physical cheques, receipts, joint accounts, investments, LB-Phone app, and /bankadmin.
---

# `spdrx_banking`

**Author:** Spdrx Group · **Version:** `2.1.0` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Frameworks:** `ESX`, `QBCore`, `Qbox` · **Inventory:** `ox_inventory` · **Locales:** `es`, `en`

## Core Features

* **Core banking:** checking, savings account, deposits, withdrawals, transfers by account number/player, and full transaction ledger.
* **Debit card & PIN** (`Config.debitCard.enabled = false` default): issue physical `debitcard`, set/verify PIN, max attempts, card freeze, and daily ATM withdrawal limits (`Config.cardSecurity`).
* **Animated ATMs:** scans props (`prop_atm_01/02/03`, `prop_fleeca_atm`) + manual coords; approach/insert/idle/eject animations; supports `ox_target`, `sleepless_interact`, both, or fade-in `[E]` prompt.
* **Bank branches & teller NPCs:** 7 default bank locations with blips plus Legion Fleeca counter NPC (`ig_bankman`).
* **Credit score & loans:** tiered score (`low`/`good`/`high`), 8 loan packages (`$200–$50,000`, `10%–25%` interest), partial payments, one-at-a-time rule, and streak-based cooldowns.
* **Physical cheques (`spdrx_cheque`) & receipts (`spdrx_receipt`):** inspect paper UI directly from `ox_inventory`; redeem cheques in bank or phone, cancel & refund.
* **Advanced modules:** saved contacts, joint accounts (shared access & daily limits), player-to-player invoices, job society accounts, fixed-term investments (`12h/3%`, `24h/6%`, `72h/12%`), and recurring scheduled payments.
* **`lb-phone` custom app (`Fleeca Banking`):** Face ID gate, splash intro, balances, transfers, savings, and cheque redemption.
* **Economy Admin Dashboard (`/bankadmin`):** server-wide KPIs, online/offline balance edits, credit score overrides, card freeze, cheque cancellation, loan settlement, society adjustments, and **live dynamic bank/ATM placement** (`spdrx_banking_points`).

## Dependencies & Installation

* **Required:** `ox_lib`, `oxmysql`, `ox_inventory`
* **Optional:** `lb-phone`, `ox_target`, `sleepless_interact`

```cfg
ensure ox_lib
ensure oxmysql
ensure ox_inventory
ensure spdrx_banking

add_ace group.admin spdrx_banking.admin allow
```

1. **Database:** import `sql/spdrx_banking.sql` (**13 tables**):
   `spdrx_banking_accounts`, `spdrx_banking_loans`, `spdrx_banking_transactions`, `spdrx_banking_cheques`, `spdrx_banking_contacts`, `spdrx_banking_joint_accounts`, `spdrx_banking_joint_members`, `spdrx_banking_invoices`, `spdrx_banking_societies`, `spdrx_banking_society_logs`, `spdrx_banking_investments`, `spdrx_banking_scheduled`, `spdrx_banking_points`.
2. **`ox_inventory` items:** add definitions from `setup/ox_inventory/items.lua` (`debitcard`, `spdrx_cheque` with `spdrx_banking.UseCheque`, `spdrx_receipt` with `spdrx_banking.UseReceipt`) and copy the 3 PNG icons to `ox_inventory/web/images/`.

## Configuration

### `shared/config.lua`

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.Locale` | `string` | `'es'` | `'es'` or `'en'` |
| `Config.Framework` | `string` | `'auto'` | `'auto'`, `'esx'`, `'qb'`, `'qbox'` |
| `Config.maxTransaction` | `int` | `1000000` | Single-transaction cap |
| `Config.debitCard` | `table` | `enabled=false` | `item='debitcard'`, `pinLength=4`, `maxPinAttempts=3`, `issueFee=0`, `requirePinForAtm=true` |
| `Config.atmAnim` | `table` | `enabled=true` | ATM animations (`insertMs=3000`, `ejectMs=3000`, `approachDistance=0.9`) |
| `Config.savingsAccount.enabled` | `bool` | `true` | Enable savings account |
| `Config.creditScore` | `table` | `startingCredit=130`, `max=1000` | Tier margins (`200`/`500`/`850`) and point deltas |
| `Config.loans` | `table` | `enabled=true`, 8 plans | `oneAtATime=true`, `minPayment=50`, `cooldown.maxMinutes=720` |
| `Config.phoneApp` | `table` | `enabled=true` | `lb-phone` app (`identifier='fleeca-banking'`, `requireFaceId=true`, `refreshMs=2500`) |
| `Config.cheques` / `receipts` | `table` | `enabled=true` | `spdrx_cheque` (`$10–$500,000`) & `spdrx_receipt` |
| `Config.cardSecurity` | `table` | `enabled=true` | `defaultDailyLimit=25000` (`500–250000`) |
| `Config.investments` | `table` | `enabled=true` | 3 CD plans (`cd_12h`, `cd_24h`, `cd_72h`), `5%` early penalty |
| `Config.societies` | `table` | `enabled=true` | `minGradeFallback=3` |
| `Config.jointAccounts` | `table` | `enabled=true` | `maxOwned=3`, `maxMembers=6`, `defaultDailyLimit=10000` |
| `Config.scheduledPayments` | `table` | `enabled=true` | `maxPerPlayer=8`, `checkIntervalMs=60000` |
| `Config.atmProps.interact` | `string` | `'auto'` | `'auto'`, `'both'`, `'ox_target'`, `'sleepless_interact'`, `'prompt'` |

### `core/server/sv_config.lua` (server-only)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `SVConfig.Webhooks.enabled` | `bool` | `false` | Enable Discord logging |
| `SVConfig.Webhooks.largeTransferThreshold` | `int` | `10000` | Large transfer alert threshold |
| `SVConfig.Webhooks.urls` | `table` | empty | `default`, `transfers`, `loans`, `cheques`, `security`, `societies`, `invoices`, `investments`, `joint`, `scheduled` |

## Commands & Exports

* **Command:** `/bankadmin` — requires ACE (`spdrx_banking.admin`, `command.bankadmin`, `command`), Qbox/QB `admin`/`god`, or ESX `admin`/`superadmin`.
* **Client exports:** `UseCheque(data, slot)`, `UseReceipt(data, slot)`.
* **Server exports:**

```lua
local data = exports['spdrx_banking']:GetAccountData(source)
local savings = exports['spdrx_banking']:GetSavingsBalance(source)
local score = exports['spdrx_banking']:GetCreditScore(source)
exports['spdrx_banking']:SetCreditScore(source, 500)
exports['spdrx_banking']:AddCreditScore(source, 10)
exports['spdrx_banking']:AddTransaction(source, 'bank', 'deposit', 2500, 'Salary', 'completed')
```

{% hint style="info" %}
An outdated comment in `shared/config.lua` states cheques ship disabled, but in code `Config.cheques.enabled` is `true` and active.
{% endhint %}
