---
description: "Guía de funciones y módulos de spdrx_banking."
icon: book-open
---

# Guía de funciones — `spdrx_banking`

* **Banca principal:** corriente, ahorros, depósitos, retiros, transferencias por cuenta/ID e historial.
* **Tarjeta de débito y PIN** (`enabled = false` por defecto): emisión (`debitcard`), verificación de PIN, congelación y límite diario ATM.
* **ATMs animados:** escanea props (`prop_atm_01/02/03`, `prop_fleeca_atm`) y coordenadas manuales con animaciones completas.
* **Credit Score y Préstamos:** 8 planes (`$200–$50,000`, `10%–25%` interés), pagos parciales y cooldown por racha.
* **Cheques y recibos físicos:** ítems inspeccionables (`spdrx_cheque`, `spdrx_receipt`).
* **Módulos extra:** contactos, cuentas conjuntas, facturas, cuentas de sociedad, inversiones CD (`12h/3%`, `24h/6%`, `72h/12%`) y pagos programados.
* **App `Fleeca Banking` (`lb-phone`):** Face ID, saldos, transferencias, ahorros y canje de cheques.
* **Panel `/bankadmin`:** KPIs globales, edición online/offline, crédito, tarjetas, cheques, préstamos, sociedades y **colocación dinámica de bancos/ATMs**.
