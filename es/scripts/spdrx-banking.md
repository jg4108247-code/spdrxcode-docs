---
description: Sistema bancario táctico Obsidian con ATMs animados, préstamos, cheques, recibos, cuentas conjuntas, inversiones, app de LB-Phone y panel /bankadmin.
---

# `spdrx_banking`

**Autor:** Spdrx Group · **Versión:** `2.1.0` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Frameworks:** `ESX`, `QBCore`, `Qbox` · **Inventario:** `ox_inventory` · **Locales:** `es`, `en`

## Características principales

* **Banca principal:** cuenta corriente, cuenta de ahorros, depósitos, retiros, transferencias por número de cuenta/jugador e historial de transacciones.
* **Tarjeta de débito y PIN** (`Config.debitCard.enabled = false` por defecto): emisión (`debitcard`), configuración/verificación de PIN, límite de intentos, congelación y límite diario de retiro en ATM (`Config.cardSecurity`).
* **Cajeros automáticos (ATM) animados:** escanea props (`prop_atm_01/02/03`, `prop_fleeca_atm`) y coordenadas manuales; animaciones completas de acercarse/insertar/esperar/expulsar; compatible con `ox_target`, `sleepless_interact`, ambos o prompt `[E]`.
* **Sucursales y cajeros NPC:** 7 ubicaciones bancarias con blips y NPC en Legion Fleeca (`ig_bankman`).
* **Credit Score y Préstamos:** puntuación (`low`/`good`/`high`), 8 paquetes por defecto (`$200–$50,000`, `10%–25%` interés), pagos parciales, regla de un préstamo activo y cooldown progresivo.
* **Cheques (`spdrx_cheque`) y recibos (`spdrx_receipt`):** ítems físicos con vista de documento en UI; los cheques se pueden canjear en banco o teléfono y cancelar con reembolso.
* **Módulos avanzados:** contactos guardados, cuentas conjuntas (permisos y límites diarios), facturas entre jugadores, cuentas de sociedad (por trabajo), inversiones a plazo fijo (CDs: `12h/3%`, `24h/6%`, `72h/12%`) y pagos programados automáticos.
* **App `Fleeca Banking` para `lb-phone`:** Face ID, splash intro, saldos, transferencias, ahorros y canje de cheques.
* **Economy Admin Dashboard (`/bankadmin`):** métricas globales, edición de efectivo/banco/ahorros online y offline, ajuste de Credit Score, congelación de tarjetas, cancelación de cheques, liquidación de préstamos, sociedades y **creación en vivo de nuevos bancos y ATMs** (`spdrx_banking_points`).

## Dependencias

* **Obligatorias:** `ox_lib`, `oxmysql`, `ox_inventory`
* **Opcionales:** `lb-phone`, `ox_target`, `sleepless_interact`

## Instalación

1. Añade el recurso en tu `server.cfg`:

```cfg
ensure ox_lib
ensure oxmysql
ensure ox_inventory
ensure spdrx_banking

add_ace group.admin spdrx_banking.admin allow
```

2. **Base de datos:** importa `sql/spdrx_banking.sql` (**13 tablas**):
   `spdrx_banking_accounts`, `spdrx_banking_loans`, `spdrx_banking_transactions`, `spdrx_banking_cheques`, `spdrx_banking_contacts`, `spdrx_banking_joint_accounts`, `spdrx_banking_joint_members`, `spdrx_banking_invoices`, `spdrx_banking_societies`, `spdrx_banking_society_logs`, `spdrx_banking_investments`, `spdrx_banking_scheduled`, `spdrx_banking_points`.
3. **Ítems de `ox_inventory`:** copia las entradas de `setup/ox_inventory/items.lua` (`debitcard`, `spdrx_cheque` con export `spdrx_banking.UseCheque`, `spdrx_receipt` con export `spdrx_banking.UseReceipt`) y copia `spdrx_debitcard.png`, `spdrx_cheque.png` y `spdrx_receipt.png` a `ox_inventory/web/images/`.

## Configuración

### `shared/config.lua`

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.Locale` | `string` | `'es'` | `'es'` o `'en'` |
| `Config.Framework` | `string` | `'auto'` | `'auto'`, `'esx'`, `'qb'`, `'qbox'` |
| `Config.maxTransaction` | `int` | `1000000` | Límite por operación |
| `Config.debitCard` | `table` | `enabled=false` | `item='debitcard'`, `pinLength=4`, `maxPinAttempts=3`, `issueFee=0`, `requirePinForAtm=true` |
| `Config.atmAnim` | `table` | `enabled=true` | Animaciones ATM (`insertMs=3000`, `ejectMs=3000`, `approachDistance=0.9`) |
| `Config.savingsAccount.enabled` | `bool` | `true` | Habilita cuenta de ahorros |
| `Config.creditScore` | `table` | `startingCredit=130`, `max=1000` | Márgenes (`200`/`500`/`850`) y recompensas por acción |
| `Config.loans` | `table` | `enabled=true`, 8 planes | `oneAtATime=true`, `minPayment=50`, `cooldown.maxMinutes=720` |
| `Config.phoneApp` | `table` | `enabled=true` | App `lb-phone` (`identifier='fleeca-banking'`, `requireFaceId=true`, `refreshMs=2500`) |
| `Config.cheques` | `table` | `enabled=true` | `item='spdrx_cheque'`, `minAmount=10`, `maxAmount=500000`, `fee=0` |
| `Config.receipts` | `table` | `enabled=true` | `item='spdrx_receipt'` |
| `Config.cardSecurity` | `table` | `enabled=true` | `defaultDailyLimit=25000`, `min=500`, `max=250000` |
| `Config.investments` | `table` | `enabled=true` | 3 planes CD (`cd_12h`, `cd_24h`, `cd_72h`), penalización `5%` |
| `Config.societies` | `table` | `enabled=true` | `minGradeFallback=3` |
| `Config.jointAccounts` | `table` | `enabled=true` | `maxOwned=3`, `maxMembers=6`, `defaultDailyLimit=10000` |
| `Config.scheduledPayments` | `table` | `enabled=true` | `maxPerPlayer=8`, `checkIntervalMs=60000` |
| `Config.atmProps.interact` | `string` | `'auto'` | `'auto'`, `'both'`, `'ox_target'`, `'sleepless_interact'`, `'prompt'` |

### `core/server/sv_config.lua` (solo servidor)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `SVConfig.Webhooks.enabled` | `bool` | `false` | Activa logs en Discord |
| `SVConfig.Webhooks.largeTransferThreshold` | `int` | `10000` | Umbral de alerta de transferencia grande |
| `SVConfig.Webhooks.urls` | `table` | vacíos | `default`, `transfers`, `loans`, `cheques`, `security`, `societies`, `invoices`, `investments`, `joint`, `scheduled` |

## Comandos y permisos

* **`/bankadmin`** — abre el panel de administración económica. Requiere ACE (`spdrx_banking.admin`, `command.bankadmin`, `command`), permiso Qbox/QB (`admin`/`god`) o grupo ESX (`admin`/`superadmin`).

## Exports

### Cliente

* `UseCheque(data, slot)` — usado por `ox_inventory` para visualizar un cheque.
* `UseReceipt(data, slot)` — usado por `ox_inventory` para visualizar un recibo.

### Servidor

```lua
local data = exports['spdrx_banking']:GetAccountData(source)
local savings = exports['spdrx_banking']:GetSavingsBalance(source)
local score = exports['spdrx_banking']:GetCreditScore(source)
exports['spdrx_banking']:SetCreditScore(source, 500)
exports['spdrx_banking']:AddCreditScore(source, 10)
exports['spdrx_banking']:AddTransaction(source, 'bank', 'deposit', 2500, 'Salary', 'completed')
```

{% hint style="info" %}
Un comentario antiguo en `shared/config.lua` dice que los cheques vienen desactivados por defecto, pero en el código real `Config.cheques.enabled` está en `true` y completamente operativo.
{% endhint %}
