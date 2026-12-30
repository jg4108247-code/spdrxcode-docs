---
description: Sistema médico avanzado con muerte en 2 etapas, lesiones por hueso, camilla personalizada, seguro médico, monitor ECG, menú jefe y Admin Studio en vivo.
---

# `spdrx_medico`

**Autor:** Spdrx Group · **Versión:** `1.14.2` · **Manifest:** `cerulean` / `gta5` / `lua54`  
**Frameworks (vía `code_bridge`):** `Qbox`, `QBCore`, `ESX` · **Locales:** `es`, `en`

## Características principales

* **Sistema de muerte en 2 etapas (5 estilos de pantalla, por defecto Tipo 4 Obsidian):**
  1. **Desangrándose (`RespawnTimer`, 4 min):** onda ECG en vivo, latidos, llamada EMS `[G]` y opción de gatear.
  2. **Muerto (`BleedoutTimer`, 14 min):** reaparición en hospital/cama (`Mantener [E]`).
  * Incluye **anti-combatlog** (`Config.AntiCombatLog`) que restaura el estado crítico si alguien se desconecta muerto.
* **Lesiones por zona anatómica (`shared/injuries.lua`):** 9 zonas (`head`, `neck`, `spine`, `upper_body`, `lower_body`, `left_arm`, `left_leg`, `right_arm`, `right_leg`), 4 categorías (`shot`/`tweezers`, `stabbed`/`suturekit`, `beat`/`icepack`, `burned`/`burncream`) y 7 analgésicos (`morphine30/15`, `perc30/10/5`, `vic10/5`).
* **Admin Studio (`/medicoadmin` / `/adminmedico`):** edita en vivo temporizadores, pantalla de muerte, Check-Ins, camas, suministros, garaje/heli, vestuario, taquillas, boss menu y planes de seguro. **Triple persistencia:** MySQL (`spdrx_medico_settings`) + Server KVP + `data/medicoadmin.json`.
* **Boss Menu EMS y expedientes clínicos (`/bossmedico` / `/jefemedico`):** saldo de sociedad, rangos y salarios, permisos por rango, logs de turnos, ventas y expedientes (hasta 15 entradas por historial).
* **Seguro médico (`/seguromedico`):** planes Básico (`$1,500`, 7d, `50%` dto.) y VIP (`$3,500`, 14d, `85%` dto., `+35%` velocidad en cama) con contrato visual.
* **Monitor de signos vitales (`/monitormedico`):** osciloscopio ECG en `<canvas>` con tonos Web Audio y alerta de asistolia.
* **Camilla custom (`spdrx_stretcher`):** recoger, soltar, empujar, subir/bajar pacientes y anclar a vehículos EMS (`Config.EmsVehicleOffsets`).
* **Menú radial EMS opcional (`ox_lib`):** `Config.UseRadialMenu = false` por defecto.
* **Integración `txAdmin`:** soporta `txAdmin:events:healedPlayer` verificando `GetInvokingResource() == 'monitor'`.

## Dependencias e instalación

* **Obligatorias:** `oxmysql`, [`code_bridge`](../dependencias/code-bridge.md), `ox_lib`
* **Opcionales:** `ox_inventory`, `ox_target`, `sleepless_interact`, tabla `adminpanel_members` (para detección admin).

```cfg
ensure oxmysql
ensure ox_lib
ensure code_bridge
ensure spdrx_medico
```

1. **Base de datos:** `spdrx_medico_settings` se auto-crea al iniciar (o importa `install/sql/spdrx_medico.sql`).
2. **Ítems (`ox_inventory`):** copia `install/ox_inventory_items.lua` (16 ítems: `medikit`, `medbag`, `defib`, `sedative`, `tweezers`, `suturekit`, `icepack`, `burncream`, `morphine30`, `morphine15`, `perc30`, `perc10`, `perc5`, `vic10`, `vic5` y `recoveredbullet`) y los 15 iconos PNG de `install/images/`. *(Nota: `recoveredbullet` no incluye PNG.)*
3. **Configuración en vivo:** ajusta trabajos y offsets en `config/config.lua`, y edita ubicaciones desde `/medicoadmin`.

## Configuración destacada (`config/config.lua`)

| Opción | Tipo | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `Config.Language` | `string` | `'es'` | `'es'` o `'en'` |
| `Config.UIColor` | `string` | `'#AD1113'` | Color de acento |
| `Config.DeathScreenType` | `int` | `4` | Estilo 1–5 (`4` = Obsidian) |
| `Config.LastStand` | `bool` | `true` | Muerte en 2 etapas |
| `Config.RespawnTimer` / `BleedoutTimer` | `int` | `240000` / `840000` | Duración Etapa 1 y Etapa 2 (ms) |
| `Config.EmsJobs` | `table` | `{'ems'}` | Trabajos EMS autorizados |
| `Config.jobMenu` | `string` | `'F6'` | Tecla del menú EMS |
| `Config.UseRadialMenu` | `bool` | `false` | Usa radial de `ox_lib` |
| `Config.BedInteractMode` | `string` | `'textui'` | `'textui'`, `'ox_target'`, `'sleepless_interact'` |
| `Config.policeCanTreat` | `table` | `enabled=true`, `{'police'}` | Permite curar a policías |
| `Config.KnockoutFeature.enabled` | `bool` | `false` | Knockout por golpes cuerpo a cuerpo |
| `Config.ReviveRewards` | `table` | `enabled=true`, `$1500–$4000` | Recompensa EMS al revivir |
| `Config.AntiCombatLog.enabled` | `bool` | `true` | Restaura estado muerto al reconectar |

## Comandos

| Comando | Acceso | Descripción |
| :--- | :--- | :--- |
| `/medicoadmin` / `/adminmedico` | Admin | Abre el Admin Studio en vivo |
| `/bossmedico` / `/jefemedico` | Jefe EMS | Abre el Boss Menu y expedientes |
| `/seguromedico` | Todos | Abre la interfaz de seguro médico *(nota: un comentario en config dice `/seguro`, el comando real es `/seguromedico`)* |
| `/monitormedico` | EMS / Todos | Muestra/oculta el monitor ECG |
| `/emsJobMenu` (`F6`) | EMS | Abre menú de trabajo EMS |
| `/revive`, `/reviveall`, `/revivearea`, `/kill` | Admin | Comandos de framework (`server/customize.lua`) |

## Exports

### Cliente

`isPlayerDead()`, `diagnosePlayer()`, `reviveTarget()`, `healTarget()`, `useSedative()`, `NearestVehicle()`, `openOutfits()`, `treatPatient()`, `clearPlayerInjury()`, `toggleStretcher()`, `deleteStretcherFromVehicle()`, `deleteAllStretchers()`, `isPlayerUsingStretcher()`.

### Servidor

```lua
exports['spdrx_medico']:RevivePlayer(target, noAnim, adminSrc)
exports['spdrx_medico']:HealPlayer(target, full, quiet)
exports['spdrx_medico']:clearPlayerInjury(target)
local injuries = exports['spdrx_medico']:diagnosePatient(target)
```

{% hint style="info" %}
Si editas coordenadas o tiempos en `config/config.lua` y no cambian, recuerda que los ajustes guardados desde **`/medicoadmin`** tienen prioridad sobre `config/config.lua`.
{% endhint %}
