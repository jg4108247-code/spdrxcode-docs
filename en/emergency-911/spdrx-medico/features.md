---
description: "Features guide and modules for spdrx_medico."
icon: book-open
---

# Features guide — `spdrx_medico`

* **2-stage death (5 screen styles, default Type 4 Obsidian):**
  * **Stage 1 — Bleedout (`RespawnTimer`, 4 min):** live ECG wave, heartbeat, `[G]` EMS call, optional crawl.
  * **Stage 2 — Dead (`BleedoutTimer`, 14 min):** hospital/bed respawn (`Hold [E]`).
  * **Anti-CombatLog:** restores critical state if a player disconnects while dead.
* **Bone & weapon injuries (`shared/injuries.lua`):** 9 anatomical zones, 4 categories (`shot`→`tweezers`, `stabbed`→`suturekit`, `beat`→`icepack`, `burned`→`burncream`), and 7 painkillers.
* **Live Admin Studio (`/medicoadmin`):** live editor for timers, death screen, check-ins, beds, supplies, garage/heli, cloakroom, lockers, boss menu, and insurance plans. **Triple persistence:** MySQL + server KVP + `data/medicoadmin.json`.
* **EMS Boss Menu & records (`/bossmedico`):** society balance, custom ranks/salaries, granular permissions, shift/sales logs, and patient charts (max 15 entries).
* **Medical insurance (`/seguromedico`):** Basic (`$1,500`, 7d, `50%` off) and VIP (`$3,500`, 14d, `85%` off, `+35%` recovery speed).
* **ECG monitor (`/monitormedico`):** live `<canvas>` ECG oscilloscope with Web Audio pulse tones and flatline alert.
* **Custom stretcher (`spdrx_stretcher`):** pickup, drop, push, load/unload patients, and attach to EMS vehicles.
* **Optional `ox_lib` radial menu** and **`txAdmin`** heal integration.
