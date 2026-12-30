---
description: "Client/server exports, callbacks, and lb-phone bridge for spdrx_banking."
icon: code
---

# `spdrx_banking` Exports & Callbacks

## Client Exports

* `UseCheque(data, slot)` — opens physical cheque UI from `ox_inventory`.
* `UseReceipt(data, slot)` — opens physical receipt UI from `ox_inventory`.

## Server Exports

```lua
local data = exports['spdrx_banking']:GetAccountData(source)
local savings = exports['spdrx_banking']:GetSavingsBalance(source)
local score = exports['spdrx_banking']:GetCreditScore(source)
exports['spdrx_banking']:SetCreditScore(source, 500)
exports['spdrx_banking']:AddCreditScore(source, 10)
exports['spdrx_banking']:AddTransaction(source, 'bank', 'deposit', 2500, 'Salary', 'completed')
```

## Server Callbacks (`RegisterServerCallback`)

* **Core & Cards:** `fetchAccountData`, `hasDebitCard`, `getDebitCard`, `verifyDebitPin`, `issueDebitCard`, `setDebitPin`, `revealDebitPin`, `holdDebitCard`, `manageAccount`, `issueCheque`, `redeemCheque`, `cancelCheque`, `getChequeStatus`.
* **Modules:** `addContact`, `deleteContact`, `createJointAccount`, `inviteJointMember`, `removeJointMember`, `jointDeposit`, `jointWithdraw`, `sendInvoice`, `payInvoice`, `declineInvoice`, `societyDeposit`, `societyWithdraw`, `societyPayBonus`, `openInvestment`, `claimInvestment`, `toggleCardFreeze`, `setAtmDailyLimit`, `printReceipt`, `createScheduledPayment`, `toggleScheduledPayment`, `deleteScheduledPayment`.
* **Admin (`/bankadmin`):** `adminGetDashboard`, `adminAdjustBalance`, `adminSetCredit`, `adminToggleFreeze`, `adminCancelCheque`, `adminSettleLoan`, `adminAdjustSociety`, `getDynamicPoints`, `adminCreatePoint`, `adminTogglePoint`, `adminDeletePoint`.

## Events & `lb-phone` App

* **Client:** `spdrx_banking:client:syncPoints`, `viewCheque`, `viewReceipt`, `openAdmin`, `refreshSurfaces`.
* **Server:** `spdrx_banking:server:closeAtmSession`.
* **`lb-phone` app:** registers `fleeca-banking` via `exports['lb-phone']:AddCustomApp` and pushes updates with `SendCustomAppMessage`.
