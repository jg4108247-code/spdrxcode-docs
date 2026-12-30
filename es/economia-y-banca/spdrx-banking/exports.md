---
description: "Exports de cliente/servidor, callbacks y puente de lb-phone de spdrx_banking."
icon: code
---

# Exports y callbacks de `spdrx_banking`

## Exports de cliente

* `UseCheque(data, slot)` — abre la vista de cheque físico desde `ox_inventory`.
* `UseReceipt(data, slot)` — abre la vista de recibo físico desde `ox_inventory`.

## Exports de servidor

```lua
local data = exports['spdrx_banking']:GetAccountData(source)
local savings = exports['spdrx_banking']:GetSavingsBalance(source)
local score = exports['spdrx_banking']:GetCreditScore(source)
exports['spdrx_banking']:SetCreditScore(source, 500)
exports['spdrx_banking']:AddCreditScore(source, 10)
exports['spdrx_banking']:AddTransaction(source, 'bank', 'deposit', 2500, 'Salary', 'completed')
```

## Callbacks de servidor (`RegisterServerCallback`)

* **Banca y tarjetas:** `fetchAccountData`, `hasDebitCard`, `getDebitCard`, `verifyDebitPin`, `issueDebitCard`, `setDebitPin`, `revealDebitPin`, `holdDebitCard`, `manageAccount`, `issueCheque`, `redeemCheque`, `cancelCheque`, `getChequeStatus`.
* **Módulos:** `addContact`, `deleteContact`, `createJointAccount`, `inviteJointMember`, `removeJointMember`, `jointDeposit`, `jointWithdraw`, `sendInvoice`, `payInvoice`, `declineInvoice`, `societyDeposit`, `societyWithdraw`, `societyPayBonus`, `openInvestment`, `claimInvestment`, `toggleCardFreeze`, `setAtmDailyLimit`, `printReceipt`, `createScheduledPayment`, `toggleScheduledPayment`, `deleteScheduledPayment`.
* **Admin (`/bankadmin`):** `adminGetDashboard`, `adminAdjustBalance`, `adminSetCredit`, `adminToggleFreeze`, `adminCancelCheque`, `adminSettleLoan`, `adminAdjustSociety`, `getDynamicPoints`, `adminCreatePoint`, `adminTogglePoint`, `adminDeletePoint`.

## Eventos y app `lb-phone`

* **Cliente:** `spdrx_banking:client:syncPoints`, `viewCheque`, `viewReceipt`, `openAdmin`, `refreshSurfaces`.
* **Servidor:** `spdrx_banking:server:closeAtmSession`.
* **App `lb-phone`:** registra `fleeca-banking` vía `exports['lb-phone']:AddCustomApp` y sincroniza mediante `SendCustomAppMessage`.
