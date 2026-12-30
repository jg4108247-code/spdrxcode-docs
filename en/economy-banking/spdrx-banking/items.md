---
description: "The 3 official spdrx_banking items (debitcard, spdrx_cheque, spdrx_receipt) ready for ox_inventory."
icon: box-open
---

# `spdrx_banking` Items

Copy `spdrx_debitcard.png`, `spdrx_cheque.png`, and `spdrx_receipt.png` into `ox_inventory/web/images/`.

| Item | Label | Weight | Client export |
| :--- | :--- | :--- | :--- |
| `debitcard` | Tarjeta Spdrx Banking | `10` | — |
| `spdrx_cheque` | Cheque Spdrx Banco | `5` | `spdrx_banking.UseCheque` |
| `spdrx_receipt` | Recibo Spdrx Banco | `2` | `spdrx_banking.UseReceipt` |

## Copy-paste for `ox_inventory/data/items.lua`

{% code title="ox_inventory/data/items.lua" %}
```lua
['debitcard'] = {
    label = 'Tarjeta Spdrx Banking',
    weight = 10,
    stack = false,
    close = true,
    consume = 0,
    description = 'Tarjeta de débito oficial Spdrx Banco. Úsala en cualquier cajero automático.',
    client = { image = 'spdrx_debitcard.png' },
},

['spdrx_cheque'] = {
    label = 'Cheque Spdrx Banco',
    weight = 5,
    stack = false,
    close = true,
    consume = 0,
    description = 'Cheque oficial emitido por Spdrx Banco. Úsalo para inspeccionar todos sus datos.',
    client = {
        image = 'spdrx_cheque.png',
        export = 'spdrx_banking.UseCheque',
    },
},

['spdrx_receipt'] = {
    label = 'Recibo Spdrx Banco',
    weight = 2,
    stack = false,
    close = true,
    consume = 0,
    description = 'Comprobante oficial de operación emitido por Spdrx Banco.',
    client = {
        image = 'spdrx_receipt.png',
        export = 'spdrx_banking.UseReceipt',
    },
},
```
{% endcode %}
