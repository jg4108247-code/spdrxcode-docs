---
description: "Configuration options and defaults for spdrx_banking."
icon: sliders
---

# Configuration — `spdrx_banking`

### `shared/config.lua`

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `Config.Locale` | `string` | `'es'` | `'es'` or `'en'` |
| `Config.Framework` | `string` | `'auto'` | `'auto'`, `'esx'`, `'qb'`, `'qbox'` |
| `Config.maxTransaction` | `int` | `1000000` | Single-transaction cap |
| `Config.debitCard.enabled` | `bool` | `false` | Require debit card & PIN |
| `Config.savingsAccount.enabled` | `bool` | `true` | Enable savings account |
| `Config.loans.enabled` | `bool` | `true` | Loans & Credit Score (`startingCredit=130`) |
| `Config.phoneApp.enabled` | `bool` | `true` | `fleeca-banking` app in `lb-phone` |
| `Config.cheques.enabled` / `receipts.enabled` | `bool` | `true` / `true` | Cheques (`$10–$500,000`) & receipts |
| `Config.atmProps.interact` | `string` | `'auto'` | `'auto'`, `'both'`, `'ox_target'`, `'sleepless_interact'`, `'prompt'` |

### `core/server/sv_config.lua` (server-only)

`SVConfig.Webhooks.enabled = false`, `largeTransferThreshold = 10000`, and 10 empty per-category webhook URLs.
