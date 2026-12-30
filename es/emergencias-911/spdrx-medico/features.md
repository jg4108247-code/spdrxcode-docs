---
description: "Guía de funciones y módulos de spdrx_medico."
icon: book-open
---

# Guía de funciones — `spdrx_medico`

* **Muerte en 2 etapas (5 estilos de pantalla, por defecto Tipo 4 Obsidian):**
  * **Etapa 1 — Desangrándose (`RespawnTimer`, 4 min):** onda ECG en vivo, latidos, llamada EMS `[G]` y opción de gatear.
  * **Etapa 2 — Muerto (`BleedoutTimer`, 14 min):** reaparición en hospital/cama (`Mantener [E]`).
  * **Anti-CombatLog:** si un jugador se desconecta muerto, al reconectar vuelve a su estado crítico.
* **Lesiones por zona anatómica (`shared/injuries.lua`):** 9 zonas (`head`, `neck`, `spine`, `upper_body`, `lower_body`, `left_arm`, `left_leg`, `right_arm`, `right_leg`), 4 categorías (`shot`→`tweezers`, `stabbed`→`suturekit`, `beat`→`icepack`, `burned`→`burncream`) y 7 analgésicos.
* **Admin Studio en vivo (`/medicoadmin`):** edita temporizadores, pantalla de muerte, Check-Ins, camas, suministros, garaje/heli, vestuario, taquillas, boss menu y planes de seguro. **Triple persistencia:** MySQL + KVP + `data/medicoadmin.json`.
* **Boss Menu EMS y expedientes (`/bossmedico`):** saldo de sociedad, rangos, salarios, permisos granulares, turnos, ventas e historial clínico (hasta 15 entradas).
* **Seguro médico (`/seguromedico`):** planes Básico (`$1,500`, 7d, `50%` dto.) y VIP (`$3,500`, 14d, `85%` dto., `+35%` velocidad en cama).
* **Monitor de signos vitales (`/monitormedico`):** osciloscopio ECG en `<canvas>` con audio Web Audio y alerta de asistolia.
* **Camilla custom (`spdrx_stretcher`):** recoger, soltar, empujar, subir/bajar pacientes y anclar a ambulancias (`Config.EmsVehicleOffsets`).
* **Radial EMS (`ox_lib`) opcional** e integración **`txAdmin`**.
