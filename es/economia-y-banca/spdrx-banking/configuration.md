---
description: "Opciones de configuración y valores por defecto de spdrx_banking."
icon: sliders
---

# Configuración — `spdrx_banking`

### `shared/config.lua`

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.Locale` | `string` | `'es'` | `'es'` o `'en'` |
| `Config.Framework` | `string` | `'auto'` | `'auto'`, `'esx'`, `'qb'`, `'qbox'` |
| `Config.maxTransaction` | `int` | `1000000` | Límite por operación |
| `Config.debitCard.enabled` | `bool` | `false` | Tarjeta física y PIN |
| `Config.savingsAccount.enabled` | `bool` | `true` | Cuenta de ahorros |
| `Config.loans.enabled` | `bool` | `true` | Préstamos y Credit Score (`startingCredit=130`) |
| `Config.phoneApp.enabled` | `bool` | `true` | App `fleeca-banking` en `lb-phone` |
| `Config.cheques.enabled` / `receipts.enabled` | `bool` | `true` / `true` | Cheques (`$10–$500,000`) y recibos |
| `Config.atmProps.interact` | `string` | `'auto'` | `'auto'`, `'both'`, `'ox_target'`, `'sleepless_interact'`, `'prompt'` |

### `core/server/sv_config.lua` (solo servidor)

`SVConfig.Webhooks.enabled = false`, `largeTransferThreshold = 10000` y 10 URLs vacías por categoría.
