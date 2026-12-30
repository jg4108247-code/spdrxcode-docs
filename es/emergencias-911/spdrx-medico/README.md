---
description: "Sistema médico avanzado para Qbox, QBCore y ESX con muerte en 2 etapas, lesiones por hueso, camilla personalizada, seguro médico, monitor ECG y Admin Studio."
---

# `spdrx_medico`

**Categoría:** Emergencias (911) · **Versión:** `1.14.2` · **Autor:** Spdrx Group  
**Frameworks:** `Qbox` `QBCore` `ESX` (vía `code_bridge`) · **Locales:** `es`, `en`

{% hint style="success" %}
**Apartados de este script:** [Ítems (16)](items.md) · [Exports y eventos](exports.md)
{% endhint %}

## Características principales

* **Sistema de muerte en 2 etapas (5 estilos de pantalla, por defecto Tipo 4 Obsidian):**
  1. **Desangrándose (`RespawnTimer`, 4 min):** onda ECG en vivo, latidos, llamada EMS `[G]` y opción de gatear.
  2. **Muerto (`BleedoutTimer`, 14 min):** reaparición en hospital/cama (`Mantener [E]`).
  * **Anti-combatlog** (`Config.AntiCombatLog`): restaura el estado crítico si un jugador se desconecta muerto.
* **Lesiones por zona anatómica (`shared/injuries.lua`):** 9 zonas (`head`, `neck`, `spine`, `upper_body`, `lower_body`, `left_arm`, `left_leg`, `right_arm`, `right_leg`), 4 categorías (`shot`, `stabbed`, `beat`, `burned`) y 7 analgésicos.
* **Admin Studio en vivo (`/medicoadmin`):** edita temporizadores, pantalla de muerte, Check-Ins, camas, suministros, garaje/heli, vestuario, taquillas, boss menu y planes de seguro. **Triple persistencia:** MySQL (`spdrx_medico_settings`) + Server KVP + `data/medicoadmin.json`.
* **Boss Menu EMS (`/bossmedico`):** saldo de sociedad, rangos y salarios, permisos granulares, logs de turnos, ventas y expedientes clínicos (hasta 15 entradas por historial).
* **Seguro médico (`/seguromedico`):** planes Básico (`$1,500`, 7d, `50%` dto.) y VIP (`$3,500`, 14d, `85%` dto., `+35%` velocidad en cama) con contrato visual.
* **Monitor ECG (`/monitormedico`):** osciloscopio `<canvas>` con tonos Web Audio y alerta de asistolia.
* **Camilla custom (`spdrx_stretcher`):** recoger, soltar, empujar, subir/bajar pacientes y anclar a vehículos EMS (`Config.EmsVehicleOffsets`).
* **Radial EMS opcional (`ox_lib`)** (`Config.UseRadialMenu = false`) e integración con **`txAdmin`**.

## Requisitos e instalación

* **Obligatorias:** `oxmysql`, [`code_bridge`](../../free/code-bridge/README.md), `ox_lib`
* **Opcionales:** `ox_inventory`, `ox_target`, [`sleepless_interact`](../../free/sleepless-interact/README.md)

{% code title="server.cfg" %}
```cfg
ensure oxmysql
ensure ox_lib
ensure code_bridge
ensure spdrx_medico
```
{% endcode %}

1. **Base de datos:** la tabla `spdrx_medico_settings` se auto-crea al iniciar (importación manual opcional: `install/sql/spdrx_medico.sql`).
2. **Ítems e iconos:** consulta el apartado dedicado de **[Ítems](items.md)** (16 ítems para `ox_inventory` + 15 PNGs).
3. **Ajustes en vivo:** edita `Config.EmsJobs` y `Config.EmsVehicleOffsets` en `config/config.lua`; las ubicaciones y tiempos se gestionan en vivo desde `/medicoadmin`.

## Configuración destacada (`config/config.lua`)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.Language` | `string` | `'es'` | `'es'` o `'en'` |
| `Config.UIColor` | `string` | `'#AD1113'` | Color de acento |
| `Config.DeathScreenType` | `int` | `4` | Estilo `1`–`5` (`4` = Obsidian) |
| `Config.LastStand` | `bool` | `true` | Muerte en 2 etapas |
| `Config.RespawnTimer` / `BleedoutTimer` | `int` | `240000` / `840000` | Duración Etapa 1 y Etapa 2 (ms) |
| `Config.EmsJobs` | `table` | `{'ems'}` | Trabajos EMS autorizados |
| `Config.jobMenu` | `string` | `'F6'` | Tecla del menú EMS |
| `Config.UseRadialMenu` | `bool` | `false` | Activa radial de `ox_lib` |
| `Config.BedInteractMode` | `string` | `'textui'` | `'textui'`, `'ox_target'`, `'sleepless_interact'` |
| `Config.policeCanTreat` | `table` | `enabled=true`, `{'police'}` | Permite curar a policías |
| `Config.KnockoutFeature.enabled` | `bool` | `false` | Knockout por golpes cuerpo a cuerpo |
| `Config.ReviveRewards` | `table` | `enabled=true`, `$1500–$4000` | Pago al EMS por revivir |
| `Config.AntiCombatLog.enabled` | `bool` | `true` | Restaura estado muerto al reconectar |

## Comandos y permisos

| Comando | Tecla | Acceso | Descripción |
| :--- | :--- | :--- | :--- |
| `/medicoadmin` / `/adminmedico` | — | Admin | Abre el Admin Studio en vivo |
| `/bossmedico` / `/jefemedico` | — | Jefe EMS | Abre Boss Menu y expedientes clínicos |
| `/seguromedico` | — | Todos | Abre la interfaz de seguro médico *(nota: un comentario en config dice `/seguro`, el comando real es `/seguromedico`)* |
| `/monitormedico` | — | EMS / Todos | Muestra/oculta el monitor ECG |
| `/emsJobMenu` | `F6` | EMS | Menú rápido de trabajo EMS |
| `/revive`, `/reviveall`, `/revivearea`, `/kill` | — | Admin | Comandos de framework (`server/customize.lua`) |

{% hint style="info" %}
Si editas coordenadas o tiempos en `config/config.lua` y no surten efecto, recuerda que los ajustes guardados desde **`/medicoadmin`** tienen prioridad en tiempo de ejecución.
{% endhint %}
